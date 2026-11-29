---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py, Tutorial/CNN-visible/test.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py]
symbols: [read_data_sets, InceptionV3, requests, cv2, tkinter, PyQt5]
upstream: [INDEX.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md, contracts/configuration.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

**诚实声明**：本仓无 `pyproject.toml`/`requirements.txt`/`Makefile`/CI 配置/`tests/` 目录——依赖清单只能从 import 语句反推，且**不存在任何自动化测试**。下表命令均为「从脚本入口语义推导的运行方式」，执行前需自备 Python 2.7–3.6 时代的解释器环境（TF 1.x 不支持新版 Python）。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 依据（`路径:行号`） | 备注 |
|---|---|---|---|
| 依赖推断（无清单） | 人工核对 import：`tensorflow`（1.x）、`numpy`、`Pillow`、`opencv-python`（`cv2`）、`scikit-learn`、`matplotlib`、`requests`、`beautifulsoup4`、`pandas`、`scipy`、`PyQt5`、`six` | `mnist_learning/mnist_train_model.py:21-24`、`Tutorial/AutoEncoder/auto-encoder.py:2-7`、`Tutorial/CNN-visible/test.py:2-12`、`Tutorial/the_way_to_tensorflow/pachong.py:1-2`、`Tutorial/the_way_to_tensorflow/pyqt.py:1` | 无版本锁定；`scipy.misc.toimage`/`imresize`（`Tutorial/CNN-visible/test.py:12`、`:116`）要求 scipy<1.3 |
| MNIST 训练 | `cd mnist_learning && python mnist_train_model.py` | `mnist_learning/mnist_train_model.py:28`（`mnist_data/` 相对 cwd） | 首跑自动下载数据；产物 `models/deep_model.ckpt` |
| MNIST 预测 | `cd mnist_learning && python mnist_predict.py` | `mnist_learning/mnist_predict.py:34` | 需先自备 `test_img/5331.png`（见 [配置手册](../contracts/configuration.md)） |
| softmax 教学训练 | `cd Tutorial/introduction_0122 && python mnist_intro.py` | `Tutorial/introduction_0122/mnist_intro.py:11` | TF≥1.5 需 contrib 可用；TF 2.x 必失败 |
| 自编码器 | `cd Tutorial/AutoEncoder && python auto-encoder.py` | `Tutorial/AutoEncoder/auto-encoder.py:110`（`MNIST_data/`） | 20 epoch，matplotlib 弹窗 |
| CNN 可视化 | `cd Tutorial/CNN-visible && python test.py` | `Tutorial/CNN-visible/test.py:121`（`image1.jpg`） | 首跑下载 imagenet 权重 |
| 票房抓取 | `cd Tutorial/the_way_to_tensorflow && python pachong.py` | `Tutorial/the_way_to_tensorflow/pachong.py:4` | 会覆盖随仓 `moviespider.csv` |
| 交互标注 | `cd data_process && python generate_label.py` | `data_process/generate_label.py:12-13` | 需 GUI 桌面 + 修改 `:12` 为本机图片目录 |
| 抽帧 | `cd data_process/pre_work && python extract_key_frame.py` | `data_process/pre_work/extract_key_frame.py:4-5` | 需改 `:4-5` 为本机视频 |
| 冒烟自检（训练） | 观察 stdout `step N, training accuracy` 递增 | `mnist_learning/mnist_train_model.py:97-101` | 预期准确率随步数升至 ~0.99 |
| 冒烟自检（预测） | stdout `The number is: N` + 窗口 | `mnist_learning/mnist_predict.py:42-49` | — |
| 全量单测 | **不存在**（无 tests/、无 pytest/unittest 代码） | 全仓 `git ls-files` 无测试文件 | 验证只能靠上述人工冒烟 |
| Lint / 静态检查 | **未配置**（无 setup.cfg/.flake8/tox） | 仓内无配置文件 | — |

## 2. 源码模块 → 必跑验证映射表（Module-to-Verification Map）

因无测试套件，本表给出「改完某模块后唯一可行的人工验证路径」：

| 被修改的源码文件 | 必跑验证 | 关键观察点 | 精确命令 |
|---|---|---|---|
| `mnist_learning/mnist_train_model.py` | 重跑训练 | 步进准确率、`model saved in file` 日志、`models/` 三件套生成 | `cd mnist_learning && python mnist_train_model.py` |
| `mnist_learning/mnist_predict_func.py` | 训练+预测连跑 | restore 无 shape 报错、预测数字合理 | 训练后 `python mnist_predict.py` |
| `mnist_learning/mnist_data_read.py` | 手工调用 `read_images('train-images-idx3-ubyte')`（需先 gunzip） | PNG 数量与 `num_images` 一致 | Python 交互式执行 |
| `Tutorial/introduction_0122/input_data.py` | `python -c "import input_data"`（在目录内） | 下载/解压日志、magic 校验不触发 | — |
| `Tutorial/the_way_to_tensorflow/pachong.py` | 重跑抓取 | `moviespider.csv` 行数与页面条目一致 | `python pachong.py` |
| `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py` | 重跑训练 | 修复缩进后准确率应明显爬升（对照 [雷区](pitfalls-and-adr.md)） | `python chapter_5_mnist_deep_train.py` |
| `data_process/create_xml.py` | 从 Python 调 `create_xml('t.jpg', 100, 80, ['car'], [10,20,50,60], 'xml/t.xml')` | 打开 t.xml 核对树结构（对照 [字段字典](../business/domain-models/voc-xml-annotation.md)） | 交互式执行 |
| `data_process/generate_label.py` | 本机目录标注一张图 | `xml/` 出现同名 XML、按 `4` 回看不崩溃 | `python generate_label.py` |
| `data_process/late_work/generate_trainval.py` | 改比例后重跑 | 4 个 txt 行数之和 == XML 总数 | `python generate_trainval.py` |
| `Tutorial/CNN-visible/test.py` | 重跑可视化 | `sample.jpg` 网格完整、无层索引报错 | `python test.py` |

## 3. 测试环境隔离与 Mock 规范（现状与建议）

- **现状零 Mock**：所有脚本直连真实数据源/文件系统/GUI；`input_data.py` 的 `fake_data=True` 分支（`Tutorial/introduction_0122/input_data.py:115-117`、`:187-193`）是仓内唯一的假数据机制（784 维全 1 假图 + one_hot 假标签），仅覆盖 DataSet 构造，不覆盖下载与解析。
- **网络隔离建议**：验证 MNIST 解析逻辑时预先放置本地 `mnist_data/*.gz`（`maybe_download` 存在即跳过网络，`Tutorial/introduction_0122/input_data.py:41-44`），可在离线环境复现。
- **GUI 依赖**：`generate_label.py`、`select_key_image.py`、`extract_key_frame.py`、`demo3.py`、`mnist_predict.py` 均需桌面显示环境；无头环境会在 `cv2.imshow`/`namedWindow` 抛错（见 [错误码字典](../contracts/error-codes.md)）。
- **不要**在未备份 `Tutorial/the_way_to_tensorflow/moviespider.csv`（随仓快照）前运行 `pachong.py`——它会覆盖该文件。

## 4. 已知不可运行项与版本红线

| 项 | 现状 | 依据 |
|---|---|---|
| `tensorflow.examples` / `tensorflow.contrib` 导入 | TF 2.x 全部失效 | `mnist_learning/mnist_train_model.py:21`、`Tutorial/introduction_0122/mnist_intro.py:1` |
| `Image.ANTIALIAS` | Pillow ≥10 移除 | `mnist_learning/mnist_predict_func.py:120`、`:129` |
| `scipy.misc.toimage` / `imresize` | scipy ≥1.3 移除 | `Tutorial/CNN-visible/test.py:12`、`:116` |
| Keras `Model(input=..., output=...)` | Keras 2 改为 `inputs/outputs` | `Tutorial/CNN-visible/test.py:61` |
| Windows 盘符路径脚本 | 类 Unix 全部 FileNotFoundError | 全表见 [配置手册](../contracts/configuration.md) §3 |
| 无头环境 GUI 脚本 | cv2.imshow/namedWindow 抛错 | `data_process/generate_label.py:114` |
| 修复类改动的验证顺序 | 先读 [雷区页](pitfalls-and-adr.md) 确认缺陷清单，再按本页第 2 节映射验证 | — |
