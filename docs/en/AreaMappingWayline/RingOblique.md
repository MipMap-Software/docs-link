---
title: "Ring Oblique Wayline"
sidebar_position: 6
---

## Ring Oblique Wayline
The ring oblique wayline is a multi-directional orbital capture mode in oblique photogrammetry. The aircraft follows a planned orbital path and captures oblique images sequentially from multiple positions and directions within the AOI. It acquires imagery from multiple viewpoints to increase observation angles for the top surfaces and facades of ground objects and enrich the texture and geometric information of the scene.

>[!tip] Recommended for generating Gaussian Splatting models. Multi-directional, multi-angle imagery delivers richer viewpoint information.

For polygon-based waylines, select **Oblique capture** as the capture mode and set the oblique mode to **Ring oblique**.

![](/img/en-img/ring.jpg)

---

### Wayline Characteristics
- **Multi-position and multi-angle capture**: Orbital shooting from different positions adds more viewing angles to the facades of buildings and other objects. This helps reduce occlusion caused by fixed viewpoints and improves facade texture completeness and geometric quality of the 3D model.
- **Limitations**: Compared with standard orthographic or single-direction oblique waylines, the ring oblique mode captures images from many positions and directions. It generally requires more flight paths and images, increasing field acquisition time and subsequent data processing workload. It also imposes certain requirements on flight conditions and device performance.
