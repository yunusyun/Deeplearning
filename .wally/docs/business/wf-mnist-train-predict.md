---
kind: workflow
scope: WF-01-mnist-train-predict
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, mnist_learning/mnist_data_read.py, Tutorial/introduction_0122/save_model.py]
symbols: [train_step, saver.save, saver.restore, predictint, imageprepare, read_images, read_labels]
upstream: [business/index.md]
downstream: [business/domain-models/mnist-idx-and-ckpt.md, integrations/downstream/mnist-data-source.md, contracts/error-codes.md]
---

# WF-01 · MNIST 手写数字训练—持久化—预测流程

训练脚本产出的 `models/deep_model.ckpt` 是预测脚本的唯一输入，构成「数据下载 → CNN 训练 → ckpt 落盘 → 重建图 restore → 单图 argmax → OpenCV 展示」闭环。组件机制见 [MNIST 引擎页](../architecture/mnist-cnn-engine.md)，数据格式见 [idx/ckpt 数据模型](domain-models/mnist-idx-and-ckpt.md)。

## 1. 符号级端到端执行调用树

```text
[阶段1 训练] python mnist_train_model.py
mnist_learning/mnist_train_model.py:28 read_data_sets('mnist_data/', one_hot=True)     # TF 内置下载/读取
  ├─ :30 sess = tf.InteractiveSession()
  ├─ :33-36 softmax 占位与变量（x[None,784], W[784,10], b[10]）
  ├─ :55-80 CNN 建图（conv1[5,5,1,32] -> pool -> conv2[5,5,32,64] -> pool -> fc1024 -> dropout -> softmax）
  ├─ :84-85 cross_entropy = -reduce_sum(y_*log(y_conv)); AdamOptimizer(1e-4)
  ├─ :92 sess.run(global_variables_initializer)
  ├─ :94-102 for i in range(20000):
  │     ├─ :95-96 batch/test = mnist.train/test.next_batch(50)
  │     ├─ [if i%100==0] :97-101 accuracy.eval(keep_prob=1.0) + print 时间/步号/准确率
  │     └─ :102 train_step.run(keep_prob=0.5)
  ├─ :104 saver.save(sess, 'models/deep_model.ckpt') -> print 落盘路径
  └─ :107-108 全测试集准确率 print

[阶段2 预测] python mnist_predict.py
mnist_learning/mnist_predict.py:34-35 Image.open('test_img/5331.png').convert('L')
  ├─ :37 pixel_value = list(im.getdata())                  # 缺陷：跳过 imageprepare 归一化
  ├─ :39 predictint(pixel_value)[0]
  │     ├─ mnist_learning/mnist_predict_func.py:39-82 重建与训练同构的 CNN 图
  │     ├─ :95-96 with tf.Session(): sess.run(init_op)
  │     ├─ :97 saver.restore(sess, "models/deep_model.ckpt")
  │     └─ :100-101 tf.argmax(y_conv,1).eval(feed_dict={x:[imvalue], keep_prob:1.0}) -> [数字]
  └─ :42-50 组装 'The number is: N' 文本 -> cv2.resize/namedWindow/putText/imshow/waitKey(0)

[旁路 手工解析] mnist_data_read.py（函数未被脚本顶层调用，需人工触发）
mnist_learning/mnist_data_read.py:16 read_images(filename)
  └─ :22-34 '>IIII' 解包头 -> 逐像素 '>B' -> image.save('test_img\\N.png')
mnist_learning/mnist_data_read.py:37 read_labels(filename)
  └─ :42-56 '>II'/'>B' 解包 -> labels.txt 写 'The N picture is: L' 共 6000 行硬编码
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责代码（`路径:行号`） | 精确规则 / 阈值 | 分支行为 | 副作用 |
|---|---|---|---|---|
| 数据获取 | `mnist_learning/mnist_train_model.py:28` | `mnist_data/` 缺文件时 TF 内置逻辑自动下载 | 已存在则直接读取 | cwd 下生成 `mnist_data/` |
| 训练频率 | `mnist_learning/mnist_train_model.py:97-102` | 评估 `i%100==0`；训练每步执行 | 对照缺陷版 `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:106-109`（训练被误锁进 if 块） | 无 |
| dropout 双态 | `mnist_learning/mnist_train_model.py:99-102` | 训练 `keep_prob=0.5`，一切评估 `1.0` | 反向使用会系统性拉低准确率 | 无 |
| 持久化 | `mnist_learning/mnist_train_model.py:104` | 训练完成一次性保存（非断点续训） | 无中间 ckpt；中断即全丢 | 写 `models/deep_model.ckpt*` 三件套 |
| 预测输入 | `mnist_learning/mnist_predict.py:37` | 原始像素直喂，无 28x28/反色校验 | 非 28x28 图维度崩溃；未反色图预测偏斜 | 无 |
| 预测展示 | `mnist_learning/mnist_predict.py:44-50` | `cv2.resize(500,500)` + `waitKey(0)` 阻塞 | 按任意键退出 | 无文件写入 |
| 模型加载 | `mnist_learning/mnist_predict_func.py:97` | `saver.restore` 覆盖初始化值 | ckpt 缺失抛 NotFoundError | 无 |

## 3. 实体状态迁移（ckpt 生命周期）

| 状态 | 触发 | 落点 | 锚点 |
|---|---|---|---|
| 不存在 | 初始 | — | — |
| 训练中（仅内存变量） | `sess.run(global_variables_initializer)` 之后 | 内存 | `mnist_learning/mnist_train_model.py:92` |
| 已落盘 | `saver.save(sess, 'models/deep_model.ckpt')` | `mnist_learning/models/`（`.index`/`.meta`/data 三件套已提交入库） | `mnist_learning/mnist_train_model.py:104` |
| 已加载 | `saver.restore(sess, "models/deep_model.ckpt")` | 内存（预测进程） | `mnist_learning/mnist_predict_func.py:97` |
| 失效 | 改网络结构后旧 ckpt 未删 | restore 时 shape 不匹配报错 | 见 [错误码字典](../contracts/error-codes.md) |

同域旁路：`Tutorial/introduction_0122/save_model.py:4-12` 用 `SaverDef.V1` 旧格式另存 `save_model/model.ckpt`，与 `mnist_learning` 的模型互不兼容。

## 4. 幂等、并发与异常补偿表

| 边界 / 故障场景 | 源码检测条件 | 现状（无保护） | 锚点 |
|---|---|---|---|
| 训练中断 | 无 checkpoint 中间保存 | 20000 步全部作废重跑 | `mnist_learning/mnist_train_model.py:94-104` |
| 预测时 ckpt 不存在 | 无 exists 检查 | `NotFoundError`/`DataLossError` 直接崩溃 | `mnist_learning/mnist_predict_func.py:97` |
| 输入图非 28x28 | 无 shape 校验 | placeholder 维度不匹配 `InvalidArgumentError` | `mnist_learning/mnist_predict.py:37` |
| 输入图路径不存在 | 无校验（硬编码 `test_img/5331.png` 仓库中无此文件） | `FileNotFoundError` | `mnist_learning/mnist_predict.py:34` |
| 并发写同一 ckpt | 无锁 | 两次训练互相覆盖产物 | `mnist_learning/mnist_train_model.py:104` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **结构变更链**：改 `mnist_learning/mnist_train_model.py:55-80` 任一层 → 同步 `mnist_learning/mnist_predict_func.py:57-82` → 删除旧 `models/deep_model.ckpt*` 重训 → 更新 [数据模型页](domain-models/mnist-idx-and-ckpt.md) 的变量清单。
- **预处理修复链**：`mnist_learning/mnist_predict.py:35-39` 接入 `imageprepare` → 验证 Pillow `Image.ANTIALIAS` 可用性（`mnist_learning/mnist_predict_func.py:120`）→ 用 `test_img/` 28x28 样例冒烟。
- **路径变更链**：`mnist_learning/mnist_train_model.py:28`、`:104` 与 `mnist_learning/mnist_predict_func.py:97` 三处路径必须同 cwd 约定，同步 [配置手册](../contracts/configuration.md)。
- 必跑验证命令：`cd mnist_learning && python mnist_train_model.py`（观察 `step N, training accuracy` 递增）→ `python mnist_predict.py`（修复路径后）。
