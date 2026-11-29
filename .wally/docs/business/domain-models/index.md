---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [data_process/create_xml.py, data_process/xml/000001.xml, mnist_learning/mnist_train_model.py, mnist_learning/mnist_data_read.py, Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/moviespider.csv, Tutorial/the_way_to_tensorflow/pachong.py]
symbols: [create_xml, read_images, read_labels, extract_images, to_csv, saver.save]
upstream: [business/index.md]
downstream: [business/domain-models/voc-xml-annotation.md, business/domain-models/mnist-idx-and-ckpt.md]
---

# 核心领域与数据模型总览

本仓无数据库，全部持久化实体是磁盘文件格式。核心实体两类：目标检测标注文件（VOC XML）与 MNIST 数据/模型文件（idx + ckpt）；另有一个 CSV 数据快照实体。索引与路由见 [业务总表](../index.md)。

## 1. 实体与存储关系总表

| 实体 | 格式 / 存储载体 | 权威写入方（`路径:行号`） | 读取消费方 | 详情页 |
|---|---|---|---|---|
| VOC XML 标注 | XML 文本 `xml/<六位序号>.xml` | `create_xml`（`data_process/create_xml.py:29-72`，由 `data_process/generate_label.py:130` 调用） | 目标检测训练框架（仓外）；`generate_trainval.py` 仅按文件名切分 | [voc-xml-annotation.md](voc-xml-annotation.md) |
| MNIST idx 数据 | gzip 大端二进制（magic 2051/2049） | 外部下载（`Tutorial/introduction_0122/input_data.py:36-49`）；`mnist_data/` 目录 | `extract_images`/`extract_labels`（`Tutorial/introduction_0122/input_data.py:57-98`）、`read_images`/`read_labels`（`mnist_learning/mnist_data_read.py:16-56`） | [mnist-idx-and-ckpt.md](mnist-idx-and-ckpt.md) |
| TF checkpoint 模型 | `.ckpt` 三件套（`.index`/`.meta`/data） | `saver.save`（`mnist_learning/mnist_train_model.py:104`、`Tutorial/introduction_0122/save_model.py:12`） | `saver.restore`（`mnist_learning/mnist_predict_func.py:97`） | [mnist-idx-and-ckpt.md](mnist-idx-and-ckpt.md) |
| 票房快照 | CSV `moviespider.csv`（5 列） | `to_csv`（`Tutorial/the_way_to_tensorflow/pachong.py:48`） | pandas 聚合/绘图（`:50-73`，仓内） | 字段表见 [WF-03](../wf-boxoffice-analysis.md) 与 [下游契约](../../integrations/downstream/cbooo-cn.md) |
| 图像帧/样例图 | jpg/png（`%06d.jpg` 序号或 `<数字>_<序号>.png`） | `extract_key_frame`（`data_process/pre_work/extract_key_frame.py:31`）、`read_images`（`mnist_learning/mnist_data_read.py:34`） | 标注/挑图/训练流程 | 命名惯例见 [术语表](../../overview/glossary.md) |

## 2. 实体间业务关系

- **XML ↔ jpg**：一对一按文件名配对（`os.path.splitext(image)[0] + '.xml'`，`data_process/generate_label.py:110`）；`trainval.txt` 等四个清单引用的正是这一共同主键（`data_process/late_work/generate_trainval.py:34`）。
- **idx → 数组 → ckpt**：idx 数据经 `dataset` 类归一化为 `[0,1]` float32（`Tutorial/introduction_0122/input_data.py:129-132`）喂给训练循环，最终权重凝固进 ckpt；预测侧只依赖 ckpt 不再读 idx。
- **CSV 自包含**：`moviespider.csv` 是下游 HTML 的落地快照，仓内无其他实体引用它。

## 3. 字段增删改通用注意事项

- 改 XML 字段结构：唯一写入方是 `create_xml`，唯一结构约束在 [VOC XML 实体页](voc-xml-annotation.md) 的字段字典；下游 VOC 解析器（仓外）兼容性未知，属外部黑盒。
- 改 idx/ckpt：均由 TensorFlow 库格式定义，本仓仅消费不定义格式（详见 [认知边界](../../operations/boundary.md)）。
