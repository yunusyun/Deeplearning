---
kind: component
scope: data-processing-pipeline
status: draft
origin: generated
source_paths: [data_process/create_xml.py, data_process/generate_label.py, data_process/label_once_image.py, data_process/input_label.py, data_process/demo3.py, data_process/cut_video.py, data_process/resize_image.py, data_process/test-001.py, data_process/pre_work/extract_key_frame.py, data_process/pre_work/select_key_image.py, data_process/pre_work/RenameFile.py, data_process/late_work/generate_trainval.py, data_process/late_work/isLack.py, data_process/bishe-shixian/table2_1.py, data_process/bishe-shixian/tu2_7.py, data_process/bishe-shixian/tu2_13.py, data_process/readme.md]
symbols: [create_xml, saveXML, get_image_size, on_mouse, get_text, numFiles, CopyFile, RenameFile, drawing, trainval_percent]
upstream: [INDEX.md, architecture/index.md]
downstream: [business/wf-detection-dataset-build.md, business/domain-models/voc-xml-annotation.md, contracts/configuration.md]
---

# 视频目标检测数据集构建流水线（data_process · Data & Adapter + 交互标注 UI）

`data_process/` 围绕「视频 → 关键帧 → 筛选 → VOC XML 标注 → trainval 划分」组织 15 个独立脚本，按 `pre_work/`（前处理）、根目录（标注）、`late_work/`（后处理）、`bishe-shixian/`（毕设图表）分阶段。唯一的仓内真实调用边是 `generate_label.py` → `create_xml.py`；其余脚本相互独立、各自硬编码 Windows 绝对路径（`E:/`、`C:/`、`H:/`），不可移植是本组件最大特征。端到端流程见 [WF-02](../business/wf-detection-dataset-build.md)，XML 实体结构见 [VOC XML 标注模型](../business/domain-models/voc-xml-annotation.md)。

## 1. 流水线分层与目录职责

```mermaid
graph TB
    subgraph pre ["pre_work 前处理"]
        EF["extract_key_frame.py<br/>视频抽帧"]
        SK["select_key_image.py<br/>交互挑图"]
        RN["RenameFile.py<br/>批量重命名"]
    end
    subgraph label ["根目录标注层"]
        GL["generate_label.py<br/>鼠标画框+弹窗输类"]
        CX["create_xml.py<br/>XML 生成库"]
        IL["input_label.py / label_once_image.py"]
    end
    subgraph late ["late_work 后处理"]
        TV["generate_trainval.py<br/>数据集划分"]
        LK["isLack.py<br/>断号检查"]
    end
    subgraph misc ["辅助演示"]
        D3["demo3.py 交通标注模拟"]
        BS["bishe-shixian 毕设图表"]
        UT["resize_image / cut_video / test-001"]
    end
    EF --> RN
    RN --> SK
    SK --> GL
    GL --> CX
    GL --> TV
    TV --> LK
```

| 阶段 | 目录 / 文件 | 核心职责 | 关键源码锚点 |
|---|---|---|---|
| 前处理 | `data_process/pre_work/` | 抽帧、挑图、序号规整 | `data_process/pre_work/extract_key_frame.py:26-40` |
| 标注 | `data_process/generate_label.py` + `data_process/create_xml.py` | 交互画框 → VOC XML 落盘 | `data_process/generate_label.py:88-143` |
| 后处理 | `data_process/late_work/` | train/val/test 划分与断号审计 | `data_process/late_work/generate_trainval.py:19-42` |
| 图表演示 | `data_process/bishe-shixian/` | 毕设插图（ReLU 曲线、bbox 绘制、通道转换） | `data_process/bishe-shixian/table2_1.py:9-15` |

## 2. 核心符号表与调用边

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `data_process/create_xml.py` | `get_image_size` (`:6-9`)、`subElement` (`:11-13`)、`saveXML` (`:15-27`)、`create_xml` (`:29-72`) | 唯一被复用的库模块：ElementTree 建树 + minidom 缩进写盘 |
| `data_process/generate_label.py` | `numFiles` (`:15-20`)、`get_text` (`:26-44`)、`on_mouse` (`:50-77`)、主循环 (`:88-143`) | 批量标注 GUI：遍历目录、按键导航、松开左键弹窗输类 |
| `data_process/label_once_image.py` | `on_mouse` (`:44-71`)、单图循环 (`:80-88`) | `generate_label.py` 的单图裁剪版，无 XML 落盘 |
| `data_process/input_label.py` | `get_text` (`:7-26`) | 独立 tkinter 输入弹窗（`# -*- coding: cp936 -*-` 头，`:1`）；当前无调用方 |
| `data_process/pre_work/extract_key_frame.py` | 主循环 (`:26-40`) | `cv2.VideoCapture` 逐帧读，`nCount % int(5*nFps) == 0`（`:30`）每 5 秒落一张 `%06d.jpg` |
| `data_process/pre_work/select_key_image.py` | `RenameFile` (`:26-33`)、`numFiles` (`:36-41`)、`CopyFile` (`:45-46`)、按键循环 (`:80-101`) | 键 1 复制到 `selected/`、键 2 撤销上一次保存、键 4/6 翻页、q/Esc 退出 |
| `data_process/pre_work/RenameFile.py` | 主循环 (`:6-13`) | 目录内 `.jpg` 重命名为 `%06d.jpg` 递增序号 |
| `data_process/late_work/generate_trainval.py` | 抽样 (`:19-20`)、写文件 (`:33-42`) | 双层 `random.sample` 生成 4 个 txt |
| `data_process/late_work/isLack.py` | 主循环 (`:5-13`) | 文件名与 `%06d` 期望序号比对找缺口 |
| `data_process/demo3.py` | `drawing` (`:5-47`)、`class object` (`:49-54`)、7 个硬编码对象 (`:74-127`)、主循环 (`:137-169`) | 在交通视频上模拟车辆 ID/TYPE/WEIGHT 标注动画 |
| `data_process/bishe-shixian/table2_1.py` | `ReLU` (`:9-12`) | matplotlib 绘制 ReLU 激活函数曲线 |
| `data_process/bishe-shixian/tu2_7.py` | 主流程 (`:4-8`) | 在 `000001.jpg` 上画固定 bbox `(166,127)-(290,185)` |
| `data_process/bishe-shixian/tu2_13.py` | 主流程 (`:3-9`) | `cv2.COLOR_RGB2BGR` 通道交换显示 |
| `data_process/cut_video.py` | 主流程 (`:3-8`) | 读视频高宽到 `h`/`s` 后空 `print()`（半成品） |
| `data_process/resize_image.py` | 主循环 (`:6-13`) | 文件名与行为不符：做的是重命名 |
| `data_process/test-001.py` | 主流程 (`:11-12`) | 空壳脚本，仅 `print(len([]))` |

