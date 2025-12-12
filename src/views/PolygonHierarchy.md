# PolygonHierarchy 详解

## 什么是 PolygonHierarchy？

`PolygonHierarchy` 是 Cesium 中用来表示**带孔的多边形**的数据结构。它采用**递归层次结构**，可以表示复杂的多边形形状。

## 核心概念

### 1. 基本结构

```javascript
new Cesium.PolygonHierarchy(positions, holes)
```

- **positions**: 定义多边形外边界的一系列坐标点（线性环）
- **holes**: 定义多边形内部"孔洞"的数组，每个孔洞本身也是一个 `PolygonHierarchy`

### 2. 通俗理解

想象一个**甜甜圈**：
- **外圈**（positions）：甜甜圈的外边缘
- **内圈**（holes）：甜甜圈中间的洞

或者想象一个**瑞士奶酪**：
- **外边界**（positions）：奶酪的外轮廓
- **孔洞**（holes）：奶酪上的洞，每个洞都有自己的边界

## 实际应用场景

### 场景1：简单多边形（无孔）
```javascript
// 创建一个简单的矩形
const simplePolygon = new Cesium.PolygonHierarchy([
  Cesium.Cartesian3.fromDegrees(100, 30),  // 左上角
  Cesium.Cartesian3.fromDegrees(110, 30),  // 右上角
  Cesium.Cartesian3.fromDegrees(110, 20),  // 右下角
  Cesium.Cartesian3.fromDegrees(100, 20)   // 左下角
]);
// holes 为空数组或 undefined
```

### 场景2：带一个孔的多边形（甜甜圈）
```javascript
// 外边界：大矩形
const outerBoundary = [
  Cesium.Cartesian3.fromDegrees(100, 30),
  Cesium.Cartesian3.fromDegrees(110, 30),
  Cesium.Cartesian3.fromDegrees(110, 20),
  Cesium.Cartesian3.fromDegrees(100, 20)
];

// 内孔：小矩形（注意：孔洞的坐标顺序通常与外边界相反）
const innerHole = new Cesium.PolygonHierarchy([
  Cesium.Cartesian3.fromDegrees(103, 27),
  Cesium.Cartesian3.fromDegrees(103, 23),
  Cesium.Cartesian3.fromDegrees(107, 23),
  Cesium.Cartesian3.fromDegrees(107, 27)
]);

// 创建带孔的多边形
const donutPolygon = new Cesium.PolygonHierarchy(outerBoundary, [innerHole]);
```

### 场景3：嵌套孔（孔中还有孔）
```javascript
// 外边界
const outer = [/* 外边界坐标 */];

// 第一个孔（大孔）
const hole1 = new Cesium.PolygonHierarchy(
  [/* 大孔的边界坐标 */],
  [
    // 大孔里面还有一个小孔
    new Cesium.PolygonHierarchy([/* 小孔的边界坐标 */])
  ]
);

// 第二个孔（普通孔）
const hole2 = new Cesium.PolygonHierarchy([/* 第二个孔的边界坐标 */]);

// 创建复杂多边形
const complexPolygon = new Cesium.PolygonHierarchy(outer, [hole1, hole2]);
```

## 在你的项目中的使用

从你的代码中可以看到：

```javascript
// src/components/plot/utils/measure.js
const polygon = new window.Cesium.PolygonHierarchy();
polygon.positions.push(cartesian);  // 添加边界点

// src/views/myanmar/index.vue
const polygonHierarchy = entity.polygon.hierarchy.getValue(window.Cesium.JulianDate.now());
const positions = polygonHierarchy.positions;  // 获取边界点
```

## 关键要点

1. **positions** 是必需的（至少对于外边界），定义了多边形的边界
2. **holes** 是可选的，用于定义多边形内部的"挖空"区域
3. **递归结构**：holes 中的每个元素也是 `PolygonHierarchy`，所以可以嵌套
4. **坐标顺序**：通常外边界是逆时针，内孔是顺时针（或相反），这取决于 Cesium 的渲染规则

## 可视化示例

```
简单多边形：
┌─────────────┐
│             │
│             │
│             │
└─────────────┘

带一个孔的多边形（甜甜圈）：
┌─────────────┐
│  ┌─────┐    │
│  │     │    │  ← 外边界 (positions)
│  └─────┘    │  ← 内孔 (holes[0])
└─────────────┘

带多个孔的多边形（瑞士奶酪）：
┌─────────────┐
│  ┌──┐  ┌──┐ │
│  │  │  │  │ │  ← 外边界 (positions)
│  └──┘  └──┘ │  ← 多个孔 (holes[0], holes[1])
└─────────────┘
```

## PolygonHierarchy 的一般应用场景

`PolygonHierarchy` 在 Cesium 三维地球应用中有着广泛的应用，特别是在需要精确表示地理区域、进行空间分析和可视化的场景中。以下是其主要应用场景：

### 1. 地图标注与绘制工具 📍

**场景描述**：用户在地图上手动绘制多边形区域，用于标记感兴趣的区域。

