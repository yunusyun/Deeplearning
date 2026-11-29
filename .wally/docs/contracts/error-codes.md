---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/pachong.py, mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, data_process/generate_label.py, data_process/pre_work/extract_key_frame.py, data_process/demo3.py, Tutorial/CNN-visible/test.py]
symbols: [ValueError, TypeError, IndexError, AssertionError, extract_images, extract_labels]
upstream: [INDEX.md, contracts/api-reference.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md]
---

# 错误码、异常传播与降级标识字典

本仓无自定义错误码枚举与全局异常处理器：`raise`/`assert` 仅存在于 Google 官方拷贝模块，其余异常均为库原生异常沿调用栈原样上抛。全表如下，排障入口见 [Runbook](../operations/runbook-and-observability.md)。

## 1. 显式 raise / assert 全表（唯一来源：input_data.py 拷贝）

| 异常类型 | 精确触发条件 | 产出位置（`路径:行号`） | 消息模板 | 处置动作 |
|---|---|---|---|---|
| `ValueError` | idx 图像文件 magic ≠ 2051 | `Tutorial/introduction_0122/input_data.py:63-65` | `'Invalid magic number %d in MNIST image file: %s'` | 检查文件是否为未损坏的 idx3-ubyte（gzip） |
| `ValueError` | idx 标签文件 magic ≠ 2049 | `Tutorial/introduction_0122/input_data.py:89-92` | `'Invalid magic number %d in MNIST label file: %s'` | 同上（idx1-ubyte） |
| `TypeError` | `dataset` dtype 非 uint8/float32 | `Tutorial/introduction_0122/input_data.py:112-114` | `'Invalid image dtype %r, expected uint8 or float32'` | 传 `dtype=tf.uint8` 或 `tf.float32` |
| `AssertionError` | images 与 labels 行数不一致 | `Tutorial/introduction_0122/input_data.py:119-121` | `'images.shape: %s labels.shape: %s'` | 数据与标签文件须配对 |
| `AssertionError` | 图像深度非 1 | `Tutorial/introduction_0122/input_data.py:126` | — | MNIST 仅灰度 |
| `AssertionError` | `batch_size > num_examples`（epoch 边界） | `Tutorial/introduction_0122/input_data.py:177` | — | batch 不得超过数据集大小 |

注意：`mnist_learning/mnist_data_read.py:16-56` 的手工解析器**没有**上述任何校验，坏输入静默产出乱值。

## 2. 库原生异常传播表（无拦截点，直崩）

