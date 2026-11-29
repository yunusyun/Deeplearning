---
kind: mapping
scope: topology-and-mapping
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, mnist_learning/mnist_data_read.py, Tutorial/introduction_0122/input_data.py, Tutorial/introduction_0122/mnist_demo.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py, data_process/create_xml.py, data_process/pre_work/extract_key_frame.py]
symbols: [predictint, read_data_sets, maybe_download, GetImage, requests.get, create_xml, VideoCapture]
upstream: [integrations/index.md]
downstream: [integrations/downstream/mnist-data-source.md, integrations/downstream/cbooo-cn.md, business/wf-mnist-train-predict.md, business/wf-boxoffice-analysis.md, business/wf-detection-dataset-build.md]
---

# 上下游参数组装与字段映射矩阵

本仓无 API 网关式编排：出向调用全部内联在各独立脚本主流程中。本页按「入口 → 转换 → 出向/落盘」展开全部真实数据映射，杜绝三明治夹心盲区。两个外部下游的完整字典契约见 [MNIST 数据源](downstream/mnist-data-source.md) 与 [cbooo.cn](downstream/cbooo-cn.md)。

## 1. 上游入口 → 出向/落盘扇出顺序表（Fan-Out Sequence）

| 上游入口（脚本执行） | 主编排代码（`路径:行号`） | 按序调用的出向/落盘链 | 短路规则 |
|---|---|---|---|
| `python mnist_train_model.py` | `mnist_learning/mnist_train_model.py:92-108` | 1. `read_data_sets('mnist_data/')`（`:28`，TF 内置下载）→ 2. 循环 `next_batch(50)`（`:95-96`）→ 3. `saver.save('models/deep_model.ckpt')`（`:104`） | 下载失败即中止；训练无早停 |
| `python mnist_predict.py` | `mnist_learning/mnist_predict.py:34-50` | 1. `Image.open('test_img/5331.png')`（`:34-35`）→ 2. `list(im.getdata())`（`:37`）→ 3. `predictint(pixel_value)`（`:39`，restore ckpt）→ 4. `cv2.imshow`（`:49`） | 任一步 FileNotFoundError/维度错误即崩 |
| `python mnist_data_read.py`（函数需手工调用） | `mnist_learning/mnist_data_read.py:16-56` | 1. `open(filename,'rb')` 读 idx → 2. `struct.unpack_from` 逐像素 → 3. `image.save('test_img\\N.png')`（`:34`）/ `labels.txt`（`:51-56`） | 非 idx 输入 magic 不校验，静默乱解 |
| `python mnist_intro.py` | `Tutorial/introduction_0122/mnist_intro.py:10-46` | 1. `os.path.exists` 检查（`:10`）→ 2. `read_data_sets('mnist_data/')`（`:11`，contrib 版）→ 3. `sess.run` 训练 5000 步（`:36-38`） | 文件存在检查只针对 cwd 的 `train-images-idx3-ubyte.gz` |
| `python pachong.py` | `Tutorial/the_way_to_tensorflow/pachong.py:4-73` | 1. `requests.get`（`:6`）→ 2. BeautifulSoup 解析（`:7-36`）→ 3. `to_csv('moviespider.csv')`（`:48`）→ 4. `groupby` 聚合（`:50`）→ 5. matplotlib 柱状/饼图（`:60-73`） | HTML 结构变化即 IndexError 中止 |
| `python generate_label.py` | `data_process/generate_label.py:88-143` | 1. `numFiles` 计数（`:85`）→ 2. `cv2.imread` 逐图（`:104`）→ 3. 鼠标回调累积 `positions`/`text_class`（`:50-77`）→ 4. `create_xml` 落盘（`:130`） | `text_class` 为空则按 `6` 跳过不产 XML（`:129`） |
| `python extract_key_frame.py` | `data_process/pre_work/extract_key_frame.py:26-40` | 1. `makedirs`（`:9-10`）→ 2. `VideoCapture` 逐帧（`:27`）→ 3. 每 5 秒 `imwrite('%06d.jpg')`（`:30-31`） | 帧读尽（`nCount == nFrame`）退出 |

## 2. 核心场景字段级映射矩阵（Field-Level Mapping）

### 场景 A：MNIST 预测入参 → 计算图 feed

| 上游入参（类型） | 转换/校验逻辑 | 目标下游与符号 | 下游精确 Key/Shape | 组装锚点 |
|---|---|---|---|---|
| PNG 文件路径（`str`，硬编码 `'test_img/5331.png'`） | `Image.open(path).convert('L')` 转灰度 | `mnist_predict_func.predictint` | — | `mnist_learning/mnist_predict.py:34-35` |
| 灰度像素列表（`list[int]`，长度=宽×高） | **未走 `imageprepare` 归一化**（缺陷，见 [引擎页](../architecture/mnist-cnn-engine.md)）；直接作为 `imvalue` | `tf.placeholder x` | `[None, 784]`——非 28x28 输入直接不匹配 | `mnist_learning/mnist_predict.py:37-39`、`mnist_learning/mnist_predict_func.py:39` |
| dropout 保留率 | 预测固定 `keep_prob: 1.0` | `tf.placeholder keep_prob` | `float32` 标量 | `mnist_learning/mnist_predict_func.py:76`、`:101` |
| ckpt 权重 | `saver.restore(sess, "models/deep_model.ckpt")` 覆盖初始化值 | 变量集 `W_conv1…b_fc2` | 与训练图逐 shape 相等 | `mnist_learning/mnist_predict_func.py:97` |

