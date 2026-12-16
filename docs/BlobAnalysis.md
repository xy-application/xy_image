# 连通域与斑点分析 (BlobAnalysis)

## 1. 功能概述
工业级连通域标记（Connected Components Labeling）与斑点特征统计分析算子。分析二值图像中的独立图形块，计算大小、位置、包围框和数量，支持姿态跟随与工业缺陷统计。

## 2. 核心特性
- **两趟扫描连通域算法**：支持 4-邻域与 8-邻域连通性，快速分割互不连通的前景斑点块。
- **全要素工业统计**：自动统计斑点总数，计算每个斑点的精确面积（像素点数）、水平垂直外接包围盒 `Rect` 以及重心质心坐标 `(cx, cy)`。
- **面积门限去噪**：设定 `min_area` 与 `max_area`，自动过滤微小噪点或超大粘连杂质。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `FilePicker` | `""` | 二值灰度图像路径或变量 |
| `connectivity` | `number` | `8` | 连通邻域模式：`4` 或 `8` |
| `min_area` | `number` | `10` | 最小斑点面积阈值（过滤微小噪点） |
| `max_area` | `number` | `1000000` | 最大允许斑点面积阈值 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 斑点分析是否成功且存在有效目标（`true` / `false`） |
| `last_vision_point` | `Point` | 主斑点质心坐标 |
| `last_vision_points` | `List<Point>` | 所有斑点质心坐标列表 |
| `last_vision_rect` | `Rect` | 主斑点外接矩形 |
| `last_vision_rects` | `List<Rect>` | 所有斑点外接矩形列表 |
| `last_vision_count` | `number` | 分析提取出的有效斑点数量 |
| `last_vision_elapsed_ms` | `real` | 斑点分析算法耗时（ms） |
