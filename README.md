# ClipMuse Studio

ClipMuse Studio is a browser-based video-caption editor. The current implementation focuses on a practical first editing milestone: one source video, synchronized subtitle cues, subtitle design, a timeline, optional background audio, and local project files.

## Run it

Open `index.html` in a modern desktop browser, or publish the repository with GitHub Pages.

For AI transcription, add your own Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey) in **API settings**. The video is uploaded directly from the browser to Google's Gemini Files API. ClipMuse does not operate an application server.

## Editing features currently implemented

- Import MP4, MOV and WebM video files by file picker or drag and drop.
- Real speech transcription with timestamped subtitle segments through the Gemini API. Language options include English, Egyptian Arabic, Modern Standard Arabic, Italian, Spanish and French.
- Subtitle style gallery, animated entrances, proportional word-by-word highlighting and the **Editorial 2+1** composition. Word emphasis is currently estimated evenly across each cue; true word-level timestamps are future work.
- Freely drag subtitle blocks over the preview, resize the block, and adjust font, size, text/highlight/background colors, background opacity and outline.
- Edit every subtitle's text and start/end time directly in the cue list.
- Subtitle timeline with scrubbing, clip movement, edge trimming, splitting at the playhead, deletion, zoom, undo and redo.
- Video and optional background-audio lanes; one source video and one background audio file per project.
- Source in/out trim controls, preview speed, aspect-ratio canvas settings, and basic brightness / contrast / saturation adjustments.
- Import SRT and WebVTT; export SRT and WebVTT.
- Browser export renders the preview, color adjustments, subtitle animations and optional audio mix to WebM where MediaRecorder support is available.
- Save and reopen projects in browser IndexedDB. Project media stays on the device. Portable `.cproj` files contain subtitle data and settings, not embedded source media.

## Privacy and storage

Project files and selected media are stored locally in the browser when saved to IndexedDB. They are not synchronized to a cloud account. Clearing browser site data can remove locally saved projects, so keep original media and exported project files backed up.

For transcription, the selected video is sent directly to Google's Gemini Files API using the API key entered by the user. The API key is kept in local or session browser storage. Do not use a shared key in a public deployment. Google determines API quotas, eligibility, supported models and retention policies.

## Important limitations

This is an editor foundation, not yet a full Premiere / CapCut replacement.

- Gemini transcription requires a user-supplied API key and is subject to Google's current quota and terms. It is not an unlimited or guaranteed-free hosted AI service.
- Video export currently uses browser MediaRecorder and outputs WebM. MP4 encoding, selectable export codec/bitrate, 4K and guaranteed 60 FPS are not implemented. Background-audio mixing depends on browser media-capture support.
- The timeline currently provides a single source-video lane, a single optional audio lane and editable subtitle cues. Multi-clip video assembly, multiple independent audio tracks, transitions and keyframed effects remain future work.
- Audio processing is limited to source audio plus one optional music file and generated cue sounds. Dedicated noise reduction, voice isolation and waveform editing are not implemented.
- AI scene detection, silence removal, speech-based cutting, background removal and automatic reframing are not implemented.
- Browser memory, codec support, device performance and storage quota limit project size and export reliability. Desktop Chrome or Edge is recommended.

## Development roadmap

1. **Editing core:** strengthen clip-level video editing, timeline selection, snapping, multitrack audio, and reliable project recovery.
2. **Subtitle studio:** richer word-level timing, preset authoring, bilingual workflows and more flexible subtitle layout.
3. **Finishing tools:** transitions, color controls, audio processing, text/graphics and licensed asset library.
4. **Render pipeline:** MP4 output, configurable resolution/frame rate/quality, export progress and performance testing.
5. **Local AI:** optional self-hosted or in-browser speech recognition to reduce reliance on an external API. Model download size and device hardware requirements must be disclosed.

Contributions should preserve the local-first approach, label incomplete features honestly, and avoid shipping controls that do not perform their advertised action.
