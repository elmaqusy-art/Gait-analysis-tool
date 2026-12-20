# Smartphone gait analysis tool (static web version)

Runs entirely in the web browser. Video never leaves the user's device and no account or AI credit is needed.
Pose tracking: MediaPipe Tasks Vision 0.10.14, pose_landmarker_full (float16), bundled in lib/ (Apache License 2.0, Google LLC).

Version: identical to the Claude artifact version 1797798082-93ae (2026-12-20). The validation against Vicon (GPJATK dataset) was run with the same tracking runtime and model files (checksums in CHECKSUMS.txt).

The optional "ask Claude" box appears only inside claude.ai; here use "Copy report" and paste it into any assistant.
The fallback engine (Human/BlazePose) of the claude.ai version is not included.

Host: any static web server (e.g. GitHub Pages). Opening index.html directly from disk does not work (browser module/wasm rules); serve over http(s).

Validity: see the validation report. Measures not yet validated are hidden by default and labelled when shown.

## Licence

The tool's own code and text: CC BY-NC 4.0 (see LICENSE). MediaPipe files in lib/: Apache License 2.0 (see THIRD_PARTY_NOTICES.txt).
