# Three.js Textures & Materials Studio

**Live demo:** https://ziadtaham.github.io/threejs-textures-materials-studio/

A browser-based **Three.js material study** built with Vite. The scene compares PBR-style texture sets across a group of sphere meshes and exposes material parameters through Tweakpane controls.

> This repository is a graphics-learning prototype. It does not claim to be a full material-authoring tool or a production asset pipeline.

## Implemented capabilities

| Area | Source evidence |
|---|---|
| Material samples | Three `MeshStandardMaterial` configurations for grass, boulder, and space-cruiser texture families |
| Texture maps | Albedo, ambient-occlusion, height, metallic, normal, and roughness maps are loaded in `src/script.js` |
| Geometry | A 32-segment sphere geometry with an additional UV attribute used for the material study |
| Scene setup | Grouped mesh samples, ambient light, point light, camera, renderer, resize handling, and render loop |
| Interaction | OrbitControls for inspection and named Tweakpane folders for tuning material values |
| Assets | Supplied texture folders under `static/textures/` |

## Local development

Use a current Node.js LTS release.

```bash
npm install
npm run dev
```

Build the static site with:

```bash
npm run build
```

Use `npm run preview` to inspect the generated build locally.

## Project structure

```text
src/script.js       Material setup, texture loading, controls, and rendering
src/style.css       Presentation styles
src/index.html      Application entry page
static/textures/    Texture-map assets grouped by material family
vite.config.js      Vite configuration
```

## Deployment boundary

This is a static client-side scene. Do not embed secrets, API keys, private data, or unlicensed assets in the public bundle. Serve the generated output over HTTPS, test WebGL and mobile memory use on target devices, and validate the redistribution rights for each texture map before a commercial release.

## License

No license file is currently included. Obtain the maintainer’s permission before reuse beyond the portfolio and educational context.
