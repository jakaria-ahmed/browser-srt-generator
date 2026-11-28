# Security & Privacy Architecture

## Privacy Guarantees
- **Zero Audio Uploads**: Audio files are read via the browser `File` API and decoded locally with `AudioContext` / `OfflineAudioContext`. Audio buffers are transferred to a local Web Worker and never transmitted over the network.
- **No Backend / No API Keys**: The app is purely static HTML/JS/CSS. No server-side transcription functions, no paid AI APIs, and no user accounts exist.
- **No Tracking**: Zero analytics, zero advertising scripts, zero third-party telemetry, and zero cookies.

## Expected External Network Activity
1. Loading the static web application from your Netlify or Vercel domain.
2. Downloading open-source Whisper ONNX model files from Hugging Face (`https://huggingface.co`, `https://*.hf.co`) when a model is not yet cached locally.
3. Loading npm packages at build time (Netlify/Vercel build server or your local `npm install`).

## Frontend Hardening
- **No XSS / Unsafe HTML**: React escapes all rendered text by default. `dangerouslySetInnerHTML`, `eval()`, and `new Function()` are never used anywhere in the codebase.
- **Strict Import Validation (`src/utils/validation.ts`)**: Imported `.localsrt.json` files are capped at 10 MB, parsed with a prototype-pollution reviver (`__proto__`, `constructor`, `prototype` stripped), and validated field-by-field before saving to IndexedDB.
- **Security Headers (`netlify.toml` & `vercel.json`)**:
  - Restrictive `Content-Security-Policy` allowing `'self'`, `'wasm-unsafe-eval'` (required for WebAssembly compilation), `blob:` (for Web Workers & local audio playback), and Hugging Face model endpoints only.
  - `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: credentialless` to enable multi-threaded WASM SIMD (`SharedArrayBuffer`) while allowing CORS model fetches.
  - `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and restrictive `Permissions-Policy`.
- **Resource Protection**: Configurable audio file size limit (default 150 MB), single-job concurrency lock, explicit `URL.revokeObjectURL()` cleanup, `AudioContext.close()`, and Web Worker termination on cancel or unmount.

## Honest Limitations
No web application is 100% secure. Security also depends on your browser's WebAssembly sandbox, your operating system, your hosting provider's TLS configuration, and the integrity of upstream npm packages and Hugging Face model repositories.
