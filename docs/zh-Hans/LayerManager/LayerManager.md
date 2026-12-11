---
title: "界面介绍"
sidebar_position: 1
---

## 图层管理

![](/img/cn-img/图层管理.jpg)


图层管理界面支持地形、正射影像、网格模型、点云模型、高斯泼溅模型数据加载、显隐控制与参数配置。

---

### 1. 图层搜索
在搜索框输入关键词，图层列表实时过滤，仅展示图层名称包含匹配关键词的图层。

### 2. 图层过滤

![](/img/cn-img/图层过滤2.jpg)

点击过滤按钮，弹出类型筛选下拉面板，可以按图层类别筛选，只展示指定类型图层，快速收拢无关图层。

### 3. 折叠图层组
点击![](/img/cn-img/折叠.jpg)折叠/展开按钮，控制图层组的收起与展开。

### 4. 图层组显隐控制
点击图层组前方勾选框![](/img/cn-img/显隐.jpg)，一键批量控制该图层组内全部图层的显示或隐藏。

### 5. 单个图层显隐控制
点击图层前方勾选框![](/img/cn-img/显隐.jpg)，单独控制当前图层的显示与隐藏。

### 6. 添加图层

点击图层组后的添加按钮![](/img/cn-img/添加.jpg)，在当前图层组内新增图层。

![](/img/cn-img/添加模型.jpg)

>[!tip] 提示
推荐使用MipMap Desktop/Lite快捷添加数据，MipMap Link可直接读取同账号下Desktop/Lite的本地模型成果，简化导入流程。

<table>
  <tbody>
    <tr>
      <td width="30%" align="center"><strong>数据类型</strong></td>
      <td width="70%" align="center"><strong>支持的格式</strong></td>
    </tr>
    <tr>
      <td align="center">地形</td>
      <td align="center">GeoTiff、必须为WGS84椭球高</td>
    </tr>
    <tr>
      <td align="center">正射影像</td>
      <td align="center">Web Mercator ZXY Tiles</td>
    </tr>
    <tr>
      <td align="center">网格模型</td>
      <td align="center">B3dm Tiles</td>
    </tr>
    <tr>
      <td align="center">点云模型</td>
      <td align="center">Pnts Tiles</td>
    </tr>
    <tr>
      <td align="center">高斯泼溅模型</td>
      <td align="center">Glb Tiles</td>
    </tr>
  </tbody>
</table>

:::warning 注意事项
MipMap Link仅记录原始数据路径，不会复制模型、影像等源文件。如果源文件被移动、删除，图层将加载失败、无法正常渲染。
:::

### 7. 清空图层组
点击清空图层组按钮![](/img/cn-img/删除.jpg)，批量删除该图层组内全部图层，操作前请确认。

### 8. 定位到图层位置
点击定位按钮![](/img/cn-img/定位2.jpg)，地图视图自动跳转并居中缩放至该图层范围；若图层数据源失效、路径丢失，定位功能会执行失败。

### 9. 编辑图层
点击图层编辑按钮![](/img/cn-img/编辑.jpg)，打开图层配置面板，支持修改图层名称、数据文件路径，以及调整各类渲染参数（透明度、显示样式等）。

### 10. 删除图层
点击删除按钮![](/img/cn-img/删除.jpg)，移除当前单条图层，删除后无法恢复，操作前请确认。
