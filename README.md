# SeniorDev

https://developer.apple.com/documentation/uikit/uitabbarcontroller

https://developer.apple.com/videos/play/tech-talks/111466/

Apple 官方文档有明确说明，底部 Tab Bar 最多显示 5 个 Item，超过则显示 4 个 + More。iPhone Duo 侧边 Tab Bar 暂未找到明确的数量上限，官方仅说明会根据可用空间自动折叠。目前实测不同 iOS 版本存在显示 5 个或 6 个的差异，建议以 5 个作为兼容性设计基准。



Liquid Glass Tab Bar 的 iOS 和 Android 双端 POC 已基本完成，先分享一下目前的效果视频。

* 支持玻璃材质、背景模糊、透镜折射效果。
* 支持点击切换、长按拖动及回弹动效。
* 支持实时调整玻璃材质、折射强度及动画参数。
* 采用第三方库结合原生自定义 Shader 实现，尽量对齐 iOS 原生效果。

目前双端整体效果比较接近，部分视觉细节仍有差异，后续可根据产品和设计反馈进一步调整。

技术方案

* iOS 26+：采用系统原生 Liquid Glass 方案（目标方案）。
* iOS 26 以下：基于 BarredEwe/LiquidGlass，结合 SwiftUI、Metal 及 RN Fabric 桥接实现。
* Android 13+：基于 react-native-liquid-glassmorphism，结合自定义 AGSL Shader 实现。
