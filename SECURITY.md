# Security

- This repository contains a static site only. It holds no API keys, tokens or passwords, and none must ever be committed.
- `WEBHOOK_URL` in `index.html` is intentionally empty. A webhook URL placed in client-side code is public to every visitor. If you connect a form endpoint, put it behind a serverless function or proxy that keeps the real URL and any key in the host's environment variables, and add that host to `connect-src` in `_headers`.
- `.gitignore` blocks `.env`, key and certificate files. Turn on GitHub secret scanning and push protection in the repo settings.
- `_headers` sets a strict CSP and security headers (works on Netlify and Cloudflare Pages; on GitHub Pages set them at the CDN instead).
- Report issues to hello@aureliandigital.gr.
