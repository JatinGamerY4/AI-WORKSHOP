# Studio AI — Cloud GPU setup

This package changes all AI inference from the visitor's device to one shared Lightning AI GPU backend:

- **Background Remover:** `rembg` + IS-Net general-use model → transparent PNG.
- **AI UHD:** `Real-ESRGAN_x4plus` → 4K PNG (longest side 3,840 px; aspect ratio preserved).
- **MP3 Isolator:** HTDemucs → two stems (Music + Vocals) or four stems (Vocals, Drums, Bass, Other Instruments).

Audio decoding for waveform display/playback remains in the browser. AI inference itself runs on the cloud GPU.

## Selected free services

- **Lightning AI Free:** one shared GPU server, using a T4 16 GB GPU to maximize the listed free GPU hours. Its current pricing page shows up to 30 promotional credits; the registration grant is 5 credits and the additional 25 may require adding a payment card. Do not add a card if you want to avoid billing risk. Free credits are finite and can change.
- **Cloudflare Workers Free:** gateway/proxy only, not AI compute. Current free limits show 100,000 requests/day and 100 MB incoming body limit. This package caps image uploads at 40 MB and audio at 80 MB.
- **Cloudflare Turnstile Free:** protects public job creation from automated abuse. Its site-verification secret remains on the Worker, never in the HTML.

The backend is deliberately configured with `REQUIRE_CUDA=true`: if the GPU is not available, it rejects new jobs instead of silently running heavy inference on CPU. No paid fallback or auto top-up is coded into this package.

## 1. Lightning AI backend

1. Sign in to Lightning AI and create a Free Studio. Choose **Python 3.11** and a **T4 GPU** (16 GB VRAM).
2. Upload the `backend` folder to the Studio.
3. Open the Studio terminal and run:

   ```bash
   sudo apt-get update
   sudo apt-get install -y ffmpeg
   cd backend
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

4. Generate a long random secret on your own computer (Python is available on Windows/macOS/Linux):

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(48))"
   ```

   Save the value. Set it as the Lightning Studio environment variable **`STUDIO_BACKEND_SECRET`**. Also set:

   ```text
   REQUIRE_CUDA=true
   PORT=8000
   ```

   Never paste this secret into `index.html` or GitHub.

5. Run the API on port 8000:

   ```bash
   cd backend
   bash start.sh
   ```

6. In Lightning AI, install/use the **API Builder** plugin and expose port **8000** as a public API. Enable **serverless / auto-start** so the Studio can sleep while idle and wake when requests arrive. Copy the public API base URL. The API app itself validates `X-Studio-Backend-Key`; the secret is injected by the Cloudflare Worker.
7. Check that the Studio has GPU access and `/health` returns `gpu_available: true` when accessed through the Worker after deployment.

**Free-credit safety:** Lightning's Free GPU time is credit-based. Do not enable paid auto top-up or add a payment card unless you consciously accept the billing terms. When credits are exhausted the GPU service may stop; the site will show a service-unavailable message rather than falling back to local AI or CPU inference.

## 2. Cloudflare Turnstile

1. In Cloudflare Dashboard, open Turnstile and create a widget.
2. Add the hostname of your GitHub Pages site (for example, `YOUR-USERNAME.github.io`).
3. Copy both values:
   - **Site Key** — public; it goes in `index.html`.
   - **Secret Key** — private; it goes into the Worker secret below.

## 3. Cloudflare Worker gateway

1. Install Node.js and Wrangler, then log in:

   ```bash
   npm install -g wrangler
   wrangler login
   ```

2. Open `cloudflare/wrangler.toml` and replace:
   - `ALLOWED_ORIGIN` with only your GitHub Pages origin, e.g. `https://YOUR-USERNAME.github.io` (no repo path and no trailing slash).
   - `LIGHTNING_API_URL` with the Lightning API Builder public base URL (no trailing slash).

3. From the `cloudflare` folder, save the two private secrets:

   ```bash
   wrangler secret put TURNSTILE_SECRET
   wrangler secret put STUDIO_BACKEND_SECRET
   ```

   Paste the Turnstile **Secret Key** for the first prompt and the exact same random string you set as Lightning's `STUDIO_BACKEND_SECRET` for the second prompt.

4. Deploy:

   ```bash
   wrangler deploy
   ```

   Wrangler prints a URL similar to `https://studio-ai-cloud-gateway.YOUR-SUBDOMAIN.workers.dev`.

## 4. Connect the GitHub Pages HTML

Open `index.html` and find the two constants near the top of its module script:

```js
const CLOUD_GATEWAY_URL = 'https://YOUR-CLOUDFLARE-WORKER.workers.dev';
const TURNSTILE_SITE_KEY = 'YOUR_TURNSTILE_SITE_KEY';
```

Replace them with the deployed Worker URL and the Turnstile **Site Key**. Do not add either secret key here. Commit the complete `index.html` to your GitHub Pages repository.

## 5. Test

1. Visit the deployed website and open each tool.
2. Test Background Remover with a small JPG first.
3. Test AI UHD with a small image first. The first cloud request may wait while the Studio wakes and downloads/caches model weights.
4. Test two-stem audio, then four-stem audio with a short WAV/MP3.
5. Confirm that the output downloads and the synchronized player works.

## Operational limits in this package

- Background-removal/upscaler image upload: max 40 MB and 25 megapixels.
- Audio upload: max 80 MB and 15 minutes.
- One GPU inference runs at a time; up to three total jobs may be queued/processing. This protects the T4 from overlapping model loads.
- Completed results are removed after the browser fetches them. Unfetched jobs expire after 30 minutes.
- Audio stems are delivered as 16-bit PCM WAV. The browser decodes them only for waveform visualization and synchronized preview; all separation is cloud-side.
- Cloud processing means files leave the visitor's device and are sent to Lightning AI. Do not upload sensitive/private files unless you are comfortable with this.

## Included files

- `index.html` — full GitHub Pages frontend; all three AI tools call the Cloudflare gateway.
- `backend/app.py` — FastAPI job API and three cloud inference paths.
- `backend/requirements.txt` — pinned CUDA-enabled PyTorch stack and AI packages.
- `backend/start.sh` — API start command.
- `cloudflare/worker.js` — Turnstile verification, origin checks and secret injection.
- `cloudflare/wrangler.toml` — Worker configuration template.

## Important status

This is deployment-ready source, not a live deployed cloud service. I cannot create the Lightning AI Studio, Cloudflare Worker, Turnstile widget, or billing settings inside your accounts from this chat. The HTML remains in configuration mode until you complete the account setup and replace the two public constants. I have syntax-checked the JavaScript and Python files, but have not run GPU inference on your Lightning account.
