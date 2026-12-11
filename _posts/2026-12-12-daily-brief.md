---
layout: post
title: "早报 · 2026-12-12"
date: 2026-12-12 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-12 07:34:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/12/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 12 日（星期六）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:29 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表与原文页约在 07:29–07:31；油管频道页与播客播放列表约在 07:29–07:33，节目页随后再取发布时间、时长和官方简介；X 热榜与平台新闻摘要约在 07:31。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这三家本期不列入。《纽约时报》World 正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。BBC 中文 RSS 条目链接为繁体路径，本期改用对应的繁体正文页。今天是星期六，A 股休市：上证指数与深证成指采用 12 月 11 日（星期五）收盘价；人民币中间价采用 12 月 11 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期六，A 股休市，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,731.42 美元/盎司 | 较上一期早报（2026-12-11 07:33:53 Asia/Shanghai (UTC+8)）+54.31（+1.48%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3731.419922，报价单位为美元/盎司；接口 updatedAt 为 2026-12-11T23:28:55Z（合 2026-12-12 07:28:55 Asia/Shanghai）。上一期早报入库的同源读数为 3,677.11。 | 采集 2026-12-12 07:29 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7088 | 较上一发布日（2026-12-10）的 6.7053 上调 0.0035 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。本条为 12 月 11 日（星期五）已公布的中间价；同批返回的上一发布日为 12 月 10 日的 6.7053。接口时间戳 tstext 为 2026-12-12 07:29:07。 | 采集 2026-12-12 07:29:07 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.688236 | 较上一期早报（2026-12-10 08:02:32 Asia/Shanghai (UTC+8)）+0.002686（+0.040%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Fri, 11 Dec 2026 00:02:31 +0000（合 2026-12-11 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Sat, 12 Dec 2026 00:35:41 +0000（合 2026-12-12 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 11 日这次日更。上一期早报入库的市场化参考汇率为 6.68555，其接口更新时间为 2026-12-10 08:02:32 Asia/Shanghai。 | 采集 2026-12-12 07:29 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,629.10 | 较昨收 3,652.71 −23.61（−0.65%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 11 日（星期五）收盘价，开盘 3,616.70，最高 3,634.02，最低 3,604.43，行情时间戳 20261211161427。今天是星期六，A 股休市，本期采用该日收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,629.0979、−23.6099、−0.65%，价格一致。东方财富本期返回 502，未能交叉核对。 | 采集 2026-12-12 07:29 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,684.36 | 较昨收 10,795.10 −110.74（−1.03%） | 同一组腾讯财经接口，12 月 11 日收盘价，开盘 10,571.95，最高 10,741.99，最低 10,530.46，行情时间戳 20261211161412。新浪财经交叉核对为 10,684.36、−110.742、−1.03%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报回升约 1.5%，收回了上一期约 4% 回落的一部分，但仍低于 12 月 10 日早报入库的 3,830.48。12 月 11 日官方中间价较上一发布日上调 0.0035，人民币对美元中间价小幅走弱，方向与上一期的下调相反；市场化参考汇率较上一期早报高 0.002686，同样是人民币略弱。A 股是 12 月 11 日那一组已公布的官方收盘：上证下跌约 0.65%，深成指下跌约 1.03%，与上一期所记的 12 月 10 日双双上涨方向相反。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期返回成功。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/12 07:15）：气温 −2.9℃，体感 −6.0℃，东北风、风力「微风」、风速 1.3 米/秒，湿度 67%，气压 1033.0 百帕，降水量 0.0。采集时间为 2026-12-12 07:29 Asia/Shanghai（UTC+8）。预警列表为空。

**今日（12 月 12 日，星期六）预报：** 白天多云，最高 0℃，北风微风；夜间多云，最低 −7℃，北风微风。

**未来 2–3 天展望：**

- 12 月 13 日：白天多云，最高 0℃，东北风微风；夜间晴，最低 −10℃，东北风微风。
- 12 月 14 日：白天晴，最高 −1℃，北风微风；夜间晴，最低 −10℃，北风微风。
- 12 月 15 日：白天多云，最高 0℃，北风微风；夜间阴，最低 −8℃，西北风微风。

公开页与接口均标明站点为「北京」。早晨实况比昨日同一时段的 −6.1℃ 回暖，今日白天预报为多云。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区本期新稿是海淀动态列表 12 月 11 日的两条区领导调研稿，部门动态、街镇动态列表最新仍停在 12 月 9 日且此前已写。昌平区本期新稿主要来自 APP 新闻栏 12 月 11 日的街镇稿和昌平快讯 12 月 10 日的两条稿件。

#### 海淀区

**[区领导围绕“落实区第十四次党代会精神，以高质量党建引领高质量发展”调研组织系统工作](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261211_4839560.shtml)**（海淀时报，页面日期 2026-12-11 09:07）稿件写，12 月 10 日区委书记王少峰到学院路街道石油共生大院调研组织系统工作，并召开区委专题会。区领导察看了大院的文化交流、生活便民、亲子互动等场景，王少峰称石油共生大院形成了可复制、可推广的基层治理样板，并提出围绕发挥党建引领作用、涵养干部队伍特质、党的组织和党的工作全覆盖、基层党建、人才高地、教育科技人才一体发展、干部监督管理等七方面深入思考。会议还要求促进党建与网格化治理深度融合、推动接诉即办向未诉先办延伸，并提出建设国际人才公园。

**[区领导围绕“落实区第十四次党代会精神，以高质量党建引领高质量发展”调研统战系统工作](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261211_4839559.shtml)**（海淀时报，页面日期 2026-12-11 09:06）同一天，王少峰到海淀统一战线企业家会客厅调研统战系统工作，并主持召开区委专题会，实地了解交流阵地建设与日常运行，听取区工商联搭建「政企月月谈」常态化沟通平台的介绍。会议要求加强同民主党派和无党派人士的团结合作，深耕海淀校友工作，靠前做好企业「出海」服务，深化法商融合，并完善民主党派「干成一件事」工作机制。两篇调研稿与此前已写的宣传思想文化系统、民生调研属于同一轮系列调研，但对象分别是组织系统和统战系统，作为新条目写入。

