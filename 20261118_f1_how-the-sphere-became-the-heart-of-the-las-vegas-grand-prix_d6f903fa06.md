# Sphere 是如何成为拉斯维加斯大奖赛的核心的

- **id**: n_f1_20261118_d6f903fa06
- **来源**: Formula1.com
- **原始/规范 URL**: https://www.formula1.com/en/latest/article/how-the-sphere-became-the-heart-of-the-las-vegas-grand-prix.1xiIUVGfOPf8kGx8oHY7V9
- **英文标题**: How the Sphere became the heart of the Las Vegas Grand Prix（h1、og_title、JSON-LD headline 三者一致）
- **作者**: Special Contributor Katy Fairman（特邀撰稿人 凯蒂·费尔曼）
- **发布时间**: 2026-11-18T00:00:32.783+08:00（JSON-LD datePublished=2026-11-17T16:00:32.783Z，按 Asia/Shanghai 换算为 11 月 18 日 00:00，跨日，故文件名与 id 的日期取北京墙钟日 20261118；服务端 time_text 为 null，页面未显示发布时间文本）
- **栏目**: Lifestyle & Culture（列表页埋点 contentPageType=Feature，故 layout_code=FEATURE）
- **封面**: https://media.formula1.com/image/upload/t_16by9South/c_lfill,w_3392/q_auto/v1740000001/fom-website/2023/Las%20Vegas/GettyImages-1799911520.webp（正文第一张图，即 Sphere 在 2023 年首届拉斯维加斯大奖赛前不久开业的照片；详情页头部 hero 图与 og_image 同为 fom-website/2026/Lifestyle/ADHOC/GettyImages-1800044148 (1).webp（仅宽度变换不同：hero 为 c_lfill,w_3392、og_image 为 c_lfill,w_2048），未采用为封面）
- **抽取备注**:
  - 服务端正文共 21 段 / 4 个小节标题（原站均为 h3，按原层级保留）/ 3 张正文图，stats: np=21 nh=4 nimg=3 chars=5836，按文档顺序核对一致；页面字段 intro（导语）非正文块，不入库；h1、og_title、JSON-LD headline 三者一致，无标题变体；summary 取正文第 1 段译文。
  - layout_code 依据：列表页内嵌埋点 JSON 解码后得 contentPageType=Feature（本批唯一可靠字段）。详情页 HTML 中的 articleType 经上下文核对属于 Next Up 推荐卡指向的其它文章，不能作为本文类型依据，未采用。
  - type_code 取 PADDOCK：本文主体是拉斯维加斯大奖赛的场馆、娱乐与技术生态（Sphere 建筑、赛事内容运营、驻场演出与观赛体验），引语来源为赛事方市场部副总裁奥斯汀·布朗而非车手本人，属围场/赛事娱乐范畴，符合 §5.2 '车队文化合作、围场娱乐通常 PADDOCK'；与同批 a04/a05（受访主体为现役车手，故 DRIVER）口径不同。
  - 已剔除：详情页头部 hero 图与 og_image、正文块 [3] 的 video_slot（CSR 视频嵌入槽，服务端未下发可读的视频标题/链接）、文末推广卡 [29]（RACE TICKETS – 2027 SEASON Don't miss your chance to experience F1 in 2027... BOOK NOW）及 Next Up/相关阅读推荐区。
  - hero 图（GettyImages-1800044148 (1).webp）原站 alt 为 'LAS VEGAS, NEVADA - NOVEMBER 18: Kevin Magnussen of Denmark driving the (20) Haas F1 VF-23 Ferrari'，是 2023 年拉斯维加斯大奖赛的旧照素材；该图不在正文流内、未采用为封面，故不入库。凯文·马格努森不在 2026 现役车手名单（session_key 11436）内，接口无匹配号码，未入 tags。
  - 3 张正文图服务端均带真实 caption：img 节点 alt 取中文图注，正文图后单列「图注」段落（括注原英文图注）；第 2 张（GettyImages-1801684394 (1).webp）与第 3 张（GettyImages-1800095495 (1).webp）的 alt 字段均比 caption 多出 ' (Getty)' 版权后缀，两者以 caption 为准；第 1 张（GettyImages-1799911520.webp）alt 与 caption 完全一致。原站 caption 字段本身无结尾句点，原样保留。
  - 引号口径：整段直接对白一律用 ASCII 双引号；叙述中穿插的引语、口号与形容（如 '在维加斯，一切都要更大'、'一块标志性的画布'、'对所有参与者来说都极大的成功'）用 ASCII 单引号，与全库既有先例（'速度圣殿'、'Last Lap'、'shoey' 等）一致；全文中文部分零弯引号；原站第 [13] 块开头为 ASCII 直引号、结尾为弯引号，属原站自身混用，译文统一为 ASCII 双引号。
  - 多段引语保真：原站正文块 [14]→[15]、[26]→[27] 为跨段引语（首段不闭合、次段重新开启引号后闭合），译文按原样复现该标点结构，未擅自补齐首段引号；[13] [19] [21] 为单段闭合引语。
  - 正文首图（fom-website/2023/Las Vegas/GettyImages-1799911520.webp，t_16by9South/c_lfill,w_3392）按规范提升至 nodes[0] 并作为 cover_url；Markdown 中该图仍出现在正文原位，图片行不参与 md/json text 一致性校验。三张正文图经 GET 校验均返回 206 / image/webp（996862、1161408、462998 字节），非占位图。
  - 结构统计：nodes 31 = img 3 + h3 4 + p 24（正文 21 + 图注 3）；text 段落 parts 28（正文 21 + h3 4 + 图注 3，img 不占 text 段）；入库 time_text 恒为空字符串。
  - tags 中现役车手 slug+号码成对，经 `GET /api/v1/mp/session-results?latest=1`（session_key 11436）核实：hamilton/44、sainz/55（后者仅出现于第 3 张正文图的图注中）；U2、后街男孩、Metallica、No Doubt、约翰·梅耶、P!nk、奥斯汀·布朗均非 F1 车手，不配 slug。