**应用示例**：
```javascript
// 用户点击地图绘制多边形
const polygon = new Cesium.PolygonHierarchy();
// 用户每次点击添加一个点
polygon.positions.push(Cesium.Cartesian3.fromDegrees(lng, lat));

// 创建多边形实体
viewer.entities.add({
  polygon: {
    hierarchy: polygon,
    material: Cesium.Color.BLUE.withAlpha(0.5),
    outline: true
  }
});
```

**实际用途**：
- 标记项目区域
- 标注危险区域
- 划定活动范围
- 绘制管理区域边界

---

### 2. 面积测量工具 📏

**场景描述**：在地图上测量并显示不规则区域的面积。

**应用示例**（基于你项目中的代码）：
```javascript
// src/components/plot/utils/measure.js
drawAreaMeasureGraphics(options = {}) {
  const polygon = new Cesium.PolygonHierarchy();
  
  // 用户点击添加测量点
  handler.setInputAction(function (movement) {
    const cartesian = getCatesian3FromPX(movement.position);
    polygon.positions.push(cartesian);
    // 实时更新多边形显示
  }, Cesium.ScreenSpaceEventType.LEFT_CLICK);
  
  // 完成测量后计算面积
  const positions = polygon.positions;
  const area = calculatePolygonArea(positions);
}
```

**实际用途**：
- 土地面积测量
- 建筑占地面积计算
- 区域面积统计
- 工程面积评估

---

### 3. GeoJSON 数据可视化 🌍

**场景描述**：加载和显示 GeoJSON 格式的地理数据（如行政区域、保护区等）。

**应用示例**（基于你项目中的使用）：
```javascript
// src/views/myanmar/index.vue
getGeojsonFromUrl(geojsonLayer).then(dataSource => {
  dataSource.entities.values.forEach((entity) => {
    // 从 GeoJSON 加载的多边形中获取 PolygonHierarchy
    const polygonHierarchy = entity.polygon.hierarchy.getValue(
      Cesium.JulianDate.now()
    );
    const positions = polygonHierarchy.positions;
    
    // 进一步处理或样式化
    entity.polygon.material = Cesium.Color.fromBytes(100, 200, 255, 128);
  });
});
```

**实际用途**：
- 显示国家/省/市行政边界
- 展示自然保护区范围
- 可视化规划区域
- 显示缓冲区范围

---

### 4. 复杂地理区域表示 🏞️

**场景描述**：表示包含内部排除区域的复杂地理区域（如包含湖泊、岛屿的区域）。

**应用示例**：
```javascript
// 某个省份区域，但需要排除其中的湖泊
const provinceBoundary = [
  Cesium.Cartesian3.fromDegrees(...), // 省份外边界坐标
  // ...
];

// 湖泊区域（需要排除）
const lakeHole = new Cesium.PolygonHierarchy([
  Cesium.Cartesian3.fromDegrees(...), // 湖泊边界坐标
  // ...
]);

// 创建带孔的多边形
const provinceWithLake = new Cesium.PolygonHierarchy(
  provinceBoundary,
  [lakeHole]  // 排除湖泊区域
);

viewer.entities.add({
  polygon: {
    hierarchy: provinceWithLake,
    material: Cesium.Color.GREEN.withAlpha(0.3)
  }
});
```

**实际用途**：
- 行政区域（排除内部水体）
- 保护区（排除已开发区域）
- 规划用地（排除现有建筑）
- 影响范围（排除安全区域）

---

### 5. 缓冲区分析 🔵

**场景描述**：围绕某个点、线或区域创建缓冲区，显示影响范围。

**应用示例**：
```javascript
// 创建围绕路径的缓冲区多边形
function createBufferPolygon(centerPoint, radius) {
  const positions = [];
  const steps = 64;
  
  // 生成圆形缓冲区边界点
  for (let i = 0; i <= steps; i++) {
    const angle = (i / steps) * 2 * Math.PI;
    const position = Cesium.Cartesian3.fromRadians(
      centerPoint.longitude,
      centerPoint.latitude,
      radius
    );
    positions.push(calculateOffsetPosition(centerPoint, angle, radius));
  }
  
  const bufferHierarchy = new Cesium.PolygonHierarchy(positions);
  
  return viewer.entities.add({
    polygon: {
      hierarchy: bufferHierarchy,
      material: Cesium.Color.RED.withAlpha(0.3),
      outline: true
    }
  });
}
```

**实际用途**：
- 安全距离可视化
- 影响范围分析
- 覆盖范围展示
- 防护区域划定

---

### 6. 建筑与基础设施规划 🏗️

**场景描述**：展示建筑物、园区、基础设施的平面布局，包括中庭、天井等内部空间。

