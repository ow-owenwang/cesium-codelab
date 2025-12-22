# 天地图WMTS服务说明

## 问题：为什么天地图WMTS服务在浏览器中访问时没有返回XML描述信息？

### 原因分析

你提供的URL是一个 **GetTile** 请求：
```
http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=
```

**GetTile** 请求的作用是获取具体的瓦片图片，所以：
- ✅ 返回的是**图片文件**（PNG或JPEG格式）
- ❌ **不会**返回XML描述信息
- 如果参数不正确或瓦片不存在，可能返回错误或空白

### WMTS服务的三种主要请求类型

#### 1. GetCapabilities - 获取服务能力文档（XML格式）
这是获取XML描述信息的正确方式：

```
http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetCapabilities&version=1.0.0&tk=3bfb9868e5867155296970898fb5db06
```

**返回内容：**
- XML格式的服务能力文档
- 包含图层信息、瓦片矩阵集、支持的格式等

**GetCapabilities XML描述信息的主要用途：**

1. **服务发现和配置**
   - 了解服务提供哪些图层（Layer）
   - 查看每个图层的名称、标题、摘要等信息
   - 确定可用的瓦片矩阵集（TileMatrixSet）

2. **获取瓦片参数配置**
   - 瓦片矩阵的级别范围（最小/最大级别）
   - 每个级别的瓦片数量（行数、列数）
   - 瓦片大小（通常是256x256或512x512像素）
   - 坐标参考系统（CRS）信息
   - 地理范围（BoundingBox）

3. **客户端自动配置**
   - GIS软件（如QGIS、ArcGIS）可以通过GetCapabilities自动配置WMTS图层
   - Web地图库（如OpenLayers、Leaflet）可以解析XML来自动设置图层参数
   - 无需手动输入所有参数，提高集成效率

4. **格式和样式信息**
   - 支持的图片格式（PNG、JPEG等）
   - 可用的样式（Style）
   - 资源URL模板（ResourceURL）

5. **服务元数据**
   - 服务标题、摘要、关键词
   - 服务提供者信息
   - 联系信息

#### 2. GetTile - 获取瓦片图片
你当前使用的请求类型：

```
http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix=1&TileRow=0&TileCol=0&style=default&format=tiles&tk=你的密钥
```

**返回内容：**
- 瓦片图片（PNG/JPEG格式）
- 需要提供有效的TileMatrix、TileRow、TileCol参数

#### 3. GetFeatureInfo - 获取要素信息（可选）
某些WMTS服务支持：

```
http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetFeatureInfo&...
```

### 为什么其他服务会返回XML？

可能的原因：
1. **访问的是GetCapabilities请求** - 而不是GetTile请求
2. **参数不完整** - 缺少必要的瓦片参数，服务器返回错误信息（可能是XML格式的错误响应）
3. **服务配置不同** - 某些服务在参数错误时会返回友好的错误信息

### 如何获取天地图的XML描述信息？

使用GetCapabilities请求：

```bash
# 示例（需要替换tk参数为你的实际密钥）
curl "http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetCapabilities&version=1.0.0&tk=你的密钥"
```

或者在浏览器中访问：
```
http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetCapabilities&version=1.0.0&tk=你的密钥
```

### 注意事项

1. **tk参数**：天地图服务需要有效的密钥（token），否则可能无法访问
2. **GetTile参数**：如果使用GetTile，必须提供有效的：
   - TileMatrix（瓦片级别，通常是0-18）
   - TileRow（瓦片行号）
   - TileCol（瓦片列号）
3. **浏览器显示**：浏览器可能无法直接显示图片，但可以通过查看网络请求的响应头来确认返回的是图片还是XML

### 验证方法

1. **使用curl命令**查看响应类型：
```bash
curl -I "http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix=1&TileRow=0&TileCol=0&style=default&format=tiles&tk=你的密钥"
```

查看 `Content-Type` 响应头：
- `image/png` 或 `image/jpeg` = 返回的是图片
- `application/xml` 或 `text/xml` = 返回的是XML

