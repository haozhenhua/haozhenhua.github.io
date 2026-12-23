---
layout: post
title: "早报 · 2026-12-24"
date: 2026-12-24 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-24 07:39:30 Asia/Shanghai (UTC+8)"
permalink: /2026/12/24/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 24 日（星期四）的定时早报。金融市场和北京市区天气首次采集约在 07:29 Asia/Shanghai（UTC+8），写稿前约 07:37 和 07:39 又刷新了两次，金融与天气数值以 07:39 这次刷新为准；国际 RSS、Hacker News、微博热搜和海淀区、昌平区本地新闻列表约在 07:29–07:31，海淀区和昌平区列表在 07:42 又核对了一次，内容没有变化；油管频道页、X 热榜和平台新闻摘要约在 07:32，油管频道页在写稿前又重新核对了一次。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。BBC 中文 RSS 请求简体版地址后被重定向到繁体版，本期 BBC 中文条目标题按繁体原文保留。《卫报》页面用 curl 请求时返回 403，改用其他抓取方式读取后成功；《纽约时报》正文页返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。东方财富行情接口在三次采集中都返回 502；A 股读数以腾讯财经为准，并与新浪财经核对，价格和涨跌幅一致。微博接口本次按要求带上请求头后返回成功；微博话题背景用媒体报道的网页搜索结果核对。今天是星期四，写稿时尚在 09:15 中间价公布和 09:30 A 股开盘之前：上证指数与深证成指采用最近一个交易日 12 月 23 日（星期三）的收盘价；人民币中间价采用 12 月 23 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期四，写稿时当日官方中间价尚未公布、A 股尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,624.49 美元/盎司 | 较上一期早报（2026-12-23 07:37:28 Asia/Shanghai (UTC+8)）+17.40（+0.48%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3624.48999，报价单位为美元/盎司；上一期早报入库的同源读数为 3,607.09。接口 updatedAt 为 2026-12-23T23:39:09Z（合 2026-12-24 07:39:09 Asia/Shanghai）。07:29 首次采集时为 3,625.87，07:37 刷新时为 3,627.14。 | 采集 2026-12-24 07:39 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7081 | 较上一发布日（2026-12-22）的 6.7060 上调 0.0021 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 23 日（星期三）已公布的中间价；采集时尚未到 12 月 24 日 09:15 的公布时间。同批返回的上一发布日为 12 月 22 日的 6.7060，再上一发布日 12 月 21 日为 6.7083。上一期早报采用的是 12 月 22 日的 6.7060。 | 采集 2026-12-24 07:39 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.712404 | 较上一期早报（2026-12-23 07:37:28 Asia/Shanghai (UTC+8)）+0.000354（+0.005%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Wed, 23 Dec 2026 00:02:31 +0000（合 2026-12-23 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Thu, 24 Dec 2026 00:35:41 +0000（合 2026-12-24 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 23 日这次日更。上一期早报入库的市场化参考汇率为 6.712050，其接口更新时间为 2026-12-22 08:02:31 Asia/Shanghai。 | 采集 2026-12-24 07:39 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,578.63 | 较昨收 3,603.06 −24.43（−0.68%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 23 日（星期三）收盘价，开盘 3,592.74，最高 3,606.91，最低 3,568.37，行情时间戳 20261223161427。采集时尚未开盘，本期采用最近一个交易日（12 月 23 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,578.6268、−24.4306、−0.68%，一致。东方财富接口本期三次采集均返回 502，未能用于核对。 | 采集 2026-12-24 07:39 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,437.29 | 较昨收 10,621.37 −184.08（−1.73%） | 同一组腾讯财经接口，12 月 23 日收盘价，开盘 10,608.56，最高 10,637.39，最低 10,415.49，行情时间戳 20261223161457。新浪财经交叉核对为 10,437.29、−184.086、−1.73%，一致。 | 采集时间同上 |

黄金较上一期早报上涨约 0.48%，扭转了前两期的回落；本栏只记录读数，不对涨跌原因作判断。市场化参考汇率较上一期早报高 0.000354，几乎持平，人民币对美元的市场化参考价略有走弱。官方中间价为 12 月 23 日的 6.7081，较上一发布日 12 月 22 日上调 0.0021；两者口径和日期不同，不宜直接比较。A 股 12 月 23 日收盘继续下跌：上证下跌约 0.68%，深成指下跌约 1.73%，深成指跌幅仍明显更大。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 带桌面浏览器 User-Agent 请求，三次采集均成功，本期数值取 07:39 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/24 07:25）：气温 −1.3℃，体感 −4.6℃，东北风、微风、风速 1.6 米/秒，湿度 49%，气压 1029.0 百帕，降水量 0.0。采集时间为 2026-12-24 07:39 Asia/Shanghai（UTC+8）。07:29 首次采集时（源站 lastUpdate 2026/12/24 07:15）气温 −1.4℃，体感 −4.7℃，东北风、微风、风速 1.6 米/秒，湿度 49%。预警列表本期为空。

**今日（12 月 24 日，星期四）预报：** 白天阴，最高 1℃，北风微风；夜间多云，最低 −6℃，北风 3~4 级。

**未来 2–3 天展望：**

- 12 月 25 日：白天晴，最高 0℃，北风 3~4 级；夜间晴，最低 −10℃，西北风微风。
- 12 月 26 日：白天晴，最高 −2℃，西风微风；夜间多云，最低 −10℃，西风微风。
- 12 月 27 日：白天多云，最高 0℃，西北风微风；夜间晴，最低 −9℃，西北风微风。

早晨实况 −1.3℃，比昨天同一时段的 −6.3℃ 高约 5℃。今天白天阴、最高 1℃；之后三天白天最高气温在 0℃ 到 −2℃ 之间，12 月 25 日、26 日夜间最低都到 −10℃，今天夜间和明天白天有北风 3~4 级。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。截至本期 07:42 的核对，海淀区要闻列表最新稿件仍是 12 月 21 日、已在前几期写过；海淀区「会议信息」栏目（hyxx）出现了 12 月 23 日发布的两篇报道，此前没有写过，本期列入。市级「北京发布」数字经济新闻发布会稿件不属于海淀本地新闻，2027 年定向选调拟录用公示属于公告，本期都不列入。昌平区各列表出现了 12 月 22 日和 23 日的多篇稿件；其中「以G6、G45廊道为牵引！昌平区加快构建产业完整闭环」与上一期写过的「北京昌平七个百亿级新兴产业集群加速崛起」同属区两会新闻发布会的产业布局内容，本期不再重写；社区民俗活动和「杨军：以规划为笔」等稿件内容较薄或正文未能读取，不列入。

#### 海淀区

