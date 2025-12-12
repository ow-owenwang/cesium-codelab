<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import { Viewer } from 'cesium'
import * as Cesium from 'cesium'

let viewer: Viewer

class DrawManager {
  constructor(viewer) {
    this.viewer = viewer
    this.handler = null
    this.activeShape = null
    this.activeShapePoints = []
    this.floatingPoint = null
  }

  clear() {
    if (this.handler) {
      this.handler.destroy()
      this.handler = null
    }
    this.activeShape = null
    this.activeShapePoints = []
    this.floatingPoint = null
  }

  drawPoint(callback) {
    this.clear()
    this.handler = new Cesium.ScreenSpaceEventHandler(this.viewer.canvas)

    this.handler.setInputAction((event) => {
      const cartesian = this.viewer.scene.pickPosition(event.position)
      if (!Cesium.defined(cartesian)) return

      const entity = this.viewer.entities.add({
        position: cartesian,
        point: { pixelSize: 10, color: Cesium.Color.RED }
      })

      this.clear()
      if (callback) callback(cartesian, entity)
    }, Cesium.ScreenSpaceEventType.LEFT_CLICK)
  }

  drawPolyline(callback) {
    this.clear()
    this.handler = new Cesium.ScreenSpaceEventHandler(this.viewer.canvas)

    this.handler.setInputAction((event) => {
      const earthPosition = this.viewer.scene.pickPosition(event.position)
      if (!Cesium.defined(earthPosition)) return

      if (this.activeShapePoints.length === 0) {
        this.activeShapePoints.push(earthPosition)

        this.floatingPoint = this.viewer.entities.add({
          position: earthPosition,
          point: { pixelSize: 8, color: Cesium.Color.YELLOW }
        })

        this.activeShape = this.viewer.entities.add({
          polyline: {
            positions: new Cesium.CallbackProperty(() => this.activeShapePoints, false),
            width: 3,
            material: Cesium.Color.BLUE
          }
        })
      }
      this.activeShapePoints.push(earthPosition)
    }, Cesium.ScreenSpaceEventType.LEFT_CLICK)

    this.handler.setInputAction((event) => {
      if (!Cesium.defined(this.floatingPoint)) return
      const newPosition = this.viewer.scene.pickPosition(event.endPosition)
      if (!Cesium.defined(newPosition)) return
      this.activeShapePoints.pop()
      this.activeShapePoints.push(newPosition)
      this.floatingPoint.position.setValue(newPosition)
    }, Cesium.ScreenSpaceEventType.MOUSE_MOVE)

    this.handler.setInputAction(() => {
      const positions = [...this.activeShapePoints]
      this.clear()
      if (callback) callback(positions)
    }, Cesium.ScreenSpaceEventType.RIGHT_CLICK)
  }

  drawPolygon(callback) {
    this.clear()
    this.handler = new Cesium.ScreenSpaceEventHandler(this.viewer.canvas)

    this.handler.setInputAction((event) => {
      const earthPosition = this.viewer.scene.pickPosition(event.position)
      if (!Cesium.defined(earthPosition)) return

      if (this.activeShapePoints.length === 0) {
        this.activeShapePoints.push(earthPosition)

        this.floatingPoint = this.viewer.entities.add({
          position: earthPosition,
          point: { pixelSize: 8, color: Cesium.Color.YELLOW }
        })

        this.activeShape = this.viewer.entities.add({
          polygon: {
            hierarchy: new Cesium.CallbackProperty(() => this.activeShapePoints, false),
            material: Cesium.Color.GREEN.withAlpha(0.5),
            outline: true,
            outlineColor: Cesium.Color.BLACK
          }
        })
      }
      this.activeShapePoints.push(earthPosition)
    }, Cesium.ScreenSpaceEventType.LEFT_CLICK)

    this.handler.setInputAction((event) => {
      if (!Cesium.defined(this.floatingPoint)) return
      const newPosition = this.viewer.scene.pickPosition(event.endPosition)
      if (!Cesium.defined(newPosition)) return
      this.activeShapePoints.pop()
      this.activeShapePoints.push(newPosition)
      this.floatingPoint.position.setValue(newPosition)
    }, Cesium.ScreenSpaceEventType.MOUSE_MOVE)

    this.handler.setInputAction(() => {
      const positions = [...this.activeShapePoints]
      this.clear()
      if (callback) callback(positions)
    }, Cesium.ScreenSpaceEventType.RIGHT_CLICK)
  }
}

const onClick = () => {

}


onMounted(() => {
  viewer = createViewer('cesiumContainer', {})

  const draw = new DrawManager(viewer);
  draw.drawPolyline((positions) => {
    console.log("Polyline finished with positions:", positions);
  });
})
</script>

<template>
  <div id="cesiumContainer"></div>
  <div class="box">
    <span @click="onClick">绘制</span><br>
  </div>
</template>

<style scoped>
.box {
  position: absolute;
  left: 20px;
  top: 20px;
  color: #fff;
  background-color: #000;
  cursor: pointer;
}
</style>
