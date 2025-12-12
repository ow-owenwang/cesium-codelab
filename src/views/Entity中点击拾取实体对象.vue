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
  Math, ScreenSpaceEventType, defined, JulianDate
} from 'cesium'

let viewer
onMounted(async () => {
  viewer = createViewer('cesiumContainer', {})

  const position = Cartesian3.fromDegrees(
    -123.0744619,
    44.0503706,
    0
  )

  const entity = viewer.entities.add({
    position,
    model: {
      uri: '/models/Air.glb',
      minimumPixelSize: 128,
      maximumScale: 20000,
      runAnimations: true // 是否运行模型自带的动画
    },
    properties: {
      id: 1000,
      status: 'active'
    }
  })

  entity.customInfo = { name: '摄像头A', ip: '192.168.1.1' }

  viewer.flyTo(entity)

  // 方法一
  viewer.screenSpaceEventHandler.setInputAction((event) => {
    const pickedObject = viewer.scene.pick(event.position)
    if (defined(pickedObject) && pickedObject.id) {
      // entity.properties 是 PropertyBag，每个属性都是一个 Property 类型（如 ConstantProperty, TimeIntervalCollectionProperty 等），它可能是时间变化的，所以访问时需要提供时间。
      const currentTime = viewer.clock.currentTime
      const status = entity.properties.status.getValue(currentTime)
      console.log(status)

      // 如果属性是静态的，可以简写
      console.log('点击的实体信息：', pickedObject.id.properties.getValue())

      // 如果你不需要时间支持，也可以直接在实体上挂普通属性
      console.log(entity.customInfo)
    }
  }, ScreenSpaceEventType.LEFT_CLICK)

  // 方法二
  /*viewer.selectedEntityChanged.addEventListener((entity) => {
    if (defined(entity)) {
      console.log('选中的实体信息：', entity.properties.getValue())
      console.log('选中的实体信息：', entity.properties.getValue(JulianDate.now()))
    }
  })*/

})
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
