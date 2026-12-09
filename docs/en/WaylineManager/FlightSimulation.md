---
title: "Flight Simulation"
sidebar_position: 5
---

## Flight Simulation
![](/img/en-img/flightsimulation.jpg)

The flight simulation function is used to preview the flight workflow of the wayline in advance. After entering simulation mode, the map dynamically renders the aircraft, gimbal attitude and the entire flight process. You can directly preview the aerial perspective, flight trajectory and mission status, and detect issues such as improper wayline design, view occlusion and abnormal altitude in advance to greatly reduce field operation risks.

:::warning
Flight simulation is a software simulation. It cannot reproduce complex on-site conditions such as real weather, terrain obstacles and equipment errors. It is only for wayline preview reference. **The actual field flight operation shall be subject to the on-site environment.**
:::

---

### 1. Camera Selection
Switch the preview camera for simulation to meet different preview requirements.

### 2. Map Switching
Switch the main map window for flexible preview.

- **Camera View (Virtual Lens View)**: Simulates the first-person shooting perspective of the onboard camera and reproduces the actual aerial footage;
- **Map View (Global View)**: Displays the aircraft flight trajectory from a global map perspective, making it easy to check the overall wayline direction and waypoint positions.

### 3. Simulation Control
Comprehensive playback controls are provided for fine-grained customization of the simulation process:
- Custom simulation speed;
- Jump precisely to a specified waypoint, or quickly switch to the previous / next waypoint.

The simulation interface includes a data dashboard that synchronously displays all mission parameters of the virtual aircraft with real-time updates:
- Flight status: real-time flight speed, aircraft yaw angle;
- Gimbal attitude: gimbal pitch, roll and yaw angles;
- Altitude data: AGL (height above ground level), ASL (altitude above sea level), ALT (height relative to the takeoff point), for multi-dimensional verification of flight altitude safety.

### 4. Video Rendering
![](/img/en-img/render.jpg)

This function can render the full simulated aerial view into a video file, together with an SRT subtitle file containing location information. The output can be imported into MipMap Desktop for pre-assessment of 3D reconstruction quality and wayline optimization tests.

:::tip
1. **Prerequisite**: Video rendering is only available when the main map is switched to the virtual lens view;
2. **Notes**: Do not minimize the software window during video rendering or recording, otherwise frame stuttering and a sharp drop in frame rate will occur and degrade the output video quality;
3. **Custom Settings**:
   - Drag the range slider to select the simulation time segment to render and capture the required mission clip precisely;
   - Set a separate simulation speed for video rendering;
   - Hide the globe base map to simplify the view.
:::

