# WMTS区域服务在Cesium中的使用

## 问题：如何加载只显示固定区域（城市或省份）的WMTS服务？

### 解决方案概述

大多数公开的WMTS服务（如天地图）都是全国或全球范围的，但可以通过以下方式实现区域限制：

1. **使用rectangle限制显示范围**（推荐）
2. **使用专门的区域WMTS服务**（如果可用）
3. **组合多个图层**（底图+区域图层）

## 方法1：使用rectangle限制显示范围

即使WMTS服务本身是全国范围的，也可以通过设置`rectangle`属性来限制图层的显示区域。

### 示例：限制天地图只显示北京市

```javascript
import { Rectangle, WebMapTileServiceImageryProvider } from "cesium";

const viewer = new Cesium.Viewer('cesiumContainer');

// 添加天地图矢量底图
const tdtLayer = viewer.imageryLayers.addImageryProvider(
  new WebMapTileServiceImageryProvider({
    url: "http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=YOUR_KEY",
    layer: "tdtBasicLayer",
    style: "default",
    format: "image/jpeg",
    tileMatrixSetID: "GoogleMapsCompatible",
  })
);

// 限制显示范围（北京市）
const beijingBounds = Rectangle.fromDegrees(
  116.0,  // 西经
  39.7,   // 南纬
  116.8,  // 东经
  40.2    // 北纬
);
tdtLayer.rectangle = beijingBounds;

// 设置相机视角
viewer.camera.setView({
  destination: beijingBounds,
});
```

### 常用城市/省份的经纬度范围

```javascript
// 北京市
const beijing = Rectangle.fromDegrees(116.0, 39.7, 116.8, 40.2);

// 上海市
const shanghai = Rectangle.fromDegrees(120.8, 31.1, 121.9, 31.9);

// 广州市
const guangzhou = Rectangle.fromDegrees(113.0, 22.7, 113.5, 23.4);

// 深圳市
const shenzhen = Rectangle.fromDegrees(113.7, 22.4, 114.6, 22.9);

// 浙江省
const zhejiang = Rectangle.fromDegrees(118.0, 27.0, 123.0, 31.5);

// 广东省
const guangdong = Rectangle.fromDegrees(109.5, 20.0, 117.5, 25.5);

// 四川省
const sichuan = Rectangle.fromDegrees(97.3, 26.0, 110.1, 34.3);
```

## 方法2：查找专门的区域WMTS服务

### 可能的服务来源

1. **地方政府GIS平台**
   - 很多城市和省份都有自己的GIS平台
   - 可能提供WMTS服务
   - 需要查找当地的地理信息公共服务平台

2. **天地图地方节点**
   - 天地图有地方节点，可能提供区域服务
   - 例如：天地图·北京、天地图·上海等
   - 访问地址通常是：`http://[城市].tianditu.gov.cn`

3. **其他公开服务**
   - 一些研究机构或大学可能提供区域服务
   - 需要具体查找

### 示例：使用地方天地图服务（如果可用）

```javascript
// 示例：天地图·北京（如果存在）
const beijingTdtLayer = viewer.imageryLayers.addImageryProvider(
  new WebMapTileServiceImageryProvider({
    url: "http://beijing.tianditu.gov.cn/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&tk=YOUR_KEY",
    layer: "tdtBasicLayer",
    style: "default",
    format: "image/jpeg",
    tileMatrixSetID: "GoogleMapsCompatible",
  })
);
```

## 方法3：组合多个图层

可以组合使用全国底图和区域图层：

```javascript
// 1. 添加全国底图（透明度较低）
const baseLayer = viewer.imageryLayers.addImageryProvider(
  new WebMapTileServiceImageryProvider({
    url: "http://t0.tianditu.com/vec_w/wmts?...",
    layer: "tdtBasicLayer",
    style: "default",
    format: "image/jpeg",
    tileMatrixSetID: "GoogleMapsCompatible",
  })
);
baseLayer.alpha = 0.3; // 设置透明度

// 2. 添加区域图层（如果有专门的区域服务）
const regionLayer = viewer.imageryLayers.addImageryProvider(
  new WebMapTileServiceImageryProvider({
    url: "YOUR_REGION_WMTS_URL?...",
    layer: "regionLayer",
    style: "default",
    format: "image/png",
    tileMatrixSetID: "GoogleMapsCompatible",
  })
);
```

## 完整示例代码

参考 `cesium-wmts-example.vue` 文件，其中包含：
- 加载天地图矢量底图
- 加载天地图影像底图
- 设置显示范围限制
- 设置相机视角

## 如何查找区域WMTS服务？

### 1. 搜索地方政府GIS平台

在搜索引擎中搜索：
- "[城市名] 地理信息公共服务平台"
- "[城市名] GIS 服务"
- "[城市名] 地图服务 WMTS"

### 2. 查看天地图地方节点

访问天地图官网，查看是否有地方节点服务。

### 3. 使用GetCapabilities测试

如果找到可能的WMTS服务地址，可以尝试访问GetCapabilities：
```
http://服务地址/wmts?service=wmts&request=GetCapabilities&version=1.0.0
```

查看返回的XML，确认：
- 是否有区域限制的图层
- 服务的参数格式
- 是否需要密钥

## 注意事项

1. **rectangle的限制**
   - `rectangle`只是限制显示，不会减少数据加载
   - 瓦片仍然会从全国范围的服务中加载
   - 只是超出范围的部分不显示

2. **性能考虑**
   - 如果只是显示区域，建议设置合适的`maximumLevel`
   - 避免加载过多不必要的瓦片

3. **服务可用性**
   - 公开的WMTS服务可能不稳定
   - 建议使用稳定的商业服务或自建服务

## 总结

| 方法 | 优点 | 缺点 | 适用场景 |
|-----|------|------|---------|
| **rectangle限制** | 简单易用，适用于任何WMTS服务 | 仍会加载全国数据 | 快速实现区域显示 |
| **区域WMTS服务** | 数据量小，性能好 | 需要找到合适的服务 | 有专门的区域服务时 |
| **组合图层** | 灵活，可叠加 | 配置复杂 | 需要多层叠加时 |

**推荐方案：**
- 如果没有专门的区域服务，使用**方法1（rectangle限制）**是最实用的方案
- 配合设置相机视角，可以实现很好的区域显示效果

