---
title: "Scene Settings"
sidebar_position: 1
---

## Scene Settings

![](/img/en-img/scenesettings.jpg)

Click the settings button ![](/img/en-img/seting2.jpg) to open the waypoint wayline scene configuration panel, which is used to adjust rules for virtual aircraft preview and attitude recording during waypoint editing.

---

### 1. Virtual Flight Speed
Customize the preview movement speed of the virtual aircraft in the waypoint editing scene. The adjustable range is **0.1 ~ 100 m/s**.
Shortcuts are available for speed adjustment: hold **X + Plus Sign** to speed up, hold **X + Minus Sign** to slow down.

### 2. Use Aircraft Attitude for New Waypoints
When enabled, each newly added waypoint automatically captures the current attitude of the virtual aircraft and the camera frustum state. It records the aircraft yaw angle, gimbal 3-axis attitude, camera zoom parameters and other information. When the aircraft arrives at this waypoint, it will automatically match the recorded attitude to ensure the shooting view meets expectations.

### 3. Insert Attitude Action When Adding Recording Action
This function works similarly to *Use Aircraft Attitude for New Waypoints*. When enabled, an attitude action will be automatically inserted before adding a recording action, ensuring the aircraft and gimbal have adjusted to the target attitude before the recording task starts.

### 4. Preview Attitude
Defines the preview rule for the virtual aircraft attitude when a waypoint is selected but no specific action inside the waypoint is selected:
- **Departure attitude**: Shows the aircraft attitude after finishing waypoint actions and before leaving the waypoint.
- **Arrival attitude**: Shows the aircraft attitude upon arriving at the waypoint, before executing waypoint actions.
