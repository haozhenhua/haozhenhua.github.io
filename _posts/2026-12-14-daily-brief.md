---
layout: post
title: "早报 · 2026-12-14"
date: 2026-12-14 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-14 07:32:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/14/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 14 日（星期一）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:32 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:32，原文页与区人大、区政协网站约在 07:33–07:37；油管频道页约在 07:35，节目页随后再取发布时间、时长和官方简介；X 热榜与平台新闻摘要约在 07:36。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 用 curl 请求时返回 403，改用网页抓取工具读取同一 RSS 后成功，本期照常列入。《纽约时报》World 正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。BBC 中文 RSS 条目链接为繁体路径，本期改用对应的繁体正文页。海淀区人大网站 hdrd.bjhd.gov.cn 的 http 请求返回空响应、https 又跳回 http，本期改用网页抓取工具读取其专题页。今天是星期一，写稿时 A 股尚未开盘：上证指数与深证成指采用 12 月 11 日（星期五）收盘价；当日 09:15 的人民币中间价尚未公布，采用 12 月 11 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期一，写稿时早于 09:15 中间价和 09:30 开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,735.22 美元/盎司 | 较上一期早报（2026-12-13 07:27:27 Asia/Shanghai (UTC+8)）+3.80（+0.10%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3735.219971，报价单位为美元/盎司；上一期早报入库的同源读数为 3,731.42。接口 updatedAt 为 2026-12-13T23:31:59Z（合 2026-12-14 07:31:59 Asia/Shanghai）。 | 采集 2026-12-14 07:32 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7088 | 较上一发布日（2026-12-10）的 6.7053 上调 0.0035 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条仍为 12 月 11 日（星期五）已公布的中间价；当日 09:15 的中间价采集时尚未公布。同批返回的上一发布日为 12 月 10 日的 6.7053。接口时间戳 tstext 为 2026-12-14 07:32:28。 | 采集 2026-12-14 07:32:28 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.6956 | 较上一期早报（2026-12-12 08:02:32 Asia/Shanghai (UTC+8)）+0.003559（+0.053%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Sun, 13 Dec 2026 00:02:32 +0000（合 2026-12-13 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Mon, 14 Dec 2026 00:35:42 +0000（合 2026-12-14 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 12 月 13 日这次日更。上一期早报入库的市场化参考汇率为 6.692041，其接口更新时间为 2026-12-12 08:02:32 Asia/Shanghai。 | 采集 2026-12-14 07:32 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,629.10 | 较昨收 3,652.71 −23.61（−0.65%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 11 日（星期五）收盘价，开盘 3,616.70，最高 3,634.02，最低 3,604.43，行情时间戳 20261211161427。今天是星期一，采集时 A 股尚未开盘，本期采用最近一个交易日（12 月 11 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,629.0979、−23.6099、−0.65%，价格一致。东方财富本期返回 502，未能交叉核对。 | 采集 2026-12-14 07:32 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,684.36 | 较昨收 10,795.10 −110.74（−1.03%） | 同一组腾讯财经接口，12 月 11 日收盘价，开盘 10,571.95，最高 10,741.99，最低 10,530.46，行情时间戳 20261211161412。新浪财经交叉核对为 10,684.36、−110.742、−1.03%，一致。东方财富同期不可用。 | 采集时间同上 |

周末过后，黄金读数重新变动，较上一期早报上涨约 0.10%；市场化参考汇率完成了一次日更，较上一期早报高 0.003559，人民币对美元的市场化参考价继续略弱。官方中间价仍是 12 月 11 日那一笔，较上一发布日上调 0.0035。A 股仍是 12 月 11 日的收盘：上证下跌约 0.65%，深成指下跌约 1.03%，今天开盘后才会有新的交易数据。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期返回成功。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/14 07:20）：气温 −6.1℃，体感 −11.3℃，西北风、风力 3 级、风速 3.6 米/秒，湿度 37%，气压 1038.0 百帕，降水量 0.0。采集时间为 2026-12-14 07:32 Asia/Shanghai（UTC+8）。预警列表为空。

**今日（12 月 14 日，星期一）预报：** 白天晴，最高 −1℃，北风微风；夜间晴，最低 −9℃，北风微风。

**未来 2–3 天展望：**

- 12 月 15 日：白天多云，最高 −1℃，北风微风；夜间阴，最低 −6℃，西风微风。
- 12 月 16 日：白天阴，最高 0℃，西南风微风；夜间晴，最低 −7℃，北风微风。
- 12 月 17 日：白天晴，最高 2℃，北风微风；夜间晴，最低 −7℃，北风微风。

公开页与接口均标明站点为「北京」。早晨实况比昨日同一时段的 −1.8℃ 明显更冷，体感低至 −11.3℃，风力也从微风升到 3 级。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。周末海淀区政府网站的海淀动态、政务动态列表最新仍停在 12 月 11 日，部门动态、街镇动态停在 12 月 9 日，均已写过；但海淀区政协、区人大网站在 12 月 13 日发布了区「两会」相关稿件，此前未写。昌平区政府网站的昌平快讯和 APP 新闻列表最新仍是 12 月 10–11 日的稿件，本期补几条前几期未选用的街镇和部门稿，并续报新一届区委领导班子。

#### 海淀区

