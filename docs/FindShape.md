# 几何形状识别与定位 (FindShape)

## 1. 功能概述
基于霍夫空间与拓扑几何分类，精准识别图片中的圆形、直线、矩形、三角形及多边形，并返回质心中心坐标与外接轮廓框。

## 2. 核心特性
- **算法多样性**：
  - `HoughTransform`：霍夫累加器投票识别找圆/找线。
  - `GeometricClassify`：几何拓扑拟合与顶点多边形拟合。
  - `HuMoments`：基于 Hu 不变矩特征比对几何形状。
- **参数灵活控制**：支持指定 `min_area` 几何面积、霍夫找圆的 `min_radius` 与 `max_radius` 半径范围以及投票门限 `hough_threshold`。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `FilePicker` | `""` | 二值或灰度图像路径或变量 |
| `target_shape` | `string` | `"Circle"` | 目标特征形态：`Circle` / `Line` / `Rectangle` / `Triangle` / `Polygon` |
| `classify_method` | `string` | `"HoughTransform"` | 分类定位算法：`HoughTransform` / `GeometricClassify` / `HuMoments` |
| `min_area` | `real` | `30.0` | 最小几何面积（过滤微小噪点） |
| `min_radius` | `number` | `10` | 最小圆半径（仅 Hough 模式生效） |
| `max_radius` | `number` | `100` | 最大圆半径（仅 Hough 模式生效） |
| `hough_threshold` | `number` | `50` | 霍夫空间投票累加门限 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 是否找到目标几何形状（`true` / `false`） |
| `last_vision_elapsed_ms` | `real` | 算法耗时（ms） |
| `last_vision_point` | `Point` | 识别到的几何形状中心/质心坐标 |
| `last_vision_points` | `List<Point>` | 提取到的所有形状坐标列表 |
| `last_vision_rect` | `Rect` | 主形状外接矩形 |
| `detected_shape` | `string` | 识别到的形状名称类别 |
