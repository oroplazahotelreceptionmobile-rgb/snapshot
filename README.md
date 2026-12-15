# ClipMuse — AI Auto Subtitle Studio

ClipMuse transcribes spoken words in a video, creates timestamped subtitle segments, previews them in sync, and exports a new video with subtitles burned into the footage.

## Run locally
Open `index.html` in a modern desktop browser, add a Gemini API key from https://aistudio.google.com/app/apikey, then upload an MP4, MOV, or WEBM file.

## Publish with GitHub Pages
1. Open this repository's **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`, then Save.
4. Wait for GitHub Pages to publish the site.

## How it works
- The browser uploads the source video directly to Google's Gemini Files API (the UI limit is 2 GB; actual model and account limits still apply).
- Gemini is asked for actual spoken words with start/end timestamps, not a video description or social-media caption.
- The app displays synchronized subtitles over the preview video.
- **Export subtitled video** renders the video in the browser using Canvas + MediaRecorder, with subtitle text burned into the picture. Browser export currently produces WebM.
- An SRT subtitle file can also be downloaded for use in a video editor.
- Export works best in a recent desktop Chrome or Edge browser. If browser recording is unavailable, download the SRT file and add it in your preferred editor.

## API key and privacy
- Each visitor supplies their own Gemini API key. The key is stored in that visitor's browser (localStorage by default, or sessionStorage when remember is unchecked).
- Video uploads go directly from the browser to Google; ClipMuse has no application server.
- Do not put a private API key in this public repository. A browser-only public website cannot protect a shared key.
- Google controls API free-tier eligibility, quotas, supported models and retention. Free use is not unlimited.
- Uploaded Gemini Files API media is temporary; consult Google's current API documentation for retention details.

## Limitations
- The UI accepts MP4, MOV and WEBM up to 2 GB.
- Accuracy and timestamp precision depend on the source audio and model transcription.
- Very long clips may exceed model context, processing or free-tier limits.
- Exported video is WebM, not MP4.
