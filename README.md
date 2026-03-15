# iOS Camera/Photo Library Demo

## 简介

本 Demo 展示 iOS 图片选择器的用法，使用 PHPickerViewController 从相册选择图片。PHPickerViewController 是 iOS 14 引入的新版图片选择 API，取代了旧的 UIImagePickerController。

## 基本原理

PHPickerViewController 是 PhotosUI 框架中的图片选择器，其核心机制包括：

1. **系统自带**：无需导入第三方库，iOS 原生支持
2. **权限管理**：访问相册需要用户授权
3. **配置灵活**：支持选择数量限制、媒体类型过滤
4. **异步加载**：图片通过 provider 异步加载
5. **隐私保护**：用户可选择只授权部分相册

## 教程

### 1. 配置 PHPicker

```swift
var config = PHPickerConfiguration()
config.selectionLimit = 1  // 最多选择数量，0 表示无限制
config.filter = .images    // 只显示图片
// config.filter = .videos  // 只显示视频
```

### 2. 创建选择器

```swift
let picker = PHPickerViewController(configuration: config)
picker.delegate = self
present(picker, animated: true)
```

### 3. 实现代理方法

```swift
func picker(_ picker: PHPickerViewController, didFinishPicking results: [PHPickerResult]) {
    picker.dismiss(animated: true)

    guard let provider = results.first?.itemProvider else { return }

    if provider.canLoadObject(ofClass: UIImage.self) {
        provider.loadObject(ofClass: UIImage.self) { [weak self] image, error in
            DispatchQueue.main.async {
                self?.imageView.image = image as? UIImage
            }
        }
    }
}
```

### 4. 配置 Info.plist

需要在 Info.plist 中添加隐私权限描述：

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>需要访问相册以选择图片</string>
```

## 关键代码详解

本 Demo 展示了完整的图片选择流程：

### ImageView 配置

```swift
imageView.contentMode = .scaleAspectFit
imageView.backgroundColor = .systemGray5
imageView.layer.cornerRadius = 10
imageView.clipsToBounds = true
```

**代码解析**：
- `contentMode = .scaleAspectFit`：保持宽高比缩放，适应视图大小
- `backgroundColor`：设置灰色背景，图片为空时显示
- `layer.cornerRadius`：添加圆角
- `clipsToBounds = true`：确保圆角裁剪生效

### 发起选择

```swift
@objc private func selectImage() {
    var config = PHPickerConfiguration()
    config.selectionLimit = 1
    config.filter = .images

    let picker = PHPickerViewController(configuration: config)
    picker.delegate = self
    present(picker, animated: true)
}
```

**关键点说明**：
- `selectionLimit = 1`：限制只能选择一张图片
- `filter = .images`：只显示图片，过滤掉视频
- `present()`：以模态方式弹出选择器

### 代理回调处理

```swift
extension ViewController: PHPickerViewControllerDelegate {
    func picker(_ picker: PHPickerViewController, didFinishPicking results: [PHPickerResult]) {
        picker.dismiss(animated: true)

        guard let provider = results.first?.itemProvider else { return }

        if provider.canLoadObject(ofClass: UIImage.self) {
            provider.loadObject(ofClass: UIImage.self) { [weak self] image, error in
                DispatchQueue.main.async {
                    self?.imageView.image = image as? UIImage
                }
            }
        }
    }
}
```

**代码解析**：

1. **dismiss**：关闭选择器
2. **guard let provider**：检查是否有选中项
3. **canLoadObject**：检查 provider 是否可以加载 UIImage
4. **loadObject**：异步加载图片
5. **DispatchQueue.main.async**：回到主线程更新 UI

### Auto Layout 约束

```swift
NSLayoutConstraint.activate([
    imageView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 30),
    imageView.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 20),
    imageView.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -20),
    imageView.heightAnchor.constraint(equalToConstant: 300),

    selectButton.topAnchor.constraint(equalTo: imageView.bottomAnchor, constant: 30),
    selectButton.centerXAnchor.constraint(equalTo: view.centerXAnchor)
])
```

- 图片视图高度固定为 300pt
- 选择按钮居中显示在图片下方

## 运行效果

1. 屏幕显示一个圆角图片视图和"选择图片"按钮
2. 点击"选择图片"按钮，系统弹出 PHPicker 图片选择器
3. 用户可以从相册中选择一张图片
4. 选择完成后，图片显示在 ImageView 中
5. 如果未选择图片直接关闭，选择器消失，无任何操作

## 权限说明

### Info.plist 配置

必须在 Info.plist 中添加以下键：

```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>需要访问相册以选择图片用于展示</string>
```

### 权限行为

- **首次使用**：首次点击选择图片时，系统会弹出权限请求对话框
- **用户拒绝**：用户拒绝授权后，需要到系统设置中手动开启
- **完全访问**：iOS 14+ 支持受限访问，用户可选择只授权访问部分相册

## 注意事项

1. **PHPicker vs UIImagePickerController**：iOS 14+ 推荐使用 PHPicker，更灵活
2. **异步加载**：图片加载是异步的，需要回调中处理结果
3. **内存管理**：使用 `[weak self]` 避免循环引用
4. **线程安全**：UI 更新必须在主线程执行
5. **选择限制**：`selectionLimit = 0` 表示无限制选择
