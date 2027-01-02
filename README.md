# Digital Creativity · Motion Studio

Turn photos and moving video into animated typography or particles in a local multi-track editor with exports up to 4K. Open `index.html` directly in a modern desktop browser or visit [Digital Creativity](https://digital-creativity.onrender.com/). No installation is required. The editor processes the selected files locally.

## Create a video

1. Drop a video or photo onto the preview. Video opens in **Full motion**, which converts the changing frames for the duration of the clip. **Still portrait** selects a sharp frame for a different effect. For photos, enter a length in seconds, including decimals.
2. Choose **Binary**, **ASCII**, **Name**, **Matrix** or **Dots** under **Style**. Name mode repeats the text you enter. Choose a preset colour, pick a custom colour, or use **Source** for the original hues.
3. In **Style → Lighting**, increase **Brightness** to bring out dark features, or raise **Intensity** for stronger lettering. **Bright** starts at 115% brightness and 140% intensity. **Original** restores both to 100%. These controls affect photos, video frames and exports while leaving captions unchanged. Adjust detail, contrast and threshold to taste. Rotate or drag the preview to reframe. **Fit** shows the whole source and **Fill** covers the stage. Double-click to toggle full screen.
4. Keep the original video audio, select **No sound**, or upload a local track. A shorter track repeats and a longer one stops at the end of the timeline. Volume affects preview and export.
5. In **Motion → Scene**, set the entrance and exit independently. Full motion starts without transitions so the first and last frames remain visible. In **Motion → Beat**, turn on **React to music** to adjust bass pulse, beat scatter and treble sparkle. The meter shows activity from the selected soundtrack.
6. Use **Caption** to set the text, font, position, size and fade. Clear the text to remove it. Drag the timeline to inspect a frame, then press Play to continue.
7. Choose a frame shape and resolution in the header. Select an export mode below the soundtrack, then press **Export video**. Keep the tab visible until the download is ready.

## Phase 4 creative editing

### Project looks

Open **Style** and choose Silver, Aurora, Ember, Terminal, Halftone or Spectrum. Each look changes the particle style, lighting, colour and glow for the whole project. You can adjust the controls afterwards. The label changes to **Custom** when the settings no longer match a preset. Looks preserve detail, framing, clip timing, cutout, captions and sound.

### Camera keyframes for photos and video

1. Select a clip, then open **Motion** and choose **Camera**. Use the clip slider to find your starting frame and press **Add keyframe**.
2. Move forward and change Zoom, Horizontal position, Vertical position or Opacity. The editor adds a keyframe at the new position automatically. For a simple push-in, try 100% zoom at the start and 135% at the end. Turn off **Slow zoom** under **Scene** if you want only your own camera movement.
3. Choose **Ease in and out**, **Linear** or **Hold**. Use the diamonds or arrows to select a keyframe. Adjust a slider to edit it, delete the selected keyframe or use **Clear keys** to start over on this clip.

The camera moves the particle subject. Captions and the replacement background stay fixed. Keys follow their clip, scale with its length and split with the clip. Each clip can have up to 500 keys. Save a project to keep looks and keys. Older projects open with no camera keys.

### Undo and redo

Use **Undo** or **Ctrl+Z** and **Redo** or **Ctrl+Shift+Z**. **Ctrl+Y** also works. On a Mac, use Command instead of Ctrl. Text and number inputs keep their own editing shortcuts. The editor remembers up to 30 changes in this session, with a smaller history for very large edits. Opening a project or starting a new sequence clears the history. Changing the playhead alone does not count as an edit.

### PNG snapshots

Choose the export resolution, move to a frame and click **PNG** beside the playback slider. Playback pauses at that frame. The editor downloads the rendered image with the current look, camera, effects and caption at full detail. Both photos and video frames are supported. The file name includes dimensions and project time in milliseconds.

## Edit a sequence

Select multiple photos and videos together, or use **+ Add clips** to append more. **Replace** changes the selected clip when you choose one file. The preview, time ruler and export all use one continuous timeline.

- **Media**. Click a clip to select it. Drag across the time ruler to scrub, or use the slider below the preview. Use the arrows to reorder the selected clip, **Split** to cut at the playhead or **Remove** to take it out of the project. Edits leave the original files unchanged.
- **Trim and speed**. In and Out are seconds in the original source. Enter them directly or move the playhead and use **Set in** or **Set out**. **Reset trim** restores the original range. Photos also have an adjustable length. Videos support 0.25x to 4x playback, including their original audio. For example, source seconds 2 through 8 at 2x take 3 seconds on the timeline.
- **Caption and Effect**. Each clip has one caption and one timed effect. Set their start and end in seconds relative to that clip. Try Wave, Prism, Punch in or Glitch. The regions move with the clip and scale with its duration. Split a clip to give different sections different captions or effects.
- **Music**. Upload one local track. Select Music in the timeline to set the start and end in project seconds. Audio in chooses the starting point within the song. A short track loops inside its region. Choose **Video + music** to mix both, **Video audio** for the original sound or **Uploaded music** for just the song.
- **Framing**. Keep the default 16:9 landscape format or choose 9:16, 1:1 or 4:5. Use Fit, zoom, drag or rotate to frame each source. Changing the format applies to the entire sequence. Style, lighting, AI settings, morph target, gestures and soundtrack are shared. Framing, transitions, captions and timed effects belong to individual clips.

## Save and reopen

**Save project** downloads a local `.dcproj` containing the original media, timeline, settings and playhead position. Use **Open project** or drop a single project file onto the editor to resume. Save the current project before opening another. Use **Export video** for a playable video.

**Privacy**. A project contains full originals, including trimmed-out footage and any source audio, uploaded music, morph target or background image. It can be large. Only share a project with someone who should receive those files. The browser must support the original media formats. Many large clips can exceed available memory or decoder limits.

## Motion for photos and video

Start with **Motion → Scene** to set the entrance and exit. Try **Rise** to assemble particles from below, **Disintegrate** for drifting dust, **Glitch** for shifting horizontal strips, **Hologram** for a cyan scan or **Iris** for a circular reveal. Adjust motion strength and transition length. Full motion video starts with both transitions off.

### Morph between two sources

1. Load the first photo or video. Under **Motion → Morph**, select **Choose morph target** and open a second photo or video. The editor matches nearby groups of particles and moves individual glyphs between the two sources.
2. Choose **There and back** to return to the first scene, **One way** to end on the target or **Manual mix** to hold a blend. Start and Finish are percentages of the full timeline. **Arc** curves the particle paths. Use **Fit target** or **Rotate target** to adjust the second file.
3. The media sequence sets the duration. Target video starts at timeline zero, runs muted at its original speed and loops if shorter. The soundtrack stays on the primary video or selected music. Both sources use the same style, enhancement and cutout settings, with independent face and mask tracking. Use **Remove** to release the second file.

### Sync to a beat

Under **Motion → Beat**, select **Detect** for original video audio or uploaded music. The analyser measures increases in energy across twelve frequency bands. It estimates tempo from recent beats. Raise sensitivity for quieter hits or lower it if it reacts too often. Irregular rhythms and slower devices can affect detection.

**Set BPM** follows the media timeline, even on silent clips and photos. Set the tempo and the first beat offset in milliseconds. Choose **Pulse**, **Ripple**, **Colour hit** or **All three**. Bass pulse, beat scatter and treble sparkle control the additional reactions. Switching off **React to music** leaves the sound playing.

### Interact with particles

Choose **Motion → Touch** and select **Repel**, **Attract** or **Vortex**. Move the mouse over the stage or drag a finger on the preview. Adjust radius and strength. Hold Shift while dragging to reframe or switch back to **Reframe**.

With **Remember movement** on, the editor samples your path during playback. Replay and export use that path at the same timeline positions. Live input overrides the saved movement in preview and real-time recording. Frame-by-frame export uses only the saved path. Clear the path with **Clear movement**. Loading a new primary source resets the path. Paths stay in memory until cleared or the page is closed.

Two moving sources, AI processing and 4K recording can be demanding together. If playback skips frames, reduce Detail, disable adaptive density or use a lower export resolution.

## Effects for photos and video

Open **Effects** for portrait detail and colour controls. Face enhancement and adaptive density start on. They work with or without Cutout. In Full motion, the detector and the detail map follow the current source frame. A still portrait uses the selected frame.

- **AI face enhancement** uses the embedded [Pico facefinder v6 model](https://github.com/nenadmarkus/pico/tree/6ed0feb156a66965b0383fa0e1f5cf2573239567/core) to locate faces. **Face strength** adjusts local contrast and lifts midtones within each detected face. It uses the original features. Very small, turned or covered faces can be missed. The model's MIT license is included in the HTML.
- **Adaptive particle density** splits selected cells into four smaller glyphs sampled separately from the original media. **Extra detail** controls how many cells are eligible. Priority goes to faces and edges. Edge refinement continues even when a face is missed. Both switches must be off to disable detection entirely.
- **Neon glow** adds light around particles while keeping the caption and background separate. **Gradient colours** uses two colour wells and a horizontal, vertical, diagonal or radial blend. **Animate** cycles the gradient once per loop. Switch off the gradient to see the palette chosen in Style.

## Remove the background

Open **Cutout** and switch on **Remove background** to isolate the people in a photo, a still frame or a moving clip. The switch starts off. A clear head-and-shoulders view works best. Use Rotate if the person appears sideways.

- **Keep fine detail** expands the edge slightly to recover hair. Reduce it if you see a halo. **Edge softness** smooths the boundary and **Reset edges** restores both defaults.
- Choose **Black**, **Colour** or **Image**. For Image, select **Choose background image** and open a local JPEG, PNG or WebP. The image fills the selected frame. Increase **Dim background** for better contrast. The replacement appears in the preview and recording.
- Use **Style** to adjust brightness or lower the threshold if dark clothing or hair needs more visible digits.

The editor runs the embedded MediaPipe Selfie Segmentation landscape model locally using WebAssembly SIMD. No network connection, separate runtime installation or model download is needed. The model processes each sampled video frame, smoothing stable areas between frames. The audio clock and export length stay tied to the source. On slower devices, try reducing Detail.

The model keeps all detected people. Small or distant people, motion blur, flyaway hair and objects crossing a face can produce imperfect edges. If no person is found, the background alone may be visible. Turn off removal to restore the whole source.

The unmodified landscape model is from [MediaPipe Selfie Segmentation 0.1.1675465747](https://www.npmjs.com/package/@mediapipe/selfie_segmentation/v/0.1.1675465747). Its Apache 2.0 license is included in the HTML file.

## Playback and export

The selected aspect ratio determines the size of both preview and export. The first column of sizes is also the preview size.

| Format | Standard | High (default) | Maximum |
| --- | --- | --- | --- |
| 16:9 | 1280 x 720 | 1920 x 1080 | 3840 x 2160 |
| 9:16 | 720 x 1280 | 1080 x 1920 | 2160 x 3840 |
| 1:1 | 720 x 720 | 1080 x 1080 | 2160 x 2160 |
| 4:5 | 720 x 900 | 1080 x 1350 | 2160 x 2700 |

Export size controls sharpness. Use Detail under Style and Extra detail under Effects to change the number of glyphs. The grid adjusts to the frame shape.

### Phase 3.1 export modes

Choose **Export mode** below the soundtrack, then press **Export video**. The whole sequence renders from the beginning. Keep this tab visible. **Cancel** discards the partial output. After a successful export, use **Download again** if the browser blocked the automatic download.

- **Frame by frame / 30 fps** is the default where WebCodecs is available. Each frame uses a project timestamp, including across trims, cuts, speed changes and video morphs. A slow decode can extend rendering time without creating a gap in the saved WebM. The editor retries a stalled seek twice. The progress readout shows completed frames.
- **Frame by frame / 60 fps** doubles the frames per second for smoother motion. It takes more work and cannot recover motion absent from the source. Try 30 fps for long sequences or high resolutions.
- **Real time** uses MediaRecorder to record one pass as WebM or MP4. It supports live pointer interaction. It can drop frames under heavy load. The editor pauses capture during buffering when possible, then resumes or reports a persistent stall. This mode is also used when the browser lacks a compatible frame encoder, audio decoder or Opus encoder, or when the audio preparation budget would be exceeded.

**Audio**. Frame-by-frame export mixes the original audio and music in stereo at 48 kHz. The audio in point, music region, looping, volume, trims and video speeds use the same project clock as the picture. Changing video speed resamples its original audio and changes pitch. Use real-time export if you prefer your browser's playback pitch handling. Automatic beat detection uses the mixed samples during frame exports and a live analyser during playback, so beat effects can differ. Use a fixed BPM grid for repeatable timing.

**Auto preview**. The editor temporarily reduces grid density when playback is slow and restores full detail when paused. Turn this off to always preview the exact grid. Export uses the selected detail in either case. The renderer uses WebGL 2 when available and Canvas 2D otherwise.

**Limits**. Available codecs, speeds and maximum resolutions depend on the browser and hardware. Large projects need memory for decoded tracks and the finished download. Frame export limits queued frames and groups encoded packets in two-second batches. It switches to real time for a selected audio source over 384 MiB or a projected decoded audio total over 384 MiB. Try a smaller frame size if encoding fails. Existing Phase 3 projects can still be opened.

## Deploy on Render

Create a Static Site from this repository and select `main`. Leave the root directory blank. Use `mkdir -p dist && cp index.html dist/` as the build command and `dist` as the publish directory. Only the standalone HTML file is published.
