# kk-sculpt

Offline 3D sculpting web app (single file, no build step, no dependencies).

- `index.html` is the whole app. Open it in a browser (or serve the folder) to run it.
- `tests/` has headless Chrome regression tests (`node tests/tNN.mjs`, needs Chrome and a local server on port 8099 serving the folder with `index.html`). They are slow, run one at a time with a fresh Chrome profile.

Source only. No APK or build output is stored here. Matches published File generation 42.
