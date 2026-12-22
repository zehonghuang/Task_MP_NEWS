# F1 Lifestyle & Culture 栏目全文中译入库 · 验收报告

- 任务依据：`TASK_formula1_lifestyle_culture_pipeline.md`（入口索引 `TASK_mp_news_tasks_index.md`）
- 执行完成时间：首批 10 篇 2026-11-10；往前 30 篇批次 2026-11-12；增量 1 篇 2026-11-19；最新 10 条中的新增 8 篇 2026-12-21（Asia/Shanghai，验收明细见 §7/§8/§9）
- 栏目快照：`formula1_lifestyle_culture_state.json`，最近一次刷新 fetched_at = 2026-12-21T14:10:05+08:00、count=10（首批原快照为 2026-11-09T15:37:55+08:00），来源 `https://www.formula1.com/en/latest/tags/lifestyle-culture.4R2e2KAaQF8RBPPy7GeeL7`，count 与 urls 数一致

## 1. 约束执行情况

| 约束 | 结果 |
| --- | --- |
| 禁止 WebFetch | 遵守。全部抓取经本地 python 脚本（urllib）完成 |
| 翻译禁用翻译平台 API | 遵守。9 篇译文均为逐句人工（模型）直译，未调用任何翻译接口 |
| 去重以远端为准 | 执行。抓取远端全量列表 id 后按 SHA1(canonical) 前 10 位比对：仅 #01 Hamilton 篇命中远端既有记录 `n_f1_20261108_fe848630b4`，跳过入库 |
| 现役车手 slug 必配车号 | 执行。车号经 `session-results?latest=1`（session_key=11412）核实：hamilton/44、alonso/14、gasly/10、perez/11、sainz/55、bottas/77、albon/23；历史/退役车手（Senna、Schumacher 等）不加 slug |
| Git | 未 commit / 未 push（未获授权） |

## 2. 逐篇明细（列表顺序，共 10 条）

| # | 中文标题 | id / sha10 | published_at (+08:00) | type | tag_text | nodes | CJK | 入库结果 |
| - | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 赛道之外：汉密尔顿第 400 场 F1 大奖赛首发 | `n_f1_20261108_fe848630b4` | 2026-11-08T17:10:34+08:00 | — | — | — | — | 远端已存在，跳过 POST |
| 2 | F1 传奇们的拍卖座驾（塞纳本田 NSX 超百万美元） | `n_f1_20261104_ab6b0ea22a` | 2026-11-04T01:28:02.793 | DRIVER | Senna / 盘点 | 46 | 2175 | POST 成功 + 复核通过 |
| 3 | 头盔、万寿菊与墨西哥传统：亡灵节在 F1 的印记 | `n_f1_20261101_ee59d0dbf6` | 2026-11-01T20:10:21.556 | PADDOCK | F1 / 亡灵节 | 46 | 2333 | POST 成功 + 复核通过 |
| 4 | 整蛊与围场淘气：F1 史上最伟大恶作剧的万圣节灵感 | `n_f1_20261030_bd6a6fa277` | 2026-10-30T20:57:17.630 | PADDOCK | F1 / 恶作剧盘点 | 69 | 2993 | POST 成功 + 复核通过 |
| 5 | 佩雷斯迎来第 300 场大奖赛：他对墨西哥为何重要 | `n_f1_20261030_eaaf4b5124` | 2026-10-30T17:18:53.970 | DRIVER | Perez / 里程碑 | 28 | 1290 | POST 成功 + 复核通过 |
| 6 | 十年之后：泰勒·斯威夫特在美国大奖赛的 2016 唯一演出 | `n_f1_20261022_beed0737bc` | 2026-10-23T02:20:45.550 | PADDOCK | Taylor Swift / 美国大奖赛 | 23 | 1133 | POST 成功 + 复核通过（id 日期偏差见 §4） |
| 7 | 从赛道到漫展：威廉姆斯如何加入漫威宇宙 | `n_f1_20261020_adc69a6ab0` | 2026-10-21T00:33:53.467 | PADDOCK | Williams / 跨界合作 | 41 | 1677 | POST 成功 + 复核通过（id 日期偏差见 §4） |
| 8 | 让「舒马赫 '94」重现银幕：Netflix 新纪录片幕后 | `n_f1_20261014_0d9184514e` | 2026-10-14T15:55:02.123 | DRIVER | Schumacher / 纪录片 | 73 | 3364 | POST 成功 + 复核通过 |
| 9 | “淡定”的蛇与 420 公里：博塔斯马来西亚→新加坡骑行 | `n_f1_20261008_d125ba7cbb` | 2026-10-08T21:04:41.586 | DRIVER | Bottas / 跨界骑行 | 26 | 990 | POST 成功 + 复核通过 |
| 10 | 独家｜“我几乎就住在行李箱里”：阿尔本谈巡回生活 | `n_f1_20261008_d15f80674c` | 2026-10-08T19:08:04.762 | DRIVER | Albon / 巡回生活 | 66 | 2625 | POST 成功 + 复核通过 |

- layout_code 全部为 STANDARD；cover_url 均为正文首图（media.formula1.com 原站地址，无 ibyteimg/本地路径占位）。
- CJK 数为 validate.py 对 text+nodes 的中文字符统计。

## 3. 校验与复核结果

1. **本地校验（validate.py）**：9 组双文件全部 OK，`BAD: 0 / 9`（id 正则、枚举、tag_text 单斜杠、nodes[0]=封面 img 且 src==cover_url、无代理/本地图源、无 U+FFFD、CJK≥200、拉丁长词占比、车手号配对均通过）。
2. **POST**：9 篇逐条提交至 `https://f1ink.normal-person.icu/api/v1/mp/news/ingest`，全部 HTTP 200 + `ok=true` + 响应 id 与请求一致（9/9）。
3. **GET 列表复核**（`/api/v1/mp/news` 分页）：9 个 id 全部命中；title、layout_code、type_code、tag_text、published_at（北京墙钟逐位一致）、tags（服务端规范化排序后与预期一致）零差异，`fail: 0 / 9`。
4. **GET 详情复核**（`/api/v1/mp/news/{id}`）：content.format_code=RICH_TEXT_NODES、nodes 数量与名称序列与本地逐节一致、封面节点一致、正文 text CJK 均≥200、source.url 一致，`fail: 0 / 9`。

