# 增强型条码二维码识别 (BarcodeRecognition)

## 1. 功能概述
基于工业级 `rxing` 图像解码引擎，识别图片或屏幕指定区域中的一维条形码及二维矩阵码（QR Code、Data Matrix 等），并回传解析文本、条码格式与精确定位坐标。

## 2. 核心特性
- **高抗干扰解码**：完美应对小面积、倾斜形变、低对比度与轻度模糊场景。
- **全格式自动识别**：支持 `auto` 智能格式推断，或显式指定 `qr_code`、`code_128`、`ean_13`、`data_matrix`。
- **超分定位增强**：可选开启 `high_precision` 高精度多角度定位解析，显著提升工业微小二维码读码率。
- **超时轮询与检索**：支持设置 `timeout_ms` 与 `interval_ms` 进行动态轮询重试。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `FilePicker` | `""` | 包含条形码/二维码的图片路径，留空默认截取当前主屏幕 |
| `barcode_format` | `string` | `"auto"` | 目标条码格式：`auto`, `qr_code`, `code_128`, `ean_13`, `data_matrix` |
| `high_precision` | `boolean` | `true` | 是否开启高精度条码定位与超分解析增强 |
| `timeout_ms` | `number` | `0` | 最长允许查找超时毫秒数（0 为不等待，检索一次后退出） |
| `interval_ms` | `number` | `100` | 超时重试匹配间隔毫秒数 |

## 4. 输出变量

| 变量名称 | 数据类型 | 说明 |
| :--- | :--- | :--- |
| `last_vision_status` | `boolean` | 条码/二维码识别是否成功（`true` / `false`） |
| `last_vision_elapsed_ms` | `real` | 解码算法执行耗时（ms） |
| `last_vision_point` | `Point` | 识别条码的中心点坐标 |
| `last_vision_rect` | `Rect` | 识别条码的外接矩形框 |
| `barcode_text` | `string` | 解码得到的条码文本内容 |
| `barcode_format` | `string` | 识别到的条码格式类型 |
