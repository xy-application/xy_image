# 图像自适应预处理通道 (ImagePreprocess)

## 1. 功能概述
单节点完成色彩区间过滤、灰度转换、平滑降噪、智能二值化与形态学开闭运算的链式预处理管道，大幅净化图像质量。

## 2. 核心流水线
1. **0. 色彩过滤空间**：可设置 HSV 或 RGB 三元组 `lower_bound` 与 `upper_bound` 色彩掩码过滤。
2. **1. 色彩转换**：`RGB2GRAY`、`BGR2GRAY` 或 `RGB2HSV` 灰度/空间转换。
3. **2. 滤波降噪**：高斯 (`Gaussian`)、中值 (`Median`) 或方框 (`Box`) 模糊滤波。
4. **3. 智能二值化**：`Otsu` 大津法、固定阈值 (`Fixed`) 或局部自适应阈值 (`Adaptive`)。
5. **4. 形态学操作**：开运算 (`Open`) 去除噪点、闭运算 (`Close`) 填补孔洞、膨胀 (`Dilate`) 或腐蚀 (`Erode`)。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `FilePicker` | `""` | 输入图像路径或变量 |
| `color_space` | `string` | `"None"` | 色彩空间：`None` / `HSV` / `RGB` |
| `lower_bound` | `string` | `"0, 120, 70"` | 色彩下界三元组 |
| `upper_bound` | `string` | `"10, 255, 255"` | 色彩上界三元组 |
| `cvt_color_code` | `string` | `"RGB2GRAY"` | 色彩转换：`RGB2GRAY` / `BGR2GRAY` / `RGB2HSV` / `None` |
| `blur_type` | `string` | `"None"` | 滤波降噪：`None` / `Gaussian` / `Median` / `Box` |
| `blur_radius` | `real` | `2.0` | 平滑滤波核半径 |
| `threshold_method` | `string` | `"None"` | 智能二值化：`None` / `Otsu` / `Fixed` / `Adaptive` |
| `threshold_val` | `number` | `128` | 固定阈值（0 ~ 255） |
| `morph_operation` | `string` | `"None"` | 形态学操作：`None` / `Open` / `Close` / `Dilate` / `Erode` |
| `morph_radius` | `number` | `1` | 形态学结构元素半径 |
| `output_path` | `string` | `""` | 可选处理结果导出离线存盘路径 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 图像预处理管道是否成功执行（`true` / `false`） |
| `last_vision_elapsed_ms` | `real` | 预处理管道耗时（ms） |
