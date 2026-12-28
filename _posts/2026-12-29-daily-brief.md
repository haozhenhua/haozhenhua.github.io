---
layout: post
title: "早报 · 2026-12-29"
date: 2026-12-29 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-29 07:46:47 Asia/Shanghai (UTC+8)"
permalink: /2026/12/29/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 29 日（星期二）的定时早报。金融市场、北京市区天气、国际 RSS、Hacker News、微博热搜和海淀区、昌平区本地新闻列表首次采集约在 07:36 Asia/Shanghai（UTC+8），写稿期间于 07:42 又刷新了一次金融、天气、Hacker News 首页和微博热搜，并在 07:46 再核对了金融和天气；黄金与早晨实况以 07:46 这次核对为准，其余数值与条目以 07:42 这次刷新为准；油管频道页约在 07:36 至 07:37，选入的视频页约在 07:41；X 热榜和平台新闻摘要约在 07:39。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。BBC 中文 RSS 仍返回繁体版，本期 BBC 中文相关标题按繁体原文保留。《卫报》RSS 用 curl 请求时返回 403，改用其他抓取方式读取订阅源后成功，本期列入；《卫报》正文页和《纽约时报》正文页用 curl 请求仍返回 403，相关条目根据订阅源摘要改写。路透社页面返回验证页（状态码 401），美联社世界新闻页返回 403，这两家本期不列入。A 股读数以腾讯财经为准，并与新浪财经核对；东方财富接口在首次采集时尝试一次，返回 502，本期未能用它交叉核对。微博热搜接口本次按要求带上请求头后返回成功；微博搜索页返回访客验证页，话题背景改用媒体报道核对。今天是星期二早上，写稿时仍在 09:15 中间价和 09:30 开盘之前：上证指数与深证成指采用最近一个交易日 12 月 28 日（星期一）的收盘价；人民币中间价采用 12 月 28 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报（2026-12-28）的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期二早上，当日官方中间价和 A 股开盘尚未公布，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,603.80 美元/盎司 | 较上一期早报（2026-12-28 07:47:10 Asia/Shanghai）−21.30（约 −0.59%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3603.800049，报价单位为美元/盎司。上一期早报入库的同源读数为 3625.100098。接口更新时间为 2026-12-29 07:46:22 Asia/Shanghai。07:36 首次采集时为 3,602.44（3602.439941），07:42 刷新时为 3,603.18（3603.179932），本期采用 07:46 这次读数。 | 采集 2026-12-29 07:46 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7017 | 较上一发布日（2026-12-25）的 6.7004 上调 0.0013 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 28 日（星期一）已公布的中间价，即上一发布日的官方中间价；采集时尚未到 09:15，今天 12 月 29 日的中间价尚未公布。同批返回的再上一发布日 2026-12-24 为 6.7040。上一期早报采用的是 12 月 25 日的 6.7004。 | 采集 2026-12-29 07:42 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.685703 | 较上一期早报（2026-12-28 07:47:10 Asia/Shanghai）−0.004624（约 −0.069%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。接口更新时间为 2026-12-28 08:02:31 Asia/Shanghai；预计下次更新为 2026-12-29 08:35:41 Asia/Shanghai，采集时尚未到达。上一期早报入库的市场化参考汇率为 6.690327，其接口更新时间为 2026-12-27 08:02:31 Asia/Shanghai。07:36 首次采集与刷新读数相同。 | 采集 2026-12-29 07:42 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,553.67 | 较 12 月 25 日收盘 3,557.74 −4.07（−0.11%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 28 日（星期一）收盘价，开盘 3,548.47，最高 3,562.59，最低 3,545.27，行情时间戳 20261228161427（2026-12-28 16:14:27 Asia/Shanghai）。采集时今天尚未开盘，本期采用上一交易日收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001)为 3,553.6697、−4.0668、−0.11%，一致。东方财富接口在首次采集时尝试一次，返回 502，未能交叉核对。 | 采集 2026-12-29 07:42 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,274.88 | 较 12 月 25 日收盘 10,310.05 −35.17（−0.34%） | 同一组腾讯财经接口， 12 月 28 日（星期一）收盘价，开盘 10,262.56，最高 10,343.61，最低 10,225.60，行情时间戳 20261228161433（2026-12-28 16:14:33 Asia/Shanghai）。采集时今天尚未开盘，本期采用上一交易日收盘价。新浪财经为 10,274.88、−35.175、−0.34%，一致。 | 采集时间同上 |

黄金读数较上一期早报下降 21.30 美元/盎司，约 0.59%。市场化参考汇率较上一期早报下降 0.004624，约 0.069%。12 月 28 日官方中间价为 6.7017，较上一发布日 12 月 25 日上调 0.0013；官方中间价与市场化参考汇率口径不同，不宜直接比较。A 股 12 月 28 日收盘继续下跌，但跌幅小于 12 月 25 日：上证下跌 0.11%，深成指下跌 0.34%。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 带桌面浏览器 User-Agent 请求，两次采集均成功，本期数值取 07:42 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/29 07:35 Asia/Shanghai）：气温 −0.7℃，体感 −4.6℃，西北风、微风、风速 2.5 米/秒，湿度 38%，气压 1025.0 百帕，降水量 0.0。采集时间为 2026-12-29 07:46:47 Asia/Shanghai（UTC+8）。07:42 刷新时（源站 lastUpdate 为 2026/12/29 07:30 Asia/Shanghai）气温 −1.3℃，体感 −4.8℃，西北风、微风、风速 1.8 米/秒，湿度 40%；07:36 首次采集时（源站 lastUpdate 为 2026/12/29 07:25 Asia/Shanghai）气温 −2.3℃，体感 −5.9℃，湿度 44%。

**预警：** 接口预警列表为空。

**今日（12 月 29 日，星期二）预报：** 白天晴，最高 5℃，北风微风；夜间晴，最低 −7℃，南风微风。

**未来 2–3 天展望：**

- 12 月 30 日：白天多云，最高 4℃，北风微风；夜间多云，最低 −4℃，北风3～4级。
- 12 月 31 日：白天晴，最高 −3℃，北风3～4级；夜间晴，最低 −10℃，北风微风。
- 1 月 1 日：白天晴，最高 0℃，西南风微风；夜间多云，最低 −8℃，西风微风。

早晨实况 −0.7℃，比上一期早报早晨的 −2.0℃ 略高。今天白天晴、最高 5℃。12 月 30 日转多云，夜间北风 3～4 级；12 月 31 日白天最高气温降至 −3℃，比上一期早报当天对 12 月 31 日的预报最高气温 1℃ 低了 4℃，夜间最低 −10℃。2027 年 1 月 1 日白天预报最高 0℃。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重，以下报道均打开原文核对了事实和所属区域。海淀区本期有 12 月 28 日发布的 3 条新报道，昌平区选取 5 条。昌平区 12 月 28 日发布的大学生 AI 数字广告成果稿，与 12 月 23 日早报写过的同一场发布会是同一事件，本期不重复。

#### 海淀区

