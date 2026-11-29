---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, data_process/generate_label.py, data_process/create_xml.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/introduction_0122/input_data.py, Tutorial/introduction_0122/mnist_demo.py, Tutorial/the_way_to_tensorflow/pachong.py, mnist_learning/mnist_train_model.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py]
symbols: [from mnist_predict_func import, from create_xml import, from mnist_demo import, import input_data]
upstream: [architecture/index.md]
downstream: [overview/system-architecture.md, operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

全仓 36 个脚本仅有 **3 条真实 import 边 + 1 条被 contrib 遮蔽的边**，其余脚本完全孤岛化。本页给出全部依赖边、影响面与源码目录对账。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    MP["mnist_predict.py<br/>（入口）"]
    PF["mnist_predict_func.py<br/>（库）"]
    GL["generate_label.py<br/>（入口）"]
    CX["create_xml.py<br/>（库）"]
    MI["mnist_intro.py<br/>（入口）"]
    ID["input_data.py<br/>（库，未挂载）"]
    MD["mnist_demo.py<br/>（库）"]
    ISO["其余 27 个孤立脚本"]

    MP -->|"from mnist_predict_func import *"| PF
    GL -->|"from create_xml import ..."| CX
    MI -->|"import input_data（仅副作用）"| ID
    ID -->|"from mnist_demo import *"| MD
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质 | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `mnist_learning/mnist_predict.py` | `mnist_learning/mnist_predict_func.py` | 通配 import | `predictint`（实际使用）、`imageprepare`（导入未用） | `mnist_learning/mnist_predict.py:28` |
| `data_process/generate_label.py` | `data_process/create_xml.py` | 显式 import | `create_xml`、`get_image_size` | `data_process/generate_label.py:4` |
| `Tutorial/introduction_0122/input_data.py` | `Tutorial/introduction_0122/mnist_demo.py` | 通配 import | `GetImage`（仅注释引用，传递性死边） | `Tutorial/introduction_0122/input_data.py:20` |
| `Tutorial/introduction_0122/mnist_intro.py` | `Tutorial/introduction_0122/input_data.py` | 模块 import | 无符号级调用（`read_data_sets` 实际来自 contrib 通配导入） | `Tutorial/introduction_0122/mnist_intro.py:1-2`、`:11` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

| 被改模块 | 直接影响 | 间接影响 | 说明 |
|---|---|---|---|
| `mnist_learning/mnist_predict_func.py` | `mnist_predict.py` | 无 | 唯一调用方；`imageprepare` 当前无人用（改它零影响直到接通） |
| `data_process/create_xml.py` | `generate_label.py` | VOC 下游消费方（仓外） | XML 字段变更影响仓外训练框架（黑盒） |
| `Tutorial/introduction_0122/mnist_demo.py` | `input_data.py`（传递） | 无 | `GetImage` 实际无人用；改它只影响死边 |
| `Tutorial/introduction_0122/input_data.py` | `mnist_intro.py` 的 import 副作用 | 无 | 函数级无影响（被 contrib 遮蔽） |
| 其余 27 个孤立脚本 | 仅自身 | 无 | 改任何一个都是单文件爆炸半径 |

**环检测**：依赖图为 DAG，无环（4 条边均为入口→库方向）。

## 4. 源码目录覆盖对账（G2 零遗漏声明）

| 顶层/二级源码目录 | 归档位置 | 状态 |
|---|---|---|
| `mnist_learning/` | [mnist-cnn-engine.md](mnist-cnn-engine.md)（Tier 1） | 已映射 |
| `Tutorial/introduction_0122/` | [tensorflow-basic-scripts.md](tensorflow-basic-scripts.md) + [mnist-idx-and-ckpt.md](../business/domain-models/mnist-idx-and-ckpt.md) | 已映射 |
| `Tutorial/the_way_to_tensorflow/` | [tensorflow-basic-scripts.md](tensorflow-basic-scripts.md)（`pachong.py` 另见 [下游契约](../integrations/downstream/cbooo-cn.md)） | 已映射 |
| `Tutorial/AutoEncoder/` | [model-visualization-lab.md](model-visualization-lab.md) | 已映射 |
| `Tutorial/CNN-visible/` | [model-visualization-lab.md](model-visualization-lab.md) | 已映射 |
| `data_process/`（根 11 脚本） | [data-processing-pipeline.md](data-processing-pipeline.md) | 已映射 |
| `data_process/pre_work/` | [data-processing-pipeline.md](data-processing-pipeline.md) + [WF-02](../business/wf-detection-dataset-build.md) | 已映射 |
| `data_process/late_work/` | [data-processing-pipeline.md](data-processing-pipeline.md) + [WF-02](../business/wf-detection-dataset-build.md) | 已映射 |
| `data_process/bishe-shixian/` | [data-processing-pipeline.md](data-processing-pipeline.md) §2 + [架构总表 Tier 3](index.md) | 已映射 |
| `mxnet-gluon-learning/`、`markdown/` | [架构总表 Tier 3](index.md) + [认知边界](../operations/boundary.md) §3 | 已映射（一句话 README 占位） |
| 根级 README/AGENTS 等 | [认知边界](../operations/boundary.md) §3 | 已映射 |
| `.wally/`、`.agents/` 等 wally 工具链目录 | [认知边界](../operations/boundary.md) §3（非业务资产） | 已映射 |

未映射源码目录数：**0**。

## 5. 跨仓依赖矩阵（`repo_deps`）

单仓工作区（`workspaceMode: single-repo`），无跨仓依赖边；`repoDeps` 为空。外部系统依赖（yann.lecun.com、cbooo.cn、TF/Keras 库）属「外部下游」范畴，登记于 [integrations 总览](../integrations/index.md)，不属于 repo_deps。
