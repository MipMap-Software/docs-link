---
title: "UAV and Gimbal Attitude Settings"
sidebar_position: 11
---
## UAV and Gimbal Attitude Settings

### 1. UAV Yaw Mode
![](/img/en-img/YAW.jpg)

① on the left is the global UAV yaw mode setting; ② on the right is the yaw mode setting for the selected single waypoint.

- **Follow wayline**: The aircraft nose flies toward the next waypoint along the route direction.
- **Manual**: The nose direction of the aircraft can be manually controlled while flying to the next waypoint.
- **Fixed yaw**: The aircraft nose maintains the direction after action completion while flying to the next waypoint.
- **Smooth transition to next waypoint**: The nose direction transitions smoothly to the nose direction of the next waypoint en route.
- **Face POI**: While flying to the next waypoint, the aircraft nose faces the POI and then smoothly rotates to the initial nose direction of the next waypoint. If the next waypoint also faces the same POI, the nose will rotate smoothly and keep facing this POI throughout the segment.

---

### 2. Gimbal Pitch Control Mode
![](/img/en-img/gimbal.jpg)

① on the left is the global gimbal pitch control mode setting; ② on the right is the gimbal pitch mode setting for the selected single waypoint.

- **Manual**: The gimbal pitch angle can be manually controlled as the aircraft flies from one waypoint to the next.
- **Specified angle**: The gimbal pitch rotates to the specified angle when the aircraft arrives at the waypoint.
- **Smooth transition to next waypoint**: The gimbal pitch angle transitions smoothly to the pitch angle of the next waypoint during flight between waypoints.
- **Face yaw POI**: After finishing actions and departing from the waypoint, the aircraft nose and gimbal pitch aim toward the POI, then smoothly transition to the initial state of the next waypoint. If the next waypoint also sets the nose and gimbal pitch to face the same POI, both will rotate smoothly and continuously aim toward this POI during the flight segment.

>[!tip]
The aircraft natively does not support gimbal pitch locking to a POI, so it cannot guarantee that the gimbal pitch always points precisely at the POI.
**Implementation principle**: Calculate the pitch angles for waypoint A and waypoint B (Pitch A, Pitch B), then perform a smooth transition from Pitch A to Pitch B along the segment.

---

### 3. Gimbal Roll Control Mode
![](/img/en-img/roll.jpg)

① on the left is the global gimbal roll control mode setting; ② on the right is the gimbal roll mode setting for the selected single waypoint.

- **Manual**: The gimbal roll angle can be manually controlled as the aircraft flies from one waypoint to the next.
- **Specified angle**: The gimbal roll rotates to the specified angle when the aircraft arrives at the waypoint.
- **Smooth transition to next waypoint**: The gimbal roll angle transitions smoothly to the roll angle of the next waypoint during flight between waypoints.

>[!tip]
Some models do not support gimbal roll control mode configuration.
