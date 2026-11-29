---
kind: component
scope: mnist-cnn-engine
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, mnist_learning/mnist_data_read.py, mnist_learning/README.md]
symbols: [predictint, imageprepare, weight_variable, conv2d, max_pool_2x2, read_images, read_labels]
upstream: [INDEX.md, architecture/index.md]
downstream: [business/wf-mnist-train-predict.md, business/domain-models/mnist-idx-and-ckpt.md, contracts/error-codes.md]
---

# MNIST CNN 训练与预测引擎（mnist_learning · Core Engine）

`mnist_learning/` 是本仓唯一具备「训练 → 持久化 → 加载预测」完整闭环的组件：TensorFlow 1.x 双卷积层 CNN，20000 步训练后以 `tf.train.Saver` 落盘 `models/deep_model.ckpt`，预测脚本重建同一张计算图后 restore。改编自 Google MNIST 教程与 niektemme/tensorflow-mnist-predict（见 `mnist_learning/README.md`）。组件全景见 [架构总表](index.md)，端到端流程见 [WF-01](../business/wf-mnist-train-predict.md)。

## 1. 引擎核心不变量（Hard Invariants）

| 不变量 | 精确规则 | 违反后果 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 训练图与预测图结构逐层一致 | `predictint` 内部重建的 5 层结构（conv1→pool1→conv2→pool2→fc1→dropout→softmax）与训练脚本逐参数相同：`W_conv1=[5,5,1,32]`、`W_conv2=[5,5,32,64]`、`W_fc1=[7*7*64,1024]`、`W_fc2=[1024,10]` | restore 时变量 shape 不匹配抛 `InvalidArgumentError` | `mnist_learning/mnist_train_model.py:55-80` vs `mnist_learning/mnist_predict_func.py:57-82` |
| ckpt 路径绑定 cwd | 写入 `models/deep_model.ckpt` 与读取 `models/deep_model.ckpt` 均为相对路径 | 不在 `mnist_learning/` 目录运行则找不到 checkpoint | `mnist_learning/mnist_train_model.py:104`、`mnist_learning/mnist_predict_func.py:97` |
| 预测输入为 784 维向量 | `x = tf.placeholder(tf.float32, [None, 784])`，`feed_dict={x: [imvalue]}` | 非 28x28 图像直接维度不匹配 | `mnist_learning/mnist_predict_func.py:39`、`mnist_learning/mnist_predict_func.py:101` |
| MNIST 数据目录绑定 cwd | `read_data_sets('mnist_data/', one_hot=True)` 相对路径下载/读取 | 不在 `mnist_learning/` 运行则在别处重建数据目录 | `mnist_learning/mnist_train_model.py:28` |

## 2. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `mnist_learning/mnist_train_model.py` | `weight_variable` (`:40`)、`bias_variable` (`:44`)、`conv2d` (`:48`)、`max_pool_2x2` (`:51`)、训练主循环 (`:94-102`) | 建图、训练、评估、保存 ckpt |
| `mnist_learning/mnist_predict_func.py` | `predictint` (`:32-101`)、`imageprepare` (`:104-139`) | 重建图 + restore + argmax；28x28 归一化预处理（后者当前未被调用，见 [雷区](../operations/pitfalls-and-adr.md)） |
| `mnist_learning/mnist_predict.py` | 主流程 (`:34-50`) | 打开 PNG 取原始像素 → `predictint` → OpenCV 窗口叠加预测结果 |
| `mnist_learning/mnist_data_read.py` | `read_images` (`:16-34`)、`read_labels` (`:37-56`) | 不解 gzip 的 idx 手工解析器，输出 PNG 与 `labels.txt` |
| `mnist_learning/README.md` | — | 致谢来源（niektemme/tensorflow-mnist-predict） |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| 训练步数 | `range(20000)` | `mnist_learning/mnist_train_model.py:94` | 训练时长主开关；减少直接降低收敛度 |
| batch 大小 | `50`（训练与测试批均 50） | `mnist_learning/mnist_train_model.py:95-96` | 显存占用与梯度噪声 |
| 评估间隔 | `i % 100 == 0` | `mnist_learning/mnist_train_model.py:97` | 每 100 步用测试批算一次准确率 |
| 学习率 | `1e-4`（AdamOptimizer） | `mnist_learning/mnist_train_model.py:85` | 收敛速度/稳定性 |
| dropout 保留率 | 训练 `keep_prob: 0.5`，评估 `1.0` | `mnist_learning/mnist_train_model.py:99-102` | 防过拟合；评估必须 1.0 |
| 权重初始化 | `truncated_normal(stddev=0.1)`、偏置 `constant(0.1)` | `mnist_learning/mnist_train_model.py:41`、`:45` | 影响收敛，与 `predictint` 无关（变量由 restore 覆盖） |
| idx 魔数校验 | 图像 `2051`、标签 `2049` | `Tutorial/introduction_0122/input_data.py:62-65`、`:89-92` | 解析非 idx 文件立即报 ValueError（详见 [错误码字典](../contracts/error-codes.md)） |
| 标签写出上限 | `range(6000)` 硬编码 | `mnist_learning/mnist_data_read.py:53` | 标签文件多于 6000 条时截断、少于时 IndexError |

训练主循环符号调用树（与 `chapter_5` 的差异辨析见 [术语表](../overview/glossary.md)）：

