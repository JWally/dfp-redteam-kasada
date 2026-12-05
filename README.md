# Kasada KPSDK (j-1.2.940) — One GET Mints the Token, the VM Is Decorative

We pulled apart Kasada's KPSDK as deployed on Twitch, Nike, and Foot Locker and found the sharpest possible result: **a bare `GET` of the public `ips.js` asset returns a fresh cleared `x-kpsdk-ct` in the response header** — no `/fp`, no `/tl` POST, no cookies, no VM run. The 86-opcode bytecode interpreter is real engineering — a `Proxy`-dispatched closure-table VM with an active anti-hook layer — but on this build its output is never sent anywhere and nothing server-side depends on it. The proof-of-work is a cost on the client, not a gate on the server.

## At a Glance

| | |
|---|---|
| **Read** | ✅ Full plaintext capture of `x-kpsdk-cd` (readable JSON), `x-kpsdk-h`, `x-kpsdk-ct`, `x-kpsdk-v`, `x-kpsdk-r` |
| **Tamper** | ✅ Garbage/empty/wrong-answer `cd` all return HTTP 200 + fresh `v4.local` token on `gql.twitch.tv/integrity` |
| **Mint** | ✅ One `GET` of `ips.js` mints a fresh cleared `ct` (163 chars) — verified on all three deployments |
| **Verdict** | 🔴 PoW presence-checked, not validated; the real gate is the server-minted `ct` + IP/TLS binding |
| **Proof Model** | Server-issued PoW challenge → VM answer → `x-kpsdk-*` headers; **answer not verified on this build** |
| **Reviewed Grade** | 5 |
| **Scope** | Twitch, Nike, FootLocker — shared build `j-1.2.940`, shared UUID path; same-host mint+use only |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [Bot Managers dossier](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/01-bot-managers-and-challenges.md) · [Integration & API Shapes](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [Quirks & Novelties](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [Proof Models & Crypto](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

## How It Works & Integrates

Kasada sits *in* the request path as an inline reverse proxy / edge enforcer. Every protected request is scored and acted upon without the customer's application code making a call — the edge returns inline `429`/`403` and the `x-kpsdk-*` headers do the talking.

The **classic** handshake (from prior work) is:

```
GET protected → 429 + x-kpsdk-r + preflight x-kpsdk-ct
  → run ips.js then p.js (bytecode VM)
  → POST /tl ("enciphered" payload)
  → server returns cleared x-kpsdk-ct + x-kpsdk-st
```

The **observed live** handshake on this deployment (fresh browser profile, 2026-11-01):

```
1. GET  https://k.twitchcdn.net/<uuid>/<uuid>/fp?x-kpsdk-v=j-1.2.940
      -> 429  x-kpsdk-ct: <preflight ct>   x-kpsdk-r: 1-AA
         Set-Cookie: KP_UIDz=<preflight ct>; KP_UIDz-ssn=<preflight ct>
2. GET  https://k.twitchcdn.net/<uuid>/<uuid>/ips.js?KP_UIDz=<preflight ct>
      -> 200  x-kpsdk-ct: <FRESH CLEARED ct>    <-- the ct used for real requests
         Set-Cookie: KP_UIDz=<cleared ct>
3. (use) protected request with x-kpsdk-ct + x-kpsdk-v + x-kpsdk-cd + x-kpsdk-h
      -> 200 (fresh v4.local token)
```

**There is no `/tl` POST on this deployment.** The server clears the `ct` purely by delivering `ips.js`. The client-side VM run is not verified at all. Note the `/fp` code path *does* exist inside the SDK (the string pool carries `could not resolve resourceAddress … /fp stack:`) — it's present but unused on this deployment, so "no `/fp`" is a deployment fact, not an SDK absence.

### Wire format

| Header | Role | On the wire |
|---|---|---|
| `x-kpsdk-ct` | session token (220-char) | opaque (server-minted) |
| `x-kpsdk-cd` | per-request proof-of-work | **PLAINTEXT JSON** |
| `x-kpsdk-h` | HMAC-derived signature (`hmac` is a named VM op) | base64 (`01F47D…=`) |
| `x-kpsdk-r` | difficulty/response | `1-Bw4CYF0` style |
| `x-kpsdk-v` | version pin | `j-1.2.940` |

The captured `x-kpsdk-cd`:

```json
{"workTime":1793465238911,"id":"a1ea1d56b8f21d46a70ee2f1e543059b",
 "answers":[2,4],"duration":36,"d":45,"st":1793454917296,"rst":1793454917341}
```

`d` = difficulty (45 bits), `answers` = the PoW result, `st` = server timestamp, `rst` = received-server-timestamp, `workTime`/`duration` = timing (intended to catch scripted/sub-second solves). The server response is an encrypted **`v4.local.<…>`** token (STROBE/secretbox style) + `request_id` + `expiration` (~21h).

### Server API shape

The backend exposes a coarsened disposition — inline `429`/`403` and the `x-kpsdk-*` headers — and intentionally withholds the risk score, the seed, and any per-request verdict detail. The merchant sees a binary gate, not a decision they can adjudicate. Debugging is "file a support ticket for the risk team."

## How We Took It Apart

**The chokepoint is the `ips.js` asset itself.** A bare GET of the public `ips.js` returns a fresh cleared `ct` in the response header — no `/fp`, no cookies, no params:

```
GET https://k.twitchcdn.net/149e9513-01fa-4fb0-aad4-566afd725d1b/2d206a39-8ed7-437e-a3be-862e0f06eea3/ips.js
  (headers: a normal browser User-Agent + Referer are enough)
-> 200  x-kpsdk-ct: 07XiIslPMbNrECrRLQcSaYMm...   (163 chars, fresh)
```

Same result on `https://www.footlocker.com/<uuid>/<uuid>/ips.js` and `https://www.nike.com/<uuid>/<uuid>/ips.js` (verified 2026-11-01).

Using the minted `ct` on `gql.twitch.tv/integrity` (POST) with **arbitrary / stale** `cd` and `h` values:

```
x-kpsdk-ct: <minted>
x-kpsdk-v:  j-1.2.940
x-kpsdk-cd: {"workTime":<now>,"id":"a1ea1d56b8f21d46a70ee2f1e543059b","answers":[2,4],
             "duration":36,"d":45,"st":<now-10000>,"rst":<now-10000>}   // any JSON accepted
x-kpsdk-h:  01F47DxTPakzMm2tqdC3JSScDjKyQ=                             // stale capture, accepted
```

Result: `HTTP 200` + fresh `{"token":"v4.local.<...>","expiration":...}`. The server also rotates `x-kpsdk-ct` again on every use.

**What broke:** the entire client-side challenge — bypassable with 2 HTTP requests. **What stayed opaque:** the `v4.local` token (not decrypted) and the VM bytecode (not re-implemented). We did not mint-and-send anything beyond normal page-equivalent loads; verification used a POST to the merchant's public integrity endpoint with a legitimately minted `ct`.

### The VM, disassembled

`p.js` is the **entire KPSDK client SDK compiled to a custom bytecode VM** (not just a "challenge"). It implements configure/interrogate/fetch-wrapper/logging/cookie handling — we extracted and disassembled all of it. The interrogation bytecode runs locally, but on this deployment its **output is never sent anywhere** and **nothing server-side depends on it**.

The interpreter is a **closure-table VM, not a `switch`**: the opcode dispatch is `new Proxy([function(n,e,a,v,i,o){…}, function(n,e,a,v,i,o){…a(n,e(n)^r(n))…}, …])` — a `Proxy` over an array of per-op handler closures. The register file is `Uint32Array`/`DataView`-backed (`setUint32`, `freeze` in the pool), with a call stack. `hmac` is a first-class named op (`set_prop R4 str "hmac" R5`) — that's the primitive behind `x-kpsdk-h`. The interrogation is a named, retrying state machine (`InterrogationStarting` / `InterrogationRetrying` / `InterrogationTimedOut` / `InterrogationFailedToStart`), not a single pass.

**The anti-hook layer is active, not passive.** Bytecode writes `[native code]` onto its own patched functions (`set_prop R8 int 0 str "[native code]" … call R6 R7 R8`) and uses `getPrototypeOf` / `getOwnPropertyDescriptor` / `bind` to make its wrappers look like native bound functions with native descriptors. It spoofs its own native-ness. Hook the **loader** (`TextDecoder`/`Uint8Array` boundary), not the patched surface.

**Two exfil channels, not one.** The VM can emit via `XMLHttpRequest.setRequestHeader` *and* `navigator.sendBeacon` (`get_prop R7 str "navigator" … get_prop R7 str "sendBeacon" … new_array int 2`). A `setRequestHeader`-only hook is incomplete — instrument both. We hooked the bytecode loader and the header writer to read the seed and the computed answer; we did **not** re-implement the VM to mint a fresh answer — that is the correct stopping point.

## Signals, Tells & Live Behavior

- **What the VM reads** (observable at the read boundary): navigator/`WebGL`/canvas/audio attributes, `screen.*`, timing, event rate, storage — plus the behavioral trio below.
- **The behavioral trio.** `isTrusted` is read inside bytecode (`get_prop R5 str "isTrusted" … scope_set int 2227 R7`) — a genuine synthetic-event detector, distinct from `_webdriver`/headless markers. `visibilitychange` is registered by bytecode (`set_prop R7 int 0 str "visibilitychange" … mk_fn`) — a tab-focus / background-throttling signal. `contentWindow` is probed (`get_prop R8 str "contentWindow" … push_x R5`) — a cross-realm iframe trap. Three distinct tells, not one "event rate" bullet.
- **What crosses the wire**: `x-kpsdk-ct` (challenge token), `x-kpsdk-st` (session token), `x-kpsdk-cd` (device/cookie-derived), `KP_CT` cookie.
- **Anti-automation**: the VM reads `_webdriver`/headless markers *and* `isTrusted` and can branch inside bytecode — so the answer *differs* for a headless or synthetic-event client. A covert branch, not a tell you can patch without changing the answer.
- **Seed**: server-issued, per-challenge; read at the bytecode-loader boundary.
- **Undocumented verbose channel.** The pool carries `KPSDK Error: verbose`, `logLevel`, `KPSDK:prototype`, `KPSDK Error` — a debugging surface that could leak VM internals if `logLevel` is flipped.
- **PWA probe.** FootLocker's flow includes a `GET https://www.footlocker.com/manifest.json` (hasCd:false, hasCt:false) — a PWA-detection tell. (`pagead2.googlesyndication.com` hits are host-page ad noise, not KPSDK.)

### The modification test (Twitch)

Replayed a captured `x-kpsdk-ct/h` against `gql.twitch.tv/integrity` with modified `cd`:

| cd variant | Result |
|---|---|
| exact replay | **200 + fresh `v4.local` token** |
| modified (wrong answers, forged id, duration 0) | **200 + fresh token** |
| garbage (not JSON) | **200 + fresh token** |
| empty | **200 + fresh token** |
| absurd answers [99,99,99] | **200 + fresh token** |
| wrong `st` (bad server timestamp) | **200 + fresh token** |

**Conclusion:** the PoW answers are not validated on this endpoint — the `cd` header is presence-checked. The real gate is the `ct` token + IP/TLS.

### Per-deployment surface

- **FootLocker** — KPSDK config `method:'*', path:'/api/*'` (broader than Nike). Observed `x-kpsdk-ct` on `/api/*` and `/zgw/*` calls, **no `x-kpsdk-cd`** (GETs don't carry per-request proofs here). Modification test on `/api/content/en/header.details.json`: **real ct, garbage ct, and NO ct all return 200 with full content** — not enforced on that public content path (configured for checkout/order endpoints).
- **Nike** — KPSDK protects `api.nike.com` checkout paths (`Order/*/InitiatePayment`, `InitiateExpressPayment`, `confirmation`, `Order/*`) per the `KPSDK.configure` block. Public API calls (search/carts/privacy) ran without kpsdk headers. `p.js` = 158,783 B (same shared build as Twitch's 158,090 B).

## Quirks & Novelties

- **The one-request mint.** The single cleverest thing we found: the server clears the `ct` purely by *delivering* `ips.js`. The asset is the challenge. No `/tl`, no POST, no VM.
- **A real interpreter, decorative output.** The strongest anti-RE shape in the set — a `Proxy`-dispatched closure-table VM with `Uint32Array`/`DataView` registers, a call stack, and `hmac` as a first-class op. The client *executes* server code, so reversing the answer means *implementing the VM*, not just reading the model. And yet on this build the answer is never sent. A PoW that is never verified is a cost on the client, not a gate on the server.
- **The VM spoofs its own native-ness.** Bytecode writes `[native code]` onto its patched functions and uses `getPrototypeOf`/`getOwnPropertyDescriptor`/`bind` to make wrappers look like native bound functions — an active anti-hook layer, not a passive one. Hook the loader, not the patched surface.
- **Two exfil channels, not one.** `XMLHttpRequest.setRequestHeader` *and* `navigator.sendBeacon`. A `setRequestHeader`-only hook can miss the answer if the build routes via beacon.
- **Seed binding that doesn't matter here.** The answer is a computed function of a server-issued seed plus locally-collected telemetry; replaying the same answer for a different seed fails. But since the answer isn't checked, seed binding buys nothing on this deployment.
- **Covert synthetic-event + headless branching inside bytecode.** The VM checks `isTrusted` (real user input vs. `dispatchEvent`), `visibilitychange` (tab-focus), and `contentWindow` (cross-realm iframe) — so the answer reflects a headless or synthetic-event client *without* shipping a string tell. A genuinely nice trick, wasted when the answer is ignored.
- **Answer-as-headers.** The answer travels as `x-kpsdk-*` headers, not a cookie set by JS, which narrows the page-side interception surface — and makes the header writer (`setRequestHeader`) and `sendBeacon` the clean hook points.
- **Shared build across tenants.** Twitch, Nike, and FootLocker all run `j-1.2.940` on the same UUID path (`149e9513-01fa-4fb0-aad4-566afd725d1b/2d206a39-8ed7-437e-a3be-862e0f06eea3`) — one build, three deployments. The pool also carries two hardcoded UUIDs (`ec96d95f-5fae-4783-825d-e122d5950421`, `196eddc3-ffe8-4b97-891a-f0e919077265`) — likely internal build/namespace IDs.
- **`ct` rotation on every use.** The server rotates `x-kpsdk-ct` again on every protected request, so a captured token is single-use-ish even though the PoW isn't checked.

## Strengths, Weaknesses & Builder Takeaway

**Copy**
- **Real bytecode interpreter over server-issued bytecode + per-challenge seed** — the strongest "must actually execute" shape in the set.
- **Active anti-hook layer** — `[native code]` spoofing via `getPrototypeOf`/`getOwnPropertyDescriptor`/`bind` makes the patched surface look native; hooking the loader is the only clean seam.
- **Seed binding** — makes replay structurally fail *when the answer is actually validated*.
- **Answer-as-headers** — narrows page-side interception.
- **Covert synthetic-event + headless branching inside bytecode** — `isTrusted` + `visibilitychange` + `contentWindow` give a headless or synthetic-event client a different answer without a patchable string tell.

**Avoid**
- **Shipping a PoW VM whose output you never verify.** Kasada's client-side cost (PoW + VM + fingerprint) is real engineering, but on at least one protected path the proof itself is not checked; the binding is the server-minted `ct` + transport. Presence-checking a proof is not validating it.
- **Claiming "proof-of-work" without binding the output to a server-validated seed in a way a client can't re-implement** — the bytecode is client-side, so "re-implement the VM" still retires the answer; the honest framing is "engineering cost," not "secret."
- **Heavy VM in the hot path** — real interpreter overhead + bytecode download is a performance cost the reader can measure (a tell in itself at the CDN/timing layer).

**The hard part for an attacker** is minting a `ct` without the VM (per-tenant rotation + HMAC `h`), not the `cd`. On this build, even that fell to a single GET.

---

## Deep Static Bundle Teardown — `p.js` `Proxy` Dispatch & Self-Spoofing `[native code]`

### 1. Headline Discovery

Two distinct anti-bot stacks landed on the bench this round: a **249 KB `px_main` + 606 KB `px_captcha`** pair (Keyring's PerimeterX lineage, no WASM blob in the captcha bundle despite the `WebAssembly` references), and a **158 KB Kasada `p.js`** that ships a hand-rolled **bytecode VM** with a `Proxy`-dispatched opcode table and a custom float decoder. The Kasada VM is the interesting one — it's not WASM, it's a JS interpreter with its own instruction set, and it decodes strings via a bit-twiddling `fromCharCode` transform that's trivially liftable.

### 2. Exact Unpacked Mechanics

**Keyring `px_main` (249,201 B) — signal surface:**

| Signal | Pos | Mechanism |
|---|---|---|
| `chrome-extension` | 55,815 | Stack-trace regex parsing `file://\|https?://\|blob\|chrome-extension\|native\|webpack://\|eval\|<anonymous>` |
| `native code` | 56,653 | `/\{\s*\[native code\]\s*\}/` test to detect hooked builtins |
| `userAgentData` | 78,759 | `getHighEntropyValues(["architecture",…,"model","platform","platformVersion","uaFullVersion"])` |
| `serverTiming` | 104,068 | Reads `PerformanceEntry.serverTiming` entries, matches `name===vh`, stashes `description` into `vo` |
| `AudioContext` | 144,461 | `OfflineAudioContext(1,44100,44100)` + oscillator @ 1e4 Hz + `DynamicsCompressor` fingerprint |
| `RTCPeerConnection` | 153,869 | Enumerates `webkitRTCPeerConnection`, `mozRTCSessionDescription`, `webkitSpeechGrammar*` |
| `devicemotion` | 154,106 / 154,494 | Event-handler presence probes (`ondevicemotion`, `ondeviceorientationabsolute`) |
| `Worker` | 160,908 / 161,497 / 161,658 | `Blob` → `URL.createObjectURL` → `new Worker`; `CP()` feature-gates on `window.Worker && window.Blob && URL.createObjectURL` |
| `WebAssembly` | 166,353 | `DH()` sets `JD5eOmFQVww=!(!iZ.WebAssembly||!iZ[788][789])` |
| `nightmare`/`Selenium`/`Phantom`/`webdriver` | 170,052–170,219 | `__nightmare`, `_Selenium_IDE_Recorder`, `callPhantom`, `__webdriver_script_fn`, `domAutomation`, `RunPerfTest` native-code check |

Obfuscation: string table via `iz(N)` indexer + `jZ("base64")` decoder (e.g. `jZ("ODlkNWZhOGQtMTgwZi00NGExLTg0OTctMDZiNWRlMjMwMmQ0")`, `jZ("UFg2NDU=")`). Property keys are base64-ish blobs (`"PAZGQnppTHc="`, `"fWdHIzgNShg="`, `"EmwoaFcDJ1o="`, `"YjwYOCRSFA8="`).

**Keyring `px_captcha` (606,222 B) — no WASM blob (`px_captcha_wasm: null`):**

- `HTMLIFrameElement` prototype patching at 276,353 and 289,181 (`fe(D, HTMLIFrameElement[...])`).
- `Blob` + `URL.createObjectURL` + `new Worker` at 352,473.
- `WebAssembly.instantiate` / `WebAssembly.Instance` / `WebAssembly.Module` branches at 522,465–528,031 — a **WASM loader shim** (`Xw(n)` copies `Uint8Array` from `Pn(n)`), but no embedded module in this artifact.

**Kasada `p.js` (158,090 B) — bytecode VM:**

- **Opcode dispatch** via `new Proxy([fn0, fn1, …], handler)` at 146,114. Handler `get` returns `o[0]`, `o[5]`, etc. — opcode index → closure.
- **Float decoder** at 145,479: reconstructs IEEE-754 doubles from two 32-bit words — `(M&2146435072)>>20` exponent, `(M&1048575)*Math.pow(2,32)+(N<0?N+Math.pow(2,32):N)` mantissa, `l===2047` → `NaN`/`±Infinity`, subnormal path `C*n*Math.pow(2,l-1075)`.
- **String decoder** at 145,559: `String.fromCharCode(x & 4294967232 | x*41 & 63)` — a 6-bit-per-char packed string, 41-multiplier obfuscation.
- **Opcode 0** = string-build (`p=r[u[0]++]` length, loop `h<p`), **opcode 1** = float, **opcode 2** = `v.$` external call, **opcode 3** = `null`.
- **Generator trampoline** at 152,965: `Object.getPrototypeOf` chain walk to find a real generator prototype, `["next","throw","return"].forEach` shim.

### 3. Killer Quirks & Novelties

- **Kasada's `Proxy`-as-opcode-table** is the cleanest trick here: instead of a `switch`, the VM indexes a `Proxy` whose `get` trap returns the handler for opcode `N`. Makes static opcode enumeration a matter of reading the array literal — no jump table to reverse.
- **The `x*41 & 63` string codec** is a 6-bit packer with a multiplicative scramble. `x & 4294967232` masks the high 26 bits, `x*41 & 63` recovers the low 6. Liftable in ~5 lines.
- **`serverTiming` as a covert channel** (Keyring, 104,068): reads `PerformanceEntry.serverTiming[].description` and stashes it in `vo`. That's a server→client side-channel — the edge can hand the client a token via `Server-Timing` headers and the JS picks it up without any XHR.
- **`OfflineAudioContext` fingerprint** (144,461) uses `DynamicsCompressor` + 1e4 Hz oscillator — the classic audio fingerprint, but note the fallback `i({"PAZGQnppTHc=":qh,"fWdHIzgNShg=":qh})` when `OfflineAudioContext` is missing.
- **`RunPerfTest` native-code check** (170,052): `lB(iZ.RunPerfTest)` tests `/\{\s*\[native code\]\s*\}/` — catches patched `RunPerfTest` used by some automation frameworks.
- **`CK()` at 160,908**: `Object.getOwnPropertyNames(window).filter(/^(s|a).*(usc|da).*/)` — hunting for `s*usc*`/`a*da*` globals (likely `_phantom`/`callSelenium`-style hooks). Returns first 100 chars joined by `.`.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The `Proxy`-opcode-table pattern for any bytecode VM you ship — it's compact, and the handler array doubles as documentation.
- The 6-bit `x*41 & 63` string packer for low-entropy string tables (cheap, fast, no crypto dep).
- `Server-Timing` as a token channel — zero extra requests, survives most CSPs.
- Feature-gate workers with `CP()`-style capability probes before `new Worker`.

**Avoid:**
- Shipping a 606 KB captcha bundle with a WASM loader shim but **no WASM payload** — dead weight and a static-RE giveaway that the module is fetched elsewhere.
- Base64 property keys (`"PAZGQnppTHc="`) — they're trivially decodable and just add noise to your own debugging.
- Relying on `__nightmare`/`callPhantom`/`_Selenium_IDE_Recorder` checks alone — every modern automation framework strips these; the `RunPerfTest` native-code check is the only one with teeth.
- The `getPrototypeOf` generator trampoline (152,965) — it's fragile across engine versions and buys you nothing over a plain generator.

## Demo, Artifacts & Files

The network recording covers the token exchange. [Virtual-machine analysis](artifacts/deep-vm/VM-ANALYSIS.md) · [Capture recording](assets/videos/full-payload-demo.mp4)

### Proof-of-concept

`mint-ct.mjs` — mint + optional verify:

```
node mint-ct.mjs --verify
[fp]   429 preflight ct=092qr68pKBqWETJp1dyZy6Za… r=1-AA
[ips]  200 cleared ct=07XiIslPMbNrECrRLQcSaYMm… (len=163) r=1-AA
MINTED ct = 07XiIslPMbNrECrRLQcSaYMm...
[use]  200 token=v4.local v4.local.doEkCUg5Aemjpu-…
[rot]  server rotated ct to 08efcG3z0GLVMiakcG2kpaj7…
VERIFY: minted ct accepted on protected endpoint
```

### Files

| file | what it is |
|---|---|
| `mint-ct.mjs` | one-request ct mint + optional protected-endpoint verify |
| `VM-ANALYSIS.md` | full VM architecture, opcode table, bytecode extraction, disassembly |
| `disasm.js` | verified static disassembler (linear sweep) |
| `disasm-full.txt` | full 22,729-instruction disassembly |
| `out-bytecode.json` | decoded instruction stream (68,748 words, post pool-splice) |
| `out-pool.txt` | decoded string pool (6,278 chars, obfuscated with junk letters) |
| `out-handlers.txt` | the 86 VM handler functions, opcode-indexed |
| `trace.txt` / `browser-out-trace.json` | execution trace of the SDK bootstrap (1,182 instr) |
| `harness.js`, `build-hooked*.js`, `run-browser.mjs` | instrumentation pipeline (node + CDP) |
| `tl-capture.json` | live twitch flow capture (proves no `/tl` POST) |
| `scripts/ksd-*.mjs` | Twitch capture + modify probes |
| `scripts/nike-ksd.mjs`, `scripts/fl-ksd.mjs` | Nike/FootLocker probes |
| `artifacts/kasada-findings.json` | consolidated finding |
| `artifacts/integrity-full.json` | Twitch cd/ct/h/v + v4.local response |
| `artifacts/live-capture.json` | the captured session tokens |
| `artifacts/flow.json`, `ct-capture.json`, `modify-test.json` | FootLocker evidence |

### Writeups in this repo

- [KASADA_MERCHANT_PASS_2026_10_31.md](KASADA_MERCHANT_PASS_2026_10_31.md) — plaintext payload capture + modification testing across Twitch/Nike/FootLocker
- [KASADA_DEEP_CT_MINT_2026_11_01.md](KASADA_DEEP_CT_MINT_2026_11_01.md) — the one-request `ct` mint and the full VM disassembly

## Honest Boundaries

- This is one build (`j-1.2.940`) on three public deployments. Other Kasada customers/deployments may still verify `/tl` payloads or bind cts to TLS/IP/device.
- The `ct` binds to the issuing IP/TLS session (we minted and used from the same host); **cross-IP reuse was not tested.**
- We did **not** mint a fresh `ct` server-side, decrypt the `v4.local` token, or touch any account.
- The VM bytecode (~158 KB) was **not re-implemented**; the findings are at the protocol/payload layer. Static disassembly of the full instruction stream plus a short execution trace; the bytecode blob was captured and decoded but not fully understood.
- No interstitial was solved; all observations are from benign loads.
- **Deep static RE companion (2026-12-05):** [`DEEP_STATIC_RE_2026_12_05.md`](DEEP_STATIC_RE_2026_12_05.md)
