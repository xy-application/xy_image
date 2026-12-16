# 图像缩放 (ResizeImage)

## 1. 功能概述
对图像分辨率或比例因子进行按需放缩，支持保持长宽比与双线性（Bilinear）、近邻（Nearest）及 Lanczos3 重采样算法。

## 2. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `Path` | `""` | 输入图像路径或变量 |
| `resize_mode` | `String` | `"Dimensions"` | 缩放模式：`Dimensions` 按绝对尺寸 / `Scale` 按比例因子 |
| `target_size` | `Size` | `"800, 600"` | 目标尺寸 `宽, 高` 或浮点比例因子（如 `0.5`） |
| `keep_aspect_ratio` | `Boolean` | `"false"` | 是否锁定长宽比 |
| `interpolation` | `String` | `"Bilinear"` | 重采样插值算法：`Bilinear` / `Nearest` / `Lanczos3` |

## 3. Output Variables

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `Boolean` | 图像缩放动作是否成功执行（`true` / `false`） |
| `last_vision_image` | `Image` | 缩放后的输出图像 |
| `last_vision_elapsed_ms` | `Real` | 缩放算法耗时（ms） |
