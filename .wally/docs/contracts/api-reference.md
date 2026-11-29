---
kind: api-contract
scope: api-reference
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, mnist_learning/mnist_data_read.py, Tutorial/introduction_0122/introduction.py, Tutorial/introduction_0122/Demo.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/introduction_0122/mnist_demo.py, Tutorial/introduction_0122/read_imgname.py, Tutorial/introduction_0122/input_data.py, Tutorial/introduction_0122/save_model.py, Tutorial/introduction_0122/time.py, Tutorial/the_way_to_tensorflow/chapter_2_basicRule.py, Tutorial/the_way_to_tensorflow/chapter_3_download.py, Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py, Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py, Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/the_way_to_tensorflow/pyqt.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py, data_process/create_xml.py, data_process/generate_label.py, data_process/label_once_image.py, data_process/input_label.py, data_process/demo3.py, data_process/cut_video.py, data_process/resize_image.py, data_process/test-001.py, data_process/pre_work/extract_key_frame.py, data_process/pre_work/select_key_image.py, data_process/pre_work/RenameFile.py, data_process/late_work/generate_trainval.py, data_process/late_work/isLack.py, data_process/bishe-shixian/table2_1.py, data_process/bishe-shixian/tu2_7.py, data_process/bishe-shixian/tu2_13.py]
symbols: [predictint, read_data_sets, create_xml, GetImage, maybe_download, requests.get, main-level scripts]
upstream: [INDEX.md]
downstream: [contracts/error-codes.md, contracts/configuration.md, overview/callchain-panorama.md]
---

# 入向接口契约全集（脚本入口参考）

**诚实声明**：本仓无 HTTP/RPC/MCP/CLI 框架入口（无 `argparse`/`click`/路由注册代码）。入向接口 = 36 个业务 Python 脚本/模块（29 个顶层直跑 + 7 个纯库或需人工调用），主要触发方式为 `python <脚本路径>`（在脚本所在目录作为 cwd 运行，原因见 [配置手册](configuration.md)）。下表为 100% 全量清单，无省略。

## 1. 公共协议与运行约定

| 维度 | 精确实现规则 | 证据 |
|---|---|---|
| 鉴权 | 无任何鉴权机制 | 全仓无 auth 代码 |
| 参数传入 | 无命令行参数解析；全部输入为脚本内硬编码常量（路径/URL/超参） | 如 `mnist_learning/mnist_predict.py:34`、`Tutorial/the_way_to_tensorflow/pachong.py:4` |
| cwd 依赖 | 数据目录与产物全部相对 cwd（`mnist_data/`、`models/`、`xml/`、`selected/`、`save_model/`、`MNIST_data/`） | `mnist_learning/mnist_train_model.py:28`、`:104` 等 |
| 交互协议 | OpenCV 按键（`q/Esc/1/2/4/6`）与 tkinter 弹窗阻塞式交互 | `data_process/generate_label.py:124-139` |
| 运行时栈 | TensorFlow 1.x（`tf.placeholder`/`tf.Session`/`tf.contrib`）、Keras 1.x、OpenCV、PIL、PyQt5、tkinter | `mnist_learning/mnist_train_model.py:21-30`、`Tutorial/CNN-visible/test.py:2-12` |

## 2. 全量入向脚本路由总表（Master Inventory · 36 项）

