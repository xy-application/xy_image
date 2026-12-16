# 旋转与镜像 (RotateImage)

## 1. 功能概述
对图像进行顺时针正交旋转（0°、90°、180°、270°）及水平（Horizontal）或垂直（Vertical）镜像翻转。

## 2. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `Path` | `""` | 输入图像路径或变量 |
| `rotate_angle` | `Number` | `90` | 顺时针正交旋转角度（0, 90, 180, 270） |
| `flip_mode` | `String` | `"None"` | 镜像翻转模式：`None` / `Horizontal` / `Vertical` |

## 3. Output Variables

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `Boolean` | 图像旋转镜像动作是否成功执行（`true` / `false`） |
| `last_vision_image` | `Image` | 旋转/翻转后的输出图像 |
| `last_vision_elapsed_ms` | `Real` | 旋转算法耗时（ms） |
