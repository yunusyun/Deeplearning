---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/CNN-visible/test.py, mnist_learning/mnist_train_model.py, mnist_learning/README.md, README.md, markdown/README.md, mxnet-gluon-learning/Readme.md, Tutorial/README.md, data_process/readme.md]
symbols: [SOURCE_URL, requests.get, InceptionV3, read_data_sets]
upstream: [INDEX.md]
downstream: [operations/pitfalls-and-adr.md, integrations/index.md]
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

## 1. 核验基准快照与生成物状态

| 项 | 值 |
|---|---|
| 基准分支 | `chore/wally-init-20261129-c85150` |
| 基准提交 | `83d3649d1464063024bd9b324032e9230951e106`（`chore(wally-init): initialize SOP rules and workspace skeleton for Deeplearning`） |
| 工作树状态 | 干净（无未提交/未跟踪业务源码变更） |
| 生成物状态 | 全部页面 `status: draft`、`origin: generated`，未经人工核验 |
| 生成模式 | FULL（无历史 `.wiki-meta.json` 基线） |
| 语言 | zh-CN |

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| yann.lecun.com 服务端 | `Tutorial/introduction_0122/input_data.py:33`（`SOURCE_URL`）、`:36-49`（`maybe_download`） | URL 拼接、幂等下载、临时文件中转；idx 字节格式（magic 2051/2049） | 服务端可用性、限流、重定向、文件内容变化 |
| www.cbooo.cn 服务端 | `Tutorial/the_way_to_tensorflow/pachong.py:4`（URL）、`:6-11`（GET + 表格定位） | 请求方法、`table#tbContent` 与 `td` 列序契约 | 反爬策略、页面改版、数据口径（票房单位为页面呈现的万元数值） |
| TensorFlow 内置 `examples.tutorials.mnist` / `contrib.learn` | `mnist_learning/mnist_train_model.py:21`、`Tutorial/the_way_to_tensorflow/chapter_3_download.py:1`、`Tutorial/introduction_0122/mnist_intro.py:1` | import 关系与函数名 | 库内部下载源、缓存策略、`next_batch` 实现细节（本仓仅持有其旧版拷贝 `Tutorial/introduction_0122/input_data.py` 作参照） |
| Keras InceptionV3 + imagenet 权重 | `Tutorial/CNN-visible/test.py:34`（`weights='imagenet'`） | 构造参数与层索引用法 | 权重下载源、层命名表、`decode_predictions` 标签集 |
| niektemme/tensorflow-mnist-predict | `mnist_learning/README.md`（致谢链接） | 代码改编来源声明 | 上游仓库的后续演进 |
| PyQt5 / tkinter / OpenCV / Pillow / scipy 运行时 | `Tutorial/the_way_to_tensorflow/pyqt.py:1`、`data_process/generate_label.py:2`、`mnist_learning/mnist_predict.py:29`、`mnist_learning/mnist_predict_func.py:30`、`Tutorial/CNN-visible/test.py:11-12` | API 调用面 | 各库版本差异行为（如 Pillow 10 移除 `ANTIALIAS`、scipy 移除 `misc.imresize`） |
| VOC 消费方（目标检测训练框架） | `data_process/create_xml.py:29-72`（生成侧） | 本仓产出的 XML 字段树（见 [实体页](../business/domain-models/voc-xml-annotation.md)） | 下游解析器对字段的兼容性 |

**仓库内未找到字面实现的事项**：无 HTTP 服务端代码、无数据库、无消息队列、无定时调度、无容器化配置——涉及这些概念的提问在本仓均为 `[仓库内未找到字面实现]`。

## 3. 仓库内非业务资产（工具链与占位目录）

| 目录/文件 | 性质 | 处理方式 |
|---|---|---|
| `.wally/`（config/profiles/rules/scripts/versions）、`.agent/`、`.agents/`、`.claude/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/`、`.github/` | wally-init 生成的 SOP 工具链与 IDE 配置（含 token 上报钩子，其 `environ.get` 调用不属于业务源码） | 不纳入业务文档；本知识库仅描述其存在 |
| `mxnet-gluon-learning/` | 仅 `Readme.md` 一行占位（`stick it for one month`），无代码 | Tier 3 归档，无文档页 |
| `markdown/` | Markdown 语法练习页（含故意写错的 `import tensorflow as try:` 代码块） | Tier 3 归档 |
| `Tutorial/*/.idea/`、`Tutorial/introduction_0122/__pycache__/`、`data_process/pre_work/__pycache__/` | JetBrains IDE 配置与 Python 字节码缓存 | 非源码，忽略 |
| `Tutorial/introduction_0122/save_model/`、`test_num/`、`time` 文件 | 训练产物与数据样例 | 资产，见 [目录契约](deployment-and-runtime.md) |

## 4. 动态分发与运行期注入边界

本仓**无动态分发机制**：无反射加载、无插件目录、无环境变量注入的运行时路径。唯一「动态」行为是 `mnist_learning/mnist_predict.py:39` 对 `mnist_predict_func.predictint` 的通配导入绑定（`from mnist_predict_func import *`，`:28`）——重命名 `mnist_predict_func.py` 会直接破坏预测脚本。其余跨文件引用均为静态 import，可全量静态分析。
