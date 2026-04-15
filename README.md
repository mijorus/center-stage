# Center Stage

A browser-based Center Stage clone. Detects your face via webcam and smoothly pans/zooms to keep it centered — no frameworks, no server required.

## Usage

Open `index.html` directly in Chrome (or any Chromium browser). Grant camera access when prompted.

## Features

- **Face tracking** — BlazeFace (TensorFlow.js) detects your face and the viewport smoothly follows it
- **Camera selector** — switch between connected webcams
- **Fullscreen** — hides the UI; controls reappear on mouse move

## Dependencies (CDN)

- [TensorFlow.js]
- [BlazeFace]