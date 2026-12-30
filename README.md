# Layered Ink Studio

Draw with two independently visible ink layers, brush controls, undo, and PNG export.

![Layered Ink Studio running in Electron](docs/demo.webp)

## Run locally

Install Node.js 24 and npm. From the repository directory, run:

```sh
npm ci
npm start
```

The first command installs the locked dependencies. The second opens the desktop window and may download the pinned Electron runtime on first launch. All artwork is processed locally. The app requires no account or API key.

## Use the app

Pick the Ink or Details layer, select a color and brush size, then drag to draw. Details render above Ink. Toggle either layer independently, undo or redo strokes in creation order, and export the visible composition at 1000 × 640.

Drawing reveals the active layer if it was hidden. A new stroke clears the redo history.

The project lives in memory during the session. Export preserves the visible pixels.

## Project layout

- `main.cjs` creates the Electron window and handles native export dialogs.
- `preload.cjs` exposes the small set of desktop operations available to the renderer.
- `app.js` manages shared controls, canvas input, and export encoding.
- `tool.js` contains this app's drawing and editing logic.

## Verify

```sh
npm test
```

The test starts an offscreen Electron window, changes a real editor control, verifies the resulting artwork, and checks the encoded export. On a headless Linux host with Xvfb, use `xvfb-run -a npm test`.

## Symmetry brush

Choose horizontal, vertical or four-way mirroring. Symmetry belongs to each new stroke. Hiding a layer, undoing or redoing a stroke handles its entire set of reflections.

![Web preview of the new controls](docs/study.webp)
