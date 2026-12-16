# 尺寸与公差测量 (MeasureDimension)

## 1. 功能概述
`MeasureDimension` 算子用于测量点线距离、线线夹角与圆度公差，换算真实物理毫米（mm）数值，并自动比对公差上下限输出工业 `OK / NG` 判定结果。

## 2. 核心特性
- **真实物理单位**：结合 `scale_mm_per_pixel` 物理比例尺换算真实毫米距离。
- **工业公差判定**：设定 `min_limit` 与 `max_limit`，自动给出公差范围判定结果 `measurement_ok`。
- **多种测量模式**：支持 `Distance` (距离)、`Angle` (角度) 与 `Circularity` (圆度)。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `measure_type` | `string` | `"Distance"` | 测量类型：`Distance` (距离) / `Angle` (角度) / `Circularity` (圆度) |
| `feature1` | `string` | `"last_match_points"` | 目标特征一（坐标或点/矩形变量） |
| `feature2` | `string` | `"0, 0"` | 目标特征二（坐标或点变量） |
| `scale_mm_per_pixel` | `real` | `1.0` | 基础像素换算为毫米比例尺 |
| `min_limit` | `real` | `0.0` | 判定 OK/NG 下门限 |
| `max_limit` | `real` | `10000.0` | 判定 OK/NG 上门限 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 尺寸测量是否成功且公差结果为 OK（`true` / `false`） |
| `last_vision_score` | `real` | 测量换算得到的物理数值 |
| `last_vision_elapsed_ms` | `real` | 尺寸计算耗时（ms） |
| `measured_value_mm` | `real` | 实际换算物理毫米数值/角度度数 |
| `measurement_ok` | `boolean` | 公差范围判定结果（OK 为 `true` / NG 为 `false`） |
