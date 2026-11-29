---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict_func.py, Tutorial/introduction_0122/save_model.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py, data_process/pre_work/extract_key_frame.py, data_process/pre_work/select_key_image.py, Tutorial/introduction_0122/input_data.py]
symbols: [read_data_sets, saver.save, to_csv, imwrite, saveXML, makedirs]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 部署产物、运行形态与磁盘目录契约

本仓**无部署形态**：没有 Dockerfile、CI/CD、服务进程、端口监听——`.wally/config.json` 的 `deploy.command/verify/rollback` 与 `it.*` 均为空且 `readiness: "pending"`（wally-init 初始化时已声明缺口）。运行形态 = 开发者在桌面环境逐脚本手工执行。

## 1. 构建资产清单

| 资产（`路径`） | 类型 | 说明 |
|---|---|---|
| 无任何构建配置 | — | `git ls-files` 中无 Dockerfile/Makefile/CI yaml/依赖清单 |
| `.wally/config.json` | SOP 配置 | `deploy`/`it` 四键全空、`readiness: "pending"`、`gaps` 记录「无真实入口与目标环境」「无测试入口」两项 |
| 已提交的二进制产物 | 数据资产 | `mnist_learning/models/*.ckpt.index/.meta`、`Tutorial/introduction_0122/save_model/*`、`data_process/xml/000001.xml`、`data_process/images/*.jpg`、`Tutorial/introduction_0122/test_num/*.png`、`mnist_learning/test_img/*.png`、`data_process/video_car.mp4`、`Tutorial/CNN-visible/image1.jpg`/`sample.jpg`、`Tutorial/the_way_to_tensorflow/moviespider.csv` |

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

```text
<脚本 cwd>/
├── mnist_learning/
│   ├── mnist_data/                    # read_data_sets 下载/解压（mnist_learning/mnist_train_model.py:28 首跑生成）
│   ├── models/
│   │   ├── deep_model.ckpt.index      # saver.save 产物（mnist_learning/mnist_train_model.py:104）
│   │   ├── deep_model.ckpt.meta
│   │   └── deep_model.ckpt.data-00000-of-00001   # data 文件未提交
│   └── test_img/                      # 预测输入（mnist_learning/mnist_predict.py:34 读；mnist_learning/mnist_data_read.py:34 写）
├── Tutorial/introduction_0122/
│   ├── mnist_data/                    # Tutorial/introduction_0122/mnist_intro.py:11 生成
│   ├── save_model/                    # Tutorial/introduction_0122/save_model.py:12 产物（V1 格式，已提交）
│   └── test_num/                      # GetImage 标注样例图（已提交）
├── Tutorial/the_way_to_tensorflow/
│   └── moviespider.csv                # Tutorial/the_way_to_tensorflow/pachong.py:48 覆盖写快照
├── Tutorial/AutoEncoder/
│   └── MNIST_data/                    # Tutorial/AutoEncoder/auto-encoder.py:110 生成
├── Tutorial/CNN-visible/
│   └── sample.jpg                     # extract_features_batch 落盘（test.py:88）
└── data_process/
    ├── xml/                           # data_process/generate_label.py:13 输出（path_save='xml/'）
    ├── images/                        # 标注输入样例（已提交）
    └── pre_work 下脚本另需：
        ├── E:/video/image/            # data_process/pre_work/extract_key_frame.py:7 外部盘符输出
        └── E:/track/image/selected/   # data_process/pre_work/select_key_image.py:16 外部盘符输出
```

约束要点：

- **cwd 绑定**：每个脚本的数据目录都相对其运行 cwd（详见 [配置手册](../contracts/configuration.md) 表 3）；换目录运行等于换一整套数据空间。
- **覆盖写语义**：`moviespider.csv`（`Tutorial/the_way_to_tensorflow/pachong.py:48`）、4 个 trainval txt（`data_process/late_work/generate_trainval.py:27-30`）、`labels.txt`（`mnist_learning/mnist_data_read.py:51`）均为覆盖写，无版本化。
- **幂等创建**：`data_process/pre_work/extract_key_frame.py:9-10` 的 `makedirs` 与 `data_process/pre_work/select_key_image.py:20-21` 的 `mkdir` 均先判存在。

## 3. 进程、设备与网络边界

| 边界类型 | 方向与介质 | 调用模块（`路径:行号`） | 约束 |
|---|---|---|---|
| 出向 HTTP（数据下载） | `http://yann.lecun.com/exdb/mnist/*` | `Tutorial/introduction_0122/input_data.py:44`（本地版，未挂载）；TF 内置同构（黑盒） | 无超时无重试 |
| 出向 HTTP（爬虫） | `http://www.cbooo.cn/year?year=2018` | `Tutorial/the_way_to_tensorflow/pachong.py:6` | 同上 |
| 出向 HTTP（模型权重） | Keras imagenet 权重源 | `Tutorial/CNN-visible/test.py:34`（`weights='imagenet'`） | 库内部行为（黑盒） |
| 入向设备 | 摄像头 `VideoCapture(0)` | `Tutorial/CNN-visible/test.py:16`（`test_opencv`，未挂载） | 需本地摄像头 |
| 入向设备 | 鼠标/键盘（cv2 窗口） | `data_process/generate_label.py:115`、`data_process/pre_work/select_key_image.py:79` | 需 GUI 桌面 |
| 出向 GUI | tkinter / PyQt5 / cv2.imshow / matplotlib | `data_process/generate_label.py:31`、`Tutorial/the_way_to_tensorflow/pyqt.py:5-7`、`mnist_learning/mnist_predict.py:49`、`Tutorial/AutoEncoder/auto-encoder.py:147` | 阻塞式弹窗 |
| 本地子进程 | **无**（全仓无 subprocess/os.system 调用） | — | — |
| 端口监听 | **无** | — | — |

## 4. 运行期状态与产物生命周期

| 产物 | 生成时机 | 消费方 | 失效条件 |
|---|---|---|---|
| `models/deep_model.ckpt` | 训练脚本跑完 20000 步（`mnist_learning/mnist_train_model.py:104`） | `mnist_learning/mnist_predict_func.py:97` | 网络结构变更或文件删除 |
| `mnist_data/` | 首次 `read_data_sets`（存在即跳过，`Tutorial/introduction_0122/input_data.py:41-44`） | 训练循环 | 手动删除后重新下载 |
| `xml/*.xml` | 标注按键 `6` 且有类别输入（`data_process/generate_label.py:129-130`） | trainval 划分（按文件名） | 重标注覆盖 |
| `selected/*.jpg` | 挑图按键 `1`（`data_process/pre_work/select_key_image.py:84`） | 人工 | 按键 `2` 撤销删除（`:66-68`） |
| `moviespider.csv` | 爬虫运行（`Tutorial/the_way_to_tensorflow/pachong.py:48`） | pandas 聚合 | 重跑覆盖 |

产物验证路径与命令见 [构建与验证手册](dev-and-test.md) §2 映射表；运行目录异常（路径不存在、无 GUI 崩溃）处置见 [错误码字典](../contracts/error-codes.md) 与 [排障 Runbook](runbook-and-observability.md)。
