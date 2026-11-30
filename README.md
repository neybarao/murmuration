# Murmuration: Ball Field Lab

The published tool. The earlier particle murmuration (v1) lives on the `V1` branch; `/v2/` redirects here.

Two effects, chosen with the Effect control (or `settings.effect`):

- **Organic** (`organic`, default): waves that travel across the sheet and a twist around the vertical axis.
- **Ball Action** (`ballAction`): reproduces the reference prototype's grid effect.

Each effect is a preset in `BALL_FIELD_EFFECTS`; switching effect loads its preset.

`maxBallSize` (CSS px) softly caps the on-screen diameter, so balls passing close to the camera
stop growing. Defaults: 2 px for Organic, 2.5 px for Ball Action.

`centerAttenuation` (0 to 1) uses v1's mask: balls fade between 25% and 75% of the screen width,
easing out to 15% and 85%; at 1 they keep 5% opacity. It is kept when switching effect.

A grid of balls placed in 3D and bent by scatter, displace, twist and rotation, looping seamlessly.
Inspired by a colleague's "Ball Action" prototype; reimplemented from scratch (no code reused) because
that version draws every ball on the CPU with Canvas 2D and reaches about 7 fps at 67,600 balls.

Open `index.html` through a local server (for example `npx serve .` from the repo root).
`?renderer=canvas2d` forces the fallback.

## Screens

The lab edits two screens, **Home** and **Chat**. The controls edit the selected screen; switching
screens plays the transition the app will use (Screen transition, default 1200 ms). Numbers and colors
interpolate; changes of effect, grid spacing, properties, rotation axis or cycle counts cross-fade.
The **Specs** table lists every parameter for both screens and highlights the differences; **Copy
specs** copies it as a Markdown table.

Download JS exports both screens. In the app:

```js
import { createBallFieldBackground } from './ball-field-background.js';
const field = createBallFieldBackground(document.querySelector('#bg'), { initialState: 'home', theme: 'light' });
field.transitionTo('chat');   // smooth transition
field.setTheme('dark');
```

## Video export

**Export video** records one loop of the selected screen in the current theme. Only the animation is
recorded: a separate off-screen runtime renders at the chosen size, so no editor UI appears.

| Method | How | Output |
| --- | --- | --- |
| Frame by frame | WebCodecs `VideoEncoder` encodes each frame at an exact loop position; `vendor/mp4-muxer.js` (5.2.2, MIT, deprecated upstream in favour of Mediabunny) writes the MP4. | H.264 MP4, or VP9 in MP4 where H.264 encoding is unavailable. Exact frame count, seamless loop, any size. |
| Real time | `canvas.captureStream()` + `MediaRecorder` while the loop plays. | MP4 or WebM depending on the browser. Timing follows the machine. |

Sizes: desktop 1280×720, 1920×1080, 3840×2160 (CSS 1920×1080 at pixel ratio 2); mobile iPhone 16
1180×2556 (CSS 393×852 at 3×, width rounded to even), iPhone 16 Pro Max 1290×2796 (430×932 at 3×),
Android 1080×2400 (411×914 at 2.625×), iPad Air 1640×2360 (820×1180 at 2×); social 1080×1920, 1080×1080.
Mobile sizes render at the device's CSS size and pixel ratio, so the video matches what the phone shows.

## Why it is fast

- Every ball position is a closed-form function of (ball index, loop progress). The whole simulation
  runs in the vertex shader; the CPU sets a few uniforms and issues one instanced draw per frame.
- No per-ball buffers: grid position and random seeds come from `gl_InstanceID`, so changing the grid
  spacing costs nothing.
- No trails, no `preserveDrawingBuffer`, no depth buffer, no sorting (all balls share one color).
- Rendering stops while paused, while the tab is hidden, and under `prefers-reduced-motion`
  (the lab overrides the last one).
- Device pixel ratio is capped at 2.

Measured in headless Chromium (software WebGL, so frame rate there is not meaningful): our frame code
takes about 0.1 to 0.3 ms of main-thread CPU for 67,600 balls. Real CPU, GPU and power use on your
machine still need measuring in Activity Monitor or the browser's performance panel.

## Files

| File | Responsibility |
| --- | --- |
| `ball-field-runtime.js` | `createBallFieldRuntime()` and `BALL_FIELD_DEFAULTS`. Self-contained (serialized by Download JS). |
| `ball-field-export.js` | Builds the downloadable `ball-field-background.js` module. |
| `index.html` | Editor: controls, share link (`#s=`), wheel/pinch zoom, Download JS. |

Runtime API: `update(settings)`, `setTheme('light'|'dark')`, `play()`, `pause()`, `seek(0..1)`,
`stats()`, `destroy()`.

## Differences from the reference

- Displace, twist, rotation, ball size and camera distance follow measurements of the reference
  (ball positions captured from its canvas draw calls), so the same slider values give the same shapes.
  Framing differs: v2 scales the flat sheet to cover the screen, so it appears about 1.35x larger.
- Red, Green, Blue and Brightness properties need a source image and are not implemented yet.
- Rotation axes `X15Z` and `XY15Z` are not implemented.
- The Canvas 2D fallback caps drawing at about 9,000 balls and draws squares.

## Tests

`node tests/ball-field-browser.cjs` (Playwright with Chromium): backend, ball count, console errors,
frame CPU, loop closure, share link round trip, exported module, fallback, phone layout.
