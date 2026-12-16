# 图像比对与变动分析 (ImageComparison)

## 1. 功能概述
一站式工业级视觉相似度量化评分与画面差异变动检测算子。比对两张图片是否相同，计算相似度百分比得分，支持绑定 `valid_mask` ROI 掩码，并标出画面变动区域。

## 2. 核心特性
- **归一化相似度分值**：输出 0.0 ~ 1.0 的平滑连续相似度分值 `last_vision_score`，用于 UI 自动化渲染完成断言及视觉重合度判决。
- **三种比较算法模式 (`comparison_mode`)**：
  - `pixel_diff`：传统像素绝对差值与 RMSE 归一化评分；
  - `ssim`：结构相似度指数（Structural Similarity Index），抗亮度/均匀光照变动能力强；
  - `ncc`：归一化互相关（Normalized Cross-Correlation），衡量图像相对纹理模式的相关性。
- **自动继承 ROI/有效边界掩码 (`valid_mask`)**：自动继承 `HomographyWarp` 输出的透视重投影有效掩码，跳过黑边与无缝重叠外区域，避免边缘黑边对相似度计算产生干扰。
- **连通域去噪 (`min_defect_area`)**：对像素差分图执行连通域面积滤波，忽略小点噪声，仅统计和高亮大尺寸变动区域。
- **红色高亮差分存盘**：生成以半透明红色选框标出变动区域的差分对比图写入磁盘。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image_a` | `FilePicker` | `""` | 基准图像 A（路径或变量） |
| `image_b` | `FilePicker` | `""` | 待比对图像 B（路径或变量） |
| `valid_mask` | `FilePicker` | `""` | 可选 ROI 有效掩码（路径或变量，留空自动从上下文 `valid_mask` 继承） |
| `comparison_mode` | `string` | `"pixel_diff"` | 比对算法模式：`pixel_diff` (像素差分), `ssim` (结构相似度), `ncc` (归一化互相关) |
| `diff_threshold` | `number` | `15` | 单像素颜色差异判定阈值（0 ~ 255） |
| `min_defect_area` | `number` | `0` | 最小变动连通域像素数（0 表示禁用去噪） |
| `diff_output_path` | `string` | `""` | 可选红色高亮差异对比图保存路径 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 图像比对分析是否成功执行（`true` / `false`） |
| `last_vision_score` | `real` | 两图视觉相似度得分（0.0 ~ 1.0） |
| `last_vision_elapsed_ms` | `real` | 比对算法耗时（ms） |
| `diff_pixel_count` | `number` | 发生变动的像素数量（经过连通域去噪） |
| `diff_ratio` | `real` | 差异变动像素在有效 ROI 区域所占百分比 |
| `rmse` | `real` | 均方根差 RMSE 灰度差距 |
