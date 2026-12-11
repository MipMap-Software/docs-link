---
title: "Control Panel"
sidebar_position: 2
---

## Control Panel

![](/img/en-img/ControlPanel.jpg)

The control panel is used to operate the virtual aircraft in real time within the waypoint editing scene, view aircraft and gimbal attitudes, various altitude parameters, and safety warning information. It supports multiple control methods including joystick dragging, shortcut keys, and third-person game mode.

### 1. Left Flight Joystick
Hold and drag the joystick with the left mouse button to control the forward, backward, left and right translation of the virtual aircraft.
Associated shortcut keys:
- W: Fly forward
- S: Fly backward
- A: Translate left
- D: Translate right

### 2. Right Flight Joystick
Hold and drag the joystick with the left mouse button to control the ascent, descent and horizontal rotation of the virtual aircraft.
Associated shortcut keys:
- Q: Rotate aircraft counterclockwise
- E: Rotate aircraft clockwise
- C: Ascend
- Z: Descend

### 3. Waypoint Speed
- **Waypoint Speed** is displayed when the virtual aircraft is locked to a waypoint.
- **Virtual Flight Speed** is displayed when the virtual aircraft is in free roaming and not locked to any waypoint.

### 4. Gimbal Pitch Angle
The dial shows the current pitch angle of the virtual aircraft gimbal in real time.

![](/img/en-img/ControlPanel2.jpg)

Dial markings:
- 1. Current gimbal pitch pointer
- 2. Maximum available pitch angle for the aircraft
- 3. 30° pitch mark
- 4. 0° pitch mark (horizontal)
- 5. -45° pitch mark
- 6. Minimum available pitch angle for the aircraft

### 5. Aircraft Yaw Angle
The numeric value indicates the **aircraft nose yaw angle**; the blue pointer indicates the **gimbal yaw angle**.

When the gimbal is locked to the aircraft nose, the two values remain identical.

### 6. Gimbal Yaw Indicator Dial
The left and right boundary lines of the dial represent the hardware yaw limits of the gimbal for the current aircraft model. The blue pointer shows the gimbal yaw angle relative to the aircraft nose.

In gimbal free mode, a warning pops up if the angle between the gimbal and nose exceeds the model’s limit. If an attitude action is added in this state, the exported wayline cannot run properly on the remote controller.

### 7. Gimbal Roll Angle
Displays the gimbal roll angle in real time. The roll angle is normally 0 during standard operations. On the dial, blue represents the sky direction and green represents the ground direction.

### 8. Gimbal Lock State
Some aircraft models allow the gimbal to rotate independently of the nose. This indicator distinguishes the two working modes:

- **Lock** ![](/img/en-img/lock.jpg): The gimbal yaw rotates synchronously with the aircraft nose and keeps the same direction.

- **Free** ![](/img/en-img/free.jpg): The gimbal yaw is not constrained by the nose and its angle can be set independently.

### 9. Altitude Follow Global
Controls the rule for altitude values of newly added waypoints:
- **Follow wayline** ![](/img/en-img/follow.jpg): The aircraft altitude synchronizes with the global altitude configuration. When pressing Space to add waypoints or insert actions, the waypoint altitude uses the global setting.

- **Independent** ![](/img/en-img/independent.jpg): When adding a waypoint with Space, the real-time altitude of the virtual aircraft is read directly, independent of the global altitude parameters.

### 10. Altitude Indicator
Provides graded warnings based on height above ground to assist in identifying low-altitude risks:

![](/img/en-img/altitude.jpg)

- 1. Height above ground ＜ 35 m: Orange alert
- 2. Height above ground ＜ 15 m: Red alert
- 3. Height above ground ＜ 3 m: Critical warning

:::warning
Altitude warnings are calculated only from the currently loaded terrain data. They do not detect mesh models, buildings or other obstacles. Warnings are for reference only during editing. Always judge the actual on-site environment for field flights.
:::

### 11. ALT Altitude Relative to Takeoff Point
The aircraft altitude relative to the takeoff origin. If no takeoff point is specified, the takeoff altitude defaults to 0.

### 12. ASL Altitude
The current altitude of the aircraft, referenced to the EGM96 geoid.

### 13. AGL Height Above Ground
The vertical distance from the aircraft to the terrain surface below.

### 14. Third-Person Game Control Mode
Press the shortcut key **V** to enter / exit third-person game control mode.
After entering this mode, the mouse cursor is hidden. Control rules:
- Move mouse horizontally left/right: Rotate aircraft counterclockwise / clockwise
- Move mouse vertically up/down: Tilt gimbal up / down
