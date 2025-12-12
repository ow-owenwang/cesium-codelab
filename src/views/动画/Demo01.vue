<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import { CallbackProperty, ClassificationType, Rectangle, Math, Color } from 'cesium'

/*
CallbackProperty 允许 Cesium 在每一帧动态获取最新的旋转值，从而产生持续旋转的效果。

Cesium.ClassificationType.TERRAIN 的作用是控制矩形如何进行分类，以影响它的显示方式。在 Cesium 中，classificationType 主要用于裁剪、遮罩或混合渲染，通常与 GroundPrimitive 或 Entity.rectangle 搭配使用。
Cesium.ClassificationType.TERRAIN  // 仅对地形(Terrain)进行分类
Cesium.ClassificationType.CESIUM_3D_TILE  // 仅对3D Tiles（如建筑）进行分类
Cesium.ClassificationType.BOTH  // 同时对地形和3D Tiles 进行分类

当 classificationType 设置为 Cesium.ClassificationType.TERRAIN 时：
	•	该矩形将只影响地形表面，不会影响 3D Tiles（如城市建筑）。
	•	这意味着它可以用于遮罩（masking）、高亮（highlighting）或剪切（clipping） 地形，而不会影响建筑模型。

实际应用
	1.	遮挡地形（例如高亮选中的区域）
	2.	裁剪地形（如挖坑、显示地下部分）
	3.	仅影响地形而不影响建筑（避免影响 3D Tiles 模型）

如果你的场景中有地形和 3D Tiles 建筑，而你只希望矩形影响地形，不影响建筑，就可以使用 Cesium.ClassificationType.TERRAIN。
 */

let viewer
onMounted(() => {
  viewer = createViewer('cesiumContainer', {})

  let rotation = Math.toRadians(30)

  function getRotationValue() {
    rotation += 0.005
    return rotation
  }

  viewer.entities.add({
    name: 'Rotating rectangle with rotating texture coordinate',
    rectangle: {
      coordinates: Rectangle.fromDegrees(-92.0, 30.0, -76.0, 40.0),
      material: '/logo.png',
      // material: Color.RED.withAlpha(0.4),
      outline: true,
      outlineColor: Color.RED, // 材质不是图片时有效
      rotation: new CallbackProperty(getRotationValue, false), // 控制矩形本身的旋转角度，使其随着时间变化。
      stRotation: new CallbackProperty(getRotationValue, false), // 影响矩形表面的纹理坐标旋转，即矩形上的图片也会旋转，而不仅仅是矩形的边界旋转。
      classificationType: ClassificationType.TERRAIN
    }
  })

})
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