| # | 分组 | 精确路径 | 入口形态 | 交互模式 | 主要产物 / 副作用 | 关键锚点 |
|---|---|---|---|---|---|---|
| 1 | MNIST 引擎 | `mnist_learning/mnist_train_model.py` | 顶层直跑 | 批处理 | `models/deep_model.ckpt` + 准确率日志 | `mnist_learning/mnist_train_model.py:28-108` |
| 2 | MNIST 引擎 | `mnist_learning/mnist_predict.py` | 顶层直跑 | cv2 窗口 | 预测数字叠加显示 | `mnist_learning/mnist_predict.py:34-50` |
| 3 | MNIST 引擎 | `mnist_learning/mnist_predict_func.py` | **纯库**（`predictint`/`imageprepare` 被导入） | 无 | 无（被 #2 导入） | `mnist_learning/mnist_predict_func.py:32` |
| 4 | MNIST 引擎 | `mnist_learning/mnist_data_read.py` | 库+人工调用（顶层无调用） | 无 | `test_img\N.png`、`labels.txt` | `mnist_learning/mnist_data_read.py:16-56` |
| 5 | 教学基础 | `Tutorial/introduction_0122/introduction.py` | 顶层直跑 | 控制台 | 打印 w/b 收敛过程 | `Tutorial/introduction_0122/introduction.py:23-25` |
| 6 | 教学基础 | `Tutorial/introduction_0122/Demo.py` | 顶层直跑 | 控制台 | 打印 feed 结果 `[56.0]` | `Tutorial/introduction_0122/Demo.py:82-88` |
| 7 | 教学基础 | `Tutorial/introduction_0122/mnist_intro.py` | 顶层直跑 | 控制台 | softmax 训练准确率 + b 值 | `Tutorial/introduction_0122/mnist_intro.py:36-46` |
| 8 | 教学基础 | `Tutorial/introduction_0122/mnist_demo.py` | 纯库（`GetImage`） | 无 | 无 | `Tutorial/introduction_0122/mnist_demo.py:7` |
| 9 | 教学基础 | `Tutorial/introduction_0122/read_imgname.py` | 纯库（`img2array`，无调用方） | 无 | 无 | `Tutorial/introduction_0122/read_imgname.py:6` |
| 10 | 教学基础 | `Tutorial/introduction_0122/input_data.py` | 纯库（下载/解析；实际调用方为 contrib 版替代，见雷区页） | 无 | 触发时 `mnist_data/` | `Tutorial/introduction_0122/input_data.py:36` |
| 11 | 教学基础 | `Tutorial/introduction_0122/save_model.py` | 顶层直跑 | 控制台 | `save_model/model.ckpt` | `Tutorial/introduction_0122/save_model.py:8-12` |
| 12 | 教学基础 | `Tutorial/introduction_0122/time.py` | 顶层直跑 | 控制台 | 打印两种时间格式 | `Tutorial/introduction_0122/time.py:12-18` |
| 13 | 教学基础 | `Tutorial/the_way_to_tensorflow/chapter_2_basicRule.py` | 顶层直跑 | 控制台 | Estimator 评估输出 | `Tutorial/the_way_to_tensorflow/chapter_2_basicRule.py:117-128` |
| 14 | 教学基础 | `Tutorial/the_way_to_tensorflow/chapter_3_download.py` | 顶层直跑 | 控制台 | `mnist_data/` + 六个 shape 打印 | `Tutorial/the_way_to_tensorflow/chapter_3_download.py:3-10` |
| 15 | 教学基础 | `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py` | 顶层直跑 | 控制台 | 训练日志（含缩进缺陷） | `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:104-112` |
| 16 | 教学基础 | `Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py` | 顶层直跑（实质纯注释） | 无 | 无 | `Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py:8` |
| 17 | 教学基础 | `Tutorial/the_way_to_tensorflow/pyqt.py` | 顶层直跑 | PyQt 窗口 | 空窗口 | `Tutorial/the_way_to_tensorflow/pyqt.py:5-7` |
| 18 | 教学基础 | `Tutorial/the_way_to_tensorflow/pachong.py` | 顶层直跑 | matplotlib 弹窗 | `moviespider.csv` 覆盖写 + 柱状/饼图 | `Tutorial/the_way_to_tensorflow/pachong.py:4-73` |
| 19 | 模型实验 | `Tutorial/AutoEncoder/auto-encoder.py` | 顶层直跑（`__main__`） | matplotlib 弹窗 | 重构图 + Total cost | `Tutorial/AutoEncoder/auto-encoder.py:109-148` |
| 20 | 模型实验 | `Tutorial/CNN-visible/test.py` | 顶层直跑 | matplotlib 弹窗 | `sample.jpg` + 预测/特征图 | `Tutorial/CNN-visible/test.py:121-126` |
| 21 | 数据流水线 | `data_process/create_xml.py` | 纯库（`create_xml` 被导入） | 无 | 无 | `data_process/create_xml.py:29` |
| 22 | 数据流水线 | `data_process/generate_label.py` | 顶层直跑 | cv2+tkinter | `xml/*.xml` | `data_process/generate_label.py:88-143` |
| 23 | 数据流水线 | `data_process/label_once_image.py` | 顶层直跑 | cv2+tkinter | 无落盘 | `data_process/label_once_image.py:80-88` |
| 24 | 数据流水线 | `data_process/input_label.py` | 纯库（`get_text`，无调用方） | 无 | 无 | `data_process/input_label.py:7` |
| 25 | 数据流水线 | `data_process/demo3.py` | 顶层直跑 | cv2 窗口 | 车辆标注动画回放 | `data_process/demo3.py:137-169` |
| 26 | 数据流水线 | `data_process/cut_video.py` | 顶层直跑 | 控制台 | 空 `print()`（半成品） | `data_process/cut_video.py:5-8` |
| 27 | 数据流水线 | `data_process/resize_image.py` | 顶层直跑 | 控制台 | 批量重命名（名不副实） | `data_process/resize_image.py:6-13` |
| 28 | 数据流水线 | `data_process/test-001.py` | 顶层直跑 | 控制台 | `print(len([]))`（空壳） | `data_process/test-001.py:11-12` |
| 29 | 数据流水线 | `data_process/pre_work/extract_key_frame.py` | 顶层直跑 | cv2 预览 | `image/%06d.jpg` | `data_process/pre_work/extract_key_frame.py:26-40` |
| 30 | 数据流水线 | `data_process/pre_work/select_key_image.py` | 顶层直跑 | cv2 按键 | `selected/` 目录 | `data_process/pre_work/select_key_image.py:56-101` |
| 31 | 数据流水线 | `data_process/pre_work/RenameFile.py` | 顶层直跑 | 控制台 | `%06d.jpg` 重命名 | `data_process/pre_work/RenameFile.py:6-13` |
| 32 | 数据流水线 | `data_process/late_work/generate_trainval.py` | 顶层直跑 | 控制台 | 4 个 ImageSets txt | `data_process/late_work/generate_trainval.py:19-42` |
| 33 | 数据流水线 | `data_process/late_work/isLack.py` | 顶层直跑 | 控制台 | 断号打印 | `data_process/late_work/isLack.py:5-13` |
| 34 | 数据流水线 | `data_process/bishe-shixian/table2_1.py` | 顶层直跑 | matplotlib | ReLU 曲线 | `data_process/bishe-shixian/table2_1.py:9-24` |
| 35 | 数据流水线 | `data_process/bishe-shixian/tu2_7.py` | 顶层直跑 | cv2 窗口 | bbox 叠加显示（不落盘） | `data_process/bishe-shixian/tu2_7.py:4-8` |
| 36 | 数据流水线 | `data_process/bishe-shixian/tu2_13.py` | 顶层直跑 | cv2 窗口 | 通道交换显示（不落盘） | `data_process/bishe-shixian/tu2_13.py:3-9` |