#### 昌平区

**[北七家镇全力做好降雪天气民生保障工作](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121115494068016/index.html)**（北京昌平 APP，2026-12-11 16:04）稿件写，12 月 10 日北七家镇迎来降雪，镇里启动应急响应。环卫方面按「机械为主、人工为辅」对定泗路辅路、天权路等道路及公交沿线、坡道开展循环除雪，累计出动环卫作业人员 85 余人次、各类作业车辆 20 台次；区公共文明引导员北七家中队在早高峰清扫公交站台积雪、提醒候车市民防滑；全镇 50 个村居的工作人员和志愿者清理小区主干道、背街胡同和单元楼出入口。12 月 9 日早报写过北七家镇此前一轮寒潮风雪中的保障，本条对应的是 12 月 10 日这次降雪。

**[史各庄街道北京超极合生汇商圈合立方青年夜校系列课程首期开课](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121115484294554/index.html)**（北京昌平 APP，2026-12-11 16:04）合立方青年夜校「彩铅画」系列课程第一期在史各庄街道北京超极合生汇商圈党群服务中心（合立方）开课，辖区 20 余名居民和商圈企业职工参加。系列课程共 4 期，围绕水果、植物、风景、动物四个主题，首期以苹果为范例，讲解彩铅选择、起稿、铺色、叠色和刻画。

**[史各庄街道定福皇庄村“乡贤汇”老年骨干赋能小组探索基层治理新路径](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121115491895899/index.html)**（北京昌平 APP，2026-12-11）定福皇庄村回迁上楼后，楼道堆物、物业纠纷、邻里噪音等矛盾显现。依托史各庄街道「社工暖心服务」项目，村里招募原村民队长及有威望的老年骨干 20 人，开设 6 节课程，围绕民情收集上报、政策通俗转译、邻里矛盾柔性劝导、服务边界与风险防控展开，高校大学生志愿者全程参与；小组收尾时组员商议成立志愿服务队。

**[史各庄街道领秀慧谷北区社区开展中外青年非遗文化交流活动](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121114363610491/index.html)**（北京昌平 APP，2026-12-11 14:52）由昌平团区委主办的「瞰未来 昌平探城记」系列活动走进史各庄街道领秀慧谷北区社区，「微笑北京」领秀慧谷北区社区国际志愿服务站点迎来中央财经大学 30 余名外籍师生，开展以非遗绒花手作为主题的交流活动，体验作品是「柿柿如意」主题绒花盆栽。

**[城南街道秋实家园社区新就业群体友好社区建设正式启动](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121008484777488/index.html)**（北京昌平 APP，2026-12-10 14:19）12 月 9 日，城南街道秋实家园社区启动新就业群体友好社区建设。在昌平区委社会工作部支持下，社区对「养老驿站老年食堂」空间升级改造为「暖心驿站」，错峰共用，在保留配餐功能的基础上面向快递员、外卖骑手开放，配套冰箱、微波炉、饮水机、充电器、打气筒、雨伞和读书角，并为新就业群体开通刷脸门禁。

**[社保政策进国企 业务培训到一线](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121016523921521/index.html)**（北京昌平 APP，2026-12-10 16:52）12 月 10 日，昌平区社保中心组织业务骨干走进昌平区供销合作联合社，为供销社系统近 40 名领导干部开展专场培训。前期问卷汇总了近 20 条经办难题，课程分为待遇支付业务、「工伤一件事」集成办理、养老保险政策解读三个模块。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。《纽约时报》只根据 World RSS 的标题与摘要改写。昨日已写过的艾森科特就任、加拿大对外情报机构、黄仁勋作证、冯德莱恩不寻求第三任期等，不再重写；以色列政局只写就任之后的新进展。