```text
mnist_learning/mnist_train_model.py:92-108 train_main()
  ├─ [init] mnist_learning/mnist_train_model.py:92 sess.run(tf.global_variables_initializer())
  ├─ [loop i in 0..19999] mnist_learning/mnist_train_model.py:94-102
  │   ├─ mnist_learning/mnist_train_model.py:95 batch = mnist.train.next_batch(50)
  │   ├─ mnist_learning/mnist_train_model.py:96 test = mnist.test.next_batch(50)
  │   ├─ [if i % 100 == 0] mnist_learning/mnist_train_model.py:97-101 accuracy.eval(feed_dict={x: test[0], y_: test[1], keep_prob: 1.0}) -> print 步号/时间/准确率
  │   └─ mnist_learning/mnist_train_model.py:102 train_step.run(feed_dict={x: batch[0], y_: batch[1], keep_prob: 0.5})   # 位于 if 块外，每步执行
  ├─ [save] mnist_learning/mnist_train_model.py:104 saver.save(sess, 'models/deep_model.ckpt') -> print 落盘路径
  └─ [final] mnist_learning/mnist_train_model.py:107-108 accuracy.eval(全测试集, keep_prob=1.0) -> print 'Test accuracy'
```

## 4. 预测链路与已知缺陷

`mnist_predict.py` 的执行链（真实行为，含缺陷）：

```text
mnist_learning/mnist_predict.py:34-50 predict_main()
  ├─ mnist_learning/mnist_predict.py:34-35 path='test_img/5331.png'; im = Image.open(path).convert('L')
  ├─ mnist_learning/mnist_predict.py:37 pixel_value = list(im.getdata())          # 原始像素，未走 imageprepare 归一化
  ├─ mnist_learning/mnist_predict.py:39 a = predictint(pixel_value)[0]
  │   ├─ mnist_learning/mnist_predict_func.py:39-82 重建 CNN 计算图（与训练图同构）
  │   ├─ mnist_learning/mnist_predict_func.py:95-97 with tf.Session(); saver.restore(sess, "models/deep_model.ckpt")
  │   └─ mnist_learning/mnist_predict_func.py:100-101 prediction.eval(feed_dict={x: [imvalue], keep_prob: 1.0}) -> argmax 序号
  ├─ mnist_learning/mnist_predict.py:42-43 text = 'The number is: ' + str(a); print
  └─ mnist_learning/mnist_predict.py:44-50 cv2.resize -> namedWindow('num') -> putText -> imshow -> waitKey(0)
```

- **缺陷 1（输入未归一化）**：`mnist_learning/mnist_predict.py:37` 直接 `list(im.getdata())`，跳过了 `imageprepare`（`mnist_learning/mnist_predict_func.py:104-139`）的长边 20px 缩放、白底居中与 `(255-x)*1.0/255.0` 反色归一化（`mnist_learning/mnist_predict_func.py:138`）。训练数据是黑底白字（0 白 1 黑），未反色的白底黑字图预测必然偏斜；非 28x28 图直接触发 placeholder 维度错误。
- **缺陷 2（硬编码路径）**：`test_img/5331.png`（`mnist_learning/mnist_predict.py:34`）在仓库 `test_img/` 现存样例（`0_0.png` 等）中不存在，原样运行必然 FileNotFoundError。
- **缺陷 3（拼写变量）**：`mnist_learning/mnist_predict_func.py:118` `nheigth = 1` 拼写错误，极扁图像的 `nheight` 最小值保护失效。
- **缺陷 4（Windows 路径）**：`mnist_learning/mnist_data_read.py:34` 以 `'test_img\\' + str(i) + '.png'` 拼接输出路径，类 Unix 系统上生成非法文件名。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

| 变更意图 | 必须联动的文件与动作 | 必跑验证 |
|---|---|---|
| 调整网络结构（任一层 shape） | `mnist_learning/mnist_train_model.py:55-80` 与 `mnist_learning/mnist_predict_func.py:57-82` 必须同步改；旧 `models/deep_model.ckpt` 全部作废需删除重训 | 先跑 `python mnist_train_model.py` 观察步进准确率，再跑 `mnist_predict.py` 验证 restore |
| 修正预测预处理（接入 `imageprepare`） | `mnist_learning/mnist_predict.py:35-39` 改为 `imvalue = imageprepare(path)`；确认 `Image.ANTIALIAS`（`mnist_learning/mnist_predict_func.py:120`、`:129`）在当前 Pillow 版本可用（Pillow 10+ 已移除该常量） | 用 `test_img/` 内 28x28 样例图验证 `len(tva) == 784` |
| 更换 ckpt 路径 | 同步改 `mnist_learning/mnist_train_model.py:104`（写）与 `mnist_learning/mnist_predict_func.py:97`（读），并更新 [配置手册](../contracts/configuration.md) 的目录契约 | 重跑训练确认新路径生成 3 个文件（`.index`/`.meta`/data） |
| 修改 idx 解析逻辑 | `mnist_learning/mnist_data_read.py:22-31`（手工版）与 `Tutorial/introduction_0122/input_data.py:57-72`（numpy 版）语义需保持一致；`read_labels` 的 `range(6000)`（`mnist_learning/mnist_data_read.py:53`）改用 `num_items` | 用样例 idx 文件比对两者输出数量 |
