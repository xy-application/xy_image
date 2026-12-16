# 🖼️ 官方计算机视觉与图像处理套件 (Computer Vision & Image Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.56.0-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Image-teal.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

工业级轻量高性能机器视觉与图像算子套件。专为自动化测试、RPA 界面定位、智能打靶、工业缺陷质检与复杂视觉预处理设计，提供纳秒/微秒级响应的像素拾色、抗 DPI 缩放 NCC 模板匹配、基准姿态跟随 (Fixture Alignment)、自适应链式图像预处理管道、几何边缘与轮廓提取、几何形状识别、条码/二维码解码、免 OCR 表格网格结构提取以及形态学连通域分析能力。

---

## 📖 简介 (Overview)

`xy_image` 采用高效自研图形计算流水线，兼备极高执行效率与内存安全性：
- **精准屏幕定位与姿态跟随**：内置基于 NCC（归一化互相关）的多尺度粗精模板匹配（`MatchTemplate`），支持可选 `fixture_origin` 基准坐标跟随，自动根据上游定位节点实时调整搜索 ROI。
- **统一色彩感知与找色**：区域找色与色彩感知（`FindColor`），无缝整合首点找色、色块质心、多点相对拓扑比色（带偏色容差）以及单点像素吸色校验。
- **自适应预处理通道**：单节点链式图像预处理管道（`ImagePreprocess`），整合 HSV/RGB 色彩区间过滤、灰度空间转换、平滑降噪（高斯/中值/方框）、智能二值化（Otsu/Fixed/Adaptive）与形态学去噪/填孔开闭运算，带直方图调参向导。
- **高精边缘与几何分析**：整合 Canny 双阈值、0.05px 亚像素插值与轮廓追踪提取（`DetectEdge`）、霍夫空间与拓扑分类找圆/找线/找多边形（`FindShape`）以及连通域/斑点缺陷统计（`BlobAnalysis`）。
- **几何变换与图像处理**：单节点完成 ROI 姿态跟随裁剪、尺寸按比例/像素缩放、正交旋转与镜像翻转（`TransformImage`）。
- **工业计量与比对场景**：条码/二维码工业读取（`BarcodeRecognition`）、免 OCR 表格横纵网格切分（`TableGridDetect`）、点线距离与角度公差检验（`MeasureDimension`）、视觉差分相似度比对（`ImageComparison`）以及相机标定与解畸变（`CalibrationMatrix` / `UndistortImage`）。

---

## ✨ 核心特性 (Features)

- **高性能工业级自研核心**：纯 Rust 编写，零复杂环境依赖，开箱即用，高并发低开销。
- **基准坐标姿态跟随 (Fixture Alignment)**：找色、找图、裁剪、预处理、边缘提取等全系算子支持 `fixture_origin` 参数，实现动态偏移目标的精确跟踪。
- **超时轮询与优雅退出 (Polling Retry & Graceful Exit)**：找图找色在未找到目标时记录警告，设置 `last_vision_status = false` 并优雅返回，不强行引发流程崩溃。
- **标准化 Output Context 变量**：自动填充 `last_vision_status`, `last_vision_point`, `last_vision_points`, `last_vision_rect`, `last_vision_rects`, `last_vision_score`, `last_vision_count`, `last_vision_elapsed_ms`。
- **全插件显式节点引用**：彻底废弃全局魔术变量，所有算子支持 `image = "节点名称"` 与 `rects = "节点名称.last_vision_rects"` 显式链式引用。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- |
| `BarcodeRecognition` | 增强型条码二维码识别 | 基于 rxing 工业级解码引擎，解决小面积、倾斜形变与模糊场景下的条码与二维码读取 | `string` |
| `BlobAnalysis` | 连通域与斑点分析 | 分析图片中的独立图形块，计算大小、位置、包围框和数量，支持姿态跟随与缺陷统计 | `Point` |
| `CalibrationMatrix` | 相机标定矩阵 | 求解并生成包含相机物理比例尺（mm/pixel）与畸变系数的结构化标定矩阵 | `real` |
| `DetectEdge` | 高精边缘检测与轮廓提取 | 单节点支持 Canny 滞后门限、0.05px 亚像素导数插值与几何轮廓追踪与过滤提取通道 | `Image` |
| `FindColor` | 区域找色与色彩感知 | 区域搜索目标色值，支持首点、质心、多点拓扑找色与像素吸色校验，带超时轮询 | `Point` |
| `FindShape` | 几何形状识别与定位 | 基于霍夫空间与拓扑几何分类，精准识别图片中的圆形、直线、矩形及多边形 | `Point` |
| `ImageComparison` | 图像比对与变动分析 | 比对两张图片视觉相似度 (0.0~1.0)，计算变动比例并高亮标记差异区域 | `real` |
| `ImagePreprocess` | 图像自适应预处理通道 | 单节点完成色彩区间过滤、灰度转换、平滑降噪、智能二值化与形态学开闭运算 | `Image` |
| `MatchTemplate` | 模板匹配定位 | 基于 NCC 归一化互相关搜索目标图，支持 Alpha 掩码、姿态跟随与多尺度 DPI 适应 | `Point` |
| `MeasureDimension` | 尺寸与公差测量 | 精确测量点线距离/角度/圆度，换算真实毫米值并输出 OK/NG 工业公差判定 | `real` |
| `TableGridDetect` | 表格网格检测与提取 | 提取横纵线并分割单元格，免 OCR 输出表格行列坐标矩阵与尺寸 | `TableGridResult` |
| `TransformImage` | 图像几何变换通道 | 单节点完成 ROI 姿态跟随裁剪、尺寸比例缩放、顺时针正交旋转及镜像翻转 | `Image` |
| `UndistortImage` | 图像解畸变 | 根据相机内参矩阵与畸变系数消除镜头畸变重采样矫正 | `Image` |

