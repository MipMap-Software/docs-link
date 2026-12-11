---
title: "Add Actions to a Single Waypoint"
sidebar_position: 5
---

## Add Actions to a Single Waypoint

When not in batch add mode, all actions are added based on the position of the virtual aircraft.

### 1. Add Actions to an Existing Waypoint

![](/img/en-img/addaction.jpg)

1. **Left-click to select the target waypoint** in the waypoint list on the left. The virtual aircraft will automatically move to this waypoint.
2. Expand the action library panel and **select the desired action**. The action is appended to the end of the action list of the current waypoint by default.

>[!tip] Shortcut for insertion:
Hold `Shift` and click an action to insert it after the currently selected action.

### 2. Add an Action at a Specified Position

![](/img/en-img/addaction2.jpg)

This method creates a waypoint and adds an action in one step, generating the waypoint at the virtual aircraft’s current position:
1. Navigate the aircraft to the target position;
2. Directly click an action in the action library: a new waypoint is created at the aircraft’s current position, and the selected action is added to this waypoint.

>[!tip] Shortcut for insertion:
Hold `Shift` and click an action in the action library to insert a new waypoint **after the currently selected waypoint**. The new waypoint inherits the parameters of the selected waypoint and automatically carries this action.

### 3. Apply Action Templates to Waypoints

![](/img/en-img/actiontemplate.jpg)

For waypoints with configured actions, you can reuse their action settings via the right-click menu:

1. Right-click a waypoint that contains actions, and select to copy all its actions as an action template.
2. Right-click another target waypoint, and select to apply the copied action template to this waypoint.

### 4. Lock / Unlock the Virtual Aircraft

When any waypoint is selected, the system automatically selects the last action command of that waypoint. The virtual aircraft jumps to the waypoint and enters the **Locked** state.

While locked, all state parameters of the virtual aircraft, including position and attitude, match the execution parameters of the current waypoint and its corresponding action.

![](/img/en-img/waypointaction.jpg)

:::tip
**Preview priority: If a specific action is selected, the aircraft preview shows the state for that action first. If no action is selected, the preview shows the aircraft’s departure state from the waypoint.**
:::

You can **unlock** the aircraft by flying it away from the current waypoint using keyboard controls, or by right-clicking on the map and choosing "Fly to here".

![](/img/en-img/flytohere.jpg)
