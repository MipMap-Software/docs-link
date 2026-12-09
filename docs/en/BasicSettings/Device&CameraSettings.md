---
title: "Device and Lens Settings"
sidebar_position: 3
---

## Device and Lens Settings

### Execution Device
This section shows the current wayline name, UAV model and gimbal model. Click the corresponding item to edit.

After changing the UAV or gimbal model, the software automatically validates the wayline parameters and removes parameters unsupported by the new device.

![](/img/en-img/executiondevice.jpg)

:::warning Notes
Changing device information may cause some wayline parameters to be lost. It is recommended to back up the current wayline using the "Duplicate Wayline" function before modification.
:::

---

### Select Lens
Different lenses have different image capture rates, which determine the maximum allowable flight speed. Select the lens matching the one actually used in flight when planning the wayline.

#### 1. Industrial-Grade UAVs
![](/img/en-img/lens.jpg)

Industrial-grade drones support selecting the capture lens used during wayline execution. You may select one or multiple lenses. When multiple lenses are selected, the aircraft captures imagery using all selected lenses while executing the wayline.

#### 2. Consumer-Grade UAVs
![](/img/en-img/lens2.jpg)

Consumer-grade drones do not support setting capture lenses or multi-lens selection inside the wayline. The lens selection here is mainly used to calculate the maximum allowable flight speed for the mission.

:::warning Notes
For consumer-grade drones, manually set the actual lens on the remote controller before running the wayline, and ensure it matches the selection in the software.

Do not use zoom, otherwise the captured imagery may not match the planned parameters, resulting in incorrect image overlap and degraded subsequent reconstruction.
:::
