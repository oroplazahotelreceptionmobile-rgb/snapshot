# ClipMuse — AI Video Caption Studio

A responsive static website that turns a short video into three social captions using Google's Gemini API.

## Run locally
Open `index.html` in a modern browser, add your Gemini API key from https://aistudio.google.com/app/apikey, then upload an MP4, MOV, or WEBM file.

## Publish free with GitHub Pages
1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**, then Save.
5. Wait for deployment. GitHub Pages will show the public URL in the Pages settings.

## AI and privacy notes
- The browser calls the Gemini Developer API directly; there is no paid server or backend in this project.
- Each visitor supplies their own Gemini API key. Keys are stored in that visitor's browser (localStorage by default, or sessionStorage when the remember option is unchecked).
- Video bytes are sent directly from the browser to Google's API; ClipMuse does not run a video-upload server.
- Never hard-code a private API key into this public repository. A browser-only public site cannot keep a shared API key secret.
- Free availability, supported models, quotas and rate limits are controlled by Google and may change. A free API key does not mean unlimited use.
- The app currently calls `gemini-3.5-flash-lite`; check Google's model documentation if this model ID changes.

## Current limits
- UI upload limit: 18 MB.
- Supported types: MP4, MOV, WEBM.
- Generates three caption options with copy and download actions.
- Does not publish to social media automatically.

The complete app is in `index.html`; no build step is required.
