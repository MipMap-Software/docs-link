---
title: "Cross Oblique Wayline"
sidebar_position: 5
---

## Cross Oblique Wayline
For a cross oblique wayline, a single-camera aircraft flies a zigzag path twice over the AOI along two perpendicular directions. The two flight tracks form a cross pattern on the plane. The camera captures imagery at a fixed tilt angle throughout the flight, acquiring data from two viewpoints, mainly for texture and geometric information of building facades.

>[!tip] Primarily used to generate real-world 3D models and Gaussian Splatting models.

For polygon-based waylines, select **Oblique capture** as the capture mode and set the oblique mode to **Cross oblique**.

![](/img/en-img/cross.jpg)

---

### Wayline Characteristics
- **High efficiency**: Only two intersecting flight lines are required to cover the AOI, with significantly shorter flight time and fewer images than multi-directional oblique schemes.
- **Limitations**: It only has two crossing oblique directions. Coverage is weaker for facades nearly parallel to the flight direction. Local texture gaps or artifacts may occur in areas with complex building facades and heavy occlusion. For such scenarios, consider the orbital oblique or Ortho + 4-way oblique scheme.