**[Zelensky condemns 'insane' Russian strike on bus as attacks kill 29 in Ukraine](https://www.bbc.co.uk/news/articles/cm782y0v445do)**（BBC，发布 2026-12-11 19:28 Asia/Shanghai，修订 2026-12-12 06:21 Asia/Shanghai）乌克兰官员称，星期五俄方在乌克兰各地的袭击共造成 29 人死亡，包括对两辆巴士的袭击和基辅一起汽车炸弹袭击。扎波罗热市一辆客运巴士遭袭，当地官员称 20 人死亡、11 人受伤，泽连斯基称之为「absolutely insane, savage」；同一城市星期三已有一辆小巴遭袭、5 人死亡。基辅的汽车炸弹造成包括三名高级军官在内的四人死亡，BBC 称这是多年来乌克兰境内涉及高级军官的最致命事件；俄罗斯军方没有公开评论。《纽约时报》RSS 称这是基辅首次发生汽车炸弹袭击：[Car Bomb Attack, a First in Kyiv, Unnerves Ukraine’s Capital](https://www.nytimes.com/2026/12/11/world/europe/car-bomb-kyiv-ukraine-war.html)。

**[Ukraine and Russia signal support for Trump-backed Christmas and New Year ceasefires](https://www.bbc.co.uk/news/articles/c6y80m73jd1go)**（BBC，发布 2026-12-12 05:30 Asia/Shanghai，修订 2026-12-12 06:08 Asia/Shanghai）乌俄两国领导人分别与特朗普通话后，都对圣诞和新年期间的停火提议表示支持。特朗普称普京同意从 12 月 31 日至 1 月 2 日、再从 1 月 6 日至 1 月 8 日停火；克里姆林宫则说是普京提出了这两个停火时段。泽连斯基说乌克兰支持美方提出的停火，并提到讨论中的日期还有 12 月 24 日至 26 日，但他没有确认已经达成协议，只说期待各方团队尽快敲定细节。特朗普还与双方讨论了换俘，称将有 3,404 名囚犯回家，双方各 1,702 人；泽连斯基称这是「the largest exchange in this war」。《纽约时报》RSS 同日有 [Trump and Putin Announce Holiday Cease-Fire in Ukraine War](https://www.nytimes.com/2026/12/11/world/europe/trump-putin-russian-journalist-ceasefire.html)。

**[Harry, Meghan and ex-PMs' passports appear to have been exposed in breach](https://www.bbc.co.uk/news/articles/c3n0lvylpgevo)**（BBC，发布 2026-12-11 11:02 Asia/Shanghai，修订 2026-12-12 04:56 Asia/Shanghai）美国安全研究员 Eaton Zveare 告诉 BBC，他利用六个国家移民系统的漏洞访问了数百万人的资料，并称这些漏洞现已修复。他在网上发布了疑似哈里王子、梅根以及英国前首相布莱尔、约翰逊等人经遮盖处理的护照照片，还提到法国总统马克龙和 OpenAI 创始人奥尔特曼的签证申请。他说通过尼日利亚系统可访问 83 万本国际护照和 40 多万份签证申请。BBC 表示没有独立核实这些材料；英国首相安迪·伯纳姆称此事「implications for British security」，内政部正在审查。BBC 中文同日有[哈里、梅根、马克龙全遭殃 道德黑客曝光护照资料外泄事件](https://www.bbc.com/zhongwen/articles/c5gm3d0gx9kko/trad)。

**续报：以色列新政府。** [Trump congratulates new Israeli PM Eisenkot, as Netanyahu vows to fight on](https://www.bbc.co.uk/news/articles/cvj6lg1nk2p2o)（BBC，修订 2026-12-11 19:40 Asia/Shanghai）特朗普祝贺艾森科特出任以色列总理，并邀请他访问白宫，但尚未确定日期。艾森科特就职数小时后主持首次内阁会议。报道还写，艾森科特就任后以色列首次对加沙发动空袭，星期五在加沙各地的袭击造成三名巴勒斯坦人死亡。《纽约时报》RSS 称，以色列国防部长表示将恢复军方对约旦河西岸极端定居者实施行政拘留的权力：[Israel’s New Government Vows to Reinstate Key Tool to Curb Settler Violence](https://www.nytimes.com/2026/12/11/world/middleeast/israel-eisenkot-cabinet-meeting-netanyahu.html)。昨日早报写的是信任投票结果，本条是就职后的表态与行动。

**[Eritreans flee to the mountains as military call-up intensifies](https://www.bbc.co.uk/news/articles/cm894225d17zo)**（BBC，发布 2026-12-11 16:02 Asia/Shanghai，修订 2026-12-12 02:56 Asia/Shanghai）BBC 报道，厄立特里亚当局加大征召力度，许多人躲进山区逃避征兵。受访者匿名表示，年轻人被从家中和市场强行带走，一名年近 70 岁的父亲也被带往前线。报道把这一轮动员与厄立特里亚近期支持埃塞俄比亚提格雷地区反政府武装联系起来，分析人士认为这与对邻国夺取红海港口的担忧有关。

**[Cyclone lashes Maldives after triggering floods in Sri Lanka](https://www.bbc.co.uk/news/articles/cw8082m5ydx7o)**（BBC，发布 2026-12-11 12:17 Asia/Shanghai，修订 2026-12-12 01:03 Asia/Shanghai）气旋 Kaani 星期五在马尔代夫首都马累以南登陆，马尔代夫宣布国家灾难状态。国家气象机构称最大持续风速为每小时 65 至 75 英里（105 至 121 公里），阵风每小时 80 英里；约 4,000 人被转移到临时避难所，旅游部门要求暂停潜水、浮潜等水上活动。几天前，Kaani 已在斯里兰卡引发洪水和山体滑坡。

**[India-Bangladesh water treaty set to expire with no deal in sight](https://www.bbc.co.uk/news/articles/cm62p1xjx365o)**（BBC，发布 2026-12-11 08:42 Asia/Shanghai）1996 年签署的《恒河水条约》规定 1 月至 5 月两国之间的河水分配，将于 12 月 12 日到期。BBC 写，孟加拉国指责上游的印度拖延续签或替换条约的对话；孟加拉国水资源国务部长告诉 BBC，印度过去没有回应他们的信件和对话请求。报道还提到，印度收留了被孟加拉国特别法庭缺席判处死刑的前总理谢赫·哈西娜，两国关系紧张。

**[「在街上不要說中文」：東京推人落軌案後，在日華人夾在悲傷與敵意之間](https://www.bbc.com/zhongwen/articles/cvy0e62kd857o/trad)**（BBC 中文，发布 2026-12-11 17:01 Asia/Shanghai）BBC 中文报道，11 月 30 日傍晚，一名中国籍留学生在东京马喰町站将一名 19 岁日本女大学生推落铁轨致死，嫌疑人被当场逮捕，12 月 2 日因涉嫌杀人罪被移送检方。报道写，前往悼念的人群中有中国留学生和在日华人，但他们也成为网络谩骂的目标，有人甚至不敢在外说中文；有学者指出，以网络言论评估中日关系须格外谨慎。

**续报：梁杰财案。** [特朗普稱曾就梁傑財案致電習近平 市長曼達尼就回應遲緩致歉](https://www.bbc.com/zhongwen/articles/cmz7458q9z0qo/trad)（BBC 中文，发布 2026-12-11 14:30 Asia/Shanghai，修订 2026-12-11 21:53 Asia/Shanghai）特朗普称，他就中国移民厨师梁杰财在纽约地铁遇袭身亡一事与习近平通了电话，并协助梁杰财家人赴美参加葬礼；BBC 中文写，他没有说明通话时间，白宫与中国政府也未就此发布新闻稿。据与会人士，纽约市长曼达尼在与亚裔社区领袖的闭门会面中，就事件后回应过慢致歉。前几期已多次写过此案，本条是新的表态。

**[中共中央經濟工作會議定調2027：就業躍升為最大關切，二十一大前把「擾動降到最低」](https://www.bbc.com/zhongwen/articles/ckdd1lq9953ro/trad)**（BBC 中文，发布 2026-12-11 15:30 Asia/Shanghai，修订 2026-12-11 19:19 Asia/Shanghai）BBC 中文对比会议通稿指出，今年会后通稿中「就业」出现 12 次；宏观政策措辞由去年的「实施更加积极有为的宏观政策」删去「更加」，财政政策在「更加积极」后加上「有效」，货币政策延续「适度宽松」，「加大逆周期和跨周期调节力度」的提法没有再出现。昨日早报在微博部分写过这次会议的扩内需、生育和养老金内容，本条补充的是通稿措辞对比。

**[What to know about the new US ban on popular hemp products](https://www.bbc.co.uk/news/articles/cm0qjyljzvx3o)**（BBC，发布 2026-12-11 08:50 Asia/Shanghai，修订 2026-12-12 00:54 Asia/Shanghai）美国对大麻来源的工业大麻产品的禁令星期五生效，大多数商店出售的软糖、饮料和电子烟将受影响。BBC 写，国会批准的禁令将大幅降低全美合法销售的四氢大麻酚（THC）含量上限，冲击一个价值数十亿美元的行业；2018 年农业法案曾把工业大麻从管制物质清单中移除。

《纽约时报》RSS 另有两条，正文页本期返回 403，只按摘要记录：[Canada Pays Carmaker to Mothball Plant and Keep Workers Until Trump Leaves](https://www.nytimes.com/2026/12/11/world/canada/autos-trade-tariffs-stellantis.html)，摘要称加拿大联邦和安大略省政府将向 Stellantis 提供数亿美元，让一座工厂及其工人在未来三年处于停产但保留状态；[Trump Administration Escalates Pressure on Cuba’s Leadership to Take Exile](https://www.nytimes.com/2026/12/11/us/politics/trump-cuba-leaders-exile.html)，摘要称这一计划似乎遇到阻碍，古巴领导人怀疑美国会落实入侵威胁。

## 4. Hacker News 近期文章

抓取 Algolia 接口 https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30 ，采集约在 2026-12-12 07:29 Asia/Shanghai（UTC+8）。首页 30 条中，Ask HN: Technical books for learning AI? 与 Tell HN: I Did Sales at Cursor, MongoDB, Rubrik – AMA 已在查重档案中，本期不再列出。链接检查中，eaton-works.com 与 adafruit 返回 403，路透原文返回 401，都不是 404，仍予列出。以下先写最热或讨论较多、并已打开原文的条目；其余首页条目用短列表列出。

**[Dario Amodei wants to destroy open LLMs through the TRACE Act?](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants)**（[HN](https://news.ycombinator.com/item?id=50852005)，1740 分，857 评，2026-12-11 20:28 Asia/Shanghai）作者 Artem 在 Substack 上梳理 TRACE Act 的提案背景。文章写，12 月 9 日民主党众议员 Josh Gottheimer 与共和党众议员 John Moolenaar 宣布 TRACE Act，新闻稿把它说成针对利用 AI 的中国黑客，并点名 Hugging Face 和 GitHub 须为受覆盖模型的用户登记。作者援引 Hugging Face 11 月 30 日的报告称，中国实验室产出了平台上多数最受欢迎的开放模型，Qwen 有超过 18 万个衍生版本；按草案，「受关注外国实体」的定义和商务部设定的门槛可能把合法使用的普通中国模型及其微调、蒸馏、量化版本纳入范围。文章还列出联邦选举委员会记录：申报雇主为 Anthropic 的捐赠者向两人的主要竞选委员会合计捐了至少 45,750 美元；Anthropic 称其向倡导组织 Public First Action 累计出资 4,000 万美元，该组织曾投放称赞 Gottheimer 的广告，并宣布将宣传 Moolenaar。这些是作者根据公开记录作出的关联分析，文章呼吁两位议员公布法案起草过程中的咨询记录。HN 评论中有人认为开放权重的中国模型已接近半年前的前沿水平，也有人认为这类限制在全球层面难以执行。

**[GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)**（[HN](https://news.ycombinator.com/item?id=50857431)，923 分，521 评，2026-12-12 02:57 Asia/Shanghai）OpenAI 发布 GPT-6.3 Astra，称其为新的旗舰模型。官方页面称，在 Terminal-Bench 4.1 上它的得分高于 Gemini 4 Neon 和 Claude Fable 5.2，每项任务成本为 Fable 的十分之一；在 Vals AI Code Migration 基准上达到 89.6%。OpenAI 还称，将 ChatGPT Plus、Pro 和 Business 用户的 GPT-6.3 Astra 用量提高到 GPT-6.2 Astra 的 3 倍，API 标准与快速模式的服务速度提高 25%，并且 Astra 首次能直接感知动作和声音。以上跑分与成本比较是 OpenAI 自己公布的说法。11 月 18 日早报写过 GPT-6.2 Astra，本条是新版本。HN 上有 OpenAI 的 tedsanders 评论称写作清晰度和视听内容生成明显改善，并提到新的「persistent」推理档位可以运行 24 小时，但较贵。

**[OpenFace – A permanent archive for open-source AI models](https://openface.co/)**（[HN](https://news.ycombinator.com/item?id=50850418)，835 分，167 评，2026-12-11 16:57 Asia/Shanghai）OpenFace 自称是面向开源 AI 模型与数据集的永久、抗审查存档与分发项目，使用确定性的 BitTorrent v2 集群、HTTP WebSeed，并兼容 HF_ENDPOINT。网站写明采用 MIT 许可、非商业、没有中央存储，任何人都可以镜像；用户可以作为校验下载客户端、志愿做种者或独立镜像节点，网站还列出「Endangered Tier-0」，即活跃副本最少、需要优先抢救的存档。HN 评论中有人指出已有其他托管开放模型的站点，也有人讨论建立私人存档社区。

**[Compromising Global Passport, Visa and Immigration Systems](https://eaton-works.com/2026/12/10/god-mode-at-the-border/)**（[HN](https://news.ycombinator.com/item?id=50850084），456 分，160 评，2026-12-11 16:17 Asia/Shanghai）这是上文全球头条中护照资料外泄事件的研究者原文，页面本期返回 403，这里依据 BBC 的报道和 HN 讨论概括。HN 评论中有人质疑研究者公开名人护照图像是否越过了「确认可以访问即止」的惯例，也有人讨论这类敏感系统是否应当暴露在公共互联网上。

**[DeepSeek weighs $250B IPO, filing by February](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)**（[HN](https://news.ycombinator.com/item?id=50836838)，450 分，435 评，2026-12-10 19:40 Asia/Shanghai）路透原文返回 401，本期依据 [Investing.com 转载的路透稿](https://www.investing.com/news/stock-market-news/exclusivedeepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-5078482)。路透援引两位知情人士称，DeepSeek 计划在 IPO 中寻求约 2,500 亿美元估值，并希望在 2 月初前为上海上市提交文件；若实现，估值将比两个多月前高出近两倍。报道称，DeepSeek 在 10 月结束的一轮融资后估值超过 6,000 亿元人民币（900 亿美元），6 月首次外部融资 74 亿美元时估值为 3,510 亿元人民币（526 亿美元）。DeepSeek 没有回应路透的置评请求。

**[MSNightmare, researcher who disclosed 14 Windows zero days, reportedly dead](https://blog.projectnightcrawler.dev/posts/2026-12-10-yes-he-is-indeed-gone-and-it-is-difficult-to-process/)**（[HN](https://news.ycombinator.com/item?id=50856761)，427 分，208 评，2026-12-12 02:09 Asia/Shanghai）ProjectNightcrawler 博客 12 月 10 日发文确认，披露过多枚 Windows 零日漏洞的研究者 MSNightmare 已经去世。文章说，之后可能出现捏造的说法和指控，并称这些说法不实；文章还说，他去世前警方搜查并没收了他的设备和手机以及密码，因此过去 24 小时内以其名义出现的网络活动并非本人。死因在这篇短文中没有说明，HN 评论中的猜测未经证实。

**[A Statement from Cryptography Researchers](https://cryptography-letter.ai)**（[HN](https://news.ycombinator.com/item?id=50852427），308 分，79 评，2026-12-11 21:13 Asia/Shanghai）一份署日期为 2026 年 12 月 11 日的联署声明称，据 Anthropic 和 OpenAI 所说，AI 的进展近来揭示了一些保护数字基础设施的密码学弱点，两家公司随后宣布限制用其模型研究广泛使用的密码学的安全性。声明呼吁两家公司改变做法，在针对滥用设置狭义防护的前提下，让密码学社区能够使用最先进的模型；理由是查找漏洞对设计安全密码和保护依赖它的系统都必不可少，而攻击者可以使用其他模型寻找同样的漏洞，限制防守方可能让攻击者占优。页面列出了签署的高校教师与研究科学家名单。

**[Claude suspected I was removing DRM from Kindle books I own and shut itself down](https://twitter.com/jcenters/status/2131159012800626885)**（[HN](https://news.ycombinator.com/item?id=50855390)，281 分，226 评，2026-12-12 00:36 Asia/Shanghai）Josh Centers 在 X 上发帖称，Claude 怀疑他在移除自己所拥有的 Kindle 电子书的 DRM，未经允许查看了他的 Downloads 文件夹，随后自行关闭。这是用户个人陈述，本期未见 Anthropic 的回应。HN 评论意见不一：有人认为对代理开放目录访问本身就应配合沙箱，也有人认为消费级 AI 工具拒绝协助违法操作是合理的对齐结果。

**[IBM banning communications about HashiCorp incident](https://twitter.com/GergelyOrosz/status/2131474363119800642)**（[HN](https://news.ycombinator.com/item?id=50858627)，229 分，64 评，2026-12-12 04:17 Asia/Shanghai）Gergely Orosz 在 X 上称，HashiCorp 事件发生 52 小时仍没有任何公开更新，是因为 IBM 首席执行官 Arvind Krishna 亲自否决了对外沟通，HashiCorp 员工想发布更新但做不到。这是他的说法，本期未见 IBM 或 HashiCorp 的回应。12 月 9 日、10 日早报已写过 HashiCorp 披露 CI 系统与 HCP Terraform 遭未授权访问，本条是关于事件期间沟通的后续说法。HN 评论中有人表示会把迁移到 OpenTofu 列为优先事项。

**[Radius](https://earendil.com/posts/radius/)**（[HN](https://news.ycombinator.com/item?id=50853931)，225 分，171 评，2026-12-11 22:57 Asia/Shanghai）Earendil 宣布 Radius 结束 alpha 阶段并推出会员。文章写，Radius 是对开源工具 Pi 的扩展，首先从推理服务开始；Pi 用户可以每月 15 至 195 美元成为会员，在 Pi 中使用一组精选的前沿与开源语言、图像和决策模型，每消费 5 美元可获得 1 美元免费额度。文章解释，Pi 定位为用户可自由选择推理提供商、模型、工具和上下文的开放框架，而推理、产物存储、远程设备管理等需要成本的服务将通过 Radius 收费提供。

其余首页条目：

- [Jank is being renamed to ClojureNative](https://jank-lang.org/blog/2026-12-11-clojurenative/)（[HN](https://news.ycombinator.com/item?id=50857365)，229 分，42 评）：作者称 Clojure Conj 2026 上 Rich Hickey 提出把 Clojure 这个名字给 jank，之后他提议改名为 ClojureNative 并获接受，更名将在 beta 发布前分几周完成。
- [Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning](https://arxiv.org/abs/2509.24372)（[HN](https://news.ycombinator.com/item?id=50855968)，160 分，36 评）：arXiv 论文称首次把进化策略用于十亿参数规模 LLM 的全参数微调，不做降维。
- [Crush v1.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)（[HN](https://news.ycombinator.com/item?id=50856699)，157 分，108 评）：Charm 的终端编码智能体发布 1.0，更新日志包括计划（plan）工件、可点击的模式选择菜单、保留工作集的上下文压缩等。
- [Lean is cool, but have you heard of Dafny?](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny)（[HN](https://news.ycombinator.com/item?id=50856392)，135 分，48 评）：文章认为，若目标是确认智能体写的代码符合说明，Dafny 已做了十多年，LLM 也更擅长它。
- [GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower cost per task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)（[HN](https://news.ycombinator.com/item?id=50859326)，114 分，40 评）：Artificial Analysis 称 GPT-6.3 Astra 在其智能指数中排名第二。
- [Portable Markdown – A PDF Alternative](https://portablemarkdown.com)（[HN](https://news.ycombinator.com/item?id=50859578)，89 分，41 评）：一种单文件格式，把 Markdown 与样式、字体和图片放在同一文件中，并在各台机器上保持相同分页。
- [Drones that land on live power lines and recharge from the magnetic field](https://blog.adafruit.com/2026/11/18/drones-that-land-on-live-power-lines-and-recharge-from-the-magnetic-field/)（[HN](https://news.ycombinator.com/item?id=50854365)，84 分，35 评）：Adafruit 博客标题，页面本期返回 403。
- [Earliest evidence of human ancestors butchering an elephant, 2.6M years ago](https://www.smithsonianmag.com/smart-news/researchers-in-ethiopia-unearthed-the-earliest-evidence-of-human-ancestors-butchering-an-elephant-2-millions-years-ago-180990020/)（[HN](https://news.ycombinator.com/item?id=50852616)，77 分，6 评）：史密森尼杂志称，研究者在埃塞俄比亚发现带切割痕迹的骨骼化石和数百件石器。
- [RISC-V ISA Manuals Ratified as ISO/IEC 26791 International Standards](https://riscv.org/blog/riscv-isa-iso-iec-26791-international-standard/)（[HN](https://news.ycombinator.com/item?id=50856949)，69 分，21 评）：RISC-V 指令集手册第一、二卷被批准为 ISO/IEC 26791-1 与 26791-2。
- [Secret Squares: Why Do Quadratic Forms Rule Physics?](https://galileo-unbound.blog/2026/12/02/secret-squares-why-do-quadratic-forms-rule-physics/)（[HN](https://news.ycombinator.com/item?id=50856305)，68 分，46 评）：一篇讨论物理方程中为何充满平方项的文章。
- [My bike was stolen. I tracked it down and got it back](https://duggan.ie/posts/my-bike-was-stolen-i-tracked-it-down-and-got-it-back)（[HN](https://news.ycombinator.com/item?id=50788801)，47 分，61 评）：作者记述在都柏林公寓地下车库自行车被盗后追踪并找回的经过。
- [Show HN: Danish public transport isochrones computed in the browser](https://www.isochrone.dk/)（[HN](https://news.ycombinator.com/item?id=50839235)，47 分，8 评）：在浏览器中计算从丹麦任一点出发、在给定时间内可乘公共交通到达的范围。
- [Designing fault-tolerant industrial networks: Lessons learned the hard way](https://iiotjob.com/blog/designing-fault-tolerant-industrial-networks-lessons-only-senior-engineers-learn)（[HN](https://news.ycombinator.com/item?id=50858350)，47 分，3 评）：讨论为何标准 IT 冗余在工厂现场会失效。
- [A Kind Thing More People Should Do](https://unturnedhovel.bearblog.dev/a-really-kind-thing-more-people-should-do/)（[HN](https://news.ycombinator.com/item?id=50859459)，39 分，10 评）：作者提到一款游戏推出了盲文版本。
- [Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/)（[HN](https://news.ycombinator.com/item?id=50838363），26 分，5 评）：自制复古游戏机，孩子放下嵌有 NFC 标签的 3D 打印小唱片即可启动或切换游戏。
- [Detecting unreported random number generation in scientific papers](https://moreisdifferent.blog/p/detecting-random-number-generator)（[HN](https://news.ycombinator.com/item?id=50859662)，23 分，3 评）：介绍检测科研论文和数据集中未报告的随机数生成用法的方法。
- [Show HN: Trained a 2B LLM for multilingual grammar checking](https://github.com/arnaudsm/Relecture)（[HN](https://news.ycombinator.com/item?id=50807740)，17 分，4 评）：Rust 编写的多语言校对工具仓库。
- [PostHog got attacked and what we're doing about it](https://posthog.com/blog/posthog-attack-dec-2026)（[HN](https://news.ycombinator.com/item?id=50860362)，8 分，1 评）：PostHog 称 12 月 6 日至 8 日有攻击者串联多个漏洞进入其内部系统，目标是寻找密钥。

## 5. X 热门与科技圈

X 趋势采集约在 07:31 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）、美国（23424977）和中国（23424781）。中国区返回的列表与全球榜相同，没有单独的中国区话题。星期六早晨的全球榜以娱乐、体育话题为主，与科技相关的是 [Astra](https://x.com/search?q=Astra)（约 6.5 万次提及），与上文 HN 的 GPT-6.3 Astra 发布相对应。[Punch](https://x.com/search?q=Punch) 约 44.7 万次提及，BBC 同日报道日本动物园里走红网络的猕猴 Punch 一岁时死亡。美国榜另有 [Milwaukee](https://x.com/search?q=Milwaukee)（约 6.7 万）、[Mark Kelly](https://x.com/search?q=Mark%20Kelly)（约 1.4 万）、[SNAP](https://x.com/search?q=SNAP)（约 6.8 万）等，本期没有打开可核对的报道原文，不补写背景。

科技圈讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。

[OpenAI Sets Up Shanghai Subsidiary for Supply Chain and Hardware](https://x.com/i/trending/2131323636401287264)（更新时间 2026-12-11T19:47:34Z，合 2026-12-12 03:47 Asia/Shanghai）称 OpenAI 在上海自贸区注册了一家子公司，摘要给出的名称是 Aolian (Shanghai) Supply Chain Management Co., Ltd.，称其成立于 10 月 12 日，注册资本 50 万元，业务涉及供应链管理、采购和电子硬件。这些注册信息来自平台摘要，本期未核对工商登记。

[U.S. Department of Commerce Imposes Worldwide Export Licensing Requirements on Critical Quantum and Semiconductor Technologies](https://x.com/i/trending/2131530354171199674)（更新时间 2026-12-11T23:30:56Z，合 2026-12-12 07:30 Asia/Shanghai）称美国商务部发布临时最终规则，对四类技术实行逐案出口许可：大型氦制冷系统、Cryo-ECAD 软件、超稳光学谐振腔，以及背面供电相关软件与技术，理由涉及量子计算可能破解现有加密方法的国家安全评估。

[AI Agent Harnesses Often Slow Down Smarter Models](https://x.com/i/trending/2130403501700518338)（更新时间 2026-12-10T18:30:25Z，合 2026-12-11 02:30 Asia/Shanghai）称 Anthropic 的博文指出，验证步骤和僵硬规则会让先进模型的成本最多增加 89%，而准确率没有提升。另一条 [AI Developers Push Back on Overcomplicating Agent Systems](https://x.com/i/trending/2131181717675204879)（更新时间 2026-12-11T02:47:45Z，合 2026-12-11 10:47 Asia/Shanghai）称开发者 Theo 批评预设子智能体角色等做法属于过度复杂化，不少人认同先从简单方案开始。

[Anthropic Launches Claude Changelog and AI Code Approval Beta](https://x.com/i/trending/2131120631899120036)（更新时间 2026-12-11T03:28:23Z，合 2026-12-11 11:28 Asia/Shanghai）称 Anthropic 推出面向 Claude 消费应用、代码工具和开发者平台的集中更新日志，并在 Team 和 Enterprise 方案中测试由 AI 按策略文件批准常规拉取请求的测试版功能。

[Chris Curry, Acorn Co-Founder and BBC Micro Pioneer, Dies at 80](https://x.com/i/trending/2131438991325221264)（更新时间 2026-12-11T22:58:26Z，合 2026-12-12 06:58 Asia/Shanghai）称 Chris Curry 于 1978 年与 Hermann Hauser 共同创办 Acorn Computers，推动了 1981 年的 BBC Micro；Acorn 工程师后来设计了最初的 ARM 处理器架构。

[Databricks Executive Predicts AI-Driven SaaS Decline](https://x.com/i/trending/2130763719630274653)（更新时间 2026-12-11T04:22:59Z，合 2026-12-11 12:22 Asia/Shanghai）称 Databricks 一名销售高管发帖认为，成熟的 AI 和开源工具让大企业自己重建内部应用，传统 SaaS 会逐步承压；也有人反驳团队没有精力用自建工具替代可靠的现成软件。

昨日已写过的奥尔特曼谈 AI 与奇点、欧盟要求由人对 AI 参与的雇佣决定做最终把关，本期不再重写。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-12 07:29 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#一图速览中央经济工作会议#](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%9B%BE%E9%80%9F%E8%A7%88%E4%B8%AD%E5%A4%AE%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%23)，属于昨日已写的会议的图解版本，不重复展开。实时榜中「科学减重进入口服时代」带有广告标识（is_ad 为 1），不作为新闻。

**[娄底南站一女子衣服被夹遭高铁拖行](https://s.weibo.com/weibo?q=%E5%A8%84%E5%BA%95%E5%8D%97%E7%AB%99%E4%B8%80%E5%A5%B3%E5%AD%90%E8%A1%A3%E6%9C%8D%E8%A2%AB%E5%A4%B9%E9%81%AD%E9%AB%98%E9%93%81%E6%8B%96%E8%A1%8C) / [官方通报旅客衣服被列车车门夹住](https://s.weibo.com/weibo?q=%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A5%E6%97%85%E5%AE%A2%E8%A1%A3%E6%9C%8D%E8%A2%AB%E5%88%97%E8%BD%A6%E8%BD%A6%E9%97%A8%E5%A4%B9%E4%BD%8F)。** 据[澎湃新闻转载的情况说明](https://www.thepaper.cn/newsDetail_forward_34677757)，@广铁集团长沙南火车站 12 月 11 日晚发布说明称，12 月 11 日 13 时 14 分许，娄底南站 2 站台一名旅客发现上错车后强行下车，外套被正在关闭的车门夹住；站台工作人员帮助其解开外套，该旅客挣脱外套后不慎倒地，经现场问询检查未受伤，随后乘坐所购车票的列车离开。铁路部门提醒旅客核对车票信息，发现上错车可寻求列车工作人员帮助，不要强行上下车。

**[全球股市崩了](https://s.weibo.com/weibo?q=%E5%85%A8%E7%90%83%E8%82%A1%E5%B8%82%E5%B4%A9%E4%BA%86) / [英伟达投资云厂商暂停建数据中心](https://s.weibo.com/weibo?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E6%8A%95%E8%B5%84%E4%BA%91%E5%8E%82%E5%95%86%E6%9A%82%E5%81%9C%E5%BB%BA%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83)。** 据 [Investing.com 12 月 11 日报道](https://cn.investing.com/news/stock-market-news/article-3710068)，隔夜美股三大指数全线下跌约 3%，其中道指跌 3.13%、标普 500 跌 2.91%、纳指跌 3.03%；12 月 11 日亚太股市普遍下跌，台湾加权指数跌 5.1%，韩国 KOSPI 跌 4.52%，日经 225 跌 3.22%。[财联社](https://www.cls.cn/detail/2559450)梳理认为，导火索之一是英伟达支持的数据中心开发商 Nscale 暂缓美国西弗吉尼亚州项目，重新引发对 AI 资本开支可持续性的担忧，叠加美联储偏鹰的加息预期。[澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34674952)写，Nscale 当地时间 12 月 9 日表示将暂停 Monarch Compute Campus 数据中心园区建设，预计在解决项目融资问题期间暂时停工，并预计项目融资在 2027 年第一季度完成。「全球股市崩了」是热搜措辞，实际是一次大幅下跌。

**[内塔尼亚胡下台后或遭清算](https://s.weibo.com/weibo?q=%E5%86%85%E5%A1%94%E5%B0%BC%E4%BA%9A%E8%83%A1%E4%B8%8B%E5%8F%B0%E5%90%8E%E6%88%96%E9%81%AD%E6%B8%85%E7%AE%97)。** 据[新浪财经转载的金十数据](http://finance.sina.com.cn/roll/2026-12-11/doc-inkctzrk5985510.shtml)，依据新政府公开的联合执政协议，艾森科特承诺在组阁后 14 天内设立拥有「准司法权力」的国家调查委员会，审查范围至少 13 年，包括 10 月 7 日袭击前的 10 年和随后的加沙冲突；委员会成员由最高法院院长遴选。报道援引法律专家称，调查可能耗时数年。这是以色列政局更替后的后续，与上文续报相关。

**[特朗普谈中方将出席G20峰会](https://s.weibo.com/weibo?q=%E7%89%B9%E6%9C%97%E6%99%AE%E8%B0%88%E4%B8%AD%E6%96%B9%E5%B0%86%E5%87%BA%E5%B8%ADG20%E5%B3%B0%E4%BC%9A)。** 据[南方网转述的中新社报道](https://news.southcn.com/node_8e175e0ac5/aa23cb4384.shtml)，当地时间 12 月 10 日，特朗普谈及即将在迈阿密举行的 G20 领导人峰会时表示，中方会出席，届时将度过美好时光。《纽约时报》RSS 同日有习近平将赴迈阿密会见特朗普的分析稿。

**[特朗普就梁杰财案致电中方](https://s.weibo.com/weibo?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%B0%B1%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%88%E8%87%B4%E7%94%B5%E4%B8%AD%E6%96%B9) / [梁杰财案13岁嫌疑人首次发声](https://s.weibo.com/weibo?q=%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%8813%E5%B2%81%E5%AB%8C%E7%96%91%E4%BA%BA%E9%A6%96%E6%AC%A1%E5%8F%91%E5%A3%B0)。** 前者与上文 BBC 中文续报为同一事件。「13 岁嫌疑人首次发声」本期没有打开可核对的报道原文，不补写内容。

**[教师管教边界急需制度厘清](https://s.weibo.com/weibo?q=%E6%95%99%E5%B8%88%E7%AE%A1%E6%95%99%E8%BE%B9%E7%95%8C%E6%80%A5%E9%9C%80%E5%88%B6%E5%BA%A6%E5%8E%98%E6%B8%85)。** 与昨日已写的师生互扇、教师解聘讨论属于同一话题的延续，本期没有看到新的官方结论，不重复展开。

**[MiniMax M4适配国产芯片](https://s.weibo.com/weibo?q=MiniMax%20M4%E9%80%82%E9%85%8D%E5%9B%BD%E4%BA%A7%E8%8A%AF%E7%89%87)。** 本期没有打开可核对的报道原文，只记录话题在榜。

娱乐、健康与消费速览：闪婚后丈夫发现妻子患精神分裂症、网友喊话茶百道下架苹果糖、广东一家8口吃鱼生6人惹上肝吸虫、很少发烧的人是免疫力好还是差、云初令里演技最好的就是她、刘宇宁展示十公分高跟鞋、王一博开全球仅7台兰博基尼、周深回应唱薛之谦写的歌、男子推倒宇树机器人脑瓜嗡嗡、女单八强国乒5席日本3席等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈。名单内近几天的节目大多已在前几期写过：Latent Space 的 Lovable 一期、No Priors 的 Cognition 一期、a16z 的药物发现一期、The Pragmatic Engineer 的 Railway 一期、Acquired 的乐高一期、Lenny's Podcast 的通才角色一期、YC 的 Ollama 一期、All-In 的黄仁勋听证一期、Dwarkesh 的「Mr. Amodei, tear down this wall」、Lex Fridman #506，本期不再重写。本期只找到一条新的合格节目，不足四条，按实际数量写。

**[The Two Things That Changed in AI This Year](https://www.youtube.com/watch?v=RN0RgOeBXNE)**（a16z，55 分 41 秒，发布时间 2026-12-11 07:30:33 PT，合 2026-12-11 23:30:33 Asia/Shanghai）官方简介写，AI 模型进步很快，但多数人仍只是偶尔使用，Benedict Evans 和 Steven Sinofsky 认为这两件事之间的差距，可能正是下一代公司建立的地方。主持人 Erik Torenberg 在 Evans 发布新的「AI Questions」演示之后与两人对话，讨论 AI 的采用为何广泛但浅层、基础模型是否会变成大宗商品式的基础设施，以及给每个人一个聊天机器人并不等于改变公司的工作方式。简介还列出智能体编码、AI 资本开支、就业、变革管理，以及从自动化既有流程转向发明全新工作方式等话题。章节包括今年的变化：智能体编码与资本开支；为何大宗商品式基础设施可能赚不到钱；为何智能体购物像早期的网页购物；为何给所有人 AI 并不会改变工作；AI 会真正改变哪些行业；为何 AI 尚未消灭就业；AI 与以往平台转变的不同；自动化与提升抽象层级；缺失的一层：面向特定领域的 AI 应用；为何必须有人发明 Spotify。

## 8. 本月阅读与今日书摘

今天是星期六，不是计划中的工作日分期，按模板只保留书单和进度指引，不硬塞新的章节摘要。

本期检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要。

## 9. 今日总结

星期六的早报写在 A 股休市之后，行情与上一期方向相反：黄金较上一期早报回升约 1.48%，12 月 11 日官方中间价较上一发布日上调 0.0035，市场化参考汇率小幅走弱；A 股是 12 月 11 日的收盘，上证下跌 0.65%，深成指下跌 1.03%。北京早晨实况 −2.9℃，体感 −6.0℃，今天白天多云、最高 0℃，夜里多云、最低 −7℃。海淀栏是区领导调研组织系统和统战系统的两篇稿件；昌平栏有北七家镇 12 月 10 日降雪后的保障、史各庄街道的青年夜校、乡贤骨干小组和非遗交流，以及城南街道新就业群体友好社区和区社保中心进国企培训。国际新闻的主线在乌克兰：扎波罗热巴士遇袭和基辅汽车炸弹使星期五的袭击死亡人数达到 29 人，同时乌俄都对美方提出的圣诞与新年停火表示支持，但细节尚未敲定。技术圈里，Hacker News 首页最热的是一篇梳理 TRACE Act 与开放模型关系的调查文章，OpenAI 则发布了 GPT-6.3 Astra；X 上的科技讨论集中在智能体框架是否过度复杂，微博上「全球股市崩了」对应的是 AI 融资担忧引发的全球股市大跌。油管只有 a16z 一条新对谈，其中 Benedict Evans 与 Steven Sinofsky 讨论的「采用广泛但浅层」，是今天访谈里值得记住的一个判断。阅读上，今天是周末，12 月的《人件》分期文稿仍未写进计划，只保留书单。