---

从巨大的车手肖像，到实时的车载画面与比赛动态，Sphere 已经成为拉斯维加斯大奖赛最具标志性的景象之一。

这座巨大的娱乐场馆在 2023 年 F1 重返这座城市前几周才刚刚开业，很快就成为这场比赛气质的一部分，它点亮的外立面为赛道上的角逐提供了极为壮观的背景。

但 Sphere 远不止是一块巨型广告屏。凭借能够显示从黄旗到实时画面的一切内容，它已成为这场比赛的固定元素，而且展示信息的方式也越来越有创意。

### Sphere 是什么？

Sphere 于 2023 年 9 月 29 日开业，爱尔兰摇滚乐队 U2 在这里开启了 40 场的驻场演出。它独特的外形与巨大的 LED 外立面，让它立刻成为拉斯维加斯最具辨识度的地标之一。

它的外立面由 54,000 平方米的 LED 显示屏构成，是世界上最大的视频屏幕；而在内部，最多 20,000 名观众可以享受到一块 16K 分辨率的环抱式室内 LED 屏。

2023 年 11 月 18 日，F1 重返拉斯维加斯，距离这座城市上一次在 1981 和 1982 年举办凯撒宫大奖赛已经过去了四十多年。Sphere 就坐落在新赛道旁边，很快成为这项赛事气质的一部分，一边为车迷带来娱乐，一边提供来自赛道的实时动态。