2. **在浏览器开发者工具中**：
   - 打开Network标签
   - 访问URL
   - 查看Response Headers中的Content-Type

## GetCapabilities 和 GetTile 的关系

### 只有GetCapabilities能否完成WMTS服务的显示？

**答案：不能。** GetCapabilities和GetTile是WMTS服务中**两个不同且互补**的请求类型：

#### GetCapabilities的作用（元数据）
- ✅ 提供服务的**配置信息**和**参数说明**
- ✅ 告诉客户端**如何**请求瓦片
- ❌ **不能**直接显示地图
- ❌ **不包含**实际的瓦片图片数据

#### GetTile的作用（实际数据）
- ✅ 返回**实际的瓦片图片**
- ✅ 用于在地图上**显示**具体的地理区域
- ❌ **需要**先知道正确的参数（这些参数可以从GetCapabilities获取）

### 完整的WMTS服务使用流程

```
1. 获取服务能力文档（GetCapabilities）
   ↓
   解析XML，获取：
   - 图层名称（LAYER）
   - 瓦片矩阵集（tileMatrixSet）
   - 支持的级别范围
   - URL模板格式
   ↓
2. 根据地图视图计算需要的瓦片
   ↓
   计算：
   - 当前缩放级别（TileMatrix）
   - 需要哪些瓦片（TileRow, TileCol）
   ↓
3. 请求瓦片图片（GetTile）
   ↓
   使用GetCapabilities中获取的参数：
   - LAYER=vec
   - tileMatrixSet=w
   - TileMatrix=10
   - TileRow=512
   - TileCol=512
   ↓
4. 将瓦片图片拼接显示在地图上
```

### 实际应用场景

**场景1：手动配置（不需要GetCapabilities）**
- 如果你已经知道所有参数（图层名、矩阵集、级别范围等）
- 可以直接使用GetTile请求获取瓦片
- 适用于固定配置的服务，如天地图

**场景2：自动配置（需要GetCapabilities）**
- GIS软件或地图库需要自动发现和配置服务
- 先调用GetCapabilities获取服务信息
- 然后根据用户的地图视图自动计算并请求相应的GetTile
- 适用于通用的、可配置的地图服务

### 总结

| 请求类型 | 返回内容 | 用途 | 能否显示地图 |
|---------|---------|------|------------|
| **GetCapabilities** | XML元数据 | 获取服务配置信息 | ❌ 不能 |
| **GetTile** | 图片文件 | 获取实际瓦片数据 | ✅ 可以（需要多个瓦片拼接） |

**两者配合使用：**
- GetCapabilities = "说明书"（告诉你怎么用）
- GetTile = "实际产品"（提供你要的东西）

只有GetCapabilities就像只有说明书没有产品，无法完成显示；只有GetTile就像有产品但不知道参数，需要手动配置。

## GetCapabilities XML中是否包含GetTile地址？

### 关键问题：只知道GetCapabilities地址，能否知道GetTile地址？

**答案：对于天地图来说，不能直接推断出完整的GetTile地址。**

### 天地图GetCapabilities XML的实际内容分析

根据实际的天地图GetCapabilities XML数据，我们可以看到：

#### 1. OperationsMetadata（操作元数据）

```xml
<ows:Operation name="GetTile">
  <ows:DCP>
    <ows:HTTP>
      <ows:Get xlink:href="http://t0.tianditu.gov.cn/vec_w/wmts?">
        <ows:Constraint name="GetEncoding">
          <ows:AllowedValues>
            <ows:Value>KVP</ows:Value>
          </ows:AllowedValues>
        </ows:Constraint>
      </ows:Get>
    </ows:HTTP>
  </ows:DCP>
</ows:Operation>
```

**从这部分可以知道：**
- ✅ 基础URL：`http://t0.tianditu.gov.cn/vec_w/wmts?`
- ✅ 编码方式：KVP（Key-Value Pair，即查询参数方式）
- ❌ **没有**具体的参数模板
- ❌ **不知道**需要哪些参数名称

