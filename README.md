# SOPHIE_OS // FACE_MATRIX v10.0

A real-time, browser-based facial emotion classifier and wireframe visualizer powered by MediaPipe and Three.js. SOPHIE_OS leverages a 468-point facial landmark matrix to map expressions to emojis in a retro-futuristic, cyberpunk-inspired UI.

## Features
- **Real-Time Landmark Detection:** Uses MediaPipe Face Mesh to capture 468 facial keypoints.
- **Emotion Classification:** Custom heuristics map specific landmark distances and ratios to emoji states (e.g., 😊, 😱, 😡, 😉).
- **3D Wireframe Rendering:** Three.js renders the live facial mesh and point cloud.
- **Retro-Cyberpunk Interface:** Halftone filters, ASCII art, scanlines, and voxel displays.
- **Live Telemetry:** Tracks eye openness, mouth aspect ratio, smile curve, and brow diff.

---

## Camera Setup Instructions

To enable the real-time facial tracking and visualizer, ensure your webcam is properly set up:

1. **Serve the HTML File:**
   The application requires access to the `navigator.mediaDevices.getUserMedia` API, which enforces a secure context. You must serve the `Untitled-1.html` file using a local web server (e.g., via HTTP) rather than opening it directly from the file system (`file://`).
   *Using Node.js/npx:*
   ```bash
   npx serve .
   ```
   *Using Python:*
   ```bash
   python -m http.server 8000
   ```
2. **Access the Application:** Open your browser and navigate to the local server address (e.g., `http://localhost:8000/Untitled-1.html`).
3. **Grant Camera Permissions:** When prompted by your browser, click **Allow** to grant the page access to your webcam.
4. **Environment Lighting:** For best results with the MediaPipe Face Mesh, ensure your face is well-lit and clearly visible to the camera.
5. **Calibrate:** Look directly into the camera until the system reports "FACE LOCKED" and calibrates the mesh.

---

## Landmark Mapping Logic

The application maps specific facial landmarks extracted by MediaPipe to detect and classify emotions. The `analyze(lm)` function computes distances and ratios based on a normalized scale (the distance from the top of the head to the chin).

### Key Landmarks Used:
- **Scale Reference:** `10` (Top of head) to `152` (Chin)
- **Left Eye:** `159` (Top), `145` (Bottom)
- **Right Eye:** `386` (Top), `374` (Bottom)
- **Mouth/Lips:** `13` (Top Lip), `14` (Bottom Lip), `61` (Left Corner), `291` (Right Corner)
- **Brows:** `105` (Left Brow), `285` (Right Brow)

### Derived Metrics:
- **Eye Openness (`eyes`):** Average ratio of the distance between the top and bottom of each eye.
- **Mouth Ratio (`mRatio`):** Ratio of mouth height to mouth width.
- **Smile (`smile`):** The vertical deviation of the lip corners compared to the center of the lips. Positive values indicate a smile; negative values indicate a frown.
- **Brow Difference (`browDiff`):** The absolute difference in height between the left and right eyebrows.
- **Brow Width (`browW`):** The distance between the left and right eyebrows.

### Emotion Classifications:

*   **😱 Totally Shocked:** `mRatio > 0.45` and `eyes > 0.035`
*   **😲 Surprised State:** `mRatio > 0.45` (with eyes not fully wide)
*   **🥱 Yawning / Tired:** `mRatio > 0.35` and `eyes < 0.015`
*   **😗 Pout Detected:** `mW < 0.18` and `mH < 0.10`
*   **🤪 Goofy Overload:** One eye closed/winking (`lW` or `rW`), and `mRatio > 0.25`
*   **😉 Wink Detected:** One eye closed/winking (`lW` or `rW`), and mouth not open wide
*   **🤨 Skeptical Mode:** `browDiff > 0.05`
*   **😴 Sleep Entraining:** `eyes < 0.011`
*   **😆 Squint Laughing:** `smile > 0.16` and `eyes < 0.019`
*   **😊 Happy Vibe:** `smile > 0.16` (with eyes relatively open)
*   **😭 Melancholy:** `smile < -0.06`
*   **😡 Furious State:** `browW < 0.18` (brows furrowed)
*   **😐 Neutral State:** Fallback state when none of the above thresholds are met.
