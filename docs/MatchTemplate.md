# 模板匹配定位 (MatchTemplate)

## 1. 功能概述
`MatchTemplate` 算子是视觉定位的核心算子。基于 NCC（归一化互相关，Normalized Cross-Correlation）算法，在目标大图（屏幕截图或大图像）中精准快速检索小模板图像。

## 2. 核心特性
- **多尺度 DPI 自适应**：内置金字塔多尺度缩放搜索（`multi_scale`），自动适应不同屏幕高分屏缩放（100%、125%、150%、200%）导致模板尺寸微变失配。
- **Alpha 透明背景掩码**：自动感知识别带透明 Alpha 通道的 PNG 图标，透明区域不参与匹配计算，解决复杂背景干扰。
- **基准姿态跟随 (Fixture Alignment)**：支持可选 `fixture_origin` 参数，根据上游定位节点实时调整搜索 ROI 相对偏移。
- **多目标定位**：支持设置 `max_count` 批量检索屏幕上多个同类目标，内置 NMS 自动过滤重叠选框。
- **超时轮询**：支持设置 `timeout_ms` 与 `interval_ms` 动态轮询重试。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `target` | `FilePicker` | `""` | 待查找的模板小图路径或变量（支持透明 PNG） |
| `source` | `FilePicker` | `""` | 被检索的源大图路径或变量（留空默认当前全屏截图） |
| `precision` | `real` | `0.8` | 匹配置信度阈值（0.0 ~ 1.0），高于此值视为命中 |
| `search_region` | `string` | `""` | 搜索 ROI 限制区域，格式 `x, y, w, h` |
| `fixture_origin` | `string` | `""` | 基准姿态参考点引用（如 `last_vision_point`） |
| `multi_scale` | `boolean` | `false` | 是否开启多尺度 DPI 粗精匹配 |
| `max_count` | `number` | `1` | 最大匹配数量（1 为单目标定位，>1 为多目标定位） |
| `timeout_ms` | `number` | `0` | 最长查找超时毫秒数 |
| `interval_ms` | `number` | `100` | 超时重试检索间隔毫秒数 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 模板查找是否匹配成功（`true` / `false`） |
| `last_vision_point` | `Point` | 最佳匹配目标的中心坐标 |
| `last_vision_points` | `List<Point>` | 所有符合条件匹配目标的中心坐标列表 |
| `last_vision_rect` | `Rect` | 最佳匹配目标的外接矩形框 |
| `last_vision_rects` | `List<Rect>` | 所有匹配目标的外接矩形列表 |
| `last_vision_score` | `real` | 最高匹配置信度得分（0.0 ~ 1.0） |
| `last_vision_count` | `number` | 匹配到的目标数量 |
| `last_vision_elapsed_ms` | `real` | 模板匹配算法耗时（ms） |
