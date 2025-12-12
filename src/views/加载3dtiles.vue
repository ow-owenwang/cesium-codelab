<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import { Cesium3DTileset, HeadingPitchRange, Matrix4 } from 'cesium'

let viewer
onMounted(async () => {
  viewer = createViewer('cesiumContainer', {})
  const tiles = await Cesium3DTileset.fromUrl('/tiles/loukuai/tileset.json', {
    enableDebugWireframe: true
  })
  const tileset = viewer.scene.primitives.add(tiles)

  // 等待 tileset 加载完成后再调整视角，否则 tileset.boundingSphere 可能未初始化
  await tileset.readyPromise

  // 将相机移动到 tileset 所在区域
  // viewer.zoomTo(tileset)

  // 或者使用平滑动画飞过去
  // viewer.flyTo(tileset)

  // 如果 tileset 的 boundingVolume 过大或者效果不理想，可以改用 tileset.boundingSphere 手动调整相机
  const boundingSphere = tileset.boundingSphere
  viewer.camera.viewBoundingSphere(boundingSphere, new HeadingPitchRange(0, -0.5, boundingSphere.radius * 2.0))
  viewer.camera.lookAtTransform(Matrix4.IDENTITY)

})
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
