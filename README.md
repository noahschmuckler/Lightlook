# Lightlook

A single-page web tool for iPhone for experimenting with flicker light stimulation and the closed-eye visuals it produces.

- **Light source:** the screen (full-screen white/black) or the camera flash.
- **Frequency dial:** 1–20 Hz. Drag the dial for 0.5 Hz steps, use − / + for 0.1 Hz. It can be turned while running.
- Keeps the screen awake while running and stops when the page is hidden.

## Safety

Flicker in this range can trigger seizures in people with photosensitive epilepsy, including people with no prior history. Do not use it if you or a close relative have epilepsy or a history of seizures. Keep your eyes closed, never point the flash at someone else, and stop if you feel unwell.

## Running it

Everything is in `index.html`; there is no build step. Camera-flash mode needs the page served over **HTTPS** (or `localhost`) because the flash is controlled through the camera API. Screen mode works from any origin.

On the iPhone, open the page in Safari and optionally Share → Add to Home Screen for a full-screen app.

## Notes on accuracy

- **Screen** flicker is frame-locked. On a 60 Hz display, frequencies that divide evenly (1, 2, 3, 4, 5, 6, 10, 12, 15, 20 Hz) are the most regular; others alternate between neighbouring frame counts.
- **Camera flash** uses the `torch` media-track constraint, which works in Safari from about iOS 17.5. Each toggle is an asynchronous hardware call, so high rates may not be reached; the app shows the rate it is actually achieving.