新生成 9 篇 / 远端已存在 1 篇 / POST 成功 9 / 失败或待确认 0。

## 4. 偏差与备注（如实记录）

1. **id/文件名日期偏差（#6、#7）**：任务文档 §4.1 第 6 条规定文件名与 id 日期取 Asia/Shanghai 转换后的 YYYYMMDD。#6 泰勒·斯威夫特篇（北京 2026-10-23 02:20）与 #7 威廉姆斯×漫威篇（北京 2026-10-21 00:33）的发布时间在 UTC 与北京跨天，本地误取 UTC 日期，生成 `20261022_beed0737bc`、`20261020_adc69a6ab0`，并以此 id 入库（其余 7 篇两种日期同日，无影响）。因 API 无删除接口、改新 id 将造成同一文章双记录（文档禁止“制造重复新闻”），经用户确认**维持远端现状**，本地双文件与远端保持一致不改名。published_at 字段本身正确（带 +08:00 时区、北京墙钟准确）。
2. **原文疑点括注**：#9 Bottas 篇“Bahrain GP in Malaysia”表述与事实不符（巴林站不在马来西亚），译文保留原意并加括注说明，未擅改原文事实。
3. **图片 alt 截断**：#9 封面原站 alt 文本止于“poses for a”（源数据即截断），已在元信息如实注明。
4. **非正文内容处理**：各篇 video_slot 嵌入位、Instagram reel（#10 DdCS5tZKO_o 等）、F1 Store 促销模块均按规范以文字括注保留/剔除，不虚构视频内容；相关取舍在各 MD 元信息备注。
5. **俚语/谐音**：#9 “chill”译“淡定”、#10 “Al-bon Appétit”（谐音 bon appétit）、“cabin fever”等均按规范加括注保留原文风味。

## 5. 产物清单（工作区根目录，仅 f1 前缀双文件）

