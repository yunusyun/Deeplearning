---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, mnist_learning/mnist_data_read.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/introduction_0122/Demo.py, Tutorial/AutoEncoder/auto-encoder.py, Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py, data_process/generate_label.py, data_process/pre_work/extract_key_frame.py, data_process/late_work/generate_trainval.py, data_process/late_work/isLack.py, data_process/demo3.py, data_process/pre_work/select_key_image.py, data_process/resize_image.py, data_process/bishe-shixian/tu2_7.py]
symbols: [TF_CPP_MIN_LOG_LEVEL, SOURCE_URL, path_image, trainval_percent, url]
upstream: [INDEX.md, contracts/api-reference.md]
downstream: [operations/deployment-and-runtime.md, operations/runbook-and-observability.md]
---

# 配置项、环境变量与硬编码常量全集

本仓**没有配置文件与命令行参数**：唯一环境变量是 TF 日志级别，其余全部「配置」以字面量常量散落在各脚本顶部。改行为 = 改源码。本页 100% 覆盖业务源码中的 `environ` 写入点与全部影响移植性的硬编码路径/URL。入口清单见 [入向接口参考](api-reference.md)，异常触发关系见 [错误码字典](error-codes.md)。

## 1. 配置覆盖优先级链

```text
字面量常量（源码内） -> 无 CLI 参数 -> 无配置文件 -> 无环境变量覆盖（除 TF_CPP_MIN_LOG_LEVEL 仅控制日志）
```

不存在任何运行时覆盖机制；所有路径均相对脚本执行时的 cwd 解析。

## 2. 进程环境变量全集（100% 扫描 `getenv` / `environ`）

| 环境变量名 | 类型 | 代码写入值 | 写入时机 | 控制行为 | 写入锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `TF_CPP_MIN_LOG_LEVEL` | `str` | `'2'` | import 后立即 | 屏蔽 TF INFO/WARNING 日志 | `mnist_learning/mnist_train_model.py:26`、`mnist_learning/mnist_predict.py:31`、`Tutorial/introduction_0122/mnist_intro.py:7`、`Tutorial/introduction_0122/Demo.py:3` |
| `TF_CPP_MIN_LOG_LEVEL` | `str` | `'3'` | import 后立即 | 再屏蔽 ERROR 级（最静默） | `Tutorial/AutoEncoder/auto-encoder.py:8` |

业务源码中**无任何** `os.getenv`/`os.environ.get` 读取点（wally 工具链钩子 `.codebuddy/`、`.claude/`、`.cursor/`、`.codex/` 中的 `environ.get` 属开发辅助资产，不属于业务源码，见 [认知边界](../operations/boundary.md)）。

## 3. 硬编码路径与外部端点常量全表（影响可移植性的全部位置）

