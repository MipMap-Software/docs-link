---
title: "Target Plane Height"
sidebar_position: 5
---

## Target Plane Height

On the map, the survey area is shown as a translucent blue region, and the target plane is shown as a pale yellow translucent plane.

![](/img/en-img/targetplaneheight.jpg)

The target plane is the ground reference plane used by the software for wayline planning. Its height setting depends on the flight altitude mode:

- **ASL Mode**: The target plane height matches the height of the reference takeoff point.
- **ALT Mode (Relative to Takeoff Point)**: The target plane is the horizontal plane at the reference takeoff point, with a relative height of 0 m.
- **AGL Mode (Above Ground Level)**: The target plane follows the actual terrain reference and changes with terrain undulation; it cannot be modified manually.

In ASL and ALT modes, the target plane can be adjusted according to the terrain of the survey area. It is recommended to set the target plane height to the maximum ground elevation within the survey area to reduce the impact of terrain elevation differences on image overlap.

:::warning Notes
For survey areas with large terrain relief, if the target plane is set too low (e.g., using the elevation at the foot of a hill), the actual shooting distance over hilltops may be shorter than the planned value. This can lead to insufficient image overlap, which may cause mesh holes or even reconstruction failure.
:::