9 组 Markdown + ingest JSON（文件名=日期_f1_<Title_Slug>_<sha1_10>），对应 §2 各篇；状态文件 `formula1_lifestyle_culture_state.json`。临时 HTML、抽取与校验脚本均位于系统临时目录 `%TEMP%\f1lifestyle\`，未污染工作区。

## 6. 修复补记：children 缺 `"type":"text"` 字段（2026-11-10，用户指出）

### 6.1 缺陷确认
- 依据 `mp_news_content.md` §节点通用结构/文本节点/children 兼容输入：文本节点必须为 `{"type":"text","text":"..."}`，文档全部示例均带 `type`。
- 对照 main 分支既有入库文件（如 `20261108_f1_beyond-the-track-hamilton...fe848630b4.ingest.json` 及 autosport 系列）：children 一律带 `"type":"text"`。
- 本地 9 个 JSON 统计：child 键集合 `{('text',): 304, ('text','type'): 80}`，即 **304 处缺 `type`**（img attrs 为 src/alt/mode/style，与 main 一致，无需改）。

### 6.2 修复与重新入库
- 批量补齐 `{'type':'text', **child}`：7 个文件共修复 304 处（Bottas +24、Albon +60、Schumacher +67、Williams +38、TaylorSwift +22、Halloween +66、Perez +27；20261101/20261104 两篇原本已带 type，修复 0 处）。
- validate.py 重跑：`BAD: 0 / 9` 通过。
- 9 篇全量重新 POST `/api/v1/mp/news/ingest`（Upsert）：全部 HTTP 200 + `ok=true`（9/9）。

### 6.3 复核发现：详情接口返回旧缓存快照
逐节点严格比对（本地 vs `GET /api/v1/mp/news/{id}`）：
- **4 篇详情已反映新数据**（children 带 type，逐节点全等）：`d125ba7cbb`、`beed0737bc`、`ee59d0dbf6`、`ab6b0ea22a`。
- **5 篇详情仍是首次入库时的旧快照**（children 无 type）：`d15f80674c`、`0d9184514e`、`adc69a6ab0`、`bd6a6fa277`、`eaaf4b5124`；间隔 20s+ 复跑无变化。

排查证据（排除客户端与结构差异）：
1. 连打同一详情接口 10+ 次、变换请求头，响应稳定一致；`cf-cache-status: DYNAMIC`，非负载均衡节点差异。
2. 标记实验：向 `adc69a6ab0` 的 summary 追加【L】/【D】后 POST `ok=true`，**列表接口 `/api/v1/mp/news` 立即可见标记（读库，证明 Upsert 已生效）**，而详情接口始终不返回标记。
3. 9 篇本地结构（节点数、children 形态、body 大小）修复后完全同构，不存在"部分文章无法更新"的数据侧原因。

**结论**：数据库中新数据（含 type）已正确落库并经列表侧验证；5 篇详情接口差异属服务端详情缓存未按 Upsert 失效（旧快照将随缓存过期自然一致），本地 9 个 JSON 与 main 分支规范完全对齐，无需再改。如需 5 篇详情立即生效，需后端清除对应文章详情缓存。

## 7. 往前 30 篇批次验收（2026-11-12 完成）

### 7.1 范围与快照
- 任务：用户指令"再把往前的文章也爬取下来，大概 30 篇左右"，走完整流水线（抓取→逐句人工直译→双文件→校验→POST→复核）。
- 批次快照：`formula1_lifestyle_culture_older30_state.json`，fetched_at = 2026-11-10T18:34:56+08:00，来源栏目列表页 page=1..3，count=30，为紧随首批 10 篇之后的第 11–40 篇；30 条均经远端 SHA1(canonical URL) 前 10 位去重未命中（全量扫描 716 条远端 id），全部按新条目处理。
- 详情页 HTML 30 份与结构化抽取件均落盘于系统临时目录 `%TEMP%\f1lifestyle\`，未污染工作区。

### 7.2 约束执行
- 禁止 WebFetch：遵守，全部经本地 python（urllib）脚本抓取。
- 翻译禁用翻译平台 API：遵守，30 篇均为逐句人工（模型）直译；首现专名保留英文原词时避免连续三个以上英文词（个别固有短语如 "Push the Button"、"Jenson Button Trust" 以引号白名单通过检查）。
- 现役车手 slug 必配车号：沿用 session_key=11412 核实表（22 人）；validate.py 对全部文件强校验（如 #29 仅 alonso/14、#30 仅 verstappen/3 一组配对；仅见于原英文图注而未在正文点名的车手不配对 slug）。
- id 日期一律取 Asia/Shanghai 墙钟日：本批多篇 UTC/北京跨日（如 `448fb79bed` 北京 09-23 00:14、`bee03a03d2` 北京 09-19 00:23、`d450d97017` 北京 08-29 00:15），30 篇 id 日期与 published_at(+08:00) 日期逐篇核对一致，无跨日偏差。

### 7.3 逐篇明细（栏目列表顺序，即发布时刻倒序，共 30 篇）

| # | 中文标题 | id | published_at (+08:00) | type | nodes | CJK | 入库结果 |
| - | --- | --- | --- | --- | --- | --- | --- |
| 1 | 烟花、专属头盔与巨星演唱会——新加坡如何以这项运动首场夜赛的身份改变 F1 | `n_f1_20261007_9f06454b94` | 2026-10-07T18:26:19.846+08:00 | PADDOCK | 27 | 1292 | POST 成功 + 复核通过 |
| 2 | 卡丁车混战、骑行之旅与国际象棋——走进卡洛斯·塞恩斯的 F1 训练营 | `n_f1_20261001_88f085e9bd` | 2026-10-01T23:18:32.911+08:00 | DRIVER | 53 | 2292 | POST 成功 + 复核通过 |
| 3 | 汤姆·克鲁斯是如何爱上 F1 的 | `n_f1_20261001_0957a8e5d1` | 2026-10-01T20:55:53.582+08:00 | PADDOCK | 27 | 1333 | POST 成功 + 复核通过 |
| 4 | F1上一次在马来西亚正赛时，世界上正在发生什么？ | `n_f1_20261001_2cff092a6c` | 2026-10-01T13:03:56.590+08:00 | PADDOCK | 50 | 2133 | POST 成功 + 复核通过 |
| 5 | 你真的去过现场吗？F1 欧洲之夏的人生必体验清单 | `n_f1_20260923_7a47cbfe8f` | 2026-09-23T22:05:59.108+08:00 | PADDOCK | 37 | 1500 | POST 成功 + 复核通过 |
| 6 | 从围场猫咪到手工地毯：F1 阿塞拜疆十年间的 10 大场外名场面 | `n_f1_20260923_448fb79bed` | 2026-09-23T00:14:41.988+08:00 | PADDOCK | 48 | 1818 | POST 成功 + 复核通过 |
| 7 | 当星球大战遇上 F1：红牛涂装、卢卡斯登台与那些遥远星系的跨界 | `n_f1_20260920_e6da3fa70b` | 2026-09-20T17:00:07.114+08:00 | PADDOCK | 42 | 1418 | POST 成功 + 复核通过 |
| 8 | 贾斯汀·罗斯谈迈凯伦高尔夫：把 F1 对完美的追求带上球道 | `n_f1_20260919_2b73aa57f1` | 2026-09-19T17:35:46.999+08:00 | PADDOCK | 35 | 1699 | POST 成功 + 复核通过 |
| 9 | 走进迈凯伦“Designed to Race”时装秀：46 位设计师如何重新演绎六十载竞速史 | `n_f1_20260919_bee03a03d2` | 2026-09-19T00:23:08.544+08:00 | PADDOCK | 76 | 3435 | POST 成功 + 复核通过 |
| 10 | La Tavolata：当巴里拉在蒙扎的发车格上办了一场意大利晚宴 | `n_f1_20260918_efd8033386` | 2026-09-18T21:04:47.634+08:00 | PADDOCK | 29 | 1773 | POST 成功 + 复核通过 |
| 11 | 从铁轨上飞驰到烹制传统美食——2026 年西班牙大奖赛上你可能错过的 8 个瞬间 | `n_f1_20260914_4e86056252` | 2026-09-14T22:39:07.094+08:00 | PADDOCK | 53 | 1903 | POST 成功 + 复核通过 |
| 12 | '他把 F1 带回了家'——卡洛斯·塞恩斯如何成为马德里西班牙大奖赛的心脏 | `n_f1_20260911_fc61086be2` | 2026-09-11T22:58:14.209+08:00 | DRIVER | 33 | 1586 | POST 成功 + 复核通过 |
| 13 | 从皇家马德里到世界冠军——F1 与西班牙足球的渊源 | `n_f1_20260910_63674e2905` | 2026-09-10T23:52:54.109+08:00 | PADDOCK | 51 | 2122 | POST 成功 + 复核通过 |
| 14 | 卡洛斯·阿尔卡拉斯如何爱上 F1——从给阿隆索的暗号到走进 F1 围场 | `n_f1_20260908_0cbbe940e2` | 2026-09-08T19:52:24.548+08:00 | PADDOCK | 26 | 1462 | POST 成功 + 复核通过 |
| 15 | 2026 年意大利大奖赛上你可能错过的 7 个瞬间 | `n_f1_20260908_4ea9790d06` | 2026-09-08T00:07:52.180+08:00 | PADDOCK | 49 | 1626 | POST 成功 + 复核通过 |
| 16 | 当 Formula 1 遇见《赛车总动员》——庆祝这部赛车电影 20 周年 | `n_f1_20260907_a5c75c6db8` | 2026-09-07T23:47:59.340+08:00 | PADDOCK | 25 | 1450 | POST 成功 + 复核通过 |
| 17 | '没有了赛车，我是谁？'——马克斯·菲斯特雷尔与挚友兰多·诺里斯并肩，借 Quadrant 找到赛车运动的新道路 | `n_f1_20260905_869b61a761` | 2026-09-05T21:44:25.791+08:00 | PADDOCK | 78 | 3479 | POST 成功 + 复核通过 |
| 18 | 20 年后回望——舒马赫宣布退役前的那场蒙扎胜利 | `n_f1_20260905_2bc42ff697` | 2026-09-05T15:24:51.240+08:00 | PADDOCK | 32 | 1789 | POST 成功 + 复核通过 |
| 19 | 法拉利传奇 F1 涂装史：'Rosso Corsa'，以及他们不红色参赛的那些年代 | `n_f1_20260904_c959748235` | 2026-09-04T17:58:15.341+08:00 | PADDOCK | 33 | 1401 | POST 成功 + 复核通过 |
| 20 | 舒马赫的泪水、勒克莱尔的胜利与处子之胜——蒙扎 7 个难忘的意大利大奖赛瞬间 | `n_f1_20260831_9374a60091` | 2026-08-31T23:53:11.161+08:00 | PADDOCK | 30 | 1142 | POST 成功 + 复核通过 |
| 21 | 从赛道到 'house tracks'：阿斯顿·马丁为什么要把 House 音乐带进 F1 车迷的耳朵 | `n_f1_20260829_d450d97017` | 2026-08-29T00:15:49.284+08:00 | PADDOCK | 19 | 1082 | POST 成功 + 复核通过 |
| 22 | 飞机、意面与残奥金牌：10 位 F1 车手在赛道之外开启的意外生涯 | `n_f1_20260828_61c5365f7b` | 2026-08-28T22:47:24.557+08:00 | PADDOCK | 80 | 3508 | POST 成功 + 复核通过 |
| 23 | 2026 年荷兰大奖赛中你可能错过的 7 个瞬间 | `n_f1_20260825_d62585c99e` | 2026-08-25T00:59:59.021+08:00 | PADDOCK | 41 | 1519 | POST 成功 + 复核通过 |
| 24 | 摔碎的奖杯、库比卡复出与 F1 首秀——赞德沃特荷兰大奖赛的 7 个难忘瞬间 | `n_f1_20260820_2c458ed16d` | 2026-08-20T23:51:52.245+08:00 | PADDOCK | 39 | 2122 | POST 成功 + 复核通过 |
| 25 | 泳池时光、求婚喜讯与围场备战——荷兰大奖赛前 F1 车手们都在忙什么 | `n_f1_20260818_d8f4e067c2` | 2026-08-18T21:25:36.878+08:00 | PADDOCK | 75 | 2482 | POST 成功 + 复核通过 |
| 26 | 超级英雄电影登上 F1 发车格的 9 次 | `n_f1_20260816_60a85a2f19` | 2026-08-16T15:06:13.746+08:00 | PADDOCK | 55 | 2615 | POST 成功 + 复核通过 |
| 27 | 2026 赛季迄今赢下的所有奖杯：每一款设计、每一位赢家与背后的故事 | `n_f1_20260814_3cd2119b6d` | 2026-08-14T19:30:39.100+08:00 | PADDOCK | 65 | 2507 | POST 成功 + 复核通过 |
| 28 | 挥杆、首映礼与两轮竞速——夏休期里 F1 车手们都在忙什么 | `n_f1_20260809_8b9bcd8d42` | 2026-08-09T16:38:08.560+08:00 | PADDOCK | 44 | 1682 | POST 成功 + 复核通过 |
| 29 | 从男团到男主角——简森·巴顿的时尚演变 | `n_f1_20260806_a28d1edb17` | 2026-08-06T21:17:17.191+08:00 | PADDOCK | 40 | 1863 | POST 成功 + 复核通过 |
| 30 | 观看 F1 大奖赛的 8 个独特地点 | `n_f1_20260805_3f34a275f1` | 2026-08-05T18:58:41.207+08:00 | PADDOCK | 49 | 1584 | POST 成功 + 复核通过 |

- CJK 为 validate.py 口径（p/h2/h3 文本中文字符数）；nodes 为 content.nodes 总数（含 img/h3/p）。
- 每篇均生成 Markdown + ingest JSON 双文件（命名 `日期_f1_<Title_Slug>_<sha1_10>`），md 头部含逐篇元信息注记（时间换算、结构取舍、译名考证、配对说明）。

### 7.4 校验与复核结果
1. **双文件一致性**：30/30 篇 md 正文（滤除图片行）与 json `content.text` 逐字符 MATCH=True。
2. **check_ingest.py**：30 篇逐篇全绿（弯引号零、ASCII 引号成对、SUSPECT 三连词仅白名单内固有短语）。
3. **validate.py 全量**：`BAD: 0 / 39`（首批 9 + 新批 30 一并复检），含枚举、id 正则、tag_text 单斜杠、车手号配对、cover==nodes[0]、children type=text、无本地/代理图源、CJK≥阈值。
4. **POST**：30 篇逐条提交 ingest 接口（UA `mp-news-task/1.0`），POST 前远端全量扫描（716 id）无一条命中、无跳过；30/30 HTTP 200 + `ok=true` + 响应 id 一致。结果存 `%TEMP%\f1lifestyle\post30_results.json`。
5. **复核**：详情接口 `/api/v1/mp/news/{id}` 30/30 的 title、published_at（按瞬时时刻比对）、tag_text、layout/type 零差异；列表侧分页复扫 30/30 命中，远端 total 716→746 与入库数吻合。

### 7.5 偏差与备注
1. **列表快照缓存时滞（本批实测）**：30 篇 POST 成功后立即分页复核曾 30 MISS——详情接口与 total（746）当时均已可见，系服务端列表快照缓存未及时刷新；稍后复扫全部命中。首批复核亦遇到过同类现象（§6.3），处置一致：以详情接口+延迟列表复扫双通道确认。
2. **图注标点统一（本批定标并回改历史稿）**：① 图注文本段格式 `图注：中译（原图注：EN 原文照录）`，中译以 ！。？… 结尾时不再追加句号（#29 曾因 builder 无条件加"。"而重生成）；② md 图片行 alt 统一为 json img alt 原样 + `。（原图注：EN）`，感叹号不还原；#26/#29 存量文件已按此标准修正，全库一致。
3. **封面结构两类**：多数篇目 cover_url=正文首图（body_first_image）；无正文首图可作封面的篇目（如 #30"8 个独特地点"）为 hero_only——cover=站方 hero 图、nodes[0]=hero img（alt 空）、md 正文不放 hero 图链。取舍在各 md 头部注明。
4. **非正文内容处理**：各篇 video_slot、Instagram 嵌入、Store 促销模块按规范剔除或括注，不虚构内容；细节见各 md 头部注记。
5. **Git**：本批仍未 commit / push（待用户授权）。

产物：工作区新增 30 组双文件（§7.3 各篇），累计 f1 双文件 39 组；状态快照两份（首批 10 + 本批 30）；验收报告即本文件。

## 8. 增量批验收（新增 1 篇，2026-11-19 完成）

### 8.1 范围与快照
- 栏目列表重扫（page 1–3，共 181 条）与首批 10 篇 + 往前 30 篇已消费 sha10 逐一比对：真正新增仅 1 篇——2026-11-13 发布的 padel 文章（sha10 `6e5b7ecbc0`，栏目 CMS id `2n2jOtb63TbalovQuHIIUi`），其余条目均为已入库旧档的时间戳刷新。经与用户确认，本批仅抓取该 1 篇，走完整流水线。
- 状态快照：`formula1_lifestyle_culture_new1_state.json`（本批 1 条）。

### 8.2 逐篇明细
| # | 标题 | id | published_at | layout/type | nodes | CJK | 状态 |
|---|------|----|--------------|-------------|-------|-----|------|
| 1 | 为什么 F1 车手热爱板式网球：阿斯顿·马丁成为最新拥抱这项运动的车队 | `n_f1_20261113_6e5b7ecbc0` | 2026-11-13T22:40:07.211+08:00 | FEATURE / PADDOCK | 61 | 2851 | POST 成功 + 双通道复核通过 |

### 8.3 校验与复核结果
1. **双文件一致性**：md 正文（滤除图片行）与 json `content.text` 逐字符 MATCH=True。
2. **validate.py 全量**：`BAD: 0 / 40`（累计 40 组双文件一并复检）。本篇 nodes=61（img 5 + h2 4 + p 52；text 段落 56），cover_url==nodes[0].attrs.src，children 全部带 `"type":"text"`。
3. **防重 POST**：提交前远端全量扫描 829 id，无一条以 `6e5b7ecbc0` 结尾（确认非重复入库）；POST HTTP 200、`ok=true`、返回 id 一致。结果存 `%TEMP%\f1lifestyle\post_padel_results.json`。
4. **双通道复核**：详情接口 `/api/v1/mp/news/n_f1_20261113_6e5b7ecbc0` 的 title、published_at（瞬时时刻比对）、tag_text、layout/type、正文 text 与本地零差异；列表通道出现快照缓存时滞（入库后约 9 分钟仍 MISS），延迟复扫后第 2 页命中，在场性确认。处置与 §7.5-1、§6.3 同类现象一致：详情接口 + 延迟列表复扫双通道确认。

### 8.4 偏差与备注
1. **封面/头图口径（对齐 20261101、20261104 两件最新产物）**：详情页头部横幅 hero 图不入正文流；`cover_url` 取正文第一张图并提升至 `nodes[0]`（原位仅保留其图注段），md 头部已备注。
2. **非正文内容处理**：CSR 视频占位（`#unruly-configuration`）不进 nodes/text、仅头部备注；拉斯维加斯门票促销卡剔除并备注；2 处 Instagram reel 嵌入以 p 节点括注保留链接。
3. **标题层级**：4 个 h2 按现行口径保留为 h2 节点（不再降 h3）；图注段格式 `图注：中译（原图注：EN）` 沿用 §7.5-2 定标。
4. **取值依据**：layout_code=FEATURE 依据栏目卡 `articleType="Feature"`；type_code=PADDOCK；文中车手号经 `session-results?latest=1`（session_key 11412）核实，非现役车手（Crawford/Button/Hawkins/de la Rosa）不配号。
5. **累计**：f1 双文件 40 组（首批 10 + 往前 30 + 本批 1，含既有汉密尔顿篇）；状态快照三份（10 + 30 + 1）。
6. **Git**：经用户授权，本批双文件、状态快照与本报告 §8 已于 2026-11-19 commit（`5a60c81`）并 push 至 `origin/feature/f1-lifestyle-culture`。

