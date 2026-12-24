# Smartphone gait analysis tool (static web version)

Runs entirely in the web browser. Video never leaves the user's device and no account or AI credit is needed.
Pose tracking: MediaPipe Tasks Vision 0.10.14, pose_landmarker_full (float16) (Apache License 2.0, Google LLC), together with RTMPose-s, 26 body points (Apache License 2.0, OpenMMLab), run with onnxruntime-web (MIT, Microsoft). All files are bundled in lib/. If RTMPose cannot run or fails during a video, the page and the report say so and MediaPipe alone is used with the earlier calculations. The large model files are kept in the browser (Cache storage) after the first load.

Version: identical to the Claude artifact version 1798132440-eb1a (tool version 2026-12-24.2), two pose models. Side view: cadence from the moments the ankles pass each other; step length and step time from heel contact; when no floor points are marked, step length is corrected for a walk that is oblique to the camera, from the body size in the picture (after Stenum 2024). Sideways phone tilt can be corrected by marking a vertical edge. Joint-angle curves and the angles at contact start at the first foot contact: the heel, or the flat foot or toes when they land first; the report names the type. Checked against Vicon (GPJATK dataset, healthy adults) with the same model files (checksums in CHECKSUMS.txt).
The earlier version with one pose model (artifact 1797941524-bccc) is kept in the branch `single-model-version`.

The optional "ask Claude" box appears only inside claude.ai; here use "Copy report" and paste it into any assistant.
Needs a browser with WebGL2 (an up-to-date Chrome, Edge, Firefox or Safari); without it the page says so and stops. On devices with 4 GB of memory or less, or after a failure, the two models run one after the other; the results are the same.
version.txt holds the current tool version, and an open page compares itself with it. It must match TOOLV in index.html at every release.

Host: any static web server (e.g. GitHub Pages). Opening index.html directly from disk does not work (browser module/wasm rules); serve over http(s).

Validity: see the validation report. Measures not yet validated are hidden by default and labelled when shown.

## Licence

The tool's own code and text: CC BY-NC 4.0 (see LICENSE). MediaPipe and RTMPose files in lib/: Apache License 2.0; lib/ort: MIT (see THIRD_PARTY_NOTICES.txt).
