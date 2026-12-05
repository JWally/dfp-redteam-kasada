# Deep Static Bundle Teardown (2026-12-05)

> Companion static-RE pass over the local production JS/WASM bundles captured in this repository. Back to [README.md](README.md) · [Field Atlas](https://github.com/JWally/dfp-redteam-index/blob/main/guides/DEEP_BUNDLE_TEARDOWNS.md).

# 07_human_and_kasada — Deep Static RE Teardown

## 1. Headline Discovery

Two distinct anti-bot stacks landed on the bench this round: a **249 KB `px_main` + 606 KB `px_captcha`** pair (Keyring's PerimeterX lineage, no WASM blob in the captcha bundle despite the `WebAssembly` references), and a **158 KB Kasada `p.js`** that ships a hand-rolled **bytecode VM** with a `Proxy`-dispatched opcode table and a custom float decoder. The Kasada VM is the interesting one — it's not WASM, it's a JS interpreter with its own instruction set, and it decodes strings via a bit-twiddling `fromCharCode` transform that's trivially liftable.

## 2. Exact Unpacked Mechanics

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

## 3. Killer Quirks & Novelties

- **Kasada's `Proxy`-as-opcode-table** is the cleanest trick here: instead of a `switch`, the VM indexes a `Proxy` whose `get` trap returns the handler for opcode `N`. Makes static opcode enumeration a matter of reading the array literal — no jump table to reverse.
- **The `x*41 & 63` string codec** is a 6-bit packer with a multiplicative scramble. `x & 4294967232` masks the high 26 bits, `x*41 & 63` recovers the low 6. Liftable in ~5 lines.
- **`serverTiming` as a covert channel** (Keyring, 104,068): reads `PerformanceEntry.serverTiming[].description` and stashes it in `vo`. That's a server→client side-channel — the edge can hand the client a token via `Server-Timing` headers and the JS picks it up without any XHR.
- **`OfflineAudioContext` fingerprint** (144,461) uses `DynamicsCompressor` + 1e4 Hz oscillator — the classic audio fingerprint, but note the fallback `i({"PAZGQnppTHc=":qh,"fWdHIzgNShg=":qh})` when `OfflineAudioContext` is missing.
- **`RunPerfTest` native-code check** (170,052): `lB(iZ.RunPerfTest)` tests `/\{\s*\[native code\]\s*\}/` — catches patched `RunPerfTest` used by some automation frameworks.
- **`CK()` at 160,908**: `Object.getOwnPropertyNames(window).filter(/^(s|a).*(usc|da).*/)` — hunting for `s*usc*`/`a*da*` globals (likely `_phantom`/`callSelenium`-style hooks). Returns first 100 chars joined by `.`.

## 4. Builder Takeaway (Copy vs. Avoid)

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
