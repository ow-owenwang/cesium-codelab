<script setup lang="ts">
import { onMounted } from 'vue'
import { createViewer } from '@/utils'
import { Cartesian3, Color, GeoJsonDataSource, PolygonHierarchy } from 'cesium'

const colors = [Color.RED, Color.GREEN, Color.BLUE]
const filenameList = [
  '1.临空边界4527.geojson',
  '2.廊坊临空边界.geojson',
  '4.高速公路.geojson',
  '5.城市主干道.geojson',
  '6.城市次干道.geojson',
  '7.城市快速路.geojson',
  '8.城市支路.geojson',
  '9.道路规划红线.geojson',
  '10.绿地.geojson',
  '12.水域.geojson',
  '13.楼块.geojson',
  '14.机场跑道.geojson',
  '15.道路绿化带.geojson',
  '16.大兴机场航站楼.geojson',
  '17.大兴机场附属.geojson',
  '18.用地类型.geojson'
]

async function loadGeoJsonLayersAndFlyToAll(viewer, arr) {
  const dataSourcePromises = filenameList.map((filename, index) => {
    const dataSource = new GeoJsonDataSource(`${filename}`)
    const url = `/geojson/${filename}`

    if(filename.includes('路')) {

    }

    return dataSource.load(url, {
      stroke: colors[index % colors.length],
      fill: colors[index % colors.length],
      strokeWidth: 2,
      clampToGround: false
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

let viewer
onMounted(() => {
  viewer = createViewer('cesiumContainer', {})


  loadGeoJsonLayersAndFlyToAll(viewer, filenameList).then(dataSources => {
    console.log('所有图层已加载并飞到合适位置', dataSources)
  })
})
</script>

<template>
  <div id="cesiumContainer"></div>
</template>

<style scoped>

</style>
