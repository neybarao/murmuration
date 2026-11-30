# Murmuration: Ball Field Lab

An editor for an animated, seamlessly looping background made of a 3D grid of balls. You tune the look in
the browser, then take it into an app as a small JavaScript module or as a video file.

Live version: https://www.neybarao.com/murmuration/

The earlier particle murmuration (v1) lives on the `V1` branch; `/v2/` redirects here.

## Quick start

1. Open the live version, or run it locally from the repo root:

   ```sh
   npx serve .
   ```

   Then open the address it prints. Open `index.html` through a server, not as a `file://` page.
2. Pick an **Effect**, then adjust the sliders in the side panel. The preview updates as you drag.
3. Tune both screens (**Home** and **Chat**) and both themes (**Dark** / **Light** button).
4. Click **Download JS** to get `ball-field-background.js`, or **Export video** to get an MP4.

## Using the editor

### Toolbar

| Button | What it does |
| --- | --- |
| **Full screen** | Hides the side panel so the preview fills the window. Click **Show controls** to bring it back. |
| **Pause / Play** | Stops or resumes the animation. |
| **Dark / Light** | Switches the theme. Ball and background colors are stored per theme. |
| **Copy link** | Copies a link that reopens the editor with every setting (both screens, both themes, transition). |
| **Export video** | Opens the video export panel (see [Video export](#video-export)). |
| **Download JS** | Downloads `ball-field-background.js` with both screens baked in. |

Scroll the mouse wheel or pinch over the preview to zoom.

The line over the preview shows ball count, frame rate, CPU time per frame and the renderer in use.

### Screens

The lab edits two screens, **Home** and **Chat**. The controls always edit the selected screen.
Switching screens plays the same transition the app will use, so you can judge it in the editor.

- Chat starts as a copy of Home with the center faded (Center attenuation 0.5), since chat content
  usually sits in the middle of the screen.
- Numbers and colors interpolate during the transition. Changes of effect, grid spacing, properties,
  rotation axis or cycle counts cross-fade instead.
- **Reset this screen** reloads the current effect's preset for the selected screen.
- The **Specs** table lists every parameter for both screens and highlights the rows that differ.
  **Copy specs** copies it as a Markdown table, handy for handing values to a developer.

### Controls

Every animated value uses whole cycle counts, so the loop always returns exactly to its start.

| Group | Control | What it does |
| --- | --- | --- |
| Effect | Effect | **Organic** (default): waves travel across the sheet with a twist around the vertical axis. **Ball Action**: a denser grid effect. Switching loads that effect's preset; colors and play state are kept. |
| View | Zoom | Camera zoom (also set with wheel or pinch). |
| | Tilt | How far the top of the sheet leans away from the camera, from -90° to 90°. |
| Loop | Play | Same as the Pause / Play button. |
| | Loop length | Duration of one full loop, 1 to 60 s. |
| | Screen transition | Duration of the Home ↔ Chat transition, 0 to 4000 ms. Shared by both screens. |
| Array | Grid spacing | Distance between balls. Lower means more balls. |
| | Ball size | Base ball size. |
| | Max ball size | Soft cap on the on-screen diameter in CSS px, so balls passing close to the camera stop growing. Defaults: 2 px (Organic), 2.5 px (Ball Action). |
| Scatter | Scatter | Random offset applied to each ball. |
| | Scatter motion / cycles | How far the scatter rotates over the loop, and how many times. |
| Displace | Displace | Depth offset. |
| | Displace property | What drives the offset: X axis, Y axis, Center-X, Center-Y, Radius, Random, Diamond, Rectangle or Fast top. |
| | Displace swing / cycles | How much the offset oscillates over the loop, and how many times. |
| Twist | Twist angle | Rotation of each ball around the sheet, driven by Twist property. |
| | Twist property | Same options as Displace property. |
| | Twist swing / cycles | How much the twist oscillates over the loop, and how many times. |
| Rotation | Rotation axis | X, Y, Z, XY, XZ, YZ or XYZ. |
| | Rotation / cycles | Rotation of the whole sheet, and how many turns per loop. |
| Look | Center attenuation | 0 to 1. Fades balls in the middle of the screen (between 25% and 75% of the width, easing out to 15% and 85%). At 1 they keep 5% opacity. Kept when switching effect. |
| | Ball / Background | Colors for the current theme. |

### Sharing a setup

Settings are saved in the address bar as you edit (`#s=...`). **Copy link** copies that address, and
anyone who opens it gets the same setup. Links from the older single-screen version still open; their
settings become the Home screen.

Add `?renderer=canvas2d` to the address to force the Canvas 2D fallback (useful for testing).

## Adding the background to an app

**Download JS** produces one self-contained ES module, `ball-field-background.js`, with both screens,
the transition duration and the renderer. It has no dependencies and no editor UI.

Put it next to your page and mount it on any element. The element needs a size; the module adds a
full-size canvas behind its content.

```html
<div id="bg" style="position: fixed; inset: 0;"></div>

<script type="module">
  import { createBallFieldBackground } from './ball-field-background.js';

  const field = createBallFieldBackground(document.querySelector('#bg'), {
    initialState: 'home',
    theme: 'light'
  });

  // When the app changes screen or theme:
  field.transitionTo('chat');   // smooth transition, uses the duration set in the editor
  field.setTheme('dark');
</script>
```

### Options

| Option | Default | Description |
| --- | --- | --- |
| `initialState` | `'home'` | Screen shown first (`'home'` or `'chat'`, or any state you pass in `states`). |
| `theme` | `'light'` | `'light'` or `'dark'`. |
| `transitionDuration` | value from the editor | Screen transition in ms. |
| `states` | screens from the editor | Replace or extend the named states. |
| `renderer` | `'webgl2'` | `'canvas2d'` forces the fallback. |
| `maxPixelRatio` | `2` | Caps the device pixel ratio to save GPU work. |
| `respectReducedMotion` | `true` | Stops the animation when the user has `prefers-reduced-motion` on. |
| `onFrame` | `null` | Callback that receives `stats()` after each frame. |

### Methods

| Method | Description |
| --- | --- |
| `transitionTo(name, duration?)` | Moves to another screen with a smooth transition. Returns `false` for unknown names. |
| `setTheme('light' \| 'dark')` | Switches colors. |
| `play()` / `pause()` | Starts or stops the animation. |
| `seek(0..1)` | Jumps to a point in the loop. |
| `update(settings)` | Changes the current screen's settings immediately. |
| `setState(name, settings)` | Adds or replaces a named screen. |
| `stats()` | Returns renderer, ball count, frame rate, CPU time and the active screen. |
| `destroy()` | Stops rendering and removes the canvas. |

The module also exports `ballFieldStates` (the tuned settings) and `defaultTransitionDuration`.

## Video export

**Export video** records one loop of the selected screen in the current theme. Only the animation is
recorded: a separate off-screen renderer draws at the chosen size, so no editor UI appears.

1. Select the screen and theme you want.
2. Click **Export video** and choose a method, size and frame rate (30 or 60 fps).
3. Click **Export**. Click **Cancel** to stop.

| Method | How | Output |
| --- | --- | --- |
| Frame by frame | WebCodecs `VideoEncoder` encodes each frame at an exact loop position; `vendor/mp4-muxer.js` (5.2.2, MIT, deprecated upstream in favour of Mediabunny) writes the MP4. | H.264 MP4, or VP9 in MP4 where H.264 encoding is unavailable. Exact frame count, seamless loop, any size. Takes as long as your machine needs. |
| Real time | `canvas.captureStream()` + `MediaRecorder` while the loop plays. | MP4 or WebM depending on the browser. Timing follows the machine. |

Frame by frame needs a browser with WebCodecs; the panel tells you when it is unavailable.

Sizes: desktop 1280×720, 1920×1080, 3840×2160 (CSS 1920×1080 at pixel ratio 2); mobile iPhone 16
1180×2556 (CSS 393×852 at 3×, width rounded to even), iPhone 16 Pro Max 1290×2796 (430×932 at 3×),
Android 1080×2400 (411×914 at 2.625×), iPad Air 1640×2360 (820×1180 at 2×); social 1080×1920, 1080×1080.
Mobile sizes render at the device's CSS size and pixel ratio, so the video matches what the phone shows.

## Why it is fast

Inspired by a colleague's "Ball Action" prototype and reimplemented from scratch (no code reused),
because that version draws every ball on the CPU with Canvas 2D and reaches about 7 fps at 67,600 balls.

- Every ball position is a closed-form function of (ball index, loop progress). The whole simulation
  runs in the vertex shader; the CPU sets a few uniforms and issues one instanced draw per frame.
- No per-ball buffers: grid position and random seeds come from `gl_InstanceID`, so changing the grid
  spacing costs nothing.
- No trails, no `preserveDrawingBuffer`, no depth buffer, no sorting (all balls share one color).
- Rendering stops while paused, while the tab is hidden, and under `prefers-reduced-motion`
  (the editor overrides the last one).
- Device pixel ratio is capped at 2.

Measured in headless Chromium (software WebGL, so frame rate there is not meaningful): the frame code
takes about 0.1 to 0.3 ms of main-thread CPU for 67,600 balls. Real CPU, GPU and power use on your
machine still need measuring in Activity Monitor or the browser's performance panel.

## Limitations

- Displace, twist, rotation, ball size and camera distance follow measurements of the reference
  prototype, so the same slider values give the same shapes. Framing differs: this version scales the
  flat sheet to cover the screen, so it appears about 1.35× larger.
- Red, Green, Blue and Brightness properties need a source image and are not implemented yet.
- Rotation axes `X15Z` and `XY15Z` are not implemented.
- The Canvas 2D fallback caps drawing at about 9,000 balls and draws squares.

## Files

| File | Responsibility |
| --- | --- |
| `index.html` | Editor: controls, screens, specs, share link (`#s=`), wheel/pinch zoom, Download JS. |
| `ball-field-runtime.js` | `createBallFieldRuntime()`, `BALL_FIELD_DEFAULTS` and `BALL_FIELD_EFFECTS` (one preset per effect). Self-contained, since Download JS serializes it. |
| `ball-field-export.js` | Builds the downloadable `ball-field-background.js` module. |
| `video-export.js` | Video export (frame by frame and real time) and the size list. |
| `vendor/mp4-muxer.js` | MP4 muxer used by frame-by-frame export. |
| `v2/index.html` | Redirect from the old `/v2/` address. |
| `tests/ball-field-browser.cjs` | Browser tests. |

## Deploy

Every push to `main` publishes the repo root to GitHub Pages (`.github/workflows/pages.yml`).
There is no build step.

## Tests

`node tests/ball-field-browser.cjs` (Playwright with Chromium): backend, ball count, console errors,
frame CPU, loop closure, share link round trip, exported module, fallback, phone layout.
