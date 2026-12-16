# 区域找色与色彩感知 (FindColor)

## 1. 功能概述
在屏幕或图片中寻找指定颜色的像素、色块位置、多点相对拓扑比色或校验单点像素吸色。常用于无图场景下的按钮状态检索、高亮焦点定位及指示灯变色捕获。

## 2. 核心特性
- **偏色容差控制**：支持 RGB 三通道最大距离容差（0 ~ 255），适应轻微抗锯齿或渐变色差。
- **定位模式自选**：
  - `First`：极速扫描模式，命中第一个符合像素即刻返回。
  - `Centroid`：形态学连通色块质心模式，计算所有命中像素几何质心中心，确保点击正中。
  - `MultiPoint`：多点相对拓扑锚点找色，通过比对多个相对偏移点颜色，抗动态背景干扰能力极强。
  - `PixelCheck`：吸色校验，比对指定坐标点实际颜色与期望颜色的匹配状态。
- **超时轮询**：支持设置 `timeout_ms` 与 `interval_ms` 重试。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `FilePicker` | `""` | 输入图像（路径、内存图像对象或变量引用） |
| `color` | `string` | `"#FF0000"` | 目标颜色，支持 HEX（`#RRGGBB`）或 RGB 色值 |
| `tolerance` | `number` | `10` | 偏色容差（0 ~ 255） |
| `search_region` | `string` | `""` | 搜索 ROI 区域（`x, y, w, h`）或像素坐标 |
| `find_mode` | `string` | `"First"` | 定位模式：`First`, `Centroid`, `MultiPoint`, `PixelCheck` |
| `offset_points` | `string` | `""` | `MultiPoint` 模式相对偏移点 `dx,dy,#Color\|...` 或 JSON 数组 |
| `expected_color` | `string` | `""` | `PixelCheck` 模式期望比对的颜色 |
| `timeout_ms` | `number` | `0` | 最长允许查找超时毫秒数 |
| `interval_ms` | `number` | `100` | 超时重试匹配间隔毫秒数 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 找色或校验是否成功（`true` / `false`） |
| `last_vision_point` | `Point` | 找色/拾色目标坐标 |
| `last_vision_points` | `List<Point>` | 符合特征的坐标列表 |
| `last_vision_count` | `number` | 匹配到的像素/色块数量 |
| `last_vision_elapsed_ms` | `real` | 找色算法耗时（ms） |
| `pixel_color_hex` | `string` | 拾取的 HEX 颜色字符串 |
