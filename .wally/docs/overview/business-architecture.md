---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py, data_process/pre_work/extract_key_frame.py, data_process/late_work/generate_trainval.py, data_process/late_work/isLack.py, Tutorial/introduction_0122/save_model.py]
symbols: [mnist_train_model, mnist_predict, mnist_intro, auto-encoder, test, pachong, generate_label, extract_key_frame, generate_trainval, isLack, save_model]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/index.md, overview/glossary.md]
---

# 业务架构全景

本仓的「业务」是三类学习性产出：手写数字识别能力（训练→预测）、目标检测数据集构建能力（视频→VOC 数据集）、公开数据采集分析能力（票房爬虫）。触发角色只有一个——仓库所有者在桌面环境手工执行脚本。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    OWNER["仓库所有者<br/>（桌面环境手工执行）"]
    subgraph dom ["三大业务域"]
        D1["DOM-01 手写数字识别"]
        D2["DOM-02 检测数据集构建"]
        D3["DOM-03 公开数据采集分析"]
    end
    WF1["WF-01 训练-持久化-预测"]
    WF2["WF-02 抽帧-标注-划分"]
    WF3["WF-03 票房抓取-聚合-可视化"]

    OWNER --> D1
    OWNER --> D2
    OWNER --> D3
    D1 --> WF1
    D2 --> WF2
    D3 --> WF3
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心前置条件 | 关联流程 |
|---|---|---|---|---|---|---|
| DOM-01 | 手写数字识别 | CNN 模型训练、ckpt 持久化、单图预测、idx 手工解析 | `deep_model.ckpt` 三件套、idx 数据 | `mnist_learning/`、`Tutorial/introduction_0122/`、`Tutorial/the_way_to_tensorflow/chapter_5` | 可用 MNIST 数据源 + TF 1.x 环境 | [WF-01](../business/wf-mnist-train-predict.md) |
| DOM-02 | 检测数据集构建 | 视频抽帧、图像筛选、VOC XML 标注、trainval 划分与审计 | `xml/%06d.xml`、`ImageSets/Main/*.txt`、`selected/*.jpg` | `data_process/` | Windows 盘符数据目录 + GUI 桌面 + 人工标注工时 | [WF-02](../business/wf-detection-dataset-build.md) |
| DOM-03 | 公开数据采集分析 | 票房表抓取、CSV 快照、类型聚合与可视化 | `moviespider.csv` | `Tutorial/the_way_to_tensorflow/pachong.py` | cbooo.cn 可达 + SimHei 字体 | [WF-03](../business/wf-boxoffice-analysis.md) |

辅助能力域（无流程页）：模型实验教学（`Tutorial/introduction_0122/` 基础教学 + `Tutorial/AutoEncoder/`、`Tutorial/CNN-visible/` 模型实验，见 [组件页](../architecture/model-visualization-lab.md)）与毕设图表（`data_process/bishe-shixian/`，见 [数据流水线页](../architecture/data-processing-pipeline.md)）。

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口 | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| WF-01 | MNIST 训练-持久化-预测 | `python mnist_train_model.py` → `python mnist_predict.py`（`mnist_learning/mnist_train_model.py:28`） | TF 内置 MNIST 下载 → CNN 训练 → `models/deep_model.ckpt` → restore → argmax 预测 | 内存变量 → ckpt 落盘 → 加载 | [wf-mnist-train-predict.md](../business/wf-mnist-train-predict.md) |
| WF-02 | 检测数据集构建 | 依次手工运行 6 个 data_process 脚本（`data_process/pre_work/extract_key_frame.py:26` 起） | 视频抽帧 → 重命名 → 挑图 → 标注（`create_xml`）→ 断号审计 → trainval 划分 | 视频帧 → `%06d.jpg` → `xml` → 4 个清单 txt | [wf-detection-dataset-build.md](../business/wf-detection-dataset-build.md) |
| WF-03 | 票房采集分析 | `python pachong.py`（`Tutorial/the_way_to_tensorflow/pachong.py:4`） | requests → BeautifulSoup → `moviespider.csv` → groupby → matplotlib | HTML → CSV 快照 → 聚合图表 | [wf-boxoffice-analysis.md](../business/wf-boxoffice-analysis.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **ckpt 同构不变量**：`models/deep_model.ckpt` 的可用性依赖训练/预测两份图定义逐 shape 相等（`mnist_learning/mnist_train_model.py:55-80` ⇄ `mnist_learning/mnist_predict_func.py:57-82`）——破坏即预测链路死亡。
2. **`%06d` 主键不变量**：DOM-02 全链（帧命名、XML 配对、断号审计、trainval 清单）以六位序号字符串为唯一 join key（如 `data_process/generate_label.py:110`、`data_process/late_work/generate_trainval.py:34`）——任何一环改名即数据集配对断裂。
3. **快照不可变默认值**：`moviespider.csv` 是随仓提交的分析基线；重跑 `pachong.py` 覆盖它属于破坏性操作（`Tutorial/the_way_to_tensorflow/pachong.py:48`）。
4. **无凭据交互红线**：全部外部交互无鉴权（明文 HTTP、无 token），任何「加鉴权/加密」改动都属新能力而非修复，需按仓库规则（`AGENTS.md` 技术约束）评审。
