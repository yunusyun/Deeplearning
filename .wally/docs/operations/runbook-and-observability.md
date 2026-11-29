---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py, data_process/late_work/generate_trainval.py, data_process/late_work/isLack.py, Tutorial/CNN-visible/test.py, data_process/pre_work/extract_key_frame.py]
symbols: [train_accuracy, Test accuracy, Now process, the lack num, Successfully downloaded, print]
upstream: [INDEX.md, contracts/error-codes.md]
downstream: [operations/pitfalls-and-adr.md, contracts/configuration.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本仓无日志框架、无指标系统、无健康检查——**唯一可观测信号是 stdout `print` 与交互窗口状态**。下表穷尽全部诊断信号，配合 [错误码字典](../contracts/error-codes.md) 使用。

## 1. 诊断信号读取入口表（stdout 信号全集）

| 信号类别 | 精确输出格式 | 产出位置（`路径:行号`） | 诊断含义 |
|---|---|---|---|
| 训练步进准确率 | `step %d, training accuracy: %g` + 前置时间戳行 | `mnist_learning/mnist_train_model.py:100-101` | 准确率不升 → 数据/学习率问题 |
| 训练最终准确率 | `Test accuracy: %g` | `mnist_learning/mnist_train_model.py:107-108` | 正常 CNN 约 0.99 |
| ckpt 落盘确认 | `model saved in file: <path>` | `mnist_learning/mnist_train_model.py:105` | 无此行 = 训练未完成 |
| softmax 训练结果 | 准确率 float + b 向量 | `Tutorial/introduction_0122/mnist_intro.py:45-46` | 约 0.9x |
| chapter_5 步进 | `step %d, training accuracy %g` | `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:108` | 注意该脚本缩进缺陷（见雷区） |
| 下载成功 | `Successfully downloaded <file> <size> bytes.` | `Tutorial/introduction_0122/input_data.py:48` | 数据源连通性 |
| 解压进度 | `Extracting <file>` | `Tutorial/introduction_0122/input_data.py:59`、`:86` | — |
| 自编码器损失 | `Epoch: NNNN cost= X.XXXXXXXXX` | `Tutorial/AutoEncoder/auto-encoder.py:139` | cost 不降 → scale/lr 配置 |
| InceptionV3 预测 | `Predicted: [...]` | `Tutorial/CNN-visible/test.py:40` | 权重加载成功 |
| 层参数错误提示 | `layer number error. <实际>,<请求>` | `Tutorial/CNN-visible/test.py:66` | filters 超过该层通道数 |
| 标注进度 | `Now process: <img> Processing:xx.xx%` | `data_process/generate_label.py:102`、`data_process/pre_work/select_key_image.py:74` | 交互卡死看此行是否推进 |
| 标注坐标回显 | positions/text_class 两个列表 | `data_process/generate_label.py:76-77` | 松开左键后应各 +4/+1 元素 |
| XML 落盘确认 | `<img> file saved to ---> <xml>` | `data_process/generate_label.py:131` | 无此行 = 空标注跳过 |
| 断号报告 | `the lack num is : %d` / `no error!!` | `data_process/late_work/isLack.py:10`、`:13` | 序号完整性 |
| 划分规模 | `train size: N / val size: N / test size: N` | `data_process/late_work/generate_trainval.py:23-25` | 三者之和应等于 XML 总数 |
| 抽帧进度 | 帧号整数行 | `data_process/pre_work/extract_key_frame.py:35` | — |
| 预测结果 | 像素列表 + 数字 + `The number is: N` | `mnist_learning/mnist_predict.py:38-43` | — |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：训练脚本报 `ImportError: No module named tensorflow` / `cannot import name ...`

```text
1. 确认解释器为 Python 3.x 且安装 TensorFlow 1.x（代码用 tf.placeholder/tf.Session，mnist_learning/mnist_train_model.py:30-33）
   ├─ TF 2.x -> AttributeError: module 'tensorflow' has no attribute 'placeholder'
   │    修复：pip install 'tensorflow<2' 或加 tf.compat.v1 适配层
   └─ 无网络 -> 数据下载段（:28）也会失败，属另一独立故障
2. contrib 相关（Tutorial/introduction_0122/mnist_intro.py:1 的 tensorflow.contrib）-> TF ≥1.15 移除 contrib 前的最后版本可用
```

### 症状 B：`python mnist_predict.py` 崩溃

```text
1. FileNotFoundError: test_img/5331.png
   └─ 硬编码文件不存在（mnist_learning/mnist_predict.py:34）-> 放置 28x28 灰度图并改路径
2. NotFoundError (models/deep_model.ckpt)
   └─ 未先训练 -> cd mnist_learning && python mnist_train_model.py
3. InvalidArgumentError: 维度不匹配
   └─ 输入非 784 维（未走 imageprepare，mnist_learning/mnist_predict.py:37）-> 接入 imageprepare（mnist_learning/mnist_predict_func.py:104）
4. 预测数字恒错（不崩溃）
   └─ 白底黑字未反色 -> 同上第 3 步，(255-x)/255 归一化缺失
```

### 症状 C：标注 GUI 无响应或异常

```text
1. cv2.error: 不能创建窗口 -> 无显示环境（SSH）-> 需桌面会话
2. FileNotFoundError: os.listdir(path_image)（data_process/generate_label.py:85）
   └─ E:\deeplearning\... 硬编码目录（:12）-> 改常量为本机目录
3. tkinter 窗口不弹出 -> 检查 LBUTTONUP 是否触发 get_text（:65-71）
4. 按 6 后无 'file saved to' 输出
   └─ text_class 为空（:129）-> 属正常跳过；若已输类仍无输出，检查 create_xml import（:4）
```

### 症状 D：`python pachong.py` 崩溃或图表异常

```text
1. IndexError at find_all(...)[0]（Tutorial/the_way_to_tensorflow/pachong.py:11）-> 页面结构变化或被反爬 -> 核对 table#tbContent
2. requests.exceptions.* -> 网络不通 -> 无重试机制，重跑即可
3. 中文标签变方块 -> SimHei 字体缺失（:58）-> 换本机字体
4. 某类型从图中消失 -> type_mapping 缺键产生 NaN（:55）-> 补字典
```

### 症状 E：trainval 划分结果可疑

```text
1. 三 txt 行数之和 != XML 总数 -> 检查 data_process/late_work/generate_trainval.py:33-42 的分支（in trainval 判断在 for 循环内逐 i 判定）
2. 与注释的 6:2:2 不符 -> 注释错误，实际 56:24:20（:4 vs :10-11），以代码为准
3. 重复运行结果不同 -> random.sample 无种子（:19-20）-> 需要复现时自行固定 random.seed
```

## 3. 健康检查与巡检清单（人工执行）

| 检查项 | 方法 | 期望 | 失败处置 |
|---|---|---|---|
| MNIST 数据就绪 | `ls mnist_learning/mnist_data/` | 4 个 `.gz`（或解压后 idx 文件） | 重跑训练触发下载 |
| ckpt 有效 | `ls mnist_learning/models/` | `.index` + `.meta` + data 三件套 | 重训 |
| XML 序号完整 | 跑 `isLack.py`（改路径后） | 输出 `no error!!` | 按打印缺口补标 |
| CSV 快照完好 | `head -1 Tutorial/the_way_to_tensorflow/moviespider.csv` | 表头 `name,type,boxoffice,url,picture` | 从 git 恢复 |
| 依赖可用 | `python -c "import tensorflow, cv2, PIL, requests, pandas, matplotlib"` | 无 ImportError | 按版本约束重装 |

## 4. 升级迁移排障（TF 2.x / 新版依赖）

```text
目标：把脚本迁到现代依赖栈
1. TF 2.x 适配 -> tf.compat.v1.disable_eager_execution() 或重写为 Keras
   ├─ 必改点：全部 placeholder/Session 代码（锚点见 [系统架构](../overview/system-architecture.md) §3）
   ├─ contrib 依赖（Tutorial/introduction_0122/mnist_intro.py:1）无 compat 层 -> 必须换内置 input_data 或本地拷贝
   └─ 验证路径按 [构建与验证手册](dev-and-test.md) §2 逐模块执行
2. Pillow 10+ -> Image.ANTIALIAS 换 Image.LANCZOS（mnist_learning/mnist_predict_func.py:120/:129）
3. scipy >=1.3 -> sp.misc.imresize 换 PIL/skimage resize（Tutorial/CNN-visible/test.py:116）
```

迁移属批量重构：每改一处按 [雷区页共变清单](pitfalls-and-adr.md) 联动核对，完成后按第 3 节巡检清单全量体检。