## 9. 最新 10 条增量批验收（新增 8 篇，2026-12-21 完成）

### 9.1 范围与快照
- 栏目列表重扫并覆盖状态文件 `formula1_lifestyle_culture_state.json`：fetched_at = 2026-12-21T14:10:05+08:00，count=10，来源 `https://www.formula1.com/en/latest/tags/lifestyle-culture.4R2e2KAaQF8RBPPy7GeeL7`（快照即最新状态，非消费队列，按 §规范第 55 行保留全部 10 条 urls）。
- 远端全量分页扫描 `GET /api/v1/mp/news`（page_size=50）得 **total=1049**，其中 `n_f1_` 前缀 41 条；按 SHA1(canonical URL) 前 10 位比对 10 条快照：
  - **a09 padel 篇**（sha10 `6e5b7ecbc0`）命中既有 `n_f1_20261113_6e5b7ecbc0`（§8 已入库）；
  - **a10 Hamilton 第 400 场篇**（sha10 `fe848630b4`）命中既有 `n_f1_20261108_fe848630b4`（§2 #1，main 既有记录，本地无副本）；
  - 两篇均跳过（不重复生成、不重复 POST）。其余 **8 条（a01–a08）远端 sha10 零命中**，且逐条 `GET /api/v1/mp/news/{id}` 均返回 HTTP 404 `{"ok":false,"error":"news_not_found"}`，确认全新条目后进入全流程。
