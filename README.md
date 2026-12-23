# SeniorDev

TR App – Liquid Glass POC 验证总结

目前已完成 Liquid Glass 的初步技术验证，具体效果可参考以上录屏及截图。

1. 已验证内容

* 通过 createNativeBottomTabNavigator 实现 iOS 26+ 原生 Liquid Glass 导航效果。
* 初步完成 iPhone Duo 横竖屏适配，导航栏可显示在摄像头下方的预留区域，避免遮挡业务内容。
* 已验证原生 Bottom Accessory 的基本展示能力。

2. 目前发现的限制

* Tab 数量：部分设备及布局下，超过五个入口时，系统会自动收纳至 More。
* 导航栏高度：由系统管理，无法像现有 JS 导航一样自由设置高度。
* 动画效果：现有 Lottie 动画无法直接复用，部分视觉效果需要调整。
* Quick Bet：原生 Bottom Accessory 存在尺寸限制，现有动态宽高需求已有自定义实现方向，尚待进一步验证。

3. 建议实现方案

* iOS 26 及以上采用 Native Tab Navigator。
* iOS 26 以下及 Android 保留现有 JS Navigator。
* 保留配置开关，支持回退至原有导航方案。

分流主要集中在导航层，现有页面组件及业务逻辑原则上可以共用，降低对其他平台的影响。

4. 后续需要确认及验证

* 产品及设计是否接受 Tab 入口收纳、导航栏高度及动画效果的差异。
* Quick Bet 的最终展示及交互方案。
* 页面生命周期、导航跳转、Safe Area、业务状态及重复请求等兼容性验证。

目前 POC 已初步验证核心技术方案的可行性，具体开发工作量需结合最终需求进一步评估。



本次 Native Tab POC 主要改动集中在 jc-navigator 和 BasicApp 的 RN 层，复用现有原生导航库及 Duo 适配能力，核心导航功能无需额外开发 Native Bridge。
