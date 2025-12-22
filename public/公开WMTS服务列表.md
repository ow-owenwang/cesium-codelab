# 公开的WMTS服务列表

## 说明

以下是一些公开的、可用的WMTS服务。虽然大多数是全球或国家范围的，但可以通过`rectangle`限制显示区域。

**注意：** 这些服务的可用性和稳定性可能随时间变化，使用时请测试。

## 1. Terrestris OSM WMTS服务

**服务地址：** `http://ows.terrestris.de/osm/service`

**GetCapabilities：**
```
http://ows.terrestris.de/osm/service?service=wmts&request=GetCapabilities&version=1.0.0
```

**特点：**
- 基于OpenStreetMap数据
- 全球范围
- 免费使用
- 支持多种瓦片矩阵集

**在Cesium中使用：**

```javascript
const osmWmtsLayer = viewer.imageryLayers.addImageryProvider(
  new Cesium.WebMapTileServiceImageryProvider({
    url: "http://ows.terrestris.de/osm/service?service=wmts&request=GetTile&version=1.0.0&LAYER=osm&tileMatrixSet=EPSG:3857&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&format=image/png",
    layer: "osm",
    style: "default",
    format: "image/png",
    tileMatrixSetID: "EPSG:3857",
    maximumLevel: 19,
  })
);

// 限制显示范围（例如：只显示欧洲某城市）
const cityBounds = Rectangle.fromDegrees(8.5, 47.3, 8.6, 47.4); // 苏黎世
osmWmtsLayer.rectangle = cityBounds;
```

## 2. GeoServer Demo服务

**服务地址：** `http://demo.geoserver.org/geoserver/gwc/service/wmts`

**GetCapabilities：**
```
http://demo.geoserver.org/geoserver/gwc/service/wmts?service=wmts&request=GetCapabilities&version=1.0.0
```

**特点：**
- GeoServer官方演示服务
- 包含多个图层
- 可能包含区域数据
- 主要用于测试和演示

**在Cesium中使用：**

```javascript
// 示例：加载topp:states图层（美国各州）
const geoserverLayer = viewer.imageryLayers.addImageryProvider(
  new Cesium.WebMapTileServiceImageryProvider({
    url: "http://demo.geoserver.org/geoserver/gwc/service/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=topp:states&tileMatrixSet=EPSG:900913&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&format=image/png",
    layer: "topp:states",
    style: "",
    format: "image/png",
    tileMatrixSetID: "EPSG:900913",
  })
);
```

## 3. 瑞士官方地图服务（Swisstopo）

**服务地址：** `https://wmts.geo.admin.ch`

**GetCapabilities：**
```
https://wmts.geo.admin.ch/EPSG/3857/1.0.0/WMTSCapabilities.xml
```

**特点：**
- 瑞士官方地图服务
- 高质量的地图数据
- 主要覆盖瑞士区域
- 免费使用

**在Cesium中使用：**

```javascript
const swissLayer = viewer.imageryLayers.addImageryProvider(
  new Cesium.WebMapTileServiceImageryProvider({
    url: "https://wmts.geo.admin.ch/1.0.0/ch.swisstopo.pixelkarte-farbe/default/current/3857/{TileMatrix}/{TileRow}/{TileCol}.jpeg",
    layer: "ch.swisstopo.pixelkarte-farbe",
    style: "default",
    format: "image/jpeg",
    tileMatrixSetID: "EPSG:3857",
    maximumLevel: 18,
  })
);

// 限制到瑞士范围
const swissBounds = Rectangle.fromDegrees(5.9, 45.8, 10.5, 47.8);
swissLayer.rectangle = swissBounds;
```

## 4. 如何查找更多公开WMTS服务

### 方法1：搜索政府GIS平台

在搜索引擎中搜索：
- `"[城市名] GIS 服务 WMTS"`
- `"[城市名] 地理信息公共服务平台"`
- `"[城市名] 地图服务"`

### 方法2：访问GetCapabilities

如果找到可能的服务地址，尝试访问GetCapabilities：
```
http://服务地址/wmts?service=wmts&request=GetCapabilities&version=1.0.0
```

### 方法3：查看OGC服务列表

访问OGC（开放地理空间联盟）相关资源，查找成员组织提供的服务。

## 5. 测试服务是否可用

使用以下方法测试WMTS服务：

```javascript
// 1. 访问GetCapabilities
fetch('http://服务地址/wmts?service=wmts&request=GetCapabilities&version=1.0.0')
  .then(response => response.text())
  .then(xml => {
    console.log('GetCapabilities XML:', xml);
    // 解析XML，提取图层信息
  });

// 2. 测试GetTile请求
// 在浏览器中直接访问GetTile URL，看是否能返回图片
```

## 6. 注意事项

1. **服务稳定性**：公开服务可能不稳定，建议在生产环境中使用稳定的商业服务
2. **使用条款**：使用前请查看服务的使用条款和版权声明
3. **跨域问题**：某些服务可能有CORS限制，需要配置代理
4. **参数格式**：不同服务的参数格式可能不同，需要根据GetCapabilities调整

## 7. 推荐的服务查找方向

1. **地方政府平台**：很多城市有自己的GIS平台
2. **大学和研究机构**：可能提供区域数据服务
3. **开源项目**：如OpenStreetMap相关的服务
4. **国际组织**：如欧洲空间局等可能提供区域服务

