---
title: "Add POI"
sidebar_position: 9
---
## Add POI

### 1. Add POI by Right-clicking on the Map
After configuring the relative takeoff point, **right-click** on the target position on the map to **add a new POI**.

![](/img/en-img/addpoi.jpg)

:::tip
**Consumer UAVs currently only support the altitude mode of "Relative to Takeoff Point". When exporting or writing waylines, the system automatically converts the elevation to "Relative to Takeoff Point" internally. Therefore, the relative takeoff point should be consistent with the actual takeoff point as much as possible.**
:::

### 2. Edit a Single POI
#### Modify POI Position
After selecting and activating the POI, you can drag it on the map to quickly adjust its position and elevation:

- **Translate POI**: Hold the POI with the left mouse button and drag it, then release the mouse to update the position.

![](/img/en-img/movepoi.jpg)

- **Modify Elevation**: Hold `Alt` + left mouse button and drag the POI to adjust its height.

![](/img/en-img/movepoi2.jpg)

#### POI Right-click Menu
Select the target POI on the left panel and **right-click** to open the operation menu:

![](/img/en-img/editpoi.jpg)

* **Quick actions**: Delete the current POI, or apply this POI to all waypoints in one click.

* **Apply to specified waypoints**: Under the selected POI is the waypoint list. Click the icon ![](/img/en-img/poi.jpg) next to the corresponding waypoint to apply this POI to that waypoint.

### 3. Batch Edit POIs
#### Multi-select POIs
Before batch operations, use the following two methods in the left POI list to select multiple POIs:

* **Continuous selection**: Left-click to select the starting POI, then hold `Shift` and left-click the ending POI to select all POIs within this range.
* **Free selection**: Hold `Ctrl` and left-click POIs to individually add or remove them from the selection.

#### Batch Delete
Select multiple target POIs in the POI list and **right-click**, then choose batch delete in the pop-up menu to remove the selected POIs.

![](/img/en-img/editpoi2.jpg)

:::tip
Menu notation: **`(n)` denotes the specific POI index; `[n]` denotes the total number of selected POIs.**
:::
