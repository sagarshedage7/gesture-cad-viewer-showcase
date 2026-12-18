# HOLO-CAD (gesture-cad-viewer): A CAD Viewer You Control with Your Hands

<!-- add image: ![HOLO-CAD hero infographic](images/hero-infographic.png) -->
<!-- Hero poster: CHALLENGE / SOLUTION / IMPACT layout. Left: a person trying to show a 3D model on a shared screen with a mouse, viewers struggling to follow. Centre: a browser window with a holographic CAD assembly and a hand skeleton overlay from a webcam. Right: "No install, no server, no upload" with format badges STEP, IGES, STL, OBJ, GLTF. -->

Showing a 3D model to someone usually means one person driving a mouse while everyone else says "no, rotate it the other way". Viewing real CAD files usually means installing heavyweight software first.

**HOLO-CAD** (the `gesture-cad-viewer` project) removes both obstacles. It is a CAD viewer that runs entirely in the browser, opens real engineering formats including STEP and IGES, and lets you rotate, move and scale the model **by moving your hands in front of a webcam**. Prefer the mouse? That works too.

No install, no server, no upload. The whole application is a single web page.

---

## The problem

- **CAD viewing has a high entry cost.** STEP and IGES are not mesh formats: they describe exact boundary-representation geometry that has to be read as topology and tessellated before anything can be drawn. That normally requires a desktop CAD kernel.
- **Mouse-driven 3D navigation is awkward to present.** In design reviews, on a large screen or in a demo booth, a mouse ties the presenter to the desk.
- **Privacy matters.** Online viewers often require uploading files, and anything using a camera raises the question of where the video goes.

## What the tool does

Drop a STEP, IGES, STL, OBJ or GLTF file anywhere on the page and the model appears with a futuristic holographic look. Turn on the camera and the viewer tracks up to two hands, drawing a live skeleton over the camera feed and translating gestures into model transforms:

| Gesture | Action |
| --- | --- |
| Open hand | Rotate the model |
| Pinch | Grab and translate |
| Two hands | Scale and roll: move hands apart to zoom, rotate the pair to roll |
| Fist | Reset the transform |

Everything the gestures do is also available with the mouse and keyboard (orbit, pan, zoom, plus single-key shortcuts for the display modes), so the viewer is fully usable without a camera.

<!-- add image: ![Viewer with hand tracking](images/main.png) -->
<!-- Screenshot: a model loaded, both hands visible with the skeleton drawn, the HUD populated with stats. Captured with the app's own screenshot function. Check the camera background for anything private. -->

## Key features

- **Real CAD formats in the browser**: STEP and IGES through OpenCascade compiled to WebAssembly, loaded lazily only when such a file is opened (the kernel is roughly 10 MB), plus GLTF/GLB, OBJ and STL (binary and ASCII).
- **Two-hand gesture control** with 21 tracked landmarks per hand and exponential smoothing on every value, because raw landmark data is far too jittery to drive a camera directly.
- **Holographic shading**: translucent emissive materials with edge overlays derived from the geometry, applied over the file's own materials and fully reversible.
- **Explode view**: top-level assembly components separate along vectors from the model centroid, animated.
- **Section plane**: sweep a clipping plane through the model to see inside it.
- **Wireframe mode** and **fit view**.
- **Bounding-box readout** of X/Y/Z extents in the file's own units, captured before display scaling.
- **Live stats**: vertex and face counts, file format and frame rate.
- **Composite screenshot** flattening the camera feed, model and hand overlay into one image.
- **Graceful fallback**: if the camera is declined or missing, the viewer loads normally and mouse control takes over.

## How it works

The application is a single static page with no build step. Libraries load from a public CDN; everything else happens locally in the browser.

1. **File loading.** A dropped file is read locally in the browser and never uploaded. Mesh formats go to the matching three.js loader. STEP and IGES files are routed to the OpenCascade WebAssembly module, which reads the B-rep topology and tessellates it into triangles.
2. **Scene preparation.** The model is centred and scaled for display, its true extents are recorded for the readout, and holographic materials and edge overlays are generated.
3. **Hand tracking.** MediaPipe Hands runs its model locally via WebAssembly on the webcam stream and returns landmarks for up to two hands.
4. **Gesture interpretation.** Landmarks are smoothed and classified into open hand, pinch, fist or two-hand poses, and each pose is mapped to rotation, translation, scale/roll or reset.
5. **Rendering.** Three.js renders the model in WebGL, with the hand skeleton drawn over the camera feed and a heads-up display showing live statistics.

