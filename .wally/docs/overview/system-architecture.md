---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py, data_process/generate_label.py, data_process/create_xml.py, data_process/pre_work/extract_key_frame.py, data_process/late_work/generate_trainval.py]
symbols: [mnist_train_model, input_data, pachong, auto-encoder, test, generate_label, extract_key_frame, generate_trainval]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md, overview/callchain-panorama.md]
---

# 系统技术架构

2016–2018 年个人深度学习学习仓库：Python 脚本平铺集合（无包结构、无服务进程、无构建系统），以 TensorFlow 1.x / Keras / OpenCV / PIL 为栈，四个相互独立的脚本域 + 2 个外部网络下游 + 本地文件系统持久化。入口路由见 [INDEX](../INDEX.md)，组件详情见 [架构总表](../architecture/index.md)。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["脚本入口层（人工触发）"]
        TRAIN["训练脚本<br/>mnist_train_model / chapter_5 / mnist_intro"]
        PRED["预测与实验脚本<br/>mnist_predict / auto-encoder / CNN-visible"]
        DATA["数据脚本<br/>data_process 全部 15 个"]
    end
    subgraph lib ["仓内复用模块层（仅 3 条 import 边）"]
        PREDLIB["mnist_predict_func"]
        XMLLIB["create_xml"]
        INPUTLIB["input_data（未挂载）"]
    end
    subgraph out ["外部下游层"]
        LECUN["yann.lecun.com<br/>idx 数据"]
        CBOOO["cbooo.cn<br/>票房表"]
        TFLIB["TF/Keras 内置资产"]
    end
    subgraph store ["本地持久化层"]
        FS[("ckpt / xml / jpg / csv<br/>mnist_data/ MNIST_data/")]
    end

    TRAIN --> TFLIB
    TRAIN --> FS
    PRED --> PREDLIB
    PRED --> TFLIB
    DATA --> XMLLIB
    DATA --> FS
    INPUTLIB --> LECUN
    PRED -->|"pachong 单列"| CBOOO
    PRED --> FS
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 脚本入口层 | `mnist_learning/`、`Tutorial/`、`data_process/` | 每脚本独立完成一个小闭环（训练/预测/标注/抓取） | 禁止为「统一入口」重构打包——破坏平铺脚本可独立运行的仓库语义（ADR-01，见 [雷区页](../operations/pitfalls-and-adr.md)） |
| 仓内复用模块层 | `mnist_predict_func.py`、`create_xml.py`、`input_data.py`、`mnist_demo.py` | 被通配导入/显式导入的平铺库 | 改名即断链（仅静态 import，见 [认知边界](../operations/boundary.md)） |
| 外部下游层 | `Tutorial/introduction_0122/input_data.py:33`、`Tutorial/the_way_to_tensorflow/pachong.py:4` | 数据下载与爬取（无超时/重试/鉴权） | 端点与解包契约以 [下游契约页](../integrations/index.md) 为准，不得臆造字段 |
| 本地持久化层 | cwd 相对目录（`mnist_data/`、`models/`、`xml/`、`selected/`、`MNIST_data/`、`save_model/`） | 全部产物落盘 | 目录契约见 [部署与运行时](../operations/deployment-and-runtime.md)；改 cwd 语义需同步 [配置手册](../contracts/configuration.md) |

## 2. 脚本执行装配序列（Bootstrap Call Tree）

无统一启动入口——每个脚本自身的顶层代码即装配序列。代表样例（训练脚本）：

```text
mnist_learning/mnist_train_model.py 顶层执行序
  ├─ [1. 日志] mnist_learning/mnist_train_model.py:26 os.environ['TF_CPP_MIN_LOG_LEVEL'] = '2'
  ├─ [2. 数据] mnist_learning/mnist_train_model.py:28 read_data_sets('mnist_data/', one_hot=True) -> 首跑自动下载
  ├─ [3. 建图] mnist_learning/mnist_train_model.py:30-87 InteractiveSession + CNN 图 + Adam(1e-4) + accuracy
  ├─ [4. 初始化] mnist_learning/mnist_train_model.py:90-92 Saver 声明 + global_variables_initializer
  ├─ [5. 训练] mnist_learning/mnist_train_model.py:94-102 20000 步循环（batch 50，i%100 评估）
  ├─ [6. 持久化] mnist_learning/mnist_train_model.py:104 saver.save('models/deep_model.ckpt')
  └─ [7. 终验] mnist_learning/mnist_train_model.py:107-108 全测试集准确率打印
```

交互脚本（`data_process/generate_label.py:88-143`）的装配差异：`os.listdir` 遍历替代下载数据、`cv2.setMouseCallback`（`:115`）注册事件循环替代训练循环、tkinter 弹窗（`:26-44`）作为人机输入边界。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 日志降噪 | `TF_CPP_MIN_LOG_LEVEL`（`mnist_learning/mnist_train_model.py:26` 等 5 处） | 唯一环境变量；值 `2`/`3` 两档（详见 [配置手册](../contracts/configuration.md)） |
| 数据归一化 | `dataset.__init__`（`Tutorial/introduction_0122/input_data.py:129-132`）、`imageprepare`（`mnist_learning/mnist_predict_func.py:138`） | `uint8→float32 ×1/255`；预测侧当前旁路（缺陷） |
| 模型持久化 | `saver.save/restore`（`mnist_learning/mnist_train_model.py:104`、`mnist_learning/mnist_predict_func.py:97`） | 双脚本手工同构图定义（ADR-02） |
| 交互事件协议 | `on_mouse`（`data_process/generate_label.py:50-77`）、`waitKey` 按键分支（`:124-139`、`data_process/pre_work/select_key_image.py:80-99`） | OpenCV 按键 + tkinter 弹窗两套人机边界 |
| 异常处理 | 无全局 handler | 全部库异常原样上抛，全表见 [错误码字典](../contracts/error-codes.md) |
| 随机性 | `random.sample`（`data_process/late_work/generate_trainval.py:19-20`）、`np.random.randint`（`Tutorial/AutoEncoder/auto-encoder.py:106`） | 均无固定种子，结果不可复现 |

## 4. 分层依赖红线小结

- 入口层脚本之间**零互相调用**（36 个脚本仅 3 条 import 边，见 [模块依赖矩阵](../architecture/module-dep-matrix.md)）；跨脚本复用只有「拷贝代码」一种形态（如 `get_text` 双副本、`GetImage`/`img2array` 双实现）。
- 复用模块层不得反向 import 入口脚本（现状为零，保持）。
- 外部下游仅两条真实 HTTP 边（`Tutorial/introduction_0122/input_data.py:44`、`Tutorial/the_way_to_tensorflow/pachong.py:6`），其余网络行为均封装在 TF/Keras 库内（黑盒，见 [认知边界](../operations/boundary.md)）。
