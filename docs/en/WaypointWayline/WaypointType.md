---
title: "Waypoint Type"
sidebar_position: 10
---
## Waypoint Type

![](/img/en-img/waypointtype.jpg)

① on the left is the global waypoint type setting; ② on the right is the type setting for the selected single waypoint.

- **Stop-at-waypoint type**: The aircraft decelerates, stops and hovers upon reaching each waypoint. Frequent acceleration and deceleration will **consume more power**.
- **Pass-through / early-turn type**: The aircraft does not stop at waypoints and transitions smoothly. The flight path is more continuous and **more power-efficient**.

### 1. Coordinated Turn
![](/img/en-img/CoordinatedTurn.jpg)

The aircraft starts turning in advance before approaching the waypoint. The trajectory is a smooth circular arc and does not pass through the waypoint.

### 2. Straight Line Flight
![](/img/en-img/StraightFlight.jpg)

The aircraft flies straight to the waypoint and hovers. After finishing waypoint actions, it turns to fly to the next waypoint.

### 3. Smooth Pass‑through
![](/img/en-img/Smooth.jpg)

The aircraft passes the waypoint, but not along a straight line. It starts turning at a certain distance in advance.

### 4. Curved Flight
![](/img/en-img/Curved.jpg)

The aircraft flies along a Bezier curve.

The curved flight path may deviate significantly from the straight path. The straight path is shown as a dashed line in the same color (not the actual flight path), while the curved path is the one executed.

:::warning
When the elevation difference between waypoints is large in curved flight, the flight segment may bend downward and cause elevation drop. This feature may lead to flight safety incidents. It is recommended to carefully check every flight segment during route planning.

![](/img/en-img/Curved2.jpg)

(Elevation drop between curved flight segments)
:::
