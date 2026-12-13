# room-viewer

A small static HTML and JavaScript application using Three.js. This repository contains project setup only; add the existing application files without rewriting them.

## Project layout

```text
.
├── index.html             # Add the existing HTML entry point here
├── src/                   # Add JavaScript modules and styles here
└── assets/
    ├── images/
    ├── models/
    └── textures/
```

Git does not track empty directories, so `.gitkeep` files keep the intended folders in the repository until assets and source files are added.

## Three.js dependency

This project uses native browser ES modules, with no bundler or npm runtime dependency. Add an import map to `index.html` and pin both entries to the same exact Three.js version. Use the version expected by the existing application code; an unversioned CDN URL can change unexpectedly.

```html
<script type="importmap">
  {
    "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.x.y/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.x.y/examples/jsm/"
    }
  }
</script>
```

Replace `0.x.y` with the exact compatible release before using the import map. Application modules can then import `three` and `three/addons/...` by those names. CDN loading requires an internet connection when the app runs; use local vendored files if offline operation is required.

## Local development

Serve the repository over HTTP rather than opening `index.html` with a `file://` URL. For example, with Python installed:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Stop the server with Ctrl+C.

## Project tooling

- **`.gitignore`** excludes editor/OS files and common generated output; useful for every repository.
- **`.editorconfig`** provides consistent text encoding, line endings, and indentation across editors; optional but lightweight.
- **ESLint and Prettier** are not configured to keep this scaffold dependency-free. Add them if the codebase or team needs automated linting and formatting.
- **Deployment workflow** is not included. The files can be hosted by any static web host; add a host-specific workflow only when a deployment target is chosen.