仓内真实 import 边仅一条：`data_process/generate_label.py:4` `from create_xml import create_xml, get_image_size`；`data_process/label_once_image.py:4`、`data_process/generate_label.py:5-6` 的 `input_label` / `select_key_image` import 均已注释停用。

## 3. 交互标注状态机（generate_label.py）

| 事件 / 按键 | 处理逻辑 | 状态副作用 | 源码锚点 |
|---|---|---|---|
| 鼠标左键按下 | 记录 `(ix1, iy1)`，`add_flag=True` | 开始画框 | `data_process/generate_label.py:55-58` |
| 左键按住拖动 | 白色实心矩形预览（`thickness=-1`） | 覆盖式预览 | `data_process/generate_label.py:60-64` |
| 左键松开 | 随机颜色描边框 + `get_text()` 弹窗输类 | `positions` 追加 4 个坐标、`text_class` 追加类别 | `data_process/generate_label.py:67-77` |
| 按键 `6`（下一张） | `item += 1`；仅当 `len(text_class) > 0` 时 `create_xml(...)` 落盘并清空两个累积列表 | 未标注图跳过不产 XML | `data_process/generate_label.py:127-136` |
| 按键 `4`（上一张） | `former_flag = 1`，外层回退 `item -= 1`（含 `<=0` 钳制） | 回看已标注图 | `data_process/generate_label.py:137-139`、`:92-97` |
| 按键 `q` / Esc | 双层循环 break | 退出 | `data_process/generate_label.py:125-126`、`:142-143` |

## 4. 关键阈值与陷阱

| 常量 / 规则 | 代码值 | 源码位置 | 陷阱说明 |
|---|---|---|---|
| 抽帧间隔 | `int(5 * nFps)` 帧（即 5 秒） | `data_process/pre_work/extract_key_frame.py:30` | 改间隔需同步理解 `nCount` 从 0 递增到 `nFrame` 的闭区间语义 |
| trainval 比例 | `trainval_percent=0.8`、`train_percent=0.7` | `data_process/late_work/generate_trainval.py:10-11` | 实际切分为 train 56% / val 24% / test 20%，与文件头注释「6:2:2」（`:4`）不一致 |
| 播放延迟 | `delay = int(1000/nFps)`，演示再减 8ms | `data_process/demo3.py:62`、`:168` | FPS 读取失败（`nFps=0`）时除零崩溃 |
| 撤销删除 | `os.remove(path_selected/image)` | `data_process/pre_work/select_key_image.py:66-68` | 键 2 撤销直接删文件，无确认 |
| 硬编码绝对路径 | `E:\deeplearning\...`、`E:/video`、`H:/workspace/...`、`C:/Users/yunxu/Desktop/...` | `data_process/generate_label.py:12`、`data_process/pre_work/extract_key_frame.py:4-5`、`data_process/late_work/isLack.py:3`、`data_process/demo3.py:56` | 任何机器上原样运行必然 FileNotFoundError，全量清单见 [配置手册](../contracts/configuration.md) |
| 断号检测步进 | `if name != num: i += 1` 后无条件 `i += 1` | `data_process/late_work/isLack.py:9-12` | 连续多号缺失时每次循环只推进 1，会漏报后续缺口 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

| 变更意图 | 必须联动的文件与动作 | 必跑验证 |
|---|---|---|
| 新增标注字段（如 `difficult` 置 1） | `data_process/create_xml.py:57-69` 的 object 循环加 `subElement`；核对下游 `generate_trainval.py` 只按文件名切分不受影响；更新 [VOC XML 实体页](../business/domain-models/voc-xml-annotation.md) 字段字典 | 用 `python -c "from create_xml import create_xml"` 冒烟后，人工打开 XML 检查缩进与编码 |
| 调整抽帧间隔或命名格式 | `data_process/pre_work/extract_key_frame.py:30-31` 的间隔与 `'%06d.jpg'`；`select_key_image.py` / `RenameFile.py` / `isLack.py` 均假设 `%06d` 序号，格式必须一致 | 重跑 `isLack.py` 确认无断号误报 |
| 修改 trainval 比例 | `data_process/late_work/generate_trainval.py:10-11` 两个比例常量；同步修正 `:4` 的注释避免误导 | 检查 4 个 txt 行数之和等于 XML 总数 |
| 把标注 UI 的弹窗输入换成预定义类别 | `data_process/generate_label.py:26-44`（`get_text`）与 `data_process/label_once_image.py:16-35` 是两份拷贝，需同步改或抽公共模块 | 手工跑一张图验证 `text_class` 非空路径 |