![Sphere 在 2023 年首届拉斯维加斯大奖赛前不久开业](https://media.formula1.com/image/upload/t_16by9South/c_lfill,w_3392/q_auto/v1740000001/fom-website/2023/Las%20Vegas/GettyImages-1799911520.webp)

图注：Sphere 在 2023 年首届拉斯维加斯大奖赛前不久开业。（原图注：The Sphere opened just ahead of the first Las Vegas Grand Prix in 2023）

### F1 是如何拥抱 Sphere 的

从一开始，Sphere 就会与 FIA 的赛道指令同步：显示一面巨大的黄旗和一条环抱式的安全车提示，或者在这一节比赛被中断时，显示一面波动起伏的红旗。

显示在 Sphere 上的那张巨大黄色表情脸 Orbi 甚至戴上了一顶赛车头盔，看上去像是在注视着赛车驶出 9 号弯。车手介绍也在循环播放，帮助车迷了解车手们离开座舱之后长什么样、又效力于哪些车队。

而从那以后，这块高 112 米、宽 157 米的巨型显示屏的用法变得越来越有创意。2025 年的赛事期间，车载画面频繁出现，展示着赛车在这条全长 6.201 公里的高速赛道布局上跑圈。

"Sphere 已经成为一个很棒的合作伙伴，所以我们要开很多前期沟通和会议，来安排各种不同类型的内容，"拉斯维加斯大奖赛市场部副总裁奥斯汀·布朗解释道。

"我们既有合作伙伴的内容，也有方格旗、黄旗和红旗，另外还有一些领奖台庆祝，所以这是 F1 转播团队实时提示内容、与整周都在现场的 Sphere 团队两者结合的结果。

"我们实际上会从传送给 Sphere 团队的信号里提取一部分遥测数据，这样我们就能追踪最快单圈之类的东西；根据比赛结果最终如何，我们可以把那些内容实时发布到 Sphere 上。所以我们会预先做好很多与车手或车队相关的内容，以及一些我们知道可能会在赛道上发生的时刻，然后我们把这些数据传过去，或者由转播团队提示实时内容，让它与赛道上的进程保持同步，用于转播、社交媒体，或者现场观赛车迷的体验。"

![比赛信息也会显示在 Sphere 上](https://media.formula1.com/image/upload/c_lfill,w_3392/q_auto/v1740000001/fom-website/2026/Lifestyle/ADHOC/GettyImages-1801684394%20(1).webp)

图注：比赛信息也会显示在 Sphere 上。（原图注：Race information is also displayed on the Sphere）

### 体育、娱乐与科技交融之处

拉斯维加斯大奖赛已经证明自己是 F1 娱乐生态的顶峰之一，整个比赛周末明星身影不断、大型演出与表演接连上演，完全印证了那句 '在维加斯，一切都要更大'。对赛事组织者来说，Sphere 也不会是例外。

"拉斯维加斯在 F1 赛历上的角色，就是推动体育与娱乐的版图，"布朗说，他把 Sphere 形容为'一块标志性的画布'，是 '对所有参与者来说都极大的成功'。

作为拉斯维加斯本地人，布朗很乐意看到当地的旅游景点被展示在 Sphere 上，他还补充说，那种霓虹色彩的活力与一场夜间比赛非常契合。

"以那样的尺寸在 Sphere 上看到这么多 F1 车手，实在是一个非常有趣的机会。过去我们和车手们预先拍过一些内容，让他们的各种动作出现在 Sphere 上；那块屏上既能做动画图形，也能做静态图形。以 Sphere 那样的尺寸看到刘易斯·汉密尔顿，对车迷来说真是一个非常特别的时刻。我们很期待今年会制作并现场呈现什么样的内容。"

![卡洛斯·塞恩斯驶过时，他的身影出现在 Sphere 上](https://media.formula1.com/image/upload/c_lfill,w_3392/q_auto/v1740000001/fom-website/2026/Lifestyle/ADHOC/GettyImages-1800095495%20(1).webp)

图注：卡洛斯·塞恩斯驶过时，他的身影出现在 Sphere 上。（原图注：Carlos Sainz is featured on the Sphere as he drives past）

### 把拉斯维加斯的体验带进 F1

Sphere 内部的日程排得满满当当。今年拉斯维加斯大奖赛结束后，后街男孩将在 Sphere 演出官方赛后派对。他们是这座独特场馆的多个驻场团体与艺人之一，其他还包括 Metallica、No Doubt 等，2027 年全年还安排了更多驻场演出，约翰·梅耶和 P!nk 都已确定档期。

除了流行乐坛的大牌，里面还有很多沉浸式演出可以看，比如带 4D 效果的《绿野仙踪》。这座场馆宏大的空间足以把整座自由女神像放进去，设有 17,385 个座位，并使用立体投影（Stereographic Projection）与定制摄影机来拍摄你在环抱式屏幕上看到的那些超宽视频与图像。

"我想，当自由媒体收购这项运动、随后 F1 在 2022 年寻找新市场的时候，他们才真正开始把维加斯当作一个市场来探索，"布朗总结道。"我觉得那其实是在努力寻找一个平台，把这项运动继续推广给美国大量尚未被开发的车迷。那么，还有哪里比在这座世界体育与娱乐之都、用一场把这座城市能提供的一切都尽情展示的夜间比赛来做这件事更合适呢？

"我们非常努力地去把这座城市在娱乐、美食、饮品和款待方面所提供的东西呈现出来，并把它拉到赛道上，让这一切成为一个完整统一的维加斯体验。"

起初它只是 F1 重返拉斯维加斯时一个抢眼的背景，如今它的意义已远不止于此。三年过去，Sphere 已牢牢成为大奖赛体验的一部分，以赛历上其它任何地方都无法比拟的规模，让赛道上的角逐鲜活起来。
