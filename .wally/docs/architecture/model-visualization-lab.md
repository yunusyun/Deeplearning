---
kind: component
scope: model-visualization-lab
status: draft
origin: generated
source_paths: [Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py]
symbols: [AdditiveGaussianAutoencoder, xavier_init, standard_scale, get_random_block_from_data, extract_features, extract_features_batch, extract_hypercolumn, load_fine_tune_googlenet_v3, test_opencv]
upstream: [INDEX.md, architecture/index.md]
downstream: [contracts/error-codes.md, operations/pitfalls-and-adr.md, operations/runbook-and-observability.md]
---

# 模型实验与可视化工作台（Tutorial/AutoEncoder + CNN-visible · Core Engine）

两个独立的模型实验脚本：`auto-encoder.py` 实现加性高斯噪声去噪自编码器（TF 1.x，类封装）；`test.py` 用 Keras InceptionV3 做 feature map 与 hypercolumn 可视化。二者无仓内依赖、各自硬编码输入（`MNIST_data/` 与 `image1.jpg`），是本仓「最重」的两个单文件模型实现。

## 1. 去噪自编码器（auto-encoder.py）

### 1.1 类结构与前向图

`AdditiveGaussianAutoencoder`（`Tutorial/AutoEncoder/auto-encoder.py:21-96`）单隐层结构：

```text
Tutorial/AutoEncoder/auto-encoder.py:22-46 __init__(n_input, n_hidden, transfer_function=softplus, optimizer=AdamOptimizer, scale=1.0)
  ├─ :32-33 x = placeholder[None, n_input]; noisex = x + scale*tf.random_normal((n_input,))
  ├─ :35 hidden = softplus(noisex·w1 + b1)                    # w1: xavier_init 初始化
  ├─ :38 reconstruction = hidden·w2 + b2                      # w2/b2: 零初始化（:53-54）
  ├─ :41 cost = 0.5 * reduce_sum((reconstruction - x)^2)      # 平方误差
  └─ :42-46 optimizer.minimize(cost); tf.Session(); global_variables_initializer
```

成员方法均为 `sess.run` 薄封装：`partial_fit`（`:58-60`，训练一步返回 cost）、`calc_total_cost`（`:63-64`）、`transform`（`:67-68`）、`generate`（`:71-74`）、`reconstrdata`（`:76-77`）、`getWeights`/`getBiases`（`:80-85`）、`plot_noiseimg`（`:88-96`，matplotlib 对比原图与加噪图）。

### 1.2 训练主流程与阈值

| 常量 | 值 | 源码锚点 | 作用 |
|---|---|---|---|
| 隐层宽度 | `n_hidden=200`（输入 784） | `Tutorial/AutoEncoder/auto-encoder.py:121-122` | 压缩比 784→200 |
| 噪声系数 | `scale=0.1` | `Tutorial/AutoEncoder/auto-encoder.py:125` | 加性高斯噪声强度 |
| 学习率 | `0.001`（Adam） | `Tutorial/AutoEncoder/auto-encoder.py:124` | 优化器步长 |
| 训练轮数 | `training_epochs=20` | `Tutorial/AutoEncoder/auto-encoder.py:113` | 外层 epoch 数 |
| batch 大小 | `128` | `Tutorial/AutoEncoder/auto-encoder.py:114` | `get_random_block_from_data`（`:105-107`）随机切块 |
| 标准化 | `StandardScaler` 以训练集拟合后同变换训练/测试集 | `Tutorial/AutoEncoder/auto-encoder.py:99-103` | 保证两集合同分布 |
| 数据目录 | `"MNIST_data/"`（cwd 相对） | `Tutorial/AutoEncoder/auto-encoder.py:110` | 首次运行触发 TF 内置下载 |

收尾输出：`reimg = autoencoder.reconstrdata(X_train)[2]` 可视化重构图（`:146-147`），`Total cost` 打印测试集总误差（`:148`）。

## 2. InceptionV3 特征可视化（CNN-visible/test.py）

### 2.1 主链路

