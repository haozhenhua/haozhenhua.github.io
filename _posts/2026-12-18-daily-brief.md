---
layout: post
title: "早报 · 2026-12-18"
date: 2026-12-18 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-18 07:28:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/18/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 18 日（星期五）的定时早报。金融市场和北京市区天气首次采集约在 07:28 Asia/Shanghai（UTC+8），写稿前约 07:37 又刷新了一次，金融与天气数值以 07:37 这次刷新为准；海淀区、昌平区本地新闻列表约在 07:29，微博热搜、Hacker News 与国际 RSS 约在 07:31，油管频道页约在 07:32，X 热榜和平台新闻摘要约在 07:33。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 和《卫报》正文页用 curl 请求时返回 403，改用其他抓取方式读取同一 RSS 后成功，本期照常列入，相关条目依据 RSS 标题与摘要改写。《纽约时报》World 正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。BBC 中文 RSS 条目链接为繁体路径，本期如引用则改用对应的简体正文页。东方财富行情接口本期返回 502，A 股读数改用腾讯财经，并与新浪财经核对，两者一致。微博接口本次按模板要求带上请求头后返回成功；微博话题背景改用媒体报道的网页搜索结果核对。Hacker News 首页一条 Work at a Startup 招聘链接返回 406，不是页面不存在，仍予列出。今天是星期五，写稿时 A 股尚未开盘：上证指数与深证成指采用 12 月 17 日（星期四）收盘价；当日 09:15 的人民币中间价尚未公布，采用 12 月 17 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期五，写稿时早于 09:15 中间价和 09:30 开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,688.74 美元/盎司 | 较上一期早报（2026-12-17 07:39:33 Asia/Shanghai (UTC+8)）+22.46（+0.61%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3688.73999，报价单位为美元/盎司；上一期早报入库的同源读数为 3,666.28。接口 updatedAt 为 2026-12-17T23:36:38Z（合 2026-12-18 07:36:38 Asia/Shanghai）。07:28 首次采集时为 3,690.33。 | 采集 2026-12-18 07:36:58 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7087 | 较上一发布日（2026-12-16）的 6.7061 上调 0.0026 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 17 日（星期四）已公布的中间价；当日 09:15 的中间价采集时尚未公布。同批返回的上一发布日为 12 月 16 日的 6.7061，再上一发布日 12 月 15 日为 6.7066。 | 采集 2026-12-18 07:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.711881 | 较上一期早报（2026-12-16 08:02:31 Asia/Shanghai (UTC+8)）+0.004574（+0.068%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Thu, 17 Dec 2026 00:02:32 +0000（合 2026-12-17 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Fri, 18 Dec 2026 00:35:42 +0000（合 2026-12-18 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 12 月 17 日这次日更。上一期早报入库的市场化参考汇率为 6.707307，其接口更新时间为 2026-12-16 08:02:31 Asia/Shanghai。 | 采集 2026-12-18 07:37 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,616.04 | 较昨收 3,622.14 −6.10（−0.17%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 17 日（星期四）收盘价，开盘 3,627.66，最高 3,633.41，最低 3,612.02，行情时间戳 20261217161427。今天是星期五，采集时 A 股尚未开盘，本期采用最近一个交易日（12 月 17 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,616.0424、−6.0966、−0.17%，一致；东方财富本期返回 502，未能核对。 | 采集 2026-12-18 07:37 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,813.23 | 较昨收 10,806.19 +7.04（+0.07%） | 同一组腾讯财经接口，12 月 17 日收盘价，开盘 10,853.66，最高 10,930.45，最低 10,800.97，行情时间戳 20261217161400。新浪财经交叉核对为 10,813.23、+7.036、+0.07%，一致。 | 采集时间同上 |

黄金读数较上一期早报回升约 0.61%，收复了上一期所记约 0.85% 跌幅的一部分；本栏只记录读数，不对涨跌原因作判断。市场化参考汇率较上一期早报高 0.004574，人民币对美元的市场化参考价略有走弱。官方中间价更新为 12 月 17 日的 6.7087，较上一发布日 12 月 16 日上调 0.0026，也是小幅走弱。A 股 12 月 17 日收盘涨跌不一：上证下跌约 0.17%，深成指上涨约 0.07%，今天开盘后才会有新的交易数据。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期两次请求均成功，本期数值取 07:37 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/18 07:25）：气温 −4.0℃，体感 −7.6℃，西北风、微风、风速 1.5 米/秒，湿度 40%，气压 1034.0 百帕，降水量 0.0。采集时间为 2026-12-18 07:37 Asia/Shanghai（UTC+8）。07:28 首次采集时（源站 lastUpdate 2026/12/18 07:15）气温 −3.9℃，体感 −7.4℃，西北风、微风、风速 1.4 米/秒，湿度 39%。预警列表本期为空。

**今日（12 月 18 日，星期五）预报：** 白天晴，最高 0℃，北风微风；夜间晴，最低 −8℃，北风微风。

**未来 2–3 天展望：**

- 12 月 19 日：白天晴，最高 1℃，东北风微风；夜间晴，最低 −9℃，西南风微风。
- 12 月 20 日：白天晴，最高 2℃，西风微风；夜间晴，最低 −8℃，北风微风。
- 12 月 21 日：白天晴，最高 3℃，北风微风；夜间晴，最低 −7℃，北风微风。

早晨实况 −4.0℃，比昨天同一时段的 −8.0℃ 回升了约 4℃，但湿度从昨天的 83% 降到 40%。今天白天最高 0℃，接下来三天白天仍以晴为主，12 月 19 日夜里最低 −9℃。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区方面，区十八届人大一次会议 12 月 17 日闭幕并选出新一届区人大常委会、区政府等领导班子，前几期已写过会议开幕、分团审议和第二次全体会议，本期作为会议进程的续报记录；区政府网站首页还列出 12 月 17 日发布的博士后经费资助管理办法。昌平区方面，12 月 16 日至 17 日区政府网站更新了两会新闻发布会、重点工程、创新药械入院机制，以及区政协七届一次会议的决议和委员讨论等稿件。

#### 海淀区

**续报：[北京市海淀区第十八届人民代表大会第一次会议胜利闭幕](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261217_4840853.shtml)**（北京海淀，2026-12-17 15:53）12 月 17 日，海淀区第十八届人民代表大会第一次会议完成各项议程后闭幕，区委书记、主席团常务主席、大会执行主席王少峰主持闭幕会并讲话。闭幕会前的第三次全体会议进行了选举：王明哲当选区十八届人大常委会主任，许心超当选区人民政府区长，沈烨当选区监察委员会主任，亓纪当选区人民法院院长，姜淑珍当选区人民检察院检察长；稿件说明，选出的检察长须报经北京市人民检察院检察长提请北京市人大常委会批准。会议还通过了关于政府工作报告、计划、预算等多项决议。前几期早报写过这次会议的开幕、分团审议和第二次全体会议，本条是会议闭幕和选举结果。

