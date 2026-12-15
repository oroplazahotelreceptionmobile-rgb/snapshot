# ClipMuse — AI Video Caption Studio

A responsive static website that turns a video into three social captions using Google's Gemini API.

## Run locally
Open `index.html` in a modern browser, add your Gemini API key from https://aistudio.google.com/app/apikey, then upload an MP4, MOV, or WEBM file.

## Publish free with GitHub Pages
1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**, then Save.
5. Wait for deployment. GitHub Pages will show the public URL in Pages settings.

## Large video uploads
- The app uses Google's resumable Gemini Files API upload flow instead of sending the entire video inline.
- UI maximum: **2 GB per file**, matching Google's documented per-file limit. Actual processing can still depend on video duration, codec, model context limits, account quotas and service availability.
- The app waits for Google's file state to become ACTIVE before asking the model to analyse it.
- The configured model is `gemini-3.8-flash`.
- Gemini API files are temporary (Google documents 48-hour retention); they are not stored by ClipMuse itself.

## AI and privacy notes
- The browser calls Google's API directly; there is no paid server or backend in this project.
- Each visitor supplies their own Gemini API key. Keys are stored in that visitor's browser (localStorage by default, or sessionStorage when the remember option is unchecked).
- Video bytes are uploaded directly from the browser to Google. ClipMuse does not run a video-upload server.
- Never hard-code a private API key into this public repository. A browser-only public site cannot keep a shared API key secret.
- Free availability, supported models, quotas and rate limits are controlled by Google and may change. A free API key does not mean unlimited use.

## Features
- Three distinct caption options with copy and download actions.
- Platform, tone, length and language controls.
- No build step or package installation required.