- 详情页 HTML 10 份（a01–a10 全量落盘，a09/a10 仅作去重取证，不生成双文件）、结构化抽取件、图片校验与校验脚本均位于 `%TEMP%\f1lifestyle\`（`html12\` 10 件、`extract12\`、`dump12\`、`imgcheck12.json`），未污染工作区。

### 9.2 约束执行
- **禁止 WebFetch**：遵守。列表页、10 个详情页 HTML、图片可达性（GET + Range）、车号接口、ingest/详情/列表接口全部经本地 python（urllib）脚本访问，无一次 WebFetch/浏览器抓取工具调用。
- **翻译禁用翻译平台 API**：遵守。8 篇译文均为逐句人工（模型）直译，未调用任何翻译接口；首现专名按规范保留英文原词并控制连续英文词数。
- **现役车手 slug 必配车号**：车号表本批更新为 `numbers12.json`（`session-results?latest=1`，**session_key=11436**，22 人），含 newey 时代新面孔（antonelli/12、piastri/81、norris/1、lawson/30、bearman/87、colapinto/43、hadjar/6、camara/51、lindblad/41、bortoleto/5 等），替代首批沿用的 11412 表。
- **id 日期取 Asia/Shanghai 墙钟日**：本批多篇 UTC/北京跨日（a05 北京 12-04 01:03、a06 北京 11-18 00:00、a07 北京 11-17 01:51、a08 北京 11-16 01:06），8 篇文件名/id 日期与 published_at(+08:00) 墙钟日逐篇核对一致，无跨日偏差。
- **layout_code 取值依据（本批确立的取证口径）**：列表页内嵌埋点 JSON 解码后的 `contentPageType`（a03–a08：Feature/Interview）与列表卡 `articleType`（a01、a02：Feature）为可靠依据，统一映射 FEATURE；详情页 HTML 里出现的 `articleType` 经逐处上下文核对**全部属于 Next Up / 相关阅读推荐卡指向的其它文章**，不作本文依据（a03 一处即有 10 个此类值）。

### 9.3 逐篇明细（栏目列表顺序，即发布时刻倒序，共 10 条）

| # | 中文标题 | id / sha10 | published_at (+08:00) | layout/type | tag_text | 入库结果 |
|---|----------|------------|------------------------|-------------|----------|----------|
| a01 | 从赛车夹克到日常必备：时尚专家的 F1 圣诞心愿清单上都有什么？ | `n_f1_20261216_50af8a24e5` | 2026-12-16T23:18:29.914 | FEATURE / PADDOCK | F1 / 圣诞周边穿搭清单 | POST 成功 + 双通道复核通过 |
| a02 | F1 拍卖史上最贵的座驾：迈凯伦 2027 赛季新车尚未落地已拍出超 900 万美元 | `n_f1_20261212_18028632c0` | 2026-12-12T00:46:09.020 | FEATURE / PADDOCK | McLaren / 拍卖价格盘点 | POST 成功 + 双通道复核通过 |
| a03 | '时间与距离就是一切'——走进拍摄一场 F1 赛季收官战的庞大摄影行动 | `n_f1_20261211_ab020cb622` | 2026-12-11T23:03:30.158 | FEATURE / PADDOCK | Getty Images / 围场摄影运作 | POST 成功 + 双通道复核通过 |
| a04 | F1 烧胎圈的艺术：兰多·诺里斯与刘易斯·汉密尔顿谈阿布扎比著名的庆祝 | `n_f1_20261206_7acf377a33` | 2026-12-06T19:59:20.081 | FEATURE / DRIVER | Norris & Hamilton / 烧胎圈庆祝 | POST 成功 + 双通道复核通过 |
| a05 | 走进已成为赛季收官传统的 F1 车手晚宴：从刘易斯·汉密尔顿的点子到乔治·拉塞尔被整 | `n_f1_20261204_ab511c3570` | 2026-12-04T01:03:41.766 | FEATURE / DRIVER | Hamilton / 车手年度晚宴 | POST 成功 + 双通道复核通过 |
| a06 | Sphere 是如何成为拉斯维加斯大奖赛的核心的 | `n_f1_20261118_d6f903fa06` | 2026-11-18T00:00:32.783 | FEATURE / PADDOCK | Sphere / 拉斯维加斯大奖赛之心 | POST 成功 + 双通道复核通过 |
| a07 | '美国人正在变得更 F1'——特里·克鲁斯谈 F1 为何正在赢得美国 | `n_f1_20261117_432a612dcc` | 2026-11-17T01:51:08.496 | FEATURE / PADDOCK | Terry Crews / 美国 F1 热潮 | POST 成功 + 双通道复核通过 |
| a08 | '那是我一生最好的经历之一'——马克·萨顿谈拍下安东内利的 F1 总冠军 | `n_f1_20261116_25c9fb6027` | 2026-11-16T01:06:24.718 | FEATURE / PADDOCK | Mark Sutton / 安东内利夺冠影像 | POST 成功 + 双通道复核通过 |
| a09 | 为什么 F1 车手热爱板式网球：阿斯顿·马丁成为最新拥抱这项运动的车队 | `n_f1_20261113_6e5b7ecbc0` | 2026-11-13T22:40:07.211 | FEATURE / PADDOCK | — | 远端已存在（§8），跳过 POST |
| a10 | 赛道之外：汉密尔顿第 400 场 F1 大奖赛首发 | `n_f1_20261108_fe848630b4` | 2026-11-08T17:10:34 | FEATURE / — | — | 远端已存在（§2 #1），跳过 POST |

- 8 篇 `cover_url` 均为正文首图（`https://media.formula1.com/...` 原站地址，已提升至 `nodes[0]`），无 ibyteimg/本地路径/占位图；`time_text` 一律提交空串（依据见 §9.5-4）。
- a01–a08 逐篇 md 头部均登记：三种标题口径（h1 / og_title / JSON-LD headline）差异、UTC→北京换算说明、结构取舍（video_slot、Instagram 嵌入、F1 Store 促销卡、Next Up 推荐区）、图注 alt 与 caption 不一致时的取值、车手号配对结论。

