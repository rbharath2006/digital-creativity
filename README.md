# Digital Creativity · Motion Studio

Turn photos and moving video into animated typography or particles in a 1280 × 720 landscape editor. Open `index.html` directly in a modern desktop browser or visit [Digital Creativity](https://digital-creativity.onrender.com/). No installation is required. The editor processes the selected files locally.

## Create a video

1. Drop a video or photo onto the preview. Video opens in **Full motion**, which converts the changing frames for the duration of the clip. **Still portrait** selects a sharp frame for a different effect. For photos, enter a length in seconds, including decimals.
2. Choose **Binary**, **ASCII**, **Name**, **Matrix** or **Dots** under **Style**. Name mode repeats the text you enter. Choose a preset colour, pick a custom colour, or use **Source** for the original hues.
3. In **Style → Lighting**, increase **Brightness** to bring out dark features, or raise **Intensity** for stronger lettering. **Bright** starts at 115% brightness and 140% intensity. **Original** restores both to 100%. These controls affect photos, video frames and exports while leaving captions unchanged. Adjust detail, contrast and threshold to taste. Rotate or drag the preview to reframe. **Fit** shows the whole source and **Fill** covers the stage. Double-click to toggle full screen.
4. Keep the original video audio, select **No sound**, or upload a local track. A shorter track repeats and a longer one stops at the end of the timeline. Volume affects preview and export.
5. In **Motion**, set the entrance and exit independently. Full motion starts without transitions so the first and last frames remain visible. Turn on **React to music** to adjust bass pulse, beat scatter and treble sparkle. The meter shows activity from the selected soundtrack.
6. Use **Caption** to set the text, font, position, size and fade. Clear the text to remove it. Drag the timeline to inspect a frame, then press Play to continue.
7. Select **Export video**. Recording starts at the beginning and runs for one pass. Keep the tab visible. Cancel discards the partial recording.

## Playback and export

The source video clock drives frame sampling, transitions and captions. The original audio plays from the same media element. A separate music track is checked against that clock and corrected when it drifts. A Web Audio analyser drives the visual effects. The output bus supplies the recording with the selected soundtrack.

The editor samples frames at the selected grid resolution and keeps the particle locations stable between frames. It uses WebGL 2 where available and falls back to Canvas 2D. Slow devices can skip frames during real-time conversion. Reduce Detail or disable music reactions if playback is uneven. Recording format depends on the browser's MediaRecorder support (WebM or MP4). Timing can vary by a few frames, and large exports use more memory.

## Deploy on Render

Create a Static Site from this repository and select `main`. Leave the root directory blank. Use `mkdir -p dist && cp index.html dist/` as the build command and `dist` as the publish directory. Only the standalone HTML file is published.
