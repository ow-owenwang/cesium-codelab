<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import { GeoJsonDataSource, Color, Viewer, EntityCollection, HeadingPitchRange, BoundingSphere, Entity } from 'cesium'

let viewer: Viewer
// 定义不同图层的样式
const colors = [Color.RED, Color.GREEN, Color.BLUE]
const filenameList = [
  '2.廊坊临空边界.geojson',
  '5.城市主干道.geojson',
  '10.绿地.geojson'
]

const onClick = () => {
  viewer.dataSources.get(0).show = false
}

const onChangeColor = () => {
  viewer.dataSources.get(0).entities.values.forEach((entity: Entity) => {
    entity.polygon.material = Color.YELLOW.withAlpha(0.4)
    entity.polygon.outline = true
    entity.polygon.outlineColor = Color.BLACK
  })
}

async function loadGeoJsonLayersAndFlyToAll(viewer, arr) {
  const dataSourcePromises = filenameList.map((filename, index) => {
    const dataSource = new GeoJsonDataSource(`${filename}`)
    const url = `/geojson/${filename}`

    return dataSource.load(url, {
      stroke: colors[index % colors.length],
      fill: colors[index % colors.length],
      strokeWidth: 2,
      clampToGround: true
    }).then(() => {
      viewer.dataSources.add(dataSource)
      return dataSource
    })
  })

  const dataSources = await Promise.all(dataSourcePromises)

  // 收集所有图层中的实体
  const allEntities = dataSources.flatMap(ds => ds.entities.values)
  console.log(allEntities)

  if (allEntities.length > 0) {
    viewer.flyTo(allEntities, {
      duration: 2
      // offset: new HeadingPitchRange(0, -0.5, 1000)
    })
  } else {
    console.warn('没有可飞行的实体')
  }

  return dataSources
}

onMounted(() => {
  viewer = createViewer('cesiumContainer', {})


  // 加载多个 GeoJSON 图层
  /*const dataSourcePromises = filenameList.map((filename, index) => {
    const dataSource = new GeoJsonDataSource(`${filename}`)
    const url = `/geojson/${filename}`

    return dataSource.load(url, {
      stroke: Color.BLACK,
      fill: colors[index % colors.length].withAlpha(0.6),
      strokeWidth: 2,
      clampToGround: true
    }).then(() => {
      viewer.dataSources.add(dataSource)
      return dataSource
    })
  })*/

  // TODO: 此方法行不通，因为EntityCollection中不允许存在重复的id。与上面方式有什么区别？
  /*Promise.all(dataSourcePromises).then(dataSources => {
    // 合并所有图层的 entityCollection
    const allEntities = new EntityCollection()
    dataSources.forEach(ds => {
      ds.entities.values.forEach(entity => allEntities.add(entity))
    })

    // 飞行到所有图层范围
    viewer.flyTo(allEntities,
      {
        duration: 2, // 飞行持续时间（秒）
        offset: new HeadingPitchRange(0, -0.5, 0) // 可调整视角
      })
  })*/


  loadGeoJsonLayersAndFlyToAll(viewer, filenameList).then(dataSources => {
    console.log('所有图层已加载并飞到合适位置', dataSources)
  })
})
</script>

<template>
  <div id="cesiumContainer"></div>
  <div class="box">
    <span @click="onClick">隐藏</span><br>
    <span @click="onChangeColor">改变颜色</span>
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
