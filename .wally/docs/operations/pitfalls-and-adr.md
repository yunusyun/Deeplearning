---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, mnist_learning/mnist_data_read.py, Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py, Tutorial/introduction_0122/mnist_intro.py, Tutorial/introduction_0122/input_data.py, Tutorial/introduction_0122/read_imgname.py, Tutorial/CNN-visible/test.py, data_process/resize_image.py, data_process/late_work/generate_trainval.py, data_process/late_work/isLack.py, data_process/demo3.py, data_process/input_label.py, data_process/test-001.py, data_process/cut_video.py, Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py]
symbols: [imageprepare, train_step, read_data_sets, img2array, test_opencv, tpye, nheigth]
upstream: [INDEX.md, contracts/error-codes.md]
downstream: [operations/boundary.md, architecture/mnist-cnn-engine.md]
---

# 关键架构决策（ADR）、高危雷区与存量死代码警示

## 1. 核心架构决策与工程约束（Key ADRs）

| 编号 | 决策主题 | 核心机制与源码锚点 | Agent 修改硬约束 |
|---|---|---|---|
| ADR-01 | 无包结构的平铺脚本仓库 | 36 个脚本近乎各自独立可执行，仅 3 条真实 import 边（`data_process/generate_label.py:4`→`create_xml`、`mnist_learning/mnist_predict.py:28`→`mnist_predict_func`、`Tutorial/introduction_0122/input_data.py:20`→`mnist_demo`） | 不要引入 `setup.py`/包层级重排；新增复用逻辑沿用「同目录平铺模块 + 显式 import」惯例 |
| ADR-02 | 训练/预测双脚本共享图定义（无共享模块） | `mnist_learning/mnist_train_model.py:55-80` 与 `mnist_learning/mnist_predict_func.py:57-82` 是两份手工保持同构的代码 | 改任一侧必须同步另一侧（详见 [引擎页共变清单](../architecture/mnist-cnn-engine.md)） |
| ADR-03 | 一切配置硬编码进源码 | 无配置文件/CLI 参数/环境变量读取（仅写 `TF_CPP_MIN_LOG_LEVEL`） | 新增可配置项需在 [配置手册](../contracts/configuration.md) 登记锚点 |
| ADR-04 | 二进制产物随仓提交 | ckpt/jpg/xml/csv/视频均入库（如 `mnist_learning/models/`、`data_process/video_car.mp4`） | 删除视为破坏快照语义；大文件治理需用户决策 |
| ADR-05 | Windows 单机环境假定 | 15+ 处 `E:/`、`C:/`、`H:/` 盘符与反斜杠路径（全表见 [配置手册](../contracts/configuration.md) 表 3） | 跨平台改造属批量重构，逐脚本改常量并回归 |

## 2. 修改高危雷区与隐式耦合表（Danger Zones）

| 高危位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改动作 |
|---|---|---|---|
| `Tutorial/the_way_to_tensorflow/chapter_5_mnist_deep_train.py:106-109` | `train_step.run` | **缩进陷阱**：训练调用嵌在 `if i%100==0` 内，20000 次迭代仅 200 次真实更新；`mnist_learning/mnist_train_model.py:102` 是正确对照 | 反缩进到 if 外；同步修 `:92-94` 的 ADAM 注释（实际 `GradientDescentOptimizer(1e-3)`，`:99`） |
| `mnist_learning/mnist_predict.py:37` | `pixel_value` | **预处理旁路**：直喂原始像素，跳过 `imageprepare` 的 28x28/反色归一化，预测系统性偏斜 | 改调 `imageprepare(path)`，并确认 Pillow `ANTIALIAS` 可用（`mnist_learning/mnist_predict_func.py:120`） |
| `mnist_learning/mnist_predict_func.py:117-118` | `nheigth` | **拼写陷阱**：最小高度保护赋给错误变量名 `nheigth`，`nheight` 保持 0 会导致 resize 异常 | 改正拼写并回归极扁图 |
| `mnist_learning/mnist_data_read.py:34` | 输出路径 | `'test_img\\'` 反斜杠仅在 Windows 合法 | 改 `os.path.join('test_img', ...)` |
| `mnist_learning/mnist_data_read.py:53` | `range(6000)` | 标签写出硬编码 6000，多于则 IndexError 少于则截断 | 改 `range(num_items)` |
| `data_process/late_work/generate_trainval.py:4` vs `:10-11` | 注释与代码 | 注释宣称 6:2:2，实际 56:24:20 | 以代码为准修注释；改比例同步验证三 txt 行数 |
| `data_process/late_work/isLack.py:9-12` | 断号步进 | 缺号时 `i += 1` 在 if 内 + 无条件 `i += 1`，连续缺号漏报 | 重写为 while 双指针或每次只比对一个期望号 |
| `data_process/demo3.py:53` 与 `:78` 等 | `tpye`/`type` | 类属性拼写 `tpye`，实例赋值动态建 `type` 属性——`object1.type = 'truck'`（`:78`）合法但类定义误导 | 统一拼写；不影响运行（动态属性生效） |
| `Tutorial/the_way_to_tensorflow/pachong.py:19-23` | `urls` 双重赋值 | for 循环 append 后被列表推导整体覆盖，看似冗余实为等值重算 | 删 `:19-21` 循环或 `:23` 推导之一 |
| `data_process/generate_label.py:129-135` | 空标注跳过 | 按 `6` 时 `text_class` 为空则不落盘也不清空 `positions`（清空在 if 内），连续拖框后跳图会残留坐标 | 跳过分支也应重置 `positions`，否则下张图首框坐标错乱 |

