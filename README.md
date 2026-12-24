# J.A.R.V.I.S. iPhone PWA

A voice-first, blue holographic assistant interface. The static PWA is hosted on GitHub Pages; the private AI API runs separately as a Cloudflare Worker.

## What works / platform limits
- Adds to the iPhone Home Screen from Safari and opens in standalone mode.
- Requests speech recognition when opened; browser support and microphone permission vary.
- Detects “Hey Jarvis” while the page is open and speech recognition is active.
- Speaks answers using an available English (UK) system voice.
- Does **not** run an always-on microphone in the background, work while the phone is locked, or replace Siri. iOS may require a user gesture or stop recognition; this cannot be overridden by a website.
- API keys are stored as Cloudflare Worker secrets, never in browser JavaScript.

## 1. Publish the website with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish. The site URL will be shown on that page, usually https://dhdbdbnsdn.github.io/jarvis/.

## 2. Deploy the AI backend (Cloudflare Worker)
You need a Cloudflare account and Node.js/npm on a computer.
1. Install Wrangler: `npm install -g wrangler`
2. In this repository folder, run `wrangler login`.
3. Deploy: `wrangler deploy`
4. Add your API key as a secret: `wrangler secret put OPENAI_API_KEY`
5. Optional web research: `wrangler secret put TAVILY_API_KEY` (get a key from Tavily). Without it, JARVIS still answers conversationally but does not perform web searches.
6. Optional model setting: `wrangler secret put OPENAI_MODEL` (default is `gpt-4o-mini`).

Wrangler prints a Worker URL such as `https://jarvis-ai-api.your-subdomain.workers.dev`.

## 3. Connect frontend to backend
Edit the `API_URL` constant near the top of `app.js` and replace the placeholder with your exact Worker endpoint plus `/api/chat`, e.g. `https://jarvis-ai-api.your-subdomain.workers.dev` (the worker accepts POST at its root; use the exact worker URL without /api/chat). Commit the change. The frontend automatically uses the configured endpoint.

## 4. Add to iPhone Home Screen
1. Open the published GitHub Pages URL in Safari.
2. Tap Share → Add to Home Screen → Add.
3. Launch JARVIS from the new Home Screen icon.
4. Allow microphone access if Safari prompts. Keep the page open and the phone unlocked for wake-word listening.

## Troubleshooting
- If voice recognition is unavailable in your iOS browser, the visual interface still loads, but hands-free wake-word support will not work there.
- The AI response service requires an OpenAI API key and may incur usage charges. Tavily search is optional and may have separate limits/pricing.
- GitHub Pages hosts only the static frontend; it does not run `worker.js`.
