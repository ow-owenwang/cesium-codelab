#   


## Primitive和Entity
在 Cesium 中，加载 3D 模型的两种方式分别是使用 viewer.entities.add() 和 viewer.scene.primitives.add()，这两者有一些不同之处，主要体现在用途、性能优化和适用场景等方面。

1. viewer.entities.add({ model: {} })
   •	使用方式：这是通过 Entity 来添加 3D 模型，Entity 是 Cesium 中用于管理地图元素的高级抽象对象，通常用于添加地理数据和可视化元素（如标记、模型、路径等）。
   •	特点：
   •	简化的接口：提供更简单的 API，可以方便地绑定地理位置和其他属性（如图像、标签等）。适用于一些需要与地理位置、时间动态变化相关联的场景。
   •	自动转换：Entity 会自动处理一些任务，如自动进行地理空间转换和简化的可视化处理。
   •	适用场景：通常用于处理与地图中的位置相关的动态对象，像是标记、车、船等位置动态变化的对象。
   •	性能影响：因为 Entity 进行了一定的抽象和自动化处理，可能会有一定的性能损耗，尤其是当大量实体对象同时存在时。
   •	代码示例：

viewer.entities.add({
position: Cesium.Cartesian3.fromDegrees(longitude, latitude, height),
model: {
uri: './path/to/your/model.glb',
minimumPixelSize: 128,
maximumScale: 20000
}
});



2. viewer.scene.primitives.add(Cesium.Model.fromGltf())
   •	使用方式：通过 scene.primitives.add() 添加原始的 3D 模型，通常是对模型的直接处理，适用于那些不需要与地图实体绑定的情况。
   •	特点：
   •	更灵活的控制：通过 primitives 添加的模型提供了更底层的控制，例如控制模型的矩阵变换、细节层次（LOD）、动画等。
   •	性能优化：primitives 更直接地与渲染层交互，能够更高效地渲染大量的模型，适用于渲染大量模型或者需要高性能的场景。
   •	适用场景：适用于需要加载大规模静态 3D 模型、建筑物、城市等不需要与地理位置绑定的场景。
   •	性能优势：由于 primitives 是较低层次的渲染对象，它们通常在性能方面表现更好，特别是在需要精确控制的情况下。
   •	代码示例：

viewer.scene.primitives.add(
Cesium.Model.fromGltf({
url: './data/models/DracoCompressed/CesiumMilkTruck.gltf',
modelMatrix: Cesium.Transforms.eastNorthUpToFixedFrame(
Cesium.Cartesian3.fromDegrees(longitude, latitude, height)
),
minimumPixelSize: 128,
maximumScale: 20000,
})
);



总结比较：

特性	viewer.entities.add()	viewer.scene.primitives.add()
抽象级别	高级抽象，适合处理与地理位置、动态变化相关的对象	低级别控制，适合渲染大量模型或高性能场景
性能	相对较低（性能开销较大）	较高（适合高性能需求和大量模型渲染）
适用场景	动态对象，如车辆、飞机、移动物体等	静态、大规模的 3D 模型，如建筑物、地形等
灵活性	较少，自动管理地理位置、属性等	高，能精确控制模型的位置、动画、细节等
可绑定位置	可以轻松绑定到具体位置（经纬度等）	需要手动设置位置（通过 modelMatrix）

如果你需要加载和管理具有地理位置的动态对象，使用 viewer.entities.add() 更为方便。而如果你需要加载静态的大规模 3D 模型，或对渲染进行更细粒度的控制，viewer.scene.primitives.add() 会是一个更好的选择。



## tileset

什么是 Tileset？
•	定义：Tileset 是由许多小瓦片（tiles）组成的集合，这些瓦片按层级组织形成一个四叉树或八叉树结构。每个瓦片可能包含 3D 模型、点云、地形数据或矢量数据。
•	用途：主要用于表示大规模的 3D 数据，如城市、建筑群、地形、管道、点云等，适合于需要高效渲染的场景。

⸻

Tileset 与 3D 模型的区别

特性	Tileset	单一 3D 模型
组成	由多个瓦片组成，每个瓦片可以包含一个或多个 3D 模型或其他数据	单独的 3D 数据（如 .glb、.obj 文件）
优化	使用分块加载和按需渲染，支持细节层次 (Level of Detail, LOD)	通常一次性加载完整模型，可能性能开销较大
规模	适合表示整个城市、地区或超大规模的场景	适合小规模对象（如单个建筑、车辆、家具等）
格式	使用 Cesium 的 3D Tiles 格式 (.json + .b3dm, .pnts, .i3dm 等)	通常使用通用 3D 格式 (.glb, .obj, .fbx 等)
场景适用性	动态加载局部数据，高效显示海量 3D 数据	适合静态场景或简单模型



⸻

3D Tiles 格式
•	根文件 (tileset.json)：
•	定义整个数据集的层级结构。
•	包含瓦片的元数据和层次结构描述（如每个瓦片的边界、子瓦片信息）。
•	瓦片文件：
•	.b3dm (Batched 3D Model)：表示批量的 3D 模型数据。
•	.i3dm (Instanced 3D Model)：表示实例化的 3D 模型数据，适合重复对象（如树木、路灯）。
•	.pnts (Point Cloud)：表示点云数据，用于描述非表面对象（如激光扫描点）。
•	.cmpt (Composite)：组合多种不同类型的瓦片数据。

⸻

Tileset 的功能
1.	按需加载：只加载视野范围内的瓦片，未显示的瓦片保持未加载状态，节省内存和带宽。
2.	层级细节：支持不同的 LOD（Level of Detail），远处显示低分辨率模型，近处显示高分辨率模型。
3.	属性数据：每个瓦片可以附加属性数据（如高度、材质、分类），并用于动态样式设置。
4.	动态交互：支持点击、选中、隐藏、修改等操作。

⸻

