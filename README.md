# AI Super Resolution Studio (Android PWA)

## Included
- Mobile-first installable web app shell
- Local image picker and preview
- Free public Hugging Face Spaces model link
- Portrait identity-preservation checklist and privacy warning

## Run on Android
1. Extract this ZIP.
2. Host the folder on any static HTTPS host (for example GitHub Pages or Cloudflare Pages), or run a local static server on a computer.
3. Open the HTTPS page in Chrome on Android.
4. Chrome menu → **Add to Home screen** / **Install app**.

## Cloud model
The app opens the public Hugging Face Space:
https://huggingface.co/spaces/Nick088/Real-ESRGAN_Pytorch

The Space is a third-party public model. Its queue, availability, limits, and interface can change. The app intentionally does not claim direct API upload integration because the endpoint input schema has not been verified in this build.

## Important portrait note
Real-ESRGAN is a general super-resolution model, not a strict face-identity lock. It may synthesize plausible detail. Always compare faces at 100% and retain the original.
