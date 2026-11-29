---
kind: downstream-contract
scope: mnist-data-source
status: draft
origin: generated
source_paths: [Tutorial/introduction_0122/input_data.py]
symbols: [SOURCE_URL, maybe_download, extract_images, extract_labels, _read32, dense_to_one_hot, read_data_sets]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [architecture/tensorflow-basic-scripts.md, business/domain-models/mnist-idx-and-ckpt.md, contracts/error-codes.md]
---

# 下游出向契约：MNIST idx 数据源（yann.lecun.com）

本仓唯一在源码字面出现 MNIST 下载基地址的实现是 Google 官方 `input_data.py` 的本地拷贝（`Tutorial/introduction_0122/input_data.py`）。其余脚本（`mnist_train_model.py`、`chapter_3_download.py`、`chapter_5`、`auto-encoder.py`）经由 TensorFlow 内置 `tensorflow.examples.tutorials.mnist` 间接下载——库内部行为对本仓是外部黑盒（见 [认知边界](../../operations/boundary.md)）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `Tutorial/introduction_0122/input_data.py` | 下载 + gzip 解压 + numpy 解析全链路 |
| 底层传输 | `six.moves.urllib.request.urlretrieve`（无超时、无重试、无鉴权） | `Tutorial/introduction_0122/input_data.py:29`、`:44` |
| 端点基地址 | `SOURCE_URL = 'http://yann.lecun.com/exdb/mnist/'`（硬编码，明文 HTTP） | `Tutorial/introduction_0122/input_data.py:33` |
| 下载幂等性 | `tf.gfile.Exists(filepath)` 已存在即跳过下载 | `Tutorial/introduction_0122/input_data.py:41-48` |
| 临时文件策略 | `tempfile.NamedTemporaryFile` 中转后 `tf.gfile.Copy` 到目标 | `Tutorial/introduction_0122/input_data.py:42-45` |
| 成功判定 | 无 HTTP 状态码检查，仅打印 `Successfully downloaded <file> <size> bytes.` | `Tutorial/introduction_0122/input_data.py:48` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属场景 | 调用点锚点 |
|---|---|---|---|
| `read_data_sets` | `Tutorial/introduction_0122/mnist_intro.py` 顶层 `mnist_data = read_data_sets(...)` | softmax 回归训练 | `Tutorial/introduction_0122/mnist_intro.py:11`（注意：实际解析到 contrib 版本，见辨析） |
| `read_data_sets`（本地版） | **当前无真实调用方** —— `Tutorial/introduction_0122/mnist_intro.py:2` 的 `import input_data` 仅引入模块副作用 | 存量未挂载 | `Tutorial/introduction_0122/input_data.py:182` |

`maybe_download` 的四个固定文件名（`Tutorial/introduction_0122/input_data.py:195-198`）：`train-images-idx3-ubyte.gz`、`train-labels-idx1-ubyte.gz`、`t10k-images-idx3-ubyte.gz`、`t10k-labels-idx1-ubyte.gz`。

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游动作 | 读写类型 | 幂等 / 重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `maybe_download(filename, work_directory) -> filepath` | `urlretrieve(SOURCE_URL + filename, tmp)` | 读（网络）+ 写（磁盘） | 幂等（存在即跳过）；无重试 | `Tutorial/introduction_0122/input_data.py:36-49` |
| 2 | `extract_images(filename) -> ndarray[N,28,28,1]` | gzip + `_read32` 解包 | 读（磁盘） | 纯函数 | `Tutorial/introduction_0122/input_data.py:57-72` |
| 3 | `extract_labels(filename, one_hot=False, num_classes=10) -> ndarray` | gzip + `_read32` 解包，可选 one_hot | 读（磁盘） | 纯函数 | `Tutorial/introduction_0122/input_data.py:84-98` |
| 4 | `dense_to_one_hot(labels_dense, num_classes) -> ndarray[N,10]` | 标量转独热 | 内存变换 | 纯函数 | `Tutorial/introduction_0122/input_data.py:75-81` |
| 5 | `dataset.next_batch(batch_size) -> (images, labels)` | epoch 内顺序切片，耗尽即洗牌 | 内存变换 | 有状态 | `Tutorial/introduction_0122/input_data.py:154-179` |
| 6 | `read_data_sets(train_dir, fake_data=False, one_hot=False, dtype=tf.float32) -> DataSets` | 编排 1-3 并切分 train/validation/test | 读（网络+磁盘） | 幂等 | `Tutorial/introduction_0122/input_data.py:182-233` |

