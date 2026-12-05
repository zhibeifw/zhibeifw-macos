# 智悲佛网 · macOS

面向 Mac，工程包含 Mac App 和桌面小组件。

## 本地构建

在 Xcode 中打开 `ios/ZhibeiFW.xcodeproj`，选择 `ZhibeiFWMac` 方案及对应设备。以下命令可在装有相应平台 SDK 的 Mac 上检查编译。

```sh
xcodebuild -project ios/ZhibeiFW.xcodeproj -scheme ZhibeiFWMac -configuration Debug -destination "platform=macOS" CODE_SIGNING_ALLOWED=NO build
```
