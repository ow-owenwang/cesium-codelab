<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import {
  BillboardCollection,
  Cartesian3,
  Color, CustomDataSource,
  PointPrimitive,
  PointPrimitiveCollection,
  PrimitiveCollection
} from 'cesium'

/*
对于大量点的显示，你可以选择：
	•	Entity + CustomDataSource：适用于较少的点，管理方便。
	•	Primitive 或 PointPrimitive：适用于大量点，性能更高。
	•	使用 GeoJSON 或 CZML 文件进行批量加载。
	•	使用 Clustering 来优化显示，避免点过于密集时降低性能。


Primitive 和 PointPrimitive 本身不支持直接设置自定义图标或图片。它们是针对渲染简单几何图形（如点、线、面等）而设计的，通常用于渲染高效的原始几何数据。

如果你需要显示带有自定义图标的点，建议使用 Billboard（通过 Entity）或 BillboardCollection（通过 PrimitiveCollection），它们可以方便地加载图片作为图标。


对于大规模的点数据，Cesium 提供了 PrimitiveCollection 和 BillboardCollection，可以更高效地渲染和管理大量的图形或标注。通过这些集合，你可以管理大量的点数据，控制它们的位置、图标和样式。
 */

let viewer
onMounted(() => {
  viewer = createViewer('cesiumContainer', {})

  // 1.加载geojson点数据？
  // 2.primitive批量撒点

  // 3.使用 BillboardCollection 批量渲染图标
  /*const scene = viewer.scene
  const billboardCollection = new BillboardCollection()
  scene.primitives.add(billboardCollection)

  const points = [
    { lon: 116.3913, lat: 39.9067, icon: '/logo.png' },
    { lon: 116, lat: 39.1, icon: '/logo.png' }
  ]

  points.forEach(pointData => {
    billboardCollection.add({
      position: Cartesian3.fromDegrees(pointData.lon, pointData.lat, 0),
      image: pointData.icon,
      width: 32,
      height: 32
    })
  })*/

  // 4.如果点非常密集，可以使用聚类（Clustering）来优化性能。Cesium 提供了 EntityCluster 或 BillboardCluster 来自动聚合临近的点。 https://sandcastle.com/index.html?src=Clustering.html


  // Entity + CustomDataSource
  // 如果不介意使用 Entity（尽管它相对于 Primitive 会有更多开销），Entity 也支持自定义图标。使用 CustomDataSource 可以批量管理和控制点。
  const dataSource = new CustomDataSource('myPoints')
  viewer.dataSources.add(dataSource)

  const points = [
    { lon: 116.3913, lat: 39.9067, icon: '/logo.png' },
    { lon: 116, lat: 39, icon: '/logo.png' }
  ]

  points.forEach(pointData => {
    dataSource.entities.add({
      position: Cartesian3.fromDegrees(pointData.lon, pointData.lat),
      billboard: {
        image: pointData.icon,
        width: 32,
        height: 32
      }
    })
  })
})
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
