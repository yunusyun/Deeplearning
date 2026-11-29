---
kind: workflow
scope: WF-03-boxoffice-analysis
status: draft
origin: generated
source_paths: [Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/the_way_to_tensorflow/moviespider.csv]
symbols: [requests.get, BeautifulSoup, type_mapping, to_csv, groupby, agg]
upstream: [business/index.md]
downstream: [integrations/downstream/cbooo-cn.md, contracts/error-codes.md, contracts/configuration.md]
---

# WF-03 · 2018 年度电影票房采集与分析流程

单脚本完成的「抓取 → 解析 → 落盘 → 聚合 → 可视化」数据小闭环，产出已提交的 `moviespider.csv` 快照。出向 HTTP 字典契约与 HTML 解包字段全表见 [cbooo.cn 下游契约](../integrations/downstream/cbooo-cn.md)，本页聚焦编排与聚合规则；类型映射等术语对照见 [术语表](../overview/glossary.md)，异常处置见 [错误码字典](../contracts/error-codes.md)。

## 1. 符号级端到端执行调用树

```text
python Tutorial/the_way_to_tensorflow/pachong.py
Tutorial/the_way_to_tensorflow/pachong.py:4 url = 'http://www.cbooo.cn/year?year=2018'
  ├─ :6 rawhtml = requests.get(url).content                 # 无 timeout/headers
  ├─ :7 soup = BeautifulSoup(rawhtml, 'html.parser')
  ├─ :11 movie1 = soup.find_all('table', {'id':'tbContent'})[0]
  ├─ :15 movie2 = movie1.find_all('tr')                     # [0]=表头，数据从 [1:]
  ├─ :19-36 列表推导抽取五列:
  │     ├─ :23 urls  = td[0].a.get('href')                  # :19-21 的 append 循环被此行覆盖（等值）
  │     ├─ :27 pictures = td[0].img.get('src')
  │     ├─ :30 names  = td[0].a.get('title')
  │     ├─ :33 types  = td[1].string
  │     └─ :36 boxoffices = int(td[2].string)
  ├─ :39-44 df = pd.DataFrame({'name','url','type','boxoffice','picture'}, columns=[name,type,boxoffice,url,picture])
  ├─ :48 df.to_csv("moviespider.csv", encoding="utf-8")     # 覆盖写 cwd
  ├─ :50 df.groupby('type').agg({'boxoffice': ["count","mean","sum"]})   # 仅回显未保存
  ├─ :53-55 type_mapping 9 键中文->缩写; df['type'] = df['type'].map(type_mapping)
  ├─ :57-67 柱状图: SimHei 字体 -> data = df['boxoffice'].groupby(df['type']).mean() -> data.plot(kind='bar') -> plt.show()
  └─ :70-73 饼图: data.plot.pie(autopct='%1.2f%%') -> plt.show()
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 代码（`路径:行号`） | 精确规则 / 阈值 | 分支行为 | 副作用 |
|---|---|---|---|---|
| 表格定位 | `Tutorial/the_way_to_tensorflow/pachong.py:11` | `find_all('table', {'id':'tbContent'})[0]` | 空列表直接 IndexError 中止 | 无 |
| 行过滤 | `Tutorial/the_way_to_tensorflow/pachong.py:20-23` | `movie2[1:]` 跳过表头 | — | — |
| 票房类型 | `:36` | `int(tr.find_all('td')[2].string)` | 非数字文本抛 ValueError | — |
| 类型映射 | `:53-55` | 固定 9 键：喜剧/爱情/动作/科幻/剧情/奇幻/动画/惊悚/战争 | 字典外类型变 NaN（`map` 缺省），groupby 时被丢弃 | 原中文类型在内存中丢失 |
| 聚合口径 | `:50` | `count`/`mean`/`sum` 三聚合，单位万元 | 结果仅打印，`type_mapping` 前执行（中文键分组） | — |
| 可视化口径 | `:61-62` | 按**缩写后**类型求 `mean`，`kind='bar', stacked=True` | 饼图复用同一 `data`（均值饼图，语义有歧义但代码如此） | 弹窗阻塞 |
| 中文字体 | `:58-59` | `SimHei` + `axes.unicode_minus=False` | 非 Windows 字体缺失时中文标签渲染为方块 | — |

## 3. 落盘快照契约

| 产物 | 路径 | 内容特征 | 写入方 |
|---|---|---|---|
| `moviespider.csv` | `Tutorial/the_way_to_tensorflow/moviespider.csv`（随仓提交） | 首行 `name,type,boxoffice,url,picture`；`type` 列为映射**前**中文（如 `喜剧`）；`boxoffice` 整数（万元） | `Tutorial/the_way_to_tensorflow/pachong.py:48`（重跑覆盖） |

重跑脚本会用映射无关的原始抓取覆盖快照，但**随后**才在内存中做 `type_mapping`——因此快照文件结构稳定，不受映射字典修改影响。

## 4. 幂等、并发与异常补偿表

| 边界 / 故障场景 | 源码现状 | 影响 | 锚点 |
|---|---|---|---|
| 下游结构改版 | 无重试/降级 | IndexError 中止，已有 CSV 保留（未到 `:48`） | `Tutorial/the_way_to_tensorflow/pachong.py:11` |
| 网络失败 | 无 try/except | `requests` 异常上抛，无部分写盘 | `:6` |
| 重复运行 | CSV 覆盖写 | 快照被最新抓取覆盖（数据漂移风险） | `:48` |
| 新类型电影 | `map` 产生 NaN | 静默从聚合与图中消失 | `:55` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改年份/改站点**：`:4` URL 与 `:11` 表格 id、`:23-36` 的 td 列索引三处联动；下游契约页同步。
- **改聚合口径**：`:50`（中文键聚合）与 `:61`（缩写键均值）是两个独立聚合点，修改需明确各自分组键时序（映射发生在 `:55`，两聚合之间）。
- **快照分析专用**：只读 `moviespider.csv` 做分析时应绕过 `:4-48` 抓取段，直接 `pd.read_csv`，避免重跑覆盖快照。
- 必跑验证：`python pachong.py` 后 `head -3 moviespider.csv` 与随仓快照首三行（`前任3：再见前任` 等）比对结构一致性。
