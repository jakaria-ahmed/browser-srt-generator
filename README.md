# LocalSRT — Browser-Based AI SRT Generator (Netlify & Vercel Ready)

**LocalSRT** is a 100% browser-based, static web application that converts audio into UTF-8 `.srt` subtitles for **Bengali (বাংলা)** and **English**—with **zero backend**, **zero paid APIs**, and **zero audio uploads**.

All audio decoding and Whisper AI speech recognition run locally inside your browser using a dedicated **Web Worker** powered by **WebAssembly (WASM SIMD)** and optional **WebGPU** acceleration with automatic CPU/WASM fallback.

---

## Architecture Note: Whisper Engine Choice

This project uses **`@huggingface/transformers` (Transformers.js v3)** backed by **ONNX Runtime Web (WASM SIMD + optional WebGPU)** with official quantized multilingual Whisper ONNX weights (`onnx-community/whisper-small`, `onnx-community/whisper-base`, `onnx-community/whisper-tiny`).

Why ONNX Runtime Web WASM instead of self-compiled `whisper.cpp` WASM?
- Self-compiled `whisper.cpp` WASM requires installing Emscripten locally and shipping custom-compiled `.wasm` binaries that often fail across browser COOP/COEP configurations or lack reliable multilingual word-level timestamp alignment in static hosting.
- `@huggingface/transformers` bundles tested WASM SIMD binaries during `npm run build`, supports true word-level timestamps (`return_timestamps: 'word'`) with transparent segment fallback, strictly enforces `task: 'transcribe'` (so Bengali is never silently translated to English), and caches models automatically in browser Cache Storage for offline reuse.

---

## Key Features

- **100% Static & Browser-Side**: Runs on Netlify or Vercel free tiers without server functions, databases, or API keys.
- **Bengali & English Support**: Multilingual Whisper models (Tiny, Base, Small) with auto-detection or manual language selection and proper Bengali Unicode (`।`, `?`, `!`) rendering.
- **Lazy Model Caching**: Models download once from Hugging Face on first use and are cached in browser Cache Storage. Delete cached models anytime in the **Model Manager**.
- **Audio Support**: Drag-and-drop or browse MP3, WAV, M4A, FLAC, OGG, AAC, and OPUS files. Decoded locally to 16 kHz mono PCM via Web Audio API.
- **Punctuation- & Pause-Aware Grouping**: Groups word-level timestamps using configurable min/max words (default 2–5), max characters, pause thresholds, and Bengali/English sentence boundaries (`।`, `.`, `?`, `!`). Never fabricates word timestamps silently.
- **Full Subtitle Editor**: Edit text and timestamps with validation, add/delete/split/merge/reorder subtitles, synchronized audio playback with click-to-seek and live active subtitle highlighting, and instant UTF-8 `.srt` export.
- **IndexedDB Project Storage**: Persistent local projects across browser restarts, plus portable `.localsrt.json` export/import with strict schema validation.

---

## Important Note on Production Build Output

Because this archive was packaged in a sandboxed environment without Node.js/npm, the pre-compiled `dist/` folder is **not** included in the ZIP. Both Netlify and Vercel automatically run `npm install && npm run build` when you deploy the repository, or you can run `npm install && npm run build` once on any machine with Node.js 20+ to generate `dist/`.

---

## Deploying to Netlify (Free Tier)

### Option A: Git Repository Deployment (Recommended — No Local Build Needed)
1. Extract `Browser-SRT-Generator-Netlify-Vercel.zip`.
2. Push the extracted folder to a GitHub, GitLab, or Bitbucket repository.
3. Log in to [Netlify](https://app.netlify.com/) and click **Add new site → Import an existing project**.
4. Select your repository. Netlify will automatically read `netlify.toml`:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
   - **Node version**: `20`
5. Click **Deploy site**.
6. Open the live HTTPS URL, upload a short Bengali or English audio clip, and run a test transcription.

### Option B: Manual Drag-and-Drop (`dist/` folder)
1. Extract the ZIP and open a terminal inside the folder.
2. Run:
   ```bash
   npm install
   npm run build
   ```
3. Open [Netlify Drop](https://app.netlify.com/drop) (or your site's **Deploys** tab).
4. Drag and drop the generated `dist/` folder onto Netlify.
5. Publish and test transcription in your browser. *(Note: `public/_redirects` is automatically copied into `dist/` for SPA routing; for full security headers, prefer Option A with `netlify.toml`.)*

---

## Deploying to Vercel (Free Tier)

1. Extract `Browser-SRT-Generator-Netlify-Vercel.zip` and push it to GitHub, GitLab, or Bitbucket.
2. Log in to [Vercel](https://vercel.com/) and click **Add New → Project**.
3. Import your repository. Vercel will automatically detect `vercel.json`:
   - **Framework Preset**: `Vite`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
4. Click **Deploy**.
5. Open the deployed `.vercel.app` URL and test Bengali/English transcription.

---

## Local Development

```bash
npm install
npm run dev
```
Open `http://localhost:5173`.

---

## Free Hosting & Browser Limitations

- **Hosting Bandwidth**: Netlify/Vercel only serve the small static frontend bundle (< 2 MB). Large AI model weights (~75–310 MB) are downloaded directly by the user's browser from Hugging Face and cached locally—they do **not** consume your Netlify/Vercel hosting bandwidth.
- **First-Time Internet Access**: Downloading a Whisper model requires an internet connection once. After caching, transcription works offline as long as browser site data is not cleared.
- **Browser Memory & Speed**: Whisper Small requires ~1.5 GB RAM in the browser tab. On phones or low-RAM laptops, use **Whisper Base** or **Whisper Tiny**.
- **IndexedDB & Cache Quotas**: Projects and cached models live in your current browser profile on your current device and domain. They do not sync across devices, and clearing browser site data will delete them. Always export important projects as `.localsrt.json` backups.
- **Browser Compatibility**: Best on modern Chromium (Chrome, Edge, Brave) and Firefox desktop browsers with WebAssembly SIMD enabled. Safari works with CPU/WASM but may have stricter tab memory limits for Whisper Small.

---

## Verifying File Integrity (`SHA256SUMS.txt`)

On Linux/macOS:
```bash
sha256sum -c SHA256SUMS.txt
```
On Windows PowerShell:
```powershell
Get-FileHash <filename> -Algorithm SHA256
```
> **Note**: SHA-256 verification confirms that files have not been altered or corrupted since packaging. A matching hash does **not** prove software is malware-free—always inspect source code and dependencies.
