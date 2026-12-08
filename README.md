# TrackWare
1. Create a Cloudflare Worker in the dashboard, replace its code with worker/worker.js and deploy. Alternatively run `npx wrangler deploy` inside worker/.
2. Copy the Worker HTTPS URL into config.js (TRACKWARE_API).
3. Upload the contents of this folder to a public GitHub repository. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Optionally set ALLOWED_ORIGIN in Worker settings to your GitHub Pages origin, e.g. https://zitebit.github.io (no path).
5. Test /api/tracker on the Worker URL. The JSON should contain games and members. No credentials required. Roblox may restrict anonymous presence or other endpoints; hidden/offline/unavailable presence is intentionally Unknown. No location or activity history is stored. The frontend polls every 30 seconds; Worker cache is 30 seconds per edge location. Free quotas and upstream limits apply.
