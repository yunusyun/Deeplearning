---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict_func.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/CNN-visible/test.py, data_process/create_xml.py, data_process/late_work/generate_trainval.py, Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/introduction_0122/input_data.py, data_process/pre_work/extract_key_frame.py]
symbols: [predictint, AdditiveGaussianAutoencoder, extract_hypercolumn, create_xml, trainval_percent, type_mapping, SOURCE_URL]
upstream: [INDEX.md]
downstream: [architecture/index.md, business/index.md, contracts/api-reference.md]
---

# 领域术语与代码符号精确映射表

本仓库是 2016–2018 年深度学习学习脚本集合（TensorFlow 1.x / Keras / OpenCV / PyQt5），无包结构、无网络服务。下表把自然语言需求术语映射到唯一源码符号，防止 Agent 改错对象。全景见 [系统技术架构](system-architecture.md) 与 [业务架构全景](business-architecture.md)。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| MNIST 训练 / 手写数字识别训练 | 20000 步 Adam 优化 CNN 训练，产出 checkpoint | `mnist_train_model.py` 主循环 | `mnist_learning/mnist_train_model.py:94-105` |
| MNIST 预测 / 单图识别 | 重建 CNN 计算图后 restore ckpt，对单张 PNG 像素做 argmax | `predictint` | `mnist_learning/mnist_predict_func.py:32-101` |
| 图像预处理 / 28x28 归一化 | 长边缩至 20px 贴到 28x28 白底画布并反色归一化 `(255-x)/255` | `imageprepare` | `mnist_learning/mnist_predict_func.py:104-139` |
| idx 文件 / MNIST 原始数据解析 | 大端 `>IIII`/`>B` struct 解包 gzip 的图像与标签文件 | `read_images` / `read_labels` / `extract_images` | `mnist_learning/mnist_data_read.py:16-56`、`Tutorial/introduction_0122/input_data.py:57-98` |
| one_hot 标签 | 类别标量转 10 维独热向量 | `dense_to_one_hot` | `Tutorial/introduction_0122/input_data.py:75-81` |
| 去噪自编码器 / AutoEncoder | 加性高斯噪声 + softplus 隐层 + 平方误差重构 | `AdditiveGaussianAutoencoder` | `Tutorial/AutoEncoder/auto-encoder.py:21-96` |
| Xavier 初始化 | `sqrt(6/(fan_in+fan_out))` 均匀分布初始化 | `xavier_init` | `Tutorial/AutoEncoder/auto-encoder.py:11-14` |
| CNN 可视化 / feature map 提取 | InceptionV3 指定层特征图切片绘制 | `extract_features` / `extract_features_batch` | `Tutorial/CNN-visible/test.py:46-89` |
| hypercolumn / 超列 | 多层特征图上采样到 299x299 后逐像素平均 | `extract_hypercolumn` | `Tutorial/CNN-visible/test.py:102-118` |
| 抽帧 / 关键帧提取 | 逐帧读取视频，每 `5*FPS` 帧落盘一张 `%06d.jpg` | 主循环 `nCount % int(5 * nFps) == 0` | `data_process/pre_work/extract_key_frame.py:26-40` |
| 挑图 / 图片筛选 | OpenCV 窗口按键 1/2/4/6/q 交互复制图片到 `selected/` | 主循环按键分支 | `data_process/pre_work/select_key_image.py:80-101` |
| 批量重命名 / 六位编号 | 目录内 `.jpg` 按序重命名为 `%06d.jpg` | `RenameFile` 脚本主循环（同名函数在 `data_process/pre_work/select_key_image.py:26-33`，辨析见下） | `data_process/pre_work/RenameFile.py:6-13` |
| 标注 / 打标签 / 画框 | 鼠标画矩形 + tkinter 弹窗输入类别，逐图生成 XML | `on_mouse` + `create_xml` | `data_process/generate_label.py:50-77`、`data_process/create_xml.py:29-72` |
| VOC XML / Pascal 标注 | `<annotation><object><bndbox>` 结构的目标检测标签文件 | `create_xml` 生成的元素树 | `data_process/create_xml.py:39-69` |
| trainval 划分 / 数据集切分 | `trainval_percent=0.8`、`train_percent=0.7` 随机抽样写 4 个 txt | `random.sample` 双层抽样 | `data_process/late_work/generate_trainval.py:10-42` |
| 断号检查 | 比对 XML 文件名与 `%06d` 期望序号找缺口 | `isLack` 主循环 | `data_process/late_work/isLack.py:5-13` |
| 票房爬虫 / 电影数据抓取 | requests 抓取 cbooo.cn 年度票房表并解析 HTML 表格 | `pachong.py` 主流程 | `Tutorial/the_way_to_tensorflow/pachong.py:4-48` |
| 类型映射（喜剧→xj 等） | 9 类中文电影类型到双字母缩写的字典 | `type_mapping` | `Tutorial/the_way_to_tensorflow/pachong.py:53-54` |
| MNIST 下载源 | 官方 idx 数据下载基地址（硬编码） | `SOURCE_URL` | `Tutorial/introduction_0122/input_data.py:33` |
| 模型保存 / restore | `tf.train.Saver` 将变量写入 `.ckpt` 三件套 | `saver.save` / `saver.restore` | `mnist_learning/mnist_train_model.py:90-104`、`mnist_learning/mnist_predict_func.py:85-97` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `mnist_train_model.py` 的训练循环（每步都 `train_step.run`） | `chapter_5_mnist_deep_train.py` 的训练循环（`train_step.run` 缩进在 `if i%100==0` 内） | 前者 20000 步全量训练；后者因缩进每 100 步仅训练 1 次，99% 的 batch 被丢弃 | `mnist_learning/mnist_train_model.py:97-102` vs `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:104-109` |
| 本地 `input_data.py` 的 `read_data_sets` | `tensorflow.contrib.learn` 的 `read_data_sets` | `Tutorial/introduction_0122/mnist_intro.py:1` 通配导入 contrib 版本，`Tutorial/introduction_0122/mnist_intro.py:11` 实际调用的是 contrib 实现；本地 `Tutorial/introduction_0122/input_data.py` 仅被 `import input_data`（`Tutorial/introduction_0122/mnist_intro.py:2`）引入但函数未被调用 | `Tutorial/introduction_0122/mnist_intro.py:1-11` |
| `mnist_data_read.py`（手工 struct 解析 idx） | `input_data.py`（gzip + numpy.frombuffer 解析 idx） | 前者不处理 gzip 压缩、输出 PNG 与 labels.txt；后者直接下载并解压为内存数组 | `mnist_learning/mnist_data_read.py:16-56` vs `Tutorial/introduction_0122/input_data.py:57-98` |
| `resize_image.py`（文件名） | `RenameFile.py`（文件名） | `resize_image.py` 实际做的是重命名而非缩放，与 `pre_work/RenameFile.py` 行为相同但位于 `data_process/` 根目录 | `data_process/resize_image.py:6-13` vs `data_process/pre_work/RenameFile.py:6-13` |
| `select_key_image.py` 的 `RenameFile`（函数） | `pre_work/RenameFile.py`（模块） | 前者是 `data_process/pre_work/select_key_image.py:26-33` 内定义的函数，后者是独立脚本；两者逻辑一致但无 import 关系 | `data_process/pre_work/select_key_image.py:26-33` vs `data_process/pre_work/RenameFile.py:6-13` |
| `generate_label.py`（批量标注循环） | `label_once_image.py`（单图标注） | 前者遍历目录、按 `6` 键保存 XML；后者只处理固定一张 `images/000050.jpg`，无 XML 落盘 | `data_process/generate_label.py:88-143` vs `data_process/label_once_image.py:9-88` |

