# KYC Automated Capture System - Technical Documentation

This document explains the complete architecture, workflow, and tunable parameters of the KYC (Know Your Customer) automated capture system.

## 1. Architecture Overview

The application is built using a **Main Thread (React UI)** and a **Background Thread (Web Worker)**. 
This separation ensures that the heavy Machine Learning models do not freeze the camera feed or the user interface.

*   **UI Layer (`src/components/KYCScanner.tsx`)**: Handles the webcam stream, draws the bounding boxes, displays feedback text, and manages the overall state (Pre-flight -> ID -> Face -> Success).
*   **ML Engine (`src/workers/kyc_worker.ts`)**: Receives frame data from the UI, runs the AI models, calculates math/geometry, and sends back bounding boxes, feedback, and final captured images.

## 2. Technology Stack

*   **YOLOv11-Nano (TensorFlow.js)**: Used for coarse ID card detection. It excels at ignoring background clutter.
*   **OpenCV.js (WASM)**: Used for high-precision edge detection, contour finding, and perspective warping (flattening the ID card).
*   **MediaPipe Face Landmarker**: Used for sub-millisecond face detection and localization.

---

## 3. The Capture Workflow & Parameters

If you need to make the app stricter or more lenient, you will modify the parameters in `src/workers/kyc_worker.ts`.

### Stage 0: Pre-Flight Checks (Health Sensors)
Before any ML runs, the system checks if the environment is suitable.

*   **Brightness Check**:
    *   *Logic*: Converts the frame to grayscale and calculates the average pixel intensity (0-255).
    *   *Parameters*: 
        *   `mean < 60`: Triggers "Too dark. Move to a brighter area."
        *   `mean > 240`: Triggers "Too bright. Avoid direct light."
*   **Camera Lens/Blur Check**:
    *   *Logic*: Runs a Laplacian variance filter on the center of the frame to detect sharp edges.
    *   *Parameters*:
        *   `variance < 80`: Triggers "Camera lens might be dirty or blurry."

### Stage 1: ID Card Capture
This is a hybrid pipeline using YOLO for finding the card and OpenCV for flattening it.

#### A. YOLO Detection
*   **Confidence Threshold (`score > 0.50`)**: YOLO must be at least 50% confident it sees an ID card. Increase this if it's detecting random rectangles; decrease if it struggles to find the card.
*   **Bounding Box Expansion (`expandFactor = 1.02`)**: Expands the YOLO box by 2% to ensure the physical edges of the card are inside the crop before sending it to OpenCV.

#### B. Positional Checks
*   **Aspect Ratio (`Math.abs(ratio - 1.58) < 0.6`)**: Standard ID cards have a width/height ratio of ~1.58. The `0.6` tolerance allows for tilted cards.
*   **Distance to Center (`distToCenter > width * 0.4`)**: The center of the ID card must be within 40% of the center of the screen. Decrease to force the user to perfectly center the card.
*   **Minimum Size (`w < width * 0.15`)**: The ID card must take up at least 15% of the camera's width. Increase this to force the user to hold the card closer.

#### C. OpenCV Edge Refinement & Warping
*   **Canny Edge Detection (`cv.Canny(blurred, edges, 75, 200)`)**: Finds sharp lines. `75` is the lower threshold, `200` is the upper threshold.
*   **Contour Area (`area > (rw * rh * 0.2)`)**: The detected card shape must take up at least 20% of the YOLO bounding box.
*   **Convex Hull (`cv.convexHull`)**: Wraps a "rubber band" around the shape to ignore inward bumps caused by the user's fingers holding the card.
*   **Polygon Approximation (`epsilon = 0.04 * peri`)**: Determines how strictly the shape must be a perfect rectangle. `0.04` (4%) is forgiving enough to handle slight curves from fingers, but strict enough to require 4 distinct corners.
*   **Tight Box Padding (`padW = ... * 0.02`)**: Adds a 2% visual margin around the perfectly cropped OpenCV shape so the UI bounding box sits just outside the card.

#### D. ID Capture Trigger
*   **Blur Fallback (`variance < 250`)**: Even if the card is perfectly framed, the Laplacian variance must be >= 250. This is extremely strict to guarantee OCR readability.
*   **Stability Timer (`captureTimer > 30`)**: The card must pass all checks (centered, large enough, sharp, 4 corners found) for **30 consecutive frames** (~1 second) before the camera snaps. Decrease to capture faster; increase to prevent motion blur.

### Stage 2: Face Capture
Once the ID is captured, the worker switches to MediaPipe.

#### A. Positional Checks
*   **Distance to Center (`distToCenter > width * 0.3`)**: The face must be within 30% of the center of the screen.
*   **Minimum Size (`w < width * 0.2`)**: The face must take up at least 20% of the camera's width.

#### B. Face Capture Trigger
*   **Blur Check (`variance < 180`)**: The face must have a Laplacian variance >= 180. This ensures the facial features are sharp.
*   **Stability Timer (`captureTimer > 20`)**: The face must remain centered, large enough, and sharp for **20 consecutive frames** before capturing.

---

## 4. How to Tune the System (Examples)

**Scenario A: Users are complaining it takes too long to capture the ID.**
1. Open `src/workers/kyc_worker.ts`.
2. Find `captureTimer > 30` in the ID capture block. Change it to `15`.
3. Find `variance < 250`. Change it to `150` to be more forgiving of slight blur.

**Scenario B: The ID bounding box is cutting off the edges of the card.**
1. Open `src/workers/kyc_worker.ts`.
2. Find `const expandFactor = 1.02;`. Change it to `1.05` (5% expansion).
3. Find `const padW = (maxX - minX) * 0.02;` in the OpenCV block. Change `0.02` to `0.05`.

**Scenario C: The face capture is triggering when the user is too far away.**
1. Open `src/workers/kyc_worker.ts`.
2. Find `w < width * 0.2` in the Face capture block. Change it to `w < width * 0.35` (Face must take up 35% of the screen).

## 5. Security & Memory
*   **Image Quality**: `quality: 1.0` (100% WebP). WebP provides excellent compression while maintaining OCR-readable text.
*   **Memory**: Images are passed as `ImageData` and `Blob` objects. They are never written to `localStorage`, ensuring compliance with basic PII handling standards.