**[北京市海淀区人力资源和社会保障局 北京市海淀区财政局关于印发《海淀区博士后工作经费资助管理办法（试行）》的通知](https://zyk.bjhd.gov.cn/zwdt/zcwj/202612/t20261217_4840830.shtml)**（区人力社保局、区财政局，页面发布时间 2026-12-11 11:17，本期见于区政府网站首页）办法已经区政府第 261 次常务会议审议通过。资助对象为海淀区域内的博士后科研工作站、园区分站，以及在站和出站留区的博士后人员。据配套的[政策解读](https://zyk.bjhd.gov.cn/zwdt/zcjd/202612/t20261217_4840833.shtml)，资助分为三类：设站资助每单位一次性 5 万元，招收资助每招收 1 名博士后一次性 8 万元，出站留区补贴每人一次性 3 万元；办法自 2026 年 12 月 11 日起施行，有效期 3 年，资助每年集中组织申报一次。

#### 昌平区

**[昌平两会首场发布会！聚力科创深化布局，高质量发展迸发强劲动能](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121622323510010/index.html)**（北京昌平 APP，2026-12-16）12 月 16 日，昌平区七届人大一次会议新闻发布会举行，是该区两会期间的首场发布会，主题为「聚力科技创新，深化产业布局，昌平区高质量发展迸发强劲动能」。稿件介绍，昌平以三大千亿级主导产业为基底、七大百亿级新兴产业为增长极，推进研城、央城、校城、产城「四个融合」，并以京藏、京承高速和北清路为骨架布局 G6 科创走廊、G45 产业走廊与北清路产业带。

**[产业民生双向发力！昌平重点工程年末“加速跑”](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121615564673233/index.html)**（北京昌平 APP，2026-12-16）临近年末，昌平一批重点工程赶工期。位于沙河地区京藏高速沿线的生命谷国际医药智造园，一期两栋厂房和一栋配套用房近日完成竣工验收，计划 2027 年上半年开园投用；二期 3 栋主体中的两栋已封顶，预计 2027 年底全面完工。稿件称，一二期整体建成后可提供超 7 万平方米标准化厂房，以医疗器械产业为主线。民生方面，回龙观街道黄平路上的东小口镇城中村改造（一期）定向安置房项目也在建设中。

**[入选国家级案例！昌平区创新药械入院“首试首用”机制成“全国样板”](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121614232876908/index.html)**（北京昌平 APP，2026-12-16）商务部近日发布国家服务业扩大开放综合试点示范第四批最佳实践案例，北京市「推动创新药械进口通关与入院使用便利化改革」列为 9 项案例之首，昌平区创新药械入院「首试首用」机制是其中的重要组成部分。稿件称，北京高博医院组建复合型商务拓展团队跟踪国内外创新药械，推动其尽快入院使用。

**[中国人民政治协商会议北京市昌平区第七届委员会第一次会议关于常务委员会工作报告的决议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121720255143640/index.html)**（北京昌平 APP，2026-12-17）决议注明于 2026 年 12 月 17 日由区政协七届一次会议通过，内容是批准蒋达峰代表政协北京市昌平区第六届委员会常务委员会所作的工作报告。12 月 17 日早报写过区政协七届一次会议开幕，本条是会议期间通过的决议，作为会议进程记录。

**[区政协委员分组讨论区人民法院、区人民检察院工作报告](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121716444332306/index.html)**（北京昌平 APP，2026-12-17）12 月 17 日，出席区政协七届一次会议的委员分组讨论区法院、区检察院工作报告。委员许多在发言中提到区法院法官人均结案 652 件；委员曹岗谈到知识产权保护对科创企业的价值，以及检察院帮助企业排查风险。

**[东小口镇兰各庄村开展村民急救能力提升培训](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121716454540163/index.html)**（北京昌平 APP，2026-12-17）12 月 16 日，东小口镇兰各庄村开展村民急救能力提升培训，采用「理论授课+现场实操」方式，内容包括心肺复苏、自动体外除颤器使用、气道异物梗阻急救、创伤止血包扎和骨折固定等。

## 3. 全球头条

《卫报》World RSS 本次 curl 请求返回 403，改用其他抓取方式读取同一 RSS 后成功，本期列入。《纽约时报》只根据 World RSS 的标题与摘要改写。路透社、美联社本期不可用。此前已写过的 G20 峰会、俄乌战俘交换、以色列炮火打死四名联合国维和人员、以色列批准约旦河西岸定居点扩建、摩洛哥任命首任驻以色列大使、加拿大情报部门谈伊朗与多伦多枪击案等，不再重写；其中以色列定居点、维和人员遇袭和泽连斯基回应特朗普有新进展，以续报记录。

**[New Epstein files bill becomes law after US Congress overrides Trump veto](https://www.bbc.co.uk/news/articles/cqj9mmre7v1mo)**（BBC，发布 2026-12-17 21:03 UTC，合 2026-12-18 05:03 Asia/Shanghai）美国国会参众两院以远超三分之二的票数推翻了特朗普对爱泼斯坦档案法案的否决，该法案要求政府公布更多与已故性犯罪者杰弗里·爱泼斯坦有关的档案。众议院表决结果为 415 比 5，参议院只有共和党参议员汤米·图伯维尔投了反对票。特朗普在否决时说，法案会危及受害者隐私，并让官员面临法律「攻击」。这是他第二个任期内首次被国会推翻否决。司法部长托德·布兰奇暗示可能出现法律争执。《卫报》也有相关报道和直播：[Epstein survivors sue DOJ and Todd Blanche as bill becomes law; Trump doubles down on decision to veto – live](https://www.theguardian.com/us-news/live/2026/dec/17/donald-trump-vote-epstein-files-congress-reaction-howard-lutnick-ai-latest-news-updates)。

**[Sara Duterte ousted as Philippines vice-president and banned from politics](https://www.bbc.co.uk/news/articles/ck9d77qdlw15o)**（BBC，页面时间 2026-12-17 11:20 UTC，合 2026-12-17 19:20 Asia/Shanghai）菲律宾参议院弹劾法庭星期四认定副总统萨拉·杜特尔特聚敛来源不明的财富罪名成立，投票罢免她并禁止其担任公职。BBC 说，这一决定重挫了她角逐 2028 年总统选举的计划，她目前是明显的领先者；她是菲律宾首位经弹劾定罪被罢免的副总统。菲律宾法律对弹劾没有上诉程序，副总统职位空缺通常由总统从参众两院议员中提名、再经两院确认。她本人没有出席宣判。《纽约时报》和《卫报》也报道了此事：[Sara Duterte, Philippine Vice President, Is Convicted in Impeachment Vote](https://www.nytimes.com/2026/12/17/world/asia/philippines-sara-duterte-vice-president-impeachment-vote.html)、[Philippine senate convicts Sara Duterte in move that ends her 2028 presidential bid](https://www.theguardian.com/world/2026/dec/17/philippines-senate-convicts-sara-duterte-ends-her-2028-presidential-bid)。

**[US commerce secretary rejects blame for Nvidia chips going to China in fiery hearing](https://www.bbc.co.uk/news/articles/c5dj11rl8jz9o)**（BBC，发布 2026-12-17 19:29 UTC，合 2026-12-18 03:29 Asia/Shanghai）美国商务部长霍华德·卢特尼克在参议院银行委员会一场约三小时的听证会上，否认自己应为先进 AI 芯片被走私到中国负责，并在会上面临辞职呼声。他回应了关于他迟迟未将涉嫌向中国输送英伟达芯片的新加坡公司 Megaspeed 列入黑名单的质疑，承认芯片「走私确实存在」，但称自己努力堵塞漏洞，并把责任推给其他官员。他说预计 Megaspeed 前负责人爱丽丝·黄「很快」会在美国被起诉，但司法部长布兰奇被问及时没有表示有待提出的指控。

**[TikTok fined €1.9bn and told to stop 'addictive features'](https://www.bbc.co.uk/news/articles/cqe8770kw60go)**（BBC，发布 2026-12-17 11:04 UTC，合 2026-12-17 19:04 Asia/Shanghai）TikTok 被欧盟罚款 19.1 亿欧元，并被要求在欧盟移除无限滚动等「成瘾性功能」。这是欧盟委员会依据监管科技公司的法规开出的最大一笔罚款，委员会认为这家中国控股的公司未能应对用户受害的风险。负责技术事务的委员亨娜·维尔库宁说，TikTok「像一台老虎机，未成年人也可以全天候访问」。TikTok 表示强烈不同意这一决定，将提出上诉，并称这是一项「政治决定」。

**[Police sent to HQ of Spain's far-right Vox party in EU fraud inquiry](https://www.bbc.co.uk/news/articles/c6kgvvkj4q8vo)**（BBC，发布 2026-12-17 22:13 UTC，合 2026-12-18 06:13 Asia/Shanghai）欧盟检察官表示正在调查可能的预算欺诈等涉嫌违法行为后，西班牙警方星期四进入极右翼政党 Vox 位于马德里的总部。此时 Vox 仍在与保守的人民党（PP）就上月选举后以执政联盟次要伙伴身份组阁进行谈判。Vox 表示将「完全配合」，但对警方出动表示「完全意外」。目前尚不清楚 Vox 是否会加入人民党领导的政府。

**[UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate](https://www.nytimes.com/2026/12/17/world/europe/burnham-uk-abolish-house-of-lords.html)**（《纽约时报》，RSS 时间 2026-12-18 06:44 Asia/Shanghai）英国首相安迪·伯纳姆公布一项十年规划，提议废除延续数百年的非选举产生的上议院，代之以选举产生的参议院。BBC 的直播报道说，这一参议院将代表各民族和地区；白金汉宫表示正与政府讨论取代上议院的事宜，保守党领袖凯米·巴德诺赫则批评这不是当下需要的计划：[Burnham says House of Lords to be scrapped as he sets out 10-year plan - BBC News](https://www.bbc.co.uk/news/live/c6n4e8gd77yrt)。

**[ICC seeks arrest of two Venezuelan officials for crimes against humanity](https://www.theguardian.com/world/2026/dec/17/icc-warrants-venezuela)**（《卫报》，RSS 时间 2026-12-18 03:21 Asia/Shanghai）国际刑事法院星期四公开了去年签发的逮捕令，对象是两名委内瑞拉高级安全官员伊万·拉斐尔·埃尔南德斯·达拉少将和亚历山大·恩里克·格兰科·阿特亚加上校，指控他们在 2017 年 3 月至 2020 年 5 月期间，作为马杜罗政权「铲除反对派」计划的一部分，涉嫌实施监禁、酷刑、迫害、强奸和其他形式的性暴力。这些逮捕令签发于美国军事行动推翻马杜罗之前。《纽约时报》称，这是国际刑事法院首次公开对委内瑞拉提出指控，两人都仍在政府任职：[ICC Unseals Arrest Warrants for Two Top Venezuelan Security Officials](https://www.nytimes.com/2026/12/17/world/americas/icc-arrest-warrants-venezuela.html)。

**[Egypt to train new police force in Gaza after deal with Trump’s Board of Peace](https://www.theguardian.com/world/2026/dec/17/gaza-police-egypt-trump)**（《卫报》，RSS 时间 2026-12-18 05:58 Asia/Shanghai）特朗普的「和平委员会」和一个美国支持的巴勒斯坦行政机构星期四表示，已与埃及签署协议，由埃及为加沙训练一支新的民事警察部队，这是建立取代哈马斯治理的安全安排的一步。美国支持的加沙行政全国委员会（NCAG）今年 2 月开始为这支新警察部队招募人员，数小时内收到约 2,000 份申请。《纽约时报》也有报道：[Trump’s Board of Peace and Egypt Sign Deal to Train New Gaza Police Force](https://www.nytimes.com/2026/12/17/world/middleeast/gaza-police-board-of-peace-israel.html)。

**续报：[Israel's new government condemned for advancing plans for 3,000 settler homes](https://www.bbc.co.uk/news/articles/c5gm3327y983o)**（BBC，发布 2026-12-17 13:27 UTC，合 2026-12-17 21:27 Asia/Shanghai）巴勒斯坦方面和以色列和平团体谴责以色列新政府允许推进在约旦河西岸占领区新建 3,000 多套定居者住房的规划。以色列国防部长阿维格多·利伯曼对高等规划委员会星期三采取的步骤表示欢迎，称「我们致力于加强定居点」。12 月 17 日早报写过《卫报》关于以色列批准定居点扩建的报道，本条补充了新任国防部长的表态和外界的谴责。

**续报：[Trump saying Ukraine doesn't want peace deal is 'nonsense', Zelensky says](https://www.bbc.co.uk/news/articles/ckj0552m0816o)**（BBC，发布 2026-12-17 05:13 UTC，合 2026-12-17 13:13 Asia/Shanghai，修订 22:55）乌克兰总统泽连斯基称，特朗普关于乌克兰不想结束战争、而莫斯科想结束战争的说法是「胡说八道」，并说特朗普「站在俄罗斯一边」。特朗普此前在 G20 峰会的记者会上说普京「想达成协议」，而他不认为泽连斯基想。泽连斯基星期四在布鲁塞尔会见欧盟委员会主席冯德莱恩时表示希望 2027 年实现和平。12 月 17 日早报写过特朗普在 G20 闭幕时的说法，本条是泽连斯基的回应。《纽约时报》也有报道：[Trump Keeps Siding With Russia. Zelensky Is Fed Up.](https://www.nytimes.com/2026/12/17/world/europe/zelensky-trump-peace-talks.html)

**续报：[Nepal Seeks Answers After Israeli Strike Killed 4 Peacekeepers](https://www.nytimes.com/2026/12/17/world/asia/nepal-peacekeepers-killed-israel-syria.html)**（《纽约时报》，RSS 时间 2026-12-18 04:35 Asia/Shanghai）据 RSS 摘要，尼泊尔外交部长计划先访问以色列，再前往叙利亚，遇难的尼泊尔人曾在那里参加联合国维和部队。12 月 17 日早报写过四名尼泊尔籍联合国维和人员在叙利亚南部被以色列炮火打死，本条是尼泊尔方面的后续动作。

**[Ebola Outbreak in Congo Threatens Major City as Nightmare Scenario Looms](https://www.nytimes.com/2026/12/17/world/africa/ebola-outbreak-congo-kinshasa.html)**（《纽约时报》，RSS 时间 2026-12-18 05:42 Asia/Shanghai）据 RSS 摘要，卫生官员正努力阻止埃博拉病毒沿刚果河传到有 1,700 万人口的金沙萨，但相关努力正在受挫。

**[Israel’s New Prime Minister Set to Meet Trump in Mar-a-Lago, His Office Says](https://www.nytimes.com/2026/12/17/world/middleeast/israel-eisenkot-trumpt.html)**（《纽约时报》，RSS 时间 2026-12-18 06:05 Asia/Shanghai）据 RSS 摘要，以色列新任总理艾森科特的办公室说，他将在马阿拉歌与特朗普会面，预计在星期二，这将是两人首次面对面会晤。

**[Five countries first to receive cash from UN loss and damage climate fund](https://www.bbc.co.uk/news/articles/c699eeg377vgo)**（BBC，RSS 时间 2026-12-18 00:38 Asia/Shanghai）联合国气候变化框架下设立的「损失与损害基金」星期四批准了亚美尼亚、科特迪瓦、牙买加、索马里和瓦努阿图总额近 8,400 万美元的申请，这五个国家成为首批获得气候损失与损害资金的国家。它们的方案是从提交申请的 119 个国家中选出的。该基金 2022 年设立，曾被批评拨款缓慢、资金不足。

**[India and EU sign 'mother of all deals' as Trump reshapes global trade](https://www.bbc.co.uk/news/articles/c61wrrqwve1do)**（BBC，发布 2026-12-17 06:22 UTC，合 2026-12-17 14:22 Asia/Shanghai）印度与欧盟星期三在布鲁塞尔签署贸易协定，历时近二十年。BBC 说，在特朗普的关税战、中国在关键供应链上的主导地位和地缘政治不确定性之下，双方走到一起；印度总理莫迪此前刚与美国和加拿大完成贸易谈判。

**[At least 13 killed by mudslide in Peruvian Andes](https://www.bbc.co.uk/news/articles/cmz6qq8qlj59o)**（BBC，发布 2026-12-17 20:51 UTC，合 2026-12-18 04:51 Asia/Shanghai）秘鲁万卡韦利卡地区阿森松区星期三夜里发生泥石流，泥水夹着石块冲毁一片房屋，至少 13 人死亡、10 人受伤，另有 4 人失踪。事发前当地降了大雨；秘鲁因与今年有记录以来最强的厄尔尼诺现象相关的降雨和洪水进入紧急状态。

**[Seven missing after fire breaks out on tanker off Djibouti's coast](https://www.bbc.co.uk/news/articles/c5n4eeg3eej3o)**（BBC，发布 2026-12-17 11:22 UTC，合 2026-12-17 19:22 Asia/Shanghai）吉布提财政部长说，一艘与沙特有关联、悬挂多米尼克国旗的油品运输船「Lilac」号在吉布提港卸货后，在亚丁湾国际水域起火，7 人失踪、19 人获救，起火原因不明。印度方面说该船星期三遭袭，失踪者中有两名印度公民。英国海上贸易行动办公室说，收到报告称一艘油轮在港口东北 33 海里处被抛射物击中，造成多人伤亡、船只沉没。

**[Nigeria hit by nationwide blackouts after power grid collapse](https://www.bbc.co.uk/news/articles/cqx2eegnde7zo)**（BBC，RSS 时间 2026-12-18 01:46 Asia/Shanghai）尼日利亚两天内两次发生全国性停电。第一次始于星期三当地时间 13:05，四条输电线路同时跳闸，超过 838 兆瓦发电量脱离电网，影响全国 2.4 亿多人口；星期四再次发生电网崩溃。

**[Former US marines pilot Daniel Duggan accused of ‘profound betrayal’ as he is extradited from Australia](https://www.theguardian.com/australia-news/2026/dec/17/daniel-duggan-extradited-australia-us-former-marines-pilot-ntwnfb)**（《卫报》，RSS 时间 2026-12-18 06:51 Asia/Shanghai）美国司法部确认，前美国海军陆战队飞行员、2012 年成为澳大利亚公民的丹尼尔·达根已于星期四从澳大利亚被引渡到美国，美国指控他十多年前训练中国战斗机飞行员，涉嫌军火走私和洗钱，他面临最高 65 年监禁，最早星期五出庭。BBC 也报道了此事：[Former fighter pilot extradited from Australia to face charges in US](https://www.bbc.co.uk/news/articles/cqlykk99401eo)。

**[Sicily to offer €500 a month to stop young people leaving](https://www.bbc.co.uk/news/articles/cmp3vvkwred1o)**（BBC，发布 2026-12-17 15:54 UTC，合 2026-12-17 23:54 Asia/Shanghai）意大利西西里通过一项措施，向选择留在岛上生活的 18 至 25 岁青年每月发放 500 欧元，适用家庭年收入不超过 3.5 万欧元的人，每人一年最多 6,000 欧元，可用于大学学费、职业培训和房租。由于地区政府只批准了 100 万欧元作为试验，最多惠及 2,000 名青年。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集约在 2026-12-18 07:31 Asia/Shanghai（UTC+8）。30 条首页条目按条目 ID 和链接对照查重档案，此前都没有写过。本期检查了各条目的原文链接：除 Work at a Startup 招聘页返回 406 外，其余均返回 200；406 不是页面不存在，仍予列出。本期重点整理点数或讨论最多的 11 篇。

**[Internet Friends](https://xkcd.com/3338/)**（[HN 讨论](https://news.ycombinator.com/item?id=50924121)，1,571 点，318 条评论，发布 2026-12-17 02:53 Asia/Shanghai）xkcd 的一幅长篇漫画，页面图片尺寸为 740×12433 像素，远高于一般漫画；图片的悬停文字是「Hello, internet friends.」。HN 上另有一篇读者感想进入首页，见下条。

**[Bill C-22's passage is a generational mistake](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake)**（[HN 讨论](https://news.ycombinator.com/item?id=50936183)，1,173 点，325 条评论，发布 2026-12-17 22:24 Asia/Shanghai）加拿大数字权利组织 OpenMedia 12 月 9 日发表声明，批评加拿大众议院通过 C-22 法案（《合法访问法》），并否决了参议院提出的多项隐私保障。声明说，法案允许政府要求加拿大的电子服务提供商记录用户的行踪和活动，并可向其发出永久保密的命令；公共安全部长可以发出可续期的秘密命令，要求数字服务在系统中构建监控能力，而企业不能告知用户。政府接受了一项修正，使提供商更容易尝试拒绝会损害其服务安全的命令，但否决了明确禁止削弱加密的命令、要求命令必要且相称、以及每年公开报告权力使用情况等条款。OpenMedia 执行主任马特·哈特菲尔德说：「公共安全部长阿南达桑加里和卡尼总理刚刚强行通过了一套可以追踪每个加拿大人日常活动和通信的监控系统。」（译）

**[Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/)**（[HN 讨论](https://news.ycombinator.com/item?id=50940325)，801 点，222 条评论，发布 2026-12-18 02:33 Asia/Shanghai）Mistral 12 月 17 日发布 Mistral 5 系列的预览版，称为 NemoChonks，包括 Nano 和 Flash 两个开放权重模型，与 NVIDIA 及 Nemotron Coalition 合作开发。官方介绍称，Nano 有 950 亿参数（70 亿激活），约为一般前沿模型体积的十分之一，可在单张 NVIDIA Hopper GPU 上运行；Flash 有 4,220 亿参数（240 亿激活），官方称其表现与 DeepSeek、GLM 和 Qwen 的最新模型相当，并在 AA Intelligence Index 上得分 40.4。这些性能、规模和排名都是 Mistral 方面的说法。

**[Goodbye Electron: Native desktop and web on Rune](https://opencode.ai/changelog/v2.6.0)**（[HN 讨论](https://news.ycombinator.com/item?id=50936753)，755 点，430 条评论，发布 2026-12-17 23:01 Asia/Shanghai）OpenCode 在 v2.6.0 更新日志中宣布桌面版放弃 Electron，改用基于 Rust 的 Rune 实现原生桌面和网页版本。官方列出的数字包括最高快 100 倍、Windows 任务管理器中低至 40 MB（CPU）/ 90 MB（GPU）、安装包最多缩小 40%，这些是项目方的说法。同一版本还加入了实验性的 JavaScript 插件机制和自动化工作台等功能。

**[Tell HN: Opus5.5 safeguards trigger when asking about Huawei GPU, local models](https://news.ycombinator.com/item?id=50933107)**（[HN 讨论](https://news.ycombinator.com/item?id=50933107)，685 点，319 条评论，发布 2026-12-17 17:18 Asia/Shanghai）一位用户说，他请模型调研华为 Atlas 300i 显卡、如何用两张卡搭建本地模型运行环境、Linux 驱动和所需硬件等问题，却因「Frontier AI」被标记并被转到另一版本。评论区分歧明显：有人用同样的提示在无痕模式下顺利得到报告，也有人复现了被标记；有评论认为这类误拒的问题在于不确定性，账号状态、地区或分类器变化都可能让一个普通技术问题被拒。这些都是用户自述和讨论，未经独立核实。

**[Ask HN: Google disabled my company's billing mail out of the blue](https://news.ycombinator.com/item?id=50936177)**（[HN 讨论](https://news.ycombinator.com/item?id=50936177)，597 点，232 条评论，发布 2026-12-17 22:24 Asia/Shanghai）一位用户说，公司用来接收所有订阅和账单的邮箱被 Google 突然停用，登录时陷入短信验证循环，无法申诉，还因此无法访问通过该账号 OAuth 登录的多个账户。评论中有人认为账号很难找回，有人建议把重要邮箱迁到自有域名或其他邮件服务商，也有人提到近期有人因重复领取 Gemini 新用户优惠而被封。这是个人陈述，Google 方面的原因未在帖中得到说明。

**[Claude Conjectures](https://www.anthropic.com/conjectures)**（[HN 讨论](https://news.ycombinator.com/item?id=50938868)，428 点，244 条评论，发布 2026-12-18 01:05 Asia/Shanghai）Anthropic 12 月 17 日宣布，其分子生物学团队过去两个月与 Claude 智能体团队一起分析公开的基因组数据，产生了数以万计的候选发现；公司从中整理出数百条，作为开放目录「Claude Conjectures」发布，并启动最高 1 亿美元的资助计划，供科学家进一步研究。官方举例包括：以八个字母而非三个字母为单位读取的遗传密码、一个此前被忽略但在人脑中活跃的基因、可能改造成医学工具的天然基因编辑器等。Anthropic 说明，「猜想」指有较强证据支持但尚未经实验证实的说法。

**[Reflections on xkcd's “Internet Friends”](https://www.standingpad.org/posts/2026/12/reflections-on-xkcd-s-internet-friends/)**（[HN 讨论](https://news.ycombinator.com/item?id=50931374)，376 点，273 条评论，发布 2026-12-17 13:55 Asia/Shanghai）作者 Maryam Sheikh 写道，自己出生在「旧互联网」末期，成长过程中网络已转向大型中心化社交平台，但近来仍对论坛、IRC 等旧日网络产生怀念。她认为，旧互联网虽然有很多问题，但当时确实更开放、不那么忙乱，论坛和 IRC 通常围绕特定主题，查看内容也不必先注册账号。

**[Unshredding the Epstein Files](https://thijs.net/posts/epstein-files-unshredded)**（[HN 讨论](https://news.ycombinator.com/item?id=50930817)，323 点，100 条评论，发布 2026-12-17 12:44 Asia/Shanghai）作者介绍，2019 年 8 月 FBI 搜查爱泼斯坦的私人岛屿时发现一袋碎纸，2021 年 FBI 实验室曾尝试复原。作者把司法部公开的 109 页扫描件交给 GPT-6.3 Astra，分离出 17,637 个碎片，再让多个智能体比对正反面和 FBI 的部分复原结果。作者称，在估计的 9,772 个碎片中放置了 8,768 个，并按司法部的规则对涉及受害者的内容做了遮盖。这些复原比例是作者自己的说法。

**[Google Search now forcing login after 30 results](https://www.seroundtable.com/google-search-login-30-results-42783.html)**（[HN 讨论](https://news.ycombinator.com/item?id=50928360)，304 点，174 条评论，发布 2026-12-17 08:17 Asia/Shanghai）Search Engine Roundtable 12 月 16 日报道，Google 搜索现在要求用户登录 Google 账号才能查看第三页以后的结果，这影响了追踪第四页（30 条结果）以后排名的 SEO 工具。报道给出的自测方法是退出登录后搜索，依次翻到第二、三页，再尝试进入第四页，此时 Google 会要求登录。

**[1Password autofill leaked name, email and partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak)**（[HN 讨论](https://news.ycombinator.com/item?id=50939439)，260 点，130 条评论，发布 2026-12-18 01:43 Asia/Shanghai）安全公司 Terra 的研究人员 12 月 17 日披露，1Password 的自动填充菜单在保险库解锁时，会把用户的姓名、电子邮箱和每张已存银行卡的前四位与后四位泄露给所访问的网页，网页甚至可以在后台、隐藏字段的情况下完成。研究人员说，网页看不到菜单内容，但能判断菜单高度，再通过在字段中填入猜测并观察菜单是否仍出现，逐字推断保存的信息。据其说明，银行卡位数泄露已在 8.12.48.25 版修复，姓名泄露在 8.12.50.20 版修复，但默认设置下邮箱仍会泄露，建议更新扩展并关闭「在自动填充建议中显示邮箱和用户名」。

其余首页条目：

- [UK House of Lords to be replaced with elected Senate](https://www.bbc.co.uk/news/live/c6n4e8gd77yrt)（[HN 讨论](https://news.ycombinator.com/item?id=50934614)，214 点，207 条评论）：BBC 直播报道英国首相伯纳姆提出废除上议院，详见上文全球头条。
- [CVE-2026-128988: PHP shell escaping bypass legacy charsets – command injection](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)（[HN 讨论](https://news.ycombinator.com/item?id=50936130)，214 点，84 条评论）：PHP 官方公告称，在某些旧式多字节字符集区域设置下，shell 转义可能漏掉元字符，导致命令注入，已在 8.2.37、8.3.38、8.4.29、8.5.14 和 8.6.1 中修复。
- [Keycloak authentication bypass/account takeover vulnerability](https://nvd.nist.gov/vuln/detail/cve-2026-127227)（[HN 讨论](https://news.ycombinator.com/item?id=50942394)，209 点，48 条评论）：NVD 记录 CVE-2026-127227，Keycloak 在身份代理登录流程中未记录是哪个用户完成了流程，拥有有效代理账号的攻击者可能以此登录任意本地用户，包括领域管理员；CVSS 3.1 评分 9.6。
- [Pixel art for an incompetent artist](https://www.jonashietala.se/blog/2026/12/14/pixel_art_for_an_incompetent_artist/)（[HN 讨论](https://news.ycombinator.com/item?id=50890124)，198 点，110 条评论）：一位自认不擅长画画的程序员分享把游戏原型改成像素风的过程。
- [USB Lidar](https://github.com/RemiFM/USB-LiDAR-VL53L9)（[HN 讨论](https://news.ycombinator.com/item?id=50937027)，173 点，50 条评论）：一个基于 VL53L9 飞行时间传感器和六轴 IMU 的小型 USB-C 激光雷达配件。
- [Go 1.28 Release Candidate is released](https://go.dev/doc/go1.28)（[HN 讨论](https://news.ycombinator.com/item?id=50938897)，156 点，61 条评论）：Go 1.28 发布说明草案，页面称预计 2027 年 2 月发布，列出可省略可推断的复合字面量类型、构建速度提升等变化。
- [Evolving a Coding Font for Astigmatism](https://healeycodes.com/evolving-a-coding-font-for-astigmatism)（[HN 讨论](https://news.ycombinator.com/item?id=50926093)，149 点，46 条评论）：作者为自己的散光演化出一款编程字体 Astigmo，强调易读和区分易混字符。
- [Bumbition – An alternative route to success in life](https://www.noahpinion.blog/p/bumbition)（[HN 讨论](https://news.ycombinator.com/item?id=50932152)，111 点，70 条评论）：Noah Smith 讨论一条不同于常规职业路径的成功方式。
- [Mojo v1.3.0](https://mojolang.org/releases/v1.3.0/)（[HN 讨论](https://news.ycombinator.com/item?id=50940786)，89 点，27 条评论）：Mojo 新版本加入枚举、联合类型和 guard 语句等。
- [Superconductivity in high-pressure hydrides confirmed near the ice point](https://www.mpic.de/6132695/superconductivity-in-high-pressure-hydrides)（[HN 讨论](https://news.ycombinator.com/item?id=50927911)，87 点，82 条评论）：马克斯·普朗克化学研究所称，用新制备方法确认镧钪氢化物在高压下于接近 0℃ 的温度超导，且结果更可重复。
- [Magnolia, a free post-quantum CA operated in Europe](https://blog.magnolia-ca.eu/hello/)（[HN 讨论](https://news.ycombinator.com/item?id=50942178)，81 点，10 条评论）：Geomys 宣布建设在欧洲运营的公共后量子证书颁发机构 Magnolia，通过 ACME 免费签发 Merkle Tree Certificates。
- [BX3D Engine for NES](https://www.bxfoundry.com/bx3d/)（[HN 讨论](https://news.ycombinator.com/item?id=50935913)，80 点，11 条评论）：在原版 8 位红白机上运行、没有 3D 加速的实验性 3D 场景方案。
- [Elliptic Curve Discrete Logs in L[1/2, 3.4=>2]](https://hexagonmath.org/2612.03048v1)（[HN 讨论](https://news.ycombinator.com/item?id=50926759)，77 点，23 条评论）：一篇论文称把任意椭圆曲线上离散对数的计算时间改进到 L[1/2, 2]。
- [Pangram Bounty Claimed](https://www.pangram.com/blog/false-positive-bounty-update-2026)（[HN 讨论](https://news.ycombinator.com/item?id=50944080)，59 点，13 条评论）：AI 检测工具 Pangram 宣布，其 2,500 美元的误报悬赏已被领取，获奖者找出了一篇被判为 AI 生成的人类写作文本。
- [Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM](https://openii.gs/)（[HN 讨论](https://news.ycombinator.com/item?id=50936289)，39 点，11 条评论）：增强型 Apple IIe 主板固件的独立重写版本，以 MIT 许可证发布。
- [Show HN: Whiteboard (YC W26) – code review for the 10k-line PR](https://whiteboard.build/)（[HN 讨论](https://news.ycombinator.com/item?id=50941287)，27 点，10 条评论）：面向大型拉取请求的代码审查工具，可用视频和架构图展示改动。
- [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed)（[HN 讨论](https://news.ycombinator.com/item?id=50944081)，14 点，3 条评论）：一种压缩率接近 zlib -9、解压速度接近 LZ4 的压缩器，仅支持 x86。
- [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](https://lukstei.com/dsh-plugins/)（[HN 讨论](https://news.ycombinator.com/item?id=50943885)，9 点，0 条评论）：为 DeepSeek Harness 编写的插件，提供看板、会话交接和 YAML 工作流等。
- [Sprites (YC W22) is hiring an AI harness engineer in San Francisco](https://www.workatastartup.com/jobs/131519)（[HN 讨论](https://news.ycombinator.com/item?id=50942629)）：招聘帖，链接返回 406，未显示点数。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要约在 2026-12-18 07:33 Asia/Shanghai（UTC+8）读取；使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）和美国（23424977）。星期五早晨的全球榜首是 [Epstein](https://x.com/search?q=Epstein)（约 102.8 万次），与上文国会推翻否决、爱泼斯坦档案法案成为法律一事相吻合。全球榜上还有 [Massie](https://x.com/search?q=Massie)（约 12.0 万）、[House of Lords](https://x.com/search?q=House%20of%20Lords)（约 4.1 万）、[Tommy Tuberville](https://x.com/search?q=Tommy%20Tuberville)（约 1.8 万）；House of Lords 对应上文英国上议院改革的新闻，Massie 和 Tuberville 本期未进一步核实具体由头。其余多为日语、体育和娱乐话题，不展开。

美国榜同样由 Epstein 居首，此外有 [Congress](https://x.com/search?q=Congress)（约 32.9 万）、[Senate](https://x.com/search?q=Senate)（约 31.3 万）、[#AvengersDoomsday](https://x.com/search?q=%23AvengersDoomsday)（约 24.7 万）、[The 15](https://x.com/search?q=The%2015)（约 15.5 万）、[Lutnick](https://x.com/search?q=Lutnick)（约 13.0 万）、[Massie](https://x.com/search?q=Massie)（约 12.0 万）、[The DOJ](https://x.com/search?q=The%20DOJ)（约 8.0 万）、[Blanche](https://x.com/search?q=Blanche)（约 3.6 万）、[Maxwell](https://x.com/search?q=Maxwell)（约 2.8 万）和 House of Lords。Lutnick 与上文商务部长听证会被要求辞职的报道相关；Blanche 是上文提到的司法部长。The 15 本期未核实所指。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。已在前几期写过的 AI 证明黎曼猜想、Anthropic 智能体数量、vibe coding 争论、AI 生成内容「slop」的反弹等，不再重写。

[Bank of America Names Broadcom Top Semiconductor Pick for 2027](https://x.com/i/trending/2132950715270111282)（更新时间 2026-12-17T16:16:40Z，合 2026-12-18 00:16 Asia/Shanghai）称，美国银行把博通列为 2027 年半导体首选，排在 Marvell、Coherent、美光和 Synopsys 之前，同时警告行业指数到明年初可能再跌 10%–15%；摘要提到博通上一财季营收增长 97% 至 354 亿美元。这些排名和数字都是平台摘要转述的说法。

[Shopify's Code Output Soars While Errors Plunge in AI Era](https://x.com/i/trending/2133403698927718897)（更新时间 2026-12-17T03:34:09Z，合 2026-12-17 11:34 Asia/Shanghai）称，Shopify 每周合并的拉取请求到 2026 年底接近 3,900 个，而每 10,000 个拉取请求的事故数降到 0.7，原因被归于在 Slack 中协作写代码的 AI 智能体 River。这些数字来自流传的图表和平台摘要，本期未找到原始出处核对。

[GIMP Bans AI-Generated Contributions from Repositories](https://x.com/i/trending/2133251606900568567)（更新时间 2026-12-17T00:51:21Z，合 2026-12-17 08:51 Asia/Shanghai）称，GIMP 推出严格政策，要求贡献者在合并请求中勾选确认所有提交均为人工创作，一些长期用户表示不满，认为这是姿态性做法。这与 HN 上关于开发工具和 AI 生成代码的讨论属于同一类议题。

[Ben Affleck Breaks Down AI as Pure Math in New Podcast](https://x.com/i/trending/2133329668270932241)（更新时间 2026-12-17T21:51:16Z，合 2026-12-18 05:51 Asia/Shanghai）称，本·阿弗莱克在 12 月 16 日发布的一期播客中否定 AI 有感知的说法，称其是「浮点运算」和「线性代数」，并提醒人们不要对机器产生情感错觉，还预测两年内每个应用里都会有小型 AI 模型。这是个人观点。

[Elon Musk Calls Traditional Education Pointless Amid AI Rise](https://x.com/i/trending/2133429035938021664)（更新时间 2026-12-17T18:04:28Z，合 2026-12-18 02:04 Asia/Shanghai）称，马斯克在与彼得·戴曼迪斯的对谈中认为，AI 和机器人的快速发展使正规学校教育显得过时；摘要也提到批评者认为这是在鼓吹依赖，并指出富豪仍把孩子送进精英学校。

[Google Rolls Out Free Gemini Agent Across Gmail, Drive, and More](https://x.com/i/trending/2133632304140648459)（更新时间 2026-12-17T21:50:13Z，合 2026-12-18 05:50 Asia/Shanghai）称，免费的 Gemini 智能体把 Gmail、日历、云端硬盘和网页整合在一个持续对话中，可处理早间优先事项、整理文件、研究和价格提醒等任务。

[Sam Altman Shares Jewish Faith and AI Morality Views](https://x.com/i/trending/2133361741132349907)（更新时间 2026-12-17T00:51:31Z，合 2026-12-17 08:51 Asia/Shanghai）称，奥尔特曼谈到自己的信仰，并谈到 OpenAI 在训练模型体现人类共同智慧和道德框架方面面临的挑战。

[1AU Technologies Emerges from Stealth at $1.6 Billion Valuation with Laser Defense Tech](https://x.com/i/trending/2133307558375117253)（更新时间 2026-12-16T21:14:53Z，合 2026-12-17 05:14 Asia/Shanghai）称，位于得州奥斯汀的 1AU Technologies 结束隐匿状态，融资 3.25 亿美元，投后估值 16 亿美元，开发用于反无人机的紧凑型半导体高能激光和高功率微波装置。融资数字是平台摘要的说法。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-18 07:31 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#习近平主席的G20峰会时间#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E4%B8%BB%E5%B8%AD%E7%9A%84G20%E5%B3%B0%E4%BC%9A%E6%97%B6%E9%97%B4%23)。实时榜中「檀健次蓝月亮全球品牌代言人」一条带广告标记，本期不列入正文。话题背景用媒体报道的网页搜索结果核对。

**[官方通报哈尔滨猪肉事件](https://s.weibo.com/weibo?q=%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A5%E5%93%88%E5%B0%94%E6%BB%A8%E7%8C%AA%E8%82%89%E4%BA%8B%E4%BB%B6)**（热搜第一，约 89.0 万）。[国务院食安办消息](https://www.moa.gov.cn/xw/zwdt/202612/t20261217_6490404.htm)称，针对媒体反映的黑龙江省哈尔滨市屠宰销售濒死猪肉问题，国务院食安办已对事件查处挂牌督办，责成黑龙江省彻查并依法严惩、严肃追责，农业农村部、市场监管总局已组成工作组赴当地督促指导。[北京日报报道的哈尔滨通报](https://xinwen.bjd.com.cn/content/s6b1ce310e4b039a8e2f4b74d.html)说，12 月 11 日媒体报道后，哈尔滨成立联合调查组，已控制相关责任人、查封有关现场。相关话题还有 [900多吨货病猪肉究竟占比多少](https://s.weibo.com/weibo?q=900%E5%A4%9A%E5%90%A8%E8%B4%A7%E7%97%85%E7%8C%AA%E8%82%89%E7%A9%B6%E7%AB%9F%E5%8D%A0%E6%AF%94%E5%A4%9A%E5%B0%91)和「哈尔滨病猪事件急需一个明确答案」。食品安全问题登上榜首，反映公众对监管结果的关注。

**[智驾免费将成历史](https://s.weibo.com/weibo?q=%E6%99%BA%E9%A9%BE%E5%85%8D%E8%B4%B9%E5%B0%86%E6%88%90%E5%8E%86%E5%8F%B2)**（约 31.1 万）。[虎嗅转载的赛博汽车文章](https://m.huxiu.com/article/4911988.html)梳理说，此前「多家车企回应智驾要收费」上热搜，源自一篇以消费者身份致电多家车企客服的报道，但真正改变规则的只有小鹏：小鹏 11 月 25 日宣布 2027 年第二季度起图灵 AI 智驾面向全球新购车用户开启订阅。文章还列出不同收费方式：理想、小米、零跑等把高阶智驾摊进车价，特斯拉 FSD 在中国为 6.4 万元一次性买断，蔚来 NOP+ 按月订阅 380 元。话题标题的说法比实际情况更绝对，各家策略仍在分化。

**[宇树科技35亿买理财研发不足3亿](https://s.weibo.com/weibo?q=%E5%AE%87%E6%A0%91%E7%A7%91%E6%8A%8035%E4%BA%BF%E4%B9%B0%E7%90%86%E8%B4%A2%E7%A0%94%E5%8F%91%E4%B8%8D%E8%B6%B33%E4%BA%BF)**（约 19.3 万）。据[新浪财经 12 月 17 日报道](https://finance.sina.com.cn/roll/2026-12-17/doc-inkekxkf7415406.shtml)，宇树科技 12 月 15 日晚公告，计划使用最高不超过 35 亿元的部分闲置募集资金购买保本型产品，期限不超过 12 个月；公司 2026 年前 9 个月研发开支为 2.63 亿元。报道说，公司解释募投项目建设周期约三年，部分募集资金在 12 个月内闲置，证券部回应 35 亿元是最大额度。上市仅四个月的机器人公司把大额募资用于现金管理，引发对其研发投入的讨论。

**[苹果收紧Apple账户限制](https://s.weibo.com/weibo?q=%E8%8B%B9%E6%9E%9C%E6%94%B6%E7%B4%A7Apple%E8%B4%A6%E6%88%B7%E9%99%90%E5%88%B6)**（约 19.0 万）。据[IT之家 12 月 17 日报道](https://www.ithome.com/1/043/734.htm)，苹果更新支持页面，Apple 账户新增针对中国大陆地区的 90 天换区等待限制：把账户地区切换至中国大陆需绑定 +86 手机号，成功切换后须等待 90 天才能再次更改地区；从 2027 年 1 月 21 日起，从中国大陆改到其他地区后，也须等待 90 天才能切回中国大陆。报道提醒，家庭组织者触发的等待期也适用于「家人共享」群组的所有成员。

**[美国四州起诉OpenAI等AI企业](https://s.weibo.com/weibo?q=%E7%BE%8E%E5%9B%BD%E5%9B%9B%E5%B7%9E%E8%B5%B7%E8%AF%89OpenAI%E7%AD%89AI%E4%BC%81%E4%B8%9A)**（约 13.2 万）。据 [TodayAI 报道](https://todayai.com.cn/news/state-attorneys-general-lawsuit-frontier-ai-existing-laws)，罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长星期三联合提起两党诉讼，被告包括 Alphabet、Anthropic、OpenAI、Meta、SpaceX，以及阿里巴巴、DeepSeek、Moonshot AI 等中国公司；原告请求法院叫停新的高风险 AI 系统的开发与发布，直到其安全性获得独立验证，并援引公共妨害、过失、「异常危险活动」等既有法律原则。原告认为约束前沿 AI 不需要等待国会通过新立法。

**[英伟达美股盘前大涨](https://s.weibo.com/weibo?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E7%BE%8E%E8%82%A1%E7%9B%98%E5%89%8D%E5%A4%A7%E6%B6%A8)**（约 17.0 万）。本期没有打开可核对涨幅的行情页面，不写具体数字。上文 BBC 报道了美国商务部长在参议院听证会上回应英伟达芯片流入中国的质疑。

其他社会话题：[死亡数月被发现中国留学生长期独居](https://s.weibo.com/weibo?q=%E6%AD%BB%E4%BA%A1%E6%95%B0%E6%9C%88%E8%A2%AB%E5%8F%91%E7%8E%B0%E4%B8%AD%E5%9B%BD%E7%95%99%E5%AD%A6%E7%94%9F%E9%95%BF%E6%9C%9F%E7%8B%AC%E5%B1%85)、[DeepSeek投资一家新成立公司的原因](https://s.weibo.com/weibo?q=DeepSeek%E6%8A%95%E8%B5%84%E4%B8%80%E5%AE%B6%E6%96%B0%E6%88%90%E7%AB%8B%E5%85%AC%E5%8F%B8%E7%9A%84%E5%8E%9F%E5%9B%A0)、[中国人更瘦却更易得糖尿病](https://s.weibo.com/weibo?q=%E4%B8%AD%E5%9B%BD%E4%BA%BA%E6%9B%B4%E7%98%A6%E5%8D%B4%E6%9B%B4%E6%98%93%E5%BE%97%E7%B3%96%E5%B0%BF%E7%97%85)、学生被露臀鞭打还要说谢谢、霍震霆卸任港奥委会会长霍启刚接棒。这些话题本期没有找到可核对的报道细节，只列标题，不展开。

娱乐、体育与生活速览：PEL官方给LGD道歉、后会友期正片删光文王线、一天三顿热饭把德国女友逼疯了、杨紫内娱唯一拥有四大平台顶级爆剧、王大陆、LGD猫猫谈S12K争议、怪不得老一辈觉得考公简单、上海女子买54元彩票中1717万大奖、星星人春晚吉祥物、云初令大结局口碑、高迪回应与大美离婚、雪中悍刀行、赵心童创两项纪录、孙颖莎伤病中坚持参赛、歌手2027名单、泡泡玛特回应星星人春晚吉祥物等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析近约 7–10 天、时长约 15 分钟以上的访谈，频道页采集约在 07:32 Asia/Shanghai（UTC+8），再打开视频页取得发布时间、时长和官方简介。名单内近几天的节目大多已在前几期写过：a16z 的 11 位投资人一期、All-In 的 Andy Jassy 一期、The Pragmatic Engineer 的 Angie Jones 一期、Lenny's Podcast 近两期、YC 的 DoorDash 一期、Latent Space 的 Harbor 一期等，均已在查重档案中，不再重写。本期找到五条此前未写过的新节目。

**[The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain](https://www.youtube.com/watch?v=SX1e13JPYvA)**（Latent Space，1 小时 19 分 51 秒，发布时间 2026-12-17 06:00:20 PT，合 2026-12-17 22:00:20 Asia/Shanghai）嘉宾是 LangChain 的哈里森·蔡斯和朱莉娅·肖滕斯坦，由 swyx 和 Vibhu 主持。官方简介提出的问题是：LangChain 做了一个编程智能体和一个销售智能体，团队正在讨论是否把它们合并，一家公司到底需要多少个智能体。章节包括智能体治理、从任务到目标、从反馈中学习、Open SWE 如何发展为内部通用智能体 Robin、一个通用智能体还是三个专用智能体、记忆与技能的区分、LangSmith Engine 如何发现反复出现的失败、可穿戴设备记忆以及录音与同意等。简介中提到的 LangChain 估值是节目列出的章节标题内容，属于节目方说法。

**[🔬 A GPU for Biology — Adrian Veres & Sam Sinai, Dyno Therapeutics](https://www.youtube.com/watch?v=2AP6Cdi0Csk)**（Latent Space，1 小时 55 分 44 秒，发布时间 2026-12-16 18:10:23 PT，合 2026-12-17 10:10:23 Asia/Shanghai）这是 Latent Space「AI for Science」系列的一期，嘉宾是 Dyno Therapeutics 联合创始人阿德里安·维雷斯和萨姆·西奈，由 Brandon Anderson 和 RJ Honicky 主持。官方简介说，两人对一个问题思考了多年：如果知道哪些细胞需要基因药物，怎样把它送到这些细胞。简介提到，维雷斯把他们的实验室比作 GPU，并行开展大量实验的意义在于从失败中学到东西；西奈则把问题看作一种「对齐」问题：模型可以很好地预测实验室里发生的事，却仍可能对病人身上发生的事判断错误。章节还包括动物实验能告诉人们什么、临床试验如何帮助模型、基础模型的位置、AI 智能体在哪些地方为科学家节省时间等。

**[What's Next in AI for 2027? RSI, Biology, Robotics & Cybersecurity](https://www.youtube.com/watch?v=mWmSEsssR9Y)**（No Priors，28 分 7 秒，发布时间 2026-12-17 03:00:15 PT，合 2026-12-17 19:00:15 Asia/Shanghai）这是 No Priors 的年终一期，由 Elad Gil 和 Sarah Guo 回顾 2026 年的 AI 进展并展望 2027 年。官方简介称，今年 AI 不只是变快，可能在一个月内出现了几十年甚至一个世纪的进步，这是节目方的说法。话题包括 AI 原生药物发现，以及监管而非科学可能才是制药业真正的瓶颈；简介还提到 Claude 在 30 分钟内学会使用机械臂、AI 驱动的硬件设计、从单个智能体转向智能体团队、网络安全领域即将到来的「vulnpocalypse」，以及递归自我改进（RSI）的精确定义。简介说，Elad 预测明年 99% 的人几乎不会注意到 AI，而深入使用 AI 的 1% 会呈指数级前进。

**[How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI](https://www.youtube.com/watch?v=K-7ml6dpVJo)**（No Priors，48 分 32 秒，发布时间 2026-12-11 18:05:05 PT，合 2026-12-12 10:05:05 Asia/Shanghai）嘉宾是 Cognition 联合创始人兼首席执行官斯科特·吴（Scott Wu）。标题和官方简介中「两年做到 13 亿美元收入」是节目方的说法。简介说，他谈到 Cognition 为什么不绑定单一模型、花旗银行如何用 Devin 削减外包支出、为什么个体黑客如今具备国家级攻击能力，以及递归自我改进如何改变下一代 AI 模型的构建方式；他还表示，AI 不会消灭软件工程岗位，反而会创造更多岗位。章节包括「SaaS 末日」是否被夸大、安全与对齐、模型能力与默认行为、AI 在机器人和生物学中的应用等。

**[Why Venture Capital May Still Be Too Small](https://www.youtube.com/watch?v=3lLpaKWWtYQ)**（a16z，52 分 21 秒，发布时间 2026-12-17 08:46:29 PT，合 2026-12-18 00:46:29 Asia/Shanghai）a16z 的 Jen Kha 和 David George 与 StepStone Group 专注风险投资和成长股权的合伙人 Brian Borton 对谈。官方简介说，风险投资正在变大，但 Borton 认为机会扩张得更快；讨论涉及仅因规模大就否定大型风险基金为何忽略了这一资产类别的变化、风险回报背后的幂律、集中持有的意义、公司更长时间保持私有如何扩大可投资市场，以及 AI、机器人、国防、医疗等行业正在产生资本密集但仍能带来高资本回报的企业。章节还包括 AI 并购整合、泡沫担忧与长期视角、为什么风险投资可以扩张，以及对 LP 的建议。

## 8. 本月阅读与今日书摘

今天是星期五。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期五的早报仍写在开盘前：黄金较上一期早报回升约 0.61%，人民币官方中间价和市场化参考汇率都小幅走弱，A 股 12 月 17 日上证微跌、深成指微涨。北京早晨气温 −4.0℃，比昨天回暖，今天白天晴、最高 0℃。本地方面，海淀区十八届人大一次会议 12 月 17 日闭幕并选出新一届领导班子；昌平区两会继续推进，首场新闻发布会聚焦科创与产业布局。国际新闻的焦点是美国国会推翻特朗普对爱泼斯坦档案法案的否决，菲律宾副总统萨拉·杜特尔特被弹劾定罪并罢免，欧盟对 TikTok 开出 19.1 亿欧元罚款；泽连斯基则回击特朗普关于乌克兰不想和平的说法。技术圈里，Mistral 发布开放权重的 Mistral 5 Nano 和 Flash，Anthropic 发布由 Claude 辅助产生的生物学「猜想」目录并提供最高 1 亿美元资助，1Password 自动填充泄露信息和 PHP、Keycloak 的高危漏洞提醒了客户端与身份系统的风险；加拿大 C-22 法案引发的监控争议也在 HN 上引发大量讨论。微博上，哈尔滨病死猪肉事件的官方督办、智驾是否收费、宇树科技拿 35 亿元闲置募资理财和苹果账户换区限制是讨论较多的话题。油管本期有五条新节目，其中 Latent Space 与 LangChain 的一期围绕「一家公司到底需要多少个智能体」展开，No Priors 的年终一期则把递归自我改进和网络安全的「vulnpocalypse」放在一起讨论。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
