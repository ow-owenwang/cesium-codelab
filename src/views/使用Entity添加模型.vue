<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import { BoundingSphere, Cartesian3, HeadingPitchRange, Math } from 'cesium'

let viewer
onMounted(() => {
  viewer = createViewer('cesiumContainer', {})

  const position = Cartesian3.fromDegrees(
    -123.0744619,
    44.0503706,
    0
  )

  const entity = viewer.entities.add({
    position,
    model: {
      uri: '/models/pyramid.glb',
      minimumPixelSize: 128,
      maximumScale: 20000
    }
  })

  // 方法一
  /*viewer.flyTo(entity)*/

  // 方法二
  /*const boundingSphere = new BoundingSphere(position, 100.0)

  viewer.camera.flyToBoundingSphere(boundingSphere, {
    duration: 3,
    offset: new HeadingPitchRange(
      Math.toRadians(0),
      Math.toRadians(-30),
      200.0
    )
  })*/

  // 方法三
  // 飞行到该位置（视角稍高一些）
  viewer.camera.flyTo({
    destination: position,
    orientation: {
      heading: Math.toRadians(0),
      pitch: Math.toRadians(-30),
      roll: 0.0
    }
  })
})
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