**[中关村科学城党工委、管委会2027年工作务虚会召开](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261228_4841861.shtml)**（海淀时报，2026-12-28 09:19）12 月 26 日，中关村科学城党工委、管委会召开 2027 年工作务虚会，各处室负责人汇报今年工作、存在的问题和明年的建议。会议提出，明年要夯实数据、算力、算法等基础，推动智能体形成应用场景，围绕集成电路、工业软件打造产业集群，并依托驻区高校和科研院所促进生物医药成果转化。新能源、新材料、6G 等也被列为前瞻布局的产业。

**[数字赋能放心消费建设，海淀区扎实推进“京彩消费码”试点落地](https://zyk.bjhd.gov.cn/ywdt/bmdt/202612/t20261228_4841990.shtml)**（区市场监管局，2026-12-28 10:57）海淀区是北京市「京彩消费码」首批试点区县之一。消费者扫码可以查询企业信用、商户的消费承诺和监管检查等信息，也可以通过系统处理消费纠纷；执法人员扫描消费码也能依规开展现场检查。区市场监管局称，海淀试点商户占全市的 58.40%，首批 22 个商圈的 2130 家商户已全部亮码。第二批涉及 11 个中小型商圈、958 户商户，已完成摸底，下一步推进亮码。

**[暖“新”赋能！清河街道这样打通配送“最后一百米”](https://zyk.bjhd.gov.cn/ywdt/jzdt/202612/t20261228_4841983.shtml)**（清河街道，2026-12-28 10:51）清河街道针对部分小区楼栋标识不清、大件物品搬运不便等问题，改善快递员和外卖骑手进入社区后的配送条件。相关小区主要出入口增设了楼栋导览图和路线指引牌，并配备自行车、手推车、平板车和货架。在禁止配送车辆驶入的空中花园、部队大院等区域，街道放置了外卖柜和大件快递柜，相关小区还配备了急救包。

#### 昌平区

**[关于对《关于支持北京未来大学科技园高质量发展的若干措施（征求意见稿）》公开征集意见的公告](https://www.bjchp.gov.cn/cpqzf/xxgk2671/zcxwjyjzj/zjgg35/2026122817535777752/index.html)**（未来科学城管委会，2026-12-28）北京未来科学城管理委员会就《关于支持北京未来大学科技园高质量发展的若干措施（征求意见稿）》公开征求意见，时间为 2026 年 12 月 28 日至 2027 年 1 月 5 日。公告说，该科技园由市科委中关村管委会、市教委和昌平区政府联合在昌高校共建，用于推动科技成果转化。公众可通过电子邮件、信函等方式反馈意见。

**[寒风赴野 燃动长峪城 2026UTO助力首百越野训练赛北京长峪城站热血开赛](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122813533074877/index.html)**（北京昌平APP，2026-12-28）12 月 27 日，2026UTO 助力首百越野训练赛北京长峪城站在流村镇开赛，昌平区体育局和流村镇人民政府为指导单位。选手从永兴寺前出发，比赛设 18 公里专业组和 9 公里体验组，赛道经过青灰岭、长峪城水库和明代古长城一带。

**[东小口镇开展冰雪嘉年华筹备专项检查 全方位保障活动平稳启幕](https://www.bjchp.gov.cn/cpqzf/zj/zjxw/2026122816030961660/index.html)**（东小口镇，2026-12-25）12 月 25 日，东小口镇前往奥北森林公园二期北园，检查首届冰雪嘉年华试营业前的筹备和安全工作。检查涉及雪圈滑道、冰上游乐、舞台和配套服务区域，包括造雪进度、游乐设施安装、临时设施防火、用电和客流管控；对现场发现的问题要求试营业前整改到位。该稿于 12 月 28 日发布在昌平区政府网站。

**[银山塔林“金牌保安”李波：从备煤工人到“守塔人” 他把千年古迹讲成“活历史”](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122813540481704/index.html)**（北京昌平APP，2026-12-28）报道介绍昌平区银山塔林景区的保安李波。他 2023 年 6 月到景区工作，因游客反映没有讲解看不懂塔林，开始参加培训并义务讲解，被游客称为「金牌保安讲解员」。他的讲解从塔的砖雕、花纹和遗址现状说起。

**[邻里同欢迎新年 紫金书院社区上演邻里文艺秀](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122813542239409/index.html)**（北京昌平APP，2026-12-28）元旦前夕，霍营街道紫金书院社区举办了社区成立后的首场元旦文艺汇演。居民自编自演歌舞、乐器、武术和书画节目。社区筹备组表示，希望通过这类活动让刚入住的居民彼此熟悉。

## 3. 全球头条

《卫报》RSS 用 curl 请求时返回 403，改用其他抓取方式读取订阅源后成功，本期列入；《卫报》正文页和《纽约时报》正文页用 curl 请求仍返回 403，相关条目只根据 RSS 标题与摘要改写。路透社、美联社本期不可用。此前已写过的塞尔维亚总统选举、玻利维亚热浪、喜马拉雅大雪、真主党指挥官葬礼等不再重写。泽连斯基称乌克兰首次仅用国产导弹打击俄罗斯，与上一期早报所写的乌克兰国产弹道导弹打击是同一事件，不另写。美国军事打击古巴、哈西娜回国失败、特朗普称不签署芯片出口管制法案、新加坡起诉 Megaspeed、喀麦隆拘押演唱会组织者，均有新进展，以续报记录。

**续报：[Why has the US struck Cuba and what do we know so far?](https://www.bbc.co.uk/news/articles/ckz66p2x3lzeo)**（BBC，发布 2026-12-28 16:56 Asia/Shanghai，更新 2026-12-29 04:28 Asia/Shanghai）特朗普 12 月 28 日（星期一）宣布，美军对古巴首都哈瓦那实施「精确打击」，摧毁一处军事设施和海军造船厂。特朗普称古巴在那里制造和测试可能威胁美国的武器；BBC 说，美方公布的无人机图片没有说明拍摄时间和细节，BBC 也未能核实相关指控。古巴总统迪亚斯—卡内尔说袭击造成一人受伤，称袭击毫无正当理由，并表示古巴会尽力避免军事升级。BBC 中文 [特朗普稱美軍「精準攻擊」哈瓦那設施 古巴宣佈斷交](https://www.bbc.com/zhongwen/articles/cq622ekp6e36o/trad) 报道，古巴外交部长罗德里格斯宣布与美国断交；《纽约时报》RSS 摘要说，古巴已要求美国外交人员离境。《纽约时报》 [After U.S. Strikes Cuba, Trump Warns ‘We’re Not Finished’](https://www.nytimes.com/2026/12/28/world/americas/cuba-us-strikes-trump.html) 的 RSS 摘要说，特朗普随后警告「我们还没结束」；另一条《纽约时报》摘要 [Satellite Imagery Shows at Least Eight Buildings in Naval Facility Were Damaged or Destroyed](https://www.nytimes.com/2026/12/28/world/americas/satellite-imagery-shows-at-least-eight-buildings-in-naval-facility-were-damaged-or-destroyed.html) 称，卫星图像显示海军设施中至少八栋建筑受损或被毁。《卫报》 [Albanese says Australia doesn’t support Donald Trump’s strikes on Cuba: ‘We do not want to see another war’](https://www.theguardian.com/australia-news/2026/dec/29/donald-trump-cuba-strikes-havana-australia-doesnt-support-albanese-says) 的 RSS 摘要说，澳大利亚总理阿尔巴尼斯表示不支持这次打击。上一期早报写的是特朗普威胁古巴，当时是否采取军事行动仍属猜测。

**续报：[Ousted PM Sheikh Hasina vows to try again after failed attempt to return to Bangladesh](https://www.bbc.co.uk/news/articles/cm755z9y31plo)**（BBC，发布 2026-12-28 18:58 Asia/Shanghai）孟加拉国前总理哈西娜周一来到印孟边境的印度一侧，但未能进入孟加拉国。她对记者说，过境处的大门被粗链条锁住，并有集装箱阻挡。79 岁的哈西娜表示还会再次尝试回国。她于 2024 年辞职后流亡印度，目前被判处死刑。上一期早报写的是检方警告她回国即遭逮捕，本期的新进展是她实际尝试入境但未能过境。

**续报：[Trump says he will not sign bill that puts tight limits on AI chip exports](https://www.bbc.co.uk/news/articles/cr4ggw79p2qvo)**（BBC，发布 2026-12-28 05:55 Asia/Shanghai，更新 2026-12-28 16:29 Asia/Shanghai）特朗普说，他不会签署进一步限制 AI 芯片相关出口的法案，称该法案没有必要，并会严重损害美中关系，但他会允许法案在没有他签署的情况下继续推进。BBC 说，这与他此前表示会签署的立场相反。这部《出口管制现代化法》整合了五项法案，旨在限制向中国等国出售半导体制造设备，并要求盟友采取相同措施。中国外交部周一批评该法案会扰乱国际经贸秩序。

**续报：[Taiwan Rejects Trump’s Claim that Island is Part of China](https://www.nytimes.com/2026/12/28/world/asia/taiwan-trump-china-chips.html)**（《纽约时报》，RSS 时间 2026-12-29 06:09 Asia/Shanghai）《纽约时报》RSS 摘要说，特朗普警告加强限制向中国出售先进 AI 芯片的法案会带来危险，并在这一过程中把台湾称作「中国」。报道标题称台湾方面拒绝接受特朗普有关台湾是中国一部分的说法。另一条同报摘要说，这已是特朗普第二次这样表述。12 月 20 日早报写过特朗普 12 月 18 日的类似言论及台湾方面的回应；这次是他再次作出相关表述。

**续报：[Singapore becomes first country to charge Megaspeed in Nvidia chip scandal](https://www.bbc.co.uk/news/articles/c6wyy9080x2mo)**（BBC，发布 2026-12-28 10:47 Asia/Shanghai，更新 2026-12-28 11:37 Asia/Shanghai）新加坡依据反腐败相关法律对科技公司 Megaspeed 提出两项刑事指控，涉及转移涉嫌通过犯罪所得取得的计算机服务器，是第一个对该公司提出刑事指控的国家。美国方面怀疑 Megaspeed 协助把英伟达芯片运往中国，正在调查。上述指控尚待法院处理。此前早报写过美国对 Megaspeed 的调查和拟将其列入实体清单。

**续报：[Organisers detained after 21 die at Tiakola concert crush in Cameroon](https://www.bbc.co.uk/news/articles/c3n0019vj08do)**（BBC，发布 2026-12-28 09:13 Asia/Shanghai）喀麦隆当局说，首都雅温得 Ngoa-Ekelle 军事体育场演唱会踩踏事件的组织者已被拘押，以调查事件经过并确定责任。该事件发生在法国说唱歌手 Tiakola 演出前，造成 21 人死亡、31 人受伤。政府通信部长萨迪说，非官方售票可能导致入场人数过多，体育场容量为 5000 人，实际人数大幅超出。上一期早报写过踩踏本身，本期的新进展是组织者被拘押。

**[Japan executes man who stabbed 19 people to death in a care home](https://www.bbc.co.uk/news/articles/cv5yyewknr3go)**（BBC，发布 2026-12-28 15:15 Asia/Shanghai）日本周一宣布对两名死刑犯执行绞刑。其中一人是 36 岁的植松圣，他在 2016 年于东京附近相模原市一家残障人士护理机构刺死 19 人，另有 26 人受伤；另一人是 73 岁的 Shozo Nishiyama，因 1992 年一起抢劫杀人案被定罪。日本法务大臣 Takashi Yamashita称这是震撼社会的严重犯罪。

**[香港資料外洩事故激增，AI如何改變網絡攻擊？](https://www.bbc.com/zhongwen/articles/c9zrrlmk304yo/trad)**（BBC 中文，发布 2026-12-28 08:24 Asia/Shanghai，更新 2026-12-28 16:43 Asia/Shanghai）BBC 中文援引香港个人资料私隐专员公署的数据说，2026 年前 11 个月接获 345 宗个人资料外泄通报，同比增加逾 53%；其中 171 宗涉及黑客入侵，是去年同期的两倍。受访专家认为，AI 智能体降低了发动网络攻击的成本，并警告未来可能出现针对金融机构的第二波攻击。香港政府近日提出修订《私隐条例》的六个方向，包括强制通报和行政罚款。

**[Russia Frees Beach Soccer Star to Return to Brazil](https://www.nytimes.com/2026/12/28/world/americas/brazil-russia-swap-leticia-villar-sergey-cherkasov.html)**（《纽约时报》，RSS 时间 2026-12-29 04:37 Asia/Shanghai）据 RSS 摘要，俄罗斯释放了一名沙滩足球明星，使其得以返回巴西。一名巴西官员说，作为交换，莫斯科换回了一名曾在巴西卧底活动的俄罗斯情报人员。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[Iran dismisses leaked US talks proposal as spin before ‘another attack’](https://www.theguardian.com/world/2026/dec/28/iran-dismisses-us-proposal-of-direct-talks)**（《卫报》，RSS 时间 2026-12-29 01:16 Asia/Shanghai）据 RSS 摘要，美国媒体泄露了一封三周前的信，写信人为美国副总统万斯和财政部长贝森特，信中向伊朗领导层寻求直接会谈。伊朗方面称这次泄露是为对伊朗再次发动攻击做准备的宣传，并把美国打击古巴称为美方无视有关使用武力的国际法的又一例证。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[Israeli court upholds detention of Palestinian peace activist without trial](https://www.theguardian.com/world/2026/dec/28/israel-detention-palestinian-activist-mahdi-tounsi)**（《卫报》，RSS 时间 2026-12-28 21:02 Asia/Shanghai）据 RSS 摘要，以色列一名法官驳回了推翻针对巴勒斯坦学生和平活动人士马赫迪·图恩西行政拘留令的请求。该拘留令为期六个月，他将继续在没有被指控或受审的情况下被关押，民间团体批评了这次逮捕。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[One person killed and others injured in California Sikh temple shooting](https://www.theguardian.com/us-news/2026/dec/28/sikh-temple-shooting-northern-california)**（《卫报》，RSS 时间 2026-12-29 06:39 Asia/Shanghai）据 RSS 摘要，美国加利福尼亚州 French Camp 一座锡克教寺庙周日傍晚发生枪击，造成一名男子死亡，另有五人送医。警方说已逮捕一名嫌疑人。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[Catastrophic fire danger in Victoria and South Australia as Melbourne forecast to hit 41C](https://www.theguardian.com/environment/2026/dec/29/fire-victoria-south-australia-catastrophic-danger-hot-windy-conditions)**（《卫报》，RSS 时间 2026-12-29 06:54 Asia/Shanghai）据 RSS 摘要，澳大利亚维多利亚州和南澳大利亚州周二面临灾难性的火灾危险，墨尔本预计气温达 41℃。当地实施全面禁火，已部署灭火飞机、关闭国家公园并取消部分交通服务。澳大利亚气象局说，炎热多风、空气干燥和可燃物较多共同造成了这一危险。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[Warm Weather Disrupt Peru’s Potato Harvests, Forcing Restaurants to Ration](https://www.nytimes.com/2026/12/27/world/americas/el-nino-weather-peru-potatoes.html)**（《纽约时报》，RSS 时间 2026-12-27 18:01 Asia/Shanghai）据 RSS 摘要，温暖天气在圣诞节前影响了秘鲁的马铃薯收成，利马的鸡肉餐厅被迫调整菜单或限制薯条供应。本期只根据 RSS 标题与摘要改写。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，写稿前于 2026-12-29 07:42:55 Asia/Shanghai（UTC+8）刷新。刷新后的 30 条与首次采集时相同，下文点数与评论数以刷新后为准。这 30 条此前都未作为 HN 条目写入查重档案，其中美国打击古巴一条与本期全球头条相关，只作简短说明。本期重点整理 12 条。没有发现返回 404 的链接；4 个链接返回 403，均予保留。首页讨论最集中的是 Anthropic 桌面应用中隐藏的检测模块，以及学术界对 Anthropic 的不满。

**[Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657)**（[HN 讨论](https://news.ycombinator.com/item?id=51080837)，2822 点，750 条评论，提交 2026-12-28 10:32 Asia/Shanghai）这条帖文涉及 Claude Desktop 内的隐藏检测模块。通过 X 连接器读取到帖文内容：Anthropic 方面的 Addy Osmani 回应说，这是针对部分 Claude Desktop 账户进行的测试，目的是发现批量账号作坊和转售 Claude 访问权限的人；他说该测试没有读取用户聊天，现已关闭。HN 评论者称，这个名为 Umber Finch 的加密模块可以由服务器启用。另一个第三方检测项目 [Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check) 说，该模块启用后可收集计算机信息，且 20.3155.2 版本已移除它。HN 讨论主要围绕用户是否知情、软件行为能否被检查，以及反滥用措施与隐私之间的界限展开。

**[Anthropic is stealing researchers' work and banning their accounts?](https://twitter.com/centendwiz/status/2137249654743941211)**（[HN 讨论](https://news.ycombinator.com/item?id=51086611)，1737 点，510 条评论，提交 2026-12-28 20:36 Asia/Shanghai）这条 X 帖文汇总了多名研究者对 Anthropic 的不满和指控，称学术界正在出现离开 Claude 的「#DeClaude」浪潮。帖文列举的内容包括：首尔大学计算生物学研究者 Martin Steinegger 宣布将实验室迁往 Gemini 和 Qwen，理由涉及疑似未发表研究思路外泄；以及一项科研资助条款不保证提交内容保密的批评。帖文也提到 12 月 26 日早报已经写过的蛋白质训练数据被删除一事。上述指控大多是帖文转述，本期未能逐一核实，应视为在流传的说法。HN 上有评论者表示会转向开放权重或本地模型。

**[Time to DeClaude](https://de-claude.net/)**（[HN 讨论](https://news.ycombinator.com/item?id=51093837)，842 点，173 条评论，提交 2026-12-29 04:36 Asia/Shanghai）DeClaude 是一个汇总用户离开 Claude 原因的网站，列出研究限制、账号封禁和申诉等相关消息，并比较替代产品，介绍如何导出数据和取消订阅。网站也跟踪 Claude 的官方更新。结合本期的另外两条 Anthropic 相关帖文看，HN 首页上的相关讨论集中在信任、数据和研究自由。

**[US launches airstrikes on Cuba](https://apnews.com/article/cuba-us-attack-31f06da8fbbb543007301cf1b18bf8d1)**（[HN 讨论](https://news.ycombinator.com/item?id=51083354)，822 点，1912 条评论，提交 2026-12-28 15:39 Asia/Shanghai）美联社这篇报道的正文页返回 403，本期不转述该页内容。事件本身见上文全球头条：美国 12 月 28 日打击古巴哈瓦那的军事设施和海军造船厂。该帖是本次 HN 首页评论数最多的一条。

**[Claymation with Three.js](https://github.com/fournarin/claymation)**（[HN 讨论](https://news.ycombinator.com/item?id=51090336)，539 点，95 条评论，提交 2026-12-29 00:52 Asia/Shanghai）claymation 是一个基于 Three.js 的黏土定格动画工具包，并附带供编程智能体使用的技能说明。用户描述一个场景后，智能体可以构建、布光、以每秒 12 个姿态制作动画并渲染视频。项目说，所有形状都由代码生成，不需要下载模型，也不使用视频生成 AI；用户还可以直接在浏览器里绘画。

**[OpenSSH 10.7](https://www.openssh.org/releasenotes.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51087429)，486 点，123 条评论，提交 2026-12-28 21:41 Asia/Shanghai）OpenSSH 于 12 月 28 日发布 10.7。发布说明指出，由于疏忽，可移植版本把自己标为 10.7p2，而不是通常的 10.7p1；项目以两个名称发布了相同的压缩包。OpenSSH 团队说，最近收到大量安全漏洞报告，其中许多来自 AI 模型或得到 AI 协助。有些漏洞被一个来源发现后，很快又被另一名研究者独立发现，因此团队暂时会更频繁地发布修复版本，而不再等到原定的下一版。

**[Linux man-pages are no longer maintained due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/)**（[HN 讨论](https://news.ycombinator.com/item?id=51093501)，468 点，225 条评论，提交 2026-12-29 04:16 Asia/Shanghai）Linux man-pages 维护者 Alejandro Colomar 在邮件中宣布，他将暂时无限期停止维护 Linux man-pages 和 shadow 项目，原因是经济上无法继续。他说，过去两年为他提供报酬的赞助方从 5 家降到 3 家，每年续约也不确定；Google 对 shadow 项目安全改进的资助似乎也停止了。他仍欢迎有兴趣的公司提供赞助。

**[Major breach of Ansible's official registry](https://lava.security/blog/ansible-galaxy-compromise)**（[HN 讨论](https://news.ycombinator.com/item?id=51090466)，406 点，88 条评论，提交 2026-12-29 01:00 Asia/Shanghai）安全公司 Lava 说，它在 12 月 26 日发现攻击者利用零日漏洞入侵了 Ansible 官方软件集合仓库 Ansible Galaxy 的生产环境，并在当天通知了 Red Hat。Ansible 社区团队 12 月 28 日公开确认发生安全事件，Galaxy 在调查期间保持离线。Lava 建议，自 12 月 7 日以来从 Galaxy、镜像或缓存下载过集合的组织核对文件完整性。Lava 表示，在与 Red Hat 协调披露期间暂不公布漏洞技术细节。

**[A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/)**（[HN 讨论](https://news.ycombinator.com/item?id=51086990)，271 点，62 条评论，提交 2026-12-28 21:07 Asia/Shanghai）这是第 40 届混沌通信大会上的一场安全研究演讲，主题是 Starlink 用户终端。演讲介绍说，SpaceX 通过限制用户终端这一入口来保护内部服务；两位研究者分析了这些保护措施，并报告了绕过保护的研究结果。简介还提到，Starlink 在军事冲突中的使用使其成为复杂攻击者关注的目标。本期只记录演讲主题，不转述具体技术过程。

**[What will enter the public domain in 2027?](https://publicdomainreview.org/features/entering-the-public-domain/2027/)**（[HN 讨论](https://news.ycombinator.com/item?id=51092981)，226 点，55 条评论，提交 2026-12-29 03:39 Asia/Shanghai）The Public Domain Review 列出 2027 年 1 月 1 日进入公有领域的部分作品。美国将纳入 1931 年出版的作品，包括电影《城市之光》《德古拉》《科学怪人》，以及伍尔夫的《海浪》。采用作者死后 70 年保护期的国家，将纳入 1956 年去世作者的作品，例如布莱希特和波洛克；采用 50 年保护期的国家（包括中国）则涉及 1976 年去世的作者，例如阿加莎·克里斯蒂和海德格尔。

**[The Mind of a DeepSeek Engineer](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer)**（[HN 讨论](https://news.ycombinator.com/item?id=51093131)，203 点，91 条评论，提交 2026-12-29 03:51 Asia/Shanghai）Fred Gao 介绍并翻译了 DeepSeek 内核开发工程师Liu Shengyu的一篇年末随笔。Liu Shengyu曾任北京大学未名超算队队长，2025 年 4 月加入 DeepSeek。文章涉及中美 AI 竞争、开放与闭源模型之争，以及 AI 可能如何改变人类社会。转述者提到，Liu Shengyu此前也表达过对闭源 AI 公司形成技术垄断的担忧。

**[Biology won't fall to AI the way math did](https://bartkolendowski.com/writing/biology-is-not-math.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51065739)，103 点，170 条评论，提交 2026-12-27 03:49 Asia/Shanghai）Bart Kolendowski 认为，一个领域被 AI 改变的速度取决于验证结果所需的时间。他以数学证明可以由程序检查为对照，指出生物学假说需要在生物体上做实验，验证往往要花数月。因此他认为，生物学不会像数学那样被 AI 迅速改变。这是作者的观点文章；12 月 27 日早报写过另一篇讨论生物学与 AI 的文章。

其余首页条目：

- [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check)（[HN 讨论](https://news.ycombinator.com/item?id=51093851)，482 点，158 条评论）：第三方脚本，读取本地 Claude Desktop 日志，帮助用户查看隐藏的设备检测模块是否运行过。
- [A new A.I. find in a 1968 photo from space: The flash of a nuclear test](https://www.nytimes.com/2026/12/24/science/a-new-ai-find-in-a-1968-photo-from-space-the-flash-of-a-nuclear-test.html)（[HN 讨论](https://news.ycombinator.com/item?id=51036649)，231 点，85 条评论）：原文返回 403，标题称 AI 在一张 1968 年的太空照片中发现了核试验闪光，本期只记标题。
- [Fraude – Anthropic Wall of Shame](https://edison-land.github.io/fraude/?lang=en)（[HN 讨论](https://news.ycombinator.com/item?id=51093899)，226 点，41 条评论）：一个双语公开资料站，收录有关 Anthropic 的原始资料和社区报告。
- [QBasically](https://www.qbasically.com/)（[HN 讨论](https://news.ycombinator.com/item?id=51089265)，200 点，85 条评论）：免费在浏览器中运行的 QBasic 环境，包含编辑器、图形和声音功能及课程。
- [FastAPI now supports MCP (powered by FastMCP)](https://fastapi.tiangolo.com/tutorial/mcp/)（[HN 讨论](https://news.ycombinator.com/item?id=51086720)，187 点，44 条评论）：FastAPI 文档介绍如何在 FastAPI 应用中加入 MCP 服务器，让 AI 应用发现并调用工具。
- [Mosquito biting preferences at a large music festival](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875)（[HN 讨论](https://news.ycombinator.com/item?id=51092939)，90 点，54 条评论）：荷兰一音乐节上针对 465 人的研究，调查卫生习惯、饮食、皮肤细菌与蚊子吸引力的关系。
- [Regulators Blamed Brain Injuries Related to Six Flags' Roller Coaster on Riders](https://lamaterial.com/p/x2-six-flags-investigation)（[HN 讨论](https://news.ycombinator.com/item?id=51093891)，82 点，22 条评论）：原文返回 403，标题称监管机构把六旗乐园过山车相关脑损伤归咎于乘客，本期只记标题。
- [Old cRPGs on a Cheap Plastic Handheld](https://max.engineer/miyoo-flip-crpgs)（[HN 讨论](https://news.ycombinator.com/item?id=51093092)，70 点，23 条评论）：作者讲述如何借助大语言模型，把童年时玩的旧电脑角色扮演游戏适配到廉价掌机上。
- [Tell HN: Read more "noob" stories and comments](https://news.ycombinator.com/item?id=51093184)（[HN 讨论](https://news.ycombinator.com/item?id=51093184)，58 点，21 条评论）：介绍 HN 上查看新账号所提交帖子和评论的专门页面。
- [Show HN: Learn to crew and skipper a yacht - theory and 3D simulated exercises](https://yacht-simulator.up.railway.app)（[HN 讨论](https://news.ycombinator.com/item?id=51093827)，44 点，8 条评论）：面向新船员和新船长的帆船学习应用，包含交互式理论和三维模拟练习。
- [New Polymarket accounts tripled to 32.5% of YES buyers before the Cuba strike](https://www.petervijeh.com/projects/cuba-strike)（[HN 讨论](https://news.ycombinator.com/item?id=51095595)，44 点，5 条评论）：作者分析美国打击古巴前的预测市场，称打击前 24 小时内 Polymarket 买入 YES 的人中，新账户占比从 11.0% 升至 32.5%，但未发现大额资金扫盘。
- [Beyond the Git bottleneck: scaling Git on any server](https://www.source.dev/journal/beyond-the-git-bottleneck)（[HN 讨论](https://news.ycombinator.com/item?id=51093845)，33 点，7 条评论）：Source.dev 介绍无需修改 Git 服务器或客户端的 SourceFS，文中的性能提升数字为该公司自己的说法。
- [The recovery of the Morris Worm's original source code, after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm)（[HN 讨论](https://news.ycombinator.com/item?id=51095312)，28 点，4 条评论）：Stratosphere 实验室称，在 1988 年 Morris 蠕虫事件 38 年后找回了其原始源代码。
- [Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)（[HN 讨论](https://news.ycombinator.com/item?id=51094636)，21 点，4 条评论）：Meta 研究团队发布的音乐源分离模型，可把歌曲分成人声、贝斯、鼓和其他乐器；项目自称达到当前最佳水平。
- [The CIA's Covert Playbook in Cuba: An "Amtrunk" Precedent](https://nsarchive.gwu.edu/briefing-book/cuba/2026-11-17/cias-covert-playbook-cuba-amtrunk-precedent)（[HN 讨论](https://news.ycombinator.com/item?id=51095482)，20 点，11 条评论）：美国国家安全档案馆公布解密文件，披露中情局一份试图推翻古巴政府的历史行动建议。
- [OWASP LLM v2.0 and NIST AI 600-1 vendor procurement kit and CLI](https://github.com/Aligned-Institute/owasp-llm-procurement-checklist)（[HN 讨论](https://news.ycombinator.com/item?id=51093486)，16 点，1 条评论）：参照 OWASP LLM 和 NIST AI 600-1 的开源 AI 供应商安全采购评估工具包，附带 Python 评分命令行工具。
- [Breaking AES for the Price of a Kebab: DIY Side-Channel Power Analysis \[video\]](https://media.ccc.de/v/40c3-2800-breaking-aes-for-the-price-of-a-kebab-diy-side-channel-power-analysis-without-a-chipwhisperer)（[HN 讨论](https://news.ycombinator.com/item?id=51095170)，11 点，0 条评论）：第 40 届混沌通信大会的演讲视频，介绍用低成本分立元件搭建功耗侧信道分析实验。
- [Show HN: Macbeth as Puppet Theater](https://macbeth.10kilobyte.com/)（[HN 讨论](https://news.ycombinator.com/item?id=51072976)，8 点，3 条评论）：原文返回 403；作者在 HN 上介绍，这是用 HTML、JavaScript 和 SVG 制作的《麦克白》数字木偶剧，配有现代英语对白和 AI 配音。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要约在 2026-12-29 07:39 Asia/Shanghai（UTC+8）读取；使用公开连接器读取全球（WOEID 1）、美国（23424977）和日本（23424856）热榜。全球榜首位是 [Cuba](https://x.com/search?q=Cuba)（约 642.5 万条），第二位是 [Trump](https://x.com/search?q=Trump)（约 329.0 万条），榜上还有 [Castro](https://x.com/search?q=Castro)、[Venezuela](https://x.com/search?q=Venezuela) 和 [Iran](https://x.com/search?q=Iran)。美国榜同样以 [Cuba](https://x.com/search?q=Cuba) 居首，并有 [Havana](https://x.com/search?q=Havana)、[Public Law 87-733](https://x.com/search?q=Public%20Law%2087-733) 等。日本榜首位仍是上一期提到的 [電車ガラガラ](https://x.com/search?q=%E9%9B%BB%E8%BB%8A%E3%82%AC%E3%83%A9%E3%82%AC%E3%83%A9)，此外有 [キューバ](https://x.com/search?q=%E3%82%AD%E3%83%A5%E3%83%BC%E3%83%90)（古巴的日文写法）、[#C109](https://x.com/search?q=%23C109) 和 [ビッグサイト](https://x.com/search?q=%E3%83%93%E3%83%83%E3%82%B0%E3%82%B5%E3%82%A4%E3%83%88)。本期全球和美国热榜明显比上一期更集中于国际政治，上一期美国榜当时以体育话题为主。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。已写过的内容不再重写，包括 METR 对 Anthropic 监控的评估、Springer Nature 因网络安全事件下线、OpenAI 收入增长放缓、Claude Duet、印度网络监管咨询文件，以及日本年度词 gyurareru。

全球热榜上的 [Cuba](https://x.com/search?q=Cuba) 与上文全球头条中美国打击古巴的续报是同一事件，这里不重复展开。

**[China Submits First Comprehensive National AI Law Draft](https://x.com/i/trending/2137397291535499336)**（更新 2026-12-29 03:46 Asia/Shanghai）平台摘要说，中国提交了首部综合性全国人工智能法律草案，共六章 81 条，涵盖 AI 发展、治理和国际合作。草案采取分级监管：低风险系统规定较宽松，国防、健康等关键领域更严格，并强调伦理、安全和以人为本。摘要还说，草案仍需经过进一步审议和征求公众意见。这是 X 平台对草案的转述，本期没有打开法律草案原文；若最终通过，分级方式将关系到不同应用需要承担多少合规成本。

**[OpenAI Launches Instant iOS App Previews from Any Device](https://x.com/i/trending/2137630295801401468)**（更新 2026-12-29 06:05 Asia/Shanghai）平台摘要说，OpenAI 的 Codex Cloud 新功能让 ChatGPT Plus、Pro 或 Business 用户用自然语言创建并预览 iPhone 和 iPad 应用，交互式预览直接出现在对话旁，不需要 Xcode。摘要同时提到，完整的原生构建仍需要 Mac。这项功能降低了制作原型的门槛，但正式发布原生应用仍有设备和平台方面的要求。

**[Bengaluru Waiters Wear Camera Harnesses to Train AI Robots](https://x.com/i/trending/2137589355912794501)**（更新 2026-12-29 04:02 Asia/Shanghai）平台摘要说，印度班加罗尔 Koramangala 的 Bistro Claytopia 餐厅员工佩戴美国公司 Instawork 提供的 Instacore 设备，在日常厨房和用餐服务中录制第一视角视频、手部动作、音频和空间数据，用于训练机器人和物理 AI 模型。摘要称已有约 6000 名印度工人参与并获得额外收入。讨论分歧在于：这是增加收入的机会，还是在帮助训练可能取代服务业岗位的机器。

**[Lenskart Launches AI-Powered B Smart Glasses to Cut Smartphone Reliance](https://x.com/i/trending/2137584938904129707)**（更新 2026-12-29 00:28 Asia/Shanghai）平台摘要说，眼镜公司 Lenskart 推出 B Smart Glasses，内置摄像头和由 Gemini 驱动的 AI 助手，支持 40 多种语言，重量 40 克。摘要说，完整功能仍需与智能手机配合使用。上述参数是平台摘要转述的产品信息。

**[Teen’s Handwritten Essay Flagged as 94% AI by College](https://x.com/i/trending/2137630295805599761)**（更新 2026-12-29 03:30 Asia/Shanghai）平台摘要说，一名母亲在网上讲述，她女儿手写的文章被大学的 AI 检测工具判定为 94% 由 AI 生成。摘要提到，越来越多报告称这类工具会误判文笔较好的人工写作，尤其涉及成绩优异者和非母语写作者。这是社交媒体上流传的个案，本期无法核实；它反映出把单一检测比例当作学术处分依据所引发的争议。

**[Linus Torvalds Turns 57, Honored for Linux and Git Legacy](https://x.com/i/trending/2137589356156051459)**（更新 2026-12-29 07:19 Asia/Shanghai）平台摘要说，X 上用户祝贺 Linus Torvalds 迎来 57 岁生日，回顾他创建 Linux 内核以及 2005 年创建 Git 的经历。今天 HN 上也有 Linux man-pages 因缺少资金停止维护、以及 Git 扩展性方面的文章，开源基础设施由谁维护，是这些讨论背后共同的问题。

## 6. 微博热搜

微博热搜来自 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch)，写稿前于 2026-12-29 07:42:55 Asia/Shanghai（UTC+8）刷新。

**置顶政务：** [#2026年有个热词叫向东看#](https://s.weibo.com/weibo?q=%232026%E5%B9%B4%E6%9C%89%E4%B8%AA%E7%83%AD%E8%AF%8D%E5%8F%AB%E5%90%91%E4%B8%9C%E7%9C%8B%23)。[人民日报相关内容](https://k.sina.cn/article_2803301701_ma716fd4503302jbya.html?vt=4&from=mil) 称「向东看」是 2026 年的一个热词，并称越来越多国家走近中国、读懂中国。这是官方媒体发布的年终话题。

**广告位：** 刷新后榜上标记为广告的是 [王力宏见证腾势Z中国超跑时刻](https://s.weibo.com/weibo?q=%E7%8E%8B%E5%8A%9B%E5%AE%8F%E8%A7%81%E8%AF%81%E8%85%BE%E5%8A%BFZ%E4%B8%AD%E5%9B%BD%E8%B6%85%E8%B7%91%E6%97%B6%E5%88%BB)；首次采集时的广告位是「睡硬板床可以护腰是误区」，刷新后已不在列表中。广告位不作为自然热搜展开。微博搜索页本次仍跳转到访客验证页，以下自然热搜的背景用媒体报道核对。

**自然热搜：**

**[山姆499元羊毛大衣被抢断货](https://s.weibo.com/weibo?q=%E5%B1%B1%E5%A7%86499%E5%85%83%E7%BE%8A%E6%AF%9B%E5%A4%A7%E8%A1%A3%E8%A2%AB%E6%8A%A2%E6%96%AD%E8%B4%A7)**（热搜第 1，约 95.1 万）[九派新闻经新浪转载的内容](https://www.sina.cn/news/detail/5381341751541844.html) 说，12 月 28 日记者走访武汉两家山姆门店，这款短款大衣均已售罄；店员称一个月前就开始慢慢缺货，补货时间不清楚。吊牌标注成分为 90% 绵羊毛和 10% 山羊绒，社交平台上的试穿和成分分享进一步推高了热度。这个话题反映出冬季消费中对性价比较高商品的集中需求。

**[C罗呼吁各国领袖停止战争](https://s.weibo.com/weibo?q=C%E7%BD%97%E5%91%BC%E5%90%81%E5%90%84%E5%9B%BD%E9%A2%86%E8%A2%96%E5%81%9C%E6%AD%A2%E6%88%98%E4%BA%89)**（热搜第 2，约 67.7 万）与 **[C罗获环足奖最伟大特别奖](https://s.weibo.com/weibo?q=C%E7%BD%97%E8%8E%B7%E7%8E%AF%E8%B6%B3%E5%A5%96%E6%9C%80%E4%BC%9F%E5%A4%A7%E7%89%B9%E5%88%AB%E5%A5%96)**（热搜第 9，约 11.9 万）来自同一场活动。[网易转载的报道](https://www.163.com/dy/article/LF9K6G7F0549BAP0.html) 援引 Goal 说，12 月 28 日，C 罗在迪拜举行的环球足球奖颁奖典礼上获奖，并在感言中呼吁世界领导人停止战争，希望他们能在 2027 年就此作出决定。这一发言出现在美国打击古巴的同一天，因而与当天的国际新闻形成呼应；报道本身没有说他是针对这一事件发言。

**[我国黑土地体检指标不断转优](https://s.weibo.com/weibo?q=%E6%88%91%E5%9B%BD%E9%BB%91%E5%9C%9F%E5%9C%B0%E4%BD%93%E6%A3%80%E6%8C%87%E6%A0%87%E4%B8%8D%E6%96%AD%E8%BD%AC%E4%BC%98)**（热搜第 3，约 52.6 万）[网易转载的央视网消息](https://www.163.com/dy/article/LF6DP24U0514R9KQ.html) 说，第三次全国土壤普查黑土地专题调查显示，我国黑土地面积为 4.26 亿亩。农业农村部监测称，黑土地「变薄、变瘦、变硬」的退化趋势总体变缓，一些地区质量有效提升；今年中央财政安排 43 亿元，支持实施超过 1 亿亩黑土地保护性耕作。报道用的是「总体变缓」「一些地区」等限定表述，并不表示所有地区都已恢复。

**古巴相关话题：** **[美国打击古巴](https://s.weibo.com/weibo?q=%E7%BE%8E%E5%9B%BD%E6%89%93%E5%87%BB%E5%8F%A4%E5%B7%B4)**（热搜第 5，约 24.9 万）、**[古巴与美国断交](https://s.weibo.com/weibo?q=%E5%8F%A4%E5%B7%B4%E4%B8%8E%E7%BE%8E%E5%9B%BD%E6%96%AD%E4%BA%A4)**（热搜第 8，约 15.7 万），以及 [古巴召开紧急军事会议](https://s.weibo.com/weibo?q=%E5%8F%A4%E5%B7%B4%E5%8F%AC%E5%BC%80%E7%B4%A7%E6%80%A5%E5%86%9B%E4%BA%8B%E4%BC%9A%E8%AE%AE)、[美国逼迫古巴作出实质性妥协](https://s.weibo.com/weibo?q=%E7%BE%8E%E5%9B%BD%E9%80%BC%E8%BF%AB%E5%8F%A4%E5%B7%B4%E4%BD%9C%E5%87%BA%E5%AE%9E%E8%B4%A8%E6%80%A7%E5%A6%A5%E5%8D%8F)、[古巴领导人目前都在古巴](https://s.weibo.com/weibo?q=%E5%8F%A4%E5%B7%B4%E9%A2%86%E5%AF%BC%E4%BA%BA%E7%9B%AE%E5%89%8D%E9%83%BD%E5%9C%A8%E5%8F%A4%E5%B7%B4) 等同时在榜。主要事实见上文全球头条。除打击和断交外，其余几个微博标题所对应的具体说法，本期没有逐一找到可核对的报道，只记录话题在榜。

**[围堵女教师涉事学生停课家长道歉](https://s.weibo.com/weibo?q=%E5%9B%B4%E5%A0%B5%E5%A5%B3%E6%95%99%E5%B8%88%E6%B6%89%E4%BA%8B%E5%AD%A6%E7%94%9F%E5%81%9C%E8%AF%BE%E5%AE%B6%E9%95%BF%E9%81%93%E6%AD%89)**（热搜第 14，约 11.8 万）与 **[丹凤中学 老师该怎么管学生](https://s.weibo.com/weibo?q=%E4%B8%B9%E5%87%A4%E4%B8%AD%E5%AD%A6%20%E8%80%81%E5%B8%88%E8%AF%A5%E6%80%8E%E4%B9%88%E7%AE%A1%E5%AD%A6%E7%94%9F)**（热搜第 17，约 11.7 万）相关。[澎湃新闻的报道](https://www.thepaper.cn/newsDetail_forward_34802505) 说，12 月 27 日有网友发布视频，称陕西商洛丹凤中学多名男生将一名女教师围到墙角，还有学生用羽毛球拍触碰老师头部。校方工作人员表示，老师正接受心理辅导，涉事学生已停课，家长已向老师道歉；丹凤县委宣传部 12 月 28 日表示教育部门正在核实具体情况。[另一篇澎湃号报道](https://www.thepaper.cn/newsDetail_forward_34801988) 转述校方说法，称视频拍摄于 12 月 25 日，学校还会进一步处理。后续处理结果尚未公布，讨论也延伸到教师如何管理学生。

**[多地宣布结婚发钱了](https://s.weibo.com/weibo?q=%E5%A4%9A%E5%9C%B0%E5%AE%A3%E5%B8%83%E7%BB%93%E5%A9%9A%E5%8F%91%E9%92%B1%E4%BA%86)**（热搜第 21，约 11.7 万）[网易转载的综合报道](https://www.163.com/dy/article/LF8M4CQE0519DDQ2.html) 说，2027 年元旦多地婚姻登记处将开放服务。报道还梳理了各地奖励结婚的措施：湖北丹江口市发放 666 元新婚红包，并提供购房消费券和文旅商务消费券；杭州、宁波、义乌等地发放结婚消费券，广东部分村和社区也出台了奖励措施。这些是各地自行出台的政策，条件和金额并不统一。

**[中方回应特朗普重申台湾是中国一部分](https://s.weibo.com/weibo?q=%E4%B8%AD%E6%96%B9%E5%9B%9E%E5%BA%94%E7%89%B9%E6%9C%97%E6%99%AE%E9%87%8D%E7%94%B3%E5%8F%B0%E6%B9%BE%E6%98%AF%E4%B8%AD%E5%9B%BD%E4%B8%80%E9%83%A8%E5%88%86)**（热搜第 40，约 8.4 万）与上文全球头条是同一事件。[京报网](https://news.bjd.com.cn/2026/12/28/12084271.shtml) 报道，12 月 28 日外交部发言人毛宁在回应相关提问时表示，世界上只有一个中国，台湾是中国的一部分，一个中国原则是中美三个联合公报确立的两国关系的政治基础。

**[蔚来四款车型升级NWM3.0](https://s.weibo.com/weibo?q=%E8%94%9A%E6%9D%A5%E5%9B%9B%E6%AC%BE%E8%BD%A6%E5%9E%8B%E5%8D%87%E7%BA%A7NWM3.0)**（热搜第 50，约 7.2 万）是刷新后新进入榜单的科技话题。本期只确认该话题在榜，没有打开能够核对四款具体车型的报道，因此不展开车型和功能。

速览（偏娱乐或生活）：[刘浩存终于要演古装剧了吗](https://s.weibo.com/weibo?q=%E5%88%98%E6%B5%A9%E5%AD%98%E7%BB%88%E4%BA%8E%E8%A6%81%E6%BC%94%E5%8F%A4%E8%A3%85%E5%89%A7%E4%BA%86%E5%90%97)、[黄轩新剧相亲对象是张雪迎](https://s.weibo.com/weibo?q=%E9%BB%84%E8%BD%A9%E6%96%B0%E5%89%A7%E7%9B%B8%E4%BA%B2%E5%AF%B9%E8%B1%A1%E6%98%AF%E5%BC%A0%E9%9B%AA%E8%BF%8E)、[复仇者联盟5](https://s.weibo.com/weibo?q=%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5)、[炎亚纶纠正吴尊错字](https://s.weibo.com/weibo?q=%E7%82%8E%E4%BA%9A%E7%BA%B6%E7%BA%A0%E6%AD%A3%E5%90%B4%E5%B0%8A%E9%94%99%E5%AD%97)、[王一博新春系列大片](https://s.weibo.com/weibo?q=%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%96%B0%E6%98%A5%E7%B3%BB%E5%88%97%E5%A4%A7%E7%89%87)、[傅园慧衣柜里全是同款衣服](https://s.weibo.com/weibo?q=%E5%82%85%E5%9B%AD%E6%85%A7%E8%A1%A3%E6%9F%9C%E9%87%8C%E5%85%A8%E6%98%AF%E5%90%8C%E6%AC%BE%E8%A1%A3%E6%9C%8D)、[孙浩曝被演员低价抢戏](https://s.weibo.com/weibo?q=%E5%AD%99%E6%B5%A9%E6%9B%9D%E8%A2%AB%E6%BC%94%E5%91%98%E4%BD%8E%E4%BB%B7%E6%8A%A2%E6%88%8F)、[室友喝粥硬转3元我无语了](https://s.weibo.com/weibo?q=%E5%AE%A4%E5%8F%8B%E5%96%9D%E7%B2%A5%E7%A1%AC%E8%BD%AC3%E5%85%83%E6%88%91%E6%97%A0%E8%AF%AD%E4%BA%86)。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，本次重新抓取了十个频道的视频页、直播页和播客页。Latent Space 与 Goodfire、Greptile 的对谈，All-In 与 Hugging Face 首席执行官的一期，Dwarkesh Patel 与 Sergey Levine、No Priors 与黄仁勋、a16z 与 Gemini 团队、Lenny's Podcast、Y Combinator 与 Lex Fridman 近几天的节目，都已在查重档案中，不再重写。

**[Personal Agents, Clearly Explained for 2027: Grok Bot, Muse, Dots, Duet, Instinct | Josh Elman](https://www.youtube.com/watch?v=2hVMu9GBxDA)**（Peter Yang and a16z，45:01，发布 2026-12-27 22:00 Asia/Shanghai，[观看页面](https://www.youtube.com/watch?v=2hVMu9GBxDA)）这期出现在 a16z 直播页，是 Peter Yang 与 a16z 合作发布的节目；视频页显示的发布频道为 Peter Yang。官方简介说，Peter Yang 采访了 a16z 合伙人 Josh Elman，讨论个人智能体领域，以及 Grok Bot、Muse、Duet、Dots、Instinct 等产品各自的优缺点，还谈到他们喜欢的使用场景和如何建立对智能体的信任。章节包括三类个人智能体、智能体为何成为互联网新的入口、主动帮助与过度介入的界限、Siri 出现过的问题，以及在群聊中加入智能体需要注意的地方。其中有一章涉及节目简介所写的 Instinct 100 亿美元估值，这是节目方的说法。

另有一条 a16z 合作节目讨论 AI 与生物学，发布于 2026-12-17 21:13 Asia/Shanghai，已超过约 10 天，本期不列入。Y Combinator 视频页上仍有一条 13 分 30 秒的产品介绍，时长不足约 15 分钟，不列入。本期只找到上述 1 条符合条件且未写过的新访谈，少于通常的四至六条，不用已写过的视频凑数。

## 8. 本月阅读与今日书摘

今天是星期二。仓库里的阅读计划只覆盖 2026 年 11 月《人月神话》的工作日分期，没有把 12 月 29 日列为某一期书摘。

本期再次检查了 docs/ 和 reading.md，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。书单上的四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期二开盘前，采用的是周一 12 月 28 日的官方读数：黄金较上一期早报下降约 0.59%，市场化参考汇率较上一期早报小幅下降，12 月 28 日官方中间价较 12 月 25 日上调至 6.7017；A 股 12 月 28 日收盘小幅下跌。北京今天白天晴、最高 5℃，预报显示 12 月 31 日降温明显。国际新闻、X 热榜和微博热搜都被美国 12 月 28 日打击古巴、古巴宣布与美国断交占据了显著位置，美方给出的理由与古巴方面的说法仍然相互矛盾。技术圈则集中讨论对 AI 公司的信任，包括 Claude Desktop 的隐藏检测模块和研究者离开 Claude 的说法；Ansible Galaxy 发生安全事件、Linux man-pages 停止维护，则把注意力引向软件供应链和开源基础设施。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
