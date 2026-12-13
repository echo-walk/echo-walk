# Echo Walk

**Hear a room: objects become spatial music.** Echo Walk turns the phone camera into a spatial soundscape for blind and low-vision people. It runs entirely in the browser: no install, no account, nothing leaves the phone.

> **Safety notice:** Echo Walk is an experimental prototype. It does **not** replace a white cane, a guide dog or orientation and mobility training. It reacts to only 21 everyday object classes (the model knows 80, but Echo Walk sounds just 21 of them) and misses doors, walls, stairs, kerbs and anything small, low, transparent or fast.

**Try it:** https://echo-walk.github.io/echo-walk/ (open on a phone, use stereo headphones)
No camera? Press **Demo senza camera / No-camera demo** for a 40-second simulated scene.
Demo video: https://youtu.be/kZCLGeQCEus

## How it works

1. The camera frame is analysed on the device with TensorFlow.js and COCO-SSD (`lite_mobilenet_v2`).
2. Detected objects are grouped into 8 sound identities (people, seats, tables, screens, small objects, plants, animals, vehicles).
3. The Web Audio API places each sound in space with HRTF panning: left/right for direction, pulse rate and loudness for distance, pitch for height. Notes are quantised to a pentatonic scale so overlapping sounds stay pleasant.
4. At most 3 voices play at once. Objects are tracked across frames so sounds do not flicker.
5. A big **"Dimmi cosa c'è" / "Tell me what's there"** button speaks the three closest objects (Web Speech API).

## Features

- On-device detection, 320x240 inference buffer, adaptive polling, pauses when the tab is hidden
- Italian and English interface and speech (auto-detected, toggle in Settings)
- High-contrast black/yellow/white UI, touch targets of at least 64 px, `aria-live` status, labelled controls, reduced-motion support
- No-camera demo scene (40 s loop)
- `?lab=1` Sound Lab: play each sound group without a camera
- `?debug=1` overlay: detection time, FPS, active groups

## Privacy

Video frames are processed locally in the browser and are never uploaded by Echo Walk. There is no backend, account or analytics. Libraries (TensorFlow.js and the COCO-SSD model) are downloaded from a public CDN when the app starts.

## Testing and iteration

**Institutional feedback.** "La Sezione UICI di Rieti, in data 13/12/2026, ha valutato il prototipo Echo Walk come: PROMETTENTE CON RISERVE (riserva: tecnologia in fase prototipale)." (English: on 13 December 2026 the Rieti Section of the Italian Union of the Blind and Partially Sighted tried the prototype on a smartphone and assessed it as "promising, with reservations": technology at the prototype stage.) This is the Section's non-binding opinion, not an endorsement, certification, sponsorship or safety validation. Quoted with the Section's written permission.

Every change and the reason for it are listed in [CHANGELOG.md](CHANGELOG.md). Test sessions follow a written protocol (tasks T1 to T4, a six-question questionnaire, informed consent, safety rules). Results are reported as they are, with the small number of participants stated.

## Limitations

- Accuracy depends on light, camera angle, occlusion, distance and phone speed.
- Only 21 of the 80 COCO classes are mapped to sounds (people, seats, tables, screens, small objects, plants, animals, vehicles); everything else is silent.
- Stereo headphones are needed for the spatial effect. iOS Safari and Android Chrome apply their own audio, camera and speech rules.
- HTTPS is required for the camera (GitHub Pages provides it).

## Credits and licences

- [TensorFlow.js](https://github.com/tensorflow/tfjs) (Apache-2.0) and [COCO-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd) (Apache-2.0), trained on the [COCO dataset](https://cocodataset.org/).
- Browser APIs: Web Audio, MediaDevices, Web Speech.
- All sounds are synthesised in the code. No audio samples, no AI-generated sound.
- Code: MIT, see [LICENSE](LICENSE). AI assistants were used to help write code and documents; all results were reviewed and tested by the team.

## Team

I.I.S. "Celestino Rosatelli", Rieti, Italy.

- **Giacomo Valeri**: team lead, user research and testing, submission
- **Emanuele Marini**: development, sound design, accessibility review, video and visuals
- **Samuele Ostili**: development, sound design, accessibility review, video and visuals

Made for the Devpost *Silicon Valley Buildathon*.
