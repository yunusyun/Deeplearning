---
kind: domain-model
scope: mnist-idx-and-ckpt
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_data_read.py, mnist_learning/mnist_predict_func.py, Tutorial/introduction_0122/input_data.py, Tutorial/introduction_0122/save_model.py, mnist_learning/README.md]
symbols: [extract_images, extract_labels, read_images, read_labels, dense_to_one_hot, saver.save, saver.restore, weight_variable]
upstream: [business/domain-models/index.md]
downstream: [business/wf-mnist-train-predict.md, integrations/downstream/mnist-data-source.md, contracts/error-codes.md]
---

# 实体：MNIST idx 数据文件与 TF checkpoint 模型

WF-01（[链接](../wf-mnist-train-predict.md)）的两类持久化实体：外部下载的 idx 二进制数据与本仓训练产出的 ckpt 权重。两者格式均由 TensorFlow 生态定义，本仓只做消费与解析。

## 1. idx 文件格式字典（两种实现对照）

| 偏移 | 字段 | 类型 | 约束 | numpy 版解包（`Tutorial/introduction_0122/input_data.py`） | 手工版解包（`mnist_learning/mnist_data_read.py`） |
|---|---|---|---|---|---|
| 0-3 | magic（图像） | 大端 uint32 | `== 2051` 否则 ValueError（`:62-65`） | `_read32`（`:52-54`） | `struct.unpack_from('>IIII', buf, 0)`（`:22`）——**无 magic 校验** |
| 4-7 | num_images | 大端 uint32 | — | `:66` | `:22` |
| 8-11 | rows | 大端 uint32 | MNIST 固定 28 | `:67` | `:22` |
| 12-15 | columns | 大端 uint32 | MNIST 固定 28 | `:68` | `:22` |
| 16- | 像素体 | uint8 × num×rows×cols | `frombuffer(...).reshape(N,28,28,1)`（`:69-71`） | gzip 解包后一次读入 | 逐字节 `struct.unpack_from('>B', buf, index)`（`:30-31`） |
| 0-3 | magic（标签） | 大端 uint32 | `== 2049` 否则 ValueError（`:89-92`） | `_read32` | `struct.unpack_from('>II', buf, 0)`（`:42`）——无校验 |
| 4-7 | num_items | 大端 uint32 | — | `:93` | `:42` |
| 8- | 标签体 | uint8 × num | `one_hot` 可选展开（`:96-97`） | `:94-95` | 逐字节收集（`:45-48`） |

关键差异：numpy 版先经 `gzip.GzipFile(fileobj=f)` 解压（`Tutorial/introduction_0122/input_data.py:60`、`:87`）；手工版 `mnist_data_read.py` 直接 `f.read()` 二进制——对 `.gz` 文件会解析出乱值（无校验兜底），只能喂未压缩的 idx 文件。手工版额外产物：每图 `image.save('test_img\\' + str(i) + '.png')`（`mnist_learning/mnist_data_read.py:34`，Windows 路径分隔符）与 `labels.txt`（`:51-56`，`'The %d picture is: %d'` 行格式，上限 6000 行硬编码 `:53`）。

one_hot 展开规则：`dense_to_one_hot`（`Tutorial/introduction_0122/input_data.py:75-81`）以 `numpy.arange(num_labels) * num_classes + labels` 的 flat 索引置 1，输出 `[N,10]`。

## 2. checkpoint 实体契约

| 契约项 | 精确值 | 锚点 |
|---|---|---|
| 写入 API | `tf.train.Saver()` 默认 V2 版本（`mnist_learning/mnist_train_model.py:90`）；`Tutorial/introduction_0122/save_model.py:7` 显式 `SaverDef.V1` 旧格式 | 两处互不兼容 |
| 落盘路径 | `mnist_learning/models/deep_model.ckpt`（`mnist_learning/mnist_train_model.py:104`）；教学侧 `save_model/model.ckpt`（`Tutorial/introduction_0122/save_model.py:12`） | 均为 cwd 相对 |
| 仓库现存产物 | `mnist_learning/models/deep_model.ckpt.index`、`.meta`（data 文件未提交）；`Tutorial/introduction_0122/save_model/` 下 `checkpoint`/`model.ckpt`/`model.ckpt.meta` | `git ls-files` 可证 |
| 变量集（restore 依赖） | `W_conv1[5,5,1,32]`、`b_conv1[32]`、`W_conv2[5,5,32,64]`、`b_conv2[64]`、`W_fc1[3136,1024]`、`b_fc1[1024]`、`W_fc2[1024,10]`、`b_fc2[10]` | `mnist_learning/mnist_train_model.py:55-80` 建图序 |
| 读取方 | `saver.restore(sess, "models/deep_model.ckpt")`（`mnist_learning/mnist_predict_func.py:97`），前置条件是预测图变量 shape 与训练图逐一致 | 同构重建见 `:39-82` |
| 归一化口径 | 训练输入 `uint8→float32 × 1/255`（`Tutorial/introduction_0122/input_data.py:129-132`）；`imageprepare` 的 `(255-x)*1.0/255.0`（`mnist_learning/mnist_predict_func.py:138`）语义相同 | 预测主流程当前未接（缺陷，见 [引擎页](../../architecture/mnist-cnn-engine.md)） |

## 3. Writer / Reader 归属矩阵

| 存储载体 | 路径 | Writers（`路径:行号`） | Readers（`路径:行号`） | 原子性 |
|---|---|---|---|---|
| idx gz（外部下载） | `mnist_data/`（cwd） | `maybe_download`（`Tutorial/introduction_0122/input_data.py:36-49`，本地版，当前未挂载）；TF 内置同构逻辑（黑盒） | `extract_images`/`extract_labels`（`:57-98`）；`mnist_learning/mnist_data_read.py:16-56`（手工版，需去 gz） | 临时文件中转 + Copy |
| 主 ckpt | `mnist_learning/models/deep_model.ckpt` | `mnist_learning/mnist_train_model.py:104` | `mnist_learning/mnist_predict_func.py:97` | TF Saver 内部保证 |
| 教学 ckpt | `Tutorial/introduction_0122/save_model/model.ckpt` | `Tutorial/introduction_0122/save_model.py:12` | 仓内无 reader（演示性产物） | 同上 |
| PNG 导出 | `test_img\N.png` | `mnist_learning/mnist_data_read.py:34` | 人工查看 | — |
| labels.txt | cwd `labels.txt` | `mnist_learning/mnist_data_read.py:51-56` | 人工查看 | 覆盖写 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- **改网络变量**：`mnist_learning/mnist_train_model.py:55-80` ⇄ `mnist_learning/mnist_predict_func.py:57-82` 逐变量同步；旧 ckpt 失效需删除 `mnist_learning/models/` 重训。
- **改 idx 解析**：numpy 版（`Tutorial/introduction_0122/input_data.py:57-98`）与手工版（`mnist_learning/mnist_data_read.py:16-56`）语义并行，magic 校验只存在于前者；若给手工版加校验，错误码需登记 [错误码字典](../../contracts/error-codes.md)。
- **改标签写出**：`mnist_learning/mnist_data_read.py:53` 的 `range(6000)` 换 `range(num_items)`，`labels.txt` 行数随真实标签数变化。
