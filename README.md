# Mat Studio

Free cutting-mat wallpapers for any screen. Pick your device, style the mat, drop text in the middle, add holographic stickers and sunlight, then download a PNG at your screen's exact resolution.

Based on [Cutting mat bg generator](https://cutting-mat-generator.vercel.app/) by [@marijanapav](https://twitter.com/marijanapav).

## Features

- **Devices:** iPhone, Pixel, Galaxy, iPad, MacBook, monitors (Full HD to 4K and ultrawide), Apple Watch, or a custom size. The grid is rebuilt for each screen so cells stay square.
- **Mat:** colour presets or custom colours, cells, subdivisions, padding, opacity, edge ticks, numbers, radius and angle guides, sparkles.
- **Text:** centred, multi-line text in 44 Google Fonts (including bubbly, comic, handwritten and pixel styles), with spacing, line height, italic, caps, colour and opacity. The grid fades out around the letters instead of sitting behind a box.
- **Stickers:** 30 built-in stickers (including football ones: ball, trophy, scarf, cannon, GOAL! badge), or upload your own image and it becomes a die-cut holographic sticker (with optional background removal and a peeling corner). Drag to move, corner handles to resize, top handle to rotate, yellow dot to peel.
- **Light:** window blinds, window panes, sun rays, leafy dapple, spotlight or side glow, from any side or the front. Sticker shadows follow the light.

- **Examples:** 58 ready-made designs in 9 folders (Classic, Motivation, Romantic, Football fans, Bold, Pastel, Minimal, Dark, Cosy). Tap one to load it, then change anything.

## Example thumbnails

`thumbs/p` (phone), `thumbs/l` (laptop) and `thumbs/w` (16:9 monitor) hold a small WebP preview of every example, so the Examples tab shows instantly. Other screen shapes are drawn in the browser once and cached in IndexedDB. If you add or change an example, regenerate its thumbnails or bump `THUMB_V` in `index.html`.

## Run it

It's a single HTML file with no build step. Open `index.html` in a browser, or host it on GitHub Pages.