A deliberate design choice: the camera stays fixed and the *model* transforms. That keeps gesture mapping simple and predictable.

```mermaid
flowchart LR
    subgraph Browser["Everything runs in the browser"]
        F[Drag and drop file] --> R{Format?}
        R -- STEP / IGES --> OC[OpenCascade WASM<br/>B-rep tessellation]
        R -- GLTF / OBJ / STL --> TL[three.js loaders]
        OC --> S[Scene preparation<br/>centre, scale, extents,<br/>holographic materials]
        TL --> S
        CAM[Webcam] --> MP[MediaPipe Hands<br/>2 hands x 21 landmarks]
        MP --> SM[Smoothing and<br/>gesture classification]
        SM --> T[Model transform<br/>rotate, move, scale, reset]
        M[Mouse and keyboard] --> T
        T --> S
        S --> RE[three.js WebGL render<br/>+ hand overlay + HUD]
    end
    RE --> SS[Composite screenshot]
```

<!-- add image: ![Architecture infographic](images/architecture-infographic.png) -->
<!-- Infographic: a browser frame containing two input lanes (CAD file to OpenCascade WASM / three.js loaders; webcam to MediaPipe hand landmarks to gestures) converging on a 3D render, with a padlock badge "nothing leaves your machine". -->

### Privacy by design

The camera feed never leaves the machine. Hand tracking runs locally, and the application contains no network calls, no analytics and no tracking; the only outbound requests are the CDN loads for the libraries and fonts. Model files are read locally and never uploaded.

### A sample model that is generated, not borrowed

The viewer opens with a ready-made sample: a 29-part flanged pump assembly of about 3,400 triangles in a 75 KB file. It is generated from scratch by a small script rather than downloaded from a public CAD library, because models from those libraries are licensed for design use, not republication. Generating it avoids that question entirely, keeps the project tiny, and builds the assembly as 29 separate top-level parts so the explode view has real components to pull apart.

## Tech stack

- **three.js** for WebGL rendering and GLTF/OBJ/STL loading
- **MediaPipe Hands** for in-browser hand tracking
- **occt-import-js** (OpenCascade compiled to WebAssembly) for STEP and IGES
- **Python** for the procedural sample-assembly generator
- **GitHub Pages** via GitHub Actions for static hosting

## Workflow walkthrough

1. **Open the page** in a current WebGL2 browser (Chrome, Edge or Firefox). The sample pump assembly is already loaded.
2. **Allow the camera**, or skip it and use the mouse.
3. **Raise an open hand** to rotate the assembly; **pinch** to grab and move it; use **two hands** to zoom and roll; make a **fist** to reset.
4. **Explode the assembly**, sweep the **section plane** or switch to **wireframe** to look inside.
5. **Drop in your own file**, from a STEP export to an STL, and repeat.
6. **Capture a composite screenshot** for a report or presentation.

<!-- add image: ![Gesture demo](images/demo.gif) -->
<!-- Animated GIF, 10-15 seconds: drop a file in, rotate with an open hand, pinch to drag, two hands to scale. -->

<!-- add image: ![Explode and section views](images/explode-section.png) -->
<!-- Screenshot: the sample pump assembly in explode view on one side and with the section plane cutting through it on the other. -->

## Results and impact

The documented figures describe the footprint rather than performance benchmarks: a single-file application, a 75 KB sample assembly of 29 parts, two-hand tracking with 21 landmarks per hand, and an OpenCascade kernel of roughly 10 MB that is only fetched when a STEP or IGES file is opened. Qualitatively, the project shows that exact B-rep CAD formats and hands-free interaction can both run in an ordinary browser with zero installation and without sending any data off the machine. Hand tracking needs about 30 frames per second to feel responsive.

## Limitations and roadmap

Known limitations from the project documentation:

- **Two-hand scaling is coarse.** It is driven by the distance between wrist landmarks, so it drifts if the hands rotate while moving.
- **Explode only separates top-level parts.** A file that nests everything under one root node will not explode usefully.
- **Large STEP files are slow.** Tessellation runs on the main thread, so files above roughly 50 MB freeze the tab for a few seconds; moving it to a background worker is the natural fix.
- **No orbit inertia or focal-point control**, which CAD users may expect.
- **Performance depends on hardware and lighting.** Integrated graphics with a large model may not reach a responsive frame rate, and dim rooms degrade hand tracking.

Natural next steps follow directly from these: background-thread tessellation, more robust two-hand scaling and deeper assembly-hierarchy support for explode view.

---

Source code is private. Interested in a demo or collaboration? Reach out via my portfolio: https://sagarshedage7.github.io
