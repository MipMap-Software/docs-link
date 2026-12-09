---
title: "Bow‑Shaped Wayline"
sidebar_position: 2
---

## Bow‑Shaped Wayline
Bow‑shaped waylines are suitable for corridor AOI with a certain width, such as roads, rivers and pipelines. Multiple flight segments provide full coverage of the area for image acquisition and 3D reconstruction. The software supports adjustment of wayline extent, direction and related optimization parameters to meet planning requirements for different AOI.

![](/img/en-img/bow-shapedwayline.jpg)

### Left & Right Extension Distance
Set the left and right extension distances of the AOI relative to the centerline separately.

By default, the distances on both sides are synchronized; modifying one side automatically updates the other.

Click the sync button ![](/img/en-img/ExtensionDistance.jpg) to disable synchronization and set the left and right extension distances independently.

### Wayline Direction
Set the wayline to run parallel or perpendicular to the centerline according to the AOI shape and acquisition needs to adjust the arrangement of flight segments.

When parallel mode is selected, cut distance, boundary image optimization and centerline inclusion can be configured.

### Cut Distance
In the parallel mode of bow‑shaped waylines, set the cut distance. The software splits the centerline into multiple sub-segments by the defined distance, so the flight length of each segment does not exceed the limit. This reduces the risk of signal loss caused by overly long single segments.

### Flip AOI
Click **Flip AOI** to reverse the centerline and swap the left and right sides of the AOI, making it easier to adjust the wayline planning direction.

### Elevation Optimization
When elevation optimization is enabled, the aircraft flies toward the center of the AOI at a pitch angle of -45° upon completion of the acquisition task and captures a set of oblique images to improve the elevation accuracy of the reconstructed model.

### Boundary Image Optimization
Boundary image optimization can be enabled in the parallel mode of bow‑shaped waylines.

When enabled, the software generates one extra wayline on both the left and right outer sides of the AOI to add image coverage at the boundaries and improve reconstruction quality in edge zones.

### Include Centerline
In the parallel mode of bow‑shaped waylines, you may configure whether to include the centerline during wayline planning in advanced settings. It is disabled by default.
- **Exclude centerline**: Flight segments are generated sequentially from both sides of the centerline following the specified overlap.
- **Include centerline**: A flight segment is first placed on the centerline, then additional segments are generated outward to the left and right according to the overlap setting.
