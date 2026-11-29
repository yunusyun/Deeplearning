---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, data_process/generate_label.py, data_process/create_xml.py, data_process/pre_work/extract_key_frame.py, data_process/late_work/generate_trainval.py, Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py]
symbols: [mnist_train_model, mnist_predict, generate_label, extract_key_frame, generate_trainval, pachong, mnist_intro]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/wf-mnist-train-predict.md, business/wf-detection-dataset-build.md, business/wf-boxoffice-analysis.md, business/domain-models/index.md]
---

# 业务能力与核心流程总清单

三大业务流程（WF-01/02/03）加一组实验教学能力。流程全景见 [业务架构](../overview/business-architecture.md)，术语对照见 [术语表](../overview/glossary.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（命令 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体 | 专页路径 |
|---|---|---|---|---|---|---|
| WF-01 | DOM-01 手写数字识别 | 训练—持久化—预测闭环 | `python mnist_train_model.py`（`mnist_learning/mnist_train_model.py:28`）→ `python mnist_predict.py`（`mnist_learning/mnist_predict.py:34`） | TF 内置 MNIST 下载 → CNN 训练 → Saver → restore → cv2 展示 | `models/deep_model.ckpt`（内存→落盘→加载） | [wf-mnist-train-predict.md](wf-mnist-train-predict.md) |
| WF-02 | DOM-02 检测数据集构建 | 视频到 VOC 数据集六步流水线 | 依次运行 `extract_key_frame.py`（`data_process/pre_work/extract_key_frame.py:26`）、`RenameFile.py`、`select_key_image.py`、`generate_label.py`（`data_process/generate_label.py:88`）、`isLack.py`、`generate_trainval.py` | VideoCapture → 文件系统 → cv2/tkinter 交互 → `create_xml` → random.sample | 视频帧→`%06d.jpg`→`xml/%06d.xml`→4 个清单 txt | [wf-detection-dataset-build.md](wf-detection-dataset-build.md) |
| WF-03 | DOM-03 公开数据采集分析 | 票房抓取—聚合—可视化 | `python pachong.py`（`Tutorial/the_way_to_tensorflow/pachong.py:4`） | requests → BeautifulSoup → pandas → matplotlib | `moviespider.csv`（HTML→CSV→图表） | [wf-boxoffice-analysis.md](wf-boxoffice-analysis.md) |
| 教学实验（无编号） | 模型实验教学 | softmax 回归、深度 CNN、自编码器、InceptionV3 可视化 | 各脚本直跑（`Tutorial/introduction_0122/mnist_intro.py:11`、`Tutorial/AutoEncoder/auto-encoder.py:109`、`Tutorial/CNN-visible/test.py:121`） | TF/Keras 内置资产 → stdout/matplotlib | 无持久化（自编码器与可视化不落盘） | [组件页](../architecture/tensorflow-basic-scripts.md)、[实验页](../architecture/model-visualization-lab.md) |

## 2. 业务域 ↔ 入口脚本 ↔ 下游 ↔ 配置键交叉速查

| 业务域 | 入口脚本（见 [api-reference](../contracts/api-reference.md) 总表） | 调用的外部下游 | 专属异常高危点（见 [error-codes](../contracts/error-codes.md)） | 核心硬编码配置（见 [configuration](../contracts/configuration.md)） |
|---|---|---|---|---|
| DOM-01 | `mnist_train_model.py`、`mnist_predict.py`、`mnist_data_read.py`、`mnist_intro.py`、`chapter_5` | TF 内置 MNIST 源（间接）、yann.lecun.com（本地拷贝未挂载） | ckpt NotFoundError、feed 维度 InvalidArgumentError | `mnist_data/`、`models/deep_model.ckpt`、`test_img/5331.png` |
| DOM-02 | `data_process/` 15 个脚本 | 无网络下游 | `os.listdir` FileNotFoundError、cv2 无 GUI 错误、ZeroDivisionError | `E:\deeplearning\...`、`E:/video`、`H:/workspace`、`xml/`、`selected/` |
| DOM-03 | `pachong.py` | www.cbooo.cn | IndexError（表格定位）、int() ValueError、type_mapping NaN | `http://www.cbooo.cn/year?year=2018`、`moviespider.csv`、SimHei |
| 教学实验 | `introduction.py`、`Demo.py`、`chapter_2/3/6`、`save_model.py`、`time.py`、`pyqt.py`、`auto-encoder.py`、`test.py` | TF/Keras 内置（MNIST、imagenet 权重） | contrib/examples 导入失败、`ANTIALIAS`/`imresize` 移除 | `MNIST_data/`、`image1.jpg`、`save_model/model.ckpt` |

## 3. 实体与流程关联图

| 实体（详见 [domain-models](domain-models/index.md)） | 生产流程 | 消费流程 |
|---|---|---|
| `deep_model.ckpt` | WF-01 训练段 | WF-01 预测段 |
| idx 数据（`.gz`） | WF-01/教学实验下载段 | WF-01 训练段、`mnist_data_read` 手工解析 |
| `xml/%06d.xml` + 4 个清单 txt | WF-02 标注段 | 仓外检测训练（黑盒） |
| `moviespider.csv` | WF-03 抓取段 | WF-03 聚合可视化段 |