#### 2. Layer信息

```xml
<Layer>
  <ows:Identifier>vec</ows:Identifier>
  <Format>tiles</Format>
  <TileMatrixSetLink>
    <TileMatrixSet>w</TileMatrixSet>
  </TileMatrixSetLink>
</Layer>
```

**从这部分可以知道：**
- ✅ 图层标识符：`vec`
- ✅ 格式：`tiles`
- ✅ 瓦片矩阵集：`w`
- ❌ **没有**ResourceURL模板

#### 3. TileMatrixSet信息

XML中包含了详细的瓦片矩阵信息：
- 支持的级别（1-18）
- 每个级别的瓦片尺寸（256x256）
- 每个级别的瓦片数量（MatrixWidth x MatrixHeight）
- 坐标参考系统（EPSG:900913）

**从这部分可以知道：**
- ✅ 瓦片矩阵的详细配置
- ✅ 可以用于计算瓦片坐标
- ❌ **不知道**如何构建GetTile URL

### 缺失的关键信息

天地图的GetCapabilities XML中**缺少**以下信息：

1. **ResourceURL模板**
   - 标准WMTS规范中，ResourceURL应该包含URL模板
   - 例如：`http://.../wmts?LAYER={Layer}&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}`
   - 天地图的XML中没有这个元素

2. **参数名称**
   - 不知道参数名是`TileMatrix`还是`Level`
   - 不知道参数名是`TileRow`还是`Y`
   - 不知道参数名是`TileCol`还是`X`

3. **必需参数**
   - 不知道是否需要`tk`（密钥）参数
   - 不知道是否需要`style`参数
   - 不知道参数的具体格式要求

### 为什么无法推断？

```
已知信息：
- 基础URL: http://t0.tianditu.gov.cn/vec_w/wmts?
- 编码方式: KVP
- 图层: vec
- 矩阵集: w
- 格式: tiles

未知信息：
- 参数名称是什么？（TileMatrix? Level? Z?）
- 参数格式是什么？（大小写？下划线？）
- 需要哪些必需参数？（tk? style?）
- 参数的顺序和组合方式？

结果：无法构建完整的GetTile URL
```

### 实际需要的GetTile URL格式

通过实际使用或文档，我们知道天地图的GetTile URL格式是：
```
http://t0.tianditu.gov.cn/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix={级别}&TileRow={行号}&TileCol={列号}&style=default&format=tiles&tk={密钥}
```

**这些信息在GetCapabilities XML中都没有明确说明！**

### 不同服务的差异

| 服务类型 | GetCapabilities是否包含URL模板 | 能否推断GetTile地址 |
|---------|------------------------------|-------------------|
| **标准WMTS服务** | ✅ 通常包含ResourceURL | ✅ 可以推断 |
| **天地图服务** | ❌ 不包含ResourceURL | ❌ **无法推断** |
| **其他商业服务** | 视实现而定 | 视实现而定 |

### 如何获取GetTile地址？

对于天地图这样的服务，有几种方式：

1. **查阅官方文档**
   - 天地图官方文档会说明API的使用方法
   - 包含完整的URL格式和参数说明

2. **参考示例代码**
   - 查看其他开发者提供的示例
   - 学习已有的集成方案

3. **实际测试**
   - 尝试不同的参数组合
   - 通过错误信息推断正确的格式

4. **使用GIS软件**
   - QGIS、ArcGIS等软件可能已经内置了天地图的配置
   - 可以查看软件是如何构建URL的

### 总结

| 问题 | 答案 |
|-----|------|
| GetCapabilities XML中是否包含GetTile地址？ | ❌ **天地图不包含** |
| 能否直接使用？ | ❌ **不能，没有URL模板** |
| 能否推断出GetTile的完整格式？ | ❌ **不能，缺少参数名称和格式信息** |
| 需要什么额外信息？ | ✅ **需要官方文档、示例代码或实际测试** |

