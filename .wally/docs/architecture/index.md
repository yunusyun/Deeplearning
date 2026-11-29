---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict_func.py, data_process/create_xml.py, data_process/generate_label.py, data_process/pre_work/extract_key_frame.py, Tutorial/introduction_0122/input_data.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py, Tutorial/the_way_to_tensorflow/pachong.py]
symbols: [mnist_train_model, predictint, create_xml, generate_label, extract_key_frame, input_data, mnist_intro, AdditiveGaussianAutoencoder, InceptionV3, requests.get]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/mnist-cnn-engine.md, architecture/data-processing-pipeline.md, architecture/tensorflow-basic-scripts.md, architecture/model-visualization-lab.md, architecture/module-dep-matrix.md]
---

# 组件技术架构总表

四大组件覆盖全部业务源码目录（对账明细见 [模块依赖矩阵](module-dep-matrix.md) 与 [认知边界](../operations/boundary.md) 的 Tier 3 归档）。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| mnist-cnn-engine | Core Engine（训练/推理） | `mnist_learning/` | 训练主循环（`mnist_learning/mnist_train_model.py:94`）、`predictint`（`mnist_learning/mnist_predict_func.py:32`） | CNN 训练 20000 步、ckpt 持久化、单图预测、idx 手工解析 | 人工命令行 | TF 内置 MNIST 源、本地文件系统 | [mnist-cnn-engine.md](mnist-cnn-engine.md) |
| data-processing-pipeline | Data & Adapter + 交互 UI | `data_process/`（15 脚本） | `create_xml`（`data_process/create_xml.py:29`）、标注主循环（`data_process/generate_label.py:88`）、抽帧（`data_process/pre_work/extract_key_frame.py:26`） | 视频抽帧、挑图、VOC XML 标注、trainval 划分、毕设图表 | 人工命令行 | 本地文件系统、cv2/tkinter GUI | [data-processing-pipeline.md](data-processing-pipeline.md) |
| tensorflow-basic-scripts | UI-CLI 教学脚本 | `Tutorial/introduction_0122/`、`Tutorial/the_way_to_tensorflow/`（13 脚本） | `mnist_intro`（`Tutorial/introduction_0122/mnist_intro.py:11`）、`input_data`（`Tutorial/introduction_0122/input_data.py:36`）、爬虫（`Tutorial/the_way_to_tensorflow/pachong.py:4`） | TF 基础机制教学、softmax/深度 CNN 训练、Saver 演示、票房爬虫、PyQt 演示 | 人工命令行 | yann.lecun.com、cbooo.cn、TF 内置库 | [tensorflow-basic-scripts.md](tensorflow-basic-scripts.md) |
| model-visualization-lab | Core Engine（模型实验） | `Tutorial/AutoEncoder/`、`Tutorial/CNN-visible/` | `AdditiveGaussianAutoencoder`（`Tutorial/AutoEncoder/auto-encoder.py:21`）、InceptionV3 链（`Tutorial/CNN-visible/test.py:32`） | 去噪自编码器训练、InceptionV3 feature map/hypercolumn 可视化 | 人工命令行 | TF 内置 MNIST、Keras imagenet 权重 | [model-visualization-lab.md](model-visualization-lab.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `mnist_learning/mnist_data_read.py` | `read_images`（`:16`）、`read_labels`（`:37`） | 无（人工解释器调用） | 不解 gzip 的 idx 手工解析，产 PNG 与 labels.txt |
| `mnist_learning/mnist_predict_func.py` | `imageprepare`（`:104`） | `mnist_learning/mnist_predict.py:28`（导入但被旁路） | 28x28 归一化预处理（未挂载） |
| `Tutorial/introduction_0122/read_imgname.py` | `img2array`（`:6`） | 无 | `GetImage` 的 `.png` 过滤变体（死代码） |
| `Tutorial/introduction_0122/time.py` | 顶层打印 | 无 | time 模块用法演示 |
| `Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py` | 无（纯注释） | 无 | Saver 教学注释稿 |
| `Tutorial/the_way_to_tensorflow/pyqt.py` | `QtWidgets.QApplication`（`:5`） | 无 | PyQt5 空窗口演示 |
| `data_process/input_label.py` | `get_text`（`:7`） | 无（import 已注释） | tkinter 输入弹窗独立版 |
| `data_process/label_once_image.py` | `on_mouse`（`:44`） | 无 | 单图标注演示（无落盘） |
| `data_process/test-001.py` | `print(len(a))` | 无 | 空壳草稿 |
| `data_process/cut_video.py` | 顶层读帧属性 | 无 | 半成品（空 print） |
| `data_process/resize_image.py` | 顶层重命名循环（`:6-13`） | 无 | 名为 resize 实为重命名 |
| `data_process/bishe-shixian/table2_1.py` | `ReLU`（`:9`） | 无 | 毕设 ReLU 曲线图 |
| `data_process/bishe-shixian/tu2_7.py`、`tu2_13.py` | 顶层演示 | 无 | 毕设 bbox 绘制与通道交换演示 |
| `mxnet-gluon-learning/Readme.md`、`markdown/README.md`、`Tutorial/README.md`、`data_process/readme.md`、`mnist_learning/README.md` | — | — | 一句话 README，无技术内容 |

死代码判定依据与完整清单见 [雷区页第 3 节](../operations/pitfalls-and-adr.md)。
