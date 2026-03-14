# iOS Camera/Photo Library Demo

## 简介

展示 iOS 图片选择器：PHPickerViewController 用法。

## 启动和使用

在 Xcode 中打开 `ios-camera-demo.xcodeproj`，运行即可。

## 教程

### 使用 PHPickerViewController

```swift
var config = PHPickerConfiguration()
config.selectionLimit = 1
config.filter = .images

let picker = PHPickerViewController(configuration: config)
picker.delegate = self
present(picker, animated: true)
```

### 权限说明

需要在 Info.plist 中添加：
- `NSPhotoLibraryUsageDescription`: 访问相册权限
