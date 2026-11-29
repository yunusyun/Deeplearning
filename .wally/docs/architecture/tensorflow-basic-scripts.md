---
kind: component
scope: tensorflow-basic-scripts
status: draft
origin: generated
source_paths: [Tutorial/introduction_0122/introduction.py, Tutorial/introduction_0122/Demo.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/introduction_0122/mnist_demo.py, Tutorial/introduction_0122/read_imgname.py, Tutorial/introduction_0122/input_data.py, Tutorial/introduction_0122/save_model.py, Tutorial/introduction_0122/time.py, Tutorial/the_way_to_tensorflow/chapter_2_basicRule.py, Tutorial/the_way_to_tensorflow/chapter_3_download.py, Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py, Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py, Tutorial/the_way_to_tensorflow/pyqt.py]
symbols: [model, GetImage, img2array, maybe_download, extract_images, extract_labels, read_data_sets, dataset.next_batch]
upstream: [INDEX.md, architecture/index.md]
downstream: [business/wf-mnist-train-predict.md, business/wf-boxoffice-analysis.md, integrations/downstream/mnist-data-source.md, operations/pitfalls-and-adr.md]
---

# TensorFlow 基础教学脚本集（Tutorial/introduction_0122 + the_way_to_tensorflow · UI-CLI）

`Tutorial/` 下两个基础教学目录共 13 个脚本，按「TensorFlow 基本机制 → MNIST softmax 回归 → MNIST 深度 CNN → Saver 持久化 → 爬虫/PyQt 附加练习」递进组织。每个脚本独立运行、无函数封装入口（顶层直写），仅 `input_data.py` 是被 `mnist_intro.py` import 的模块。另一目录 `pachong.py` 的出向爬虫契约见 [cbooo.cn 下游契约](../integrations/downstream/cbooo-cn.md)，模型实验类脚本见 [模型可视化实验页](model-visualization-lab.md)。

## 1. 脚本能力矩阵（Script Registry）

| 脚本 | 一句话能力 | 生效代码范围 | 核心符号（`行号`） |
|---|---|---|---|
| `Tutorial/introduction_0122/introduction.py` | 线性回归 `y = w·x + b` 梯度下降 201 步 | 全文件 25 行 | 主循环（`:23-25`），`GradientDescentOptimizer(0.5)`（`:15`） |
| `Tutorial/introduction_0122/Demo.py` | placeholder/feed 机制演示（`7×8`） | 仅 `:82-88`，其余为注释 | `sess.run([output], feed_dict=...)`（`:88`） |
| `Tutorial/introduction_0122/mnist_intro.py` | softmax 回归训练 5000 步 | `:1-46`，`:48-66` 为注释代码 | `read_data_sets`（`:11`）、`GradientDescentOptimizer(0.5)`（`:30`） |
| `Tutorial/introduction_0122/mnist_demo.py` | PNG 列表 → numpy 数组 + one_hot 标签 | 全文件（被 `Tutorial/introduction_0122/input_data.py:20` 通配导入） | `GetImage`（`:7-46`）、`RGB2Grey`（`:4-5`） |
| `Tutorial/introduction_0122/read_imgname.py` | `GetImage` 的按 `.png` 过滤变体 | 全文件（当前无调用方） | `img2array`（`:6-37`） |
| `Tutorial/introduction_0122/input_data.py` | Google 官方 MNIST 下载/解析模块拷贝 | 全文件 | `maybe_download`（`:36-49`）、`extract_images`（`:57-72`）、`extract_labels`（`:84-98`）、`dataset`（`:101`）、`read_data_sets`（`:182-233`） |
| `Tutorial/introduction_0122/save_model.py` | 两个随机变量存 `save_model/model.ckpt`（V1 格式） | 全文件 | `tf.train.Saver(write_version=...V1)`（`:7`） |
| `Tutorial/introduction_0122/time.py` | `time.localtime`/`strftime` 输出 | `:12-18`，其余注释 | — |
| `Tutorial/the_way_to_tensorflow/chapter_2_basicRule.py` | `tf.contrib.learn.Estimator` 自定义线性模型 | 仅 `:103-128`，其余注释 | `model`（`:103-115`）、`estimator.fit`（`:125`） |
| `Tutorial/the_way_to_tensorflow/chapter_3_download.py` | 下载并打印 MNIST 六个 shape | 全文件 10 行 | `read_data_sets('mnist_data')`（`:3`） |
| `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py` | 深度 CNN 训练（注意缩进缺陷） | 全文件 | `max_pool`（`:21-22`）、训练循环（`:104-109`） |
| `Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py` | 纯注释教学稿（仅 `import tensorflow as tf`） | 仅 `:8` | — |
| `Tutorial/the_way_to_tensorflow/pyqt.py` | 8 行 PyQt5 空窗口 | 全文件 | `QtWidgets.QApplication`（`:5-7`） |