参考实现（当前未挂载）：`imageprepare` 把任意尺寸灰度图映射为 784 维向量——长边缩 20px、`ImageFilter.SHARPEN`、28x28 白底居中 `paste`、`(255-x)*1.0/255.0` 反色归一（`mnist_learning/mnist_predict_func.py:109-138`）。

### 场景 B：idx 文件字节流 → 训练数组

| 上游数据（字节偏移） | 转换逻辑 | 目标结构 | 锚点 |
|---|---|---|---|
| 图像文件头 0-15 字节 | `_read32` 大端解包 `magic/num/rows/cols`，magic 必须 2051 | `ndarray[N,28,28,1]` | `Tutorial/introduction_0122/input_data.py:52-72` |
| 图像像素体 | `numpy.frombuffer(uint8).reshape(...)`；`dataset.__init__` 内 `*1.0/255.0`（float32 时） | `[0,1]` 归一数组 | `Tutorial/introduction_0122/input_data.py:69-71`、`:129-132` |
| 标签文件头 0-7 字节 | magic 必须 2049 | `ndarray[N]` 或 one_hot `ndarray[N,10]` | `Tutorial/introduction_0122/input_data.py:84-98` |
| 训练集头部 5000 条 | 切片为 validation，余下为 train | `DataSets.train/validation/test` | `Tutorial/introduction_0122/input_data.py:199`、`:213-216` |
| PNG 文件名（`mnist_demo` 路径） | `int(filename.strip().split('/')[1][0])` 取首字符 → one_hot 位置 | `GetImage` 返回 `(value[N,28,28,1], label[N,10])` | `Tutorial/introduction_0122/mnist_demo.py:37-43` |

### 场景 C：HTML 表格 → CSV 列（cbooo.cn）

| 上游 HTML 路径 | 转换逻辑 | 下游 CSV 列 | 锚点 |
|---|---|---|---|
| `td[0]/a@title` | 原样 | `name`（中文片名） | `Tutorial/the_way_to_tensorflow/pachong.py:30` |
| `td[1]` 文本 | `type_mapping.map()` 后缩写（快照文件保留映射前中文） | `type` | `:33`、`:53-55` |
| `td[2]` 文本 | `int()` 强转（万元） | `boxoffice` | `:36` |
| `td[0]/a@href`、`td[0]/img@src` | 原样 | `url`、`picture` | `:23`、`:27` |

### 场景 D：鼠标事件 → VOC XML 字段（generate_label）

| 上游事件（类型） | 转换逻辑 | 下游 XML 键路径 | 组装锚点 |
|---|---|---|---|
| LBUTTONDOWN `(x,y)` | 存 `ix1,iy1` | `annotation/object/bndbox/xmin,ymin` | `data_process/generate_label.py:55-58`、`:72-75` |
| LBUTTONUP `(x,y)` | `int()` 截断后 append | `annotation/object/bndbox/xmax,ymax` | `:67-75` |
| tkinter Entry 文本 | `text_class.append(entry.get())` | `annotation/object/name` | `:26-29`、`data_process/create_xml.py:58` |
| `Image.open` 尺寸 | `get_image_size` 返回 `(w,h)` | `annotation/size/width,height` | `data_process/create_xml.py:6-9`、`:49-50` |

## 3. 通用字典拼装模式与共变修改清单（Co-Change Checklist）

- **路径即配置**：全部出向/落盘目标均为 cwd 相对路径或硬编码绝对路径（`models/`、`mnist_data/`、`xml/`、`selected/`、`save_model/`、`test_img\`），无环境变量注入点——迁移运行目录即断链，全量清单见 [配置手册](../contracts/configuration.md)。
- **无身份注入**：两个网络下游均无鉴权头/签名/Cookie 注入逻辑，改动鉴权需求需在 `Tutorial/introduction_0122/input_data.py:44` 与 `Tutorial/the_way_to_tensorflow/pachong.py:6` 两处传输调用点各自扩展。
- **修改任一映射时**：同步核对 [术语表](../overview/glossary.md) 的命名惯例（`%06d` 序号、`type_mapping` 键集）与对应 WF 页（[WF-01](../business/wf-mnist-train-predict.md)、[WF-02](../business/wf-detection-dataset-build.md)、[WF-03](../business/wf-boxoffice-analysis.md)）的调用树。

## 4. 未挂载映射与负向清单（诚实边界）

| 疑似映射 | 实际状态 | 依据锚点 |
|---|---|---|
| `imageprepare`（784 维归一化）→ 预测 feed | **未接线**：`mnist_learning/mnist_predict.py:37` 直喂原始像素 | 修复方案见 [MNIST 引擎页](../architecture/mnist-cnn-engine.md) §4 |
| 本地 `read_data_sets` → 下载链 | **未挂载**：实际生效的是 `tensorflow.contrib` 内置实现 | `Tutorial/introduction_0122/mnist_intro.py:1-11` |
| `GetImage` → 训练输入 | **仅注释引用**：`input_data.py` 内对其调用全部处于注释块 | `Tutorial/introduction_0122/input_data.py:223-231` |
| `test_opencv`（摄像头）→ 可视化主链 | **未调用**：主流程不含该函数 | `Tutorial/CNN-visible/test.py:121-126` |

本仓**不存在**的映射类型：API 网关字段透传、消息队列载荷转换、ORM 字段映射——遇到此类需求描述时先确认是否指上述真实链路之一，不得臆造（纪律见 [认知边界](../operations/boundary.md)）。
