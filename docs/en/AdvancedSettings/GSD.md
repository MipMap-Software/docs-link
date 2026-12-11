---
title: "GSD"
sidebar_position: 2
---

## GSD
GSD (Ground Sampling Distance) refers to the ground sampling distance, which stands for the actual ground size represented by one pixel in an image, usually expressed in cm/px.

![](/img/en-img/GSD2.jpg)

For waylines with oblique capture, the software displays both GSD and Oblique GSD:
- **GSD**: Ground sampling distance for nadir images.
- **Oblique GSD**: Ground sampling distance for oblique images.

These two parameters are linked. Changing one will automatically update the other. Nadir and oblique waylines share the same flight altitude, so separate altitude settings are not required.

### Linkage between GSD and Flight Altitude
When you modify the GSD value, the software adjusts the wayline altitude accordingly:
- **Decrease GSD**: Flight altitude drops, image resolution improves, and more ground object details are captured.
- **Increase GSD**: Flight altitude rises, image resolution decreases, and a single image covers a larger area.

:::tip Tip
A smaller GSD generally means a lower flight altitude, more images to be captured, and potentially longer mission time and heavier data processing workload. Set the value appropriately based on your required output accuracy.
:::