### 9.4 结构统计与本地校验
`verify_batch12.py` 对 8 组双文件执行 11 类检查，结果 **`BATCH FAILED: 0 / 8`**：

| 篇 | layout/type | nodes | img | h2 | h3 | p | text parts | CJK | md↔json | 车手号配对 |
|----|-------------|-------|-----|----|----|---|-----------|-----|---------|-----------|
| a01 | FEATURE/PADDOCK | 59 | 7 | 0 | 7 | 45 | 52 | 1890 | 3177 字符一致 | 0 对 |
| a02 | FEATURE/PADDOCK | 25 | 3 | 1 | 1 | 20 | 22 | 1127 | MATCH | 3（norris/1、piastri/81、hamilton/44） |
| a03 | FEATURE/PADDOCK | 87 | 10 | 0 | 8 | 69 | 77 | 3772 | MATCH | 5（norris/1、piastri/81、verstappen/3、hamilton/44、antonelli/12） |
| a04 | FEATURE/DRIVER | 32 | 2 | 1 | 0 | 29 | 30 | 1647 | MATCH | 7（norris/1、hamilton/44、alonso/14、bottas/77、verstappen/3、leclerc/16、perez/11） |
| a05 | FEATURE/DRIVER | 38 | 1 | 0 | 5 | 32 | 37 | 1953 | 2931 字符一致 | 7（hamilton/44、verstappen/3、russell/63、albon/23、gasly/10、bottas/77、lawson/30） |
| a06 | FEATURE/PADDOCK | 31 | 3 | 0 | 4 | 24 | 28 | 1719 | MATCH | 2（hamilton/44、sainz/55） |
| a07 | FEATURE/PADDOCK | 23 | 2 | 0 | 1 | 20 | 21 | 1090 | MATCH | 0 对（正文与图注均无 F1 车手） |
| a08 | FEATURE/PADDOCK | 86 | 10 | 5 | 0 | 71 | 76 | 3795 | 6536 字符一致 | 2（antonelli/12、hamilton/44） |