| 常量 | 值 | 位置（`路径:行号`） | 用途 | 跨平台问题 |
|---|---|---|---|---|
| `SOURCE_URL` | `http://yann.lecun.com/exdb/mnist/` | `Tutorial/introduction_0122/input_data.py:33` | MNIST 下载源 | 明文 HTTP；域名可用性属外部因素 |
| `url` | `http://www.cbooo.cn/year?year=2018` | `Tutorial/the_way_to_tensorflow/pachong.py:4` | 票房页 | 明文 HTTP |
| 训练数据目录 | `'mnist_data/'` | `mnist_learning/mnist_train_model.py:28`、`Tutorial/the_way_to_tensorflow/chapter_3_download.py:3`、`Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:4`、`Tutorial/introduction_0122/mnist_intro.py:11` | cwd 相对 | 需在各脚本目录运行 |
| 自编码器数据目录 | `"MNIST_data/"` | `Tutorial/AutoEncoder/auto-encoder.py:110` | cwd 相对 | 同上 |
| ckpt 写路径 | `'models/deep_model.ckpt'` | `mnist_learning/mnist_train_model.py:104` | cwd 相对 | — |
| ckpt 读路径 | `"models/deep_model.ckpt"` | `mnist_learning/mnist_predict_func.py:97` | cwd 相对 | 与写路径配对 |
| 教学 ckpt | `"save_model/model.ckpt"` | `Tutorial/introduction_0122/save_model.py:12` | cwd 相对 | — |
| 预测图 | `'test_img/5331.png'` | `mnist_learning/mnist_predict.py:34` | cwd 相对 | 文件不存在 |
| idx 导出路径 | `'test_img\\' + str(i) + '.png'` | `mnist_learning/mnist_data_read.py:34` | 反斜杠拼接 | 类 Unix 非法路径 |
| 标注图像目录 | `'E:\deeplearning\Image\pascal\JPEGImages\JPEGImages'` | `data_process/generate_label.py:12` | 输入 | Windows 盘符 + 未转义 `\I`/`\J`（`\d`、`\p` 等非转义序列） |
| 标注 XML 输出 | `'xml/'` | `data_process/generate_label.py:13` | cwd 相对 | — |
| 毕设读图 | `'E:\deeplearning\Image\pascal\JPEGImages\JPEGImages//000001.jpg'` | `data_process/bishe-shixian/tu2_7.py:4` | 输入 | 同上双斜杠混拼 |
| 抽帧视频 | `'E:/video'` + `'Standard_SCU7TL_2017-12-08_1715.001.mp4'` | `data_process/pre_work/extract_key_frame.py:4-5` | 输入 | Windows 盘符 |
| 挑图目录 | `'E:/track/image'` | `data_process/pre_work/select_key_image.py:15`、`data_process/test-001.py:1` | 输入 | Windows 盘符 |
| 重命名目录 | `'C:/Users/yunxu/Desktop/taotao/bag'` / `.../taotao/hat'` | `data_process/resize_image.py:4`、`data_process/pre_work/RenameFile.py:4` | 输入 | 个人桌面路径 |
| 演示视频 | `'C:\\Users\yunxu\\Desktop\\jtl\\1_2.avi'` | `data_process/demo3.py:56` | 输入 | 混用正反斜杠 |
| 视频属性演示 | `'C:/Users/yunxu/Desktop/Video_2018-05-02_135220.wmv'` | `data_process/cut_video.py:3` | 输入 | 个人桌面路径 |
| trainval 输入/输出 | `'E:/deeplearning/Image/2018-01-17/ImageXml'`、`'E:/deeplearning/Image/2018-01-17/'` | `data_process/late_work/generate_trainval.py:7-8` | 输入/输出 | Windows 盘符 |
| 断号检查目录 | `"H:/workspace/Image/2018-02-02/xml"` | `data_process/late_work/isLack.py:3` | 输入 | Windows 盘符 |
| 单图标注样例 | `'images/000050.jpg'` | `data_process/label_once_image.py:9` | 输入 | 仓库内存在（`data_process/images/000050.jpg`），但相对 cwd 需在 `data_process/` 运行 |
| CNN 可视化输入 | `'image1.jpg'` | `Tutorial/CNN-visible/test.py:121` | 输入 | 同目录资产已在仓 |
| CSV 输出 | `"moviespider.csv"` | `Tutorial/the_way_to_tensorflow/pachong.py:48` | cwd 相对 | 覆盖随仓快照 |

## 4. 算法超参数常量（训练行为开关）

| 常量 | 值 | 位置 | 说明 |
|---|---|---|---|
| 训练步数 | `20000` | `mnist_learning/mnist_train_model.py:94`、`Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:104` | 两处独立 |
| batch | `50` / `100` / `128` | `mnist_learning/mnist_train_model.py:95`、`Tutorial/introduction_0122/mnist_intro.py:36-37`、`Tutorial/AutoEncoder/auto-encoder.py:114` | 各脚本独立 |
| 学习率 | `1e-4`（Adam）/ `0.5`（GD）/ `1e-3`（GD）/ `0.001`（Adam） | `mnist_learning/mnist_train_model.py:85`、`Tutorial/introduction_0122/mnist_intro.py:30`、`Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:99`、`Tutorial/AutoEncoder/auto-encoder.py:124` | 互不影响 |
| 噪声系数 | `scale=0.1` | `Tutorial/AutoEncoder/auto-encoder.py:125` | 自编码器专属 |
| trainval 比例 | `0.8` / `0.7` | `data_process/late_work/generate_trainval.py:10-11` | 实际 56:24:20 |
| 抽帧间隔 | `5` 秒 | `data_process/pre_work/extract_key_frame.py:30` | `int(5*nFps)` 帧 |

## 5. 安全与凭据规则

本仓无凭据、无密钥、无登录态：两个出向端点均为无鉴权明文 HTTP（见上表），无任何 token/cookie 处理代码。个人路径（`C:/Users/yunxu/...`）已随仓公开，属历史遗留信息泄露面，重建环境时应视为需清理项。