## 4. 逐方法请求与响应解包契约（Full Schemas）

### 4.1 `maybe_download` → `GET http://yann.lecun.com/exdb/mnist/<filename>`

| 请求要素 | 值 | 组装行号 |
|---|---|---|
| URL 拼接 | `SOURCE_URL + filename` 字符串拼接，无参数、无 header | `Tutorial/introduction_0122/input_data.py:44` |
| 请求方法 | urllib 默认 GET | `:44` |
| 落盘路径 | `os.path.join(work_directory, filename)`（如 `mnist_data/train-images-idx3-ubyte.gz`） | `:40` |

| 返回要素 | 本仓处理规则 | 解包行号 |
|---|---|---|
| 响应体（gzip 字节流） | `urlretrieve` 直接写临时文件 → `tf.gfile.Copy` 到目标 → `f.Size()` 打印字节数 | `Tutorial/introduction_0122/input_data.py:44-48` |
| 网络/HTTP 错误 | 无 try/except，异常原样上抛（urllib.URLError/HTTPError），全表见 [错误码字典](../../contracts/error-codes.md) | — |

### 4.2 `extract_images` → idx3-ubyte 解包

| 字段（按偏移顺序） | 类型（struct/numpy） | 校验规则 | 解包行号 |
|---|---|---|---|
| magic | `>IIII` 首个 uint32（`_read32`） | 必须 `== 2051`，否则 `ValueError('Invalid magic number %d in MNIST image file: %s')` | `Tutorial/introduction_0122/input_data.py:61-65` |
| num_images / rows / cols | 后三个 uint32 大端 | 无显式校验；`rows*cols*num_images` 决定读取长度 | `:66-69` |
| 像素数据 | `numpy.frombuffer(buf, dtype=uint8).reshape(num_images, rows, cols, 1)` | 深度固定为 1 | `:69-71` |

### 4.3 `extract_labels` → idx1-ubyte 解包

| 字段 | 类型 | 校验规则 | 解包行号 |
|---|---|---|---|
| magic | `>II` 首个 uint32 | 必须 `== 2049`，否则 `ValueError('Invalid magic number %d in MNIST label file: %s')` | `Tutorial/introduction_0122/input_data.py:87-92` |
| num_items | 第二个 uint32 | 决定读取长度 | `:93-94` |
| 标签 | `numpy.frombuffer(buf, dtype=uint8)` | `one_hot=True` 时经 `dense_to_one_hot` 展开 | `:94-98` |

### 4.4 `read_data_sets` 编排与切分

| 步骤 | 规则 | 锚点 |
|---|---|---|
| 下载顺序 | train-images → train-labels → test-images → test-labels（任一步失败即中止，无部分回滚） | `Tutorial/introduction_0122/input_data.py:201-211` |
| 验证集切分 | `VALIDATION_SIZE = 5000`，取训练集**头部**前 5000 条为 validation，其余为 train | `:199`、`:213-216` |
| dtype 归一化 | `tf.float32` 时像素 `* 1.0/255.0` 归一到 [0,1]；`uint8` 保留原值（`dataset.__init__`，`:129-132`） | `:111-132` |
| fake_data 分支 | `fake_data=True` 时三集均返回 784 维全 1 假图（`next_batch`，`:156-163`） | `:187-193` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

| 变更意图 | 联动修改点 | 说明 |
|---|---|---|
| 更换镜像源（SOURCE_URL 失效场景） | `Tutorial/introduction_0122/input_data.py:33`；同页拓扑表与 [配置手册](../../contracts/configuration.md) 同步 | 该常量是本仓唯一字面下载源；TF 内置 input_data 的源地址在库内，本仓改不到 |
| 支持超时/重试 | `:44` 的 `urlretrieve` 需换 `urlopen` + 显式 timeout | 现实现对慢速/失效连接会无限等待 |
| 修改验证集大小 | `:199` `VALIDATION_SIZE` | 影响所有下游训练脚本的 train/validation 划分口径 |
| 新增 idx 文件种类 | magic 常量 2051/2049 需扩展 | 错误码字典（[链接](../../contracts/error-codes.md)）同步登记 | 
