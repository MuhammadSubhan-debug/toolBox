# ToolNest

Everything lives inside the `web/` folder: pages, `style.css`, `app.js`, `images/` (logo, favicon, share image), `audio/` (done sound) and `server/`.

## Run locally
- Just double-click `web/index.html`. All tools work except the YouTube downloader.
- Full site: install Node 18+, then `cd web && npm start` and open http://localhost:3000

## YouTube downloader (needs a server)
Install `yt-dlp` and `ffmpeg` on the server, then run `npm start`. Only use it for videos you own or have permission to download. Downloading other videos can break YouTube Terms of Service and copyright law, and AdSense may reject a site that offers it.

## Before going live
1. The domain is set to `https://toolora-kit.netlify.app`. If you add a custom domain later, find and replace it in all files.
2. Replace the contact lines in `about.html` and `privacy-policy.html`.
3. Static hosting (Netlify, no YouTube tool): deploy the `web/` folder as is. It already contains `images/` and `audio/`.
4. Submit `sitemap.xml` in Google Search Console.