示例应用场景
1.	智慧城市：展示整个城市的 3D 建筑模型，支持查询每栋建筑的属性。
2.	地质勘测：展示点云数据，如矿山测绘、地下管线。
3.	建筑设计：展示建筑模型的分区、材质等信息。
4.	灾害监控：高效渲染大规模地形模型，实时模拟灾害影响。



## 生成 Tileset JSON 文件的工具

要生成 tileset.json 和对应的瓦片数据，通常需要专业的工具或软件。以下是常用的生成方法：

1. Cesium 官方工具
   •	Cesium ion：
   •	Cesium 提供了一个在线平台，可以上传你的 3D 数据（如 .obj、.glTF、点云等），自动生成 3D Tiles 数据集。
   •	上传完成后，你可以下载或直接在 Cesium 中使用生成的资源。
   •	Cesium ion 支持格式：
   •	3D 模型：.glTF, .glb, .obj
   •	点云：.las, .laz
   •	地形数据：GeoTIFF 等。

2. 开源工具
   •	3d-tiles-tools：
   •	Cesium 官方的开源工具库，支持创建和优化 3D Tiles 数据。
   •	功能包括合并、切割、压缩 .b3dm、.pnts 文件等。
   •	适合需要自己控制生成逻辑的开发者。

3. 3D 建模软件及插件
   •	SketchUp + 插件：
   •	使用 SketchUp 建模后，通过插件将模型转换为 3D Tiles。
   •	Blender + glTF 插件：
   •	在 Blender 中导出为 glTF，然后通过其他工具（如 Cesium ion）转换为 3D Tiles。
   •	Autodesk Revit + Exporter：
   •	用于建筑设计的专业软件，可通过插件导出 3D Tiles 数据。

4. 点云数据工具
   •	FME：
   •	支持将点云（如 LiDAR 数据）或地理数据转换为 3D Tiles 格式。
   •	Potree Converter：
   •	用于将点云数据转换为 .pnts 格式。

⸻

实际应用流程
1.	采集数据：
•	获取城市建筑的 3D 模型（如 .obj 格式）或点云数据（如 .las 格式）。
2.	数据处理：
•	使用工具（如 Cesium ion、FME）将模型切分为瓦片并生成 tileset.json 文件。
3.	加载资源：
•	在代码中指定 tileset.json 的路径。
•	通过 Cesium.Cesium3DTileset 加载并添加到场景中。


推荐工具总结
1.	对于快速生成和发布：Cesium ion。
2.	如果需要本地化和完全控制：3d-tiles-tools 或 FME。
3.	专业建模场景：使用 Blender、SketchUp、Revit 等配合导出插件。



## 
通过 Cesium ion 上传的 3D 数据可以携带建筑的坐标信息，并且支持为每个建筑添加额外的介绍信息。以下是具体的功能和实现方式：

⸻

3D 数据是否带有建筑坐标信息？
•	坐标来源：
•	上传到 Cesium ion 的 3D 数据，如 .obj 或 .glTF，通常包含相对于模型本身的局部坐标。
•	Cesium ion 会要求你在上传时指定该模型的地理位置（经纬度和高度），从而将这些局部坐标转换为全球坐标。
•	对于点云数据（如 .las 或 .laz），通常直接包含地理坐标，Cesium ion 会保留这些信息并生成 3D Tiles。
•	绑定到地理位置：
•	上传时，你可以通过 Cesium ion 的交互界面指定模型的经纬度坐标，或者直接在模型中嵌入这些位置信息（通常通过标准的地理参考系统，例如 WGS84）。

⸻

如何为每个建筑添加介绍信息？

3D Tiles 支持属性表（Batch Table），可以为每个瓦片中的对象添加自定义属性。这些属性可以用于存储建筑的名称、描述、分类等信息，并在 Cesium 中访问和展示。

方法 1：在数据生成阶段添加信息
•	如果你使用的是点云或批处理的 3D 模型（如 .b3dm 格式），可以在生成 3D Tiles 数据时嵌入这些信息：
•	工具支持：
•	使用 Cesium ion：在上传之前，模型需要通过工具（如 FME 或 3d-tiles-tools）将自定义属性附加到对象中。
•	使用 3d-tiles-tools：生成 3D Tiles 时，可以编辑 Batch Table，手动添加自定义字段。

⸻

功能总结
1.	坐标绑定：
•	上传时需要为模型指定地理位置。
•	对于点云数据，会自动解析地理坐标。
2.	属性添加：
•	在生成 3D Tiles 时可以附加属性（Batch Table）。
•	也可以在 Cesium 中动态设置属性。
3.	信息展示：
•	使用 Cesium 的 infoBox 或自定义弹窗展示每个建筑的信息。



## 如何优化成本？

1.	充分利用免费额度：
•	学习或实验阶段尽量控制数据大小。
•	使用 Cesium 的本地开发工具（如 3d-tiles-tools）自行生成 3D Tiles 数据，减少对 Cesium ion 的依赖。
2.	混合使用本地数据：
•	将生成的 3D Tiles 文件托管在自己的服务器上，而非 Cesium ion。
•	这样可以避免存储费用，同时仍然可以使用 CesiumJS 来加载这些瓦片。
3.	评估项目规模：
•	如果项目的 3D 数据较大或访问量较高，可以考虑升级到付费计划，或者自行管理瓦片请求服务。

## Tilesets 加载的资源与白模的关系

通过 tilesets 加载的资源（3D Tiles 数据集）可以包括多种类型的模型和数据格式：

(1) 包含纹理的详细模型
•	这些模型通常包含材质和纹理，例如带有建筑表面纹理的高精度城市模型。
•	应用场景：如精细化的城市可视化、仿真、建筑演示。

(2) 白模
•	Tilesets 中的模型可以是白模形式的，例如只有建筑的几何形状和基本颜色，而没有纹理信息。
•	应用场景：更注重建筑的形状和分布，而非视觉效果，如城市规划和分析。

