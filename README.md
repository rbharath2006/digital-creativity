# Smile — Digits

Turn a photo or a frame from a video into a nine-second looping portrait made of moving zeroes and ones. The landscape canvas and video export are 1280 × 720.

## Run locally

Open `index.html` in a modern desktop browser. No build, dependencies or server are required. Drop a photo or video onto the canvas. Files are processed locally in your browser.

- Use **Fit**, rotate and drag to position the face.
- Adjust detail, threshold and contrast, then edit the caption.
- Double-click the preview to enter full screen. Press **Esc** to exit.
- Select **Record one loop** and keep the tab visible. Recording support and video format depend on the browser.

## Deploy on Render

Create a Static Site from this repository and select `main`. Leave the root directory blank. Use `mkdir -p dist && cp index.html dist/` as the build command and `dist` as the publish directory. This publishes only the standalone HTML file.
