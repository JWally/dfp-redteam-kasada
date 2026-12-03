# Kasada browser integrity study

The exercise covered Kasada’s SDK on Twitch, Nike and Foot Locker. The detailed token exchange below comes from the Twitch run. [Deployment study](KASADA_MERCHANT_PASS_2026_10_31.md) · [Token exchange](KASADA_DEEP_CT_MINT_2026_11_01.md)

## Browser and service observations

| Observation | Evidence |
| --- | --- |
| Browser request | The client reported proof-of-work data as readable JSON. |
| Session state | A server response supplied the session token. A later response rotated it. |
| Integrity response | The Twitch endpoint returned HTTP 200 and a fresh `v4.local` token. The run ended before a protected application action used it. |

A separate code review identified the SDK’s virtual machine and documented its instruction set. The network recording covers the token exchange. [Virtual-machine analysis](artifacts/deep-vm/VM-ANALYSIS.md) · [Capture recording](assets/videos/full-payload-demo.mp4)
