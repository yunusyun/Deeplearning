---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict_func.py, mnist_learning/mnist_data_read.py, Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py, data_process/create_xml.py, data_process/pre_work/extract_key_frame.py]
symbols: [read_data_sets, urlretrieve, requests.get, saver.save, saver.restore, create_xml, cv2.imwrite]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/mnist-data-source.md, integrations/downstream/cbooo-cn.md]
---

# 上下游集成与调用拓扑总览

本仓是单机学习脚本集合：无入向网络服务，全部触发方式为命令行直接运行脚本（全量入口清单见 [入向接口参考](../contracts/api-reference.md)）；出向仅有 2 个真实网络下游（MNIST 数据源、cbooo.cn）加本地文件系统/GUI 设备交互。

## 1. 上下游调用拓扑图

```mermaid
graph LR
    CLI["人工执行 python 脚本"]
    subgraph internal ["仓内模块"]
        MNIST["mnist_learning<br/>训练与预测"]
        TUT["Tutorial 教学脚本"]
        DP["data_process<br/>数据流水线"]
    end
    subgraph out ["外部下游"]
        LECUN["yann.lecun.com<br/>MNIST idx 数据"]
        CBOOO["www.cbooo.cn<br/>年度票房表"]
        TFLIB["TensorFlow/Keras 内置库"]
    end
    FS[("本地文件系统<br/>ckpt/xml/jpg/csv")]
    GUI["OpenCV 窗口 / tkinter / PyQt5"]

    CLI --> MNIST
    CLI --> TUT
    CLI --> DP
    TUT -->|"input_data.py urlretrieve"| LECUN
    TUT -->|"pachong.py requests.get"| CBOOO
    TUT -->|"内置下载与权重"| TFLIB
    MNIST -->|"TF 内置下载"| TFLIB
    MNIST -->|"ckpt 读写"| FS
    TUT -->|"csv/图落盘"| FS
    DP -->|"帧/jpg/xml 读写"| FS
    DP --> GUI
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方 | 调用的仓内下游模块 | 调用的外部下游 | 组件架构页 |
|---|---|---|---|---|---|
| MNIST 引擎 | `mnist_learning/` | 人工命令行 | `mnist_predict_func`（被 `mnist_learning/mnist_predict.py:28` 通配导入） | TensorFlow 内置 MNIST 下载（`mnist_learning/mnist_train_model.py:21`） | [mnist-cnn-engine](../architecture/mnist-cnn-engine.md) |
| 教学脚本集 | `Tutorial/introduction_0122/`、`Tutorial/the_way_to_tensorflow/` | 人工命令行 | `input_data.py`（被 `Tutorial/introduction_0122/mnist_intro.py:2` import）、`mnist_demo.py`（被 `Tutorial/introduction_0122/input_data.py:20` import） | yann.lecun.com、cbooo.cn、TF 内置库 | [tensorflow-basic-scripts](../architecture/tensorflow-basic-scripts.md) |
| 模型实验台 | `Tutorial/AutoEncoder/`、`Tutorial/CNN-visible/` | 人工命令行 | 无 | TF 内置 MNIST 下载、Keras imagenet 权重下载 | [model-visualization-lab](../architecture/model-visualization-lab.md) |
| 数据流水线 | `data_process/` | 人工命令行 | `create_xml.py`（被 `data_process/generate_label.py:4` import） | 无网络下游；本地视频/图像/XML | [data-processing-pipeline](../architecture/data-processing-pipeline.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

| 下游系统名 | 承担业务职责 | 协议与成功判定 | 底层传输 | 本仓业务封装文件 | 契约专页 |
|---|---|---|---|---|---|
| yann.lecun.com（MNIST idx 源） | 提供 4 个 idx3/idx1 gzip 数据文件 | HTTP GET；无状态码判定，落盘即成功 | `six.moves.urllib.request.urlretrieve`（`Tutorial/introduction_0122/input_data.py:44`） | `Tutorial/introduction_0122/input_data.py`（唯一字面实现；TF 内置版为黑盒） | [downstream/mnist-data-source.md](downstream/mnist-data-source.md) |
| www.cbooo.cn（中国票房网） | 2018 年度电影票房表 HTML | HTTP GET；`find_all('table',{'id':'tbContent'})` 非空即成功 | `requests.get(url).content`（`Tutorial/the_way_to_tensorflow/pachong.py:6`） | `Tutorial/the_way_to_tensorflow/pachong.py`（顶层直写） | [downstream/cbooo-cn.md](downstream/cbooo-cn.md) |
| TensorFlow/Keras 内置资产 | `examples.tutorials.mnist` 数据下载、InceptionV3 imagenet 权重 | 库内部行为 | `import` 级调用（`mnist_learning/mnist_train_model.py:21`、`Tutorial/CNN-visible/test.py:2-6`） | 无本仓封装（外部黑盒，见 [认知边界](../operations/boundary.md)） | — |
| 本地文件系统与外设 | ckpt/jpg/xml/csv/视频读写；摄像头、GUI 窗口 | — | `cv2` / `PIL` / `os` / `tkinter` / `PyQt5` | 各脚本内联（目录契约见 [部署与运行时](../operations/deployment-and-runtime.md)） | — |

## 4. 出向调用反模式警示（诚实边界）

- 本仓**没有**统一的 `BaseAdapter`/`HttpClient` 传输底座，出向调用全部内联在业务脚本中；Agent 排查网络问题时直接读上述封装文件即可，无需寻找抽象层。
- 两个网络下游均**无超时、无重试、无错误翻译**：异常原样上抛（全表见 [错误码字典](../contracts/error-codes.md)）。
- `input_data.py` 的 `read_data_sets` 当前无真实调用方（`mnist_intro.py` 实际用 contrib 版本），属存量未挂载代码（详见 [雷区页](../operations/pitfalls-and-adr.md)）。