**应用示例**：
```javascript
// 建筑群区域（排除中庭）
const buildingOutline = [
  Cesium.Cartesian3.fromDegrees(...), // 建筑外轮廓
  // ...
];

// 中庭区域（需要排除）
const atriumHole = new Cesium.PolygonHierarchy([
  Cesium.Cartesian3.fromDegrees(...), // 中庭边界
  // ...
]);

const buildingPolygon = new Cesium.PolygonHierarchy(
  buildingOutline,
  [atriumHole]  // 排除中庭
);

viewer.entities.add({
  polygon: {
    hierarchy: buildingPolygon,
    material: Cesium.Color.ORANGE.withAlpha(0.6),
    extrudedHeight: 50  // 3D 拉伸高度
  }
});
```

**实际用途**：
- 建筑平面图展示
- 园区规划可视化
- 基础设施布局
- 3D 建筑建模

---

### 7. 空间分析与查询 🔍

**场景描述**：进行空间关系分析，如点是否在多边形内、多边形相交判断等。

**应用示例**：
```javascript
// 判断点是否在多边形内
function isPointInPolygon(point, polygonHierarchy) {
  const positions = polygonHierarchy.positions;
  const holes = polygonHierarchy.holes || [];
  
  // 检查点是否在外边界内
  const inOuter = isPointInRing(point, positions);
  if (!inOuter) return false;
  
  // 检查点是否在任何孔洞内（如果在孔洞内，则不在多边形内）
  for (let hole of holes) {
    if (isPointInRing(point, hole.positions)) {
      return false;  // 点在孔洞内
    }
  }
  
  return true;
}
```

**实际用途**：
- 点选区域查询
- 区域包含判断
- 空间关系分析
- 地理围栏检测

---

### 8. 数据可视化与统计 📊

**场景描述**：根据数据值对不同区域进行颜色编码，创建热力图或统计图。

**应用示例**：
```javascript
// 根据人口密度给不同区域着色
regions.forEach(region => {
  const hierarchy = new Cesium.PolygonHierarchy(
    region.boundary,
    region.holes || []
  );
  
  // 根据人口密度选择颜色
  const density = region.populationDensity;
  const color = density > 1000 
    ? Cesium.Color.RED 
    : density > 500 
    ? Cesium.Color.ORANGE 
    : Cesium.Color.GREEN;
  
  viewer.entities.add({
    polygon: {
      hierarchy: hierarchy,
      material: color.withAlpha(0.6)
    }
  });
});
```

**实际用途**：
- 人口密度可视化
- 经济发展水平展示
- 环境质量分布
- 风险等级划分

---

### 9. 交互式区域编辑 ✏️

**场景描述**：允许用户拖动多边形的顶点来调整区域边界。

**应用示例**：
```javascript
// 获取现有多边形
const entity = viewer.entities.getById('myPolygon');
const hierarchy = entity.polygon.hierarchy.getValue(Cesium.JulianDate.now());

// 用户拖动顶点时更新
handler.setInputAction(function(dragEvent) {
  const newPosition = dragEvent.endPosition;
  // 更新对应的顶点位置
  hierarchy.positions[vertexIndex] = newPosition;
  
  // 使用 CallbackProperty 实时更新
  entity.polygon.hierarchy = new Cesium.CallbackProperty(
    () => hierarchy,
    false
  );
}, Cesium.ScreenSpaceEventType.DRAG);
```

**实际用途**：
- 区域边界调整
- 规划方案修改
- 实时区域编辑
- 动态区域更新

---

### 10. 多层区域叠加 🗺️

**场景描述**：在一个区域上叠加多个带孔的多边形，显示不同层级的信息。

**应用示例**：
```javascript
// 第一层：省级区域（排除湖泊）
const province = new Cesium.PolygonHierarchy(provinceBoundary, [lakes]);

// 第二层：市级区域（排除水体）
const city = new Cesium.PolygonHierarchy(cityBoundary, [waterBodies]);

// 第三层：具体项目区域
const project = new Cesium.PolygonHierarchy(projectBoundary);

// 分别添加到地图，通过透明度显示层级关系
viewer.entities.add([
  { polygon: { hierarchy: province, material: Cesium.Color.BLUE.withAlpha(0.2) }},
  { polygon: { hierarchy: city, material: Cesium.Color.GREEN.withAlpha(0.3) }},
  { polygon: { hierarchy: project, material: Cesium.Color.RED.withAlpha(0.5) }}
]);
```

**实际用途**：
- 行政层级展示
- 规划层级关系
- 影响范围叠加
- 多维度数据对比

---

## 总结

`PolygonHierarchy` 的应用场景非常广泛，主要集中在以下几个方面：

1. **地理信息可视化**：行政区域、保护区、规划区域等
2. **测量与分析工具**：面积测量、空间分析、缓冲区分析
3. **用户交互功能**：地图绘制、区域编辑、动态调整
4. **复杂区域表示**：带孔的区域、嵌套区域、多层叠加
5. **数据可视化**：统计图表、热力图、分级展示

在你的项目中，`PolygonHierarchy` 主要用于：
- ✅ 面积测量工具（`measure.js`）
- ✅ 地图标注和绘制（`plot.vue`、`mapView.js`）
- ✅ GeoJSON 数据加载和显示（`myanmar/index.vue`）


