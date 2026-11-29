---
kind: workflow
scope: WF-02-detection-dataset-build
status: draft
origin: generated
source_paths: [data_process/pre_work/extract_key_frame.py, data_process/pre_work/RenameFile.py, data_process/pre_work/select_key_image.py, data_process/generate_label.py, data_process/create_xml.py, data_process/late_work/generate_trainval.py, data_process/late_work/isLack.py, data_process/resize_image.py]
symbols: [create_xml, on_mouse, get_text, numFiles, CopyFile, RenameFile, trainval_percent, random.sample]
upstream: [business/index.md]
downstream: [business/domain-models/voc-xml-annotation.md, architecture/data-processing-pipeline.md, contracts/configuration.md]
---

# WF-02 · 视频目标检测数据集构建流程

从交通监控视频到 VOC 格式训练集的六步人工流水线：抽帧 → 重命名 → 挑图 → 标注（画框+输类）→ 断号审计 → trainval 划分。每步独立脚本、人工按键驱动，产物按 `%06d` 序号贯穿全链。模块内部结构见 [数据流水线组件页](../architecture/data-processing-pipeline.md)，XML 字段字典见 [VOC XML 数据模型](domain-models/voc-xml-annotation.md)。

## 1. 符号级端到端执行调用树

```text
[步骤1 抽帧] python data_process/pre_work/extract_key_frame.py
data_process/pre_work/extract_key_frame.py:14 video = cv2.VideoCapture('E:/video/Standard_SCU7TL_2017-12-08_1715.001.mp4')
  ├─ :9-10 makedirs(video_save_path)                       # 'E:/video/image/'
  ├─ :16-19 nFrame/nFps = video.get(CAP_PROP_FRAME_COUNT/FPS); delay = int(1000/nFps)
  └─ :26-40 while nCount != nFrame:
        ├─ :27 ret, frame = video.read()
        ├─ [if nCount % int(5*nFps) == 0] :30-35 imwrite('%06d.jpg' % nCount) + imshow + waitKey(500)
        └─ :40 nCount += 1
      :43 video.release()

[步骤2 重命名] python data_process/pre_work/RenameFile.py 或 data_process/resize_image.py
data_process/pre_work/RenameFile.py:6-13 for file in os.listdir(path):
  └─ [if 后缀 .jpg] :9-10 os.rename(file, '%06d.jpg' % i); i += 1

[步骤3 挑图] python data_process/pre_work/select_key_image.py
data_process/pre_work/select_key_image.py:56-101 while item != total_image:
  ├─ :67-68 [if delete_flag] os.remove(selected/image)      # 键2 撤销
  ├─ :75-79 imread + imshow('Process')
  └─ :80-99 key = waitKey(0):
        ├─ 'q'/Esc -> 退出
        ├─ '1' :84-86 CopyFile(path_image, path_selected, image); item += 1
        ├─ '2' :88-90 former_flag=1; delete_flag=1           # 回退并删除上次保存
        ├─ '6' :92-93 item += 1                              # 跳过
        └─ '4' :95-96 former_flag=1                          # 回看不删

[步骤4 标注] python data_process/generate_label.py
data_process/generate_label.py:88-143 while item != total_image:
  ├─ :104-105 imread + temp = img.copy()
  ├─ :110-112 xml_name/xml_file/get_image_size(...)
  ├─ :114-115 namedWindow('image') + setMouseCallback(on_mouse)
  ├─ :117-139 while True:
  │     ├─ 鼠标拖框（on_mouse :50-77）-> positions += [ix1,iy1,ix2,iy2]; get_text() 弹窗 -> text_class += [类别]
  │     ├─ [key=='q'/27] :125-126 退出
  │     ├─ [key=='6'] :127-136 item += 1; [if len(text_class)>0] create_xml(image, nWidth, nHeigth, text_class, positions, xml_file); 清空累积
  │     └─ [key=='4'] :137-139 former_flag=1
  └─ :142-143 外层 q/Esc 退出
      data_process/create_xml.py:29-72 create_xml -> ET.Element('annotation') -> size/object 子树 -> saveXML(minidom 缩进写盘)

[步骤5 断号审计] python data_process/late_work/isLack.py
data_process/late_work/isLack.py:5-13 for file in os.listdir('H:/workspace/Image/2018-02-02/xml'):
  └─ [if splitext(file)[0] != '%06d' % i] :9-11 print('the lack num is : %d' % i); i += 1
                                                             # 无条件 i += 1 在 if 外（:12）

[步骤6 划分] python data_process/late_work/generate_trainval.py
data_process/late_work/generate_trainval.py:12-16 num=len(all_xml); tv=int(num*0.8); tr=int(tv*0.7)
  ├─ :19-20 trainval=random.sample(range(num), tv); train=random.sample(trainval, tr)
  ├─ :27-30 打开 VOC2007/ImageSets/Main/ 下 trainval/test/train/val 四个 txt
  └─ :33-42 [i in trainval] ftrainval+ftrain 或 fval; [else] ftest
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 代码（`路径:行号`） | 精确规则 / 阈值 | 分支行为 | 副作用 |
|---|---|---|---|---|
| 抽帧频率 | `data_process/pre_work/extract_key_frame.py:30` | `nCount % int(5*nFps) == 0` → 每 5 秒 1 帧 | 其余帧只读不写 | `image/` 目录新增 jpg |
| 抽帧预览阻塞 | `data_process/pre_work/extract_key_frame.py:32-34` | `imshow + waitKey(500)` 每张停 0.5 秒 | 无显示环境（无 GUI/SSH）抛 cv2.error | — |
| 挑图撤销 | `data_process/pre_work/select_key_image.py:66-68` | 键 2 仅当 `os.path.exists(selected/image)` 时删除 | 文件已不在则静默跳过 | 删除 selected/ 内文件 |
| 标注落盘门槛 | `data_process/generate_label.py:129` | `len(text_class) > 0` 才写 XML | 空标注图按 `6` 直接跳过无 XML | xml/ 目录新增文件 |
| 多目标支持 | `data_process/create_xml.py:53-69` | `range(len(class_name))` 逐个生成 `<object>`；`positions` 按 4 元组步进（`x += 4`） | 一图多框全量落盘 | — |
| 断号判定 | `data_process/late_work/isLack.py:9-12` | 文件名（去扩展名）与 `%06d % i` 字符串比对 | 缺号打印；连续缺号会漏报（步进缺陷） | 无写入 |
| 划分比例 | `data_process/late_work/generate_trainval.py:10-11` | `trainval_percent=0.8`、`train_percent=0.7` | 实际 train:val:test = 56:24:20，与 `:4` 注释「6:2:2」不符 | 4 个 txt 覆盖写 |
| 划分随机性 | `data_process/late_work/generate_trainval.py:19-20` | `random.sample` 无固定种子 | 每次运行划分不同，不可复现 | — |

## 3. 数据完整性校验状态机（序号连续性）

| 状态 | 判定 | 转移 | 锚点 |
|---|---|---|---|
| 期望序号 i | 循环变量从 1 递增 | 文件名匹配 → 继续；不匹配 → 打印缺口后 i+1 继续 | `data_process/late_work/isLack.py:8-12` |
| 正常收尾 | 遍历结束无打印 | 输出 `no error!!`（`data_process/late_work/isLack.py:13`） | — |
| 断号 | `name != num` | 打印 `the lack num is : N`，不中止 | `:10` |

## 4. 幂等、并发与异常补偿表

| 边界 / 故障场景 | 源码现状 | 风险与补偿 | 锚点 |
|---|---|---|---|
| 步骤2 重复运行 | 重命名从 `i=1` 重新计数 | 已规整目录再次运行会按 listdir 顺序重排，可能打乱既有对应关系 | `data_process/pre_work/RenameFile.py:5-13` |
| 标注中途退出 | 已保存 XML 保留，未保存丢失 | 无进度持久化；重启从目录头重遍历 | `data_process/generate_label.py:88` |
| `create_xml` 覆盖 | `saveXML` 以 `'w'` 模式打开 | 回看上一张再标注会覆盖旧 XML（合法重标场景） | `data_process/create_xml.py:26` |
| 划分重跑 | 4 个 txt 覆盖写 | 旧划分丢失；无种子不可复现 | `data_process/late_work/generate_trainval.py:27-30` |
| 并发标注 | 无锁 | 两进程同写 `xml/` 同名文件互相覆盖 | `data_process/create_xml.py:26` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **序号契约链**：`%06d` 命名出现在 `data_process/pre_work/extract_key_frame.py:28`、`data_process/pre_work/RenameFile.py:9`、`data_process/pre_work/select_key_image.py:30`、`data_process/late_work/isLack.py:8`、`data_process/late_work/generate_trainval.py:34`（按文件名切分）——改格式必须五处同步。
- **标注字段链**：`data_process/generate_label.py:130` 传参顺序 `(filename, width, heigth, class_name, positions, output)` 与 `data_process/create_xml.py:29` 形参一一对应；`positions` 必须是 `4×目标数` 扁平列表（`data_process/create_xml.py:64-68` 按 `x += 4` 步进）。
- **路径迁移链**：六个脚本各自硬编码盘符路径（见 [配置手册](../contracts/configuration.md) 表 3），迁移数据集需逐脚本改常量。
- 必跑验证：抽帧后 `ls image/ | head` 核对序号；标注后用 `isLack.py` 审计；划分后 `wc -l` 四个 txt 之和等于 XML 总数。
