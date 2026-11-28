# Deterministic 3D video scene — experiment note

Date: 2026-11-28 · Status: proposal, not implemented.

[Turkish version](DETERMINISTIK-3B-VIDEO-DENEYI.md)

The current Frame Depth Lab is an independent 3D scene using its own Canvas projection; it should not be described as using Three.js. This small project could be an experimental environment for measuring 3D scene handoffs to video engines.

- P0: Test existing camera, orbital path, wireframe, and PNG export behavior. Design an interface such as setFrame(frame, fps) that yields the same scene state at the same time value; preserve current playback/scrubbing.
- P1: Small versioned JSON scene recipe for camera position, target, easing, geometry, and colors. Compare the same sample with a separate optional Three.js adapter; keep the independent Canvas version as the offline default. Kinetic Signal Studio Bézier curves can be transferred as data only.
- P1: Three-second / 30 fps image sequence with sequential filenames and fixed dimensions. Check browser font/asset readiness, errors, and WebGL loss. If necessary, experiment with MP4 conversion via [Video Edit Workbench](https://github.com/Mert-Oezdemir/video-edit-workbench); do not build another full editing engine here.
- P2: Explanatory templates such as a 3D part illustration or a non-scientific sample space scene. Do not make false claims of scientific accuracy.

## Acceptance criteria

- [ ] Existing offline Canvas demo works without dependencies.
- [ ] Selected frames show the same state in scrubbing and export.
- [ ] Canvas and Three.js comparison uses the same device, scene, FPS, resolution, and quality target.
- [ ] All 90 frames are completed; missing frames or WebGL errors are clearly reported.
- [ ] Record new packages, assets, and licenses; no automatic network calls.

Start with a small experiment; if it succeeds, consider an adapter compatible with the main engine's scene contract.
