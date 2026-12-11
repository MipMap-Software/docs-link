---
title: "Wayline Export"
sidebar_position: 4
---

## Wayline Export
![](/img/en-img/exportwayline.jpg)

Refer to [Interface Introduction](./Interface.md) for the wayline export entry.

The software supports exporting waylines to local storage or directly to DJI Fly and mobile storage devices. The main exported file is a wayline KMZ. When exporting locally, additional KML files for the survey area and non-interpolated flight track are included.

---

### 1. Wayline Split
:::tip
Enable split export when there are a large number of waypoints to prevent lag after the wayline is imported into the remote controller.
:::
After enabling wayline splitting, the system automatically generates multiple sub-wayline KMZ files. The algorithm ensures that flight attitude, recording tasks and other configurations of all sub-waylines remain consistent with the original wayline.

### 2. Export Wayline to Mobile Device
Click Export Wayline to Mobile Device to open the export panel.

#### General Mobile Devices (without DJI Fly / DJI Pilot)
![](/img/en-img/directexport.jpg)

The software automatically exports the wayline and wayline segments to the device's internal storage or the `Download` folder in internal storage.

#### DJI Pilot
DJI Pilot supports native wayline import. You can export directly to `Internal Storage/Download` on the device, or copy the files manually, then import the wayline inside DJI Pilot.

#### DJI Fly
DJI Fly does not provide a native wayline import entry. Waylines can only be loaded by **replacing an existing wayline file**, via automatic replacement or manual replacement.

##### Automatic Replacement
Only supported for DJI RC smart controllers and Android devices.

![](/img/en-img/replace.jpg)

Connect the controller or Android device to the computer via USB and switch to file transfer mode. The software reads the existing wayline list in DJI Fly. Select the target wayline to overwrite and start export; the software automatically replaces the wayline file and thumbnail.

:::tip
DJI Fly caches wayline thumbnails, so the old thumbnail may still be displayed after replacement. Locate the replaced wayline, rename it and save to refresh the thumbnail cache.
:::

##### Manual Replacement
For scenarios where the device cannot be recognized, or for iOS devices.
- **Android**: Connect the computer via USB, navigate to `Android\data\dji.go.v5\files\waypoint\`, select the target wayline to replace, delete the original KMZ, copy the exported wayline KMZ into this folder and rename it to the original filename.
![](/img/en-img/android.jpg)
- **iOS**: The computer cannot write directly into the iOS file directory. First transfer the KMZ file to the phone, then manually replace the target wayline folder under DJI Fly `wayline_mission\` on the phone. Select the target wayline, delete the original KMZ, copy the exported KMZ into this folder and rename it to the original filename.

### 3. Export to Local
Click the Export button to save the wayline-related files to a local folder on your computer.
