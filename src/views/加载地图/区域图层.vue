<template>
  <div id="cesiumContainer"></div>
</template>
<script setup>
import {onMounted} from "vue";
import {
  Cartesian3,
  createOsmBuildingsAsync,
  Ion,
  Math as CesiumMath,
  Terrain,
  Viewer,
  Camera,
  Rectangle,
  SkyBox,
  WebMapTileServiceImageryProvider,
  ImageryLayer, ArcGisMapServerImageryProvider
} from "cesium";
import {createViewer} from "../../utils";
import * as Cesium from "cesium";


onMounted(async () => {
  Camera.DEFAULT_VIEW_RECTANGLE = Rectangle.fromDegrees(
      89.5,
      20.4,
      110.4,
      61.2
  )
  const viewer = createViewer("cesiumContainer", {

  });


  console.log(viewer.imageryLayers);
  const layer = viewer.imageryLayers.addImageryProvider(
      new Cesium.WebMapTileServiceImageryProvider({
        url: "/geoserver/geoserver/gwc/service/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=topp:states&tileMatrixSet=EPSG:900913&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&format=image/png",
        layer: "topp:states",
        style: "",
        format: "image/png",
        tileMatrixSetID: "EPSG:900913",
      })
  );

  layer.alpha = 1

  console.log(layer)


});
</script>
<style scoped></style>
