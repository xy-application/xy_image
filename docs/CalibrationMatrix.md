# 相机标定矩阵 (CalibrationMatrix)

## 1. 功能概述
求解并生成包含相机物理比例尺（`mm/pixel`）与畸变系数的结构化标定矩阵（CalibrationMatrix），为下游尺寸公差测量（`MeasureDimension`）与解畸变（`UndistortImage`）提供绝对物理空间转换基准。

## 2. 核心设计原则
- **3 种原生参数模式**：
  - **直接值 (Value)**：直接输入物理比例尺，或由【相机标定向导】计算后自动填充/手动粘贴标定 JSON。
  - **表达式 (Expression)**：通过表达式动态计算标定比例尺。
  - **变量引用 (Reference)**：支持直接引用 Profile 全局配置变量（如 `$profile.camera_calib_json`），无需冗余的磁盘 I/O。
- **可视化向导集成**：顶部工具栏提供【相机标定向导】与【AI 标定助教】工具，方便现场交互式调参。
- **全局上下文透传**：运行后在上下文导出 `calibration_matrix_json` 与 `scale_mm_per_pixel`，供下游算子自动继承。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `scale_mm_per_pixel` | `real` | `1.0` | 基础物理比例尺（毫米/像素 mm/pixel） |
| `calibration_json` | `string` | `""` | 标定矩阵 JSON 字符串（标定向导填充、手动粘贴或引用 Profile 变量） |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 标定矩阵求解与绑定是否成功（`true` / `false`） |
| `last_vision_elapsed_ms` | `real` | 标定求解耗时（ms） |
| `calibration_matrix_json` | `string` | 生成的相机构造标定矩阵 JSON 字符串 |
| `scale_mm_per_pixel` | `real` | 物理换算比例尺（mm/pixel） |