检查项覆盖：顶层键集与键序（12 键，`url` 只在 `source` 内）、id 正则并与文件名 sha10 一致、`layout_code/type_code/format_code` 白名单、`tag_text` 单斜杠格式、`time_text==""` 且 published_at 与 id 日期同墙钟日并以 `+08:00` 收尾、`cover_url == nodes[0].attrs.src` 且域名合规、节点键形（img=`{name,attrs}`／文本=`{name,children}`）与 `children[*].type=="text"` 且非空、**md 滤 `![` 行后与 json `content.text` 逐字符相等**、**层级感知的节点回正文包含检查（`'#'*lvl + ' ' + s`，覆盖 h2）**、弯引号扫描（先剔除 `（原图注：…）`／`（原文此处嵌入…）` 括注）、车号配对与 tags 去重、`summary == 正文第 1 段`。

- 前序两级校验（`check_ingest.py`、`verify_pair.py`）8/8 全绿：ASCII 引号成对、无三连以上英文词（白名单除外）、无 U+FFFD、无代理图源。
- 全批 **弯引号命中数 0**；`audit_quotes12.py` 报出的大量段内 ASCII 双引号经逐条判读，均为 `"……,"他解释道。"……"` 这类段内闭合形态，属合法（见 §9.6-1）。

### 9.5 入库与双通道复核
1. **防重 POST**（`post_batch12.py`）：提交前二次防重——远端全量列表扫描 1049 id 收集完成（`collected=1049`），8 个 sha10 后缀均未命中；再逐条 `GET /api/v1/mp/news/{id}` 探测，8 个目标 id 全部 404 `news_not_found`；随后 POST `/api/v1/mp/news/ingest`（UA `mp-news-task/1.0`）：**8/8 HTTP 200 + `{"ok":true,"id":…}` 且响应 id 与请求一致，`posted: 8 | skipped: 0 | failed: 0`**，明细存 `%TEMP%\f1lifestyle\post12_results.json`。
2. **通道一 · 详情接口**（`verify_remote12.py`，8/8 `DETAIL OK`，**`DETAIL VERIFY FAIL: 0`**）：`id/title/layout_code/type_code/tag_text/summary/cover_url` 严格相等；`published_at` 按响应 `tz=Asia/Shanghai` 换算瞬时并**截断微秒后**比对（服务端 DATETIME 落整秒）；`tags` 校验服务端已规范化（升序、全小写、无残留空格）且与本地 `sorted({strip().lower()})` 集合一致；`source.name/url`、`content.format_code=RICH_TEXT_NODES`、**逐节点 `json.dumps(sort_keys=True)` 全等**、`content.text` 全等。另记录远端 item 键集含本地未提交的 `pinned`、`weight` 两字段（服务端默认值，符合 ingest 接口契约）。
3. **通道二 · 列表接口**（`poll_list12.py` 后台轮询，间隔 120s）：**第 1 轮即 `total=1057`、`hit=8/8`、`miss=[]`**，远端 total 1049→1057 与本批入库 8 篇完全吻合；命中页为 page 2（a01–a05）、page 5（a06、a07）、page 6（a08），快照缓存时滞本次未构成阻塞（历史最长约 9 分钟，见 §6.3/§7.5-1/§8.3-4）。结果存 `%TEMP%\f1lifestyle\poll_list12.json`。
4. **本批复测确立的服务端字段口径**（写入本报告供后续批次直接沿用）：
   - `time_text` **由服务端计算并回显**：近期文章输出相对时间（a01 → `4 天前`），较早文章输出 `YYYY.MM.DD`（a02–a08 → `2026.12.12`…`2026.11.16`）。`mp_news_ingest_api.md` 第 48 行明示该字段「入库时不会使用」，故**本地恒传 `""` 为正确口径**，复核时不得据此判差异。
   - `tags` **服务端 trim + 转小写 + 去重 + 排序后入库**（api 文档第 39 行），本地大小写混合数组与远端顺序必然不同，只能按规范化集合比对。
   - `published_at` 远端回显带 `+08:00` 且**截断到整秒**（如 a01 本地 `.914` → 远端 `2026-12-16T23:18:29+08:00`），复核须按「瞬时 + 秒级」对齐。