**[区委常委会召开扩大会议 传达学习贯彻市委十三届十次全会精神 区委书记王少峰主持会议](https://zyk.bjhd.gov.cn/ywdt/hyxx/202612/t20261223_4841350.shtml)**（海淀时报，2026-12-23 09:01）12 月 22 日，海淀区委常委会召开扩大会议，传达学习贯彻中共北京市第十三届委员会第十次全体会议精神，对落实市委全会各项要求进行部署，区委书记王少峰主持会议。报道称，市委十三届十次全会总结了 2026 年工作、部署了 2027 年任务；会议要求海淀抓实学习传达和宣传阐释，紧密结合区第十四次党代会部署，加快建设世界领先科技园区。

**[海淀区工商业联合会（商会）第十二次代表大会召开](https://zyk.bjhd.gov.cn/ywdt/hyxx/202612/t20261223_4841349.shtml)**（海淀时报，2026-12-23 09:00）12 月 22 日，海淀区工商业联合会（商会）第十二次代表大会召开，选举产生区工商联第十二届执行委员会委员。市政协副主席、市工商联主席燕瑛和区委书记王少峰出席并讲话。王少峰表示，过去五年海淀民营经济成绩显著，希望区工商联把强化政治引领作为首要任务，搭建央地协同、大中小企业融通发展平台，健全政企常态化沟通机制，依法依规为民营企业解难题、办实事。

#### 昌平区

**[昌平明年将推进一批乡村振兴项目，鼓励农房自主更新](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122216592611588/index.html)**（北京昌平 APP，2026-12-22 17:15）据 12 月 17 日昌平区「两会」新闻发布会，2027 年昌平将持续推进和美乡村建设，实施「五好两宜」和美乡村试点和革命老区乡村振兴项目，启动第四批美「栗」延寿建设项目，并鼓励乡村农房自主更新。农业方面继续围绕草莓、苹果和特色蔬菜「两红一绿」优势产业。报道称，今年前三季度全区乡村休闲旅游收入达到 3.53 亿元，同比增长近三成。

**[以AI为笔续写千年文脉，首届锦衣黑客松大赛在昌平圆满收官](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122216592093936/index.html)**（北京昌平 APP，2026-12-22 17:14）12 月 18 日至 20 日，2026 文脉新生·首届锦衣黑客松大赛（昌平站）决赛在昌平举行。大赛设置 AI 视频、AI 游戏两大赛道，发布 4 道昌平本土历史文化创作命题；报道称共有 2200 余人、1020 余支队伍报名，覆盖境内外 300 余所院校，60 支队伍、150 余名选手入围决赛，进行 48 小时限时创作，20 日在明十三陵景区游客中心路演答辩并颁奖。

**[加快建设“轨道上的昌平”，11个轨道微中心正在推进](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122208374688466/index.html)**（北京昌平 APP，2026-12-22 08:53）据北京市规划和自然资源委员会昌平分局，昌平规划轨道交通线路共 12 条，其中昌平线、8 号线等 7 条已建成通车，市郊铁路东北环线、13 号线扩能提升、19 号线二期北延正在建设；在建及已建成轨道线路总里程超过 170 公里，居平原新城首位。昌平正加快推进新龙泽、生命谷、霍营等 11 个轨道微中心建设，即以轨道站点为基础整合周边产业、商业、居住和公共服务功能。

**[昌平区首家紧密型城市医疗集团启动](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122208373551380/index.html)**（北京昌平 APP，2026-12-22 08:53）由北京清华长庚医院和昌平区中西医结合医院双牵头组建的「清华长庚回天医疗集团」正式启动，是昌平首家紧密型城市医疗集团。报道称，牵头医院拿出不少于 1/3 门诊号源、1/4 住院床位向集团内机构开放，经基层转诊患者可优先就诊、检查和住院；集团还统筹建设区域检查检验、药学共享等中心，并在回天地区推进「医联体+智能体」模式，用 AI 辅助诊疗和健康早筛。

**[区应急管理局推出安全生产“服务管家”制度 柔性监管靠前服务护航企业发展](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122216590749830/index.html)**（北京昌平 APP，2026-12-22 17:14）昌平区应急管理局推行企业安全生产「服务管家」制度，按企业行业类型定向推送安全生产法规、行业规范和惠企政策，「服务管家」下沉企业协助隐患排查、指导整改并跟踪到闭环。报道称，制度落地以来累计提示 868 家次企业主要负责人带队开展安全自查，提醒 648 家次企业完成特种作业证书换证、人员档案更新。

## 3. 全球头条

《卫报》页面用 curl 请求时返回 403，改用其他抓取方式读取后成功，本期列入；《纽约时报》正文页返回 403，只根据 RSS 标题与摘要改写。路透社、美联社本期不可用。此前已写过的黎智英住院与英国呼吁放人、新疆 MERS 病例、加拿大呼吁民众在家备现金、马拉多纳医疗团队被定罪、美国 AI 芯片出口管制法案等不再重写；俄乌圣诞停火前的袭击、贝鲁特真主党支持者抗议、艾森科特与特朗普会谈之后、哈西娜计划回国、美国对索马里难民的遣返安排有新进展，以续报记录。

**续报：[Russian strikes kill at least 14 in Ukraine as Christmas ceasefire approaches](https://www.bbc.co.uk/news/articles/cqgkk722013zo)**（BBC，RSS 时间 2026-12-24 02:43 Asia/Shanghai）在三次为期 48 小时的停火中的第一次于周三夜间开始之前，俄罗斯对基辅、扎波罗热和尼普罗的空袭造成至少 14 人死亡、二十多人受伤。基辅至少 6 人死亡、18 人受伤，周三下午波迪尔区一条道路又遭袭击，至少 4 人死亡；基辅当局称 36 万户断电。扎波罗热至少 7 人死亡，包括一名母亲和她的两个女儿。乌克兰外长称红十字国际委员会驻乌克兰代表团办公室也遭到袭击。第一次停火定于 12 月 23 日 23:00 基辅时间（21:00 GMT，合 12 月 24 日 05:00 Asia/Shanghai）开始。《卫报》[Russian attacks on Ukraine kill at least 19 people before Christmas truce](https://www.theguardian.com/world/2026/dec/22/at-least-six-killed-in-zaporizhzhia-by-russian-attacks-as-kyiv-also-hit) 给出的全国死亡人数为至少 19 人，两家口径不同。前两期早报写过扎波罗热居民生活受持续打击影响，以及停火前双方加强对桥梁的攻击。

**[Finland says unmanned object shot down after crossing eastern border with Russia](https://www.bbc.co.uk/news/articles/cw200m0pekdro)**（BBC，RSS 时间 2026-12-24 00:54 Asia/Shanghai）芬兰空军称击落了一个越过芬兰与俄罗斯东部边界的空中物体，该物体可能是无人驾驶飞行器或导弹，在芬兰中部人口稀少地区被战斗机跟踪后摧毁，没有人员受伤。空军称 F/A-18 大黄蜂战斗机从边境开始跟踪，于 11:55 芬兰时间（09:55 GMT，合 12 月 23 日 17:55 Asia/Shanghai）将其击落。高级国防官员没有说明物体是否来自俄罗斯。BBC 称，这被认为是二战以来首次在芬兰领空击落不明物体。芬兰边防部门表示已与俄方对应机构联系，将在周四提供更新。同一事件也出现在 HN 首页，原文为芬兰广播公司 Yle 的 [Finland shoots down probable drone suspected of violating Finnish airspace](https://yle.fi/a/74-20263893)。

**续报：[Hezbollah supporters disrupt Beirut airport access as protests intensify](https://www.bbc.co.uk/news/articles/cme33zrnk2ero)**（BBC，RSS 时间 2026-12-24 00:56 Asia/Shanghai）真主党支持者加大反政府抗议力度，周三早晨用瓦砾和燃烧的轮胎封锁道路，贝鲁特大部陷入停滞，前往机场的道路受阻，旅客被迫提着行李步行半小时；黎巴嫩总理纳瓦夫·萨拉姆下令采取更强硬措施。真主党三周来持续抗议，要求政府撤回针对其军事活动的决定，政府则表示不会让步，并坚持真主党必须解除武装。BBC 称这是近二十年来真主党与国家之间最严重的对抗。《纽约时报》[Protests Bring Beirut to Near Standstill as Hezbollah Supporters Escalate Government Standoff](https://www.nytimes.com/2026/12/23/world/middleeast/lebanon-beirut-protests-hezbollah.html) 也作了报道。12 月 19 日和 21 日早报写过黎巴嫩夜间冲突和贝鲁特大规模抗议。

**续报：[No immediate plan for further military action in Iran, says Trump after Eisenkot meeting](https://www.bbc.co.uk/news/articles/cj3vvk1e9wd4o)**（BBC，RSS 时间 2026-12-23 23:26 Asia/Shanghai）美国总统特朗普在周二与以色列新总理艾森科特于海湖庄园首次会谈后表示，目前没有对伊朗采取进一步军事行动的即时计划。被问到以色列应如何推动哈马斯解除武装时，特朗普说这是艾森科特的决定，并表示如果以色列采取行动，他会支持。艾森科特称阻止伊朗拥有核武器是首要任务，并认为把政权更迭作为战争的军事目标是「战略错误」。《卫报》[Oil price falls after Trump says no immediate plans for strikes on Iran](https://www.theguardian.com/business/2026/dec/23/oil-price-falls-trump-no-plans-strikes-on-iran) 报道，布伦特原油周三下跌约 3%，至每桶 91.01 美元，结束连续五天上涨。上一期早报写过两人首次会面。

**[US and China agree to extend trade truce for another six months](https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce)**（《卫报》，发布 2026-12-23 17:48 EST，合 2026-12-24 06:48 Asia/Shanghai）特朗普政府周三宣布，美国和中国同意将贸易休战再延长六个月。釜山协议最初于 2025 年 10 月达成，双方同意保持较低关税并放宽出口限制，例如中国的稀土产品；该协议此前已延长至 2027 年 1 月，据特朗普政府官员，现已延长至 2027 年 7 月 10 日。美国财长贝森特与贸易代表格里尔在联合声明中说，延长休战「避免对经济造成不必要的干扰」。

**[China reportedly considering rare earth export ban after US curbs on AI chips](https://www.theguardian.com/world/2026/dec/23/china-rare-earth-exports-us-curbs-ai-chips)**（《卫报》，发布 2026-12-23 12:14 EST，合 2026-12-24 01:14 Asia/Shanghai）据《卫报》转述路透社报道，中国据报正在考虑新的稀土出口限制，包括可能的全面禁令，以回应美国限制其获取先进 AI 芯片；报道还说，中国也在权衡是否把管制扩大到含有中国稀土的外国制造芯片设备。这些是报道中的说法，本期未见官方确认。报道同时提到，美国国会周一通过的立法将施压荷兰、日本等盟友收紧对华芯片设备销售。

**[Serbia's student movement finally agrees choice for PM two months after ousting Vučić](https://www.bbc.co.uk/news/articles/cm4ggdqgv0e1o)**（BBC，RSS 时间 2026-12-23 16:03 Asia/Shanghai；文章页标题为 Serbia's student movement finally names PM choice Šoškić two months after Vučić ousted）学生领导的运动在议会选举中击败武契奇及其塞尔维亚进步党八周后，成员投票推选 59 岁的经济学家、前塞尔维亚国家银行行长德扬·绍什基奇为候任总理。BBC 称，新政府迟迟未能组建，已被 12 月 12 日巴里奇炸药厂爆炸造成 20 人死亡的事件所掩盖，民调显示公众对政治真空日益不满。绍什基奇此后将有到 2 月 15 日的时间组建政府。

**[Kenya declares itself free of Ebola after 42 days with no new cases](https://www.bbc.co.uk/news/articles/cqm22902kn23o)**（BBC，RSS 时间 2026-12-23 19:09 Asia/Shanghai）肯尼亚卫生部宣布该国已无埃博拉疫情，此前完成了规定的 42 天监测期，没有出现新感染。肯尼亚共报告 9 例病例、2 人死亡，均与首例感染有关；首例病例于 10 月 6 日出现。此次疫情由相对少见的本迪布焦型埃博拉病毒引起，目前没有获批的疫苗或治疗方法。

**[Dozens killed in second deadly mudslide in Peru in a week](https://www.bbc.co.uk/news/articles/c8755641ylxeo)**（BBC，RSS 时间 2026-12-23 18:18 Asia/Shanghai）一名政府官员称，周一夜间秘鲁东南部普诺地区一条道路上发生泥石流，掩埋多辆车辆，至少 31 人死亡、数十人受伤，仍有人失踪。五天前，万卡韦利卡地区的另一场泥石流掩埋数十栋房屋，造成至少 25 人死亡。秘鲁因与今年有记录以来最强的厄尔尼诺现象相关的强降雨和洪水处于紧急状态。12 月 18 日、19 日早报写过万卡韦利卡的泥石流，本条是另一处新发生的灾害。

**续报：[India-Bangladesh tensions simmer as Hasina signals bid to return](https://www.bbc.co.uk/news/articles/cx622r8r0mqqo)**（BBC，RSS 时间 2026-12-23 09:18 Asia/Shanghai）被废黜的孟加拉国前总理谢赫·哈西娜宣布计划在 12 月 25 日至 27 日之间回国，引发对孟加拉国内部动荡以及与印度外交对峙的担忧。哈西娜 2024 年逃往印度，2025 年被孟加拉国特别法庭缺席判处死刑。达卡坚持印度应将她作为已定罪的逃犯引渡，并拒绝为她签发自行回国的旅行证件；德里表示正在研究引渡的法律程序。BBC 称目前仍不清楚她这次是否会按计划回国。11 月 28 日早报写过她计划于 12 月 16 日回国。

**续报：[Trump administration blocked from deporting Somali immigrants admitted as refugees](https://www.theguardian.com/us-news/2026/dec/23/judge-blocks-somali-refugee-deportations-trump)**（《卫报》，发布 2026-12-23 15:55 EST，合 2026-12-24 04:55 Asia/Shanghai）波士顿联邦地区法官周三发布命令，暂时阻止特朗普政府将 4,400 多名以难民身份入境的索马里移民纳入可被遣返的范围，禁令持续到 1 月 8 日，期间法官审理三个倡导团体提起的诉讼。一天前，国土安全部长宣布给这些难民到 2 月 15 日的时间自愿离境，否则面临遣返。12 月 20 日早报写过美国表示数千名索马里难民可能被遣返。

**[Severe weather sweeps across US on busiest travel day before Christmas](https://www.bbc.co.uk/news/articles/ckgjj77x61neo)**（BBC，RSS 时间 2026-12-24 06:16 Asia/Shanghai）恶劣天气席卷美国部分地区，打乱数百万人的圣诞出行计划；美国中部大片地区发布暴风雪警报，南部有山洪和龙卷风风险，明尼苏达州和艾奥瓦州部分高速公路因大雪关闭。据航班追踪网站 FlightAware，美国国内、入境和出境航班中有超过 7,000 个被取消或延误。美国联邦航空管理局此前预计周三是假期中最繁忙的一天，计划航班 49,297 架次。

**[Hollywood remembers 'extraordinary' Clint Eastwood after death aged 96](https://www.bbc.co.uk/news/articles/cmeww1742pv7o)**（BBC，发布 2026-12-23 04:51 GMT，合 2026-12-23 12:51 Asia/Shanghai）演员兼导演克林特·伊斯特伍德去世，享年 96 岁。其发言人说，他周二在加州的牧场「自然死亡」。阿诺德·施瓦辛格、史蒂文·斯皮尔伯格、芭芭拉·史翠珊等好莱坞人士纷纷悼念；他的作品包括《肮脏的哈里》《不可饶恕》和《黄金三镖客》。BBC 中文 [克林特·伊斯特伍德：從「無名客」到美國影壇巨擘](https://www.bbc.com/zhongwen/articles/cmwyyelg0rgzo/trad) 也作了回顾。

**[As Trump Pushes Cuba for New Leader, a Castro Heir Steps Forward](https://www.nytimes.com/2026/12/23/world/americas/cuba-trump-castro-heir-oscar-perez-oliva.html)**（《纽约时报》，RSS 时间 2026-12-24 02:41 Asia/Shanghai）据 RSS 摘要，在特朗普政府向古巴施压之际，古巴副总理扮演了核心角色，并被推举为潜在的未来领导人。正文页返回 403，本期只根据标题与摘要改写。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，写稿前于 2026-12-24 07:39 Asia/Shanghai（UTC+8）刷新。30 条首页条目按条目 ID 和链接对照查重档案，均为此前没有写过的条目。本期重点整理 11 条；原文链接没有确认的真正 404，JAMA 页面返回 403，仍按标题列入短列表。首页讨论的主线有两条：一是 AI 对软件开发方式和编程岗位的影响，包括 Shellvetica、Kimi K3.2 Flash、Boris Cherny 的「软件奇点」一文和对模型能力变化的抱怨；二是 HN 社区自身，包括未公开功能清单和对各 AI 实验室情绪的量化。

**[Shellvetica](https://eieio.games/shellvetica/)**（[HN 讨论](https://news.ycombinator.com/item?id=51025885)，860 点，125 条评论，发布 2026-12-24 01:13 Asia/Shanghai）作者把 Shellvetica 描述为一个现代、可移植、类 Unix 的操作系统，但它运行在字体里，依靠 TrueType 字形 shaping 执行。页面说它适合基本的数据处理（如 cut、grep）和用 ed 编辑文本，遵守 Unix 的文件与目录权限约定，整个系统通过一个字体文件分发，页面本身没有 JavaScript；使用时输入「$」加命令，用「空格加反斜杠」代替回车。

**[Undocumented Hacker News Features](https://github.com/minimaxir/hacker-news-undocumented)**（[HN 讨论](https://news.ycombinator.com/item?id=51022690)，521 点，158 条评论，发布 2026-12-23 21:18 Asia/Shanghai）Max Woolf（minimaxir）维护的 GitHub 清单，整理 HN 多年来加入但没有写进指南和常见问题的隐藏规则与功能，包括评论点踩、标记与担保（flagging/vouching）、防刷票、引战检测、「二次机会」池、编辑删除和取消投票的时限、影子封禁、绿色用户名等，以及政治话题、无链接帖子和教程类帖子被隐性降权等行为。说明称该清单与 HN、Y Combinator 没有关联。

**[Moonshot Kimi 3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)**（[HN 讨论](https://news.ycombinator.com/item?id=51019176)，467 点，155 条评论，发布 2026-12-23 14:27 Asia/Shanghai）月之暗面 Kimi API 平台文档介绍 Kimi K3.2 Flash，称它是 Kimi 首个 Flash 模型，面向日常、高频、对延迟敏感的任务，支持 100 万 token 上下文窗口以及图像和视频输入。文档说它与 K3.1 Pro 互补而非替代，后者仍更擅长复杂规划、代码审查等任务。文档同时注明 kimi-k3.2-flash 尚未在 Kimi API 平台开放，需要联系销售获取。文档列出的基准成绩和价格是厂商自己的说法。

**[Baldur's Gate II](https://www.filfre.net/2026/12/baldurs-gate-ii/)**（[HN 讨论](https://news.ycombinator.com/item?id=51019482)，322 点，168 条评论，发布 2026-12-23 15:10 Asia/Shanghai）The Digital Antiquarian 的 Jimmy Maher 继续讲述 Infinity 引擎游戏的历史。文章开头引用 BioWare 编剧 David Gaider 的回忆：《博德之门 II》是典型的范围失控，内容不断往里塞，也是他经历过的最严重的加班赶工；BioWare 在 1998 年底推出《博德之门》后只休息了几周，续作用了不到一年半完成。

**[Tell HN: OpenAI is nerfing their models too, even with Daybreak](https://news.ycombinator.com/item?id=51027707)**（[HN 讨论](https://news.ycombinator.com/item?id=51027707)，304 点，131 条评论，发布 2026-12-24 03:26 Asia/Shanghai）发帖者称，自己在做一个圣诞主题的小型夺旗（CTF）练习时测试 OpenAI 模型，发现即使启用了 Daybreak 访问权限，模型仍拒绝协助处理涉及加密内容的题目，并据此认为此前围绕 Anthropic 收紧研究类任务防护的争议也出现在 OpenAI 身上。这是发帖者的个人测试和判断。评论区延伸到开源模型的安全风险，以及是否可以通过分布式方式训练公共模型。

**[Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/)**（[HN 讨论](https://news.ycombinator.com/item?id=51026332)，302 点，149 条评论，发布 2026-12-24 01:46 Asia/Shanghai）作者说自己想量化 HN 上近期对 Anthropic 的情绪变化，于是从 HN API 拉取评论，用名为 Jev 的工具分类，按实验室和模型统计情绪及讨论量。作者称自己手工标注了约 100 条，Jev 与其判断一致的比例为 92%。页面说明，对实验室的评分针对公司行为、收费等，对模型的评分针对人们谈论模型的正面程度，两者不能直接比较。

**[Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex)**（[HN 讨论](https://news.ycombinator.com/item?id=51022963)，293 点，84 条评论，发布 2026-12-23 21:43 Asia/Shanghai）Inferrax 是用 Rust 和 Metal 4.1 从零编写的推理引擎和 OpenAI/Anthropic 兼容服务，面向 Apple Silicon，直接通过只读内存映射读取 MLX SafeTensors 检查点，不依赖 Python、MLX 运行时或 llama.cpp。项目说明称，它通过限制同时驻留内存的 MoE 专家数量，可在约 23 GiB 统一内存中运行 95B-A7B 的 MoE 模型；这些内存和速度数字是项目方自己给出的。

**[Beating optimized CUDA with ordinary Rust](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/)**（[HN 讨论](https://news.ycombinator.com/item?id=51025260)，270 点，110 条评论，发布 2026-12-24 00:29 Asia/Shanghai）VectorWare 介绍其 GPU 编程工作的首批性能结果，文章页标题为「Beating optimized CUDA by 18% with ordinary Rust」。文章称，用 VectorWare 运行时，其 Rust 实现 hyalite 在测试的五款 NVIDIA GPU 上都快于 CUDA 库 CUDASW++，例如在 GB10（DGX Spark）上快 18%，在 H100 和 B200 上快 16%。这些性能数字是 VectorWare 自己公布的。

**[We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html)**（[HN 讨论](https://news.ycombinator.com/item?id=50999769)，223 点，297 条评论，发布 2026-12-22 08:22 Asia/Shanghai）Boris Cherny 把软件编程分为机器码与汇编（1948–1957）、高级语言（1957–2024）和向 AI 写提示（2024 年至今）三个阶段，认为每一阶段都大幅降低了把想法变成程序的「摩擦」。他把「软件奇点」定义为软件构建速度快于规划速度的时刻，并说明这比一般所说的奇点更狭义，不要求机器比人更聪明。文中关于 Anthropic 内部代码由 AI 编写比例、工程师产出倍数等数字，是作者的说法。

**[C Appreciation: Curl](https://aartaka.me/curl.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51001215)，153 点，45 条评论，发布 2026-12-22 11:05 Asia/Shanghai）Artyom Bologov 在为自己的 Scheme 实现 Teeny Scheme 编写 HTTP 客户端时，选择借助 libcurl，并在阅读 curl 头文件时整理了其中一些 C 语言技巧，例如在不原生支持泛型函数的 C 中模拟方法分派、用带类型的可变参数处理不同参数类型等。

**[Companies Race to Make Their Cochlear Implants Invisible](https://spectrum.ieee.org/fully-implantable-cochlear-implant-device)**（[HN 讨论](https://news.ycombinator.com/item?id=51022222)，112 点，80 条评论，发布 2026-12-23 20:36 Asia/Shanghai）IEEE Spectrum 报道，完全植入式人工耳蜗在经过数十年研发后接近走向主流，三种全植入系统将在 2027 年迎来关键节点。文章以一名 2026 年 1 月植入 Envoy Medical 实验性全植入设备的使用者为例，说明外置部件容易丢失或损坏、也会让听力损失显得可见，是部分人不愿使用的原因。

其余首页条目：

- [Air Force shoots down probable drone suspected of violating Finnish airspace](https://yle.fi/a/74-20263893)（[HN 讨论](https://news.ycombinator.com/item?id=51023153)，289 点，309 条评论）：与上文全球头条中的芬兰击落不明空中物体是同一事件。
- [Ask HN: Books where one page holds what took you years to learn?](https://news.ycombinator.com/item?id=51028704)（[HN 讨论](https://news.ycombinator.com/item?id=51028704)，119 点，109 条评论）：寻找几乎每一段都能让人学到东西的书，评论推荐了概率论、央行与货币政策等书籍。
- [The UK Web Archive: continuing our work behind the scenes](https://www.bl.uk/stories/blogs/posts/the-uk-web-archive-continuing-our-work-behind-the-scenes)（[HN 讨论](https://news.ycombinator.com/item?id=51022194)，116 点，16 条评论）：英国图书馆介绍英国网络档案馆在 2023 年 10 月网络攻击后网站仍离线期间继续开展的保存工作；文章日期为 2026 年 1 月 29 日。
- [What happened to SkyMall's IP addresses?](https://quin.fyi/posts/skymall.html)（[HN 讨论](https://news.ycombinator.com/item?id=51026488)，108 点，32 条评论）：作者用自己写的工具追踪区域互联网注册机构的地址转移记录，追查 SkyMall 曾持有的 2,048 个 IP 地址的去向。
- [Reverse-engineering a tiny 1980s chip that plays Christmas tunes (2021)](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html)（[HN 讨论](https://news.ycombinator.com/item?id=51028154)，108 点，28 条评论）：Ken Shirriff 拆解一颗 1980 年代用于贺卡和玩具、能播放三首圣诞旋律的 UM66T 芯片。
- [Why Tonga Is Betting on Underwater Volcano Power](https://spectrum.ieee.org/tonga-offshore-geothermal)（[HN 讨论](https://news.ycombinator.com/item?id=51006769)，104 点，15 条评论）：IEEE Spectrum 介绍汤加押注海底火山（地热）发电。
- [Paged Out Issue #10 [pdf]](https://pagedout.institute/download/PagedOut_010.pdf)（[HN 讨论](https://news.ycombinator.com/item?id=51028780)，100 点，10 条评论）：实验性单页文章杂志 Paged Out 第 10 期。
- [Inference engineering for decision models](https://www.baseten.co/blog/inference-engineering-for-decision-models/)（[HN 讨论](https://news.ycombinator.com/item?id=51025904)，97 点，9 条评论）：关于决策模型推理工程的文章。
- [Firecracker vs. GVisor for AI Agent Sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes)（[HN 讨论](https://news.ycombinator.com/item?id=51028083)，94 点，51 条评论）：比较用于 AI 智能体沙箱的 Firecracker 与 gVisor。
- [Is technological stagnation behind construction's poor productivity?](https://www.construction-physics.com/p/is-technological-stagnation-behind)（[HN 讨论](https://news.ycombinator.com/item?id=51023871)，82 点，124 条评论）：讨论建筑业生产率低下是否源于技术停滞。
- [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo)（[HN 讨论](https://news.ycombinator.com/item?id=51011192)，58 点，21 条评论）：用 Rust 重新实现 Skydive 的开源项目。
- [The Technobenedictine Way](https://longnow.org/ideas/digital-monasticism-benedict-john-last/)（[HN 讨论](https://news.ycombinator.com/item?id=51027650)，52 点，20 条评论）：Long Now 关于数字时代修道院式生活方式的文章。
- [Integer Factorization Reduces to Finding Nash Equilibrium](https://hexagonmath.org/2612.06298v1)（[HN 讨论](https://news.ycombinator.com/item?id=51028661)，45 点，6 条评论）：一篇数学论文。
- [Exercise does not cause Atrial Fibrillation in men](https://www.hippocraticpost.com/heart-lung/exercise-does-not-cause-atrial-fibrillation-in-men/)（[HN 讨论](https://news.ycombinator.com/item?id=51028871)，44 点，21 条评论）：关于运动与男性房颤关系的文章。
- [DEA Rule Permanently Allows Controlled Substance Prescribing via Telehealth](https://jamanetwork.com/journals/jama/fullarticle/2858623?guestAccessKey=9a0a9bd3-955d-44ec-bdb5-300688ee473e)（[HN 讨论](https://news.ycombinator.com/item?id=51029028)，41 点，13 条评论）：JAMA 文章，涉及美国缉毒局允许通过远程医疗开具管制药物的规定；页面返回 403，只记标题。
- [Perplexity for Engineering](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)（[HN 讨论](https://news.ycombinator.com/item?id=51028620)，36 点，13 条评论）：Perplexity 推出面向工程的产品。
- [Ironies of Automation [pdf]](https://ckrybus.com/static/papers/Bainbridge_1983_Automatica.pdf)（[HN 讨论](https://news.ycombinator.com/item?id=51029408)，26 点，2 条评论）：Bainbridge 1983 年关于自动化悖论的经典论文。
- [The Tragedy of WebRTC](https://pion.ly/blog/the-tragedy-of-webrtc/)（[HN 讨论](https://news.ycombinator.com/item?id=51029680)，14 点，2 条评论）：讨论 WebRTC 的发展困境。
- [Ono-Sendai Model 7](https://runbeyondreality.com/)（[HN 讨论](https://news.ycombinator.com/item?id=51030392)，7 点，0 条评论）：一个网页项目，本期只记标题。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要约在 2026-12-24 07:32 Asia/Shanghai（UTC+8）读取；使用公开连接器读取全球（WOEID 1）和美国（23424977）热榜。星期四早晨的全球榜以圣诞前夜的节日话题、阿根廷政治人物和娱乐体育为主，如 [クリスマスイブ](https://x.com/search?q=%E3%82%AF%E3%83%AA%E3%82%B9%E3%83%9E%E3%82%B9%E3%82%A4%E3%83%96)、[Christmas](https://x.com/search?q=Christmas)、[Feliz Navidad](https://x.com/search?q=Feliz%20Navidad)、[Milei](https://x.com/search?q=Milei)、[スーパームーン](https://x.com/search?q=%E3%82%B9%E3%83%BC%E3%83%91%E3%83%BC%E3%83%A0%E3%83%BC%E3%83%B3) 和 [Cristiano Ronaldo](https://x.com/search?q=Cristiano%20Ronaldo)。美国榜上与科技相关的有 [Cybercab](https://x.com/search?q=Cybercab)、[Starlink](https://x.com/search?q=Starlink) 和 [Starshield](https://x.com/search?q=Starshield)，另有 [Busan](https://x.com/search?q=Busan)，与上文中美延长贸易休战的釜山协议相关。本次返回的热榜没有帖文数量字段，故不列出次数。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。已在前几期写过的内容不再重写；OpenAI 智能体转向写诗和虚拟婚礼、Skydive、GPT-6.2 Cyber、Claude 密码学研究笔记等此前已写过或在 HN 短列表中出现过，本期不展开。

**[Oracle Weighs Cutting Over 41,000 Jobs to Fund AI Data Centers](https://x.com/i/trending/2135788438230364335)**（更新 2026-12-24 07:28 Asia/Shanghai）平台摘要说，截至 5 月甲骨文有 14.1 万名员工，去年已减少 2.1 万个岗位，现在一些高管推动进一步裁员超过 4.1 万人，以支持 900 亿至 950 亿美元的 AI 数据中心支出；投资者迈克尔·伯里等人指出其过度依赖 OpenAI 和债务上升的风险。裁员规模是平台摘要转述的说法，本期未见公司公告核实。

**[Sam Altman Calls for Federal Agency to Regulate Advanced AI](https://x.com/i/trending/2135849929478160664)**（更新 2026-12-24 05:36 Asia/Shanghai）平台摘要说，OpenAI 首席执行官山姆·奥尔特曼周二发长帖，提议设立一个只负责少数公司前沿 AI 系统的美国联邦机构，原则包括能力上限、强制安全论证和检查权力，并主张国家层面规则优先于各州规则。

**[OpenAI Launches Three Prebuilt Agents for CI, Code, and Security Reviews](https://x.com/i/trending/2135868744442531885)**（更新 2026-12-24 06:51 Asia/Shanghai）平台摘要说，OpenAI 的 Agents API 测试版提供三个来自其内部工作流的现成智能体：扫描 GitHub Actions 日志诊断 CI 失败、追踪回归问题的代码审查，以及对拉取请求变更的安全检查；三者都以只读方式访问 GitHub。这里只介绍产品功能，不展开安全检查的技术细节。

**[Anthropic Stock Surges 10% Back Above $150, Hits $2 Trillion Valuation](https://x.com/i/trending/2135810447706296649)**（更新 2026-12-24 05:37 Asia/Shanghai）平台摘要说，Anthropic 股价在纳入纳斯达克 100 指数后连续两天抛售、累计下跌超过 11% 之后反弹约 10%，重新站上 150 美元；Jefferies 维持买入评级和 165 美元目标价，花旗首次覆盖给予买入和 185 美元目标价。上一期写过股价下跌，这是随后的反弹。股价和评级数字是平台摘要的说法。

**[SpaceX Set to Buy $250 Billion in Nvidia Chips for 2027](https://x.com/i/trending/2135688057294561332)**（更新 2026-12-24 05:17 Asia/Shanghai）平台摘要说，SpaceX 计划在 2027 年购买约 2,500 亿美元的英伟达芯片，相当于英伟达预计 7,000 亿美元年销售额的 36%；摘要还称 SpaceX 的 AI 数据中心已部署 200 万颗英伟达芯片。这些是流传中的说法，本期未找到公司公告核实。

**[Nvidia Shares Climb Near $139 Despite Recent Credit Downgrade](https://x.com/i/trending/2135804931458138463)**（更新 2026-12-24 07:10 Asia/Shanghai）平台摘要说，标普全球评级 12 月 22 日把英伟达长期信用评级从 AA 下调至 AA-，理由涉及内部控制、管理层基调和出口违规调查；英伟达股价当天曾下跌 4.6%，随后明显反弹，接近 139 美元。微博上也出现了 [英伟达 标普](https://s.weibo.com/weibo?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%20%E6%A0%87%E6%99%AE) 话题。

**[Nvidia Chips Found in Iranian Drones Attacking U.S. Forces](https://x.com/i/trending/2135494944588804100)**（更新 2026-12-24 05:36 Asia/Shanghai）平台摘要援引《纽约时报》调查说，美国情报部门在 2026 年袭击中东美军的伊朗无人机中发现了英伟达半导体，引发对芯片走私网络和美国高端芯片出口管制漏洞的疑问。《纽约时报》RSS 中的对应标题为 [U.S. Chips Powered Iranian Drones That Attacked American Forces](https://www.nytimes.com/2026/12/22/technology/us-chips-iranian-drones.html)。

**[Top Democrats Urge Scrutiny of NVIDIA's $13 Billion Hugging Face Acquisition](https://x.com/i/trending/2135020140333056274)**（更新 2026-12-23 10:16 Asia/Shanghai）平台摘要说，沃伦、舒默、坎特韦尔、希夫等参议员联名致信，认为这笔 129.3 亿美元的交易可能限制消费者选择和创新；英伟达首席执行官黄仁勋承诺让 Hugging Face 保持开放、中立，Hugging Face 首席执行官则认为这种审查是错误的。

**[Google AI Cracks Molecular Structures from NMR Spectra with 95% Accuracy](https://x.com/i/trending/2135849931155894722)**（更新 2026-12-24 05:35 Asia/Shanghai）平台摘要说，Google 的新系统结合 Gemini 模型、化学规则、物理模拟和协作智能体，在一个包含 20 个化合物的高难度基准上 top-1 准确率达到 95%、top-3 达到 100%，而以往单独模型约为 50% 至 80%。准确率数字是平台摘要的说法。

**[Meta Launches Muse Network for AI Agents to Team Up](https://x.com/i/trending/2135116007261827458)**（更新 2026-12-24 01:38 Asia/Shanghai）平台摘要说，Meta 12 月 21 日推出 Muse Network，让用户把各自的个人 AI 智能体连接起来协调计划、共享动态和共同处理任务；连接限于 Facebook 好友或 Instagram 互相关注者，需要双方同意并加密通信。另一条摘要 [Meta's Muse AI Agents Now Talk to Each Other for Shared Tasks](https://x.com/i/trending/2135835563639120035) 提到，荷兰一个消费者团体对隐私风险表示担忧，例如智能体读取联系人未经同意的邮件。

**[Israel Signs $780 Million AI Compute Deal with Nebius](https://x.com/i/trending/2135318270601282017)**（更新 2026-12-24 03:01 Asia/Shanghai）平台摘要说，这份 7.8 亿美元的协议让以色列可以使用 Nebius 运营的海外数据中心的先进 GPU，并以以色列境内的临时站点作为备用；这标志着以色列国家 AI 计划启动，目标是到 2032 年获得相当于 10 万颗先进加速器的算力，采用租用而非自有硬件的方式。

**[Anthropic Doubles Claude Usage Limits Through Early January](https://x.com/i/trending/2135713470465167745)**（更新 2026-12-24 03:21 Asia/Shanghai）平台摘要说，Anthropic 12 月 21 日推出促销，在 1 月 3 日 16:00 PT（合 1 月 4 日 08:00 Asia/Shanghai）之前将 Pro、Max、Ultra、Team 和按席位计费的 Enterprise 套餐用量翻倍，符合条件的用户还可在圣诞夜前获得一次免费重置。

**[AI Exposes Programmers Most to Task Automation in Shifting Job Market](https://x.com/i/trending/2135417053683282241)**（更新 2026-12-23 00:58 Asia/Shanghai）平台摘要说，Anthropic 的暴露度指数显示程序员最高，为 75%，其次是客服代表 70%；高暴露行业自 2022 年底以来没有出现普遍的失业上升，但 22 至 25 岁的初级求职者找到工作的比率下降了 14%。这与下文微博话题「程序员被AI烤到0.74」的讨论背景相关。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，写稿前于 2026-12-24 07:39 Asia/Shanghai（UTC+8）刷新，接口返回成功。置顶政务话题是 [#向广大老干部和老干部工作者致以问候#](https://s.weibo.com/weibo?q=%23%E5%90%91%E5%B9%BF%E5%A4%A7%E8%80%81%E5%B9%B2%E9%83%A8%E5%92%8C%E8%80%81%E5%B9%B2%E9%83%A8%E5%B7%A5%E4%BD%9C%E8%80%85%E8%87%B4%E4%BB%A5%E9%97%AE%E5%80%99%23)。本次返回数据中，「大鹏和大众安徽聊未来由我造」带有广告标记（is_ad），不作为新闻。话题背景用媒体报道的网页搜索结果核对。

**[山西运城一厂区爆炸](https://s.weibo.com/weibo?q=%E5%B1%B1%E8%A5%BF%E8%BF%90%E5%9F%8E%E4%B8%80%E5%8E%82%E5%8C%BA%E7%88%86%E7%82%B8)**（约 97.3 万，居自然热搜首位），相关话题还有 [新绛化工厂爆炸现场航拍画面](https://s.weibo.com/weibo?q=%E6%96%B0%E7%BB%9B%E5%8C%96%E5%B7%A5%E5%8E%82%E7%88%86%E7%82%B8%E7%8E%B0%E5%9C%BA%E8%88%AA%E6%8B%8D%E7%94%BB%E9%9D%A2)、[新绛爆炸至少造成2人死亡](https://s.weibo.com/weibo?q=%E6%96%B0%E7%BB%9B%E7%88%86%E7%82%B8%E8%87%B3%E5%B0%91%E9%80%A0%E6%88%902%E4%BA%BA%E6%AD%BB%E4%BA%A1)、[山西新绛化工厂爆炸村民发声](https://s.weibo.com/weibo?q=%E5%B1%B1%E8%A5%BF%E6%96%B0%E7%BB%9B%E5%8C%96%E5%B7%A5%E5%8E%82%E7%88%86%E7%82%B8%E6%9D%91%E6%B0%91%E5%8F%91%E5%A3%B0) 和 [山西新绛化工厂爆炸5人失联](https://s.weibo.com/weibo?q=%E5%B1%B1%E8%A5%BF%E6%96%B0%E7%BB%9B%E5%8C%96%E5%B7%A5%E5%8E%82%E7%88%86%E7%82%B85%E4%BA%BA%E5%A4%B1%E8%81%94)。据 [北京青年报 12 月 24 日 02:22 报道](https://news.ifeng.com/c/8z6RsNc0ETQ) 援引新华社消息，12 月 23 日 22 时 10 分左右，山西运城新绛经济技术开发区新绛德鑫化工有限公司发生爆炸，当时「目前造成2人死亡」；附近居民称爆炸时有明显震感，约 2 公里外一家超市的卷闸门被冲击波震坏。此后 [华龙网 12 月 24 日 06:55 转发的新华社消息](https://www.cqnews.net/c/6169/7861/web/content_1585551832485609472.html) 刊发新绛县应急管理局情况通报：事故造成 5 名工人失联、1 名工人轻伤，事故原因正在进一步调查。两份通报时间不同，伤亡与失联数字以后续官方通报为准。

**[程序员被AI烤到0.74](https://s.weibo.com/weibo?q=%E7%A8%8B%E5%BA%8F%E5%91%98%E8%A2%ABAI%E7%83%A4%E5%88%B00.74)**（约 68.9 万）。据 [新浪财经 12 月 24 日 00:10 的看点资讯文章](https://cj.sina.com.cn/articles/view/8246239699/1eb83a1d307203zrrw)，这一说法源于一份被引述的职业 AI 暴露度排名，程序员群体整体的 AI 暴露度为 74.5%；文章指出，这个指标衡量的是职业中有多少工作任务已观察到 AI 参与，不是岗位会消失的比例。上文 X 平台摘要提到的 Anthropic 暴露度指数中程序员为 75%，口径相近。讨论的焦点在于，前端等重复性编码工作与 AI 重叠度高，但需求判断、跨团队协作和系统设计仍依赖人。

**[以制度确定性提振民企信心](https://s.weibo.com/weibo?q=%E4%BB%A5%E5%88%B6%E5%BA%A6%E7%A1%AE%E5%AE%9A%E6%80%A7%E6%8F%90%E6%8C%AF%E6%B0%91%E4%BC%81%E4%BF%A1%E5%BF%83)**（约 55.0 万）。本期未找到可核对的原始报道，只记话题。

**[Anthropic宣布将对人类实施知识禁运](https://s.weibo.com/weibo?q=Anthropic%E5%AE%A3%E5%B8%83%E5%B0%86%E5%AF%B9%E4%BA%BA%E7%B1%BB%E5%AE%9E%E6%96%BD%E7%9F%A5%E8%AF%86%E7%A6%81%E8%BF%90)**（约 23.1 万）。据 [环球科学 12 月 21 日文章](https://news.qq.com/rain/a/20261221A0HE7400)，Anthropic 联合创始人 12 月 18 日声明，从下一代 Claude Opus 模型开始，对外提供的 Claude 将拒绝协助用户开展大语言模型预训练方面的研究，而 Anthropic 内部模型不受此限。「知识禁运」是该文的说法。Anthropic 限制公开模型用于大模型预训练研究及社区反弹，12 月 20 日早报已经写过，本期只记话题再次上榜，不重复展开。

**[DeepSeek开到1000万招人](https://s.weibo.com/weibo?q=DeepSeek%E5%BC%80%E5%88%B01000%E4%B8%87%E6%8B%9B%E4%BA%BA)**（约 8.1 万）。据 [21 财经 12 月 23 日 17:10 转载投资界报道](https://m.21jingji.com/article/20261223/herald/98c6d2edc9cb8c9e69a03cc7c68053d1.html)，一则招聘信息在圈内流传，称 DeepSeek 正在招聘 AI for Chip Design、AI for EDA 方向人才，流出信息显示「顶尖首席级别，年薪能给到1000万」。这是流传的招聘信息，薪资数字未经官方确认。报道还提到 OpenAI 等公司也在招聘芯片设计方向人才，AI 能力正向芯片设计等专业工程领域延伸。

**[丰田全固态电池进入生产线准备阶段](https://s.weibo.com/weibo?q=%E4%B8%B0%E7%94%B0%E5%85%A8%E5%9B%BA%E6%80%81%E7%94%B5%E6%B1%A0%E8%BF%9B%E5%85%A5%E7%94%9F%E4%BA%A7%E7%BA%BF%E5%87%86%E5%A4%87%E9%98%B6%E6%AE%B5)**（约 14.0 万）。据 [新浪汽车 12 月 24 日 06:02 文章](https://k.sina.cn/article_7879849464_1d5acf5f806801abfg.html?from=auto)，丰田全固态电池已进入生产准备和产线工艺建设阶段，计划 2027—2028 年首次商业化装车，初期以限量高端车型为主，大规模量产要等到 2030 年前后；电解质供应商出光兴产在日本千叶县建设的中试工厂预计 2027 年建成。文中的时间表是报道和行业预期的说法。

其他话题：[A股 芯片](https://s.weibo.com/weibo?q=A%E8%82%A1%20%E8%8A%AF%E7%89%87)（约 14.6 万）、[英伟达 标普](https://s.weibo.com/weibo?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%20%E6%A0%87%E6%99%AE)（约 10.8 万）、[红果短剧严管AI短剧](https://s.weibo.com/weibo?q=%E7%BA%A2%E6%9E%9C%E7%9F%AD%E5%89%A7%E4%B8%A5%E7%AE%A1AI%E7%9F%AD%E5%89%A7)（约 22.7 万）、[上海深夜打车等1个半小时](https://s.weibo.com/weibo?q=%E4%B8%8A%E6%B5%B7%E6%B7%B1%E5%A4%9C%E6%89%93%E8%BD%A6%E7%AD%891%E4%B8%AA%E5%8D%8A%E5%B0%8F%E6%97%B6)（约 11.5 万）、[春节前上海将再投放约1万辆出租车](https://s.weibo.com/weibo?q=%E6%98%A5%E8%8A%82%E5%89%8D%E4%B8%8A%E6%B5%B7%E5%B0%86%E5%86%8D%E6%8A%95%E6%94%BE%E7%BA%A61%E4%B8%87%E8%BE%86%E5%87%BA%E7%A7%9F%E8%BD%A6)（约 5.8 万）、[住院114天44万账单自付9万4](https://s.weibo.com/weibo?q=%E4%BD%8F%E9%99%A2114%E5%A4%A944%E4%B8%87%E8%B4%A6%E5%8D%95%E8%87%AA%E4%BB%989%E4%B8%874)、[丈夫裸辞半年妻子想离婚却离不起](https://s.weibo.com/weibo?q=%E4%B8%88%E5%A4%AB%E8%A3%B8%E8%BE%9E%E5%8D%8A%E5%B9%B4%E5%A6%BB%E5%AD%90%E6%83%B3%E7%A6%BB%E5%A9%9A%E5%8D%B4%E7%A6%BB%E4%B8%8D%E8%B5%B7)、[郭二娃被执行死刑](https://s.weibo.com/weibo?q=%E9%83%AD%E4%BA%8C%E5%A8%83%E8%A2%AB%E6%89%A7%E8%A1%8C%E6%AD%BB%E5%88%91)。其中「A股 芯片」「红果短剧严管AI短剧」本期未找到可核对的原始报道，只记话题。

娱乐、体育与生活速览：C罗夺得沙特超级杯冠军、C罗率队打破50年魔咒夺冠、村驴麻辣烫商品下架、参加2027春晚彩排的明星、反人类暴行豆瓣2026评分最高华语剧集、赵丽颖一级演员、金靖说不去拍戏可能连配角都保不住了、张萌给白小纯当保镖、追觅 迪士尼、追觅包场迪士尼后没钱了、国乒仅孙颖莎登顶年终第一、BLG夺冠联盟之夜全体起立、周深enough全球成绩，以及羽绒服干洗、火锅油碟、多喝水等生活类话题，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析最新节目。频道页首次采集约在 07:31 Asia/Shanghai（UTC+8），写稿前又重新抓取了一次，两次结果一致。名单内近期节目都已在查重档案中：Dwarkesh Patel 与 Sergey Levine 的一期（1 天前）、No Priors 与黄仁勋的一期（1 天前）、a16z 与 Gemini 后训练负责人的一期（1 天前）、Lenny's Podcast 的创作者经济一期（1 天前）、Y Combinator 的 Xendit 一期（1 天前）、Latent Space 的 YC 合伙人一期（2 天前）、Lex Fridman 第 507 期（3 天前）、All-In 4 天前的一期、The Pragmatic Engineer 7 天前的一期，以及 Acquired 两周前的 LEGO 一期，均已写过，不再重写。各频道列表中标记为「new」的其余节目都是一个月以前或更早的旧节目，超出约 7–10 天的时效范围。因此，自上一期早报以来，名单内没有找到此前未写过、符合时长和时效要求的新访谈节目，本期不列节目，也不重复已写过的视频。

## 8. 本月阅读与今日书摘

今天是星期四，属于工作日，但仓库里没有安排今天的章节。

本期再次检查（git pull 后仓库仍为 670b8ee，docs/ 下没有新增文件），仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期四的早报写在开盘前：黄金较上一期早报上涨约 0.48%，市场化参考汇率几乎持平；官方中间价更新为 12 月 23 日的 6.7081，A 股 12 月 23 日收盘上证跌约 0.68%、深成指跌约 1.73%。北京早晨气温 −1.3℃，比昨天同一时段明显回暖，但未来几天夜间最低仍会降到 −10℃ 左右。本地方面，海淀区补记了区委常委会扩大会议和区工商联代表大会两篇报道；昌平区有明年乡村振兴项目、锦衣黑客松大赛、轨道交通与轨道微中心、首家紧密型城市医疗集团和安全生产「服务管家」制度。国际新闻里，圣诞停火开始前俄罗斯对乌克兰的大规模空袭、芬兰击落越过东部边界的不明空中物体、贝鲁特真主党支持者封锁机场道路，以及中美同意将贸易休战延长至 2027 年 7 月 10 日最为突出；微博热搜首位是山西新绛化工厂爆炸，官方通报的伤亡与失联数字随时间有所变化。技术圈的讨论集中在 AI 如何改变软件开发和编程岗位：HN 首页有运行在字体里的操作系统 Shellvetica、Kimi K3.2 Flash 文档和 Boris Cherny 关于「软件奇点」的文章，微博上「程序员被AI烤到0.74」引发对职业 AI 暴露度的讨论；X 平台摘要中，奥尔特曼提议设立监管前沿 AI 的联邦机构，甲骨文据报考虑大规模裁员以支持 AI 数据中心支出。油管名单内本期没有新的符合条件的访谈节目。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
