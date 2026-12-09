---
title: "Map Settings"
sidebar_position: 2
---

## Map Settings

![](/img/en-img/MapSettings.jpg)

The vertical toolbar on the right side of the map provides map-related functions, introduced from top to bottom as follows:

---

### 1. Camera Follow Settings

Click with the left mouse button to switch the camera follow mode. Camera follow takes effect during waypoint editing and flight simulation. There are three modes:

- **No follow**: The map view is independent of the aircraft. Dragging the map will not follow the aircraft position; you can freely control the map view separately.
- **Follow position**: The map automatically keeps the aircraft centered on the screen. You may freely rotate and tilt the view to observe the surroundings; the view direction is not locked to the aircraft.
- **Follow view**: The aircraft stays centered on the screen. The map view direction and rotation angle synchronize with the aircraft nose direction, aligning the view with the aircraft heading.

![](/img/en-img/camerafollow.jpg)

### 2. Flight Simulation

Click the icon to enter the flight simulation interface. See [Flight Simulation](../WaylineManager/FlightSimulation) for details.


### 3. Orientation Compass

The compass indicates the map orientation in real time. Left-click the compass to quickly reset the map to true north.

### 4. 2D / 3D Display Mode

This control indicates the current map camera mode:

- ![](/img/en-img/2D1.jpg): **Top-down 2D Mode**

- ![](/img/en-img/3D.jpg): **Perspective 3D Mode**

- ![](/img/en-img/2D.jpg): **Locked Top-down 2D Mode**

- Auto-switching: When tilting the camera with the middle mouse button, the view automatically switches to 2D if it is nearly top-down, and switches to 3D at a large camera tilt angle.
- Manual switching: Left-click the icon to force switching between 2D and 3D modes. When switched to locked 2D mode, map rotation is allowed but the camera tilt angle cannot be adjusted. Click again to return to 3D and unlock the tilt.
- Lock control: While in 2D mode, right-click the icon to manually enable or disable the 2D display lock.

### 5. Map Zoom

Left-click the plus icon ![](/img/en-img/plus.jpg) to zoom in the map scene; 

left-click the minus icon ![](/img/en-img/minus.jpg) to zoom out the map scene.

### 6. Locate

![](/img/en-img/locate.jpg)

Left-click the locate icon to open the locate panel, which supports three locating methods:

- **My Location**: Jump the map view to the approximate location of the current device.
- **Lon/Lat/Alt**: Manually enter the longitude, latitude and altitude of the target position. After confirmation, the map jumps and centers on this coordinate point.
- **Wayline**: Automatically reads the extent of the currently edited wayline and moves the map view to the wayline.

### 7. Basemap
Left-click the basemap icon to open the basemap selection panel and switch basemap resources as needed. **Satellite Basemap** and **Vector Basemap** are supported.

