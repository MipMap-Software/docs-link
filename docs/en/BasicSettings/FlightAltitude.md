---
title: "Flight Altitude"
sidebar_position: 4
---
## Flight Altitude

Flight altitude defines the altitude reference used by the UAV during wayline missions. The software provides three modes: **Altitude Above Sea Level, Height Relative to Takeoff Point, and Height Above Ground Level**. Each mode uses a different calculation method and suits different mission scenarios.

![](/img/en-img/flightaltitude.jpg)

:::warning Notes
For consumer-grade UAVs, regardless of the selected altitude mode, the program will automatically convert it to **height relative to takeoff point**.

Therefore, the accuracy of the reference takeoff point is critical for consumer-grade UAVs; ensure it matches the actual takeoff position as closely as possible.

For industrial-grade UAVs, no such automatic conversion is performed. The mission runs using the selected altitude mode.
:::

---

### 1. Altitude Above Sea Level (ASL)
Select this mode when a specific absolute altitude is required. Set the target altitude, and the aircraft maintains this fixed altitude throughout the wayline execution.

### 2. Height Relative to Takeoff Point (ALT)
The takeoff position serves as the altitude reference. Set the height offset relative to the takeoff point, and the aircraft keeps this relative height constant during the mission.

Example: If the ellipsoidal height at the takeoff point is 200 m and the relative height is set to 100 m, the aircraft will fly at an ellipsoidal height of 300 m (200 + 100).

### 3. Height Above Ground Level (AGL)
Height above ground level is also known as **terrain follow flight**. The aircraft maintains a fixed vertical offset from the terrain or model surface, automatically adjusting its flight altitude as the surface rises and falls.

>[!tip] Tip
Terrain follow flight maintains consistent GSD and image overlap, which effectively prevents insufficient image overlap on hilltops caused by terrain undulation in mountain survey areas.

Example: AGL is set to 100 m:
- At waypoint A where the ground elevation is 20 m, the aircraft flies at 120 m (20 + 100).
- At waypoint B where the ground elevation is 60 m, the aircraft flies at 160 m (60 + 100).

![](/img/en-img/flightaltitude2.jpg)

#### a. Terrain Reference
Global terrain data is built into the software and can be used directly for terrain follow flight. For more precise terrain following, import the following data as altitude references. See [Add Layer](../LayerManager/LayerManager#_6-add-layer) for details.
- 3D Mesh (b3dm)
- 3D Point Cloud (pnts)
- Gaussian Splatting Model (Cesium Gaussian GLB Tiles)
- Terrain Data (GeoTiff)

#### b. Terrain Follow Rules
When multiple terrain datasets are available, the software selects the altitude reference automatically following this priority:

**3D Mesh / Point Cloud / Gaussian Splatting Model > Imported Terrain Data > Global Terrain Data**

Detailed rules:
- When multiple high-resolution local terrain datasets overlap, the later imported terrain takes precedence.
- When multiple meshes, point clouds or Gaussian datasets overlap, the highest elevation is used as the reference.
- For waypoint waylines, altitude is sampled within a 1 × 1 grid around each waypoint. If point cloud gaps exceed 1 m, valid altitude values may not be retrieved. This is an inherent limitation of data sampling.
