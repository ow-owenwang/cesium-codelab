<template>
  <div id="cesiumContainer"></div>
</template>

<script setup>
import { onMounted } from "vue";
import {
  Rectangle,
  WebMapTileServiceImageryProvider,
} from "cesium";
import { createViewer } from "../../utils";

onMounted(async () => {
  // 设置默认视图范围（例如：北京市范围）
  const beijingBounds = Rectangle.fromDegrees(
    116.0,  // 西经
    39.7,   // 南纬
    116.8,  // 东经
    40.2    // 北纬
  );

  const viewer = createViewer("cesiumContainer", {
    // 可以设置初始视图范围
    // camera: {
    //   destination: beijingBounds
    // }
  });

  // 1. 添加天地图矢量底图（全国范围）
  const tdtVecLayer = viewer.imageryLayers.addImageryProvider(
    new WebMapTileServiceImageryProvider({
      url: "http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=3bfb9868e5867155296970898fb5db06",
      layer: "tdtBasicLayer",
      style: "default",
      format: "image/jpeg",
      tileMatrixSetID: "GoogleMapsCompatible",
    })
  );

  // 2. 添加天地图影像底图（全国范围）
  const tdtImgLayer = viewer.imageryLayers.addImageryProvider(
    new WebMapTileServiceImageryProvider({
      url: "http://t0.tianditu.com/img_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=img&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=3bfb9868e5867155296970898fb5db06",
      layer: "tdtBasicLayer",
      style: "default",
      format: "image/jpeg",
      tileMatrixSetID: "GoogleMapsCompatible",
    })
  );
  tdtImgLayer.show = false; // 默认隐藏影像图层

  // 3. 示例：限制图层显示范围（仅显示北京市区域）
  // 注意：天地图服务本身是全国范围的，但可以通过rectangle限制显示
  // tdtVecLayer.rectangle = beijingBounds;

  // 4. 示例：使用其他公开的WMTS服务
  // 以下是一些可用的公开WMTS服务示例：

  // 选项A：Terrestris OSM WMTS服务（全球，但可通过rectangle限制区域）
  // const osmWmtsLayer = viewer.imageryLayers.addImageryProvider(
  //   new WebMapTileServiceImageryProvider({
  //     url: "http://ows.terrestris.de/osm/service?service=wmts&request=GetTile&version=1.0.0&LAYER=osm&tileMatrixSet=EPSG:3857&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&format=image/png",
  //     layer: "osm",
  //     style: "default",
  //     format: "image/png",
  //     tileMatrixSetID: "EPSG:3857",
  //     maximumLevel: 19,
  //   })
  // );
  // osmWmtsLayer.rectangle = beijingBounds; // 限制显示范围

  // 选项B：GeoServer演示服务（包含区域数据）
  // const geoserverLayer = viewer.imageryLayers.addImageryProvider(
  //   new WebMapTileServiceImageryProvider({
  //     url: "http://demo.geoserver.org/geoserver/gwc/service/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=topp:states&tileMatrixSet=EPSG:900913&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&format=image/png",
  //     layer: "topp:states",
  //     style: "",
  //     format: "image/png",
  //     tileMatrixSetID: "EPSG:900913",
  //   })
  // );

  // 选项C：瑞士官方地图服务（主要覆盖瑞士区域）
  // const swissLayer = viewer.imageryLayers.addImageryProvider(
  //   new WebMapTileServiceImageryProvider({
  //     url: "https://wmts.geo.admin.ch/1.0.0/ch.swisstopo.pixelkarte-farbe/default/current/3857/{TileMatrix}/{TileRow}/{TileCol}.jpeg",
  //     layer: "ch.swisstopo.pixelkarte-farbe",
  //     style: "default",
  //     format: "image/jpeg",
  //     tileMatrixSetID: "EPSG:3857",
  //     maximumLevel: 18,
  //   })
  // );
  // const swissBounds = Rectangle.fromDegrees(5.9, 45.8, 10.5, 47.8);
  // swissLayer.rectangle = swissBounds;

  // 5. 设置相机视角到指定区域
  viewer.camera.setView({
    destination: beijingBounds,
  });

  console.log("图层列表:", viewer.imageryLayers);
});
</script>

<style scoped>
#cesiumContainer {
  width: 100%;
  height: 100vh;
}
</style>

