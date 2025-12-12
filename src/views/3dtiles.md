# 
在 CesiumJS 中，Styling and Filtering 3D Tiles 允许开发者通过属性来进行样式定制和过滤。每个建筑物的属性（如 name、height、buildingType 等）通常是在 3D Tiles 模型的构建和导出过程中添加的，而不是由 CesiumJS 本身自动生成的。

属性的来源

这些属性是如何被包含在 3D Tiles 中的，通常与建模过程、数据来源以及导出设置密切相关。具体来说，有以下几种常见方式：

1. 建模软件的属性附加
   •	建模时添加：在使用建筑建模软件（如 CityEngine、Blender、SketchUp 等）进行建模时，建筑物的属性（如建筑物名称、楼层数量、高度、用途等）可以作为模型的元数据添加到建筑物的模型中。这些属性可能会被直接导出到 3D Tiles 数据中。
   •	例如，在 CityEngine 中，用户可以给建筑物添加各种属性，这些属性会随着模型一起导出，并保存在 3D Tiles 的 tile 或 feature 级别的属性中。

2. 从 GIS 数据导入
   •	OSM 或其他 GIS 数据：如果 3D Tiles 是从 OpenStreetMap (OSM) 或其他 GIS 数据（如城市规划数据库、建筑物数据库等）转换而来的，那么属性如 name、type、height 等通常是通过数据转换过程从原始 GIS 数据中导入的。
   •	在转换过程中，GIS 数据中的字段（如建筑名称、楼层数、用途等）会被保留并导入到 3D Tiles 模型的属性字段中。

3. 3D Tiles 转换工具
   •	使用 3D Tiles 的转换工具（如 Cesium Ion 或 tiler）时，某些工具会自动从输入的原始数据源（例如 CityGML、OSM、FBX 等）中提取并将这些属性包含到生成的 3D Tiles 中。例如，使用 Cesium Ion 平台上传 CityGML 数据时，平台会自动识别建筑物的属性，并将它们转换为 3D Tiles 的 feature 属性。

3D Tiles 中的属性存储

3D Tiles 使用 Feature Table 来存储每个特征（例如建筑物、地块等）的属性。每个特征对应一个建筑物或其他实体，这些属性通常存储在以下几种位置：
•	Tile 属性：每个 tile（瓦片）可能包含与该瓦片相关的全局属性。比如，如果一个 tile 是一个城市区域的表示，可能包含该区域的一些元数据（如该地区的总建筑数量）。
•	Feature 属性：每个 3D 模型中的特征（例如建筑物）都有自己独立的属性，可以包括建筑物的名称、楼层数、建筑类型等。这些属性通常通过 Feature Table 存储。

示例：如何在 3D Tiles 中使用属性

假设你在一个城市模型中使用 3D Tiles 来展示建筑物，每个建筑物有如下属性：

{
"tileset": {
"asset": { "version": "1.0" },
"properties": {
"buildingName": "Building A",
"buildingHeight": 150,
"buildingType": "Residential"
},
"features": [
{
"buildingName": "Building A",
"buildingHeight": 150,
"buildingType": "Residential"
},
{
"buildingName": "Building B",
"buildingHeight": 180,
"buildingType": "Commercial"
}
]
}
}

	•	buildingName、buildingHeight、buildingType 等是模型中每个建筑物的属性，这些可以在建模时添加，并通过转换工具（如 Cesium Ion）或手动编写转换脚本来包含在 3D Tiles 中。

结论

在 CesiumJS 中，3D Tiles 的属性（如建筑物名称、类型等）通常是在建模阶段或数据转换阶段由开发者或工具提供的。CesiumJS 本身不会自动生成这些属性，但它能够读取并利用这些属性来进行样式渲染、过滤和交互等操作。
