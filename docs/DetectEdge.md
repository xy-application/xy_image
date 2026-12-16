# 高精边缘检测与轮廓提取 (DetectEdge)

## 1. 功能概述
高精几何边缘提取通道，单节点支持 Canny 滞后门限、0.05px 亚像素导数插值以及几何轮廓追踪与多维过滤。

## 2. 核心特性
- **算法自选模式**：
  - `Canny`：基于双阈值滞后算法提取离散边缘掩码。
  - `Subpixel`：基于高斯/抛物线一阶与二阶梯度插值，提取达 0.05 像素精度的高精亚像素边缘坐标。
  - `Contour`：基于几何拓扑链表提取封闭与开放外轮廓。
- **轮廓面积门限**：设置 `min_area` 与 `max_area` 进行几何特征挑选去噪。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `FilePicker` | `""` | 输入的源图像路径或变量 |
| `edge_method` | `string` | `"Canny"` | 边缘检测算法：`Canny` / `Subpixel` / `Contour` |
| `low_threshold` | `real` | `50.0` | 低滞后门限（0.0 ~ 255.0） |
| `high_threshold` | `real` | `100.0` | 高滞后门限（0.0 ~ 255.0） |
| `min_area` | `real` | `10.0` | 最小轮廓面积门限 |
| `max_area` | `real` | `1000000.0` | 最大轮廓面积门限 |
| `subpixel_method` | `string` | `"GaussianInterpolation"` | 亚像素插值算法：`GaussianInterpolation` / `Parabolic` |
| `output_path` | `string` | `""` | 可选边缘掩码图保存路径 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 边缘检测是否包含有效目标（`true` / `false`） |
| `last_vision_elapsed_ms` | `real` | 算法耗时（ms） |
| `last_vision_point` | `Point` | 主边缘/轮廓中心坐标 |
| `last_vision_points` | `List<Point>` | 提取到的所有边缘坐标点阵 |
| `last_vision_rect` | `Rect` | 主轮廓外接矩形 |
| `last_vision_rects` | `List<Rect>` | 所有符合条件的轮廓外接矩形列表 |
| `last_vision_count` | `number` | 提取到的有效边缘点/轮廓数量 |