(3) 数据驱动的样式
•	通过 3D Tiles 数据集的 Batch Table 或属性表，可以为每个模型对象定义数据属性（如高度、建筑类型）。
•	使用 Cesium 的样式引擎，可以基于这些属性动态调整模型的颜色或透明度。



白模的常见用途
   •	快速场景渲染：由于没有纹理，白模数据更小，渲染速度更快。
   •	分析和可视化：专注于建筑的几何形态，弱化外观影响。
   •	数据属性映射：可以用颜色或其他样式动态展示模型的属性（如高度、密度、功能）。


白模与 Tilesets 的关系总结
   •	Tilesets 是一种数据集形式，支持多种 3D 模型加载（包括白模）。
   •	白模可以通过 3D Tiles 的简单几何数据实现（如只包含位置、大小、形状）。
   •	是否是白模，取决于模型在生成时是否带有材质和纹理。



生成白模的 3D Tiles 数据集的方式有以下几种：
1.	3D 建模工具：
•	使用工具（如 SketchUp、Blender、Revit 等）创建几何模型，但不添加材质。
•	导出 .obj 或 .glTF 格式后，上传到 Cesium ion 生成 3D Tiles。
2.	GIS 数据导出：
•	基于 GIS 数据（如城市建筑矢量数据）生成建筑几何模型并转换为 3D Tiles。
•	软件工具：FME、Safe Software 等。
3.	编程生成：
•	使用 Cesium.js 或其他工具直接生成几何数据（如建筑盒子），并转换为 3D Tiles。

## 3D Tiles 和 Tilesets 的关系
1.	3D Tiles:
•	是一种用于分块存储和分层加载三维数据的格式。
•	支持建筑物模型（BIM）、点云、地形、矢量数据等多种三维数据类型。
•	具有高效传输和渐进式加载的特性，特别适合显示大规模三维场景。
2.	Tileset:
•	Tileset 是 3D Tiles 格式的数据集。
•	它包含一个主文件 tileset.json 和与之相关联的子瓦片文件（如 .b3dm、.pnts 等）。
•	tileset.json 定义了整个 3D Tiles 数据集的结构，包括每个瓦片的边界框、层级关系、加载规则等。


tileset.json 的结构:
	•	主文件，定义了瓦片树的结构和元数据。
	•	每个瓦片可能对应一个 3D 模型（.b3dm）或点云文件（.pnts）。
	•	支持定义属性（如建筑物高度）以及元数据。
动态加载:
根据摄像机视图范围，Cesium 会自动加载需要的瓦片，提高性能和加载效率。

## 

包围盒（BoundingSphere）

想象一个飞机平行于地面飞行，垂直于机身的轴为z轴，机头的方向为x轴，机翼的方向为y轴（与x轴垂直）。
heading：航向角，以Z轴为旋转轴旋转，单位弧度，控制机头的朝向位置，左右摆头，范围为0-360°
pitch：俯仰角，以Y轴为旋转轴旋转，单位弧度，控制飞机的起降朝向，上下摆头，范围为-180°-180°
roll：翻滚角，以X轴为旋转轴旋转，单位弧度，控制飞机的侧翻角度，范围为-180°-180°
https://www.youtube.com/watch?v=xDsULyNi0Ls



使用GeoJsonDataSource加载GEOJson数据

如何撒点？

自动复制需要的node_modules中Cesium包中的资源：https://www.npmjs.com/package/vite-plugin-static-copy

## 城市建筑三维白膜数据的制作与效果展示

### 城市建筑数据的获取

城市建筑数据，指的是一个城市的建筑平面轮廓图，跟某栋建筑的详规、控规图纸不一样，而是城市范围内所有建筑的轮廓，轮廓可以简单的就一个矩形，或者多边形封闭区域，表达的是在这个区域内有栋建筑，不需要详细的信息。

正常途径的话，数据更新最快，也最准确的，当然归属规划、国土相关部门了，但是这类数据往往很难拿到，如果有可能的话，也尽量从官方获取数据。

当然我们如果仅仅只是想做一些研究性的课题，或者其他技术交流、实验性质的项目的话，这个时候，我们对于数据的时效性、准确性就没那么高了，可以在网上下载免费的数据下载器工具软件，或者付费购买一些公司、大佬们写的下载软件，当然这个购买的费用也不贵，可以终生适用，还可以得到免费的升级维护服务。

当然，也有最简单的方式，就是通过一些渠道，QQ群、微信群、论坛、博客啥的，可以使用网友们共享的数据，当然这个质量就没有什么保障了，需要你懂一些基础数据的编辑，如ArcGIS、SuperMap软件的操作了。（本篇文章所涉及到的北京市建筑轮廓数据就是这种聚到获取的，格式为WGS84的shp矢量数据，仅作技术研究用途）

最后，数据获取方式千万条，但是一定不能侵权，做技术研究、做课题的一定要保管好自己的数据，不要商用，商用的话，最好使用授权的数据。免得以后引起纷争，毕竟GIS圈内的数据保密政策还是蛮厉害的。

### 城市建筑数据的三维白膜建模

白膜建模，应该属于三维建模领域里面，最原始也是最简单的建模了，模型体现的就是一个一个白色的盒子，方式就是吧建筑轮廓直接按照指定的高度拉伸即可。

城市级别的建筑体量是不能靠一个一个手动在软件中建模的，必须得自动完成。

一、纯代码绘制

这种方式处理起来也很简单，根据建筑轮廓，可以绘制多边形、墙体等Entity对象，或者PolygonGeometry、WallGeometry等Primitive对象。

二、建模软件自动建模

这种方式需要建模软件能够根据属性参数进行自动化建模，同时，还需要软件数据格式支持（CAD/SHP/GEOJSON/KML等），三维建模数据导出格式支持（OBJ/DAE/3DTILES等）。

三、SHP -> 3DTILES 建模

