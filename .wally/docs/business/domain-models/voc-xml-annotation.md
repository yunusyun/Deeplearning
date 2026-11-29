---
kind: domain-model
scope: voc-xml-annotation
status: draft
origin: generated
source_paths: [data_process/create_xml.py, data_process/generate_label.py, data_process/xml/000001.xml]
symbols: [create_xml, subElement, saveXML, get_image_size]
upstream: [business/domain-models/index.md]
downstream: [business/wf-detection-dataset-build.md, architecture/data-processing-pipeline.md]
---

# 实体：VOC XML 标注文件（annotation）

`data_process/create_xml.py` 生成的 Pascal VOC 风格目标检测标注。仓库样例 `data_process/xml/000001.xml` 已提交（720x480、单 `car` 目标），是唯一可核验的实例。

## 1. 实体结构树

```mermaid
graph TB
    ANN["annotation（根元素）"]
    ANN --> FOLDER["folder = AllImage（固定值）"]
    ANN --> FILENAME["filename = 对应 jpg 名"]
    ANN --> PATH["path = 空字符串"]
    ANN --> SRC["source > database = Unknown"]
    ANN --> SIZE["size > width / height / depth=3"]
    ANN --> SEG["segmented = 0"]
    ANN --> OBJ["object（每个目标一个）"]
    OBJ --> NAME["name = 人工输入类别"]
    OBJ --> POSE["pose = Unspecified"]
    OBJ --> TRUNC["truncated = 0"]
    OBJ --> DIFF["difficult = 0"]
    OBJ --> BND["bndbox > xmin / ymin / xmax / ymax"]
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / XML 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/写入源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `annotation/folder` | `str` | 固定 `"AllImage"` | 无校验，硬编码 | `data_process/create_xml.py:41` |
| `annotation/filename` | `str` | 必填 | 上游 jpg 文件名（含 `.jpg` 扩展名） | `data_process/create_xml.py:42`、调用侧 `data_process/generate_label.py:130` |
| `annotation/path` | `str` | 固定空串 `''` | 未写入真实路径 | `data_process/create_xml.py:43` |
| `annotation/source/database` | `str` | 固定 `"Unknown"` | — | `data_process/create_xml.py:44-46` |
| `annotation/size/width` | `str(int)` | 必填 | 来自 `PIL Image.open(...).size[0]` | `data_process/create_xml.py:49`、`data_process/create_xml.py:6-9` |
| `annotation/size/height` | `str(int)` | 必填 | 来自 `Image.size[1]` | `data_process/create_xml.py:50` |
| `annotation/size/depth` | `str(int)` | 固定 `"3"` | 假定 RGB；灰度图也写 3 | `data_process/create_xml.py:51` |
| `annotation/segmented` | `str(int)` | 固定 `"0"` | 无分割标注 | `data_process/create_xml.py:52` |
| `annotation/object/name` | `str` | 必填（每目标） | 人工在 tkinter 弹窗自由输入；样例值 `car` | `data_process/create_xml.py:58`、`data_process/generate_label.py:26-29` |
| `annotation/object/pose` | `str` | 固定 `"Unspecified"` | — | `data_process/create_xml.py:59` |
| `annotation/object/truncated` | `str(int)` | 固定 `"0"` | — | `data_process/create_xml.py:60` |
| `annotation/object/difficult` | `str(int)` | 固定 `"0"` | — | `data_process/create_xml.py:61` |
| `annotation/object/bndbox/xmin` | `str(int)` | 必填（每目标） | 鼠标按下点 x（`cv2` 窗口坐标，可能为负值无下界钳制） | `data_process/create_xml.py:64`、`data_process/generate_label.py:72` |
| `annotation/object/bndbox/ymin` | `str(int)` | 必填（每目标） | 鼠标按下点 y | `data_process/create_xml.py:65`、`data_process/generate_label.py:73` |
| `annotation/object/bndbox/xmax` | `str(int)` | 必填（每目标） | 鼠标松开点 x | `data_process/create_xml.py:66`、`data_process/generate_label.py:74` |
| `annotation/object/bndbox/ymax` | `str(int)` | 必填（每目标） | 鼠标松开点 y | `data_process/create_xml.py:67`、`data_process/generate_label.py:75` |

序列化细节：`saveXML`（`data_process/create_xml.py:15-27`）先 `ET.tostring` 再 `minidom.parseString` 重排，`writexml(f, "", "\t", "\n", encoding="utf-8")` 以 Tab 缩进 UTF-8 写盘；文件以 `'w'` 文本模式打开（覆盖写）。

## 3. Writer / Reader 归属矩阵

| 存储载体 | 路径模式 | 权威写入方（`路径:行号`） | 读取消费方 | 并发与原子性 |
|---|---|---|---|---|
| 磁盘 XML | `xml/<%06d>.xml`（`data_process/generate_label.py:13` 的 `path_save = 'xml/'`） | `create_xml`（`data_process/create_xml.py:29`，唯一入口 `data_process/generate_label.py:130`） | 仓内仅 `generate_trainval.py` 用**文件名**（不读内容）切分（`data_process/late_work/generate_trainval.py:12`）；内容级消费在仓外（目标检测训练框架，黑盒） | 无锁；同名覆盖写；单进程交互标注场景天然串行 |
| 仓库样例 | `data_process/xml/000001.xml` | 历史产物（已提交） | 文档核验样例 | 只读 |

## 4. 字段增删改共变清单（Schema Change Playbook）

| 变更 | 修改点（`路径:行号`） | 联动 |
|---|---|---|
| 新增 object 子字段 | `data_process/create_xml.py:57-69` 循环内 `subElement` | 更新本页字段字典与 [组件页](../../architecture/data-processing-pipeline.md) 符号表；下游 VOC 解析器兼容性未知需人工验证 |
| `bndbox` 改浮点 | `:64-67` 的 `str(position[...])` 去整型化 | `data_process/generate_label.py:72-75` 的 `int(ix1)` 同步；VOC 惯例是整型像素坐标，通常不应改 |
| 多目标顺序 | `positions` 扁平列表按鼠标操作先后排序（`x += 4` 步进，`data_process/create_xml.py:68`） | 与 `class_name` 下标 `j` 一一配对（`:58`）；两列表长度必须满足 `len(positions) == 4*len(class_name)`，上游 `on_mouse` 每次松键各 append 4/1 个元素天然满足（`data_process/generate_label.py:67-75`） |
| 文件命名规则 | `data_process/generate_label.py:110`（`splitext(image)[0] + '.xml'`） | 与 jpg 主键耦合，改名需同步 [WF-02 序号契约链](../wf-detection-dataset-build.md) |
