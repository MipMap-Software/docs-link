---
title: "Flight Speed"
sidebar_position: 6
---

## Flight Speed
During wayline execution, flight speed is divided into wayline speed and global transition speed, controlling the flight speed for data acquisition and non-data acquisition phases respectively.

![](/img/en-img/speed.jpg)

---

### 1. Wayline Speed
Wayline speed refers to the flight speed of the aircraft while executing data acquisition tasks along the wayline.

Wayline speed affects image capture quality. It needs to be determined comprehensively based on GSD, image overlap, camera capture rate and other factors. If the wayline contains both orthographic and oblique sub-waylines, separate speeds can be configured for orthographic and oblique missions.

The software calculates the available flight speed range according to wayline parameters and device performance to meet data acquisition requirements.

:::warning Notes
If the set flight speed is too high, the camera may fail to capture images in time, resulting in insufficient image overlap.
:::

---

### 2. Global Transition Speed
Global transition speed controls the aircraft’s flight speed during non-data acquisition phases, covering the following scenarios:
- **Takeoff phase**: Speed when the aircraft flies from the takeoff point to the start of the wayline.
- **Wayline switch**: Speed when flying to the next wayline after finishing the current one.
- **Sub-area switch**: Speed when flying to the next survey sub-area after finishing the current one.
- **Sub-wayline switch**: Speed when flying from one sub-wayline to another in multi-sub-wayline missions.

No data is generally collected during transition phases, so global transition speed is not restricted by GSD or image overlap. It is mainly limited by the aircraft’s maximum flight speed. Appropriately increasing the transition speed can reduce flight time for non-acquisition segments.

:::tip Tip
Consumer UAVs do not support independent takeoff speed settings. Therefore, the global transition speed only controls transition flight between waylines, sub-areas and sub-waylines.
:::
