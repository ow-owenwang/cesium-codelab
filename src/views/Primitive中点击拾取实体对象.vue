<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import {
  BoundingSphere,
  Cartesian3,
  Ellipsoid,
  HeadingPitchRange,
  HeadingPitchRoll,
  Model,
  Transforms,
  Math, ScreenSpaceEventType, defined
} from 'cesium'

let viewer
onMounted(async () => {
  viewer = createViewer('cesiumContainer', {})

  const position = Cartesian3.fromDegrees(
    -123.0744619,
    44.0503706,
    5000
  )
  const headingPositionRoll = new HeadingPitchRoll()
  const fixedFrameTransform = Transforms.localFrameToFixedFrameGenerator(
    'north',
    'west'
  )
  try {
    const model = await Model.fromGltfAsync({
      url: '/models/Air.glb',
      modelMatrix: Transforms.headingPitchRollToFixedFrame(
        position,
        headingPositionRoll,
        Ellipsoid.WGS84,
        fixedFrameTransform
      ),
      minimumPixelSize: 128,
      maximumScale: 2000
    })

    model.customInfo = {
      name: '飞机',
      status: '就绪'
    }

    viewer.scene.primitives.add(model)

    viewer.camera.flyTo({
      destination: position,
      orientation: {
        heading: 0,       // 正北
        pitch: -0.5,      // 俯视角（弧度）
        roll: 0
      }
    })
  } catch (error) {
    console.log(`Failed to load model. ${error}`)
  }

  // 方法一
  viewer.screenSpaceEventHandler.setInputAction((event) => {
    const pickedObject = viewer.scene.pick(event.position)
    if (defined(pickedObject)) {
      console.log('点击的实体信息：', pickedObject.primitive.customInfo)
    }
  }, ScreenSpaceEventType.LEFT_CLICK)


})
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