## 2. 仓内调用边与「contrib vs 本地」关键事实

```text
Tutorial/introduction_0122/mnist_intro.py:1  from tensorflow.contrib.learn.python.learn.datasets.mnist import *   # read_data_sets 实际来源
Tutorial/introduction_0122/mnist_intro.py:2  import input_data                                                  # 模块被引入但其 read_data_sets 未被调用
Tutorial/introduction_0122/input_data.py:20  from mnist_demo import *                                            # 传递引入 GetImage（input_data 内仅注释引用）
```

- `Tutorial/introduction_0122/mnist_intro.py:11` 调用的 `read_data_sets` 解析自 `tensorflow.contrib.learn...mnist` 通配导入（`:1`），**不是**本地 `input_data.py` 的同名函数——本地版本当前为未挂载存量代码，详见 [雷区页](../operations/pitfalls-and-adr.md)。
- `mnist_demo.py` 的标签解析规则：`int(filename.strip().split('/')[1][0])`（`:37`）取路径第二段首字符为数字类别，即依赖 `<dir>/<数字>_<序号>.png` 命名（如 `test_num/8_1.png` → 类别 8）。
- `input_data.py` 的 `dataset` 类（`:101`，小写类名）在 epoch 耗尽时洗牌重来（`:166-177`），`VALIDATION_SIZE = 5000`（`:199`）从训练集头部切出验证集。

## 3. chapter_5 训练循环缺陷解剖（真实缩进 bug）

`Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:104-109`：

```text
for i in range(20000):
  batch = mnist.train.next_batch(50)
  if i%100 == 0:                                   # :106
    train_acc = accuracy.eval(...)                 # :107  仅评估
    print('step %d, training accuracy %g' % ...)   # :108
    train_step.run(feed_dict={...keep_prob: 0.5})  # :109  缩进在 if 内 —— 每 100 步才训练 1 次
```

对比正确写法 `mnist_learning/mnist_train_model.py:97-102`（`train_step.run` 在 if 块外）。后果：该脚本 20000 次迭代实际只执行 200 次参数更新，测试准确率显著低于预期。同文件 `:92-94` 注释声称「用更复杂的 ADAM 优化器取代了梯度下降」，而 `:99` 实际为 `GradientDescentOptimizer(1e-3)`，注释与代码不符。

## 4. 上下游调用关系

| 方向 | 对象 | 介质 | 证据锚点 |
|---|---|---|---|
| 上游（数据流入） | MNIST idx 数据源（yann.lecun.com） | urllib 下载（本地拷贝实现） | `Tutorial/introduction_0122/input_data.py:33`、`:44` |
| 上游（数据流入） | TF 内置 `tensorflow.examples.tutorials.mnist` | 库 import | `Tutorial/the_way_to_tensorflow/chapter_3_download.py:1`、`Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:2` |
| 仓内下游 | `mnist_demo.GetImage` | 通配 import | `Tutorial/introduction_0122/input_data.py:20` |
| 落盘产物 | `save_model/model.ckpt`、`mnist_data/` | 文件系统 | `Tutorial/introduction_0122/save_model.py:12`、`Tutorial/the_way_to_tensorflow/chapter_3_download.py:3` |

MNIST 下载源的完整请求与解包字典契约见 [MNIST 数据源契约](../integrations/downstream/mnist-data-source.md)；idx 文件格式与 ckpt 三件套结构见 [数据模型页](../business/domain-models/mnist-idx-and-ckpt.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

| 变更意图 | 必须联动的文件与动作 | 必跑验证 |
|---|---|---|
| 修复 chapter_5 缩进缺陷 | 将 `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:109` 的 `train_step.run` 反缩进到 if 块外；同步修正 `:92-94` 注释 | 训练若干步观察准确率是否随步数上升（修复前 200 步内即到顶） |
| 切换 mnist_intro 到本地 input_data | 删除 `Tutorial/introduction_0122/mnist_intro.py:1` 的 contrib 通配导入（TF 2.x 已删除 contrib，这是升级必改点） | `python mnist_intro.py` 确认 `read_data_sets` 来自本地模块 |
| 修改图像→数组转换规则 | `Tutorial/introduction_0122/mnist_demo.py:7-46` 与 `Tutorial/introduction_0122/read_imgname.py:6-37` 是两份近似实现（后者多 `.png` 过滤），标签解析 `split('/')[1][0]` 两处一致需同步 | 用 `test_num/` 样例验证 shape 与 one_hot 位置 |
| 升级 save_model 的 Saver 版本 | `Tutorial/introduction_0122/save_model.py:7` 的 `SaverDef.V1` 为 TF 1.x 旧格式，升级需去掉 `write_version` 参数 | 重新运行并检查产物文件后缀 | 
