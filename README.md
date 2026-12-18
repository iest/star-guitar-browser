# Star Guitar with live tab audio

Open index.html directly in desktop Chrome or Edge. The file fetches [genmon’s Window Seat](https://genmon.github.io/star-guitar/) at runtime. It needs an internet connection. No Python process, yt-dlp, extension, or Tailscale connection is needed.

1. Paste a YouTube link and select **Open**.
2. Select **Open on YouTube** and start playback with sound on.
3. Return to Star Guitar and select **Share tab audio**. Select the YouTube tab and enable tab audio in the browser picker.
4. Use **Stop sharing** to disconnect. The **YouTube** button hides and restores the panel.

The browser requires a fresh choice of tab each time. Capture starts with video and audio because the browser requires a video track. The app immediately stops the video track and uses the audio in Window Seat’s live analyser. The landscape reacts in real time. It cannot anticipate later beats or seek through a precomputed score. Use **Open audio** with a local file for full-track analysis.

On a static HTTPS host, **Copy link** shares a URL ending in `#yt=VIDEO_ID`. From disk, **Copy video URL** copies the YouTube address so it never shares a local file path. Direct audio links must allow cross-origin requests.

This integration depends on the published app’s module structure and cross-origin support. Upstream changes can require updates.
