<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import { Cartesian3, Color } from 'cesium'

let viewer
onMounted(() => {
  viewer = createViewer('cesiumContainer', {})

  // 监听地球瓦片加载进度
  const removeListener = viewer.scene.globe.tileLoadProgressEvent.addEventListener((count) => {
    console.log(count)
    if (count === 0) {
      // 所有地球瓦片加载完成后添加实体
      addEntities()
      removeListener() // 移除监听器
    }
  })


})

function addEntities() {
  viewer.entities.add({
    name: 'Blue box',
    position: Cartesian3.fromDegrees(-114.0, 40.0, 300000.0),
    box: {
      dimensions: new Cartesian3(400000.0, 300000.0, 500000.0),
      material: Color.BLUE
    }
  })

  viewer.entities.add({
    name: 'Red box with black outline',
    position: Cartesian3.fromDegrees(-107.0, 40.0, 300000.0),
    box: {
      dimensions: new Cartesian3(400000.0, 300000.0, 500000.0),
      material: Color.RED.withAlpha(0.5),
      outline: true,
      outlineColor: Color.BLACK
    }
  })

  viewer.entities.add({
    name: 'Yellow box outline',
    position: Cartesian3.fromDegrees(-100.0, 40.0, 300000.0),
    box: {
      dimensions: new Cartesian3(400000.0, 300000.0, 500000.0),
      fill: false,
      outline: true,
      outlineColor: Color.GREEN
    }
  })

  viewer.zoomTo(viewer.entities)

}
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
