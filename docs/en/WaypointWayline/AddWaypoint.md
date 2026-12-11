---
title: "Add Waypoints"
sidebar_position: 4
---

## Add Waypoints

Click the ![](/img/en-img/waypointlist.jpg) button on the left panel to open the waypoint list panel and view all waypoints in the current wayline.

![](/img/en-img/addwaypoint.jpg)

---

### 1. Add a Waypoint at the Current Virtual Aircraft Position
In virtual flight preview mode, press the `Space` shortcut key or use the add action button to generate a waypoint at the virtual aircraft’s current position.
- The waypoint altitude is taken from the virtual aircraft’s current altitude; other parameters follow the global wayline configuration by default and can be edited separately later.
- If you have manually adjusted the virtual aircraft altitude, the waypoint altitude may differ from the global altitude parameters.

> [!tip] Press Shift + Space to insert a new waypoint after the currently selected waypoint. The new waypoint inherits all parameters of the selected waypoint.

### 2. Add a Waypoint Directly by Right-Clicking on the Map
After configuring the reference takeoff point, right-click the target location on the map and select **Add Waypoint** to create it.
Waypoints added this way **inherit global wayline parameters by default**, and each setting can be modified individually after creation.

When the wayline already contains waypoints, you may insert a new waypoint before or after the last waypoint.
Waypoints created this way **directly copy all parameters from the reference last waypoint**, and can be adjusted separately afterwards.

### 3. Waypoint Color Indicator
Waypoint icon colors help quickly identify waypoint status:

- **Green waypoint** ![](/img/en-img/Greenwaypoint.jpg): All waypoint parameters match the global wayline configuration.

- **Blue waypoint** ![](/img/en-img/Bluewaypoint.jpg): The waypoint parameters have been modified individually and differ from global settings.

- **Orange waypoint** ![](/img/en-img/Orangewaypoint.jpg): The waypoint has an exception warning, such as insufficient height above ground or invalid action parameters, which requires inspection and correction.
