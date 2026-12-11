---
title: "Interface"
sidebar_position: 1
---

## Layer Management

![](/img/en-img/LayerManager.jpg)

The layer management interface supports loading, visibility control and parameter configuration for terrain, orthophoto, mesh model, point cloud model and Gaussian Splatting model data.

---

### 1. Layer Search
Enter keywords in the search box. The layer list is filtered in real time to show only layers whose names contain matching keywords.

### 2. Layer Filtering

![](/img/en-img/layerfiltering.jpg)

Click the filter button to open the type filter dropdown panel. Filter by layer category to display only specified types and quickly hide irrelevant layers.

### 3. Collapse Layer Group
Click the collapse/expand button ![](/img/en-img/collapse.jpg) to collapse or expand the layer group.

### 4. Layer Group Visibility Control
Click the checkbox in front of the layer group ![](/img/en-img/control.jpg) to show or hide all layers inside the group in one batch.

### 5. Single Layer Visibility Control
Click the checkbox in front of the layer ![](/img/en-img/control.jpg) to independently show or hide the current layer.

### 6. Add Layer

Click the add button after the layer group ![](/img/en-img/add.jpg) to add a new layer within the current group.

![](/img/en-img/addlayer.jpg)

>[!tip]
 It is recommended to add data quickly via MipMap Desktop/Lite. MipMap Link can directly read local model outputs from Desktop/Lite under the same account to simplify the import workflow.

<table>
  <tbody>
    <tr>
      <td width="30%" align="center"><strong>Data Type</strong></td>
      <td width="70%" align="center"><strong>Supported Formats</strong></td>
    </tr>
    <tr>
      <td align="center">Terrain</td>
      <td align="center">GeoTiff, must use WGS84 ellipsoidal height</td>
    </tr>
    <tr>
      <td align="center">Orthophoto</td>
      <td align="center">Web Mercator ZXY Tiles</td>
    </tr>
    <tr>
      <td align="center">Mesh Model</td>
      <td align="center">B3dm Tiles</td>
    </tr>
    <tr>
      <td align="center">Point Cloud Model</td>
      <td align="center">Pnts Tiles</td>
    </tr>
    <tr>
      <td align="center">Gaussian Splatting Model</td>
      <td align="center">Glb Tiles</td>
    </tr>
  </tbody>
</table>

:::warning
MipMap Link only records the path of the original data and does not copy source files such as models and images. If the source files are moved or deleted, the layer will fail to load and render correctly.
:::

### 7. Clear Layer Group
Click the clear layer group button ![](/img/en-img/delete.jpg) to delete all layers in this group in batch. Please confirm before operation.

### 8. Zoom to Layer
Click the locate button ![](/img/en-img/locate2.jpg). The map view automatically pans, centers and zooms to the layer extent. The locate function will fail if the layer data source is invalid or the path is missing.

### 9. Edit Layer
Click the layer edit button ![](/img/en-img/edit.jpg) to open the layer configuration panel. You can modify the layer name, data file path, and adjust rendering parameters such as transparency and display style.

### 10. Delete Layer
Click the delete button ![](/img/en-img/delete.jpg) to remove the current single layer. Deleted layers cannot be recovered; please confirm before operation.
