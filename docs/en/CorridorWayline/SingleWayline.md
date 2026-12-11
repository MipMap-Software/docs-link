---
title: "Single Wayline"
sidebar_position: 3
---

## Single Wayline
It is suitable for narrow corridor AOI with small width, or scenarios where image acquisition only along the centerline is required. This wayline type is simple and delivers high flight efficiency, provided that the gimbal field of view can fully cover the AOI.

![](/img/en-img/singlewayline.jpg)

### Extension Distance
Set the left and right extension distances of the AOI relative to the centerline. The extension distance is constrained by flight altitude and gimbal field of view; higher flight altitude yields a larger coverage range.

If the configured extension distance exceeds the gimbal’s shooting coverage, the software will prompt a warning and show the maximum available extension distance under current conditions.

### Flip AOI
Click **Flip AOI** to reverse the centerline and swap the left and right sides of the AOI, making it easier to adjust the wayline planning direction.

### Elevation Optimization
When elevation optimization is enabled, the aircraft flies toward the center of the AOI at a pitch angle of -45° upon completion of the acquisition task and captures a set of oblique images to improve the elevation accuracy of the reconstructed model.