### 9.6 引号与文本口径（本批定标 + 2 处存量修正）
1. **定标**：中文正文**零弯引号**；整段直接对白用 ASCII 双引号 `"…"`；段内叙述穿插的引语、口号、话题标签、形容性引用用 ASCII 单引号 `'…'`（如 `'时间与距离就是一切'`、`'#WindbagsUnited'`、`'我是谁'`、`'我'`、`'bunfight'`）；`"……,"他解释道。"……"` 属合法的段内闭合，**不计为偏差**；原站编辑插注保留 ASCII 方括号（`[Formula 1]`、`[clothing]`），含弯撇号的插注（a08 `[Mercedes’ Content Director]`）在译文方括号内改用中文职衔，避免弯引号入库。
2. **存量修正（重跑生成脚本后复校归零）**：a01 `build_a01.py` 第 50、54 行 `‘我是谁’`、`‘我’` → ASCII 单引号；a05 `build_a05.py` 第 149 行 `"#WindbagsUnited"` → `'#WindbagsUnited'`。两篇 md/json 已按新口径重新生成（`md==json` 长度 3177 / 2931）。
3. **跨段引语保真**：a07、a08 原站存在多组跨段引语（首段不闭合、次段重开引号、末段闭合；a08 第 [8] 段段首原站即无开引号），译文按原样复现标点结构，未擅自补齐或闭合。

### 9.7 偏差与备注（如实记录）
1. **封面/头图两类形态（本批 a07、a08 为 hero≠og_image 两例）**：详情页头部 hero 图与 og_image **不同源**（a07 `hero image Terry Crews.webp` vs `GettyImages-2274334188.webp`；a08 `HERO Sutton.webp` vs `DISPLAY Sutton.webp`），两图均不在正文流内且 hero 的 alt 为空，均经 GET（Range）校验为 206/image/webp 真实素材后**仍不采用为封面**，`cover_url` 取正文首图并提升 `nodes[0]`，取舍在 md 头部注明（延续 §7.5-3、§8.4-1 口径）。
2. **标题层级（a08 唯一 h2 篇）**：a08 原站 5 个小节标题均为 **h2**（a01–a07 均为 h3），按现行规范保留原层级不降级；**`check_ingest.py` 只统计 p/h3，对 h2 存在盲区**，故本批复校脚本增加层级感知的包含检查，并对 h2 节点同样执行键集/children 检查（库内已有 6 篇含 h2 先例）。
3. **Getty 版权行与摄影署名口径（本批新增）**：原站 caption 中的版权行 `(Photo by Mark Sutton - Formula 1/Formula 1 via Getty Images)`、署名 `(Mark Sutton)` 属图注组成部分，**只照原样并入「原图注」括注，中文图注不译该行**（a03、a08 一致）；收尾标点、版权行前的双空格、句与版权行间缺失的句点一律原样保留不修正。
4. **a01 无 CJK 节点 9 处的定性**：`peek_a01.py` 逐节点核实为原站 F1 Store 商品清单条目（`• Formula 1 x Disney Fuel Racing Jacket`、`• McLaren T7 Pants` 等），属有意原样保留的商品名，非翻译缺失、非缺陷。
5. **网络异常与幂等处置**：`post_batch12.py` 首跑在 a01 详情探测阶段抛 `ssl.SSLEOFError [SSL: UNEXPECTED_EOF_WHILE_READING]` 中断——**当时尚未发出任何 POST，库未被污染**；为此新增 `retry()`（4 次退避，2s+2n·s）并套用于列表扫描、详情探测与 POST（ingest 为 Upsert，重试幂等），重跑后 8/8 成功。
6. **接口响应结构（供后续批次勿再误判）**：详情接口返回**包裹结构** `{ok, generated_at_utc, tz, base_url, item:{…}}`，判重与比对须取 `item`；不存在的 id 返回 HTTP 404 `{"ok":false,"error":"news_not_found"}`，可直接用作防重探测。
7. **非正文内容处理**：各篇 video_slot（CSR 视频槽，服务端未下发可读标题/链接）、文末 F1 Store 促销卡、Next Up/相关阅读推荐区按规范剔除并在头部备注；Instagram reel 嵌入（a04/a05/a07 等）仅下发链接，以 p 节点括注原样保留位置与完整 URL，不虚构内容。
8. **工作区遗留临时件（非本批产生）**：根目录存在 `_art_01..36.html`、`_art_*.html.parsed.json`、`_tr_01..36.json`、`_*.ps1`、`_list2.html` 等散件（时间戳 2026-12-17 ~ 12-21 11:53，均早于本批流水线首个动作 14:06），另有 `.idea/`、`f1_v8_research_20261120/` 未跟踪目录。本批全部中间件位于 `%TEMP%\f1lifestyle\`，未向工作区新增临时文件；上述遗留件是否清理待用户决定（若 commit，须显式按文件名添加本批 16 个双文件 + 状态快照 + 本报告，避免误提交散件）。

### 9.8 累计与 Git
- 本批新增 8 组双文件（§9.3 a01–a08），工作区 `*_f1_*` 双文件累计 **48 组**（首批 9 + 往前 30 + 增量 1 + 本批 8）；远端 `n_f1_` 记录 41 → **49**，栏目累计已处理 49 篇（含 2 篇复用既有远端记录）。
- **Git**：经用户授权，本批 8 组双文件、刷新的状态快照与本报告 §9 已于 2026-12-22 commit（`46796ac`，18 files changed）并 push 至 `origin/feature/f1-lifestyle-culture`（`2f70e5a..46796ac`）；提交仅按文件名显式添加 `2026*_f1_*` 双文件与本批两个受管文件，工作区遗留散件（§9.7-8）未入库。