这种方式是最简单的，无需其他的操作，直接一步到位，但是需要有几个前提条件。

1、SHP数据格式最好是WGS84坐标系。
2、属性字段中有数值性的高度属性。
3、文件编码最好是UTF-8。

### 城市建筑模型的三维可视化

## 加载GeoServer发布的wmts服务 4326/3857

4326：epsg 4326
3857：epsg 900913，标准名：3857

```js
  new Cesium.WebMapTileServiceImageryProvider({
    url: 'http://localhost:7777/geoserver/gwc/service/wmts/rest/testkh:anhuis/{style}/{TileMatrixSet}/{TileMatrixSet}:{TileMatrix}/{TileRow}/{TileCol}?format=image/png',
    layer: 'testkh:anhuis',
    style: '',
    tileMatrixSetID: 'EPSG:900913',
})
```

加载4326服务：

```js
   new Cesium.WebMapTileServiceImageryProvider({
    url: 'http://localhost:7777/geoserver/gwc/service/wmts/rest/testkh:anhuis/{style}/{TileMatrixSet}/{TileMatrixSet}:{TileMatrix}/{TileRow}/{TileCol}?format=image/png',
    layer: 'testkh:anhuis',
    style: '',
    tileMatrixSetID: 'EPSG:4326',
    tilingScheme: new Cesium.GeographicTilingScheme()
})
```

第1章 图元
简介
组成
优缺点
分类
几何图形
自定义图形
第2章 外观
简介
分类
Material
顶点着色器
片元着色器
数据传递
着色器编程
第3章 热力图
简介
数据
绘制
3D热力图
优化
第4章 shadertoy
网站简介
绘图基础
移植到Cesium
着色器使用技巧
纹理数据
Perlin-Worley噪声实现云图
第5章 后处理
简介
后处理类
在着色器中还原像素的世界坐标
传递数据到着色器
限制后处理的范围
根据相机距离雾化
后处理实现高度雾
后处理实现积雪效果
后处理实现淹没分析
后处理实现限高分析
后处理实现区域遮罩
第6章 阴影贴图
简介
ShadowMap类
可视域分析
场景视频融合
视频融合-多路
视频融合优化
第7章 地球材质
简介
局部等高线
局部坡度
局部坡向
局部高程
遮罩-裁剪
第8章 模型分析
模型压平
模型卷帘
第9章 着色器编程
多边形数据处理
着色器中求解模型坐标

第1章 源码环境
生产包与源码包的区别
为什么要搭建源码开发环境
使用官方源码开发环境
搭建热更新源码开发环境
第2章 渲染模块
渲染器
绘制指令
统一值状态
自动统一值
内置glsl库
第3章 渲染流程
程序入口
引擎初始化
场景渲染
流程总结
第4章 绘制指令
应用介绍
自定义图形1-顶点准备
自定义图形2-创建VAO
自定义图形3-创建绘制指令
自定义图形4-加入渲染队列
自定义图形5-法线与光照
第5章 管道图元
管道图元简介
图元分析建模
生成顶点数据
变换顶点数据
组装顶点数据
使用绘制指令
计算纹理坐标
添加管道壁厚
第6章 离屏渲染
什么是离屏渲染
Cesium离屏渲染
离屏渲染之Picking类
将场景渲染到自己的FBO中
可视化离屏渲染的结果
翻转FBO的绘制内容
隐藏不必要的渲染内容
离屏渲染之数据对比
使用自定义相机进行离屏渲染
修改自定义相机的参数
第7章 深度图应用
深度图简介
场景深度图
深度图渲染
深度坐标解析
区域高差分析
填挖方分析
两点通视分析
第8章 反射水面
反射水面原理
计算反射相机
可视化反射相机
使用反射相机进行离屏渲染
渲染结果作为材质使用
错位原因排查
剔除水面以下的东西
使用噪声干扰纹理
第9章 三维体渲染
前言
3D纹理
代理几何
复刻ThreeJS中的体渲染-柏林噪声
复刻ThreeJS中的体渲染-云朵
学以致用-Mars3D气象云三维体
第10章 地形应用
地形压平
地形压平-修改着色器实现
地形压平-修改地形数据实现
地形裁剪
地形抬升
第11章 自定义光源
光照原理
模型光源
后处理光源
第12章 体积云
体积云原理
后处理画一个Box
简单的体积云效果
逼真的体积云效果(局部)
逼真的体积云效果(全球)

```js
var tileset = this.viewer.scene.primitives.add(
    new Cesium.Cesium3DTileset({
        url: "http://www.xt3d.cn/data/offset_3dtiles/tileset.json",
    })
);

tileset.readyPromise
    .then(tileset => {
        this.viewer.zoomTo(
            tileset,
        );
        xt3d.TilesetPlugin.setTilesetHeight(tileset, 55);
    })
    .otherwise(function (error) {
        console.log(error);
    })
```

```js
//禁止鼠标的所有操作，对二、三维起作用
// scene.screenSpaceCameraController.enableInputs = false
// 禁止鼠标转动操作，对二、三维起作用
scene.screenSpaceCameraController.enableRotate = false;
//禁止鼠标倾斜操作，只对三维起作用
scene.screenSpaceCameraController.enableTilt = false;
//禁止鼠标平移操作，对二维和哥伦布模式起作用
scene.screenSpaceCameraController.enableTranslate = false;
//允许鼠标缩放旋转和平移操作，对三维和哥伦布模式起作用
scene.screenSpaceCameraController.enableLook = false;
//禁止鼠标缩放操作，对二、三维起作用
scene.screenSpaceCameraController.enableZoom = false;
```

当鼠标在地球上时，才可以rotate 和tilt:

```js
handler.setInputAction(function (leftzDown) {
    var cartesian3 = viewer.scene.pickPosition(leftzDown.position);
    if (cartesian3) {
        scene.screenSpaceCameraController.enableRotate = true;
    }
}, Cesium.ScreenSpaceEventType.LEFT_DOWN);

handler.setInputAction(function (leftUp) {
    scene.screenSpaceCameraController.enableRotate = false;
}, Cesium.ScreenSpaceEventType.LEFT_UP);

handler.setInputAction(function (middleDown) {
    var cartesian3 = viewer.scene.pickPosition(middleDown.position);
    if (cartesian3) {
        scene.screenSpaceCameraController.enableTilt = true;
    }
}, Cesium.ScreenSpaceEventType.MIDDLE_DOWN);
handler.setInputAction(function (middleUp) {
    scene.screenSpaceCameraController.enableTilt = false;
}, Cesium.ScreenSpaceEventType.MIDDLE_UP);

handler.setInputAction(function (movement) {
    var cartesian3 = viewer.scene.pickPosition(movement.endPosition);
    if (!cartesian3) {
        scene.screenSpaceCameraController.enableTilt = false;
    }
    // mousePosition = movement.endPosition;
}, Cesium.ScreenSpaceEventType.MOUSE_MOVE);
```

```js
 对应事件
var flags = {
    looking: false,
    moveForward: false,
    moveBackward: false,
    moveUp: false,
    moveDown: false,
    moveLeft: false,
    moveRight: false,
};
获取对应事件

function getFlagForKeyCode(keyCode) {
    switch (keyCode) {
        case "W".charCodeAt(0):
            return "moveForward";
        case "S".charCodeAt(0):
            return "moveBackward";
        case "Q".charCodeAt(0):
            return "moveUp";
        case "E".charCodeAt(0):
            return "moveDown";
        case "D".charCodeAt(0):
            return "moveRight";
        case "A".charCodeAt(0):
            return "moveLeft";
        default:
            return undefined;
    }
}

document.addEventListener(
    "keydown",
    function (e) {
        var flagName = getFlagForKeyCode(e.keyCode);
        if (typeof flagName !== "undefined") {
            flags[flagName] = true;
        }
    },
    false
);

document.addEventListener(
    "keyup",
    function (e) {
        var flagName = getFlagForKeyCode(e.keyCode);
        if (typeof flagName !== "undefined") {
            flags[flagName] = false;
        }
    },
    false
);


viewer.clock.onTick.addEventListener(function (clock) {
    var camera = viewer.camera;

    if (flags.looking) {
        var width = canvas.clientWidth;
        var height = canvas.clientHeight;

        // Coordinate (0.0, 0.0) will be where the mouse was clicked.
        var x = (mousePosition.x - startMousePosition.x) / width;
        var y = -(mousePosition.y - startMousePosition.y) / height;

        var lookFactor = 0.05;
        camera.lookRight(x * lookFactor);
        camera.lookUp(y * lookFactor);
    }

    //计算摄像机移动速度
    var cameraHeight = ellipsoid.cartesianToCartographic(camera.position).height;
    var moveRate = cameraHeight / 100.0;

    if (flags.moveForward) {
        camera.moveForward(moveRate);
    }
    if (flags.moveBackward) {
        camera.moveBackward(moveRate);
    }
    if (flags.moveUp) {
        camera.moveUp(moveRate);
    }
    if (flags.moveDown) {
        camera.moveDown(moveRate);
    }
    if (flags.moveLeft) {
        camera.moveLeft(moveRate);
    }
    if (flags.moveRight) {
        camera.moveRight(moveRate);
    }
})
```

HtmlOverlay

```js
const htmlOverlay = document.getElementById("htmlOverlay");
const scratch = new Cesium.Cartesian2();
const position = Cesium.Cartesian3.fromDegrees(-75.59777, 40.03883);
viewer.scene.preRender.addEventListener(function () {
    const canvasPosition = viewer.scene.cartesianToCanvasCoordinates(
        position,
        scratch
    );
    if (Cesium.defined(canvasPosition)) {
        htmlOverlay.style.top = `${canvasPosition.y}px`;
        htmlOverlay.style.left = `${canvasPosition.x}px`;
    }
})

```

```js
 let htmloverlay = document.createElement("div");
htmloverlay.classList.add("htmloverlay");
htmloverlay.innerHTML = "<span class='custom-style-label'>定制化文本信息</span>";
htmloverlay.style.position = "absolute";
viewer.container.appendChild(htmloverlay);

viewer.scene.preRender.addEventListener(function () {
    const canvasHeight = viewer.scene.canvas.height;
    const windowPosition = Cesium.SceneTransforms.wgs84ToWindowCoordinates(viewer.scene, position, new Cesium.Cartesian2());

    const elWidth = htmloverlay.offsetWidth; //容器宽度
    let offsetX = -elWidth / 2;
    let offsetY = 0;

    htmloverlay.style.left = (windowPosition.x + offsetX) + "px";
    htmloverlay.style.bottom = (canvasHeight - windowPosition.y + offsetY) + "px";
})

```

```js
let htmloverlay = document.createElement("div");
htmloverlay.classList.add("htmloverlay");
htmloverlay.innerHTML = ` 
<div class="popup-container">
    <div class="popup-header">
        <span class="popup-title">摄像头信息</span>
        <span class="popup-close xt3d-popup-close-button" title="关闭">×</span>
    </div>
    <div class="popup-body">
        <div class="popup-info-item">
            <span class="popup-ifno-label">名称：</span><span class="popup-ifno-text">海康监控枪机204</span>
        </div>
        <div class="popup-info-item">
            <span class="popup-ifno-label">IP地址：</span><span class="popup-ifno-text">192.168.2.47</span> 
        </div>
        <div class="popup-info-item"> 
            <span class="popup-ifno-label">状态：</span><span class="popup-ifno-text">在线</span> 
        </div>
        <div class="popup-info-item"> 
            <span class="popup-ifno-label">管辖民警：</span><span class="popup-ifno-text">张世勋</span> 
        </div>
        <div class="popup-info-item"> 
            <span class="popup-ifno-label">电话：</span><span class="popup-ifno-text">110110110</span>
        </div>
    </div>