## 3. 高频入口的输入/输出契约（重点脚本 Schema）

### `python mnist_train_model.py` — CNN 训练（无入参）

| 输入项 | 来源 | 默认值 | 输出 | 说明 |
|---|---|---|---|---|
| 数据 | `read_data_sets('mnist_data/')` 自动下载 | — | `models/deep_model.ckpt` 三件套 + stdout 步进准确率与最终 `Test accuracy` | cwd 必须 `mnist_learning/` |
| 超参 | 脚本常量 | 步数 20000 / batch 50 / lr 1e-4 / dropout 0.5 | — | 修改需改源码 |

### `python mnist_predict.py` — 单图预测（无入参）

| 输入项 | 来源 | 默认值 | 输出 | 说明 |
|---|---|---|---|---|
| 图像 | 硬编码 `'test_img/5331.png'` | — | stdout `The number is: N` + cv2 窗口 | 该文件仓库不存在，需自备；预处理缺陷见 [引擎页](../architecture/mnist-cnn-engine.md) |
| 模型 | `models/deep_model.ckpt` | — | — | 必须先跑训练 |

### `python generate_label.py` — 交互标注（无入参）

| 输入项 | 来源 | 默认值 | 输出 | 说明 |
|---|---|---|---|---|
| 图像目录 | 硬编码 `E:\deeplearning\Image\pascal\JPEGImages\JPEGImages` | — | `xml/<主键>.xml` | Windows 盘符路径，跨平台需改 `data_process/generate_label.py:12` |
| 按键协议 | cv2 `waitKey` | — | `6` 下一张（有标注则落盘）/ `4` 上一张 / `q`/`Esc` 退出 | `data_process/generate_label.py:124-139` |

### `python pachong.py` — 票房抓取（无入参）

| 输入项 | 来源 | 默认值 | 输出 | 说明 |
|---|---|---|---|---|
| URL | 硬编码 2018 年页面 | — | `moviespider.csv` + 两张图 | 契约见 [cbooo.cn 页](../integrations/downstream/cbooo-cn.md) |

其余 32 个脚本入参与产物已在总表逐行列出，无任何省略项；错误行为统一见 [错误码字典](error-codes.md)。

## 4. 入口变更共变清单（Co-Change Playbook）

| 变更意图 | 联动修改点 | 说明 |
|---|---|---|
| 新增脚本 | 放入对应业务域目录（DOM-01→`mnist_learning/`、DOM-02→`data_process/`、教学→`Tutorial/`）；本页总表 + [架构总表 Tier 3](../architecture/index.md) 同步登记 | 保持平铺脚本语义（ADR-01，见 [雷区页](../operations/pitfalls-and-adr.md)） |
| 脚本改名为库 | 从本页总表移入「纯库」行；确认调用方 import 路径 | 仓内仅 3 条 import 边，新增边需登记 [模块依赖矩阵](../architecture/module-dep-matrix.md) |
| 修改入口输入约定（如接受 CLI 参数） | 引入 `argparse` 后需回填本页 Schema 表与 [配置手册](configuration.md) 的硬编码表 | 当前零 CLI 参数是全仓契约，改动波及全部排障文档 |
| 删除死脚本 | 先核对 [雷区页第 3 节](../operations/pitfalls-and-adr.md) 的未挂载清单确认无隐性调用方 | 再从本页与 Tier 3 表移除 |
