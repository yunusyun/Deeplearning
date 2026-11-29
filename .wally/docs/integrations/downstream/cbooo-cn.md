---
kind: downstream-contract
scope: cbooo-cn
status: draft
origin: generated
source_paths: [Tutorial/the_way_to_tensorflow/pachong.py, Tutorial/the_way_to_tensorflow/moviespider.csv]
symbols: [requests.get, BeautifulSoup, find_all, type_mapping, to_csv, groupby]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [business/wf-boxoffice-analysis.md, contracts/error-codes.md, contracts/configuration.md]
---

# 下游出向契约：中国票房网（www.cbooo.cn）

`Tutorial/the_way_to_tensorflow/pachong.py` 是本仓唯一的 HTTP 出向爬虫：抓取 cbooo.cn 2018 年度票房表，BeautifulSoup 解析 HTML 表格后落盘 `moviespider.csv`（已随仓提交，含 2018 年真实数据快照），再做 pandas 聚合与 matplotlib 可视化。业务流程见 [WF-03](../../business/wf-boxoffice-analysis.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 封装文件 | `Tutorial/the_way_to_tensorflow/pachong.py`（顶层直写，无函数封装） | 全文件 74 行 |
| 底层传输 | `requests.get(url).content`（无 timeout、无 headers、无重试、无鉴权） | `Tutorial/the_way_to_tensorflow/pachong.py:1`、`:6` |
| 端点 | `url = 'http://www.cbooo.cn/year?year=2018'`（硬编码，明文 HTTP） | `Tutorial/the_way_to_tensorflow/pachong.py:4` |
| HTML 解析器 | `BeautifulSoup(rawhtml, 'html.parser')`（注释注明可换 lxml） | `Tutorial/the_way_to_tensorflow/pachong.py:7` |
| 目标表格定位 | `soup.find_all('table', {'id':'tbContent'})[0]` | `Tutorial/the_way_to_tensorflow/pachong.py:11` |
| 行遍历 | `movie2 = movie1.find_all('tr')`，数据行从 `movie2[1:]` 起（`[0]` 为表头行） | `Tutorial/the_way_to_tensorflow/pachong.py:15`、`:20` |
| 成功判定 | 无显式判定；`find_all` 空列表时 `[0]` 直接 IndexError | `Tutorial/the_way_to_tensorflow/pachong.py:11` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 调用方 | 说明 | 调用点锚点 |
|---|---|---|
| 人工执行 `python pachong.py` | 无任何仓内脚本 import 本文件；唯一触发方式是命令行直接运行 | `Tutorial/the_way_to_tensorflow/pachong.py:1-74` |

## 3. 出向请求字典与入向解包契约

### 3.1 请求（单次 GET）

| 请求要素 | 值 / 组装规则 | 组装行号 |
|---|---|---|
| 方法与 URL | `GET http://www.cbooo.cn/year?year=2018` | `Tutorial/the_way_to_tensorflow/pachong.py:4`、`:6` |
| Query 参数 | `year=2018` 已拼入 URL 字符串；改年份需改 `:4` 整个字面量 | `:4` |
| Headers / Cookie / Body | 均无 | `:6` |

### 3.2 响应（HTML 表格）→ 结构化字段解包表

| 下游返回结构（HTML 路径） | 本仓提取表达式 | 转换规则 | 落盘列名 | 解包行号 |
|---|---|---|---|---|
| `table#tbContent > tr > td[0] > a@href` | `tr.find_all('td')[0].a.get('href')` | 原样字符串（详情页 URL） | `url` | `Tutorial/the_way_to_tensorflow/pachong.py:21`、`:23` |
| `table#tbContent > tr > td[0] > img@src` | `tr.find_all('td')[0].img.get('src')` | 原样字符串（海报图 URL） | `picture` | `:27` |
| `table#tbContent > tr > td[0] > a@title` | `tr.find_all('td')[0].a.get('title')` | 原样字符串（中文片名） | `name` | `:30` |
| `table#tbContent > tr > td[1]` 文本 | `tr.find_all('td')[1].string` | 原样字符串（中文类型，如 `喜剧`） | `type` | `:33` |
| `table#tbContent > tr > td[2]` 文本 | `int(tr.find_all('td')[2].string)` | 强转 int（单位：万元） | `boxoffice` | `:36` |

列表推导重复实现说明：`:21` 的 for 循环 `urls.append(...)` 与 `:23` 的列表推导对 `urls` 赋值两次，后者覆盖前者，`urls` 最终以 `:23` 结果为准（同值，无行为差异）。

### 3.3 落盘与聚合

| 步骤 | 精确规则 | 锚点 |
|---|---|---|
| DataFrame 构造 | `pd.DataFrame({...}, columns=['name','type','boxoffice','url','picture'])` | `Tutorial/the_way_to_tensorflow/pachong.py:39-44` |
| 落盘 | `df.to_csv("moviespider.csv", encoding="utf-8")`（cwd 相对路径，覆盖写） | `:48` |
| 聚合 | `df.groupby('type').agg({'boxoffice':["count","mean","sum"]})`（结果未赋值仅回显） | `:50` |
| 类型映射 | `df['type'] = df['type'].map(type_mapping)`，9 键字典（`喜剧:xj`…`战争:zz`）；**映射后原中文类型丢失** | `:53-55` |
| 中文字体 | `plt.rcParams['font.sans-serif']=['SimHei']` + `axes.unicode_minus=False`（SimHei 为 Windows 字体） | `:58-59` |
| 可视化 | 柱状图（`:60-67`，按类型平均票房）与饼图（`:71-73`，`autopct='%1.2f%%'`） | `:60-73` |

## 4. 数据快照与错误面

- **已提交快照**：`Tutorial/the_way_to_tensorflow/moviespider.csv` 首行为 `name,type,boxoffice,url,picture`，样例行 `前任3：再见前任,喜剧,162801,http://www.cbooo.cn/m/663359,...`（中文类型为映射**前**的原始数据）。
- **错误面（无 try/except，全部原样上抛）**：

| 异常 | 触发条件 | 位置 |
|---|---|---|
| `requests.exceptions.ConnectionError` / `Timeout` | 网络不可达（无 timeout 参数时为连接级失败） | `Tutorial/the_way_to_tensorflow/pachong.py:6` |
| `IndexError: list index out of range` | 页面结构变化导致 `find_all('table', ...)` 返回空 | `:11` |
| `KeyError` | `type_mapping` 不含新类型（如 `悬疑`）时 `map` 后产生 NaN，`groupby` 行为改变但不抛错；`td[1].string` 为 None 时 `.string` 链式取值抛 AttributeError | `:53-55`、`:33` |

错误处置全表见 [错误码字典](../../contracts/error-codes.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

| 变更意图 | 联动修改点 | 必跑验证 |
|---|---|---|
| 换抓取年份 | `Tutorial/the_way_to_tensorflow/pachong.py:4` 的 URL 字面量；确认当年表格 `id=tbContent` 结构未变 | 重跑后比对 `moviespider.csv` 行数 |
| 新增电影类型 | `:53-54` `type_mapping` 补键；`moviespider.csv` 是映射前快照不受影响 | `df['type'].isnull().sum() == 0` |
| 网络容错 | `:6` 加 `timeout=` 与 try/except；结构断言 `len(movie1) > 0` | 断网场景验证降级路径 |
| 跨平台字体 | `:58` 的 `SimHei` 在 macOS/Linux 需换字体（如 `PingFang SC`/`WenQuanYi`），否则中文标签显示为方块 | 目测柱状图标签 | 
