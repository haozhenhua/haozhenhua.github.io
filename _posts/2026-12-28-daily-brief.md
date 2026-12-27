---
layout: post
title: "早报 · 2026-12-28"
date: 2026-12-28 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-28 07:47:10 Asia/Shanghai (UTC+8)"
permalink: /2026/12/28/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 28 日（星期一）的定时早报。金融市场、北京市区天气、国际 RSS、Hacker News、微博热搜和海淀区、昌平区本地新闻列表首次采集约在 07:36 Asia/Shanghai（UTC+8），写稿前约 07:47 又刷新了一次金融、天气、Hacker News 首页和微博热搜，数值与条目以 07:47 这次刷新为准；油管频道页、直播页和播客播放列表约在 07:38 至 07:40；X 热榜和平台新闻摘要约在 07:38。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。BBC 中文 RSS 仍返回繁体版，本期 BBC 中文相关标题按繁体原文保留。《卫报》RSS 用 curl 请求时返回 403，改用其他抓取方式读取订阅源后成功，本期列入；《卫报》部分正文页用 curl 请求仍返回 403，相关条目根据订阅源摘要或可打开的页面改写。《纽约时报》正文页返回 403，相关条目只根据 RSS 标题与摘要改写。路透社页面返回验证页（状态码 401），美联社世界新闻页返回 403，这两家本期不列入。A 股读数以腾讯财经为准，并与新浪财经核对；东方财富接口在 07:36 和 07:47 两次采集时都返回 502，本期未能用它交叉核对。微博热搜接口本次按要求带上请求头后返回成功；微博搜索页返回访客验证页，话题背景改用媒体报道核对。今天是星期一早上，写稿时仍在 09:15 中间价和 09:30 开盘之前：上证指数与深证成指采用最近一个交易日 12 月 25 日（星期五）的收盘价；人民币中间价采用 12 月 25 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报（2026-12-27）的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期一早上，当日官方中间价和 A 股开盘尚未公布，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,625.10 美元/盎司 | 较上一期早报（2026-12-27 07:42:16 Asia/Shanghai (UTC+8)）−11.89（约 −0.33%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3625.100098，报价单位为美元/盎司。上一期早报入库的同源读数为 3636.98999。接口 updatedAt 为 2026-12-27T23:46:46Z（合 2026-12-28 07:46:46 Asia/Shanghai）。07:36 首次采集时为 3,628.54（3628.540039）。 | 采集 2026-12-28 07:47 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7004 | 较上一发布日（2026-12-24）的 6.7040 下调 0.0036 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条仍为 12 月 25 日（星期五）已公布的中间价，即上一发布日的官方中间价；今天是星期一，采集时尚未到 09:15，本期不编造当日中间价。同批返回的上一发布日为 12 月 24 日的 6.7040，再上一发布日 12 月 23 日为 6.7081。上一期早报采用的也是 12 月 25 日的 6.7004。 | 采集 2026-12-28 07:47 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.690327 | 较上一期早报（2026-12-27 07:42:16 Asia/Shanghai (UTC+8)）+0.001736（约 +0.026%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Sun, 27 Dec 2026 00:02:31 +0000（合 2026-12-27 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Mon, 28 Dec 2026 00:35:41 +0000（合 2026-12-28 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 27 日这次日更。上一期早报入库的市场化参考汇率为 6.688591，其接口更新时间为 2026-12-26 08:02:31 Asia/Shanghai。 | 采集 2026-12-28 07:47 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,557.74 | 较昨收 3,583.72 −25.98（−0.72%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 25 日（星期五）收盘价，开盘 3,577.83，最高 3,600.39，最低 3,555.59，行情时间戳 20261225161427。今天是星期一，采集时尚未开盘，本期采用最近一个交易日（12 月 25 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 为 3,557.7365、−25.9876，涨跌幅显示 −0.73%，点位和涨跌点数一致，涨跌幅相差 0.01 个百分点，来自保留小数位不同。东方财富接口两次均返回 502，未能交叉核对。 | 采集 2026-12-28 07:47 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,310.05 | 较昨收 10,478.06 −168.01（−1.60%） | 同一组腾讯财经接口，12 月 25 日收盘价，开盘 10,447.41，最高 10,519.89，最低 10,310.05，行情时间戳 20261225161436。新浪财经为 10,310.05、−168.004、−1.60%，一致。 | 采集时间同上 |

黄金读数较上一期早报下降 11.89 美元/盎司，约 0.33%，结束了此前两期读数完全相同的情况。市场化参考汇率较上一期早报上升 0.001736，约 0.026%，变动很小。官方中间价仍是 12 月 25 日的 6.7004，较上一发布日 12 月 24 日下调 0.0036；两者口径和日期不同，不宜直接比较。A 股最近一个交易日仍是 12 月 25 日，当日收盘下跌：上证下跌约 0.72%，深成指下跌约 1.60%。今天开盘前，这些仍是最近一次已公布的收盘读数。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 带桌面浏览器 User-Agent 请求，两次采集均成功，本期数值取 07:47 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/28 07:35）：气温 −2.0℃，体感 −5.7℃，东北风、微风、风速 2.0 米/秒，湿度 39%，气压 1021.0 百帕，降水量 0.0。采集时间为 2026-12-28 07:47 Asia/Shanghai（UTC+8）。07:36 首次采集时（源站 lastUpdate 为 2026/12/28 07:25）气温 −1.8℃，体感 −5.7℃，东北风、微风、风速 2.3 米/秒，湿度 38%。

**预警：** 接口预警列表为空。

**今日（12 月 28 日，星期一）预报：** 白天晴，最高 5℃，北风微风；夜间晴，最低 −7℃，西南风微风。

**未来 2–3 天展望：**

- 12 月 29 日：白天晴，最高 4℃，西南风微风；夜间晴，最低 −5℃，北风微风。
- 12 月 30 日：白天多云，最高 3℃，北风微风；夜间阴，最低 −4℃，北风 3～4 级。
- 12 月 31 日：白天晴，最高 1℃，东南风微风；夜间晴，最低 −10℃，西风微风。

早晨实况 −2.0℃，比昨天同一时段的 −8.7℃ 明显回升。今天白天晴、最高 5℃，高于昨天预报的 2℃；之后两天白天最高气温回落到 4℃、3℃，12 月 31 日白天最高只有 1℃，夜间最低 −10℃，是这几天预报里最冷的一夜。12 月 30 日夜间北风 3～4 级，是这几天预报里风力较大的一时段。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。截至本期约 07:36 的核对，海淀区海淀动态、政务动态、部门动态、街镇动态和通知公告列表与昨天采集的页面内容一致，最新一篇仍是 12 月 25 日已写过的众智园建设推进会；部门动态、街镇动态最新仍是 12 月 18 日的稿件。海淀区本期没有此前未写过的新本地报道，因此不新增条目。昌平区 APP 新闻列表出现 12 月 27 日的新稿，本期从中选取此前未写过的本地报道；红色主题参观稿偏宣传，不列入。另补一条 12 月 23 日此前未写过的兴寿镇项目进展。