</div>`;
htmloverlay.style.position = "absolute";
viewer.container.appendChild(htmloverlay);
viewer.scene.preRender.addEventListener(function () {
    const canvasHeight = viewer.scene.canvas.height;
    const windowPosition = Cesium.SceneTransforms.wgs84ToWindowCoordinates(viewer.scene, position, new Cesium.Cartesian2());
    const elWidth = htmloverlay.offsetWidth; //容器宽度
    let offsetX = -elWidth / 2;
    let offsetY = 0;
    htmloverlay.style.left = (windowPosition.x + offsetX) + "px";
    htmloverlay.style.bottom = (canvasHeight - windowPosition.y + offsetY) + "px";
});

```

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>cesium|xt3d</title>
    <!-- 引入Cesium -->
    <script src="https://unpkg.com/cesium@1.84.0/Build/Cesium/Cesium.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/cesium@1.84.0/Build/Cesium/Widgets/widgets.css">

    <!--  引入xt3d -->
    <script src="http://www.xt3d.cn/xt3dlib/xt3d.min.js"></script>

    <style>
        html,
        body,
        #map3d {
            width: 100%;
            height: 100%;
            margin: 0px;
            padding: 0px;
        }
    </style>
</head>

<body>
<div id="map3d"></div>
<script>
    let xt3dInit = {
        init(el) {
            this.initViewer(el);
            this.load3dtiles();

            this.initMonitors();
            this.viewer.selectedEntityChanged.addEventListener(e => {
                this.selectedEntityChanged(e);
            });
        },

        //初始化viewer
        initViewer(el) {
            this.viewer = new Cesium.Viewer(el, {
                infoBox: false,
                selectionIndicator: false,
                navigation: false,
                animation: false,
                timeline: false,
                baseLayerPicker: false,
                geocoder: false,
                homeButton: false,
                sceneModePicker: false,
                navigationHelpButton: false,
                shouldAnimate: false,
                imageryProvider: new Cesium.UrlTemplateImageryProvider({
                    url: "https://t7.tianditu.gov.cn/DataServer?T=img_w&x={x}&y={y}&l={z}&tk=tdtTk"
                })
            });
            this.viewer.scene.globe.depthTestAgainstTerrain = true;
        },

        //初始化点位
        initMonitors() {
            let monitors = [{
                name: "北京西路与北京路交叉口",
                ip: "42.23.33.23",
                type: "固定枪机",
                state: "在线",
                position: {
                    x: -1573842.0351617213,
                    y: 5327906.719968858,
                    z: 3122733.541764769
                }
            }, {
                name: "阿化修理店门口",
                ip: "42.23.33.22",
                type: "固定枪机",
                state: "在线",
                position: {
                    x: -1573743.4786981696,
                    y: 5327995.971373521,
                    z: 3122666.986937621
                }
            }, {
                name: "瑞安市钢材市场(东新路店)",
                ip: "42.23.33.12",
                type: "固定枪机",
                state: "在线",
                position: {
                    x: -1573711.889710824,
                    y: 5328072.134580926,
                    z: 3122643.841939998
                }
            }, {
                name: "安心大药房(上旺西路店)",
                ip: "42.23.33.25",
                type: "固定枪机",
                state: "在线",
                position: {
                    x: -1573778.4103380782,
                    y: 5327948.310818552,
                    z: 3122695.792699967
                }
            },]

            monitors.forEach(item => {
                this.viewer.entities.add({
                    position: item.position,
                    info: item,
                    billboard: {
                        image: '/data.xt3d.cn/assets/images/marker/bluecamera.png',
                        scaleByDistance: new Cesium.NearFarScalar(500, 1, 1200, 0.8),
                        distanceDisplayCondition: new Cesium.DistanceDisplayCondition(0, 10000),
                        verticalOrigin: Cesium.VerticalOrigin.BOTTOM
                    }
                })
            })
        },

        //实体选中事件
        selectedEntityChanged(e) {
            if (this.window) {
                this.window.close();
                this.window = undefined;
            }
            if (!e) return;
            this.window = new xt3d.Map3dWindow.MultiFieldAdaptWindow(this.viewer, e.position._value, "监控信息", ["监控名称", "IP地址", "监控类型", "监控状态"], [e.info.name, e.info.ip, e.info.type, e.info.state]);
        },

        //加载3dtiles数据
        load3dtiles() {
            var tileset = this.viewer.scene.primitives.add(
                    new Cesium.Cesium3DTileset({
                        url: "http://www.xt3d.cn/data/offset_3dtiles/tileset.json",
                    })
            );

            tileset.readyPromise
                    .then(tileset => {
                        this.viewer.zoomTo(
                                tileset,
                        );
                        xt3d.TilesetPlugin.setTilesetHeight(tileset, 55);
                    })
                    .otherwise(function (error) {
                        console.log(error);
                    });
        },

        destroy() {
            this.viewer.entities.removeAll();
            this.viewer.imageryLayers.removeAll(true);
            this.viewer.destroy();
        }
    }

    xt3dInit.init("map3d");
</script>
</body>

</html>

