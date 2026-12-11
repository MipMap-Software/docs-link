---
title: "Ortho + 3-Way Oblique Wayline"
sidebar_position: 4
---

## Ortho + 3-Way Oblique Wayline
The ortho + 3-way oblique wayline is a lightweight workflow for oblique photogrammetry. A single-camera aircraft sequentially captures one nadir orthographic image and three oblique images at 120° to each other, acquiring imagery from four viewpoints in total to capture texture and geometric information of the top surfaces and major facades of ground objects.

>[!tip] Primarily used to generate real-world 3D models and Gaussian Splatting models.

For polygon-based waylines, select **Oblique capture** as the capture mode and set the oblique mode to **Ortho + 3-way oblique**.

![](/img/en-img/four.jpg)

---

### Wayline Characteristics
- **Good modeling results**: Three oblique viewpoints supplement the facade information missing from orthographic imagery, capturing texture and geometric features on the top and major facades of ground objects to meet general 3D reconstruction requirements.
- **Limitations**: Compared with the 4-way oblique wayline, this mode has fewer viewing directions. Some facades may lack sufficient image coverage, especially the rear sides of buildings, occluded areas and fine details of complex structures. For AOI with complex facades and high texture completeness requirements, the Ortho + 4-way oblique wayline is recommended.
