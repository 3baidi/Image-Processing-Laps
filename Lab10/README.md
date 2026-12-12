# Lab 10: Image Segmentation and Feature Extraction

**Objective:** Detect edges and corners in an image, and segment an image using fixed and automatic (Otsu) thresholding.

## Task 1: Canny Edge Detection
Applied Canny edge detection to the `camera` sample image from scikit-image using `cv2.Canny(img, 100, 200)`.

- **Canny:** multi-stage detector (Gaussian blur, gradients, non-maximum suppression, double thresholding, hysteresis)
- **Low threshold = 100:** weak edges
- **High threshold = 200:** strong edges

The original image and the edge image are displayed side by side.

## Task 2: Harris Corner Detection
Applied Harris corner detection to the `checkerboard` sample image, resized to 400x400.

- **Parameters:** `blockSize = 2`, `ksize = 3`, `k = 0.04`
- The response was dilated, and points above 1% of the maximum response were kept as corners
- Detected corners are drawn as red dots on the image

## Simple (Global) Thresholding
Applied a fixed threshold to the `coins` sample image:

| Threshold | Method | Result |
|---|---|---|
| 127 | Fixed, chosen by hand | Binary mask of coins and background |

## Q1: Otsu's Thresholding (Assessment Task)
Applied Otsu's method to the `coins` image using `cv2.threshold` with `THRESH_BINARY + THRESH_OTSU`, and displayed the original image, its histogram, and the thresholded image side by side.

| Method | Threshold | Result |
|---|---|---|
| Fixed | 127 | Chosen by hand |
| Otsu | 107 (automatic) | Coins come out fuller and more solid; some of the brighter background at the top is also included |

**Observation:** Otsu picked the threshold automatically from the histogram, so no guessing was needed. Because it uses one global threshold for the whole image, it struggles where the lighting is uneven, as at the top of the image. Adaptive (local) thresholding would handle this better.
