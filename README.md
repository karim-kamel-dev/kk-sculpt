# kk sculpt

A 3D sculpting app that runs in a browser. One file, no install, no build step, no dependencies,
no network: the whole app is `index.html`.

**Status: experimental, incomplete.** This repository is the source of the app as it was
published for phone testing. It works, and it is not finished: some tools are rough and some are
missing. A newer test build lives in
[kk-sculpt-demo](https://github.com/karim-kamel-dev/kk-sculpt-demo), and that is the one to
use: [live demo](https://karim-kamel-dev.github.io/kk-sculpt-demo/).

## What it can do

- Sculpting brushes with per-brush size, strength and falloff: clay, smooth, grab, inflate,
  deflate, blur and others.
- Dynamic topology, voxel remesh and subdivision to change the working mesh.
- Masking, symmetry, matcaps, camera bookmarks, undo history, an object list.
- Export GLB, OBJ, PLY and STL.
- Touch and mouse input, sized for a phone screen.

## What it cannot do

- No project files: closing the tab loses the session, only the exports survive.
- No import of an existing mesh, no rigging, no animation, no texture painting.
- No automated tests in this repository. The regression tests referred to by earlier notes
  (`tests/tNN.mjs`) are not part of this tree.
- English only.
- It is not Blender: it covers part of sculpt mode and nothing else.

## How to run

- In a browser: open `index.html`, or serve the folder with `python3 -m http.server` and open
  http://localhost:8000/
- As an Android app: `.github/workflows/build.yml` builds an APK from a source bundle embedded in
  that workflow. It runs from the Actions tab (manual trigger) and needs the signing secrets
  `KK_KEYSTORE_B64` and `KK_KS_PASS` to be set in the repository.

There is nothing to install and no build step for the web app.

## Licence

MIT, see [LICENSE](LICENSE).
