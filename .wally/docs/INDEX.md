# Deeplearning · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游结构字典与「共变耦合清单」后，执行修改前必须 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，重跑知识库严禁覆盖。基准提交：`chore/wally-init-20261129-c85150` @ `83d3649`。

本仓库为 2016–2018 年个人深度学习学习脚本集合：36 个平铺 Python 脚本/模块（TensorFlow 1.x / Keras / OpenCV / PIL / PyQt5），无服务进程、无测试、无构建系统；核心资产是 MNIST CNN 训练-预测闭环、视频→VOC 数据集标注流水线与票房爬虫分析。

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| 修复 MNIST 训练/预测问题（不收敛、报维度错、ckpt 加载失败） | [MNIST 引擎组件](architecture/mnist-cnn-engine.md) → [WF-01 流程页](business/wf-mnist-train-predict.md) → [错误码字典](contracts/error-codes.md) |
| 修改数据标注 / XML 结构 / trainval 划分 | [WF-02 流程页](business/wf-detection-dataset-build.md) → [VOC XML 实体](business/domain-models/voc-xml-annotation.md) → [数据流水线组件](architecture/data-processing-pipeline.md) |
| 改爬虫目标 / 解析字段 / 图表 | [cbooo.cn 下游契约](integrations/downstream/cbooo-cn.md) → [WF-03 流程页](business/wf-boxoffice-analysis.md) → [错误码字典](contracts/error-codes.md) |
| 改 MNIST 数据下载与解析 | [MNIST 数据源契约](integrations/downstream/mnist-data-source.md) → [idx/ckpt 实体](business/domain-models/mnist-idx-and-ckpt.md) → [教学脚本组件](architecture/tensorflow-basic-scripts.md) |
| 新增/修改脚本入口或运行方式 | [入向接口参考（36 脚本全量表）](contracts/api-reference.md) → [配置手册](contracts/configuration.md) → [构建与验证手册](operations/dev-and-test.md) |
| 定位报错 / 异常 / 静默丢数据 | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| 跨模块重构 / 评估联动修改 | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与死代码](operations/pitfalls-and-adr.md) → [构建与验证手册](operations/dev-and-test.md) |
| 迁移运行环境（路径/字体/依赖版本） | [配置手册](contracts/configuration.md) → [部署与运行时](operations/deployment-and-runtime.md) → [认知边界](operations/boundary.md) |

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `mnist_learning/` | `Core Engine` | [`architecture/mnist-cnn-engine.md`](architecture/mnist-cnn-engine.md) | [`business/wf-mnist-train-predict.md`](business/wf-mnist-train-predict.md)、[`business/domain-models/mnist-idx-and-ckpt.md`](business/domain-models/mnist-idx-and-ckpt.md) |
| `Tutorial/introduction_0122/` | `UI-CLI 教学脚本` | [`architecture/tensorflow-basic-scripts.md`](architecture/tensorflow-basic-scripts.md) | [`integrations/downstream/mnist-data-source.md`](integrations/downstream/mnist-data-source.md) |
| `Tutorial/the_way_to_tensorflow/` | `UI-CLI 教学脚本` | [`architecture/tensorflow-basic-scripts.md`](architecture/tensorflow-basic-scripts.md) | [`integrations/downstream/cbooo-cn.md`](integrations/downstream/cbooo-cn.md)、[`business/wf-boxoffice-analysis.md`](business/wf-boxoffice-analysis.md) |
| `Tutorial/AutoEncoder/`、`Tutorial/CNN-visible/` | `Core Engine 实验台` | [`architecture/model-visualization-lab.md`](architecture/model-visualization-lab.md) | [`operations/runbook-and-observability.md`](operations/runbook-and-observability.md) |
| `data_process/`（含 `pre_work/`、`late_work/`、`bishe-shixian/`） | `Data & Adapter + 交互 UI` | [`architecture/data-processing-pipeline.md`](architecture/data-processing-pipeline.md) | [`business/wf-detection-dataset-build.md`](business/wf-detection-dataset-build.md)、[`business/domain-models/voc-xml-annotation.md`](business/domain-models/voc-xml-annotation.md) |
| `data_process/create_xml.py`（唯一被复用库之一） | `Downstream Wrapper（XML 生成）` | [`business/domain-models/voc-xml-annotation.md`](business/domain-models/voc-xml-annotation.md) | [`integrations/topology-and-mapping.md`](integrations/topology-and-mapping.md) |
| `mxnet-gluon-learning/`、`markdown/` | `Tier 3 占位` | [`architecture/index.md` Tier 3 表](architecture/index.md) | [`operations/boundary.md`](operations/boundary.md) |

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| mnist-cnn-engine | `Engine` | `mnist_learning/` | `train_step` 循环（`mnist_learning/mnist_train_model.py:94`） | 人工命令行 | TF 内置 MNIST 源、本地 FS | [查看](architecture/mnist-cnn-engine.md) |
| data-processing-pipeline | `DAO + UI` | `data_process/` | `create_xml`（`data_process/create_xml.py:29`） | 人工命令行 | 本地 FS、cv2/tkinter | [查看](architecture/data-processing-pipeline.md) |
| tensorflow-basic-scripts | `UI-CLI` | `Tutorial/introduction_0122/`、`Tutorial/the_way_to_tensorflow/` | `read_data_sets` 调用（`Tutorial/introduction_0122/mnist_intro.py:11`） | 人工命令行 | yann.lecun.com、cbooo.cn、TF 库 | [查看](architecture/tensorflow-basic-scripts.md) |
| model-visualization-lab | `Engine` | `Tutorial/AutoEncoder/`、`Tutorial/CNN-visible/` | `AdditiveGaussianAutoencoder`（`Tutorial/AutoEncoder/auto-encoder.py:21`） | 人工命令行 | TF/Keras 内置资产 | [查看](architecture/model-visualization-lab.md) |

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [MNIST 数据源契约](integrations/downstream/mnist-data-source.md) · [cbooo.cn 契约](integrations/downstream/cbooo-cn.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [WF-01 训练预测](business/wf-mnist-train-predict.md) · [WF-02 数据集构建](business/wf-detection-dataset-build.md) · [WF-03 票房分析](business/wf-boxoffice-analysis.md) · [领域模型总览](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与验证手册](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与 ADR](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

## 5. SOP 外部权威页（非 codewiki 管理页，不计数、不改写）

以下 wally-init 生成的 SOP 规范页与本知识库共用 `.wally/docs/`，属外部引用页：[apis/](apis/index.md)（API 契约模板）、[sqls/](sqls/README.md)（数据库规范）、[unittest/](unittest/unittest.md)（单测规范）、[integration_test/](integration_test/integration_test.md)（集成测试规范）、[devops/](devops/env.md)（环境与部署，另含 [test-env-deploy.md](devops/test-env-deploy.md)）。它们描述的是 SOP 流程要求，本仓现状（无 API/无 DB/无测试）以各 codewiki 页的事实声明为准。