## 3. 代码命名与枚举惯例

- **类别标签**：标注类别完全由人在 tkinter 弹窗（`get_text`，`data_process/generate_label.py:26-44`）中自由输入，源码中无预定义类别枚举；样例 XML 中出现 `car`（`data_process/xml/000001.xml` 的 `<name>`）。
- **文件命名**：图像与 XML 统一 `%06d` 六位十进制序号（如 `000001.xml`、`000025.jpg`），由 `RenameFile` 系脚本与 `data_process/pre_work/extract_key_frame.py:28` 的 `'%06d.jpg' % (nCount)` 生成。
- **电影类型缩写**：`type_mapping` 固定 9 键——`喜剧:xj`、`爱情:aq`、`动作:dz`、`科幻:kh`、`剧情:jq`、`奇幻:qh`、`动画:dh`、`惊悚:js`、`战争:zz`（`Tutorial/the_way_to_tensorflow/pachong.py:53-54`）。
- **checkpoint 命名**：训练侧固定写 `models/deep_model.ckpt`（`mnist_learning/mnist_train_model.py:104`），预测侧固定读同一路径（`mnist_learning/mnist_predict_func.py:97`），两者必须同 cwd 运行。
- **日志降噪**：5 个 TensorFlow 脚本统一在 import 后立即设 `os.environ['TF_CPP_MIN_LOG_LEVEL']`（值 `2` 或 `3`），详见 [配置手册](../contracts/configuration.md)。

## 4. 术语使用注意与阅读路径

- 本仓术语高度依赖 **TensorFlow 1.x 时代 API 语义**（`placeholder`/`Session`/`contrib`/`SaverDef.V1`）：任何术语对应的代码在 TF 2.x 下均不可直接运行，版本红线清单见 [构建与验证手册](../operations/dev-and-test.md) 与 [认知边界](../operations/boundary.md)。
- 同名不同物陷阱集中出现在「两份实现」：`GetImage` vs `img2array`、`get_text` 双副本、`read_data_sets` 双来源——查证时务必以本表第 2 节的对照锚点为准确认具体是哪一份。
- 检索建议：先在本表定位精确符号与 `路径:行号`，再跳转 [组件架构页](../architecture/index.md) 或 [业务流程页](../business/index.md) 读机制与调用树，最后 `Read` 源码复核。