#### 海淀区

本期无新增条目。

#### 昌平区

**[流村镇开展安全领域联合执法检查行动](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122720385533286/index.html)**（北京昌平 APP，2026-12-27）近日，流村镇针对综合市场、经营性自建房和重点道路开展联合执法检查。镇平安建设办公室、经济发展办公室联合区消防、应急及市场部门检查水屯批发市场的疏散通道、消防设施、商户用电和食品存储，对电表箱周边堆放杂物、插线板过载等隐患督促当场整改。报道还写到，联合消防部门对经营性自建房和「九小场所」入户检查，严禁违规住人与炭火取暖；在流村环岛等路段查处无证驾驶、违规载人，对未佩戴头盔者实行「首违警告+入户提醒」。12 月 21 日早报写过流村镇冬季安全防范，本条是另一次联合执法检查的报道。

**[志愿服务暖人心 铺就流村文明路](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122720383169742/index.html)**（北京昌平 APP，2026-12-27）流村镇近日开展爱心义诊、入户慰问和义务理发等志愿服务。中国中医科学院西苑医院义诊团队走进高崖口村，提供号脉、耳穴压豆、拔罐、穴位贴敷等服务。入冬以来，漆园村、古将村、小水峪村等村干部入户排查消防、取暖、用电用气情况，提醒规范使用取暖设备、注意通风。瓦窑、新建、下店等村的巾帼志愿者为老年人和残疾人提供义剪。

**[蹲下修物件，站起暖人心 ——记霍营街道霍家营社区志愿者陈林月](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122720382434817/index.html)**（北京昌平 APP，2026-12-27）报道介绍霍营街道霍家营社区垃圾驿站值守人员、社区志愿队伍骨干陈林月。居民口中的「陈师傅」常在值守间隙帮人修自行车、三轮车和松动的家具，修好后不收钱。报道写到，有老人推来刹车费劲的老式三轮车，他查出是线管进灰，清理后让对方试骑。

**[兴寿镇高标准推进中央专项彩票公益金项目建设 绘就乡村振兴新画卷](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122310580850868/index.html)**（北京昌平 APP，2026-12-23）报道称，兴寿镇推进中央专项彩票公益金支持革命老区乡村振兴的项目，撬动 7 个重点建设项目。自金秋十月全面开工以来，现场包括千亩苹果产业园农文旅融合基础设施、智慧苹果园、兴寿农创园、乡村电商学堂及体验工坊、沉浸式红色体验场景，以及香屯村道路和桃林村停车场等村庄更新。报道称，2026 年集中开工的 6 个项目正在推进，计划于 2027 年实施特色果品综合服务中心项目。

## 3. 全球头条

《卫报》RSS 用 curl 请求时返回 403，改用其他抓取方式读取订阅源后成功，本期列入；《纽约时报》正文页返回 403，只根据 RSS 标题与摘要改写。路透社、美联社本期不可用。此前已写过的以色列与真主党空袭本身、特拉维夫支持内塔尼亚胡的抗议冲突、尼日利亚踩踏、乍得士兵遇袭等不再重写。真主党指挥官遇袭后的葬礼与死亡确认、贝鲁特航班恢复、哈西娜回国前夕检方警告，以及古巴相关的新表态，有新进展，以续报记录。BBC 中文订阅源本期靠前的条目多为专题、文化稿，或已写过的芬兰领空、芯片法案相关报道，本期不另列 BBC 中文新条目。