```

```html
 <!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>cesium|xt3d</title>
    <!-- 引入Cesium -->
    <script src="https://unpkg.com/cesium@1.84.0/Build/Cesium/Cesium.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/cesium@1.84.0/Build/Cesium/Widgets/widgets.css">

    <script src='http://www.xt3d.cn/libs/turf.min.js'></script>

    <!--  引入xt3d -->
    <script src="http://www.xt3d.cn/xt3dlib/xt3d.min.js"></script>
    <style>
        html,
        body,
        #map3d {
            width: 100%;
            height: 100%;
            margin: 0px;
            padding: 0px;
        }

        .btn-container {
            position: absolute;
            left: 10px;
            top: 90px;
            padding: 10px 15px;
            border-radius: 4px;
            border: 1px solid rgba(128, 128, 128, 0.5);
            color: #ffffff;
            background: rgba(0, 0, 0, 0.4);
            box-shadow: 0 3px 14px rgb(128 128 128 / 50%);
            max-width: 380px;
        }

        button {
            background: transparent;
            border: 1px solid #00d0ffb8;
            color: white;
            padding: 7px 9px;
            border-radius: 2px;
            margin: 3px;
            cursor: pointer
        }

        .tip-item {
            margin: 2px 0px;
            padding: 5px 1px;
        }
    </style>
</head>

<body>
<div id="map3d"></div>
<div class="btn-container">
    <button onclick="drawActivate(0)">简单文本</button>
    <button onclick="drawActivate(1)">渐变文本</button>
    <button onclick="clearDraw()">清空</button>
    <button onclick="save()">保存</button>

    <div class="tip-item">点击“简单文本”按钮后在场景中鼠标左键点击添加标注对象</div>
    <div class="tip-item">点击“渐变文本”按钮后在场景中鼠标左键点击添加渐变色标注对象</div>

    <div class="tip-item">选中对象后按钮底部的小圆点进行位置的拖动</div>

    <div class="tip-item">点击“清空”按钮删除所有标注</div>
    <div class="tip-item">点击“保存”按钮将所有标注保存到json文件（支持从json文件导入）</div>
</div>
</div>
<script>
    let xt3dInit = {
        init(el) {
            this.initViewer(el);
            this.load3dtiles();
            this.initEntityDraw();

            this.labelLayer = new xt3d.LabelPlotting.HtmlPlot.PlotLayer(this.viewer);
            this.labelLayer.setPlotSelectable(true);

            this.htmlPlotEdit = new xt3d.LabelPlotting.HtmlPlot.PlotEdit(
                    xt3dInit.viewer,
                    xt3dInit.labelLayer
            );

            this.initDatas();
        },

        //初始化viewer
        initViewer(el) {
            this.viewer = new Cesium.Viewer(el, {
                infoBox: false,
                selectionIndicator: false,
                navigation: false,
                animation: false,
                timeline: false,
                baseLayerPicker: false,
                geocoder: false,
                homeButton: false,
                sceneModePicker: false,
                navigationHelpButton: false,
                shouldAnimate: true,
                imageryProvider: new Cesium.UrlTemplateImageryProvider({
                    url: "https://t7.tianditu.gov.cn/DataServer?T=img_w&x={x}&y={y}&l={z}&tk=tdtTk"
                })
            });
            this.viewer.scene.globe.depthTestAgainstTerrain = true;
        },

        //加载数据
        initDatas() {
            fetch("/data.xt3d.cn/assets/data/labelplotting/1602424629194.json").then(res => {
                return res.json();
            }).then(res => {
                let features = res.features;
                features.forEach(feature => {
                    this.labelLayer.addPlot(feature);
                })
            }).catch(err => {
                console.log(err)
            })
        },

        //初始化绘制
        initEntityDraw() {
            this.entityDraw = new xt3d.Map3dTools.EntityDraw(this.viewer);
            this.entityDraw.DrawEndEvent.addEventListener((result, positions) => {
                result.remove();
                this.addLabel(positions[0]);
            })
        },

        //添加标注
        addLabel(position) {
            const plotType = this.labelType == 0 ? "simplelabel" : "gradientslabel";
            var geoFeature = {
                type: "Feature",
                properties: {
                    plotCode: xt3d.LabelPlotting.getPlotCode(),
                    plotType: plotType,
                    attr: {
                        label: "标注内容",
                    }
                },
                geometry: {
                    type: "Point",
                    coordinates: xt3d.LabelPlotting.cartesian3ToCoordinates(position)
                }
            };
            this.labelLayer.addPlot(geoFeature);
        },

        //激活绘制工具
        drawActivate(type) {
            this.labelType = type;
            this.entityDraw.activate("Point");
        },

        //保存内容
        savePlots() {
            const features = [];
            this.labelLayer.plots.forEach(plot => {
                features.push(plot.toGeoJson());
            })
            let geojson = {
                "type": "FeatureCollection",
                "features": features
            }
            let data = JSON.stringify(geojson);

            var blob = new Blob([data], {
                type: 'text/json'
            });
            var e = document.createEvent('MouseEvents');
            var a = document.createElement('a');
            a.download = new Date().getTime() + ".json";
            a.href = window.URL.createObjectURL(blob);
            a.dataset.downloadurl = ['text/json', a.download, a.href].join(':');
            e.initMouseEvent('click', true, false, window, 0, 0, 0, 0, 0, false, false, false, false, 0, null);
            a.dispatchEvent(e);
        },

        //清空所有
        clear() {
            this.labelLayer.clear();
        },

        //加载3dtiles数据
        load3dtiles() {
            var tileset = this.viewer.scene.primitives.add(
                    new Cesium.Cesium3DTileset({
                        url: "http://www.xt3d.cn/data/offset_3dtiles/tileset.json",
                    })
            );

            tileset.readyPromise
                    .then(tileset => {
                        this.viewer.zoomTo(
                                tileset,
                        );
                        xt3d.TilesetPlugin.setTilesetHeight(tileset, 55);
                    })
                    .otherwise(function (error) {
                        console.log(error);
                    });
        },

        destroy() {
            this.viewer.entities.removeAll();
            this.viewer.imageryLayers.removeAll(true);
            this.viewer.destroy();
        }
    }

    xt3dInit.init("map3d");

    function drawActivate(type) {
        xt3dInit.drawActivate(type);
    }

    function clearDraw() {
        xt3dInit.clear();
    }

    function save() {
        xt3dInit.savePlots();
    }
</script>
</body>

</html>

