# 

在 Cesium 中，Cardboard 主要用于 支持 Google Cardboard 这样的虚拟现实（VR）设备，以提供 立体 3D 视图，适用于移动设备上的 VR 体验。

作用

Cardboard 允许用户使用 Google Cardboard 设备来观看 Cesium 场景，并提供 双目立体视图，让用户能够沉浸式地浏览地球、城市、地形等 3D 数据。

Cesium 的 Cardboard 模式主要：
1.	创建立体视图：将视图分成左右两部分，分别提供给左右眼，实现 VR 立体视觉效果。
2.	支持设备运动感应：结合移动设备的陀螺仪、加速度计，实现头部移动时的视角变化。
3.	增强沉浸感：适用于 3D 可视化、地理漫游、飞行模拟等场景。

⸻

应用场景
1.	虚拟地理漫游
•	通过 VR 设备浏览地形、城市或建筑模型，比如在 Google Cardboard 上体验全球不同城市的 3D 场景。
2.	沉浸式 GIS 可视化
•	在 智能城市、环境模拟 或 地质研究 项目中，使用 VR 模式更直观地观察地形、建筑或数据分布情况。
3.	飞行模拟
•	结合 Cesium 的 Camera 控制，可用于模拟飞行体验，比如观看卫星轨道数据或飞行器轨迹。
4.	VR 教育和培训
•	结合 Cesium 地理数据，提供沉浸式教学体验，如历史地理课程、地球科学模拟等。
5.	地理游戏与娱乐
•	结合 VR 设备制作基于地理位置的互动游戏，如探索世界奇观、城市漫游等。

⸻

如何启用 Cardboard 模式？

Cesium 过去在 VRButton（已废弃）中提供了 Cardboard 选项，但目前官方推荐使用 WebXR 来支持 VR 设备。如果想要手动实现 Cardboard，可以：
1.	分屏渲染：创建两个 Cesium.Viewer 视图，分别提供给左右眼。
2.	陀螺仪控制：监听设备传感器数据，调整 Camera 角度。
3.	使用 WebXR API：结合 Cesium 和 WebXR API，支持现代 VR 设备（如 Oculus、Cardboard）。



是的，CesiumJS 最新版本中已移除对 Google Cardboard 的原生支持。早期版本（如 1.18）曾通过 vrButton 提供 Cardboard 模式，但该功能已被废弃，当前版本的官方文档和变更日志中未再提及相关支持。 ￼

目前，CesiumJS 更倾向于采用 WebXR 标准来支持现代 VR 设备。WebXR 提供了更广泛的设备兼容性和更强的功能，适用于包括 Oculus、HTC Vive 等主流 VR 头显。

替代方案：
•	使用 WebXR API： 结合 CesiumJS 和 WebXR，可以为支持 WebXR 的设备（如 Oculus Quest）提供沉浸式的 3D 地理浏览体验。 ￼
•	自定义实现 VR 模式： 如果仍希望在移动设备上实现类似 Cardboard 的 VR 功能，可以手动创建左右眼视图，并利用设备的陀螺仪数据控制视角。但需注意，这种方式实现复杂，且可能无法达到理想的用户体验。

建议：

考虑到 Cardboard 设备的逐渐淘汰，建议转向支持 WebXR 的现代 VR 设备，以获得更好的性能和用户体验。





