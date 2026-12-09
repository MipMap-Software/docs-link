---
title: "Ortho + 4-Way Oblique Wayline"
sidebar_position: 3
---

## Ortho + 4-Way Oblique Wayline
The ortho + 4-way oblique wayline is the mainstream workflow for oblique photogrammetry. A single-camera aircraft sequentially captures one nadir orthographic image and oblique images from four directions: front, rear, left and right. It acquires imagery from five viewpoints in total to fully capture texture and geometric information of both the top surfaces and facades of ground objects.

>[!tip] Primarily used to generate real-world 3D models and Gaussian Splatting models.

For polygon-based waylines, select **Oblique capture** as the capture mode and set the oblique mode to **Ortho + 4-way oblique**.

![](/img/en-img/five.jpg)

---

### Wayline Characteristics
- **Excellent modeling quality**: Five-view imagery fully covers the top surfaces and facades of ground objects, effectively mitigating occlusion issues seen in pure orthographic capture. The reconstructed 3D models have complete structures, rich texture details and stable geometric accuracy.
- **Limitations**: The aircraft must fly along waylines for five directions over the same AOI. The flight time and total image volume are roughly five times those of an orthographic wayline, resulting in longer processing cycles, higher computing requirements and higher overall operational costs.
