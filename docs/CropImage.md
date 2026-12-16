# 图像裁剪 (CropImage)

## 1. 功能概述
基于指定 ROI 矩形坐标或中心锚点对图像进行精确裁剪，支持姿态跟随偏移叠加与边界安全保护（防止越界崩溃）。

## 2. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `Path` | `""` | 输入源图像路径或上下文变量 |
| `crop_rect` | `Rect` | `"0, 0, 200, 200"` | 裁剪矩形区域 `x, y, w, h` |
| `crop_mode` | `String` | `"Rect"` | 裁剪模式：`Rect` 自由坐标 / `Center` 中心锚点 |
| `fixture_origin` | `Point` | `""` | 可选姿态跟随基准点引用（如 `last_vision_point`） |

## 3. Output Variables

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `Boolean` | 图像裁剪动作是否成功执行（`true` / `false`） |
| `last_vision_image` | `Image` | 裁剪后的输出图像 |
| `last_vision_elapsed_ms` | `Real` | 裁剪算法耗时（ms） |