---

## 📚 详细参数说明与参考 (Detailed Reference)

### 1. 目标定位与屏幕找图找色 (Screen Automation & Matching)

#### `MatchTemplate` - 模板匹配定位
在源画面中利用 NCC 算法定位模板图坐标。

- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- |
  | `target` | 模板小图路径或变量 | `string` | `""` | 待查找的目标特征小图 |
  | `source` | 源大图路径或变量 | `string` | `""` | 被检索的源大图或全屏截图 |
  | `precision` | 匹配精度阈值 (0.0~1.0) | `real` | `0.8` | 归一化互相关置信度门限 |
  | `search_region` | 搜索区域 ROI | `string` | `""` | 格式为 `x, y, w, h`，限制在局部区域内检索 |
  | `fixture_origin` | 基准姿态参考点 | `string` | `""` | 可选基准点引用或 `x,y` |
  | `multi_scale` | 多尺度搜索 (抗DPI) | `boolean` | `false` | 是否启用多尺度粗精匹配以自适应 DPI 缩放 |
  | `max_count` | 最大匹配数量 | `number` | `1` | 允许返回的最大匹配目标数 (1 为单目标) |
  | `timeout_ms` | 超时时间 (ms) | `number` | `0` | 最长查找超时毫秒数 |
  | `interval_ms` | 轮询间隔 (ms) | `number` | `100` | 超时重试检索间隔 |
- **输出类型：** `Point`（中心坐标点）
- **标准上下文变量：** `last_vision_status`, `last_vision_point`, `last_vision_points`, `last_vision_rect`, `last_vision_rects`, `last_vision_score`, `last_vision_count`, `last_vision_elapsed_ms`

#### `FindColor` - 区域找色与色彩感知
整合单点找色、质心找色、多点相对拓扑找色与像素吸色校验。

- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- |
  | `image` | 源图像路径或变量 | `string` | `""` | 输入图像 |
  | `color` | 目标颜色 | `string` | `#FF0000` | 目标 HEX 或 RGB 颜色 |
  | `tolerance` | 偏色容差 (0~255) | `number` | `10` | 偏色范围 |
  | `search_region` | 搜索区域 ROI / 坐标 | `string` | `""` | 局部区域 `x, y, w, h` 或像素坐标 |
  | `find_mode` | 定位模式 | `string` | `First` | `First`: 首点 \| `Centroid`: 质心 \| `MultiPoint`: 多点拓扑 \| `PixelCheck`: 吸色校验 |
  | `offset_points` | 相对偏移点列表 | `string` | `""` | `MultiPoint` 模式下的相对偏移点 `dx,dy,#Color\|...` 或 JSON 数组 |
  | `expected_color` | 期望校验颜色 | `string` | `""` | `PixelCheck` 模式下期望对比的颜色 |
  | `timeout_ms` | 超时时间 (ms) | `number` | `0` | 最长查找超时毫秒数 |
  | `interval_ms` | 轮询间隔 (ms) | `number` | `100` | 超时重试检索间隔 |
- **输出类型：** `Point`

---

## 🔗 工作流最佳实践 (Workflow Examples)

### 场景 1：姿态跟随 + 区域裁剪 + 预处理
1. **`找图节点`** (`MatchTemplate`) ➜ 定位主目标中心坐标。
2. **`几何变换节点`** (`TransformImage`) ➜ 设置 `image = "全屏截图"`, `fixture_origin = "找图节点.last_vision_point"`, `crop_rect = "-20, -20, 100, 100"`，相对主目标裁剪 ROI 区域。
3. **`预处理节点`** (`ImagePreprocess`) ➜ 设置 `image = "几何变换节点"`, `threshold_method = "Otsu"`, `morph_operation = "Open"`，生成洁净二值图像。

### 场景 2：边缘检测 + 公差测量
1. **`边缘检测节点`** (`DetectEdge`) ➜ 输入 `image = "相机捕获"`, `edge_method = "Subpixel"`，提取 0.05 像素精度亚像素边缘。
2. **`尺寸测量节点`** (`MeasureDimension`) ➜ 设置 `measure_type = "Distance"`, `feature1 = "边缘检测节点.last_vision_points"`, `scale_mm_per_pixel = 0.05`，进行工业 OK/NG 公差判定。
