---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [mnist_learning/mnist_train_model.py, mnist_learning/mnist_predict.py, mnist_learning/mnist_predict_func.py, Tutorial/introduction_0122/input_data.py, Tutorial/the_way_to_tensorflow/pachong.py, data_process/generate_label.py, data_process/create_xml.py, data_process/pre_work/extract_key_frame.py, data_process/late_work/generate_trainval.py, Tutorial/AutoEncoder/auto-encoder.py]
symbols: [train_step, saver.save, saver.restore, predictint, maybe_download, extract_images, requests.get, create_xml, random.sample]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/wf-mnist-train-predict.md, business/wf-detection-dataset-build.md, business/wf-boxoffice-analysis.md]
---

# 主干调用链全景

本仓无跨线程/队列/子进程桥接（全仓无 `threading`/`subprocess` 代码）——所有链路都是单进程同步直线调用。四条主干链路如下，详细规则与阈值见对应业务页。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点 | 对应业务页 |
|---|---|---|---|---|---|
| CC-01 | MNIST 训练与持久化 | 同步批处理 | 训练主循环（`mnist_learning/mnist_train_model.py:94`） | `models/deep_model.ckpt`（`:104`） | [WF-01](../business/wf-mnist-train-predict.md) |
| CC-02 | MNIST 单图预测 | 同步 + GUI 阻塞 | `Image.open`（`mnist_learning/mnist_predict.py:35`） | cv2 窗口（`:49-50`） | [WF-01](../business/wf-mnist-train-predict.md) |
| CC-03 | 检测数据集标注链 | 同步 + 事件循环 | `os.listdir`（`data_process/generate_label.py:85`） | `xml/%06d.xml`（`data_process/create_xml.py:26-27`） | [WF-02](../business/wf-detection-dataset-build.md) |
| CC-04 | 票房采集分析 | 同步 + 网络 | `requests.get`（`Tutorial/the_way_to_tensorflow/pachong.py:6`） | `moviespider.csv` + matplotlib（`:48`、`:62-73`） | [WF-03](../business/wf-boxoffice-analysis.md) |

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### CC-01：MNIST 训练与持久化

```text
mnist_learning/mnist_train_model.py:28 read_data_sets('mnist_data/', one_hot=True)   # TF 内置
  ├─ [guard: 首跑] 库内 maybe_download 同构逻辑 -> 下载 4 个 .gz（本地参照实现 Tutorial/introduction_0122/input_data.py:36-49）
  ├─ :92 sess.run(global_variables_initializer)
  ├─ :94-102 loop(20000):
  │   ├─ :95-96 train/test.next_batch(50)
  │   ├─ [if i%100==0] :98-101 accuracy.eval(keep_prob=1.0) -> stdout 步进日志
  │   └─ :102 train_step.run(keep_prob=0.5)
  ├─ :104 saver.save(sess,'models/deep_model.ckpt') -> 三件套落盘
  └─ :107-108 accuracy.eval(全测试集) -> stdout 'Test accuracy'
```

### CC-02：MNIST 单图预测

```text
mnist_learning/mnist_predict.py:34-35 Image.open('test_img/5331.png').convert('L')  # FileNotFoundError 高危点
  ├─ :37 list(im.getdata())                                   # 旁路 imageprepare（缺陷）
  ├─ :39 predictint(pixel_value)
  │   ├─ mnist_learning/mnist_predict_func.py:95-96 tf.Session + init_op
  │   ├─ :97 [outbound] saver.restore(sess,'models/deep_model.ckpt')    # NotFoundError 高危点
  │   └─ :100-101 argmax(y_conv).eval(feed_dict={x:[imvalue],keep_prob:1.0})
  └─ :44-50 cv2.resize/namedWindow/putText/imshow/waitKey(0)            # GUI 阻塞终点
```

### CC-03：检测数据集标注链（事件循环核心段）

```text
data_process/generate_label.py:85-86 numFiles(path_image) + os.listdir
  └─ :88-143 while item != total_image:
        ├─ :104-105 cv2.imread + temp.copy
        ├─ :115 cv2.setMouseCallback('image', on_mouse, img)
        ├─ :50-77 on_mouse（事件驱动）:
        │   ├─ [LBUTTONDOWN] :55-58 add_flag=True; ix1,iy1
        │   ├─ [MOUSEMOVE+左键] :60-64 白色预览矩形
        │   └─ [LBUTTONUP] :67-77 描边 + get_text()(tkinter 阻塞弹窗) + positions+=4坐标
        ├─ :124 key = waitKey(50) & 0xFF
        ├─ [key=='6' 且 len(text_class)>0] :127-136 create_xml(image,nWidth,nHeigth,text_class,positions,xml_file)
        │     └─ data_process/create_xml.py:39-69 ElementTree 建树 -> :26-27 saveXML(minidom 写盘)
        ├─ [key=='4'] :137-139 回退上一张
        └─ [key=='q'/Esc] :125-126 双层退出
```

### CC-04：票房采集分析

```text
Tutorial/the_way_to_tensorflow/pachong.py:6 requests.get(url).content
  ├─ :7 BeautifulSoup(rawhtml,'html.parser')
  ├─ :11 [guard: 表格存在] find_all('table',{'id':'tbContent'})[0]   # IndexError 高危点
  ├─ :23-36 列表推导 x5 -> names/types/boxoffices/urls/pictures
  ├─ :39-48 DataFrame -> to_csv('moviespider.csv')                    # 覆盖快照
  ├─ :50 [中文键] groupby.agg(count/mean/sum) -> stdout
  ├─ :53-55 type_mapping.map()                                        # 缺键 -> NaN 静默丢类型
  └─ :57-73 SimHei 字体 -> 柱状图 + 饼图 -> plt.show() 阻塞
```

## 3. 跨进程 / 设备桥接表（Static-Jump Bridges）

本仓无 Thread/Queue/Subprocess 桥接。仅有的人机/设备边界：

| 投递方（`路径:行号`） | 桥接机制 | 接收端 | 载荷 |
|---|---|---|---|
| `data_process/generate_label.py:115` | cv2 鼠标事件回调 | `on_mouse`（`:50`） | `(event, x, y, flags, param)` |
| `data_process/generate_label.py:26-44` | tkinter mainloop | `go` 闭包 | Entry 文本字符串 |
| `Tutorial/CNN-visible/test.py:16` | cv2 摄像头（未挂载） | `test_opencv` 循环 | BGR 帧 |
| `mnist_learning/mnist_predict.py:49` | cv2 窗口事件 | `waitKey(0)` | 按键码 |

## 4. 链路风险热力图

| 链路 | 最脆弱节点 | 原因 | 详情 |
|---|---|---|---|
| CC-01 | 数据下载（`mnist_learning/mnist_train_model.py:28`） | 无超时重试，源站失效即断 | [下游契约](../integrations/downstream/mnist-data-source.md) |
| CC-02 | 输入预处理（`mnist_learning/mnist_predict.py:37`） | 旁路归一化，预测质量不达标 | [引擎页缺陷节](../architecture/mnist-cnn-engine.md) |
| CC-03 | 硬编码目录（`data_process/generate_label.py:12`） | Windows 盘符绑定 | [配置手册](../contracts/configuration.md) |
| CC-04 | HTML 结构假设（`Tutorial/the_way_to_tensorflow/pachong.py:11`） | 页面改版即崩 | [下游契约](../integrations/downstream/cbooo-cn.md) |
