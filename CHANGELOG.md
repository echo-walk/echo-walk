# Changelog

All notable changes to **Echo Walk** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
* **No-Camera Simulation Mode:** Added a 40-second simulated canvas scene (`Demo senza camera / No-camera demo`) with a persistent simulated-scene indicator, reusing the existing audio engine and object tracking without requiring camera access.
* **Bilingual Support (`IT` / `EN`):** Added `CONFIG.I18N` localization for UI labels, status/error messages, simulated scene labels, object names, and spoken feedback, with automatic language detection from `navigator.language` and an accessible toggle in Settings.
* **Performance & Background Optimizations:** Scaled camera inference input to `320x240`, added adaptive polling intervals when detection exceeds `250 ms`, suspended processing and audio when the tab is hidden (`document.hidden`), integrated `requestVideoFrameCallback` with a fallback timer, and exposed detection timing in `?debug=1`.

### Fixed
* **Script Integrity & UI Responsiveness:** Restored complete HTML/JavaScript structure and event bindings to resolve unclickable controls caused by truncated or altered files.

## [1.0.0]

### Added
* **Core Assistive Experience:** Real-time camera object detection with TensorFlow.js and COCO-SSD (`lite_mobilenet_v2`), mapped into semantic sound groups.
* **Spatial HRTF Audio:** Web Audio API pulse synthesis with `HRTF` panning, distance-based pulse cadence and gain, pitch steps (pentatonic mode supported), and `setTargetAtTime` smoothing.
* **Tracking, Voice Cap & Spoken Summary:** Multi-frame object tracking (`maxMissingFrames: 6`), up to `3` active voices selected with hysteresis (`1.2x` area threshold), and voice readouts of the closest detected objects via Web Speech API.
* **High-Contrast Accessible UI & Diagnostic Modes:** High-contrast black, yellow, and white layout, large touch targets (`>= 64px`), ARIA attributes, `?debug=1` overlay, and `?lab=1` Sound Lab.

## [0.2.0] - [0.10.0] (Archive Snapshots)

* Early prototype iterations archived under `archivio/` (`index-v0.2.html` through `index-v0.10.html`), covering initial camera/audio prototyping, object detection, spatial sound experiments, and incremental UI/audio refinements.
