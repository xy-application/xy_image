# 多视角交叉校验 (CrossViewCheck)

## 1. 功能概述
二检方案第一道核心算子。解耦多视角切片中的光度高光/阴影与结构性实体缺陷，对单视角方向性高光与单侧阴影做静默放行（`silent_pass = true`），对几何拓扑一致的实体结构缺陷进行精确提红标注并安全移交第二/三道，实现零漏检安全网。

## 2. 核心特性与工业标准
- **结构与光度解耦 (Sobel 梯度方向相关性)**：结合 3x3 Sobel 局部梯度方向相关系数 $R_{grad}$ 与亮度衰减比率 $Ratio_{decay}$，精确分离“无边缘结构的方向性高光”与“有一致边缘拓扑的实体缺陷”。
- **八连通域形态学滤波**：对候选缺陷做八连通域统计，按 `min_defect_area`（默认 4 像素）自动过滤高频小点配准微噪声。
- **零漏检非对称安全控制**：光影置信度 $C_{lighting} < 0.85$ 或存在实体缺陷连通域时，绝不静默放行（`silent_pass = false`），安全移交第二道分类网与第三道 PatchCore 兜底。
- **双视角高亮图差分存盘**：生成光影噪声标注为青色、实体缺陷标注为亮红色的三色对比标注图。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `primary_image` | `FilePicker` | `""` | 主视角待检测样本切片（路径或变量） |
| `warped_secondary_image` | `FilePicker` | `""` | 经 `HomographyWarp` 配准后的副视角切片（路径或变量） |
| `valid_mask` | `FilePicker` | `""` | 可选有效像素对齐掩码（过滤黑边 Padding，自动继承） |
| `diff_threshold` | `number` | `20` | 触发视差比较的灰度绝对差值门槛（0 ~ 255） |
| `luminance_decay_threshold` | `number` | `0.35` | 判定为方向性高光所需的副视角亮度衰减比例（0.0 ~ 1.0） |
| `gradient_corr_threshold` | `number` | `0.65` | 判定为实体边缘所需的结构梯度相关系数门槛（0.0 ~ 1.0） |
| `min_defect_area` | `number` | `4` | 判定为真实实体缺陷的最小连通域像素数 |
| `output_diff_path` | `string` | `""` | 可选差分高亮标注结果存盘路径 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 交叉校验算法是否执行成功（`true` / `false`） |
| `last_vision_elapsed_ms` | `real` | 梯度分析与连通域计算耗时（ms） |
| `silent_pass` | `boolean` | 第一道交叉校验是否静默放行（`true` 表示伪缺陷静默放行，`false` 表示需要进一步复核） |
| `is_lighting_artifact` | `boolean` | 是否为单纯的方向性高光或单侧阴影干扰（`true` / `false`） |
| `has_physical_defect` | `boolean` | 是否存在两视角几何拓扑一致的实体结构性缺陷（`true` / `false`） |
| `cross_view_result_json` | `string` | 包含详细像素计数、光影置信度与连通域面积的结构化判定 JSON |
