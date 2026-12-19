# Prezmi.dev

Professional site for Prezmi Games. Static, no build step.

## Pages
- Games tab: ENCIRCLE and VIGIL, play links, OpenGame pages, Game Jam 1 support section.
- Other Projects tab: PlusWise (pluswise.co.uk).
- Support tab: play on OpenGame, share, follow Instagram @prezmigames.

## Deploy to Cloudflare Pages
Domain prezmi.dev is on Cloudflare. Login with the 05 Gmail account.

Option A, dashboard upload:
1. Cloudflare dashboard, Workers and Pages, Create, Pages, Upload assets.
2. Project name prezmi-dev. Upload this folder (index.html plus assets).
3. Project, Custom domains, add prezmi.dev and www.prezmi.dev.

Option B, wrangler CLI after login:
```
npx wrangler login
npx wrangler pages deploy . --project-name prezmi-dev
```
Then add the custom domain in the dashboard as above.

Do not upload qa screenshots or this README if a clean bundle is wanted.
Keep index.html, assets, wrangler.toml.