```

视频融合

```html
 <!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>cesium|xt3d</title>
    <!-- 引入Cesium -->
    <script src="https://unpkg.com/cesium@1.84.0/Build/Cesium/Cesium.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/cesium@1.84.0/Build/Cesium/Widgets/widgets.css">

    <script src='http://www.xt3d.cn/libs/turf.min.js'></script>

    <!-- 使用vue绑定控件 -->
    <script src="https://unpkg.com/vue@2.6.14/dist/vue.min.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/element-ui@2.15.5/lib/theme-chalk/index.css">
    <script src="https://unpkg.com/element-ui@2.15.5/lib/index.js"></script>

    <!--  引入xt3d -->
    <script src="http://www.xt3d.cn/xt3dlib/xt3d.min.js"></script>
    <style>
        html,
        body,
        #map3d {
            width: 100%;
            height: 100%;
            margin: 0px;
            padding: 0px;
        }

        .form-container {
            position: absolute;
            left: 10px;
            top: 90px;
            padding: 10px 15px;
            border-radius: 4px;
            border: 1px solid rgba(128, 128, 128, 0.5);
            color: #ffffff;
            background: rgba(0, 0, 0, 0.4);
            box-shadow: 0 3px 14px rgb(128 128 128 / 50%);
            max-width: 300px;
        }

        button {
            background: transparent;
            border: 1px solid #00d0ffb8;
            color: white;
            padding: 7px 9px;
            border-radius: 2px;
            margin: 3px;
            cursor: pointer
        }

        .el-form-item__label {
            color: white;
        }
    </style>
</head>

<body>
<div id="map3d"></div>

<div class="form-container">
    <video id="video" muted="muted" width="300" controls height="220" src="/data.xt3d.cn/assets/lukou.mp4"
           autoplay="autoplay" loop></video>

    <div id="formContainer">
        <el-form ref="form" :model="form" label-width="60px" label-position="left" size="mini">
            <el-form-item label="翻转">
                <el-slider v-model="form.rotation.x" :show-tooltip="true" @input="valueChange" :min="-180"
                           :max="180"></el-slider>
            </el-form-item>
            <el-form-item label="旋转">
                <el-slider v-model="form.rotation.y" :show-tooltip="true" @input="valueChange" :min="-360"
                           :max="360"></el-slider>
            </el-form-item>
            <el-form-item label="夹角">
                <el-slider v-model="form.fov" :show-tooltip="true" @input="valueChange" :min="1" :max="90"></el-slider>
            </el-form-item>

            <el-form-item label="透明">
                <el-slider v-model="form.alpha" :show-tooltip="true" @input="valueChange" :step="0.1" :min="0"
                           :max="1"></el-slider>
            </el-form-item>
            <el-form-item label="投影线">
                <el-switch v-model="form.debugFrustum" @change="setFrustumVisible" active-color="#13ce66"
                           inactive-color="#ff4949"></el-switch>
            </el-form-item>
        </el-form>
    </div>
</div>
<script>
    let xt3dInit = {
        init(el) {
            this.initViewer(el);
            this.load3dtiles();
            this.setView();
        },

        //初始化viewer
        initViewer(el) {
            this.viewer = new Cesium.Viewer(el, {
                infoBox: false,
                selectionIndicator: false,
                navigation: false,
                animation: false,
                shouldAnimate: false,
                timeline: false,
                baseLayerPicker: false,
                geocoder: false,
                homeButton: false,
                sceneModePicker: false,
                navigationHelpButton: false,
                imageryProvider: new Cesium.ArcGisMapServerImageryProvider({
                    url: 'https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer'
                })
            });
            this.viewer.scene.globe.depthTestAgainstTerrain = true; //默认为false
        },

        //设置视角
        setView() {
            let flyToOpts = {
                destination: {
                    x: -1715364.449942997,
                    y: 4993248.386956065,
                    z: 3566686.6600144217
                },
                orientation: {
                    heading: 6.005026929302029,
                    pitch: -1.1614799523621118,
                    roll: 6.281017982608725
                },
                duration: 1
            };
            this.viewer.scene.camera.setView(flyToOpts);
        },

        //加载三维模型
        load3dtiles() {
            let tileset = this.viewer.scene.primitives.add(
                    new Cesium.Cesium3DTileset({
                        url: "http://earthsdk.com/v/last/Apps/assets/dayanta/tileset.json"
                    })
            );

            tileset.readyPromise
                    .then(tileset => {
                        xt3d.TilesetPlugin.setTilesetHeight(tileset, 20);
                    })
                    .otherwise(function (error) {
                        console.log(error);
                    });
        },

        destroy() {
            this.viewer.entities.removeAll();
            this.viewer.imageryLayers.removeAll(true);
            this.viewer.destroy();
        }
    }

    xt3dInit.init("map3d");


    let videoEl = document.getElementById("video"); //播放成功的video标签
    let videoShed3d = new xt3d.VideoPlugin.VideoShed3d(xt3dInit.viewer, {
        video: videoEl,
        position: {
            x: 108.95941714166067,
            y: 34.219812715439865,
            z: 72.01781951233912
        },
        //旋转参数
        rotation: {
            x: -53,
            y: 3,
            z: 0
        },
        near: 0,
        far: 240, //距离
        fov: 12, //张角
        aspectRatio: 1,
        alpha: 1, //透明
        debugFrustum: true //是否显示投影线
    });

    //界面控制
    let vm = new Vue({
        el: "#formContainer",
        data() {
            return {
                form: {
                    rotation: {}
                }
            }
        },

        methods: {
            valueChange() {
                videoShed3d.updateStyle(this.form);
            },

            setFrustumVisible() {
                videoShed3d.setFrustumVisible(this.form.debugFrustum);
            }
        }
    })

    vm.form = videoShed3d.getStyle();
</script>
</body>

</html>

```

鼠标移入一个实体，显示一个消息提示，鼠标离开隐藏消息提示？


