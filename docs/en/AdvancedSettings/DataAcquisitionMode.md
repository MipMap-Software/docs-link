---
title: "Data Acquisition Mode"
sidebar_position: 3
---

## Data Acquisition Mode
The software supports three data acquisition modes:

![](/img/en-img/dataacquisition.jpg)

### 1. Timed Capture
Takes photos continuously at the configured time interval.
- **Enterprise models**: Timed capture starts automatically when the aircraft reaches the start waypoint of the capture segment and stops automatically at the end waypoint.
- **Consumer models**: Timed capture must be manually enabled via the remote controller at the start waypoint of the capture segment and manually disabled after acquisition completes.

### 2. Distance Capture
Takes photos at the configured distance interval.
- **Enterprise models**: Distance-based capture starts and stops automatically at the start and end waypoints of the capture segment.
- **Consumer models**: **Additional capture waypoints are required**. The software inserts extra waypoints based on the set capture spacing; the aircraft captures one photo upon arriving at each added waypoint.

### 3. Video Recording
Acquires data by recording video.
No extra waypoints are required for either enterprise or consumer models. Recording starts automatically at the first waypoint of the capture segment and stops at the end waypoint.

:::warning Notes
- **Photo capture modes**: Flight speed must not exceed the camera’s capture capability. Single photo capture takes roughly 0.7–3 seconds depending on the device. Flying too fast may cause the camera to miss shots and result in insufficient image overlap.
- **Video mode**: The software calculates the maximum allowable flight speed assuming one frame is captured every 0.7 seconds to prevent degraded image quality from excessive speed. Video recording is disabled during transit segments, so one wayline mission may produce multiple separate video clips.
:::