| 场景 | 抛出异常 | 触发代码（`路径:行号`） | 根因与修复 |
|---|---|---|---|
| 预测图不存在 | `FileNotFoundError` | `mnist_learning/mnist_predict.py:35`（`Image.open('test_img/5331.png')`） | 硬编码路径仓库无此文件；改路径或补图 |
| ckpt 缺失/损坏 | `NotFoundError` / `DataLossError`（TF） | `mnist_learning/mnist_predict_func.py:97`（`saver.restore`） | 先跑训练产出 `models/deep_model.ckpt` |
| 预测输入非 784 维 | `InvalidArgumentError`（TF） | `mnist_learning/mnist_predict_func.py:101`（feed `x:[imvalue]`） | 未走 `imageprepare`，非 28x28 图触发 |
| 图结构不一致 | `InvalidArgumentError`（TF restore） | `mnist_learning/mnist_predict_func.py:97` | 训练图与预测图 shape 漂移，删旧 ckpt 重训 |
| 票房页结构变化 | `IndexError: list index out of range` | `Tutorial/the_way_to_tensorflow/pachong.py:11`（`find_all(...)[0]`） | `table#tbContent` 不存在；核对页面结构 |
| 票房非数字 | `ValueError`（`int()`） | `Tutorial/the_way_to_tensorflow/pachong.py:36` | `td[2]` 文本变化；加清洗 |
| td 缺失 | `IndexError`（`find_all('td')[N]`） | `Tutorial/the_way_to_tensorflow/pachong.py:23-36` | 行结构不完整 |
| 类型映射缺键 | 不抛错，`map` 产 `NaN` | `Tutorial/the_way_to_tensorflow/pachong.py:55` | 静默丢数据（见 [WF-03](../business/wf-boxoffice-analysis.md)） |
| 视频文件不存在 | `cv2.error` | `data_process/pre_work/extract_key_frame.py:31`（`imwrite(None帧)`）、`data_process/demo3.py:58`（`cap.read()` 返回 False 后继续用 img） | 路径硬编码 `E:/video`、`C:\Users\yunxu\Desktop\jtl\1_2.avi` |
| FPS 读取为 0 | `ZeroDivisionError` | `data_process/demo3.py:62`（`int(1000/nFps)`） | 无效视频源 |
| 标注目录不存在 | `FileNotFoundError` | `data_process/generate_label.py:85`（`os.listdir(path_image)`） | 硬编码 `E:\deeplearning\...`；改 `:12` 常量 |
| 无 GUI 环境 | `cv2.error` | `data_process/generate_label.py:114`（`namedWindow`）、`data_process/pre_work/extract_key_frame.py:32`（`imshow`） | SSH/无显示环境需 `cv2.setUseOptimized` 不适用，应加 headless 分支 |
| 摄像头不可用 | `cv2.error` / 读帧失败 | `Tutorial/CNN-visible/test.py:16`（`VideoCapture(0)`，`test_opencv` 未挂载） | 无摄像头设备 |
| 层索引越界（可视化） | `ValueError`（Keras `get_layer`） | `Tutorial/CNN-visible/test.py:61-63` | `extract_features` 只校验 filters 数不校验 layer_id（`:65-67`） |
| Python 3 + 旧 API | `AttributeError`/`ImportError` | 全部 TF 脚本（如 `mnist_learning/mnist_train_model.py:21` 的 `tensorflow.examples`） | 代码面向 TF 1.x；TF 2.x 需 `tf.compat.v1` |
| Pillow 10+ | `AttributeError: ANTIALIAS` | `mnist_learning/mnist_predict_func.py:120`、`:129` | 换 `Image.LANCZOS` |
| Windows 保留路径 | `FileNotFoundError`/`OSError` | `mnist_learning/mnist_data_read.py:34`（`'test_img\\'`） | 类 Unix 系统需改分隔符 |

## 3. 下游错误 → 本仓行为矩阵（Downstream Error Translation）

| 下游系统 | 下游错误形态 | 本仓拦截位置 | 翻译/降级行为 |
|---|---|---|---|
| yann.lecun.com | 连接失败/超时/404 | 无拦截（`Tutorial/introduction_0122/input_data.py:44`） | `urllib.error.URLError/HTTPError` 原样上抛，进程中止 |
| www.cbooo.cn | 连接失败/超时/5xx | 无拦截（`Tutorial/the_way_to_tensorflow/pachong.py:6`） | `requests` 异常原样上抛，进程中止 |
| TF 内置下载器 | 库内行为 | 不可见（外部黑盒，见 [认知边界](../operations/boundary.md)） | 库内部处理，本仓无代码 |

## 4. 降级/半成品标识（本仓特有的「静默退化」清单）

| 标识场景 | 位置（`路径:行号`） | 触发条件 | 静默后果 |
|---|---|---|---|
| 空标注跳过 | `data_process/generate_label.py:129` | `len(text_class) == 0` 时按 `6` | 该图无 XML，下游 trainval 清单缺项 |
| 类型映射 NaN | `Tutorial/the_way_to_tensorflow/pachong.py:55` | `type_mapping` 缺键 | 聚合与图表静默丢类型 |
| 断号漏报 | `data_process/late_work/isLack.py:9-12` | 连续缺号 | 每循环仅推进 1，缺口列表不完整 |
| 半成品空打印 | `data_process/cut_video.py:8` | 正常路径 | 读了帧高宽 `h`/`s` 后 `print()` 输出空行 |
| 死循环退出兜底 | `data_process/generate_label.py:88` | `item == total_image` | 目录遍历完自然退出（唯一正常终止态） |
