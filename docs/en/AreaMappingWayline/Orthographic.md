---
title: "Orthographic Wayline"
sidebar_position: 2
---

## Orthographic Wayline
During acquisition along an orthographic wayline, the camera gimbal stays facing vertically downward. The aircraft covers the AOI with parallel grid flight lines and captures nadir images with standard overlap.

>[!tip] Primarily used for generating survey outputs such as Digital Orthophoto Map (DOM) and Digital Surface Model (DSM).

For polygon-based waylines, select **Orthographic capture** as the capture mode.

![](/img/en-img/orthographic.jpg)

---

### Elevation Optimization
When elevation optimization is enabled, the aircraft flies toward the center of the AOI at a pitch angle of -45° upon completion of the capture task, and acquires one set of oblique data to improve the elevation accuracy of the reconstructed model.

### Wayline Characteristics
- **High operational efficiency**: Single-camera nadir capture. For the same AOI, flight duration and total image volume are much lower than oblique waylines, suitable for fast coverage of large areas.
- **Low data processing cost**: Small image volume, fast aerial triangulation and stitching for quick delivery of outputs.
- **Limitations**: Only captures the top surfaces of ground objects; facades and occluded areas cannot be acquired. Data gaps are likely in dense building zones.