**[Serbia's student-led movement declares victory in presidential election](https://www.bbc.co.uk/news/articles/cw2447qzr0vro)**（BBC，发布 2026-12-28 03:04 Asia/Shanghai，更新 05:08 Asia/Shanghai）塞尔维亚学生领导的运动宣布在总统选举中获胜。初步结果显示，其候选人、65 岁的化学教授拉多米尔·萨伊契奇得票超过八成：学生名单称其得票率为 86.6%，民调机构 CRTA 称其为 83.7%。周日的选举是为了选出接替长期执政的民族主义领导人亚历山大·武契奇的人；武契奇辞去总统职务，参加 10 月的议会选举，并在那次选举中被学生名单击败。CRTA 称投票率为 33.2%，明显低于 10 月议会选举。萨伊契奇在结果公布后说：「我真诚地相信，今天投票的每一个人，无论投给我还是其他候选人，都希望一个更好、更美丽的塞尔维亚。」竞选受到本月早些时候巴里奇 Prva Iskra 炸药厂爆炸的影响，BBC 称爆炸造成 20 人死亡、1800 人受伤。塞尔维亚总统任期五年，职务偏礼仪性，但负责提名总理并统率武装力量。《纽约时报》[Will Serbia’s New Government Take On Russia?](https://www.nytimes.com/2026/12/27/world/europe/serbia-russia-explosives-factory.html) 的摘要说，周日选举完成了动荡的政治过渡，有关莫斯科炸毁塞尔维亚工厂的指控将是新秩序面临的首批挑战之一。

**[El Niño-linked heatwave in Bolivia kills 13, president says](https://www.bbc.co.uk/news/articles/c3y0085rxvlko)**（BBC，发布 2026-12-27 21:34 Asia/Shanghai）玻利维亚总统罗德里戈·帕斯说，与今年强烈厄尔尼诺现象相关的南部热浪已造成 13 人死亡。他说自己对塔里哈地区的死亡「深感悲痛」，过去一周那里气温达到 40℃。与此同时，首都拉巴斯的强降雨导致河流漫溢，洪水造成 9 人死亡。据国家通讯社 ABI，南部因极端高温死亡的 13 人中，8 人在贝尔梅霍，包括无家可归者；另外 5 人在比亚蒙特斯，包括有健康问题的老年人。拉巴斯省省长路易斯·雷维利亚周六说，西部强降雨影响了约 2000 个家庭，当局已宣布灾难状态。此前早报写过玻利维亚矿工被厄尔尼诺洪水困住后获救，本条是南部热浪致死和拉巴斯洪水的新报道。

**[Record Himalayan snow and rain raises threat of avalanches and landslides](https://www.bbc.co.uk/news/articles/cq788x74yjz2o)**（BBC，发布 2026-12-27 23:04 Asia/Shanghai，更新 12 月 28 日 06:37 Asia/Shanghai）印度管辖的克什米尔部分地区近日积雪达 6 至 9 英尺，三个气象站在过去 24 小时录得创纪录降雨，最高为 126.6 毫米。印度气象局称，降雪量已超过过去十年任何一个冬季的总量，并预计还会继续。西部喜马拉雅地区与雪崩、滑坡相关的 12 人死亡都发生在过去 48 小时。查谟和克什米尔首席部长奥马尔·阿卜杜拉周六对记者说，在索纳马格，「我们很可能从未在 12 月见过这么多雪」。BBC 称，一些专家认为这与被今年创纪录厄尔尼诺加强的地中海低压系统有关，也有印度气象学家指出，过去十年也曾在没有厄尔尼诺时出现冬季大雪。

**[More than 20 killed in crush at Cameroon stadium before Tiakola concert](https://www.bbc.co.uk/news/articles/cv5yye85lrrro)**（BBC，发布 2026-12-27 12:12 Asia/Shanghai，更新 12 月 28 日 05:55 Asia/Shanghai）周六夜间，喀麦隆首都雅温得 Ngoa-Ekelle 军事体育场在法国说唱歌手 Tiakola 演出前发生踩踏。总理府声明说另有 31 人受伤，其中没有人处于生命危险，部分人已出院。Tiakola 的唱片公司 M3LO World 宣布取消其余非洲巡演，「以尊重遇难者及其家属」。喀麦隆领土管理部长保罗·阿坦加·恩吉在新闻发布会上说，悲剧由体育场入口处的挤压造成。目击者说，约 19:00（18:00 GMT）人们没有按指示在入口排队，开始互相推挤。《卫报》[At least 21 die in Cameroon stadium crush before show by French rapper Tiakola](https://www.theguardian.com/world/2026/dec/27/stadium-crush-tiakola-french-rapper-cameroon) 和《纽约时报》[At Least 21 Killed in Crush Before French Rapper’s Concert in Cameroon](https://www.nytimes.com/2026/12/27/world/africa/cameroon-crowd-crush-concert-tiakola.html) 也报道了此事。

**[Historic Paris BHV department store closes after 170 years](https://www.bbc.co.uk/news/articles/c60rrq5gnxpro)**（BBC，发布 2026-12-28 00:09 Asia/Shanghai）巴黎著名百货公司 BHV Marais 在经营 170 年后于周日永久关闭。这家以商品种类繁多著称的旗舰店，以及郊区 Le Chesnay-Rocquencourt 的分店，将于当地时间 19:00（18:00 GMT）关门。公司 11 月进入重整程序，没有收购报价满足必要条件。BHV 于 1856 年开业，由流动商贩出身的格扎维埃·吕埃尔创办，最初专营工具和五金，后来扩展到服装、家具等。由另一家公司经营的其他地区门店仍然营业。

**续报：[Funeral held for Hezbollah commander killed in Israeli strike](https://www.bbc.co.uk/news/articles/cw5yy4l24873o)**（BBC，原发布 2026-12-27 05:38 Asia/Shanghai，更新 12 月 28 日 01:51 Asia/Shanghai）支持者聚集在贝鲁特街头，为在以色列空袭中身亡的真主党最高军事指挥官送葬。以色列国防军周六在社交媒体上说，它在「黎巴嫩山区一处藏身处」打击了真主党参谋长比拉勒·阿布·伊萨，「以消除迫在眉睫的威胁」。真主党确认其「高级圣战指挥官」阿布·伊萨「在一次背信弃义的以色列袭击后」死亡。黎巴嫩总统约瑟夫·奥恩谴责这次打击「不可接受」，称其「进一步增加了以色列违反美国斡旋停火协议的行为」。上一期早报写过以色列称空袭瞄准这名指挥官，当时死亡尚未由真主党确认。

**续报：[Beirut flights to resume after street protests stopped air travel](https://www.bbc.co.uk/news/articles/c6y44ped40gzo)**（BBC，发布 2026-12-27 02:27 Asia/Shanghai，更新 17:18 Asia/Shanghai）贝鲁特方面在真主党支持者的反政府抗议再次阻塞通往机场的道路后，曾短暂暂停所有航班。机场方面最初说航班将暂停至周一中午，后来宣布周日恢复。暂停从周六清晨开始，原因是机组、航空公司和机场工作人员因抗议者封路无法到达工作地点；机场方面后来说员工通道已经清理。上一期早报写过贝鲁特因抗议封路暂停航班，并称暂停至周一中午；本期的新进展是航班提前在周日恢复。

**[Ukraine Calls Strike Using Homegrown Ballistic Missiles a Milestone](https://www.nytimes.com/2026/12/27/world/europe/ukraine-ballistic-missiles.html)**（《纽约时报》，RSS 时间 2026-12-28 02:07 Asia/Shanghai）据 RSS 摘要，乌克兰称一次使用本国弹道导弹打击俄罗斯工厂的行动是一个里程碑；乌克兰一直在努力发展自己的弹道导弹，以缩小与俄罗斯的差距。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[Sudan Says Paramilitaries Launched Cross-Border Attack From Ethiopia](https://www.nytimes.com/2026/12/27/world/africa/sudan-rsf-ethiopia.html)**（《纽约时报》，RSS 时间 2026-12-28 03:34 Asia/Shanghai）据 RSS 摘要，苏丹称准军事组织快速支援部队从埃塞俄比亚境内发动跨境攻击。这次攻击发生在数周警告之后，警告涉及该组织在埃塞俄比亚边境一侧的军事集结。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[In Yemen, an Ancient Port City Girds for War](https://www.nytimes.com/2026/12/27/world/middleeast/yemen-aden-houthis.html)**（《纽约时报》，RSS 时间 2026-12-27 21:35 Asia/Shanghai）据 RSS 摘要，亚丁长期受到帝国和商人的重视；如今随着伊朗支持的胡塞武装逼近，当地居民感到不安。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**[In Shenzhen’s Electronics Bazaar, a Chinese Dream and a U.S. Headache](https://www.nytimes.com/2026/12/27/world/asia/china-russia-shenzhen-chips.html)**（《纽约时报》，RSS 时间 2026-12-27 13:01 Asia/Shanghai）据 RSS 摘要，深圳的硬件市场颂扬拼搏和白手起家，同时也是俄罗斯战争机器所需零部件可能易手的地方。正文页返回 403，本期只根据 RSS 标题与摘要改写。

**续报：[‘We have a chance to free Cuba,’ Trump says amid warnings from US lawmakers](https://www.theguardian.com/world/2026/dec/27/caribbean-countries-mediate-talks-cuba-us)**（《卫报》，首次发布 2026-12-28 03:52 Asia/Shanghai，页面更新时间 05:47 Asia/Shanghai）《卫报》援引报道说，特朗普周日在与福克斯新闻记者的电话中，把古巴的无人机和导弹说成对美国的直接威胁，并说「我们有机会解放古巴」。福克斯记者特雷·英斯特说，总统在约 20 分钟的通话中称古巴正在建造更多无人机和导弹，并表示对此不满。同日早些时候，加勒比共同体（Caricom）提出在古巴与美国之间斡旋，外界仍在猜测特朗普政府是否会用武力推翻古巴政府。上一期早报写过美国常驻联合国代表称古巴政权「摇摇欲坠」。关于是否会采取军事行动，目前仍是猜测。

**续报：[Bangladesh’s ousted PM Sheikh Hasina faces ‘immediate’ arrest if she returns Monday, prosecutor warns](https://www.theguardian.com/world/2026/dec/27/bangladesh-sheikh-hasina-return-immediate-arrest-prosecutor)**（《卫报》，发布 2026-12-27 15:15 Asia/Shanghai）被罢黜的孟加拉国前总理谢赫·哈西娜如果从印度流亡地回国，将立即被捕，该国首席检察官周日发出这一警告，时间是在她宣称的回国日前一天。她所属的人民联盟说，她将于周一经印度边境的贝纳波尔口岸尝试入境。首席检察官阿明努尔·伊斯兰在杰索尔对记者说，若在边境发现相关人员，将依法立即逮捕并送往达卡。孟加拉国驻新德里高级专员公署新闻部长赛义杜尔·拉赫曼则淡化这一宣布，称没有人认真对待她的回国声明。上一期早报写过她计划周一回国前夕的封路和交通中断；本期的新进展是检方警告她若回国将立即被捕，采集时仍无她已经回国的消息。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，写稿前于 2026-12-28 07:47 Asia/Shanghai（UTC+8）刷新。与 07:36 首次采集相比，有两条进入首页：[Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://www.nippon.com/en/articles/-/58275) 和 [You Can't Force People to Fix Things: An Interview with Colin Percival](https://www.saasmag.com/you-cant-force-people-to-fix-things-colin-percival-tarsnap/)。下文点数与评论数以 07:47 这次为准。本期重点整理 12 条。镜头视频 [I Built a Camera Lens That Works Like the Human Eye](https://www.youtube.com/watch?v=C0heNYbhG3s) 的原文链接已在查重档案中，只在短列表注明，不重复展开。SHA-512 论文页返回 521，该条根据标题和 HN 讨论改写；《金融时报》页面返回 403，只记标题；算术张量几何页面返回 429，只记标题。首页讨论较多的有两条线：一边是前沿实验室限制用户能用模型做什么，一边是 AI 取代工作的说法进入日常用语。

**[Pulling Up the Ladder, Locking Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/)**（[HN 讨论](https://news.ycombinator.com/item?id=51074546)，828 点，391 条评论，提交 2026-12-27 23:02 Asia/Shanghai）Josh Strange 写道，技术对他来说一直像一种均衡器：只要肯花时间，就可以弄清一件事是怎么做成的并加以复现。他认为大语言模型是最能改变局面的技术之一，但也批评少数实验室负责人正在决定什么被允许、模型可以用来做什么。他列举的例子包括：模型服务于公司利益而非用户、阻止智能体访问某些服务、不让模型协助创建另一个模型，以及妨碍用户查找或修复自己代码中的缺陷。他把这称为「抽掉梯子」，并担心以安全为名的限制会扩大有能力者与无能力者之间的差距。这是作者的评论，不是对实验室政策的完整核对。

**[Filling arbitrary shapes with non-overlapping procedural floral patterns](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/)**（[HN 讨论](https://news.ycombinator.com/item?id=51065904)，580 点，45 条评论，提交 2026-12-27 04:01 Asia/Shanghai）MIT Media Lab 的项目介绍一种算法，用相互衔接、程序生成的花卉图案填充任意形状，并提到在字体设计中的应用。作者概括装饰图案常见的三个特点：元素分布较均匀、主要元素铺在平面上且很少重叠、图案能按需要填进任意形状的区域。做法从用泊松盘采样生成较均匀的锚点开始，再放置叶子和花朵等元素。

**[New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595)**（[HN 讨论](https://news.ycombinator.com/item?id=51072633)，524 点，165 条评论，提交 2026-12-27 19:10 Asia/Shanghai）论文页本次返回 521，本期不转述论文正文。HN 讨论中有评论指出，完整的 80 步 SHA-512 尚未被攻破，但近两年进展很快：碰撞攻击已可实际做到 38 步，而 2024 年是 28 步；找到 38 步碰撞的代价在过去一年从 2^99 降到 2^53.58，约合 1,479 个 V100 小时。评论还说，论文认为这些方法也适用于 38 至 39 步的 SHA-256。这些是讨论中的概括，不是本期对论文的独立核验。

**[Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://www.nippon.com/en/articles/-/58275)**（[HN 讨论](https://news.ycombinator.com/item?id=51072023)，488 点，246 条评论，提交 2026-12-27 17:16 Asia/Shanghai）Nippon.com 报道，日本辞书出版社三省堂把「ギュられる」（gyurareru）选为 2026 年年度词之一。这个动词描述人被不断推进的 AI「奇点」挤到一边、被超过的处境。词的前半取自 singularity 第二音节的读音，后接表示被动的日语词尾。编辑给出的例句包括：即使学会编程、掌握一门谋生技能，最终也只会被 gyurareru。报道还说，评选委员会甚至讨论过辞书编辑是否也会被取代。HN 标题把它概括为因 AI 失去工作，原文的意思更接近被 AI 超过或挤掉。

**[Asahi Linux Progress Linux 7.4](https://asahilinux.org/2026/12/progress-report-7-4/)**（[HN 讨论](https://news.ycombinator.com/item?id=51072336)，436 点，179 条评论，提交 2026-12-27 18:13 Asia/Shanghai）Asahi Linux 随 Linux 7.4 发布进度报告。报告说，Yureka 提交了 M5 系列设备的初始设备树，足以启动到帧缓冲中的企鹅图案；Michael Reeves 提交了 M3 系列芯片的 CPU 工作点信息，这对能耗感知调度和频率控制很重要。扬声器方面，团队此前把硬件采样率锁定在 48 kHz 以贴近 macOS，但播放其他采样率时会产生不必要的重采样。他们后来为扬声器启用了最高 96 kHz、为耳机孔启用了最高 192 kHz 的播放支持，多数支持机型上运行正常，并降低了 CPU 占用、改善了音质和延迟。

**[JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/)**（[HN 讨论](https://news.ycombinator.com/item?id=51075712)，416 点，82 条评论，提交 2026-12-28 00:51 Asia/Shanghai）这是系列文章的第一部分，讨论如何在通用 GPU 上解析 JSON。作者说，动机是分享算法，并在本地尝试让解析器在吞吐和能效上超过 simdjson。文章用一个例子说明难点：文档里的两个逗号看起来一样，但只有后一个分隔值，线程必须知道此前是否处在字符串内部。作者的思路是把这类看似必须顺序处理的问题，改写成映射、幺半群和前缀扫描等并行原语。

**[Ask HN: What is your favorite deep, elegant, or beautiful explanation?](https://news.ycombinator.com/item?id=51073273)**（[HN 讨论](https://news.ycombinator.com/item?id=51073273)，344 点，362 条评论，提交 2026-12-27 20:48 Asia/Shanghai）这是一条提问帖，请读者分享自己觉得深刻、优雅或漂亮的解释。靠前的回复之一把磁性解释为狭义相对论的一个结果：在运动参考系中，电场会表现出磁场的一面。也有回复指出，铁磁材料还涉及电子自旋，不能只用这一图像概括。其余回复涉及更多物理和数学解释，本期不逐条转述。

**[Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share)**（[HN 讨论](https://news.ycombinator.com/item?id=51073598)，332 点，261 条评论，提交 2026-12-27 21:29 Asia/Shanghai）Epoch AI 估计，2026 年英伟达 AI 芯片使用了全球极紫外（EUV）光刻产能的 6% 至 9%，2023 年约为 1%。EUV 设备目前只有荷兰 ASML 生产，用于大规模印刷先进芯片最精细的结构。他们按晶圆每次通过 EUV 设备曝光一层电路来计数，估计制造这些芯片所需的曝光次数从 2023 年约 70 万次增至 2026 年约 1300 万次。约 60% 的增长来自高带宽内存，因为新芯片搭载更多 HBM，且 HBM 越来越多地使用 EUV。同期全球 EUV 产能大约翻了一番。这些是 Epoch AI 的估计。

**[I spent 4 days trying to fake a human mouse](https://sylvestre.dev/blog/human-mouse-movement)**（[HN 讨论](https://news.ycombinator.com/item?id=51035710)，332 点，96 条评论，提交 2026-12-24 18:27 Asia/Shanghai）作者写道，自己想自动化一个网站，却发现同一浏览器、同一页面、同一按钮，由人点击可以通过，由代码点击则被拦截。他花了四天查看移动轨迹、速度，以及浏览器实际发给页面的事件。页面能看到的只是带时间戳和坐标的鼠标事件，而不是手的动作本身。本期只概括这一观察，不转述具体绕过方法。

**[He was one of the world’s most wanted men, so he bought a west African country](https://pulitzercenter.org/stories/he-was-one-worlds-most-wanted-men-so-he-bought-west-african-country)**（[HN 讨论](https://news.ycombinator.com/item?id=51072509)，280 点，139 条评论，提交 2026-12-27 18:48 Asia/Shanghai）普利策中心这篇报道讲述荷兰籍男子 Jos Leijdekkers 如何把塞拉利昂变成便于毒品交易的地方。报道说，过去十年西非成为拉美可卡因进入其他市场的重要通道。文中写道，当地一度流传他是名叫 Omar Sheriff 的土耳其投资者，并描述他在弗里敦一带的排场、对渔民的现金和物资分发，以及与官员的往来。这是调查报道的叙述，本期只作摘要。

**[Meta-review identifies what works and what doesn't, to reduce crime and violence](https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and)**（[HN 讨论](https://news.ycombinator.com/item?id=51070087)，219 点，429 条评论，提交 2026-12-27 11:47 Asia/Shanghai）马里兰大学介绍一项发表于 Campbell Systematic Reviews 的元综述，综合 169 篇系统综述。作者把证据分成 58 类干预，并用 GEAR 体系评分。11 类获得最高的「高正向」评级，包括认知行为干预、失序警务与行人拦截、分流项目、药物和酒精治疗、早期预防、家庭治疗、热点警务、心理健康治疗、多系统治疗、问题导向警务和恢复性司法。介绍特别提醒，行人拦截虽在列，但底层综述发现被拦截者对警察的态度更负面，因此很难推荐它优于伤害更小的做法。单纯惩罚往往无效。

**[Dav1d 1.6.0 Concorde](https://jbkempf.com/blog/2026/dav1d-1.6.0/)**（[HN 讨论](https://news.ycombinator.com/item?id=51071146)，255 点，51 条评论，提交 2026-12-27 14:48 Asia/Shanghai）Jean-Baptiste Kempf 介绍 AV1 解码器 dav1d 1.6.0。这一系列主要改的是 C 代码，而不是汇编。1.5.5 中，线程每取走一个任务就会唤醒另一个线程，后者常常拿锁、发现队列为空再睡回去；线程很多时，大量时间耗在争同一把锁。1.6.0 把调度改成基本无锁：只在确有工作时唤醒线程，待处理任务放在无锁栈中，并去掉每帧一把的互斥锁。

其余首页条目：

- [Tinyapps.org: catalog of <1.44MB software for Windows and Mac](https://tinyapps.org/)（[HN 讨论](https://news.ycombinator.com/item?id=51073734)，300 点，56 条评论）：小型软件目录，站点说明它现在也作为不定期技术博客和资料库。
- [New stool test detects 90% of colorectal cancer cases](https://www.sciencedaily.com/releases/2026/12/261220230524.htm)（[HN 讨论](https://news.ycombinator.com/item?id=51076855)，210 点，79 条评论）：日内瓦大学用机器学习分析粪便样本中的肠道细菌差异，报道称检出 90% 的结直肠癌病例。
- [Model_Citizens: 40th Chaos Communication Congress](https://events.ccc.de/congress/2026/infos/startpage.html)（[HN 讨论](https://news.ycombinator.com/item?id=51074580)，204 点，98 条评论）：第 40 届混沌通信大会的介绍页，主题为 Model_Citizens。
- [You Can't Force People to Fix Things: An Interview with Colin Percival](https://www.saasmag.com/you-cant-force-people-to-fix-things-colin-percival-tarsnap/)（[HN 讨论](https://news.ycombinator.com/item?id=51035138)，167 点，81 条评论）：Tarsnap 创始人谈研究者披露漏洞之后的责任、协调披露变差，以及每增加一个功能都可能成为漏洞所在。
- [AI debt insurance cost surges to record level](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de)（[HN 讨论](https://news.ycombinator.com/item?id=51077249)，143 点，75 条评论）：原文返回 403，只记标题。
- [I Built a Camera Lens That Works Like the Human Eye (video)](https://www.youtube.com/watch?v=C0heNYbhG3s)（[HN 讨论](https://news.ycombinator.com/item?id=51023882)，135 点，13 条评论）：原文链接已在查重档案中，不重复展开。
- [Windows 3.1 source code leaked](https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/)（[HN 讨论](https://news.ycombinator.com/item?id=51075782)，134 点，28 条评论）：OSnews 称，圣诞期间有人把 Windows 3.1 的源代码传到 Internet Archive，具体是 OS/2 2.x 所含的版本。
- [Tailremote, a WebRTC desktop streaming that fits on a floppy](https://github.com/LewisOrton/tailremote)（[HN 讨论](https://news.ycombinator.com/item?id=51036693)，117 点，37 条评论）：项目自称原生主机约 0.5 MB，通过 Tailscale 和局域网做低延迟远程桌面。
- [The anime girl blocking bots from websites](https://www.keyspace.blog/p/the-anime-girl-protecting-websites)（[HN 讨论](https://news.ycombinator.com/item?id=51077295)，101 点，109 条评论）：介绍用工作量证明拦截爬虫的 Anubis，并与传统验证码比较。
- [Everything I know about arithmetic tensor geometry](http://blog.sigfpe.com/2026/12/everything-i-know-about-arithmetic.html)（[HN 讨论](https://news.ycombinator.com/item?id=51045308)，91 点，26 条评论）：原文返回 429，只记标题。
- [Jucheware: The Everyday Software of North Korean IT Workers [video]](https://media.ccc.de/v/40c3-3595-jucheware-inside-the-everyday-software-of-north-korean-it-workers)（[HN 讨论](https://news.ycombinator.com/item?id=51075346)，70 点，9 条评论）：演讲介绍朝鲜 IT 工作者日常使用、并非直接用于攻击的软件。
- [Predictive store forwarding on Zen 3](https://hexrat.cc/pages/blog/2026_12_23)（[HN 讨论](https://news.ycombinator.com/item?id=51024725)，47 点，11 条评论）：讨论 Zen 3 上的预测性存储转发。
- [US AI Compute to More Than Quintuple by 2028](https://www.apollo.com/wealth/insights-news/insights/daily-spark/us-ai-compute-to-more-than-quintuple-by-2028)（[HN 讨论](https://news.ycombinator.com/item?id=51078365)，44 点，41 条评论）：Apollo 的图表文章称，预测显示到 2028 年累计交付的算力将增至五倍以上。
- [Multimedia patents: MPEG-1, MPEG-2 and MPEG-4 Visual](https://jbkempf.com/blog/2026/multimedia-patents-mpeg-1-2-4/)（[HN 讨论](https://news.ycombinator.com/item?id=51076992)，36 点，6 条评论）：梳理 2026 年这些多媒体标准的专利状况，以及最后到期的专利。
- [Everything Wrong With Anubis('s default configuration)](https://hackerdude.tech/vault/Anubis/)（[HN 讨论](https://news.ycombinator.com/item?id=51078422)，29 点，6 条评论）：批评 Anubis 默认配置的文章，与上面介绍 Anubis 的条目相关。
- [Frequency Modulation Synthesis](https://blog.spencersalazar.com/archive/frequency-modulation-synthesis/)（[HN 讨论](https://news.ycombinator.com/item?id=51042938)，26 点，0 条评论）：介绍调频合成的音乐与历史背景，以及 DX7 之前约十五年的发展。
- [The Vindication of Ernst Mach?](https://aeon.co/essays/mach-vs-planck-the-feud-over-whether-reality-exists-without-us)（[HN 讨论](https://news.ycombinator.com/item?id=51018813)，24 点，5 条评论）：讨论马赫与普朗克关于物理学是描述实在还是只描述观察的争论。
- [My framework for AI-free game dev](https://www.joelotter.com/posts/2026/12/ai-free-dev/)（[HN 讨论](https://news.ycombinator.com/item?id=51078967)）：该条在 07:36 的首页上，07:47 刷新后已不在这 30 条中，不展开。
- [MASS: Music Assistant Shelf Selector](https://beyondtheveg.co.uk/mass/)（[HN 讨论](https://news.ycombinator.com/item?id=51050428)，10 点，0 条评论）：面向 Music Assistant 的树莓派触屏书架式界面。

07:36 首页上的 [Anthropic engineer argues Claude should have conditional lethal authority](https://x.com/nicodalporto/status/2137242152950452287) 在 07:47 刷新后也不在这 30 条中。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要约在 2026-12-28 07:38 Asia/Shanghai（UTC+8）读取；使用公开连接器读取全球（WOEID 1）、美国（23424977）和日本（23424856）热榜。全球榜靠前的是日本的 [仕事納め](https://x.com/search?q=%E4%BB%95%E4%BA%8B%E7%B4%8D%E3%82%81)（约 12.4 万条），指年内最后的工作日；其后多为体育话题，如 [Chiefs](https://x.com/search?q=Chiefs)、[Ravens](https://x.com/search?q=Ravens)、[Arsenal](https://x.com/search?q=Arsenal)。[Cuba](https://x.com/search?q=Cuba) 仍在全球榜上，约 132.1 万条，但已不是首位。美国榜几乎都是橄榄球和相关人名。日本榜首位同样是「仕事納め」，并有 [最後の月曜日](https://x.com/search?q=%E6%9C%80%E5%BE%8C%E3%81%AE%E6%9C%88%E6%9B%9C%E6%97%A5)、[電車ガラガラ](https://x.com/search?q=%E9%9B%BB%E8%BB%8A%E3%82%AC%E3%83%A9%E3%82%AC%E3%83%A9) 等年末话题。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。已在前几期写过的内容不再重写：奥尔特曼呼吁设立联邦 AI 监管机构、OpenAI Skydive、OpenAI 智能体虚拟婚礼、技术领袖称奇点已经到来等，本期不展开。

**续报：[‘We have a chance to free Cuba,’ Trump says amid warnings from US lawmakers](https://www.theguardian.com/world/2026/dec/27/caribbean-countries-mediate-talks-cuba-us)** 全球热榜上的 Cuba 与上文国际新闻中的续报是同一事件，这里不重复展开。

**[Growing Fatigue with AI-Generated Images and Videos on X](https://x.com/i/trending/2137193399375511894)**（更新 2026-12-28 05:25 Asia/Shanghai）平台摘要说，X 上越来越多人把 AI 生成的图像和视频称为低质量的「slop」，认为它只是模仿而缺少原创。摘要援引贝恩公司的说法：53% 的美国年轻成年人现在回避这类内容，去年为 43%。也有人认为 AI 加快了重复性工作。这些比例是平台摘要的转述。12 月 13 日早报写过对广告和艺术中 AI「slop」的不满，本期摘要补充了回避比例的变化，作为相关讨论记录。

**[Fanfic Writers Clash Over AI Stories on AO3](https://x.com/i/trending/2137273971011895603)**（更新 2026-12-28 06:18 Asia/Shanghai）平台摘要说，一名新手询问同人写作建议，引发关于 AI 生成作品的争论。摘要称，AO3 在反垃圾规则下允许 AI 辅助作品，但检测工具也带来指控、骚扰和误伤。争论的焦点是未披露的 AI 使用是否挤占人工写作。

**[Kawasaki CEO Questions Humanoid Robots for Factory Work](https://x.com/i/trending/2137179801404448978)**（更新 2026-12-27 21:39 Asia/Shanghai）平台摘要说，川崎重工首席执行官桥本康彦对《金融时报》表示，通用人形机器人可能样样通、样样松，不适合以重复动作为主的大规模产线。摘要称，该公司更侧重专用设计，例如能爬上船体外壳进行焊接和涂装的四足机器，而其人形机器人 Kaleido 更适合灾害应对和多样维护。这是平台对访谈的概括。

**[Blender Pro Quits Over AI, Sparking 3D Future Debate](https://x.com/i/trending/2137269407298764895)**（更新 2026-12-28 03:35 Asia/Shanghai）平台摘要说，一名 Blender 专业人士因 AI 离职，引发三维创作前景的争论。摘要提到，2026 年 12 月一项覆盖 6400 多名用户的 Blender 调查显示社区意见分裂，42% 的人对 AI 不感兴趣。这些数字是平台摘要的说法。

**[Elon Musk Predicts Superintelligence by 2027 as Markets Hit 50% Odds](https://x.com/i/trending/2136895119387169032)**（更新 2026-12-27 06:24 Asia/Shanghai）平台摘要说，马斯克预测数字超级智能可能在 2027 年出现；Kalshi 上「2028 年 1 月 1 日前实现 AGI」的市场达到 50%，Polymarket 上也有类似定价。摘要还提到市场份额和芯片需求等数字，均是平台转述，本期不当作已核实的市场数据。

**[Blood Programming Language Fuels Developer Experiments](https://x.com/i/trending/2136639194910871673)**（更新 2026-12-28 06:51 Asia/Shanghai）平台摘要介绍仍处预览阶段的 Blood 语言：在没有垃圾回收的情况下提供内存安全，用效果系统声明所需能力，并可编译到原生代码或 WebAssembly。摘要列举了基于它的建模工具、浏览器和框架演示，同时提醒预览阶段可能有不兼容变更。这些性能比较是平台摘要的说法。

## 6. 微博热搜

微博热搜来自 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch)，写稿前于 2026-12-28 07:47 Asia/Shanghai（UTC+8）刷新。置顶政务话题为 [#总书记强调病树该拔就拔该伐就伐#](https://s.weibo.com/weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%BC%BA%E8%B0%83%E7%97%85%E6%A0%91%E8%AF%A5%E6%8B%94%E5%B0%B1%E6%8B%94%E8%AF%A5%E4%BC%90%E5%B0%B1%E4%BC%90%23)。刷新后榜上出现广告位「张靓颖新专大结果来了」，不作为自然热搜展开。07:36 首次采集时的广告位「别拿孩子的脸填补大人的焦虑」在刷新后已不在列表中。微博搜索页返回访客验证，话题背景用媒体报道核对。

**[16岁女生持刀伤人被抓](https://s.weibo.com/weibo?q=16%E5%B2%81%E5%A5%B3%E7%94%9F%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E8%A2%AB%E6%8A%93)**（热搜第 1，约 99.4 万）与 **[警方通报漫展伤人事件](https://s.weibo.com/weibo?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E6%BC%AB%E5%B1%95%E4%BC%A4%E4%BA%BA%E4%BA%8B%E4%BB%B6)**（约 10.3 万）是同一事件。[澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34798733) 转述上海市公安局青浦分局 12 月 27 日通报：当日 16 时许，国家会展中心一展台有人被划伤，民警当场控制嫌疑人周某（女，16 岁）。初步调查称，来沪观展的周某因索要动漫周边未果，与展商工作人员侯某发生争执，后用随身携带的美工刻刀将其头面部表皮划伤；伤者已送医，无大碍。案件正在进一步办理。

**[现售L3架构车无法OTA升级至L3](https://s.weibo.com/weibo?q=%E7%8E%B0%E5%94%AEL3%E6%9E%B6%E6%9E%84%E8%BD%A6%E6%97%A0%E6%B3%95OTA%E5%8D%87%E7%BA%A7%E8%87%B3L3)**（约 20.6 万）与 **[比亚迪智能化发布会](https://s.weibo.com/weibo?q=%E6%AF%94%E4%BA%9A%E8%BF%AA%E6%99%BA%E8%83%BD%E5%8C%96%E5%8F%91%E5%B8%83%E4%BC%9A)**（约 8.1 万）相关。[新浪科技](https://finance.sina.com.cn/tech/digi/2026-12-27/doc-inkfques5821286.shtml) 转述 IT 之家：比亚迪集团高级副总裁杨冬生在 12 月 27 日智能化发布会上表示，面向消费者的 L3 功能落地仍需等待法规和配套完善；当下销售的 L3 架构车型尚未获得相关公告，未来也不能通过 OTA 升级获得 L3 功能。他提到智能网联汽车自动驾驶系统安全要求将于 2027 年 7 月 1 日实施，并预计到 2028 年公告准入、上牌和通行等配套才可能全面准备到位。同日发布会还发布天神之眼 C 城市领航（视觉版），并宣布分批 OTA，[新浪科技另一篇报道](https://finance.sina.com.cn/tech/discovery/2026-12-27/doc-inkfques5804690.shtml) 称升级从 12 月 27 日起分三批推送。

**[美国或对古巴进行特种突袭](https://s.weibo.com/weibo?q=%E7%BE%8E%E5%9B%BD%E6%88%96%E5%AF%B9%E5%8F%A4%E5%B7%B4%E8%BF%9B%E8%A1%8C%E7%89%B9%E7%A7%8D%E7%AA%81%E8%A2%AD)**（约 15.4 万）话题本身带有「或」字，属于在流传的判断，不当成已经发生的事实。新华社此前援引美国媒体报道，美国正加紧对古巴施压，但官员称目前不太可能重演针对委内瑞拉的突袭抓捕。上文《卫报》报道特朗普周日说「我们有机会解放古巴」，同样没有宣布已经采取军事行动。

**[字节挖来的谷歌三王牌全走了](https://s.weibo.com/weibo?q=%E5%AD%97%E8%8A%82%E6%8C%96%E6%9D%A5%E7%9A%84%E8%B0%B7%E6%AD%8C%E4%B8%89%E7%8E%8B%E7%89%8C%E5%85%A8%E8%B5%B0%E4%BA%86)**（约 7.9 万）[联合早报](https://www.zaobao.com.sg/news/china/story20261225-10204999) 12 月 25 日综合报道，多名消息人士称字节跳动大模型团队 Seed 基础研究负责人、前谷歌 DeepMind 研究副总裁吴永辉即将离职并返回硅谷；字节跳动尚未公开回应。热搜标题说「三王牌全走了」，本期能核对到的公开报道主要是吴永辉据报将离职，其余两人是否已经离开，标题本身不能当作已核实事实。

**[税务总局回应个税APP更名](https://s.weibo.com/weibo?q=%E7%A8%8E%E5%8A%A1%E6%80%BB%E5%B1%80%E5%9B%9E%E5%BA%94%E4%B8%AA%E7%A8%8EAPP%E6%9B%B4%E5%90%8D)**（约 8.1 万）[北京晚报经新浪财经转载](https://cj.sina.com.cn/article/norm_detail?url=https%3A%2F%2Ffinance.sina.com.cn%2Fjjxw%2F2026-12-27%2Fdoc-inkfques5846138.shtml&finpagefr=w_110) 的税务总局回应称，「个人税费」不是新的 App，而是大家常用的「个人所得税」App 只做了名字和标识更新。回应说，办税功能、办理流程和登录方式均不变，历史记录完整保留；12366 热线号码也不变。

**[多地官宣不办跨年](https://s.weibo.com/weibo?q=%E5%A4%9A%E5%9C%B0%E5%AE%98%E5%AE%A3%E4%B8%8D%E5%8A%9E%E8%B7%A8%E5%B9%B4)**（约 8.0 万）[联合早报](https://www.zaobao.com.sg/news/china/story20261225-10205011) 12 月 25 日报道，广州北京路、泉州钟楼区域、西安城墙区域和开封鼓楼广场等地发布提示或通告，称不组织相关大型群众性活动，并提到交通或治安管控。热搜把这些地方安排概括为「不办跨年」，具体范围以各地通告为准。

**[A股3600点失守](https://s.weibo.com/weibo?q=A%E8%82%A13600%E7%82%B9%E5%A4%B1%E5%AE%88)**（约 7.9 万）与本期金融栏一致：最近一个交易日 12 月 25 日，上证指数收于 3,557.74，低于 3600 点。今天开盘前没有新的收盘读数。

**[蒙古国白灾黄羊跳围栏涌入内蒙](https://s.weibo.com/weibo?q=%E8%92%99%E5%8F%A4%E5%9B%BD%E7%99%BD%E7%81%BE%E9%BB%84%E7%BE%8A%E8%B7%B3%E5%9B%B4%E6%A0%8F%E6%B6%8C%E5%85%A5%E5%86%85%E8%92%99)**（约 15.6 万）公开报道提到蒙古国今冬面临白灾风险，例如 12 月 10 日有通报称约 46% 的国土面临较高或极高白灾风险。本期没有打开能够核对「黄羊跳围栏涌入内蒙古」这一具体说法的报道，因此只记录话题在榜，不把它写成已核实事实。

**[我国多领域突破纪录](https://s.weibo.com/weibo?q=%E6%88%91%E5%9B%BD%E5%A4%9A%E9%A2%86%E5%9F%9F%E7%AA%81%E7%A0%B4%E7%BA%AA%E5%BD%95)**（约 57.2 万）是概括性标题。年终报道中有「这些纪录被刷新」一类综述，但本期没有把某一条具体纪录与这个热搜标题一一对应，故不展开数字。

**[有了AI后最大的受益人出现了](https://s.weibo.com/weibo?q=%E6%9C%89%E4%BA%86AI%E5%90%8E%E6%9C%80%E5%A4%A7%E7%9A%84%E5%8F%97%E7%9B%8A%E4%BA%BA%E5%87%BA%E7%8E%B0%E4%BA%86)**（约 15.5 万）是观点型话题，检索到的多为自媒体评论，本期不把它当作调查结论。

速览（偏娱乐或生活）：梁靖崑趴下给王楚钦让位、长大后才懂老师看我们的眼神、我一会会会会会计的小李、杨超越春晚 小品、华山负债80亿门票钱不归自己、曝内娱大部分明星都接不到剧本、李宇春也是苹果充电线受害者、王楚钦抱梁靖崑家二儿子、在北京上班一年从全妆到洗脸。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析最新节目，并检查了各频道的直播页和播客播放列表，频道页采集约在 07:38 Asia/Shanghai（UTC+8），播放列表约在 07:40。名单内近 7–10 天的节目都已在查重档案中：Latent Space 与 Goodfire 首席技术官的一期（1 天前，上一期已写），All-In 与 Hugging Face 首席执行官的一期（3 天前），Dwarkesh Patel 与 Sergey Levine、No Priors 与黄仁勋、a16z 与 Gemini 后训练负责人、Lenny's Podcast 创作者经济一期、Y Combinator 的 Xendit 一期（均为 5 天前），Latent Space 与 Greptile 首席执行官的一期（3 天前），Latent Space 的 YC 合伙人一期、a16z 的前 Roblox 首席产品官一期（6 天前），Lex Fridman 第 507 期（7 天前），All-In 8 天前的一期，Latent Space 的 Atlassian 首席执行官一期（9 天前），以及 No Priors 年终一期、a16z 的 Blue Owl 一期（10 天前），均已写过，不再重写。The Pragmatic Engineer 最新一期为 11 天前，Acquired 最新一期 LEGO 为两周前，也都已写过。Y Combinator 视频页上另有一条 13 分 30 秒的产品介绍，时长不足约 15 分钟，不列入。

本期在名单内没有找到此前未写过、同时符合「近约 7–10 天」和「时长约 15 分钟以上」要求的新访谈或长对谈，因此本节不新增节目，少于通常的四至六条，不用已写过的视频凑数。

## 8. 本月阅读与今日书摘

今天是星期一。仓库里的阅读计划只覆盖 2026 年 11 月《人月神话》的工作日分期，没有把 12 月 28 日列为某一期书摘。

本期再次检查（git pull 后仓库仍为 402cb7b，docs/ 下没有新增文件），仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期一开盘前的早报仍沿用上周五的官方读数：黄金较上一期早报下降约 0.33%；市场化参考汇率较上一期早报小幅上升；官方中间价仍是 12 月 25 日的 6.7004；A 股最近一个交易日 12 月 25 日收盘下跌，上证跌约 0.72%，深成指跌约 1.60%。北京早晨气温 −2.0℃，比昨天明显回暖，今天白天晴、最高 5℃，12 月 31 日夜间最低气温预报为 −10℃。本地方面，海淀区没有新的本地报道；昌平区写了流村镇联合执法、流村镇志愿服务、霍家营社区志愿者陈林月和兴寿镇公益金项目 4 条。国际新闻里，塞尔维亚学生运动宣布赢得总统选举，玻利维亚热浪和喜马拉雅大雪造成人员死亡，喀麦隆体育场踩踏造成二十多人死亡，巴黎 BHV 百货在经营 170 年后关闭；真主党确认指挥官死亡并举行葬礼，贝鲁特航班提前恢复，哈西娜若周一回国将面临立即逮捕的警告。技术圈里，HN 首页最热的讨论是前沿实验室是否在抽掉后来者的梯子；日本年度词 gyurareru 描述被 AI 超过的处境。微博上，上海漫展伤人案的警方通报居前，比亚迪称在售 L3 架构车不能靠 OTA 升级到 L3。油管名单内近几天的长访谈都已写过，本期没有新节目。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