## 3. 存量死路径与历史兼容代码警示（Legacy / Unmounted Code Traps）

| 存量位置（`路径:行号`） | 符号 / 模块 | 真实状态 | 生效主入口 |
|---|---|---|---|
| `mnist_learning/mnist_predict_func.py:104-139` | `imageprepare` | **未挂载**：`mnist_learning/mnist_predict.py:28` 通配导入了它，但主流程 `:37` 用 `list(im.getdata())` 旁路 | 无（接通它正是修复项） |
| `Tutorial/introduction_0122/input_data.py:182-233` | 本地 `read_data_sets` | **未被调用**：`Tutorial/introduction_0122/mnist_intro.py:1` 通配导入 contrib 同名函数，`:11` 实际解析到 contrib；本地模块仅剩 `:2` 的副作用 import | TF 内置 `tensorflow.contrib.learn...mnist`（黑盒） |
| `Tutorial/introduction_0122/input_data.py:20` | `from mnist_demo import *` | 传递导入的 `GetImage` 在 `input_data.py` 内仅注释引用（`:223-231`） | 无 |
| `Tutorial/introduction_0122/read_imgname.py:6-37` | `img2array` | **无任何调用方**（`GetImage` 的变体实现） | `Tutorial/introduction_0122/mnist_demo.py:7` 的 `GetImage` |
| `Tutorial/introduction_0122/mnist_intro.py:48-66` | 注释掉的测试图代码 | 历史实验残留 | 无 |
| `Tutorial/CNN-visible/test.py:14-21` | `test_opencv` | 定义后主流程（`:121-126`）未调用 | 无 |
| `data_process/input_label.py:7-26` | `get_text` | 独立模块无调用方（`data_process/generate_label.py:5` 的 import 已注释）；`data_process/label_once_image.py:16-35` 有等价拷贝 | `data_process/generate_label.py:26` 内置版 |
| `data_process/test-001.py:11-12` | 主流程 | 空壳（`print(len([]))`） | 无 |
| `data_process/cut_video.py:5-8` | `h`/`s`/空 `print()` | 半成品：读帧高宽后输出空行 | 无 |
| `Tutorial/the_way_to_tensorflow/chapter_6_save_load_model.py` | 全文件 | 纯注释教学稿（仅 `:8` import 生效） | `Tutorial/introduction_0122/save_model.py:4-12` |
| `Tutorial/introduction_0122/Demo.py:5-81` | 大段注释 | 常量/op/Fetch 教学注释，仅 `:82-88` feed 演示生效 | `:82-88` |
| `mnist_learning/mnist_data_read.py` 顶层 | `read_images`/`read_labels` | 定义后无调用（需人工在解释器调用） | 无 |

## 4. 遗留风险与治理优先级建议

1. **高优先**：`chapter_5` 缩进缺陷与 `mnist_predict` 预处理旁路是仅有的两个「功能不达预期」级问题（见上表前两行）。
2. **中优先**：`data_process/generate_label.py:129-135` 的 positions 残留坐标问题会影响标注数据正确性。
3. **低优先**：拼写类（`nheigth`/`tpye`）、注释失真（trainval 比例、ADAM 注释）、死代码清理——不影响当前运行。
4. 任何修复后的人工验证路径见 [构建与验证手册](dev-and-test.md) 第 2 节映射表。