**关键点：**
- 天地图的GetCapabilities XML只提供了**部分信息**（图层、矩阵集、级别等）
- 但**缺少构建URL的关键信息**（参数名称、格式、必需参数等）
- 因此，**仅凭GetCapabilities无法推断出GetTile地址**
- 需要结合**官方文档**或**实际经验**才能正确使用服务

## Cesium对WMTS GetCapabilities的支持

### 问题：Cesium是否支持直接加载GetCapabilities XML地址来渲染WMTS服务？

**答案：不支持。** Cesium不提供直接通过GetCapabilities XML地址自动加载WMTS服务的功能。

### Cesium的WMTS加载方式

Cesium需要使用`WebMapTileServiceImageryProvider`来加载WMTS服务，但**需要手动配置所有参数**，不能直接传入GetCapabilities的URL。

#### 1. 手动配置方式

对于天地图，**最实用的方式是在url参数中直接提供完整的URL模板**：

```javascript
var viewer = new Cesium.Viewer('cesiumContainer');

// 天地图矢量地图配置（推荐方式）
var wmtsProvider = new Cesium.WebMapTileServiceImageryProvider({
    // 关键：直接在url中提供完整的GetTile URL模板
    url: "http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=YOUR_KEY",
    layer: "tdtBasicLayer",
    style: "default",
    format: "image/jpeg",
    tileMatrixSetID: "GoogleMapsCompatible",
});

viewer.imageryLayers.addImageryProvider(wmtsProvider);
```

**说明：**
- Cesium会自动识别URL中的`{TileMatrix}`, `{TileRow}`, `{TileCol}`占位符并替换
- 这种方式不需要从GetCapabilities XML中提取参数，直接使用URL模板即可
- 即使GetCapabilities XML不完整（如天地图），也能正常工作

#### 2. 天地图的特殊配置（实际可用方式）

由于天地图需要`tk`参数，且GetCapabilities XML中没有URL模板，**最实用的方式是在url参数中直接提供完整的URL模板**：

```javascript
// 推荐方式：直接在url中提供完整的GetTile URL模板
var wmtsProvider = new Cesium.WebMapTileServiceImageryProvider({
    // 关键：url参数直接包含完整的URL模板，Cesium会自动替换占位符
    url: "http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=YOUR_KEY",
    layer: "tdtBasicLayer",              // 注意：这里不是"vec"，而是"tdtBasicLayer"
    style: "default",
    format: "image/jpeg",                 // 注意：格式是"image/jpeg"，不是"tiles"
    tileMatrixSetID: "GoogleMapsCompatible", // 注意：使用"GoogleMapsCompatible"，不是"w"
});

viewer.imageryLayers.addImageryProvider(wmtsProvider);
```

**关键点说明：**

1. **url参数**：
   - ✅ 直接提供完整的GetTile URL模板
   - ✅ 包含所有必需参数（service, request, version, LAYER, tileMatrixSet等）
   - ✅ 包含占位符：`{TileMatrix}`, `{TileRow}`, `{TileCol}`
   - ✅ 包含tk密钥参数
   - Cesium会自动替换这些占位符为实际的瓦片坐标

2. **layer参数**：
   - 使用`"tdtBasicLayer"`，而不是XML中的`"vec"`
   - 这是Cesium内部使用的图层标识符

3. **format参数**：
   - 使用`"image/jpeg"`，而不是XML中的`"tiles"`
   - 这是实际返回的图片格式

4. **tileMatrixSetID参数**：
   - 使用`"GoogleMapsCompatible"`，而不是XML中的`"w"`
   - 这告诉Cesium使用Google Maps兼容的瓦片矩阵集

**天地图影像服务的配置（类似）：**

```javascript
var imgProvider = new Cesium.WebMapTileServiceImageryProvider({
    url: "http://t0.tianditu.com/img_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=img&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=YOUR_KEY",
    layer: "tdtBasicLayer",
    style: "default",
    format: "image/jpeg",
    tileMatrixSetID: "GoogleMapsCompatible",
});
```

**为什么这种方式有效？**

