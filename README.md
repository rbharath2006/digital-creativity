# Digital Creativity · Smile — Digits

Create a landscape portrait from thousands of animated zeroes and ones. The app runs in your browser and records the 1280 × 720 canvas with its caption and optional soundtrack.

## Start

Open `index.html` in a modern desktop browser or visit [Digital Creativity](https://digital-creativity.onrender.com/). No dependencies or build step are needed to run it locally. Photos, videos and music stay in your browser.

- **Photo** — Enter a duration in seconds, including fractions such as 12.5. Nine seconds is the starting value. Longer loops give the portrait more time on screen.
- **Video** — The app picks a clear still frame and locks the animation length to the video duration. It does not animate every source frame.
- **Soundtrack** — Choose No sound, Video audio for a clip with sound, or Upload music to select a local track. Short tracks repeat. Longer tracks stop when the animation ends. The volume setting applies to preview and export.
- **Framing** — Rotate, drag or use Fit to position the face. Adjust the sliders and edit the caption. Double-click the preview for full screen and press Esc to exit.
- **Record one loop** — Keep the tab visible during recording. Click Cancel to discard a recording. The browser saves WebM or MP4 depending on codec support. Recording happens in real time, so the final duration may vary slightly. Long recordings need more memory.

## Deploy on Render

Create a Static Site from this repository and select `main`. Leave the root directory blank. Use `mkdir -p dist && cp index.html dist/` as the build command and `dist` as the publish directory. Only the standalone HTML file is published.
