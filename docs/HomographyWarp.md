# 单应性透视重投影 (HomographyWarp)

## 1. 功能概述
基于 Hartley 归一化 DLT（Direct Linear Transformation）与 3x3 单应性矩阵（Homography），对副视角图像/切片进行亚像素级透视重采样与坐标透视配准，生成与主视角精确对齐的图像及有效重叠区域掩码（`valid_mask`）。

## 2. 核心特性与工业标准
- **Hartley 归一化 DLT 矩阵求解**：输入 4 点控制点时自动执行坐标平移与 $\sqrt{2}$ 尺度归一化，防止像素大坐标引发系数矩阵病态，采用 SVD 奇异值分解解算 8 自由度 Homography 矩阵。
- **自动继承双相机标定矩阵**：当 `homography_matrix` 为空时，自动检索上下文中的 `calibration_matrix` 变量并解析立体透视矩阵 $H_{stereo}$，实现零配置无缝联动。
- **亚像素重采样与 Rayon 并行**：基于逆向透视映射（IPM）与双线性插值（Bilinear Interpolation），结合多核 Rayon 行级并行，满足 100+ 切片/秒高吞吐流水线需求。
- **有效边界掩码 (`valid_mask`) 输出**：自动过滤透视变换超出边界产生的黑边 Padding，防止下游差分与比对算子将边界黑边误判为缺陷。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `FilePicker` | `""` | 待进行透视重校正的副视角图像路径或变量 |
| `homography_matrix` | `string` | `""` | 3x3 透视变换矩阵 JSON（如 `[[1,0,0],[0,1,0],[0,0,1]]`，留空自动从标定矩阵继承） |
| `points_src` | `string` | `""` | 源图像中的 4 个配准控制点 JSON（如 `[[10,10],[100,10],[100,100],[10,100]]`） |
| `points_dst` | `string` | `""` | 目标画布中的 4 个对应控制点 JSON |
| `target_width` | `number` | `0` | 重采样目标画布宽度（0 表示自动保持与原图一致） |
| `target_height` | `number` | `0` | 重采样目标画布高度（0 表示自动保持与原图一致） |
| `output_path` | `string` | `""` | 可选对齐图像存盘保存路径 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 透视重投影算法是否成功（`true` / `false`） |
| `last_vision_elapsed_ms` | `real` | 透视变换与双线性插值耗时（ms） |
| `last_warped_image` | `Image` | 透视重投影配准后的输出图像 |
| `valid_mask` | `Image` | 透视变换的有效区域布尔掩码（过滤黑边填充） |
| `homography_matrix` | `string` | 本次变换实际使用的 3x3 单应性矩阵 JSON |