- Cesium的`WebMapTileServiceImageryProvider`支持在`url`参数中直接提供URL模板
- 当检测到URL中包含`{TileMatrix}`, `{TileRow}`, `{TileCol}`占位符时，会自动替换
- 这种方式避免了复杂的参数配置，直接使用完整的URL模板

### 为什么Cesium不支持直接加载GetCapabilities？

1. **XML解析复杂性**
   - 不同服务的GetCapabilities XML格式可能有差异
   - 需要处理各种边界情况和特殊配置

2. **参数不完整**
   - 如天地图，GetCapabilities XML中缺少URL模板
   - 需要额外的配置信息（如密钥、参数格式等）

3. **灵活性考虑**
   - 手动配置可以更精确地控制参数
   - 可以处理特殊需求和自定义配置

### 其他地图库的支持情况

| 地图库 | 是否支持GetCapabilities URL | 说明 |
|--------|---------------------------|------|
| **Cesium** | ❌ 不支持 | 需要手动配置参数 |
| **OpenLayers** | ✅ 支持 | 可以传入GetCapabilities URL，自动解析 |
| **Leaflet** | ⚠️ 部分支持 | 需要插件，如`leaflet.wmts` |
| **Mapbox GL** | ❌ 不支持 | 不支持WMTS |
| **QGIS/ArcGIS** | ✅ 支持 | 桌面GIS软件通常支持 |

### OpenLayers的示例（对比）

OpenLayers可以直接使用GetCapabilities URL：

```javascript
import TileLayer from 'ol/layer/Tile';
import WMTS from 'ol/source/WMTS';
import WMTSCapabilities from 'ol/format/WMTSCapabilities';

// 方式1：直接使用GetCapabilities URL（推荐）
var parser = new WMTSCapabilities();
fetch('http://t0.tianditu.gov.cn/vec_w/wmts?service=wmts&request=GetCapabilities&version=1.0.0&tk=YOUR_KEY')
    .then(function(response) {
        return response.text();
    })
    .then(function(text) {
        var result = parser.read(text);
        var options = optionsFromCapabilities(result, {
            layer: 'vec',
            matrixSet: 'w'
        });
        var wmtsLayer = new TileLayer({
            source: new WMTS(options)
        });
        map.addLayer(wmtsLayer);
    });
```

### 总结

| 问题 | 答案 |
|-----|------|
| Cesium是否支持直接加载GetCapabilities URL？ | ❌ **不支持** |
| 如何在Cesium中加载WMTS？ | ✅ **手动配置WebMapTileServiceImageryProvider参数** |
| 能否从GetCapabilities自动提取参数？ | ⚠️ **可以，但需要自己解析XML** |
| 天地图在Cesium中的配置 | ✅ **在url参数中直接提供完整的URL模板（推荐）** |

**天地图配置的关键要点：**

1. **url参数**：直接提供完整的GetTile URL模板，包含所有参数和占位符
   ```
   url: "http://t0.tianditu.com/vec_w/wmts?service=wmts&request=GetTile&version=1.0.0&LAYER=vec&tileMatrixSet=w&TileMatrix={TileMatrix}&TileRow={TileRow}&TileCol={TileCol}&style=default&format=tiles&tk=YOUR_KEY"
   ```

2. **其他参数**：
   - `layer: "tdtBasicLayer"`（不是XML中的"vec"）
   - `format: "image/jpeg"`（不是XML中的"tiles"）
   - `tileMatrixSetID: "GoogleMapsCompatible"`（不是XML中的"w"）

3. **为什么这样配置？**
   - Cesium会自动识别URL中的占位符并替换为实际瓦片坐标
   - 这种方式最简单直接，不需要复杂的参数配置
   - 即使GetCapabilities XML不完整，也能正常工作

**建议：**
- ✅ **推荐方式**：直接在url参数中提供完整的URL模板（如上面的示例）
- ⚠️ 如果需要从GetCapabilities自动提取，需要自己解析XML
- ⚠️ 如果希望完全自动解析，可以考虑使用OpenLayers或其他支持GetCapabilities的地图库