```text
Tutorial/CNN-visible/test.py:121-126 main()
  ├─ :121-122 img_path='image1.jpg'; img = load_original(img_path)
  │    └─ load_original (:23-30): cv2.resize 到 299x299 -> COLOR_BGR2RGB -> subplot(211)
  ├─ :123 x = load_fine_tune_googlenet_v3(img)
  │    └─ (:32-44): InceptionV3(include_top=True, weights='imagenet') -> img_to_array
  │         -> expand_dims -> preprocess_input -> model.predict -> decode_predictions 打印
  ├─ :124 extract_features_batch(15, x, 3)      # 15 层 × 每层 3 个 filter 网格，存 'sample.jpg'
  └─ :125-126 extract_features_with_layers([1,4,7]) 与 ([1,4,7,10,11,14,17])   # hypercolumn 平均图
```

### 2.2 关键实现细节

| 符号 | 行号 | 细节与陷阱 |
|---|---|---|
| `test_opencv` | `Tutorial/CNN-visible/test.py:14-21` | 摄像头连拍 5 张的演示函数，**主流程未调用**（未挂载存量代码） |
| `extract_features` | `:46-73` | `Model(input=model.input, output=...)` 是 Keras 1.x 旧 API（2.x 为 `inputs/outputs`）；按 `layer_id`（int）或层名（str）二分支取中间层（`:60-63`）；`filters` 超过该层通道数时打印 `layer number error` 并返回 None（`:65-67`） |
| `extract_features_batch` | `:76-89` | `plt.savefig('sample.jpg')` 落盘 cwd |
| `extract_hypercolumn` | `:102-118` | 逐层取特征图，`sp.misc.imresize(..., size=(299,299), mode='F', interp='bilinear')` 上采样——`scipy.misc.imresize` 在新版 scipy 已移除 |
| `extract_features_with_layers` | `:91-100` | 对超列取 `np.average(axis=2)` 后 imshow |
| 预训练权重 | `:34` | `weights='imagenet'` 首次运行需联网下载（外部黑盒，见 [认知边界](../operations/boundary.md)） |

## 3. 上下游与外部依赖

| 方向 | 对象 | 说明 | 锚点 |
|---|---|---|---|
| 上游数据 | `MNIST_data/`（TF 内置 `read_data_sets`） | 自动下载（`tensorflow.examples.tutorials.mnist`） | `Tutorial/AutoEncoder/auto-encoder.py:7`、`:110` |
| 上游数据 | `image1.jpg` / `sample.jpg` | 仓库自带的输入与输出样例图 | `Tutorial/CNN-visible/test.py:121`、`:88` |
| 模型依赖 | Keras InceptionV3 + imagenet 权重 | 外部模型下载，仓库内无权重文件 | `Tutorial/CNN-visible/test.py:34` |
| 可视化 | matplotlib `plt.show()` | 两个脚本均阻塞式弹窗 | `Tutorial/AutoEncoder/auto-encoder.py:147-148`、`Tutorial/CNN-visible/test.py:43` |

两个脚本共同的 `os.environ['TF_CPP_MIN_LOG_LEVEL']`（`Tutorial/AutoEncoder/auto-encoder.py:8` 值为 `3`）见 [配置手册](../contracts/configuration.md)。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

| 变更意图 | 必须联动的文件与动作 | 必跑验证 |
|---|---|---|
| 调整自编码器隐层或噪声 | `Tutorial/AutoEncoder/auto-encoder.py:121-125` 构造参数与 `:33` 噪声注入公式；`plot_noiseimg`（`:88-96`）的可视化随 scale 自动跟随 | 跑 20 epoch 观察 `cost=` 递减日志 |
| 迁移到 TF 2.x | `auto-encoder.py` 全部 `tf.placeholder`/`tf.Session`（`:32-46`、`:58-96`）需重写为 Keras 或 tf.function；`test.py` 的 `Model(input=..., output=...)`（`:61`、`:63`、`:112`）改 `inputs=/outputs=` | 两脚本分别冒烟 |
| 增加可视化层数 | `Tutorial/CNN-visible/test.py:125-126` 的层 id 列表必须在 InceptionV3 有效层索引内（`extract_features` 无越界保护，仅 `filters` 有检查） | 检查 `sample.jpg` 网格完整性 |
| 换输入图 | `Tutorial/CNN-visible/test.py:121` 的 `img_path` 与同目录 `image1.jpg`/`sample.jpg` 资产 | 目测 feature map 非全黑 | 
