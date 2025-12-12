<script setup lang="ts">
import { onBeforeMount, onMounted, ref } from 'vue'
import { createViewer } from '@/utils'
import { Cartesian3, Color, PolygonHierarchy, Viewer } from 'cesium'

// 多边形实体的引用
let polygonEntity = null
let viewer: Viewer


// 当前状态：false = 简单多边形，true = 带孔多边形
const  isHoleMode = ref(false)

// 定义外边界坐标（北京附近的一个矩形区域）
const outerBoundary = [
  Cartesian3.fromDegrees(116.3, 39.9),  // 左上
  Cartesian3.fromDegrees(116.5, 39.9),  // 右上
  Cartesian3.fromDegrees(116.5, 39.7),  // 右下
  Cartesian3.fromDegrees(116.3, 39.7)   // 左下
]

// 定义内孔坐标（在外边界内部的一个小矩形）
const innerHole = new PolygonHierarchy([
  Cartesian3.fromDegrees(116.35, 39.85),  // 小矩形左上
  Cartesian3.fromDegrees(116.35, 39.8),   // 小矩形左下
  Cartesian3.fromDegrees(116.45, 39.8),   // 小矩形右下
  Cartesian3.fromDegrees(116.45, 39.85)   // 小矩形右上
])

// 创建初始的多边形（简单多边形，只有 positions）
function createSimplePolygon() {
  // 只传一个参数：positions
  const hierarchy = new PolygonHierarchy(outerBoundary)

  polygonEntity = viewer.entities.add({
    polygon: {
      hierarchy: hierarchy,
      material: Color.BLUE.withAlpha(0.5),
      outline: true,
      outlineColor: Color.BLUE,
      height: 0,
      extrudedHeight: 0
    }
  })
}

// 创建带孔的多边形（传两个参数：positions + holes）
function createPolygonWithHole() {
  // 传两个参数：positions 和 holes 数组
  const hierarchy = new PolygonHierarchy(outerBoundary, [innerHole])

  polygonEntity = viewer.entities.add({
    polygon: {
      hierarchy: hierarchy,
      material: Color.RED.withAlpha(0.5),
      outline: true,
      outlineColor: Color.RED,
      height: 0,
      extrudedHeight: 0
    }
  })
}

onMounted(() => {
  viewer = createViewer('cesiumContainer', {})

  // 初始化：创建简单多边形
  createSimplePolygon()

  // 设置相机视角，聚焦到多边形区域
  viewer.camera.setView({
    destination: Cartesian3.fromDegrees(116.4, 39.8, 50000)
  })
})


// 切换函数
function togglePolygon() {
  // 删除当前的多边形
  if (polygonEntity) {
    viewer.entities.remove(polygonEntity)
    polygonEntity = null
  }

  // 切换状态
  isHoleMode.value = !isHoleMode.value

  // 根据状态创建不同的多边形
  if (isHoleMode.value) {
    // 状态2：带孔多边形（传两个参数）
    createPolygonWithHole()
  } else {
    // 状态1：简单多边形（只传一个参数）
    createSimplePolygon()
  }
}


onBeforeMount(() => {
  if (polygonEntity) {
    viewer.entities.remove(polygonEntity);
  }
})
</script>

<template>
  <div>
    <div id="cesiumContainer"></div>
    <button id="toggleButton" @click="togglePolygon">{{isHoleMode ? '切换到简单多边形' : '切换到带孔多边形'}}</button>
  </div>
</template>

<style scoped>
#cesiumContainer {
  width: 100vw;
  height: 100vh;
}

#toggleButton {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 1000;
  padding: 10px 20px;
  font-size: 16px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

#toggleButton:hover {
  background-color: #45a049;
}
</style>
