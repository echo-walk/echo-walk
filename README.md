# Echo Walk

Echo Walk is an experimental assistive mobile web application that translates real-time camera object detection into spatial audio cues to help blind and visually impaired users perceive object direction and proximity. Developed initially during a hackathon as a prototype, it runs directly in the browser using Web Audio API spatialization, TensorFlow.js (COCO-SSD), and Web Speech API voice feedback.

> **Safety Notice:** Echo Walk is an experimental prototype and **does not replace a white cane, guide dog, or professional orientation and mobility training**. Always prioritize personal safety and real-world awareness.

## Features

* **Real-Time Object Detection & Grouping:** Uses TensorFlow.js and COCO-SSD (`lite_mobilenet_v2`) with a `320x240` inference buffer and adaptive polling to detect common everyday objects and map them into sound groups (such as people, seating, tables, screens, objects, plants, animals, and vehicles).
* **Spatial HRTF Audio & Smoothing:** Synthesizes sound pulses via the Web Audio API using `HRTF` panning (`positionX` / `setPosition`), distance-mapped pulse rates and gain, pitch steps (including a pentatonic option), and `setTargetAtTime` smoothing to reduce abrupt jumps.
* **Object Tracking & Voice Selection:** Tracks detected objects across frames with persistence across brief detection gaps (`maxMissingFrames: 6`) and selects up to `3` active voices using hysteresis (`1.2x` area threshold) to limit voice swapping.
* **Voice Feedback & Bilingual UI (`IT` / `EN`):** Speaks concise descriptions of up to three detected objects (object name, direction, and approximate distance) via `speechSynthesis`, with automatic locale detection from `navigator.language` and a manual `IT / EN` toggle in Settings.
* **Accessible High-Contrast Interface:** Built with large touch targets (`>= 64px`), high-contrast black, yellow, and white styling, `prefers-reduced-motion` support, `aria-live` status updates, and `aria-label` attributes for screen readers.
* **No-Camera Demo & Debug Tools:** Includes a 40-second simulated canvas scene (`Demo senza camera / No-camera demo`), a `?debug=1` diagnostic overlay, and a `?lab=1` Sound Lab mode for testing sound groups without a camera.

## Privacy

* **On-Device Processing:** Video frames from the device camera are processed locally in the browser during active sessions and are not uploaded to a custom backend server by Echo Walk.
* **No Account or Persistent Tracking:** The app does not require user accounts or cloud storage for detection logs.
* **Third-Party CDN Assets:** External JavaScript libraries (such as TensorFlow.js and COCO-SSD model assets) may be loaded from public CDNs when first initializing the app, and browser speech synthesis / media permissions are handled directly by the user's browser and operating system.

## Limitations

* **Prototype & Environment Constraints:** Detection accuracy and frame rates depend on lighting, camera angle, occlusion, object distance, COCO-SSD class coverage, and device GPU/CPU performance.
* **Audio & Browser Quirks:** Spatial perception relies on wearing stereo headphones; mobile browsers (such as iOS Safari and Android Chrome) enforce strict audio unlock, background tab suspension, camera permission, and `speechSynthesis` voice availability rules.
* **Incomplete Obstacle Coverage:** Small, low, transparent, fast-moving, or unmapped hazards may not be detected or sounded reliably.

## Credits & Licenses

* **Project:** Echo Walk web prototype (`echo-walk`).
* **Core Web & ML Stack:** Built on standard web APIs (Web Audio API, MediaDevices / `getUserMedia`, Web Speech API) and open-source libraries including **TensorFlow.js** and **COCO-SSD** (check each dependency's respective repository and license terms).
* **Repository License:** See the `LICENZA` / license file in this repository for project licensing terms[cite: 2, 3].

## Contributors & Roles

* **Role A — UX, Accessibility & User Testing:** `[Add Name / Handle]` — High-contrast accessible UI, screen reader/keyboard flow, bilingual copy (`IT`/`EN`), and user test sessions.
* **Role B — Vision, Tracking & Web Architecture:** `[Add Name / Handle]` — Camera pipeline, COCO-SSD detection loop, multi-frame object tracking, performance tuning, and GitHub Pages setup.
* **Role C — Spatial Audio & Sound Design:** `[Add Name / Handle]` — Web Audio synthesis, HRTF spatialization, sound group mappings, smoothing parameters, and Sound Lab tuning.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history, release notes, and tracked changes across iterations.
