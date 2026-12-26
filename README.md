# Dream Archive & Journal

A browser-based dream archive and journal featuring curated literary works, private journal entries, live local search, and optional AI dream analysis.

## Features

- Daily dream spotlight with previous/next browsing and one-click theme search.
- Search and sort the local dream archive.
- Search YouTube videos and music/audio by keyword, ordered by view count.
- Save private journal entries and favorites in local storage, or optionally sync with Firebase.
- Analyze dreams with Gemini using the server-side `/api/analyze` endpoint.
- Install the app as a PWA.

## Run locally

Requires Node.js 22 or newer. Run the dependency-free local server. In PowerShell, set the API key(s) in the same terminal before starting it:

```powershell
$env:GEMINI_API_KEY = "your-gemini-api-key"
$env:YOUTUBE_API_KEY = "your-youtube-data-api-key"
node .\dev-server.mjs
```

Then open `http://127.0.0.1:3000`. Keep the keys in environment variables; do not put them in frontend code or commit them. Gemini analysis requires `GEMINI_API_KEY`. YouTube search requires `YOUTUBE_API_KEY`.

## Deploy to Vercel

1. Deploy this folder to Vercel.
2. To enable online YouTube search, enable **YouTube Data API v3** in a Google Cloud project and add `YOUTUBE_API_KEY` in Vercel Project Settings → Environment Variables.
3. To enable Gemini dream analysis, add `GEMINI_API_KEY` in the same environment variables settings.
4. Redeploy after setting or changing environment variables.

YouTube search returns up to 12 results per query. The **Music / audio** filter uses YouTube's Music category; the **Videos & music/audio** option includes all video results. Results link to YouTube for playback. API usage is subject to Google's YouTube Data API quota.

Open the deployed HTTPS URL on a phone and use the browser's **Add to Home Screen** / **Install app** option to install the PWA.

## Project structure

```text
DreamArchiveApp/
├── index.html
├── manifest.json
├── icon-192.png
├── icon-512.png
├── api/
│   ├── analyze.js
│   └── search.js
└── dev-server.mjs
```