**[政协北京市海淀区第十二届委员会第一次会议隆重开幕](https://hdzx.bjhd.gov.cn/2019/zt/zxdsejdychy/hyzx/202612/t20261213_4839908.shtml)**（海淀区政协网站，2026-12-13）12 月 13 日，政协北京市海淀区第十二届委员会第一次会议开幕，区委书记王少峰、区长许心超等区领导到会祝贺。李伟受十一届区政协常委会委托作工作报告，回顾五年履职，并对未来五年区政协工作提出强化政治引领、服务中心大局、广聚共识、优化协商机制、加强自身建设五方面建议；王伟丽作提案工作报告，称区政协十一届一次会议以来共收到各类提案 1252 件，经审查立案 1098 件，全部立案提案均完成办理答复。「模拟政协」活动的师生代表在主会场列席会议。

**[海淀模拟政协走进真实履职实践](https://c.m.163.com/news/a/LE2N640805340G59.html)**（「北京海淀」官方网易号，2026-12-14 00:11）稿件写，12 月 13 日，44 位模拟政协参与校师生代表受邀列席区政协十二届一次会议开幕会。海淀区已发展至 78 所模拟政协参与校，其中 13 所大学、48 所中学、16 所小学以及中国空间技术研究院神舟学院；区政协注重把有价值的模拟提案转化为委员提案，超出海淀事权范围的优秀模拟提案，还可通过北京市或全国政协委员转化为个人提案或社情民意信息。

**海淀区第十八届人民代表大会第一次会议开幕前的准备。** 据海淀人大网站专题页 [北京市海淀区第十八届人民代表大会第一次会议](http://hdrd.bjhd.gov.cn/ztzl/1801/)，12 月 13 日下午代表陆续报到，同日下午举行预备会议：听取代表资格审查情况的报告，通过会议议程，选举产生主席团及秘书长和两个审查委员会。专题页还写，12 月 13 日晚开幕前组织了代表询问活动，代表与区人大常委会工作机构、区政府各职能部门、区法院、区检察院等部门面对面问答。会议将于 12 月 14 日开幕，议程包括听取和审议区政府、区人大常委会、区法院、区检察院工作报告，审查计划和预算，并选举新一届区人大常委会、区政府、区监察委员会和法检「两长」。代表报到稿：[肩负使命赴盛会 代表今日报到](http://hdrd.bjhd.gov.cn/ztzl/1801/yw/202612/t20261213_4839896.htm)；预备会稿：[区十八届人大一次会议举行预备会](http://hdrd.bjhd.gov.cn/ztzl/1801/yw/202612/t20261213_4839898.htm)。

#### 昌平区

**续报：新一届昌平区委领导班子。** [新一届北京昌平区委领导班子亮相](https://news.bjd.com.cn/2026/12/13/12066347.shtml)（京报网转载「长安街知事」，2026-12-13）据「北京昌平」微信公众号消息，12 月 11 日下午，中共北京市昌平区第七届委员会第一次全体会议召开，选举产生七届区委常委会委员和书记、副书记。甘靖中、刘晓东、冷强田、陈祥、张庆武、柳强、马亚军、翟刚学、刘卫华、刘成珠、林宇当选常务委员会委员；甘靖中当选书记，刘晓东、冷强田当选副书记。12 月 13 日早报写过党代会闭幕并选出七届区委委员，本条是七届一次全会选出的常委会和书记、副书记名单。

**[【跃升发展年】兴寿镇：四堂课练出一批村级议事“明白人”](https://www.bjchp.gov.cn/cpqzf/zj/zjxw/2026121117015630392/index.html)**（兴寿镇，2026-12-11）为推进兴寿镇党建引领基层治理现代化三年行动计划，兴寿镇自 11 月 12 日起围绕协商议事连续举办四场赋能培训，镇牵头科室负责人、各村项目联系人及议事主持人累计 139 人次参训。四场培训依次解决「为什么议」「议什么」「怎么开会」「能不能主持下来」，最后一场用四个真实议题分组演练。

**[交叉互查补短板 筑牢交通运输安全防线](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026121110194099586/index.html)**（区交通局，2026-12-11）2026 年 12 月 7 日，昌平区交通局赴海淀运输管理分局开展交通运输安全生产交叉互查，采取查阅台账、现场检查、座谈交流相结合的方式，围绕货运行业日常监管、执法检查标准、隐患闭环治理、车辆动态监控值守等交流经验。

**[砥砺奋进 强农报国！师生同上一堂“耕读京华”大思政课](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121011165551822/index.html)**（北京昌平 APP，2026-12-10）12 月 9 日，位于昌平的北京农学院举行 2026 年优秀学生表彰大会，师生同上一堂「耕读京华」大思政课。活动设置「厚德先锋」「笃行先锋」「博学先锋」「尚农先锋」四个篇章，国旗护卫队宣讲代表讲述了护旗故事，多名学生代表分享了受资助后潜心向学、参与助农实践的经历。

**[外军学员登上居庸关“感知中国”](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120917000429075/index.html)**（北京昌平 APP，2026-12-09）来自多个国家的百余名外军学员及家属到昌平的居庸关长城，开展以「感悟中华文明、读懂中国国防、增进国际友谊」为主题的研学活动。学员们对居庸关的关城布局、城墙构筑和攻防设施等古代军事防御体系兴趣浓厚，并询问其历史沿革。

## 3. 全球头条

《卫报》World RSS 本次 curl 请求返回 403，网页抓取工具读取成功，本期列入。《纽约时报》只根据 World RSS 的标题与摘要改写。路透社、美联社本期不可用。昨日已写过的比利时首相辞职、密尔沃基清真寺枪击、美国参议院拨款避免停摆、加拿大与印度贸易协议、普京德蒙回西班牙等，不再重写。

**续报：[Serbia explosion death toll rises to 14 as thousands still displaced](https://www.bbc.co.uk/news/articles/cm4gn5dd5w29o)**（BBC，发布 2026-12-14 04:14 Asia/Shanghai，修订 2026-12-14 04:59 Asia/Shanghai）BBC 报道，贝尔格莱德附近 Barič 镇炸药厂爆炸的死亡人数升至 14 人，仍有 6,000 多名居民无法回家；事故造成 1,700 多人受伤，原因仍不清楚，官员提醒不要妄加猜测。代理总统丘皮奇称，所有军事和国防工业设施已加强安保，现场局势正「逐渐」稳定，但仍有「残留物质」发生爆燃。工厂负责人向塞尔维亚国家电视台表示，最初的爆炸发生在用自动化流程干燥炸药的建筑内，而这套流程「本应绝对安全」，随后飞起的设备可能引发其他区域的爆炸。特别检察部门负责调查，但出于安全原因目前只能查看工厂周边；公共卫生部门仍建议当地自来水不宜饮用。12 月 13 日早报写过这次爆炸当时至少 11 人死亡，本条是死亡人数上升和善后情况。《纽约时报》RSS 摘要称，调查人员仍没有答案，并提到另一处军用车辆工厂的火灾：[Serbian Factory Blasts Fit a Pattern of Mayhem](https://www.nytimes.com/2026/12/13/world/europe/serbia-explosion-russia-ukraine.html)。《卫报》RSS 摘要称，塞尔维亚开始为期三天的全国哀悼：[Serbia begins three days of mourning after deadly blast at explosives factory](https://www.theguardian.com/world/2026/dec/13/serbia-three-days-of-mourning-deadly-blast-explosives-factory)。

**[習近平赴美出席G20峰會：接機規格、貿易、AI、能源等四大看點](https://www.bbc.com/zhongwen/articles/cqevrm89mlyro/trad)**（BBC 中文，发布 2026-12-13 11:08 Asia/Shanghai）BBC 中文梳理习近平赴美国迈阿密出席 G20 峰会的看点：这是他继 9 月国事访问之后第二次访美，也是中美元首今年第四次会晤；白宫确认特朗普将在峰会后与习近平举行小规模双边晚宴。文章列出接机规格、贸易宣言能否达成、AI 监管与能源等议题：普京不亲自出席，由外长拉夫罗夫率团；能源方面，伊朗战事推高油价，文章称美国柴油零售价 9 月一度比战前高出 94%。[新华社](https://www.news.cn/politics/leaders/20261214/f53af74a6f334c7aa077f1d8d4bfba32/c.html)报道，当地时间 12 月 13 日上午习近平乘专机抵达迈阿密，美国政府高级官员到机场迎接。《纽约时报》RSS 摘要称，部分稀土金属价格已涨到中国国内价格的 100 多倍，供应中断可能威胁英伟达先进芯片的生产：[Rare Earth Shortages Raise the Stakes for Trump’s Meeting With Xi](https://www.nytimes.com/2026/12/13/business/china-us-rare-earths.html)。

**续报：[A year on from Bondi shooting, a divided Australia looks for hope](https://www.bbc.co.uk/news/articles/c3dx1e4l99yno)**（BBC，发布 2026-12-14 03:02 Asia/Shanghai）今天是 2025 年 12 月 14 日邦迪海滩枪击案一周年，袭击造成 15 人死亡，最年幼的遇难者是刚满 10 岁不久的 Matilda Britvan。BBC 写，犹太社区中许多人不满政府未能遏制反犹主义上升，情报和安全机构也因可能漏掉的预警受到质疑；澳大利亚全国伊玛目委员会主席说，许多穆斯林家庭如今对自身安全更加焦虑。澳大利亚国立大学的政治学荣休教授 John Warhurst 认为，这场悲剧「really struck at the heart of the belief systems of Australians」。针对这起事件的皇家委员会定于 12 月 18 日公布调查结果；被控枪手 Naveed Akram 面临包括谋杀、谋杀未遂和恐怖主义在内的 78 项指控。12 月 7 日早报写过 12 月 6 日在邦迪海滩举行的纪念活动，本条是周年当天的回顾。《纽约时报》RSS 摘要称，许多人曾希望国家在惨案后更加团结，但这些努力仍在进行中：[A Year After Bondi Massacre, Australia Struggles for Unity](https://www.nytimes.com/2026/12/13/world/australia/bondi-massacre-anniversary.html)。《卫报》有周年直播：[Bondi anniversary latest updates](https://www.theguardian.com/australia-news/live/2026/dec/14/bondi-beach-terror-attack-one-year-anniversary-ntwnfb)。

**续报：[Family of slain chef Liang Jie Cai calls for unity as rallies honour him across US](https://www.bbc.co.uk/news/articles/c9n70n1j32m6o)**（BBC，发布 2026-12-13 07:17 Asia/Shanghai，修订 2026-12-14 03:22 Asia/Shanghai）BBC 报道，星期六美国各地有数十万人参加悼念纽约华裔厨师梁杰财的游行。在布鲁克林的守夜活动上，梁杰财的家人呼吁团结；检方没有对三名被控未成年人提起仇恨犯罪指控，其中包括案发时 12 岁的男孩。特朗普政府为梁杰财的家人发放了赴纽约的签证，家人预计出席下星期五的葬礼。家人的律师说，家人的信息是「unity and solidarity」。前几期早报写过此案及围绕谷爱凌等名人的舆论，本条是全美悼念集会和家人抵达美国的后续。BBC 中文也有报道：[美國多地舉行悼念集會，遇害廚師梁傑財的家人呼籲團結](https://www.bbc.com/zhongwen/articles/c60md77jgkwlo/trad)。

**[Republicans win last two House seats of midterms following Louisiana runoffs](https://www.bbc.co.uk/news/articles/cky86e85y1p2o)**（BBC，发布 2026-12-13 19:33 Asia/Shanghai）据 BBC 的美国合作方 CBS 预测，共和党在路易斯安那州的决选中赢得中期选举最后两个国会席位，两位当选人是 Gabe Firment 和 Blake Miguez。民主党此前已在全国投票中获得众议院控制权，决选后众议院席位为民主党 260 对共和党 175；BBC 称，这是民主党自 1992 年以来在众议院取得的最大多数。民主党还以 56 对 44 赢得参议院。

**[How Ukrainians Seized Professor Molchanov, a Russian Research Vessel](https://www.nytimes.com/2026/12/13/world/europe/ukraine-russia-professor-molchanov-ship-naftogaz-svalbard.html)**（《纽约时报》，RSS 时间 2026-12-13 20:24 Asia/Shanghai）RSS 摘要称，俄罗斯从乌克兰攫取了数十亿美元资产，为追回其中一小部分并表明立场，乌克兰方面在「世界之巅」设下圈套，扣押了俄罗斯考察船「Molchanov 教授」号。正文页本期返回 403，细节未能核对。

**续报：[Eisenkot Gets to Work in Israel Even as Protests Erupt](https://www.nytimes.com/2026/12/13/world/middleeast/eisenkot-israel-protests.html)**（《纽约时报》，RSS 时间 2026-12-14 03:47 Asia/Shanghai）RSS 摘要称，以色列新总理艾森科特誓言弥合国家内部分歧，但数千人在夜间走上街头谴责他的政府。《卫报》RSS 摘要称，内塔尼亚胡支持一场暴力、带有种族主义色彩的反政府抗议，特拉维夫有警察受伤，有人袭击记者：[Benjamin Netanyahu endorses violent, racist Israeli anti-government protest](https://www.theguardian.com/world/2026/dec/13/violence-chants-of-death-to-arabs-israeli-anti-government-protest)。前几期写过艾森科特就任总理，本条是其执政初期的抗议。

**[中國汽車正在全球取代日本車嗎？相似的劇本，迥異的時代](https://www.bbc.com/zhongwen/articles/cvn0d7n64djwo/trad)**（BBC 中文，发布 2026-12-13 13:02 Asia/Shanghai）BBC 中文援引市场研究机构 Dataforce 的数据称，2026 年第三季度中国品牌在欧洲的注册量同比增长约一倍，市场份额达 12.7%，首次在一个完整季度内超过日本品牌的 11.9%。文章还援引 Mobility Global 的数据称，今年前 9 个月中国车企海外销量达 434 万辆，同比增长 51%；但在可比较的 93 个市场中，日系仍在 54 个市场领先。文章提到，12 月 9 日美国众议院通过法案，拟禁止中国汽车在美国进口、销售甚至生产，禁令至少持续至 2042 年。

**[Plan for 1m datacenters in space would come at ‘significant cost’ to humans and environment](https://www.theguardian.com/us-news/2026/dec/13/trump-approval-1m-space-datacenters-reckless-experts-say)**（《卫报》，RSS 时间 2026-12-13 23:54 Asia/Shanghai）RSS 摘要称，美国联邦通信委员会批准了 SpaceX 名为 Starmind、由一百万个轨道数据中心组成的网络的许可申请，许可期 15 年，并且没有进行环境审查，理由之一是太空不属于美国领土；倡导者认为这一决定令人震惊，并称联邦法律要求依法进行环境审查。蓝色起源等公司也在寻求类似授权。

**[投了500份求職申請仍沒回音：中國頂尖大學優異生的求職之戰](https://www.bbc.com/zhongwen/articles/cmz6q44729exo/trad)**（BBC 中文，发布 2026-12-13 18:23 Asia/Shanghai）BBC 中文与英文版讲述一名顶尖大学传媒专业毕业生的求职经历：她一年多投出 500 多份求职申请，最终得到的三个录用都不理想，最后回到黑龙江阿城的家中。报道把个人经历放在毕业生就业压力和东北老工业城市人口外流的背景下。英文版：[500 applications and no luck: A top student's battle to find a job in China](https://www.bbc.co.uk/news/articles/crwy4kgk9q32o)。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page 接口](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集时间为 2026-12-14 07:32 Asia/Shanghai（UTC+8）。首页第一条「I found re-used images in Alzheimer's papers」已在 12 月 13 日早报写过，本期不再展开。原文链接检查中，mlq.ai 返回 403，Cisco 社区页返回 403，Ars Technica 返回 405，均不是 404，仍予列出；HDCP 一文改用 Internet Archive 存档核对内容。

**[Ask HN: What are you optimistic about?](https://news.ycombinator.com/item?id=50872798)**（584 点，1,125 条评论，发布 2026-12-13 12:16 Asia/Shanghai）发帖人称这是仿照 edge.org 年度问题做的系列提问。讨论很快集中到 AI：有人认为「未来是光明的」，也有人说自由职业艺术家的收入已经减半，担心其他工作也会如此；一位正在找工作的开发者说，AI 能帮他写出不错的代码，但找工作「proving to be extremely difficult」。这是本期首页讨论最多的帖子。

**[Disappearing White Christmas](https://www.adriankrebs.ch/blog/white-christmas/)**（[HN 讨论](https://news.ycombinator.com/item?id=50874752)，372 点，202 条评论，发布 2026-12-13 18:33 Asia/Shanghai）作者用 1951 年以来的积雪深度记录，统计美国 28 个都会区、德国奥地利瑞士 22 个大城市以及波兰捷克 14 个城市在圣诞早晨是否有至少约一英寸（欧洲为 3 厘米）积雪。按 NOAA 的定义，圣诞早晨地上有雪就算「白色圣诞」，不一定当天下雪。图表显示，近年这些地区出现白色圣诞的城市比例整体低于上世纪六七十年代；2010 年德国出现 1969 年以来最冷的 12 月，当年 22 个德语区城市中有 18 个是白色圣诞。作者也提到，狄更斯成长于英国一个异常寒冷的十年，《圣诞颂歌》里的雪景影响了后人对圣诞的想象。

**[First steps on a new server](https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/)**（[HN 讨论](https://news.ycombinator.com/item?id=50876802)，353 点，166 条评论，发布 2026-12-13 22:28 Asia/Shanghai）作者整理了自己十年来在多家服务商的服务器上反复使用的初始化步骤：全新安装 Linux，使用一个大根分区加大 swap，服务器上偏好稳定、支持周期长的 Debian；配置域名的 A 与 AAAA 记录；首次以 root 登录后修改密码、更新系统，创建带 sudo 权限的普通用户，之后都用这个账户操作；尽早把家目录当作 Git 仓库来管理 dotfiles。文章定位是个人备忘，也希望对别人有用。

**[AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/)**（[HN 讨论](https://news.ycombinator.com/item?id=50869724)，333 点，105 条评论，发布 2026-12-13 05:18 Asia/Shanghai）据 MLQ 报道及其所引的 Binary Ninja 博客，Vector 35 研究员 Xusheng Li 借助 AI 智能体分析了 814 个显示器固件文件，涉及三星、LG、华硕、技嘉等品牌的 303 款型号，找回 12 个 HDCP 2.x 私钥。报道称，这些密钥通过了验证，能够解密包括 Netflix 在内的受保护 4K HDMI 视频流；研究者没有公开原始密钥。报道还说，HDCP 授权机构 DCP 目前公布的 HDCP 2.x 吊销列表为空，因为吊销共享密钥可能让最多 303 款零售显示器的合法用户无法正常播放 4K 内容。评论中有人指出，一些显示器支持 HDCP，却没有提供固件更新途径。

**[Memory safe C and C++, checked at compile time](https://safe-c-project.github.io/)**（[HN 讨论](https://news.ycombinator.com/item?id=50873078)，332 点，237 条评论，发布 2026-12-13 13:21 Asia/Shanghai）Safe C 与 Safe C++ 项目接受 ISO C 和 C++ 的一个可检查子集，拒绝 `new`/`delete`、指针运算、悬空引用等容易出错的写法，并在报错时指出安全的替代写法，例如用 `std::span` 代替裸指针加长度。它可以作为静态分析在本地或 CI 中运行，也可以作为编译器使用；项目称，在无法静态证明安全的索引处加入运行时边界检查后，大多数移植项目的运行时开销在 0% 到 9% 之间。项目页面列出的证据包括：核心逻辑在 Lean 中证明可靠，46 条规则得到证明，拦截了 21 个真实 CVE，8,330 个 NIST Juliet 测试用例没有漏报，并移植了 23 个库。

**[AI is writing the equivalent of the public internet every 15 days](https://www.sid.ai/research/llm-output-vs-human-text)**（[HN 讨论](https://news.ycombinator.com/item?id=50879862)，292 点，215 条评论，发布 2026-12-14 03:06 Asia/Shanghai）SID Research 的这份研究（页面标注日期为 2026 年 11 月 14 日）估算，到 2026 年 12 月，大模型生成的输出 token 数可能已达到人类在所有数字来源中所写文本的 1.7 倍。研究用三种方法估算，2026 年全球大模型处理的 token 总量约为 200 至 230 千万亿，其中约 6.5% 是输出 token；并估算人类累积的数字文本约 8.7 千万亿 token，其中公开可索引网页约 0.6 千万亿。作者据此认为，2026 年大模型输出 token 在 2 月初就超过了公开网页的文本量，2026 年大模型大约每 15 天就生成相当于整个公开网页的输出 token。这些都是研究方的估算。

**[I turned my hometown into a 144 km² open world by talking to an old Echo Dot](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/)**（[HN 讨论](https://news.ycombinator.com/item?id=50876644)，278 点，141 条评论，发布 2026-12-13 22:14 Asia/Shanghai）作者来自波兰与捷克边境的小镇 Kudowa-Zdrój，原本想做一个展示镇中心的虚拟地图，后来因为女儿想在里面走到祖父母家、测试者想骑车或换车里的电台，决定做成开放世界游戏。作者把一台十年前的 Echo Dot 改造成语音助手「Jarvis」：自定义 Alexa 技能经 Cloudflare Tunnel 连到家中的 Mac Studio，由 OpenClaw 调度 Codex 完成实现，几乎整个游戏都是用语音做出来的。三周后游戏覆盖 144 平方公里；作者说，发布后第一周约有 1,000 人玩过，游戏还上了当地媒体。

**[Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release](https://gravitylinux.org/blog/m4-release/)**（[HN 讨论](https://news.ycombinator.com/item?id=50880229)，263 点，119 条评论，发布 2026-12-14 03:39 Asia/Shanghai）Gravity Linux 宣布面向所有 M4 系列 Mac 和 MacBook Neo 的 Alpha 版本，可选 KDE、GNOME 或 Sway 桌面。项目称 GPU 驱动已支持 Vulkan 1.4 和 D3D12，测试中多数现代 3A 游戏运行速度可以接受，例如《艾尔登法环》在 M4 Mac mini 上以 1080p 运行时稳定在约 40 至 45 帧。已知限制包括指纹识别不可用、HDR 不稳定、功耗略高于 macOS；核心团队未测试过的机型暂时需要在安装程序中打开开发者模式。项目还称 M5 的逆向工程已经完成，M5 MacBook Air 的 Alpha 支持即将推出。

**[Engineered fabric cools skin by up to 12°C in extreme heat](https://www.kaust.edu.sa/en/news/engineered-fabric-cools-skin-by-up-to-12-degrees-celsius-in-extreme-heat)**（[HN 讨论](https://news.ycombinator.com/item?id=50875205)，236 点，112 条评论，发布 2026-12-13 19:30 Asia/Shanghai）阿卜杜拉国王科技大学（KAUST）介绍了一种名为「Anti-B」的纺织材料，发表于 *Microsystems & Nanoengineering*。它把从海鲜废料中提取、本身具有抗菌性的壳聚糖与憎水的聚甲醛结合，做成全聚合物光子纤维织物，不需要电力即可降温。研究人员在户外用模拟人体皮肤的加热装置测试，称 Anti-B 最多可比棉布让模拟皮肤低 12.3℃；实验室测试中，它对包括大肠杆菌和金黄色葡萄球菌在内的四种菌株的细菌生长抑制最多达到棉布的 7.6 倍。

**[Global Azure Outage](https://azure.status.microsoft/en-us/status)**（[HN 讨论](https://news.ycombinator.com/item?id=50880412)，131 点，25 条评论，发布 2026-12-14 03:57 Asia/Shanghai）Azure 状态页显示「Azure Storage experiencing issues across multiple regions」。微软称，自 2026 年 12 月 13 日约 17:30 UTC（合 2026-12-14 01:30 Asia/Shanghai）起，多个区域的部分 Azure 存储基础设施出现问题，依赖这些存储的其他服务也可能受到影响；负责管理存储底层服务器的 Host Agent（RDAgent）意外终止或无法启动，初步分析未发现网络安全事件的证据，并认为故障可能与最近的软件或配置变更有关，但尚未确认具体变更或根本原因。微软表示已暂停标准部署活动，正在对受影响服务器执行恢复程序。HN 评论里有人提到，按区域查看时大部分服务仍然正常，但出问题的是存储等关键服务。

**其余首页条目：**

- [Deterministic BitTorrent Infohashes for Open-Weight Models](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md)（[HN](https://news.ycombinator.com/item?id=50876782)，228 点，39 条评论）：一份打包规范，让不同工具把同一个开放权重模型文件夹打成相同 infohash 的种子，避免做种群被拆散。
- [The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth](https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth)（[HN](https://news.ycombinator.com/item?id=50839932)，183 点，95 条评论）：The Drive 介绍一款 39 美元的安卓应用，用手机的 Wi-Fi 和蓝牙扫描识别附近设备，包括警用车辆上的电子设备信号。
- [Ask HN: Best podcasts of 2026?](https://news.ycombinator.com/item?id=50876124)（153 点，215 条评论）：用户推荐年度播客，评论中提到 Acquired、Hardcore History、The Knowledge Project、Odd Lots 等。
- [Rust Needs to Decentralize](https://jyn.dev/rust-needs-to-decentralize/)（[HN](https://news.ycombinator.com/item?id=50877748)，145 点，85 条评论）：作者认为 Rust 项目像 2000 年的 GCC 一样单一、中心化，主张为应对 AI 重写编译器等情况推动去中心化。
- [Google Fi adds Verizon as a second 5G network](https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/)（[HN](https://news.ycombinator.com/item?id=50879762)，135 点，97 条评论）：Google Fi 推出可在两家 5G 网络和大量 Wi-Fi 热点之间自动切换的「super network」。
- [Ask HN: What are you working on? (December 2026)](https://news.ycombinator.com/item?id=50880426)（107 点，384 条评论）：月度项目分享帖，有人展示从零用 C 写的浏览器、记录所有变更的 Rust SQL 数据库等。
- [Consider the Lobster (2004) [pdf]](https://www.columbia.edu/~col8/lobsterarticle.pdf)（[HN](https://news.ycombinator.com/item?id=50879699)，96 点，27 条评论）：大卫·福斯特·华莱士 2004 年的文章扫描版。
- [Lap: A Lisp Assembly Program for x86-64](https://funcall.blogspot.com/2026/12/lap-lisp-assembly-program.html)（[HN](https://news.ycombinator.com/item?id=50839509)，78 点，19 条评论）：按经典 Lisp 传统，把 x86-64 汇编表示为可在运行中的 Lisp 映像里直接操作的 S 表达式。
- [Opus and Sonnet keep breaking written rules in skills](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)（[HN](https://news.ycombinator.com/item?id=50872677)，72 点，51 条评论）：作者记录到 Opus 和 Sonnet 在七周内数千次违反技能文本中写明的流程规则，主张对强模型少用教它「怎么做」的技能插件，多用检验结果的脚本。
- [A guide through civil court for people who show up alone](https://free.law/justice-initiatives/litigant-portal/)（[HN](https://news.ycombinator.com/item?id=50872748)，69 点，13 条评论）：Free Law Project 的 Litigant Portal，帮助没有律师的当事人了解民事案件，目前与试点法院合作测试，尚未对公众开放。
- [Native macOS on OnePlus Pad 2 Pro](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md)（[HN](https://news.ycombinator.com/item?id=50881180)，68 点，23 条评论）：开源项目让一加平板 2 Pro 直接运行 macOS，支持触屏、压感手写笔和键盘盖触控板。
- [A Language for Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/)（[HN](https://news.ycombinator.com/item?id=50878383)，57 点，24 条评论）：Armin Ronacher 谈面向智能体的编程语言，以及智能体大量使用 Rust 后，编译慢、磁盘占用大等问题变得更突出。
- [An FSK radio on a tiny open-source chip](https://zerotoasiccourse.com/fsk-radio/)（[HN](https://news.ycombinator.com/item?id=50812187)，53 点，7 条评论）：在小型开源芯片上实现 FSK 无线电的交互式演示。
- [Checksums Won: Btrfs, Bcachefs, OpenZFS, XFS, NTFS and ReFS in Late 2026](https://www.padoka.org/2026/09/25/checksums-won-btrfs-bcachefs-openzfs-xfs-ntfs-and-refs-in-late-2026/)（[HN](https://news.ycombinator.com/item?id=50880582)，49 点，43 条评论）：比较主流文件系统的数据完整性，文章称在静默损坏测试中，带校验和的文件系统保住了测试文件，而普通 RAID 上的 XFS 和 ext4 返回了损坏数据。
- [Ancient DNA shows no sign of modern dog breeds until the Middle Ages](https://arstechnica.com/science/2026/12/europes-dog-breeds-can-be-traced-back-to-the-middle-ages/)（[HN](https://news.ycombinator.com/item?id=50851402)，37 点，9 条评论）：古 DNA 研究显示，现代犬种的特征直到中世纪才出现。
- [The first week of 23/5 overnight trading](https://massive.com/blog/inside-the-first-week-of-23-5-overnight-trading)（[HN](https://news.ycombinator.com/item?id=50853917)，14 点，4 条评论）：分析美股 23/5 隔夜交易第一周的成交量、交易场所、价格和价差。
- [TldrTLS: TLS in Plain English](https://tldrtls.com/)（[HN](https://news.ycombinator.com/item?id=50810823)，14 点，4 条评论）：用通俗语言讲解 TLS。
- [OpenDNS Service Unavailable to Users in Belgium](https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519)（[HN](https://news.ycombinator.com/item?id=50881179)，12 点，3 条评论）：Cisco 社区说明比利时用户无法使用 OpenDNS 服务。原页面返回 403，只按标题列出。
- [Bild AI (YC W25) Is a Founding Product Engineer](https://jobs.ashbyhq.com/bild-ai/f147abf8-7548-46e4-bf0f-5873fdf16036)（[HN](https://news.ycombinator.com/item?id=50881178)）：招聘帖。

## 5. X 热门与科技圈

X 趋势采集约在 07:36 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）和美国（23424977）。星期一早晨的全球榜几乎被体育占据：[Manchester United](https://x.com/search?q=Manchester%20United)（约 10.9 万次提及）、[Man U](https://x.com/search?q=Man%20U)（约 7.7 万）、[Crystal Palace](https://x.com/search?q=Crystal%20Palace)（约 6.1 万），以及 [Chiefs](https://x.com/search?q=Chiefs)（约 8.0 万）、[Browns](https://x.com/search?q=Browns)（约 5.6 万）等美式橄榄球队名（「Bears」此前已在 11 月 27 日早报记录过，本期不再列入）；美国榜同样以橄榄球为主。全球榜上非体育的话题不多，例如日语的「雨の月曜日」。

科技圈讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。

[Terence Tao Describes AI as Cognitive Copernican Revolution](https://x.com/i/trending/2131995112594981177)（更新时间 2026-12-13T20:38:30Z，合 2026-12-14 04:38 Asia/Shanghai）称数学家陶哲轩在与物理学家 Brian Greene 的对谈中，把 AI 在数学上的快速进展形容为认知上的「哥白尼式革命」，即人类不再垄断智力活动；摘要称他认为 AI 擅长代数等可验证的任务，但也警告过度依赖可能导致技能退化，并强调人类在挑选有意义的问题和验证结果上的作用。

[Developers Tackle AI Coding Agents' Security Risks](https://x.com/i/trending/2132085262633087420)（更新时间 2026-12-13T14:59:41Z，合 2026-12-13 22:59 Asia/Shanghai）称开发者讨论编程智能体的「致命三要素」：能接触私有数据、会接收不可信输入、能向外发送数据，三者同时具备时不需要传统入侵也可能造成泄露。摘要提到的建议包括最小权限令牌、默认只读，以及对部署代码、发送邮件等操作要求人工批准。这与本期 HN 上关于技能规则被模型违反的讨论相互呼应：流程约束和权限边界正在成为智能体工程的核心问题。

[AI Developers Build Smarter Agent Harnesses Over Bigger Models](https://x.com/i/trending/2132090952328401358)（更新时间 2026-12-13T17:26:13Z，合 2026-12-14 01:26 Asia/Shanghai）称 AI 团队的重心从扩大模型转向改进「harness」，即指令、工具、记忆和安全措施这一层；摘要称 Google 开源的 Harness² 框架通过反复调整，让 GLM-5 这类较便宜的模型在法律基准上提高了 11.8 分。这些分数是平台摘要转述的说法。

[Palmer Luckey Posts on X Sparking Debate on Whether AI Causes Intellectual Laziness or Enhances Learning](https://x.com/i/trending/2132225801340764551)（更新时间 2026-12-13T22:32:41Z，合 2026-12-14 06:32 Asia/Shanghai）称 Palmer Luckey 发帖说，他过去一年向 AI 提出的物理、生物、经济和宇宙问题，比整个求学阶段还多，以此回应 AI 会让人变懒的担忧；讨论分成两派，一方认为 AI 加快了学习，另一方认为它助长了懈怠。

[Epic CEO Tim Sweeney Champions AI for Game Creation Amid Fortnite Backlash](https://x.com/i/trending/2131309589291479080)（更新时间 2026-12-13T12:06:46Z，合 2026-12-13 20:06 Asia/Shanghai）称 Epic Games 首席执行官 Sweeney 称赞一段 AI 制作的视频是让 3D 内容创作更普及的重要一步，而《堡垒之夜》新赛季因疑似低质量 AI 素材受到批评，主播 Ninja 称其为「disgrace」并停止游玩；摘要称 Sweeney 表示 Epic「all in on AI」。

[Elon Musk Hints at Geopolitical Issues with 'T' Country](https://x.com/i/trending/2132027306462122094)（更新时间 2026-12-13T22:56:58Z，合 2026-12-14 06:56 Asia/Shanghai）称马斯克在奥斯汀的 TomorrowX Summit 上通过视频发言，提到与一个「T」开头的国家之间即将出现的地缘政治问题；许多人把它理解为台湾，也有人猜是土耳其或泰国。这只是网友的解读，马斯克并未点名。

另有 [Artists Discuss AI Capabilities in Generating Fake Speedpaints and Timelapses](https://x.com/i/trending/2132189955409457250)（更新时间 2026-12-13T19:33:28Z，合 2026-12-14 03:33 Asia/Shanghai），称画师们不满 AI 能生成逼真的绘画过程延时视频，担心这会削弱延时视频作为「人工创作证明」的作用；以及 [Educators and Professionals Express Hypocrisy and Frustration Over Pressure to Use AI Tools Despite Anti-AI Teachings](https://x.com/i/trending/2132205728370762210)（更新时间 2026-12-13T20:13:59Z，合 2026-12-14 04:13 Asia/Shanghai），称一些教师抱怨学校一边要求他们用 AI 备课，一边教育学生 AI 有害。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-14 07:32 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#习近平抵达迈阿密#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E6%8A%B5%E8%BE%BE%E8%BF%88%E9%98%BF%E5%AF%86%23)。实时榜中标注为广告的有「vivo S70旗舰版」和「花370万买机器人裁掉工人系假新闻」两条，不展开。

**[#习近平抵达迈阿密#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E6%8A%B5%E8%BE%BE%E8%BF%88%E9%98%BF%E5%AF%86%23) / [G20迈阿密峰会](https://s.weibo.com/weibo?q=G20%E8%BF%88%E9%98%BF%E5%AF%86%E5%B3%B0%E4%BC%9A) / [一起秒懂G20](https://s.weibo.com/weibo?q=%23%E4%B8%80%E8%B5%B7%E7%A7%92%E6%87%82G20%23)。** 据[新华社](https://www.news.cn/politics/leaders/20261214/f53af74a6f334c7aa077f1d8d4bfba32/c.html)，当地时间 12 月 13 日上午，国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请出席二十国集团领导人第二十一次峰会。与上文 BBC 中文的 G20 看点为同一事件。12 月 12 日早报写过「特朗普谈中方将出席G20峰会」，本条是习近平已抵达迈阿密。

**[甘肃会宁5.8级地震](https://s.weibo.com/weibo?q=%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%815.8%E7%BA%A7%E5%9C%B0%E9%9C%87) / [甘肃白银5.8级地震监控画面](https://s.weibo.com/weibo?q=%E7%94%98%E8%82%83%E7%99%BD%E9%93%B65.8%E7%BA%A7%E5%9C%B0%E9%9C%87%E7%9B%91%E6%8E%A7%E7%94%BB%E9%9D%A2) / [西安震感](https://s.weibo.com/weibo?q=%E8%A5%BF%E5%AE%89%E9%9C%87%E6%84%9F)。** 据[新华社快讯](https://www.news.cn/20261214/3625ec52ad2640a2b61d08160aee7d8c/c.html)，中国地震台网正式测定，12 月 14 日 05 时 13 分在甘肃白银市会宁县发生 5.8 级地震，震源深度 10 公里。[中新网](https://www.chinanews.com.cn/sh/2026/12-14/10748065.shtml)援引会宁县官方初步排摸称，震中在人口较少的乡村；距离震中约 150 公里的兰州等甘肃多地有明显震感，青海、宁夏一些城市也有不同程度震感。报道还提到，有会宁当地网友发视频称一些农村土坯房坍塌、砖房出现裂缝；会宁近日连续降雪，14 日降雪持续，最低气温零下 8℃。[央视新闻](https://news.cctv.cn/2026/12/14/ARTIngqmhPsT2AZlJkjMsmij261214.shtml)报道宁夏固原集结消防救援力量。

**[山东邹城发生3.3级地震](https://s.weibo.com/weibo?q=%E5%B1%B1%E4%B8%9C%E9%82%B9%E5%9F%8E%E5%8F%91%E7%94%9F3.3%E7%BA%A7%E5%9C%B0%E9%9C%87)。** 据[中国地震台网测定，央广网转发](https://news.cnr.cn/native/gd/20261213/t20261213_527902687.shtml)，12 月 13 日 22 时 17 分在山东济宁市邹城市发生 3.3 级地震，震源深度 12 千米。

**[央视曝光后苏州连夜核查处置](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%85%89%E5%90%8E%E8%8B%8F%E5%B7%9E%E8%BF%9E%E5%A4%9C%E6%A0%B8%E6%9F%A5%E5%A4%84%E7%BD%AE%23)。** 据[澎湃新闻转载的央视财经报道](https://www.thepaper.cn/newsDetail_forward_34692106)，12 月 13 日总台《财经调查》曝光少数商户让本应严格管控的成瘾性处方药绕过合规流程外流；节目中，记者在苏州市同里镇暗访，苏州开开心心大药房吴江盛兴店的工作人员只让记者登记姓名、身份证号和手机号，未要求出示当日有效处方，就售出四盒普瑞巴林。节目播出后，苏州市吴江区市场监督管理局联合区公安分局开展现场核查，对涉事药店立案调查。[吴江区市场监督管理局的通报（环球网转载）](https://finance.sina.com.cn/roll/2026-12-14/doc-inkczzwm1717209.shtml)称将依法依规坚决查处。

**续报：[人民日报评师生互扇耳光辞退教师](https://s.weibo.com/weibo?q=%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E8%80%B3%E5%85%89%E8%BE%9E%E9%80%80%E6%95%99%E5%B8%88)。** 据[澎湃新闻转载的「人民日报评论」微信公众号「人民锐评」](https://www.thepaper.cn/newsDetail_forward_34691906)，评论认为，学生扰乱课堂、教师出口失当并先行动手都越过了边界，双方都应承担责任；起初公众「不买账」，并非为那一巴掌辩护，而是担心为平息舆论先辞退教师，会在客观上助推一种隐形的「躺平」导向。评论提出，教师正当管教的边界、学生行为的底线、家长诉求的合理范围，学校都要理清楚，并主张区分「为公」与「为私」、「失误」与「失职」、「无意」与「恶意」。前两期写过涉事教师被解聘、学生被留校察看以及教师谈近况，本条是人民日报评论对此事的表态。

**[昇腾芯片发货突破百万](https://s.weibo.com/weibo?q=%E6%98%87%E8%85%BE%E8%8A%AF%E7%89%87%E5%8F%91%E8%B4%A7%E7%AA%81%E7%A0%B4%E7%99%BE%E4%B8%87)。** 据[每经网 12 月 12 日报道](https://www.nbd.com.cn/articles/2026-12-12/4676886.html)，华为「心声社区」发布轮值董事长徐直军在「2026全球核心供应伙伴大会」上的致辞，徐直军表示 2026 年昇腾发货量突破百万，大幅增长、超出年初预期，未来 5 年昇腾有望取得 10 倍增长，但也说未来几年制约发展的主要短板还是供应不足。12 月 13 日早报写过昇腾生态合作扩大，本条是发货规模的披露。

**[2027年中国经济这样干](https://s.weibo.com/weibo?q=2027%E5%B9%B4%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E8%BF%99%E6%A0%B7%E5%B9%B2)。** 前几期已写过中央经济工作会议的内容和专家解读，本期没有打开新的可核对报道，只记录话题在榜。

**[英国政府建议公众储备3天物资](https://s.weibo.com/weibo?q=%E8%8B%B1%E5%9B%BD%E6%94%BF%E5%BA%8F%E5%BB%BA%E8%AE%AE%E5%85%AC%E4%BC%97%E5%82%A8%E5%A4%873%E5%A4%A9%E7%89%A9%E8%B5%84)。** 英国政府的 [Be Ready 宣传页](https://beready.campaign.gov.uk/)建议家庭为紧急情况准备 3 天的物资；[英国政府 10 月 22 日发布的消息](https://www.gov.uk/government/news/households-encouraged-to-take-small-simple-steps-to-stay-prepared-in-an-emergency)称，这是一项为期三年宣传活动的第一阶段，建议包括储备不易腐烂的食品和瓶装水。这一建议并非今天才提出，本期未找到它重新登上热搜的具体原因。

**[2026最具幸福感城市发布](https://s.weibo.com/weibo?q=2026%E6%9C%80%E5%85%B7%E5%B9%B8%E7%A6%8F%E6%84%9F%E5%9F%8E%E5%B8%82%E5%8F%91%E5%B8%83)。** 据[新华社 12 月 11 日报道](https://www.xinhuanet.com/20261211/5f72e699e0b741fa900b63354ac59001/c.html)，「2026最具幸福感城市」调查推选结果 11 日在北京举行的幸福城市论坛上发布，成都、福州等 10 个省会及计划单列市，无锡、温州等 11 个地级市等入选；活动由《瞭望东方周刊》主办，已连续举办 20 年。

娱乐、体育与生活速览：雨果总决赛冠军、王楚钦重返男单世界第二、孙颖莎哽咽快哭了、邓亚萍回应孙颖莎4比3王艺迪、网传歌手2027嘉宾关键词、曝娜然婚纱价格一万多、甘比回应参加霍启山娜然婚礼被拦路、张伦硕说王嘉尔病得比较严重、王一博素颜穿人字拖、郭晶晶穿高跟鞋带女儿小跑、文班亚马7次决赛7次亚军、女子机洗窗帘后天塌了、为什么睡眠不足反而建议锻炼等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈。名单内近几天的节目大多已在前几期写过：Latent Space 的 Lovable 一期、a16z 的「The Two Things That Changed in AI This Year」、The Pragmatic Engineer 的 Railway 一期、Acquired 的乐高一期、Lenny's Podcast 的通才角色一期、YC 的 Ollama 一期、All-In 第 300 期、Dwarkesh 的「Mr. Amodei, tear down this wall」、Lex Fridman #506，本期不再重写。No Priors 频道页上的「How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI」（视频 ID K-7ml6dpVJo）与 12 月 11 日早报写过的同一期节目相同，12 月 13 日已判断为重新上传，不重复写入。Lenny's Podcast 的节目页第一次请求返回「Sign in to confirm you're not a bot」，换用另一浏览器标识后读取成功。本期只找到两条新的合格节目，不足四条，按实际数量写。

**[A grounding conversation on what AI is not changing | Jeff Patton](https://www.youtube.com/watch?v=asPA1ke_c8c)**（Lenny's Podcast，1 小时 17 分 28 秒，发布时间 2026-12-13 05:30:32 PT，合 2026-12-13 21:30:32 Asia/Shanghai）嘉宾是《User Story Mapping》作者、产品教练 Jeff Patton。官方简介说，与多数节目不同，这期谈的不是什么在变，而是什么没有变；简介概括 Patton 的观点是，打造优秀产品的基本功没有改变，而 AI 往往只是让团队更快地做蠢事。简介列出的讨论点包括：为什么多数产品团队处在「third-world product culture」、产出（output）、成果（outcome）与影响（impact）的区别、他在优秀产品团队中寻找的两件事、为什么许多 AI 产品是「dancing bearware」、敏捷宣言和最初那篇瀑布论文背后的真实故事，以及为什么应停止使用「As a user, I want ...」的写法。章节还包括用 AI 工具综合客户数据是有用还是危险、用 AI 构建产品时最常见的错误、敏捷与瀑布各自被误解的地方，以及用户故事地图讲解。简介注明本期录制于 2026 年 12 月 2 日。

**[⚡ Silicon Valley Is Reward Hacking — Jessy Huang](https://www.youtube.com/watch?v=c6005rsvdAg)**（Latent Space，32 分 54 秒，发布时间 2026-12-13 14:14:15 PT，合 2026-12-14 06:14:15 Asia/Shanghai）这是一期 Latent Space Lightning Pod，swyx 与 Jessy Huang 对谈。官方简介用一个假设的例子开场：一家初创公司两周内拿到 AI 实验室的 300 万美元订单，乘以 26 就是 7,800 万美元，并说明把单笔订单年化并不等于经常性收入。简介概括 Jessy 的看法：创始人是策略，风险投资人是奖励模型，ARR 是奖励，而当创始人越来越擅长优化这个奖励时会发生什么。章节包括初创公司玩的把戏、硅谷中的古德哈特定律、加入初创公司前该问的问题、AI 的利润率与多服务一个用户的成本、「300 万美元订单与最好月份」的技巧、投资人为什么可能跳过难题、意向书与 GitHub 星标、Jessy 所说的「power vacancy」、招聘如何改变权力分配、「一生十二次机会」、Jessy 的三条 AI 曲线，以及「双重融资」。

## 8. 本月阅读与今日书摘

今天是星期一。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期一的早报写在开盘前：黄金较上一期早报上涨约 0.10%，市场化参考汇率继续小幅走弱，官方中间价和 A 股都沿用 12 月 11 日的读数。北京早晨明显转冷，实况 −6.1℃，体感 −11.3℃，今天白天晴、最高 −1℃，夜里最低 −9℃。本地新闻方面，海淀区进入「两会」时间：区政协十二届一次会议 12 月 13 日开幕，区十八届人大一次会议今天开幕；昌平区续报七届区委一次全会选出的常委会和书记、副书记名单，另有兴寿镇协商议事培训、区交通局与海淀的安全交叉互查等街镇和部门稿。国际新闻的焦点转向迈阿密 G20 峰会和中美元首会晤，习近平已于当地时间 12 月 13 日上午抵达；塞尔维亚炸药厂爆炸的死亡人数升至 14 人，今天也是邦迪海滩枪击案一周年。技术圈里，Hacker News 讨论最多的是「你对什么感到乐观」，AI 同时是乐观和悲观的理由；Azure 多个区域的存储故障从北京时间今天凌晨开始；SID Research 估算大模型 2026 年大约每 15 天就生成相当于整个公开网页的输出文本。微博上，甘肃会宁清晨 5.8 级地震受到关注，央视曝光苏州药店违规销售普瑞巴林后当地连夜立案调查。油管本期两条新节目，Lenny's Podcast 里 Jeff Patton 谈 AI 没有改变的产品基本功，Latent Space 一期讨论初创公司如何围绕 ARR 做「奖励破解」。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
