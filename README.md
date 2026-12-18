# 潮汐信标 · Tide Beacon

**一座海湾，三处回声。** 这是一款原创中文横屏 Android 立体短篇：低水位露出潮落渡站，茶档还在烧水，楼顶的潮表正等着重新报时。

![游戏实际运行：余汐埠](docs/images/harbor.jpg)

### 直接试玩

从 [本仓库的 Releases](https://github.com/azlove2021/TideBeacon/releases) 下载 `TideBeacon-1.0.0.apk`，在 Android 设备上安装即可，不需要电脑编译、注册或联网。需要 Android 7.0+、64 位 ARM（或 x86_64）及支持 OpenGL ES 3 的设备。安装来源与是否允许安装均由设备持有人决定。此版本为独立预览，不代表已在应用商店上架。

### 一轮怎么玩

1. 点「入夜巡港」，从阿澜茶档、潮落渡站、听潮观测所任选一处。
2. 点「听现场音」，读或听这个地点的节奏。「切档」在三种节奏间切换，按「接通信标」确认。选错可以重试。
3. 三处接通后看港岸依次亮灯，再切「纯景模式」回看。上次的接通进度会保留。

空白处**单指拖动**环视，**双指捏合**缩放，**双指同向**移动取景；也可通过「看全港」和缩放按钮观察街区。没有计时、语言识别或麦克风权限。

| 茶档：热茶还在 | 渡站：最后一班船 |
| --- | --- |
| ![游戏实拍：茶档](docs/images/teahouse.jpg) | ![游戏实拍：渡站](docs/images/ferry-hall.jpg) |

- [开发设计、素材工艺与导出步骤](docs/DEVELOPMENT-DESIGN.md)
- [版本测试记录与已知边界](docs/QA.md)
- [素材来源与许可](docs/CREDITS.md)
- [下载可重建的 Godot 工程源码](https://github.com/azlove2021/TideBeacon/releases/download/v1.0.0-preview/TideBeacon-1.0.0-Source.zip)

源码附带已生成的模型与音频。直接用 Godot 4.7.2 导入 `game/project.godot` 并按 F5 即可，不必先执行美术工具。

