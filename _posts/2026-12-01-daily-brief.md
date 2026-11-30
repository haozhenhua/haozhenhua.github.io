---
layout: post
title: "早报 · 2026-12-01"
date: 2026-12-01 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-01 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/01/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 1 日（星期二）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:32–07:33 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:32，原文页约在 07:36；X 热榜与相关讨论约在 07:33–07:38；油管频道页约在 07:32，节目页约在 07:36。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World / International RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401；美联社经由 RSSHub 的源返回 403（Cloudflare 验证页），这三家本期不列入。《纽约时报》World RSS 可用，但正文页返回 403，相关条目只根据 RSS 标题与摘要改写。今天是星期二早晨，写稿时当日人民币中间价（通常约 09:15 公布）和 A 股开盘（09:30）尚未公布，人民币中间价采用 11 月 30 日已公布的官方中间价，A 股采用 11 月 30 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期二早晨，证券市场尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,655.87 美元/盎司 | 较上一期早报（2026-11-30 07:32:59 Asia/Shanghai (UTC+8)）−61.33（−1.65%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3655.870117，报价单位为美元/盎司；接口 updatedAt 为 2026-11-30T23:32:31Z（合 2026-12-01 07:32:31 Asia/Shanghai）。涨跌按上一期早报入库的同源读数 3,717.20 计算。 | 采集 2026-12-01 07:32:40 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7080 | 较上一发布日（2026-11-27）的 6.7075 上调 0.0005 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。今天是星期二，写稿时当日中间价尚未公布，本条为 11 月 30 日（星期一）已公布的中间价，不是尚未发生的周二中间价。11 月 28–29 日为周末，无中间价。接口时间戳 tstext 为 2026-12-01 07:32:40。 | 采集 2026-12-01 07:32:40 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.663913 | 较上一期早报（2026-11-29 08:02:31 Asia/Shanghai (UTC+8)）−0.011079（−0.17%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Mon, 30 Nov 2026 00:02:32 +0000（合 2026-11-30 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Tue, 01 Dec 2026 00:35:42 +0000（合 2026-12-01 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 11 月 30 日这次日更。 | 采集 2026-12-01 07:32:41 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,674.49 | 较昨收 3,606.49 +68.00（+1.89%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 11 月 30 日（星期一）收盘价，开盘 3,600.54，最高 3,674.49，最低 3,592.51，行情时间戳 20261130161427。今天是星期二，写稿时尚未开盘，本期采用该日收盘而非开盘或盘中价。[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 同期返回 3,674.49、+68.0、+1.89%，开高低一致；[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,674.4922、+68.0054、+1.89%，价格一致。 | 采集 2026-12-01 07:32:40 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 11,153.74 | 较昨收 10,814.02 +339.72（+3.14%） | 同一组腾讯财经接口，11 月 30 日收盘价，开盘 10,853.29，最高 11,178.30，最低 10,708.01，行情时间戳 20261130161403。东方财富交叉核对为 11,153.74、+339.72、+3.14%；新浪财经为 11,153.74、+339.718、+3.14%，一致。 | 采集时间同上 |

黄金较上一期早报回落；市场化参考汇率略走低。A 股和人民币中间价都是 11 月 30 日那一组已公布的官方数字，不是对今天开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；接口 https://weather.cma.cn/api/weather/view?stationid=54511 于 2026-12-01 07:32:40 Asia/Shanghai（UTC+8）返回成功，lastUpdate 为 2026/12/01 07:20。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。该接口本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有降水量字段，不编造雨量。预警列表 alarm 本期为空。

**当前实况**（接口 now，源站更新 2026/12/01 07:20）：气温 0.4℃，体感 −2.2℃，天气相关字段为北风、风力「微风」、风速 0.6 米/秒，湿度 35%，气压 1026.0 百帕，降水量 0.0。

**今日（12 月 1 日，星期二）预报：** 白天晴，最高 10.0℃，南风微风；夜间多云，最低 0.0℃，北风微风。

**未来 2–3 天展望：**

- 12 月 2 日（星期三）：白天多云，最高 9.0℃，北风微风；夜间多云，最低 1.0℃，北风微风。
- 12 月 3 日（星期四）：白天多云，最高 8.0℃，南风微风；夜间阴，最低 −2.0℃，南风微风。
- 12 月 4 日（星期五）：白天多云，最高 8.0℃，北风微风；夜间阴，最低 0.0℃，东北风微风。

### 海淀区与昌平区本地新闻

本地新闻列表于 07:32 前后抓取，原文页约在 07:36。已经写过的事件不重复展开。海淀区第十四次党代会此前已预告于 12 月 1 日至 4 日召开，今早区政列表里还没有开幕当日的新稿，故不把旧预告再写一遍。

#### 海淀区

**[海淀区商务局举办「政策进园区」出海东南亚专题宣讲会](https://zyk.bjhd.gov.cn/ywdt/bmdt/202611/t20261130_4837576.shtml)**。来源：区商务局，发布 2026-11-30 14:57。稿件称，近日由区商务局主办、海淀自贸试验区科技创新片区协同发展促进会承办的宣讲会在学清嘉创大厦举行，面向辖区科技企业讲解「两区」与外资外贸扶持政策。区商务局副局长刘潇到场致辞。会上还有招商银行北京分行介绍自贸试验区分账核算业务，以及机构就东南亚产业格局、跨境税务和出海实操作分享。这是一场政策宣讲与对接活动报道，不是对企业出海成效的统计公报。

**[上地街道「社工暖心服务」社会倡导活动举办](https://zyk.bjhd.gov.cn/ywdt/jzdt/202611/t20261130_4837584.shtml)**。来源：上地街道，发布 2026-11-30 15:10，文末注明文章转自《海淀报》。报道写，活动在上地南路社区服务站礼堂举行，是上地街道 2026 年度「社工暖心服务」试点项目「凝心共治·暖心护航」的一部分，落地社区为上地南路社区和体育大学颐清园社区。现场有两个社区居民的文艺演出，并设置签名墙和拍照环节。稿件把活动定位为社会倡导，而不是一项新的全区社工制度发布。

#### 昌平区

**[昌平头茬草莓抢「鲜」上市！开启冬日「莓」好时光](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112818025989589/index.html)**。来源：北京昌平 APP，时间 2026-11-28 18:18。报道写，头茬草莓已陆续成熟上市。稿件引用北京万德园农业科技发展有限公司负责人张立志的话说，园区种植 10 余个品种，主栽隋珠，头茬果自 11 月中旬陆续产出，较往年提前约 10 天，累计产量约 2 吨，采摘价格区间为 120–150 元/斤；平均甜度「可达 13 到 15 度」是受访者的说法。区农业技术推广站高级农艺师韩立红把提早成熟归因于高海拔冷凉育苗、早熟品种和环境、水肥调控等集成技术。报道称，2026–2027 年种植季全区草莓总种植面积近 3000 亩，覆盖 13 个镇（街）、1300 余户农户；大批草莓预计 12 月成熟，采收可持续至次年 5 月。面积、户数和产量都是这则报道给出的数字。

**[企业「点单」 城管「接单」 昌平区城管执法局上门开展「预约式」合规指导](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112818022724164/index.html)**。来源：北京昌平 APP，时间 2026-11-28 18:17。稿件写，区城管执法局应企业预约，到某渣土消纳场做非处罚性的合规指导，内容包括进出场车辆检查、扬尘管控、苫盖洒水和双向称重系统等。报道称，预约由企业在「京通」平台发起，属于一体化综合监管和优化营商环境相关安排，重点是从事后处罚转向事前预防。文中还写，下一步将围绕建筑垃圾消纳、工地扬尘、餐饮燃气、洗车节水等场景做培训和回访。这是一则执法服务报道，不是处罚统计。

**[聚焦全民参保集中宣传月 医保政策宣传走进城南街道拓然家苑社区](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112916435512678/index.html)**。来源：北京昌平 APP，时间 2026-11-29 16:59。报道称，11 月 27 日，区医保局联合城南街道、城南社区卫生服务中心，在拓然家苑社区公益小屋开展「中国医保 一生守护」进社区宣传，讲解参保缴费、报销待遇、异地就医备案和家庭共济等，并面向老年人、灵活就业人员介绍办理途径；社区卫生服务中心同期提供义诊。这是宣传活动报道，不是新的参保数据发布。

**[把暖意送到奔跑路上 天通苑南街道暖心服务守护新就业群体](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026113016092133245/index.html)**。来源：北京昌平 APP，时间 2026-11-30 16:11。稿件介绍 2026 年度天通苑南街道「社工暖心服务」项目，由昌平区仁爱社会工作事务所落地，服务外卖骑手和快递员。内容包括 10 月的倡导活动与「骑手友好商户」授牌、11 月「初遇·骑缘」小组交流（报道写有 18 名骑手、快递员参加），以及交通安全、保险申报、差评申诉等分享和拉伸课堂。街道还上线「天南善行」小程序，骑手可用微信注册，上报便民善举或辖区问题以积分兑换物资。这些安排和人数都是报道口径。

**[错时排查补盲区 十三陵镇抓实消防安全专项检查](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026113013524369122/index.html)**。来源：北京昌平 APP，时间 2026-11-30 14:08。报道写，十三陵镇联合检查组以「错时检查」方式，对辖区商店、饭店等经营场所做消防安全夜查，排查灭火器、疏散通道、电气线路、用火用电用气和是否违规住人等；针对灭火器过期、通道堆物、应急照明损坏等隐患，现场提出整改意见并责令限期改正。这是一则镇级夜查报道，不是全区火灾统计。

## 3. 全球头条

BBC World、BBC 中文和《纽约时报》World RSS 于 2026-12-01 07:32:40–07:32:42 Asia/Shanghai（UTC+8）抓取成功。《卫报》World / International RSS 返回 403；路透社返回 401；美联社 RSSHub 源返回 403，这三家本期不列入。纽约时报正文页返回 403，相关条目只根据 RSS 标题与摘要改写，不假装读过全文。

**续报：西班牙大选后的组阁与党魁更迭。** 昨报已写到人民党（PP）宣布获胜、首相佩德罗·桑切斯（Pedro Sánchez）承认失败，以及计票接近完成时的席次。BBC **[Spain's right wing seeks coalition as PM resigns as party leader over election loss](https://www.bbc.co.uk/news/articles/cmly52nyq0ldo)**（RSS 时间 Mon, 30 Nov 2026 15:46:43 GMT，合 2026-11-30 23:46:43 Asia/Shanghai）写，桑切斯随后宣布辞去社会党领袖职务，称「进步阵营」力量不够。报道写，PP 与反移民的极右翼 Vox 合计得票超过 48.6%，再加上纳瓦拉一个小型中右翼盟友，右翼阵营正走向 10 个议席的议会多数；阿尔贝托·努涅斯·费霍（Alberto Núñez Feijóo）说「西班牙要求变革」，并称将尝试为所有人执政。稿件明确写，两党仍需就联盟达成协议，费霍成为首相还需要时间。Vox 领导人圣地亚哥·阿瓦斯卡尔（Santiago Abascal）提出的优先事项包括放松管制、调整移民政策和减税，并把「收回休达（Ceuta）」列为谈判要求之一；他同时说，当天不具体谈与 PP 的各种组阁可能。纽约时报 RSS **[Spain’s Far Right Weighs Joining Coalition, and Sánchez Quits as Socialist Chief](https://www.nytimes.com/2026/11/30/world/europe/spain-election-results-vox-feijoo.html)**（Mon, 30 Nov 2026 22:51:09 +0000，合 2026-12-01 06:51:09 Asia/Shanghai）也提到桑切斯辞去社会党领袖、Vox 在大选中大增，正文页返回 403，细节以已打开的 BBC 稿为准。同日 BBC **[What Spain's election means for Europe](https://www.bbc.co.uk/news/articles/c9kgmz28x484o)**（RSS 时间 Mon, 30 Nov 2026 19:23:04 GMT，合 2026-12-01 03:23:04 Asia/Shanghai）把这场选举放进欧洲后续选举的语境里，并提醒：联盟能否在乌克兰、摩洛哥移民和欧盟贸易等问题上磨合，仍有待观察，不宜把组阁谈判写成新政府已经就职。

**续报：杜特尔特在海牙出庭并全部否认罪名。** 昨报只写到国际刑事法院定于星期一开庭。BBC **[Ex-president Duterte pleads not guilty as his crimes against humanity trial opens](https://www.bbc.co.uk/news/articles/ckjre0jn2y9zo)**（RSS 时间 Mon, 30 Nov 2026 17:12:42 GMT，合 2026-12-01 01:12:42 Asia/Shanghai）写，81 岁的菲律宾前总统罗德里戈·杜特尔特（Rodrigo Duterte）在海牙出庭，就全部指控表示「I plead not guilty to all the charges」。他被控危害人类罪，具体包括三项谋杀和谋杀未遂；检方称指控覆盖 2011 年至 2019 年的 49 起事件，涉及 76 项谋杀和两起谋杀未遂，既包括他担任达沃市长的时期，也包括总统任期。检方指控他「使用警察和杀手」杀害涉嫌毒贩和吸毒者，并播放他自述相关行动的视频片段。报道写，一些人权组织认为这场禁毒运动中多达 3 万人丧生——这是人权组织的估计，稿件也写真正死亡人数将永远无法确知。辩护方预计会主张，那些言论是强硬修辞，不能按字面理解。BBC 中文亦有庭审说明和受害者家属访问稿，与英文稿同属这一庭审节点。

**[Kim Jong Un to visit China, says state media](https://www.bbc.co.uk/news/articles/c6zjrp3lk84zo)**（BBC，RSS 时间 Mon, 30 Nov 2026 22:11:04 GMT，合 2026-12-01 06:11:04 Asia/Shanghai）。朝中社称，金正恩应习近平邀请访华，已于星期二乘坐专列出发，预计星期四返回平壤；随行有朝鲜高级官员。BBC 写，这是他自去年 10 月以来第三次访华，也是今年第二次。行程时间点在习近平前往佛罗里达出席二十国集团峰会、并将与美国总统唐纳德·特朗普会面之前约两周。报道称，BBC 了解到深圳三边会晤期间曾试图安排特朗普与金正恩见面，最终没有实现。稿件还回顾，金正恩日前在国产核设施考察时称拥核是「不可逆转的现实」。分析人士对中方能在美朝之间调解多少存在分歧。纽约时报 RSS **[Why Is Kim Jong-un Going to China, and What’s in It for Xi?](https://www.nytimes.com/2026/11/30/world/asia/north-korea-kim-jong-un-china-summit.html)** 从北京作为沟通渠道的角度写同一行程，正文页返回 403，不展开未读到的细节。

**[Lebanon arrests Syrian ex-general wanted in connection with chemical weapons attacks](https://www.bbc.co.uk/news/articles/cmly74nvjglzo)**（BBC，RSS 时间 Mon, 30 Nov 2026 19:37:09 GMT，合 2026-12-01 03:37:09 Asia/Shanghai）。报道写，曾是巴沙尔·阿萨德高级军事顾问、并负责叙利亚化学武器计划的巴萨姆·哈桑（Bassam al-Hassan）在黎巴嫩被捕，依据是法国发出、经国际刑警组织通报的逮捕令，涉及 2013 年化学武器袭击。匿名消息源告诉路透社和法新社这一消息；黎巴嫩安全官员对路透社称，他上周已被羁押并接受问询，另一名黎巴嫩高级官员则称下一步将是引渡法国。报道并回顾，BBC 与 NPR 先前调查认为，阿萨德政权倒台后，哈桑因愿意提供美国记者奥斯汀·泰斯（Austin Tice）2012 年在叙利亚被绑走一案的信息，曾在黎巴嫩得到安排。泰斯下落仍是未决问题，本期不把调查中的相互矛盾说法写成已有定论。纽约时报 RSS 同日亦有逮捕报道，正文页返回 403。

**[Court rejects Sarkozy appeal in Libya campaign financing case](https://www.bbc.co.uk/news/articles/cmp3vxqnk3p4o)**（BBC，RSS 时间 Mon, 30 Nov 2026 15:42:06 GMT，合 2026-11-30 23:42:06 Asia/Shanghai）。巴黎上诉法院驳回法国前总统尼古拉·萨科齐（Nicolas Sarkozy）对其利比亚竞选资金案定罪的上诉。法院称，他在一项「自己是唯一受益人」的计划中起了「决定性作用」，并指这项犯罪在第五共和国历史上「前所未有」。五年徒刑得到维持，但他打算再向最高法院上诉，因此在新裁决作出前不会再次入狱。报道写，他此前只服刑 20 天。上诉法院同时认定，因当时享有总统豁免，他在该项腐败指控上无罪。萨科齐与妻子卡拉·布吕尼（Carla Bruni-Sarkozy）另有与选举经费相关的案件定于明年开庭——那是另一案，不宜与本日裁决混为一谈。

**[Estonia's border shutdown with Russia poses dilemma for families](https://www.bbc.co.uk/news/articles/ck0531v1551yo)**（BBC，RSS 时间 Mon, 30 Nov 2026 22:03:24 GMT，合 2026-12-01 06:03:24 Asia/Shanghai）。爱沙尼亚以国家安全为由，关闭对俄罗斯的公路和步行口岸，为期至少六个月。内政部长伊戈尔·塔罗（Igor Taro）说，若俄罗斯结束对乌克兰的战争并停止对欧洲国家的「侵略」行动，边境才会重开。俄罗斯政府发言人玛丽亚·扎哈罗娃（Maria Zakharova）指责爱沙尼亚试图竖起新的铁幕，并称将采取「政治和外交措施」报复。报道写，直接触发因素是 11 月 14 日夜针对维姆西（Viimsi）国防企业 Threod Systems 的未遂纵火，已有八名拉脱维亚居民因涉嫌参与被拘留。BBC 在纳尔瓦（Narva）看到，友谊桥在关闭前出现更多单向出行；当局 11 月 15 日宣布计划、五天后政府批准，一些居民抱怨准备时间太短。这是边境政策报道，不是已经发生的大规模冲突。

**[Modi revives bill to dramatically redraw India's political map](https://www.bbc.co.uk/news/articles/c3y0xk5488v9o)**（BBC，RSS 时间 Mon, 30 Nov 2026 10:07:27 GMT，合 2026-11-30 18:07:27 Asia/Shanghai）。印度政府再次提交修订后的法案，拟把人民院议席增加约 50%，并加快为女性保留三分之一席位的安排。法律部长阿朱恩·拉姆·梅格瓦尔（Arjun Ram Meghwal）在为期三天的特别会议开幕当天提交法案，现场有反对党议员抗议。第一次尝试已在今年 4 月被否决。修订稿保证各邦和联邦属地议席都增加 50%，人民院可能从 543 席扩至约 815 席，邦立法院上限拟从 500 提至 650，从而使各邦在议会中的份额大约再保持 25 年不变；但邦内选区边界仍计划按现有人口普查数据（目前为 2011 年）重划。南部邦此前担心按更新人口分配席位会削弱自身影响力。反对党指责政府借重划选区谋利，政府予以否认。法案仍待议会表决，不是已经完成的选区改革。

**[New Israeli government is opportunity for reset, Unrwa chief tells BBC](https://www.bbc.co.uk/news/articles/cm2l5pxvw0xlo)**（BBC，RSS 时间 Mon, 30 Nov 2026 18:41:40 GMT，合 2026-12-01 02:41:40 Asia/Shanghai）。联合国近东救济工程处（UNRWA）代理主任专员克里斯蒂安·桑德斯（Christian Saunders）对 BBC 的杰里米·鲍恩（Jeremy Bowen）表示，希望新一届以色列政府能成为关系「重置」的机会：「我并不需要以色列公开拥抱近东救济工程处。我只需要以色列给我们空间，让我们履行职责。」他谈到以色列目前对工程处在以色列和东耶路撒冷活动的限制，以及这对加沙援助的影响。稿件写，以色列指责工程处卷入 2023 年 10 月 7 日的袭击，工程处强烈否认；联合国调查曾在部分个案中发现可能涉及的证据并终止合同，其他个案则认为证据不足。桑德斯称工程处对员工审查「零容忍」，并指以色列在开展有组织的虚假信息活动——这是他的指控，不是已裁决的事实。报道还写，以色列周日批准了一项允许国际稳定部队进入加沙的试点，桑德斯认为「若做得正确」可能有帮助。工程处称还需要约 8000 万美元才能支撑到 2026 年底；英国周一宣布再提供 500 万英镑。组阁方面，稿件写加迪·艾森科特（Gadi Eisenkot）仍在与其他党领袖谈判，竞选期间他对加沙的立场与内塔尼亚胡大体相近。联合政府并未谈成。纽约时报 RSS **[Held Back on Gaza Deal, Trump Convenes Board of Peace](https://www.nytimes.com/2026/11/30/world/middleeast/gaza-board-of-peace-trump.html)** 提到特朗普召集「和平委员会」、并因停火方案推迟而对内塔尼亚胡施压，正文页返回 403，只按标题与摘要记下这一动向。

**续报：洛杉矶地震余震。** 昨报已写周末洛杉矶附近 5.0 级地震。BBC **[More than 100 aftershocks so far recorded after Los Angeles earthquake](https://www.bbc.co.uk/news/articles/cwp835zjx5d8o)**（RSS 时间 Mon, 30 Nov 2026 10:37:42 GMT，合 2026-11-30 18:37:42 Asia/Shanghai）写，主震后已记录到 100 多次余震，其中数次超过 4 级。加州理工学院地震实验室的艾伦·胡斯克（Allen Husker）说，余震料将继续，但会逐渐减少；另一位地震学家露西·琼斯（Lucy Jones）对《洛杉矶时报》表示，活跃程度「略高于平均」，但仍在正常范围内，冲击可能再持续一两周。主震约在周六当地时间 09:30（17:30 GMT）发生于曼哈顿海滩附近海域，洛杉矶国际机场玻璃被震碎，部分廊桥关闭，埃尔塞贡多和托伦斯的炼厂安全系统被触发。

纽约时报 RSS 另有 **[In Another Blow to Europe’s Left, Sweden Forms a Center-Right Government](https://www.nytimes.com/2026/11/30/world/europe/sweden-election-ulf-kristersson.html)**（Mon, 30 Nov 2026 19:29:42 +0000，合 2026-12-01 03:29:42 Asia/Shanghai），摘要写中左翼联盟在 9 月大选中得票更多，但因内部分歧未能执政。正文页返回 403，本期只记下这一组阁结果的标题与摘要，不补充未读到的协议细节。

## 4. Hacker News 近期文章

首页由 Algolia [front_page 接口](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30) 于 2026-12-01 07:32:40 Asia/Shanghai（UTC+8）抓取，共 30 条。以下先写讨论最多或分数最高、并已打开原文的条目；其余列入短列表。一条 Reddit 原文抓取失败，两篇正文返回 403 或 520，已在相应条目说明。

**[Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver)**（[HN 讨论](https://news.ycombinator.com/item?id=50698903)，761 分，381 条评论，2026-11-30 20:24:47 Asia/Shanghai）。仓库属于 QuixiAI，页面标题和 HN 条目都把它写成面向英伟达 GPU 的清洁室、开源 Rust 内核驱动。采集时 GitHub 页面显示约 1.6k star、139 fork、13 个 issue。仓库简介栏本身是空的，本期只按页面上能核对的项目定位来写，不把尚未读到的技术文档里的性能或兼容性数字写进来。

**[Cryptanalytic result from Anthropic: paper title leaked](https://twitter.com/justalexoki/status/2127397764250456277)**（[HN 讨论](https://news.ycombinator.com/item?id=50701252)，480 分，663 条评论，2026-11-30 23:41:36 Asia/Shanghai）。这条讨论的起点是 X 用户 @justalexoki 贴出的论文标题：*Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings*。同一帖下，密码学者 Nadim Kobeissi（@kaepora）写道，自己拿到了 Anthropic 计划于本周公布的密码分析结果，「Yes, there is a result. Yes, it's very significant」，并说在官方发布前不会再透露更多。这些是社交平台上的说法，不是已经完成的同行评审结论。更应对照的是 Cryptography Incident Review Group 同日声明 **[Initial Assessment of Anthropic’s Findings on Lattice Cryptography](https://cirg.org/statements/1/?dedupe)**（[HN 讨论](https://news.ycombinator.com/item?id=50707834)，100 分，36 条评论）。声明写，Anthropic 于 11 月 16 日向该小组分享了一组关于格密码的数学结果；最突出的主张是一种针对某些模格问题（包括部分 Ring-LWE / Module-LWE 变体）的量子准多项式时间算法。CIRG 同时写：Anthropic 称，对主流格密码的经典攻击、以及对非结构格的量子攻击，没有发现改进；其他结果还增强了非结构格密码的理论基础。就 NIST 目前的结构化格标准 ML-KEM 和 ML-DSA 而言，声明认为该算法所需计算量仍远大于已有、本身已不具现实可行性的攻击，规模是「galactic」（星系尺度），且需要大规模量子计算，其意义主要是渐近意义上的——若把这些标准按某种方式放大，量子安全性的增长会比先前认为的更慢。声明还写，有理由预期该算法近期会被改进，但改进会不会危及现有参数，仍是未决问题。因此不宜把「论文标题泄露」写成「现有后量子标准已被攻破」。首页另有一篇指向 Anthropic formal-math 仓库相关 PDF 的条目，与此为同一组结果，不另展开。

**[We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)**（[HN 讨论](https://news.ycombinator.com/item?id=50699609)，319 分，598 条评论，2026-11-30 21:35:52 Asia/Shanghai）。Anthropic 首席执行官达里奥·阿莫代（Dario Amodei）的长文续篇，标注时间为 2026 年 11 月。他回顾自己从生物学进入人工智能的经过，并重申：风险大小取决于建造者和社会如何选择，而不是一枚固定概率的骰子。文章讨论立法原则、Anthropic 已采取的自愿措施，以及「如何建造」在有多个强大行动者的世界里为何关键。文中关于生物武器、网络攻击和失控的论述，是作者的风险判断与政策主张，不是已被证实的具体事件。

**[People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future/)**（[HN 讨论](https://news.ycombinator.com/item?id=50704063)，94 分，132 条评论，2026-12-01 02:49:06 Asia/Shanghai）。OpenAI 的官方文章提出，在继续建造更强人工智能的同时，必须保住个人能动性、自由和人类对自身未来的控制。文章从商业、国家和人类三个角度谈竞争与标准，并给出两条原则：应对超级智能相对于人的「聪明程度」设置可随安全把握而调整的限度；跨越新的能力门槛前，应证明已有足够保障。这是公司立场，宜与上面 Amodei 的文章对照着读，而不是把两篇都当成已经生效的国际规则。

**[Roc version 0.1.0, eight years in the making](https://rtfeldman.com/roc-0.1.0)**（[HN 讨论](https://news.ycombinator.com/item?id=50698834)，423 分，110 条评论，2026-11-30 20:15:41 Asia/Shanghai）。Richard Feldman 宣布，Roc 编程语言在八年后发布第一个带版本号的 0.1.0。他用「fast, friendly, functional」概括目标：希望编译更快，生成的程序速度接近 Rust，并强调工具与可靠性；同时写明 0.1 还不是 1.0，并非所有目标都已达成。0.1.0 可编译为独立二进制（并带热重载）或 WebAssembly，结合 Hindley-Milner 类型推断、纯度推断和静态分派，并用「平台 / 应用」模型来避免传统 FFI 破坏语言保证。设计始于 2018 年，2025 年重写编译器，2026 年初完成。文中「比 Go 构建更快、运行接近 Rust」是作者为自己语言设定的目标表述。

**[I built an LLM where Gemini 4 wrote the initial weights as code](https://weights-as-code.pages.dev/)**（[HN 讨论](https://news.ycombinator.com/item?id=50699217)，462 分，149 条评论，2026-11-30 21:00:19 Asia/Shanghai）。独立研究者 Youngseong Kim 的项目页称，设计了一种语言模型架构，使另一个大模型能够把初始权重写成程序；页面写「An LLM writes the program that fills 97% of a language model」。这是作者对自己实验的说明，97% 这一比例和 Gemini 4 的角色都来自项目页，不是第三方复现报告。

**[Uncovering Hidden TCP Throttling in the Linux Kernel](https://www.cdn77.com/blog/debugging-nginx-linux-contribution)**（[HN 讨论](https://news.ycombinator.com/item?id=50699391)，290 分，33 条评论，2026-11-30 21:15:32 Asia/Shanghai）。CDN77 工程师写，有客户投诉某边缘节点下载变慢：部分连接的速度会骤降、持续数小时再自行恢复，且只出现在 HTTP 缓存未命中、由 nginx 去回源的路径上。排查后他们发现，Linux 为 TCP 准备的内存压力检查除了全局 TCP 内存，还会看 socket 所属 cgroup 是否处于内存压力；一旦回收效率在大约 2MB 的扫描窗口里偏低，就会在整个 memcg 上设置至少一秒的 socket pressure，从而收缩该 cgroup 内所有套接字的窗口。公式看的是回收效率，并不直接看机器还剩多少空闲内存。临时办法是把 nginx 进程放到根 cgroup。他们已向上游报告，并在维护者帮助下增加了可观察的 `sock_throttled` 计数；文末说完整修复还要再分享。

**[CrowdGPT – A Collaboratively Trained AI](https://www.crowdgpt.net/)**（[HN 讨论](https://news.ycombinator.com/item?id=50705136)，233 分，90 条评论，2026-12-01 03:48:01 Asia/Shanghai）。项目页自称要做「属于每个人的、不新建数据中心的开放人工智能」：用户在自有电脑上运行客户端，用空闲 GPU 训练一个共享模型。页面强调训练数据来自可公开检查的 HuggingFace 数据集，客户端是可审计的单一 Python 文件，并称不访问本地个人文件。这些都是出品方的自我说明，不是已核实的安全审计结论。

**[Behringer shuts down its German development center after 37 Years](https://synthanatomy.com/2026/11/behringer-shuts-down-its-german-development-center-after-37-years.html)**（[HN 讨论](https://news.ycombinator.com/item?id=50705876)，191 分，101 条评论，2026-12-01 04:35:08 Asia/Shanghai）。Synth Anatomy 援引德国媒体 Amazona.de 和员工说法称，Behringer 将关闭其在德国运作了 37 年的研发中心，WING 等产品曾在那里诞生。文章回顾该公司 1989 年由 Uli Behringer 在德国维利希创办，后来把生产迁往中国。这是媒体对关停决定的报道，不是公司向本期早报提供的官方全文。

**[A 5090 has more transistors than existed on the planet in 1972](https://piyh.github.io/transistor-history-vs-flagship-devices/)**（[HN 讨论](https://news.ycombinator.com/item?id=50703799)，291 分，134 条评论，2026-12-01 02:28:15 Asia/Shanghai）。原短链会跳转到 [Cumulative Transistors vs. Personal Devices](https://piyh.github.io/cumulative-transistors-vs-personal-devices/)。这是一份把单部设备晶体管数量与全球累计产量曲线做对照的交互说明，并写明全球产量没有普查，曲线只在少数已公布节点之间做对数线性插值，2014 和 2018 年估计约有 2 倍量级不确定度，交叉年份只是近似。HN 标题里关于 RTX 5090 与 1972 年全球累计产量的对比，是这条提交的概括，不宜当成精确历史统计。

**[No WiFi on British Airways today: SSL certificate expired](https://twitter.com/andrewjscott/status/2127358922671497266)**（[HN 讨论](https://news.ycombinator.com/item?id=50703573)，178 分，99 条评论，2026-12-01 02:13:02 Asia/Shanghai）。Andrew J Scott 在 X 上写，当天英国航空机上 Wi-Fi 不可用，原因是 SSL 证书已过期四天，并批评修复本应很快。英国航空官方账号回复称注意到当天 Wi-Fi 问题，会把反馈转给相关团队，但没有在这条回复里确认证书过期这一技术原因。故「证书过期」目前仍是发帖人的判断，公司只确认了服务故障。

Philip Emanuel Weidmann、开发过 Heretic 的消息出现在首页（[HN 讨论](https://news.ycombinator.com/item?id=50704546)，324 分，98 条评论），指向 Reddit 帖，但本期打开原文失败，不根据标题写成已核实的讣闻，只保留讨论链接。DoorDash 称把大模型搜索成本降低 98% 的博客（[HN](https://news.ycombinator.com/item?id=50703563)）和 Netflix GlowNet 技术博文正文分别返回 403；Daniel Lemire 的 *Writing a paper is no longer a signal* 返回 520，这几条只在短列表列出。

**其余首页条目（短列表）：**

- [AlexNot is a pure-symbolic ARC-AGI-1/2 solver](https://ncase.me/alexnot-paper/AlexNot2026.pdf)（[HN](https://news.ycombinator.com/item?id=50699057)，179 分，28 条评论）— 一篇主张用纯符号方法求解 ARC-AGI 的 PDF，本期未展开全文。
- [DoorDash reduced LLM search costs by 98% without losing accuracy](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/)（[HN](https://news.ycombinator.com/item?id=50703563)，166 分，149 条评论）— 正文页返回 403，标题中的 98% 是公司博文原题，未经本期核对。
- [iOS on iPod Nano](https://github.com/nfzerox/iOSOniPodNano)（[HN](https://news.ycombinator.com/item?id=50678290)，136 分，47 条评论）— 仓库自称做成「最轻的 iOS 设备」，重 31 克，是项目页说法。
- [US public sector cyberdefenders can find vulnerabilities with Mythos in GovCloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud)（[HN](https://news.ycombinator.com/item?id=50701430)，132 分，53 条评论）— Anthropic 11 月 30 日产品更新，称通过 AWS GovCloud（US）向通过验证的美国公共部门安全团队提供 Claude Mythos 5.2 等模型。
- [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)（[HN](https://news.ycombinator.com/item?id=50702171)，131 分，19 条评论）— 关于 agent harness 的图解长文。
- [Netflix Turns Low-Fidelity Media into Production-Grade HDR with GlowNet](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da)（[HN](https://news.ycombinator.com/item?id=50704184)，110 分，80 条评论）— 正文 403。
- [Writing a paper is no longer a signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/)（[HN](https://news.ycombinator.com/item?id=50706635)，102 分，99 条评论）— 源站返回 520。
- [How we got RCE in ARTEX](https://baldur.dk/blog/artex-go-hack-yourself/)（[HN](https://news.ycombinator.com/item?id=50702913)，74 分，10 条评论）— 一篇安全研究笔记。
- [FujiKit – Open-source Fujifilm X-series protocol spec, Swift SDK, and CLI](https://github.com/maam00/fujikit)（[HN](https://news.ycombinator.com/item?id=50703504)，66 分，16 条评论）。
- [Usb2shell: Root on Linux from a USB Plug-In](https://usb2shell.com/)（[HN](https://news.ycombinator.com/item?id=50706614)，65 分，17 条评论）。
- [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/)（[HN](https://news.ycombinator.com/item?id=50704595)，61 分，22 条评论）。

## 5. X 热门与科技圈

全球及美国趋势、以及 X 新闻摘要由公共 X 接口于 2026-12-01 07:33 前后读取。中国和北京的趋势接口本期返回的条目与全球榜高度重叠，参考价值有限。未核实的传言只标明在流传，不当成事实。

全球趋势里，节日和娱乐占了很大一块：[#gfvip](https://x.com/search?q=%23gfvip)、[Happy New Month](https://x.com/search?q=Happy%20New%20Month)、[Star Wars](https://x.com/search?q=Star%20Wars)（约 9.8 万帖）、日本的「あと1ヶ月」「映画の日」等。美国趋势则另有 [Cyber Monday](https://x.com/search?q=Cyber%20Monday)（约 6.6 万帖）、[South Sudan](https://x.com/search?q=South%20Sudan)（约 1.1 万帖）和 [Cursor](https://x.com/search?q=Cursor)（约 1.2 万帖）。南苏丹相关讨论在抽样帖文里，多是对美国对外援助和专栏作者报道的争论，夹杂少量「照片被篡改」的辟谣，并不是一条已核实的突发战事快讯。[#CapCutGPTPlugin](https://x.com/search?q=%23CapCutGPTPlugin) 同时出现在全球和美国趋势，更像推广标签，本期不当作技术新闻展开。

科技圈当天更值得看的，是一组关于 Anthropic 格密码结果的讨论，和首页 Hacker News 是同一件事。除了论文标题在 X 上先行流传，还有账号转述 CIRG 的判断：现有后量子标准未受现实威胁，但算法有可能继续改进。另一组 X 新闻摘要谈到模型榜单名次来回变动、Google Gemini 4 系列发布后的占用率，以及 Leopold Aschenbrenner 的基金在一个季度里大幅回撤等——这些是平台新闻摘要的说法，榜单数字和基金亏损幅度本期没有打开原始报表核对，只记下讨论在发生，不把摘要里的名次和金额当成已核实数据。

美国趋势里的 Cursor，抽样帖文中出现「Cursor 已更名为 Grok Build / 被收购」一类说法，不少互动很低，也有自动回复账号在转述。本期没有打开 Cursor 或 xAI 的官方公告去核对，因此只标明：这一更名或收购说法目前是在流传，不当成已经发生的事实。

另外，Lenny's Podcast 前一天上线的 Simon Willison 访谈，也在 X 上被摘要成「AI 代理已写 98% 的代码，工程反而更难」。该期节目昨天的早报已经写过，本期不重复展开；这句百分比是播客讨论里的概括，不是对全行业的统计。

## 6. 微博热搜

接口 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch) 于 2026-12-01 07:32:40 Asia/Shanghai（UTC+8）返回成功。置顶政务为 [#形成全社会尊法学法守法用法良好氛围#](https://s.weibo.com/weibo?q=%23%E5%BD%A2%E6%88%90%E5%85%A8%E7%A4%BE%E4%BC%9A%E5%B0%8A%E6%B3%95%E5%AD%A6%E6%B3%95%E5%AE%88%E6%B3%95%E7%94%A8%E6%B3%95%E8%89%AF%E5%A5%BD%E6%B0%9B%E5%9B%B4%23)。实时榜第 4 位「张予曦太适合代言至本清润了吧」带「官宣」标记，按广告处理，不写入正文。

**[#对部分腿式机器人相关物项实施出口管制#](https://s.weibo.com/weibo?q=%23%E5%AF%B9%E9%83%A8%E5%88%86%E8%85%BF%E5%BC%8F%E6%9C%BA%E5%99%A8%E4%BA%BA%E7%9B%B8%E5%85%B3%E7%89%A9%E9%A1%B9%E5%AE%9E%E6%96%BD%E5%87%BA%E5%8F%A3%E7%AE%A1%E5%88%B6%23) / [#腿式机器人出口管制#](https://s.weibo.com/weibo?q=%23%E8%85%BF%E5%BC%8F%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%87%BA%E5%8F%A3%E7%AE%A1%E5%88%B6%23)。** 榜上同时出现简写和完整表述。新华社转发的 [商务部、海关总署公告 2026 年第 63 号](https://www.xinhuanet.com/fortune/20261130/f60cc97f4bca4de198c1aa3b063125aa/c.html) 写，为维护国家安全和利益，经国务院批准，对部分腿式机器人、专门用于受控腿式机器人的一体化关节，以及专门用于各类腿式机器人的特定软件与技术实施出口管制，公告自 2026 年 12 月 29 日起实施，并同步更新两用物项出口管制清单。公告对足式、轮足机器人分别列出重量、工作温度、通信、速度、续航、跳跃和攀越等阈值，并说明不能拼接成受控物项的单足或双足机器人不在 2B905.a 项范围内。商务部新闻发言人 [答记者问](https://www.mofcom.gov.cn/xwfb/xwfyrth/art/2026/art_48e7624f8ab54dc9ab1128c998313fee.html)（2026-11-30 20:06）称，相关物项可用于侦察、排爆等军事领域，军民两用属性明显，依法实施管制符合国际通行做法；对已建立出口管制对话机制的国家和地区，中方已事先通报；对符合规定的许可申请将予以批准。这是正式公告，不是微博上的揣测。

**[#非遗大会首次在中国举办#](https://s.weibo.com/weibo?q=%23%E9%9D%9E%E9%81%97%E5%A4%A7%E4%BC%9A%E9%A6%96%E6%AC%A1%E5%9C%A8%E4%B8%AD%E5%9B%BD%E4%B8%BE%E5%8A%9E%23)。** 自然热搜靠前。本期未单独打开大会官方议程页，只记下话题本身，不补充未核对的场次或名单。

**[#12名师范生入职三月等来一句不能聘#](https://s.weibo.com/weibo?q=%2312%E5%90%8D%E5%B8%88%E8%8C%83%E7%94%9F%E5%85%A5%E8%81%8C%E4%B8%89%E6%9C%88%E7%AD%89%E6%9D%A5%E4%B8%80%E5%8F%A5%E4%B8%8D%E8%83%BD%E8%81%98%23)。** 社会类话题。标题本身已是一种指控性概括，本期没有打开当事学校或教育部门的说明，只记录热度，不写成已经查清的劳动争议结论。

**[#伊朗遭遇历史性货币贬值#](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E9%81%AD%E9%81%87%E5%8E%86%E5%8F%B2%E6%80%A7%E8%B4%A7%E5%B8%81%E8%B4%AC%E5%80%BC%23)、[#LV计划更换中国区CEO#](https://s.weibo.com/weibo?q=%23LV%E8%AE%A1%E5%88%92%E6%9B%B4%E6%8D%A2%E4%B8%AD%E5%9B%BD%E5%8C%BACEO%23)、[#日本56岁男子碰到路人肩膀被打死#](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC56%E5%B2%81%E7%94%B7%E5%AD%90%E7%A2%B0%E5%88%B0%E8%B7%AF%E4%BA%BA%E8%82%A9%E8%86%80%E8%A2%AB%E6%89%93%E6%AD%BB%23)。** 这些是国际或商业类话题，但本期没有打开可核对的原报或官方说明，不在早报里补写具体汇率、人事或案情数字。

**速览（偏娱乐、体育或明星）：** [#于东来与女子酒吧热舞引争议#](https://s.weibo.com/weibo?q=%23%E4%BA%8E%E4%B8%9C%E6%9D%A5%E4%B8%8E%E5%A5%B3%E5%AD%90%E9%85%92%E5%90%A7%E7%83%AD%E8%88%9E%E5%BC%95%E4%BA%89%E8%AE%AE%23)、[#白小纯去新疆做公益了#](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8E%BB%E6%96%B0%E7%96%86%E5%81%9A%E5%85%AC%E7%9B%8A%E4%BA%86%23)、[#十二月#](https://s.weibo.com/weibo?q=%23%E5%8D%81%E4%BA%8C%E6%9C%88%23)、导演与成毅剧集讨论、[#丁俊晖6比5逆转卡特晋级16强#](https://s.weibo.com/weibo?q=%23%E4%B8%81%E4%BF%8A%E6%99%966%E6%AF%945%E9%80%86%E8%BD%AC%E5%8D%A1%E7%89%B9%E6%99%8B%E7%BA%A716%E5%BC%BA%23)、黄渤接戏讨论、[#时代峰峻直到27年底都是整改期#](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E7%9B%B4%E5%88%B027%E5%B9%B4%E5%BA%95%E9%83%BD%E6%98%AF%E6%95%B4%E6%94%B9%E6%9C%9F%23)、[#王力宏在小作文风波后3年复出#](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%8A%9B%E5%AE%8F%E5%9C%A8%E5%B0%8F%E4%BD%9C%E6%96%87%E9%A3%8E%E6%B3%A2%E5%90%8E3%E5%B9%B4%E5%A4%8D%E5%87%BA%23)、国乒相关话题，以及许飞、厉娜等娱乐讨论。另有「医院回应孩子没生殖器产检无异常」及其母亲发声，属敏感医疗个案，热度很高，但不宜在早报里展开未经核实的诊疗细节。

## 7. 油管科技访谈

频道视频页于 07:32 前后抓取，符合近约 7–10 天、时长约 15 分钟以上、且尚未写入查重档案的访谈并不多。Y Combinator 另有一条 13 分 30 秒的产品演示，低于约 15 分钟的门槛，不写入正文。All-In 近几天的长视频是扑克直播，不是科技访谈。以下三期质量较高，发布时间均换算为 Asia/Shanghai（UTC+8）。节目简介中的业务数字，均标明为出品方说法。

**[How To Build The Future: Supabase](https://www.youtube.com/watch?v=B73FE9Pypt0)**（Y Combinator，54:01，发布 2026-11-30T07:00:16-08:00，合 2026-11-30 23:00:16 Asia/Shanghai）。YC 的 Jared Friedman、Harj Taggar 对话 Supabase 联合创始人 Paul Copplestone 与 Ant Wilson。官方简介称，Supabase 是围绕 Postgres 的后端即服务，并写「today they oversee more than 50 million databases and deploy over a million new ones every week — 70% of which are created by AI agents」——这些是节目简介中的出品方说法。章节还谈到意外登上 Hacker News 首页的发布、远程协作、2022 年行业低谷，以及嵌入、vibe coding 和「代理直接来建库」这几波人工智能如何改变产品形态。

**[OpenAI, Anthropic, and the Race to Build a Lasting Advantage](https://www.youtube.com/watch?v=F-mPAkW9QoE)**（a16z，49:50，发布 2026-11-30T07:30:00-08:00，合 2026-11-30 23:30:00 Asia/Shanghai）。Martin Casado 对话经济学家 Andrey Fradkin，讨论网络效应、护城河和可防御性这些创业词汇，与经济学里的竞争概念能对上多少。简介写，他们会谈到何时网络效应是真的、为何反馈回路不一定构成护城河，以及在增长极快或全新的市场里，过早纠结防御性可能让投资人错过好公司。章节目录里有「Is anything defensible in AI model companies?」一节。这是概念对谈，不是对某一家模型公司财报的复盘；标题里的 OpenAI 与 Anthropic，是讨论的参照，而不是本期节目在宣布新的交易。

**[Your Brain Is Not RAM: Your Personality Is In the Wetware — Viren Jain, Google Research](https://www.youtube.com/watch?v=wxGF8K5Yk-0)**（Latent Space，1:21:15，发布 2026-11-30T12:42:14-08:00，合 2026-12-01 04:42:14 Asia/Shanghai）。RJ Honicky 与 Brandon Anderson 访问 Google Research 科学家 Viren Jain，谈果蝇全脑连接组：从约 8 纳米一层的切片，到可检索的线路图，为什么重建需要机器学习和人工校对，以及线路图能如何帮助理解突触和神经递质。简介特别澄清，一份走红的果蝇脑图并不等于已经完成「大脑上传」；若要把线路图变成可预测行为的模拟，还需要更多工作。节目也谈到斑马鱼活动记录对连接组限度的提示，以及小鼠脑图在药物作用研究上的可能用途。依据是官方简介和章节，不是对实验室数据的独立核验。

## 8. 本月阅读与今日书摘

今天是星期二，也是 12 月的第一个工作日。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

12 月的第一份早报，是在开盘前写成的：黄金较上一期回落，A 股和人民币中间价用的还是昨天那一组官方数字。国际新闻里，西班牙右翼开始谈组阁、桑切斯辞去社会党领袖，杜特尔特在海牙当庭否认全部罪名，金正恩则在这个早晨踏上访华专列。这些都是正在展开、而不是已经收束的事件。技术圈被同一组格密码结果牵动：论文标题先在社交平台上传开，CIRG 的评估则把话说明白——渐近意义上值得重视，但还远谈不上现有后量子标准已被攻破。国内政策面上，腿式机器人相关物项的出口管制有了正式公告，12 月 29 日起实施。油管里，Supabase 那期访谈把「代理开始直接建库」写成最近的产品现实；更值得记住的，或许是 Latent Space 里那句提醒：一张走红的大脑线路图，并不等于意识已经被上传。阅读方面，11 月的《人月神话》已经读完，12 月的《人件》分期还没有进仓库，今天先把书单记下。
