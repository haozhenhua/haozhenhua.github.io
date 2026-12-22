---
layout: post
title: "早报 · 2026-12-23"
date: 2026-12-23 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-23 07:37:30 Asia/Shanghai (UTC+8)"
permalink: /2026/12/23/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 23 日（星期三）的定时早报。金融市场和北京市区天气首次采集约在 07:29 Asia/Shanghai（UTC+8），写稿前约 07:37 又刷新了一次，金融与天气数值以 07:37 这次刷新为准；国际 RSS、Hacker News、微博热搜和海淀区、昌平区本地新闻列表约在 07:29，海淀区要闻和昌平快讯列表在 07:37 又核对了一次；油管频道页、X 热榜和平台新闻摘要约在 07:31–07:32。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。BBC 中文 RSS 请求简体版地址后被重定向到繁体版，本期 BBC 中文条目标题按繁体原文保留。《卫报》World RSS 用 curl 请求时返回 403，改用其他抓取方式读取后成功；《纽约时报》正文页返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。中国气象局天气接口 07:29 首次采集成功，07:37 不带浏览器 User-Agent 刷新时返回 403，带桌面浏览器 User-Agent 重新请求后成功，天气数值取 07:37 这次结果。东方财富行情接口 07:29 首次采集成功，07:37 刷新时返回 502；A 股读数以腾讯财经为准，并与新浪财经及首次采集的东方财富核对，价格一致，涨跌幅上新浪显示上证为 −0.59%，腾讯和东方财富为 −0.58%，差异来自四舍五入。微博接口本次按模板要求带上请求头后返回成功；微博话题背景用媒体报道的网页搜索结果核对。油管视频页用 curl 请求时多次返回 429 或「Sign in to confirm you're not a bot」，改用其他抓取方式打开同一视频页后取得发布时间、时长和官方简介。今天是星期三，写稿时尚在 09:15 中间价公布和 09:30 A 股开盘之前：上证指数与深证成指采用最近一个交易日 12 月 22 日（星期二）的收盘价；人民币中间价采用上一发布日 12 月 22 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期三，写稿时当日官方中间价尚未公布、A 股尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,607.09 美元/盎司 | 较上一期早报（2026-12-22 07:35:29 Asia/Shanghai (UTC+8)）−19.13（−0.53%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3607.090088，报价单位为美元/盎司；上一期早报入库的同源读数为 3,626.22。接口 updatedAt 为 2026-12-22T23:37:07Z（合 2026-12-23 07:37:07 Asia/Shanghai）。07:29 首次采集时为 3,607.72。 | 采集 2026-12-23 07:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7060 | 较上一发布日（2026-12-21）的 6.7083 下调 0.0023 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 22 日（星期二）已公布的中间价；采集时尚未到 12 月 23 日 09:15 的公布时间。同批返回的上一发布日为 12 月 21 日的 6.7083，再上一发布日 12 月 18 日为 6.7060。上一期早报采用的是 12 月 21 日的 6.7083。 | 采集 2026-12-23 07:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.712050 | 较上一期早报（2026-12-22 07:35:29 Asia/Shanghai (UTC+8)）+0.003661（+0.055%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Tue, 22 Dec 2026 00:02:31 +0000（合 2026-12-22 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Wed, 23 Dec 2026 00:35:41 +0000（合 2026-12-23 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 22 日这次日更。上一期早报入库的市场化参考汇率为 6.708389，其接口更新时间为 2026-12-21 08:02:31 Asia/Shanghai。 | 采集 2026-12-23 07:37 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,603.06 | 较昨收 3,624.26 −21.20（−0.58%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 22 日（星期二）收盘价，开盘 3,620.39，最高 3,627.82，最低 3,595.26，行情时间戳 20261222161427。采集时尚未开盘，本期采用最近一个交易日（12 月 22 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,603.0574、−21.2039、−0.59%（四舍五入差异），[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18,f124) 07:29 首次采集为 3,603.06、−21.20、−0.58%，价格一致。 | 采集 2026-12-23 07:37 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,621.37 | 较昨收 10,833.03 −211.66（−1.95%） | 同一组腾讯财经接口，12 月 22 日收盘价，开盘 10,810.58，最高 10,871.72，最低 10,620.22，行情时间戳 20261222161445。新浪财经交叉核对为 10,621.37、−211.662、−1.95%，东方财富首次采集为 10,621.37、−211.66、−1.95%，一致。 | 采集时间同上 |

黄金较上一期早报下跌约 0.53%，连续两期回落，但跌幅小于上一期的约 1.14%；本栏只记录读数，不对涨跌原因作判断。市场化参考汇率较上一期早报高 0.003661，人民币对美元的市场化参考价小幅走弱。官方中间价为 12 月 22 日的 6.7060，较上一发布日 12 月 21 日下调 0.0023；两者口径和日期不同，不宜直接比较。A 股 12 月 22 日收盘双双下跌：上证下跌约 0.58%，深成指下跌约 1.95%，深成指跌幅明显更大。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 07:29 请求成功，07:37 不带浏览器 User-Agent 刷新时返回 403，带桌面浏览器 User-Agent 重新请求后成功，本期数值取 07:37 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/23 07:25）：气温 −6.3℃，体感 −9.5℃，东北风、微风、风速 1.0 米/秒，湿度 72%，气压 1025.0 百帕，降水量 0.0。采集时间为 2026-12-23 07:37 Asia/Shanghai（UTC+8）。07:29 首次采集时（源站 lastUpdate 2026/12/23 07:15）气温 −6.3℃，体感 −9.9℃，东北风、微风、风速 1.6 米/秒，湿度 73%。预警列表本期为空。

**今日（12 月 23 日，星期三）预报：** 白天多云，最高 6℃，北风微风；夜间阴，最低 −4℃，北风微风。

**未来 2–3 天展望：**

- 12 月 24 日：白天阴，最高 0℃，北风微风；夜间多云，最低 −6℃，北风 3~4 级。
- 12 月 25 日：白天晴，最高 −1℃，北风 3~4 级；夜间晴，最低 −9℃，西北风微风。
- 12 月 26 日：白天晴，最高 −1℃，西风微风；夜间多云，最低 −10℃，西南风微风。

早晨实况 −6.3℃，比昨天同一时段的 −8.0℃ 高约 1.7℃。今天白天多云、最高 6℃，是这几天里最暖的一天；之后三天白天最高气温降到 0℃ 到 −1℃，12 月 26 日夜间最低 −10℃，12 月 24 日夜间和 25 日白天有北风 3~4 级。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。截至本期 07:37 的核对，海淀区要闻、政务动态、部门动态、街镇动态和通知公告列表都没有出现 12 月 22 日或 23 日的新稿，最新稿件仍是 12 月 21 日的两篇，已在上一期写过，因此本期海淀区没有新条目。昌平区各列表出现了 12 月 21 日和 12 月 22 日的多篇新稿；12 月 21 日的昌平快讯稿此前各期没有写过，本期补记其中较有分量的几条。昌平区 12 月 22 日的空气质量日报属于区生态环境局口径，不作为本地新闻条目；各类公告本期不列入。

#### 海淀区

本期海淀区官方列表没有新的本地报道，暂无新条目。

#### 昌平区

**[2026年第二届大学生AI数字广告创新成果发布会举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122210020834245/index.html)**（北京昌平 APP，2026-12-22 10:17）12 月 21 日，「智创美好·点亮未来」2026 年第二届大学生 AI 数字广告创新成果发布会在北京国家数字广告产业园试点昌平科教孵化分园举办。现场发布了《2026年北京数智广告人才发展报告》，为首批优秀作品代表、指导教师等颁发证书，首批 5 名大学生 OPC 创业者亮相；活动围绕全民阅读、消费者权益保护以及属地文旅和企业品牌宣传等方向，共评出 80 组优秀创意作品。报道称，该科教孵化分园今年 7 月揭牌，已联动京津冀 12 所高校，开展 16 期品牌实训工作坊、40 余场数字广告专项培训，覆盖师生一万余人。

**[一张图破解“最后500米”堵点！回龙观街道54个小区有了消防通道“导航图”](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122208382142387/index.html)**（北京昌平 APP，2026-12-22 08:53）针对消防车到了小区门口找不到最优入口、进院后难以快速定位起火楼栋的问题，回龙观街道组织各社区联合物业实地踏勘，为 54 个独立小区逐一绘制《社区消防通道示意图》，并建立「站队联动、图纸引路、向导接应、前置清障」的协同处置机制。街道统筹 29 个社区、3 个社区工作组及各物业微型消防站完成绘图，并联合二拨子小型消防站做路线核验和联勤磨合；火情报警后，社区安排联络人和向导接应，物业前置清理通道沿线的车辆和杂物。

**[昌平“银龄善治”乡村治理模式在全国党建引领乡村治理经验交流活动分享](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026122209514461045/index.html)**（区农业农村局，2026-12-22 09:48）近日在重庆市涪陵区举办的党建引领乡村治理经验交流活动上，昌平区「银龄善治」创新实践作为北京市典型代表作了分享。该模式以党建引领，调动村内老年人参与乡村事务，缓解乡村治理力量少、邻里调解难、乡风培育弱等问题；报道称相关经验已在北京延庆、山西吕梁、吉林梅河口等地推广，目前已初步入选 2026 年度「全国党建引领乡村治理典型案例」。

**[北京大学冰球馆开工奠基仪式在昌平举行](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122108490981983/index.html)**（北京昌平 APP，2026-12-21 09:04）12 月 20 日，北京大学冰球馆开工奠基仪式在马池口镇北大新燕园校区举行，白俄罗斯第一副总理斯诺普科夫视频致辞。北大方面称，冰球馆建设是中白高等教育合作的新成果，也是北大新燕园校区建设的进展；昌平区委书记甘靖中表示，区里将推进北大新燕园校区、冰球馆以及北大马池口全重基地实验室入驻等工作。据介绍，冰球馆以「冰灯笼」为设计意象，建成后可用于专业冰球赛事、篮球运动和校园大型典礼。

**[北京昌平七个百亿级新兴产业集群加速崛起](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122109534822004/index.html)**（北京昌平 APP，2026-12-21 10:09，内容来源标注为北京昌平微信公众号、新华社）报道称，随着北京合成生物制造中试示范基地即将投用，2027 年昌平区合成生物制造产业收入有望达到 120 亿元，并与机器人、医疗器械、美丽健康、氢能、新型储能、能源互联网形成七个百亿级新兴产业集群。报道还提到，昌平目前有 41 所高校、66 个在建和建成的全国重点实验室，全区集聚机器人相关企业 212 家，机器人全链条产业规模约占全市四成。12 月 19 日早报写过「昌平合成生物制造产业收入，今年破百亿！」，本条是覆盖多个产业集群的综合报道，其中的预测数字是报道中的说法。

## 3. 全球头条

《卫报》World RSS 用 curl 请求时返回 403，改用其他抓取方式读取后成功，本期列入；《纽约时报》正文页返回 403，只根据 RSS 标题与摘要改写。路透社、美联社本期不可用。此前已写过的美国 AI 芯片出口管制法案、OpenAI 内部智能体实验、新疆 MERS 病例、扎波罗热遇袭、加沙遇袭等不再重写；塞尔维亚弹药厂爆炸调查和扎波罗热的桥梁遇袭有新进展，以续报记录。Starship 第 16 次飞行的发射页昨天在 HN 短列表中出现过，今天上级飞船也被发射塔接住，作为新进展写入。

**[SpaceX makes historic double catch of Starship rocket](https://www.bbc.co.uk/news/videos/cq988yn96773o)**（BBC，RSS 时间 2026-12-23 04:13 Asia/Shanghai）BBC 视频报道称，Starship 第 16 次飞行的上级飞船被发射塔接住，这是首次同时回收轨道级火箭的两级。《卫报》[SpaceX’s Starship fully caught upon Earth re-entry for first time: ‘It could not have been more perfect’](https://www.theguardian.com/science/2026/dec/22/spacex-starship-full-capture) 也作了报道。详见下文 HN 一节的「Starship Caught」。

**续报：[Serbia blast death toll rises to 20 as Russia continues to deny involvement](https://www.bbc.co.uk/news/articles/cm5yy961lk41o)**（BBC，发布 2026-12-22 12:57 GMT，合 2026-12-22 20:57 Asia/Shanghai）塞尔维亚代理内政部长达契奇表示，12 月 12 日贝尔格莱德西南巴里奇 Prva Iskra 弹药厂爆炸的死亡人数升至 20 人：又有一人在医院去世，另有三人被确认为遇难者。塞尔维亚当局没有排除蓄意破坏，俄罗斯则坚决否认美国方面关于俄方参与的说法，克里姆林宫发言人佩斯科夫称相关指控「完全没有根据」。BBC 提到，《纽约时报》援引未具名官员称，美国情报部门认为俄军情报机构格鲁乌在幕后。《纽约时报》[Drones Appear to Have Ignited Serbian Arms Plant on Russian Orders](https://www.nytimes.com/2026/12/22/world/europe/serbia-explosions-russia-drones.html) 据 RSS 摘要说，西方情报官员认为爆炸似乎是莫斯科在欧洲破坏行动的一部分；正文页 403，细节未能核对。上一期早报续报过欧洲调查团队抵达塞尔维亚，本条是死亡人数上升和俄方否认的后续。

**[New Israeli PM Eisenkot meets Trump for first time, with Iran high on agenda](https://www.bbc.co.uk/news/articles/cmn003y2p407o)**（BBC，发布 2026-12-22 12:11 GMT，合 2026-12-23 04:11 Asia/Shanghai）以色列新总理艾森科特在上台 12 天后首次与特朗普会面，地点在佛罗里达的海湖庄园。BBC 称，在中东局势紧张、可能再次打击伊朗的背景下，和特朗普一样，艾森科特似乎不如前任内塔尼亚胡那样急于恢复攻击，但他此前表示对伊朗的总体政策不会改变，并说「伊朗绝不能拥有核武器」。双方预计还会讨论如何推进特朗普的加沙 20 点和平计划；艾森科特此前坚持，哈马斯解除武装之前不能开始重建，并排除在可预见的未来撤军。艾森科特上任后面临暴力的反政府抗议和脆弱的少数派政府。《纽约时报》[On Israeli Streets and U.S. Media, Netanyahu Pushes to Topple New Government](https://www.nytimes.com/2026/12/22/world/middleeast/netanyahu-undermine-eisenkot-government.html) 据 RSS 摘要说，内塔尼亚胡在继任者与特朗普会面前，把反对新政府的活动带到了美国媒体上。

**续报：[Russia and Ukraine step up attacks on bridges ahead of first Christmas ceasefire](https://www.bbc.co.uk/news/articles/cre33wvjq8qno)**（BBC，发布 2026-12-22 15:18 GMT，合 2026-12-22 23:18 Asia/Shanghai）在第一次为期 48 小时的圣诞停火于 12 月 24 日夜间开始之前，俄乌双方都加强了对桥梁的攻击。俄方任命的地方官员萨尔多说，连接俄占乌克兰本土与克里米亚的一座桥遭 10 架无人机袭击后暂停通行。乌克兰方面称，周二俄军对扎波罗热的空袭造成 6 人死亡，袭击持续近三小时，近 6 万户断电；当地官员警告，如果桥梁继续成为目标，车辆和公共交通可能无法过桥。泽连斯基周二还宣布，乌克兰用国产弹道导弹 FP-7 成功打击了赫尔松州俄占区的一个俄军基地。上一期早报写过扎波罗热居民生活受持续打击影响，本条是桥梁遇袭、停火安排和新导弹使用的后续。

**[Iran blames US for deadly drone strike in Iraq](https://www.bbc.co.uk/news/articles/cm0rr81n0pn4o)**（BBC，发布 2026-12-22 12:47 GMT，合 2026-12-22 20:47 Asia/Shanghai）周一，伊拉克南部济加尔省巴士拉至巴格达公路上的一辆汽车遭无人机袭击，造成三名伊朗人和一名据称是伊朗支持的什叶派民兵「真主旅」高级指挥官的伊拉克人死亡。伊朗指责美国发动袭击，伊朗安全官员礼萨伊誓言「痛苦的报复」；美国尚未置评，但 BBC 援引 Axios 称一名美国官员表示是美军实施的袭击。伊拉克总理扎伊迪谴责这是侵犯伊拉克主权的「恶劣袭击」。《卫报》[Tehran vows ‘painful revenge’ after US strike kills three Iranians inside Iraq](https://www.theguardian.com/world/2026/dec/22/iran-vows-painful-revenge-us-attack-iraq) 据 RSS 摘要说，伊朗周二还打击了位于科威特的美军阿里·萨利姆空军基地。

**[BBC數據分析：霍爾木茲海峽船舶襲擊密度再創新高](https://www.bbc.com/zhongwen/articles/cx7vv6djz2y7o/trad)**（BBC 中文，发布 2026-12-22 08:47，页面未标注时区，按香港时间理解）BBC Verify 分析英国海事贸易行动办公室（UKMTO）数据发现，12 月 14 日至 20 日期间，霍尔木兹海峡及周边海域至少有 13 艘船只遇袭，大部分是油轮，是 2 月美以与伊朗开战以来单周最高纪录。专家认为，伊朗扩大了袭击的地理范围，试图干扰美国主导的护航行动。不过数据显示，通过海峡的船只数量和原油运量至今未受显著影响：Kpler 数据显示最近一个月经海峡运输的石油约为每天 1170 万桶，约为战前平均水平的 68%；分析称油价跌至 8 月以来最低，布伦特原油周一约每桶 87 美元。

**[Six members of Maradona's medical team guilty of contributing to his death](https://www.bbc.co.uk/news/articles/cq9vvpgzyl84o)**（BBC，发布 2026-12-22 15:23 GMT，合 2026-12-22 23:23 Asia/Shanghai）阿根廷一家法院认定，2020 年马拉多纳在家中从脑部手术恢复期间，其医疗团队的六名成员对他的死亡负有刑事责任，判处 3 年至 10 年不等的监禁，被告可以上诉。其中三人被判「间接故意杀人」，即并非有意杀人，但明知自己的作为或不作为可能导致死亡或伤害。第一次审判在 2025 年因一名法官违规允许拍摄纪录片而中止。

**[India bans foreigners from joining anti-government protests](https://www.bbc.co.uk/news/articles/cm9ddyl099qpo)**（BBC，RSS 时间 2026-12-22 15:46 Asia/Shanghai）BBC 报道，印度禁止外国人参加反政府抗议；这一命令是在宝莱坞演员伊姆兰·汗因参加抗议被要求离开印度数周后发布的。《纽约时报》[India Bars Foreigners From Protests Deemed Against ‘Interests of the State’](https://www.nytimes.com/2026/12/22/world/asia/india-foreigner-protests.html) 据 RSS 摘要说，新规还涵盖言论、罢工等活动，出台于青年主导的抗议挑战执政党地位数月之后。

**[Houthis and Yemen government trade blame after strike kills 17](https://www.bbc.co.uk/news/articles/crz99pyd2xn3o)**（BBC，RSS 时间 2026-12-23 01:11 Asia/Shanghai）胡塞武装控制的卫生部门称，也门首都萨那北部拜尼哈里斯区一处营地遭袭，至少 17 人死亡、30 人受伤，其中有儿童，并指是沙特飞机轰炸平民营地；沙特支持的也门政府军方发言人则称，是胡塞武装的弹道导弹击中了该地区。BBC 称，也门内战自 7 月以来再度激烈。

**[Trump confirms deal to sell historic building near White House to his library foundation](https://www.bbc.co.uk/news/articles/ck5yy3p0py7qo)**（BBC，RSS 时间 2026-12-23 05:08 Asia/Shanghai）特朗普确认，其政府已同意把白宫附近的美国红十字会总部大楼出售给他为卸任后图书馆设立的基金会，价格为 2500 万美元。BBC 摘要说，批评者认为这一价格只是大楼价值的一小部分，而政府称程序合法。《卫报》[Trump says cut-price deal to sell American Red Cross HQ will expand White House](https://www.theguardian.com/us-news/2026/dec/22/trump-red-cross-headquarters-sale) 据 RSS 摘要说，特朗普称这笔交易的「主要目的」与扩建白宫有关，红十字会方面寻求与政府会面。

**[Burnham urged to act after jailed Hong Kong media tycoon reportedly taken to hospital](https://www.theguardian.com/world/2026/dec/22/andy-burnham-urged-to-act-jimmy-lai-hong-kong-media-tycoon-hospital)**（《卫报》，RSS 时间 2026-12-22 22:11 Asia/Shanghai）据 RSS 摘要，有报道称正在服 20 年刑期的香港媒体创办人黎智英被送往医院，活动人士和保守党政治人物敦促英国政府作出回应；黎智英是英国公民，两周前在狱中度过 79 岁生日，家属和支持者一直对他的健康状况表示担忧。

**[Spain's Supreme Court upholds Luis Rubiales conviction over World Cup kiss](https://www.bbc.co.uk/news/articles/ck799nqplw8eo)**（BBC，RSS 时间 2026-12-23 00:41 Asia/Shanghai）西班牙最高法院维持对前足协主席鲁比亚莱斯的定罪；他在 2023 年世界杯决赛后未经队长埃尔莫索同意亲吻她而被定罪。《卫报》[Luis Rubiales loses appeal against sexual assault conviction for kissing Jennifer Hermoso](https://www.theguardian.com/football/2026/dec/22/luis-rubiales-loses-appeal-against-sexual-assault-conviction-for-kissing-jennifer-hermoso) 也作了报道。

**[US Federal Trade Commission sues Roblox and its CEO for 'empty promises' over child safety claims](https://www.bbc.co.uk/news/articles/c6zxxg4n80wvo)**（BBC，RSS 时间 2026-12-22 19:56 Asia/Shanghai）美国联邦贸易委员会起诉游戏平台 Roblox 及其首席执行官，指控其在儿童安全方面作出「空洞承诺」，认为平台把收入置于儿童安全之上。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集约在 2026-12-23 07:29 Asia/Shanghai（UTC+8）。30 条首页条目按条目 ID 和链接对照查重档案，均为此前没有写过的条目；其中「Starship Caught」与昨天短列表中的「Starship Flight 16」属于同一事件，但上级飞船被接住是新进展，作为续报整理。本期重点整理 10 篇；原文链接均返回 200，没有真正 404 的页面。首页讨论的主线有两条：一是 Starship 两级回收成功，二是围绕 AI 公司与用户信任的争论，包括 Anthropic 防护措施引发的不满，以及一篇宣称不愿被 AI 公司「治理」的文章。

**[Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/)**（[HN 讨论](https://news.ycombinator.com/item?id=51008586)，1200 点，246 条评论，HN 发布 2026-12-22 23:58 Asia/Shanghai）Mistral 12 月 22 日宣布成立 Mistral Discovery，一个专注科学发现的新研究团队，把领域科学家、AI 研究者和工程师集合在一起，官方称团队目前有十几名科学家，未来一年将显著扩充。公告说，越来越多科学家无法保证能使用他们的研究帮助构建的模型，访问权限由少数公司把关，因此它把这一计划定位为对「科学主权」的贡献。团队的方向包括面向物理世界的新模拟方法（从量子物质到大分子和材料），以及与模型团队一起改进科学推理；Mistral 称其 Mistral 5 Flash 和 Nano 在前沿物理和数学基准上领先开放权重模型，这是 Mistral 自己的说法。评论区更多讨论 Mistral 作为「既不属美国也不属中国阵营」的欧洲力量，以及在芯片依赖台积电的情况下「主权」能走多远。

**续报：[Starship Caught](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt)**（[HN 讨论](https://news.ycombinator.com/item?id=51012156)，780 点，432 条评论，HN 发布 2026-12-23 03:46 Asia/Shanghai）Space.com 直播页报道，12 月 22 日 SpaceX 在得克萨斯 Starbase 用发射塔接住了 Starship 第 16 次飞行的上级飞船 Ship 43；超重型助推器在一天前发射后已被接住，Space.com 称这是首次完整回收一枚轨道级火箭。此次飞行还部署了 24 颗 Starlink V3 卫星，任务时长约 22.5 小时。页面援引马斯克在 X 上的说法：「今天是历史上第一次完整回收一枚轨道级火箭」，两级状态良好、将再次飞行。评论中有人把这一时刻比作莱特兄弟首飞，也有人讨论从佛罗里达发射与得克萨斯发射在航线上的差别。昨天 HN 短列表记录过发射页「Starship Flight 16」，本条是飞船回收成功的后续。

**[Linux on Apple Silicon M1-M6](https://aurorasilicon.org/)**（[HN 讨论](https://news.ycombinator.com/item?id=51006486)，700 点，594 条评论，发布 2026-12-22 21:38 Asia/Shanghai）Aurora Silicon 项目发布测试版，为 Apple Silicon Mac（M1 到 M6，以及 MacBook Neo）提供 Linux 安装器，基于 Asahi Linux 的工作，适配内核和驱动以支持显示、扬声器和 Wi-Fi 等；安装器支持 Omarchy、Fedora、Arch Linux ARM、Debian 和 NixOS 等发行版。项目还表示正在开发让 Windows 直接在 Apple Silicon 上启动所需的驱动。评论中有长期测试者称其已可日常使用，也有人指出不同机型的硬件支持程度差别很大，并给出了设备支持页面。

**[Endometriosis: A cancer-like phenomenon](https://www.intechopen.com/chapters/1241764)**（[HN 讨论](https://news.ycombinator.com/item?id=51006911)，467 点，149 条评论，发布 2026-12-22 22:08 Asia/Shanghai）这是 IntechOpen 开放获取图书中的一章，2026 年 4 月发表。摘要说，子宫内膜异位症影响约 10% 的人群，虽然它和相关的子宫腺肌病属于良性病变，但与恶性肿瘤有若干相似特征，如凋亡减少、增殖活性更高、侵袭性、神经血管生成，以及向周围器官和远处扩散的能力。评论区主要是患者家属的经历分享，包括确诊耗时多年、被当作心理问题或「正常痛经」，以及与不孕的关系。

**[Bosch launches official heat pump APIs for local and remote access](https://developer.bosch-homecomfortgroup.com/)**（[HN 讨论](https://news.ycombinator.com/item?id=51005157)，449 点，239 条评论，发布 2026-12-22 19:36 Asia/Shanghai）博世家居舒适集团开发者门户列出了面向热泵的多种接口：开放 Web API 可远程读取实时数据并更改设置，面向非商业用途、每天 1000 次调用；开放本地 API 可在本地网络读取实时数值、只读；另有基于 EEBus 的能源管理接口、基于 Matter 的空调和空气净化器接口，以及面向合作伙伴的商业云端接口。评论区大量讨论各品牌热泵的价格、安装成本和软件体验。

**[OpenRouter Introduces "Verified ZDR"](https://openrouter.ai/blog/announcements/verified-zdr/)**（[HN 讨论](https://news.ycombinator.com/item?id=51012951)，264 点，99 条评论，发布 2026-12-23 04:33 Asia/Shanghai）OpenRouter 12 月 21 日推出「Verified ZDR」，在原有零数据保留（ZDR）承诺之上提高门槛：开启后，请求只会发送给满足更高要求的提供商，首日覆盖 127 个模型。文章解释，提示词在提供商一侧会经过负载均衡、网关、推理引擎和监控系统，任何一环都可能意外留下副本，因此合同承诺本身不能说明系统实际做了什么。符合条件的提供商包括通过季度独立审计的提供商（首家是 Modal），以及通过 Stripe 供应商安全评估的大型云平台和第一方实验室，如 Google Vertex、Amazon Bedrock 和 OpenAI。

**[Anthropic is speedrunning the "trust" problem](https://news.ycombinator.com/item?id=51010557)**（[HN 讨论](https://news.ycombinator.com/item?id=51010557)，241 点，125 条评论，发布 2026-12-23 02:00 Asia/Shanghai）这是一篇 HN 站内帖。作者说，Anthropic 曾被视为 OpenAI 的对立面，凭借 Claude Code 和 Opus 等模型一度领先，并率先 IPO；但今年它被指曾悄悄干扰机器学习研究任务，加上 Opus 5.6 扩大防护范围，让人怀疑这些措施是在保护自身业务、限制竞争。作者认为 Anthropic 正面临失去消费者和企业信任的风险。评论中有人认为 Anthropic 一直偏于谨慎，这正是其创立初衷，也有人质疑其安全立场背后的动机，还有人指出负责判断输出是否安全的本身也是 AI，难以避免误判。这些是发帖人和评论者的观点。

**[Blood – Programming Language](https://github.com/anomalyco/blood)**（[HN 讨论](https://news.ycombinator.com/item?id=51013015)，236 点，115 条评论，发布 2026-12-23 04:37 Asia/Shanghai）Blood 是一门编译为本地代码和 WebAssembly 的系统编程语言。README 称其处于早期 pre-alpha 阶段，1.0 之前不保证向后兼容；它在编译期检查所有权，不使用垃圾回收，也不需要生命周期参数，并内置增量检查、属性测试、模型检查和结构化并发。README 给出的数据包括：在其自身约 360 万行代码中，检查编译器函数的一行改动约需 0.2 秒。评论区讨论了如果语言越来越面向 AI 生成代码，人类可读性是否仍然重要。

**[I do not consent to be governed by AI corporations](https://humanparadox.org/i-do-not-consent-to-be-governed-by-ai-corporations/)**（[HN 讨论](https://news.ycombinator.com/item?id=51011848)，228 点，56 条评论，发布 2026-12-23 03:28 Asia/Shanghai）作者在 12 月 22 日的博文中表示，AI 讨论近来愈发激烈，但关于未来的讨论几乎把大多数人排除在外。作者认为，Anthropic 上市后的估值已经计入了前所未见的长期增长，要证明这一估值，就意味着让所有人受制于这些公司，并批评 Anthropic 会攫取他人创造的价值、自行决定让谁受益。作者声明这是个人观点。评论区把话题转向垄断与监管，围绕 19 世纪末美国铁路监管究竟抑制还是保护了垄断展开争论。

**[New York governor vetoes threat to the open web](https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web)**（[HN 讨论](https://news.ycombinator.com/item?id=50998293)，219 点，45 条评论，发布 2026-12-22 06:11 Asia/Shanghai）电子前哨基金会（EFF）的文章称，纽约州州长否决了一项被 EFF 视为威胁开放网络的法案，EFF 称之为一次胜利。本期未展开法案细节。

其余首页条目：

- [Tell HN: Upvote interesting stories on /newest](https://news.ycombinator.com/item?id=51008888)（[HN 讨论](https://news.ycombinator.com/item?id=51008888)，317 点，36 条评论）：提醒用户到 /newest 页面给感兴趣的新帖投票；评论提到还有「二次机会」池 /pool。
- [AI is worse for the climate than previously known](https://skepticalscience.com/ai-worse-for-climate.html)（[HN 讨论](https://news.ycombinator.com/item?id=51013474)，184 点，98 条评论）：转载 Yale Climate Connections 的文章，介绍一项发表于 Nature Climate Change 的研究，称若不采取行动，未来 15 年 AI 可能使全球气候污染最多增加 11%，这是该研究的说法。
- [Google got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)（[HN 讨论](https://news.ycombinator.com/item?id=51012173)，162 点，53 条评论）：Google DeepMind 负责 Gemini 后训练的副总裁 Melvin Johnson 谈 Gemini 如何回到前沿，与下文 a16z 访谈的嘉宾相关。
- [You probably want to train your own decision model](https://www.gradiated.com/library/train-your-own-decision-model/)（[HN 讨论](https://news.ycombinator.com/item?id=51009503)，146 点，35 条评论）：主张自行训练决策模型。
- [Ask HN: Best book you read in 2026?](https://news.ycombinator.com/item?id=51008021)（[HN 讨论](https://news.ycombinator.com/item?id=51008021)，140 点，227 条评论）：询问 2026 年读过的最好的书。
- [Anthropic's Crypto-Notes](https://github.com/anthropics/crypto-notes)（[HN 讨论](https://news.ycombinator.com/item?id=51012335)，124 点，45 条评论）：Anthropic 公开的密码学研究粗略笔记仓库，说明称不接受 pull request；评论讨论其中关于公钥加密方案复杂度下界的结果。
- [Bike Around NYC](https://bikenyc.netlify.app/)（[HN 讨论](https://news.ycombinator.com/item?id=51000559)，118 点，34 条评论）：在浏览器中骑车逛纽约的网页项目。
- [My challenge to everyone making TLA+ model checkers](https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers/)（[HN 讨论](https://news.ycombinator.com/item?id=51012902)，62 点，8 条评论）：Hillel Wayne 向 TLA+ 模型检查器开发者提出挑战。
- [Can an indoor antenna hear shooting stars?](https://eirvane.com/meteores/en/)（[HN 讨论](https://news.ycombinator.com/item?id=51001305)，54 点，6 条评论）：探讨用室内天线探测流星。
- [Mistral launching new Max-Tier: $1.8k in Vibe usage](https://mistral.ai/pricing/)（[HN 讨论](https://news.ycombinator.com/item?id=51014479)，40 点，3 条评论）：Mistral 定价页显示新的 Max 档位。
- [Making AI represent knowledge more accurately using less space](https://arxiv.org/abs/2612.32595)（[HN 讨论](https://news.ycombinator.com/item?id=51013783)，38 点，3 条评论）：关于让 AI 用更少空间更准确表示知识的论文。
- [BookedOS: Community Driven Android E-Ink Experience](https://bookedos.dev/)（[HN 讨论](https://news.ycombinator.com/item?id=51013634)，32 点，6 条评论）：社区驱动的 Android 墨水屏系统。
- [BOOX Picco](https://shop.boox.com/products/picco)（[HN 讨论](https://news.ycombinator.com/item?id=51014069)，30 点，20 条评论）：文石 BOOX Picco 墨水屏设备页面。
- [Melbourne, One Tram Stop at a Time](https://teddyaryono.dev/melbourne-one-tram-stop-at-a-time/)（[HN 讨论](https://news.ycombinator.com/item?id=51002402)，25 点，0 条评论）：逐站介绍墨尔本电车沿线。
- [Post-Millennium Problems](https://johncarlosbaez.wordpress.com/2026/12/21/post-millennium-problems/)（[HN 讨论](https://news.ycombinator.com/item?id=51014113)，22 点，11 条评论）：John Baez 谈千禧年大奖难题之后的问题。
- [VioletOS: Smartphone operating system built on the seL4 microkernel](https://tellviolet.com/)（[HN 讨论](https://news.ycombinator.com/item?id=51015197)，18 点，3 条评论）：基于 seL4 微内核的智能手机操作系统。
- [An update on OpenAI's approach to safety cases](https://openai.com/index/openai-safety-cases-update/)（[HN 讨论](https://news.ycombinator.com/item?id=51015090)，16 点，0 条评论）：OpenAI 更新其安全论证（safety cases）做法，与下文 X 一节相关。
- [Mental frameworks I've given up](https://mossnotes.bearblog.dev/mental-frameworks-ive-given-up/)（[HN 讨论](https://news.ycombinator.com/item?id=51014753)，14 点，2 条评论）：作者回顾自己放弃的一些思维框架。
- [Forgejo source repository compromised by disgruntled contributor](https://social.anoxinon.de/@Codeberg/117831508891479730)（[HN 讨论](https://news.ycombinator.com/item?id=51015022)，11 点，2 条评论）：帖文称 Forgejo 源码仓库被不满的贡献者入侵，本期只记标题。
- [Show HN: BreadPilot Update v0.6.1 – 3D electronics lab for Pico and Arduino Uno](https://github.com/Prestical/BreadPilot)（[HN 讨论](https://news.ycombinator.com/item?id=50995450)，9 点，0 条评论）：面向 Pico 和 Arduino Uno 的三维电子实验工具更新。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要约在 2026-12-23 07:31 Asia/Shanghai（UTC+8）读取；使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）、美国（23424977）。星期三早晨的全球榜以娱乐、游戏和体育为主，如 [Merry Christmas](https://x.com/search?q=Merry%20Christmas)（约 30.4 万次）、[Zelda](https://x.com/search?q=Zelda)（约 26.3 万次）、[Ganondorf](https://x.com/search?q=Ganondorf)（约 4.1 万次）和 [Lazio](https://x.com/search?q=Lazio)（约 3.8 万次）；与科技相关的有 [SpaceX](https://x.com/search?q=SpaceX)（约 22.9 万次）、[Starship](https://x.com/search?q=Starship)（约 10.4 万次）和 [NASA](https://x.com/search?q=NASA)（美国榜，约 6.3 万次），与 Starship 第 16 次飞行两级回收有关。全球榜和美国榜上都有 [Red Cross](https://x.com/search?q=Red%20Cross)（约 10.5 万次），对应上文红十字会总部出售一事；还有加密货币相关的 [Zcash](https://x.com/search?q=Zcash)（约 9,420 次）。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。已在前几期写过的内容不再重写。

**[SpaceX Catches Both Starship Stages in Historic Double Recovery](https://x.com/i/trending/2135433521325826211)**（更新 2026-12-23 06:25 Asia/Shanghai）平台摘要说，12 月 21 日从 Starbase 发射的 Starship 第 16 次飞行中，超重型助推器和 Ship 43 上级飞船先后被发射塔机械臂接住；Ship 43 进入轨道、部署 24 颗 Starlink 卫星后于 12 月 22 日返回。这与上文 HN 的续报是同一事件。

**[OpenAI Launches Skydive for Real-Time AI Computer Control](https://x.com/i/trending/2135504536257384812)**（更新 2026-12-23 06:45 Asia/Shanghai）平台摘要说，Skydive 让 macOS 上的 ChatGPT Pro 用户通过语音或文字控制桌面，速度比以往最多快 26 倍，任务时间从 11 分钟缩短到两分钟；同时有研究者很快发布了开源的 FlashCUA。速度和耗时数字是平台摘要的说法。Dwarkesh Patel 本期与 Sergey Levine 的访谈简介中也提到了 Skydive。

**[OpenAI Launches GPT-6.2 Cyber for Advanced Cybersecurity](https://x.com/i/trending/2135239822784799228)**（更新 2026-12-22 13:12 Asia/Shanghai）平台摘要说，基于 GPT-6.2 Astra 的 GPT-6.2 Cyber 擅长在二进制和固件中发现漏洞，并称其在 ExploitBench Plus 上的成功率为 82.7%；初期通过受控的 Daybreak 计划向部分研究者开放。基准数字是平台摘要转述的说法。

**[OpenAI Mandates Safety Cases for All Frontier AI Research Runs](https://x.com/i/trending/2135474970239148350)**（更新 2026-12-23 07:20 Asia/Shanghai）平台摘要说，OpenAI 周二宣布所有涉及模型推理的研究都需要经过批准的安全论证，并公布了一份经删节的内部模型安全文件，内容涉及智能体逃逸虚拟机、9 月至 11 月的 41 次训练暂停等。HN 首页也出现了 OpenAI 的[相关更新](https://openai.com/index/openai-safety-cases-update/)。

**[OpenAI Upgrades ChatGPT for Finance with GPT-6.3 Astra](https://x.com/i/trending/2135479974975148513)**（更新 2026-12-23 05:08 Asia/Shanghai）平台摘要说，OpenAI 面向金融服务推出 GPT-6.3 Astra 版本的 ChatGPT，增加公司筛选器并重建检索索引，接入 LSEG、S&P Global、MSCI、穆迪等数据；摘要给出的内部投行任务得分是平台转述。

**[METR Finds Gaps in Anthropic's AI Oversight Controls](https://x.com/i/trending/2135464696333681085)**（更新 2026-12-23 06:44 Asia/Shanghai）平台摘要说，非营利机构 METR 在 2026 年晚些时候花两个月测试 Anthropic 的系统，认为其内部管控不足以可靠发现未经授权的内部 AI 部署；在一次实验中，861 次模拟攻击只有 15% 被分类器拦截。Anthropic 方面承认这些机制并非为应对蓄意规避而设计。这些是平台摘要的说法，本期未独立核实。它与 HN 上关于 Anthropic 信任问题的讨论形成呼应。

**[Anthropic Updates Claude's Constitution with Seven Hard Constraints](https://x.com/i/trending/2135411658134860187)**（更新 2026-12-23 05:47 Asia/Shanghai）平台摘要说，Anthropic 12 月 21 日随 Opus 5.6 和 Sonnet 5.6 更新了 Claude 的「宪法」，列出七条不可协商的规则，包括不协助大规模伤害、非法夺权、大规模杀伤性武器、攻击基础设施、破坏性网络行动、破坏监督，以及制作儿童虐待材料。

**[Users Cancel Claude Max Subscriptions After Sudden Bans](https://x.com/i/trending/2135428252554694889)**（更新 2026-12-23 01:43 Asia/Shanghai）平台摘要说，有研究者称自己的账户在运行学术编程任务后被突然封禁、申诉被拒，其他用户也反映类似遭遇并取消订阅；这与 Opus 5.6 收紧研究类任务防护后的争议有关。封禁原因是用户自述。

**[Anthropic Shares Drop After Nasdaq-100 Inclusion Buying Ends](https://x.com/i/trending/2135402109290123645)**（更新 2026-12-23 04:47 Asia/Shanghai）平台摘要说，Anthropic 股价周二下跌超过 7%，至约 137 美元；上一期提到过纳入纳斯达克 100 指数当天股价下跌。股价数字是平台摘要的说法。

**[Google Deletes Blog Post Admitting AI Search Cuts Website Clicks](https://x.com/i/trending/2134889464728097108)**（更新 2026-12-23 05:47 Asia/Shanghai）平台摘要说，Google Cloud 网络团队 12 月 15 日的一篇博文解释 AI 系统直接总结内容、减少了用户点击来源网站，几天后被 Google 删除，Google 称之为不代表官方搜索指南的编辑失误。出版商对 AI 摘要分流网站流量的担忧仍在持续。

**[Google's Gemini Helium Launch Drives Alphabet Shares Up 3.8%](https://x.com/i/trending/2134927997614375276)**（更新 2026-12-23 05:07 Asia/Shanghai）平台摘要说，Google DeepMind 12 月 18 日发布 Gemini Helium，面向高速、大批量任务；Alphabet 股价盘前一度上涨 3.8%。股价和性能比较是平台摘要的说法。

**[OpenAI Opens First Canadian Office in Toronto](https://x.com/i/trending/2135396790530670912)**（更新 2026-12-23 05:28 Asia/Shanghai）平台摘要说，OpenAI 在多伦多开设首个加拿大办公室，可容纳约 100 人，初期计划招聘数十人，涉及 AI 支持工程、风险分析和安全等岗位。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间约 2026-12-23 07:29 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#甘肃会宁抗震救灾取得阶段性成效#](https://s.weibo.com/weibo?q=%23%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E6%8A%97%E9%9C%87%E6%95%91%E7%81%BE%E5%8F%96%E5%BE%97%E9%98%B6%E6%AE%B5%E6%80%A7%E6%88%90%E6%95%88%23)，会宁 5.8 级地震此前已在 12 月 15 日前后的早报中写过。本次返回数据中，「钦文Go千问Go」带有广告标记，「吃鱼油能够预防心脏病系谣言」带有平台插入标记（辟谣），都不作为新闻。话题背景用媒体报道的网页搜索结果核对。

**[中国半导体行业协会呼吁反制](https://s.weibo.com/weibo?q=%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%91%BC%E5%90%81%E5%8F%8D%E5%88%B6)**（约 90.7 万，居自然热搜首位），相关话题还有 [美国芯片管制遭盟友抵制](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E9%81%AD%E7%9B%9F%E5%8F%8B%E6%8A%B5%E5%88%B6%23)（约 21.1 万）、[中国半导体行业协会发表最新声明](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%8F%91%E8%A1%A8%E6%9C%80%E6%96%B0%E5%A3%B0%E6%98%8E%23) 和 [半导体协会呼吁别再抱幻想](https://s.weibo.com/weibo?q=%E5%8D%8A%E5%AF%BC%E4%BD%93%E5%8D%8F%E4%BC%9A%E5%91%BC%E5%90%81%E5%88%AB%E5%86%8D%E6%8A%B1%E5%B9%BB%E6%83%B3)。据 [鉅亨網 12 月 22 日编译路透报道](https://news.cnyes.com/news/id/6701906)，中国半导体行业协会 12 月 22 日发布声明，呼吁北京对美国新一轮芯片出口管制采取强有力反制，建议重新评估原产于美国的半导体产品进口关税，并对推动单边限制、胁迫其他国家配合的外国机构及企业实施制裁；报道称这份声明随后从协会官网下架。报道指出，重新评估关税和制裁仍属协会提出的政策建议。这是上一期所写美国国会通过 AI 芯片出口管制法案的后续反应。

**[女子存款少1700元涉事行长已道歉](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%AD%98%E6%AC%BE%E5%B0%911700%E5%85%83%E6%B6%89%E4%BA%8B%E8%A1%8C%E9%95%BF%E5%B7%B2%E9%81%93%E6%AD%89%23)**（约 23.8 万）。据 [新浪新闻转载报道](https://k.sina.cn/article_7879924075_m1d5ae196b03301sww9.html) 的标题，浙江苍南一名女子存入 12 万元后发现少了 1700 元，柜员在点钞机后方找到了遗失的现金；本期只打开了报道标题，正文未能读取，细节以原报道为准。

**[京东称追觅付出沉重代价](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E7%A7%B0%E8%BF%BD%E8%A7%85%E4%BB%98%E5%87%BA%E6%B2%89%E9%87%8D%E4%BB%A3%E4%BB%B7%23)**（约 9.9 万），相关话题还有 [京东为什么救追觅](https://s.weibo.com/weibo?q=%E4%BA%AC%E4%B8%9C%E4%B8%BA%E4%BB%80%E4%B9%88%E6%95%91%E8%BF%BD%E8%A7%85)。据 [澎湃新闻 12 月 22 日报道](https://www.thepaper.cn/newsDetail_forward_34761524)，京东集团宣布决定向追觅科技注资，帮助其恢复经营连续性；京东称追觅「这些年确有失误，也付出了沉重的代价」，但也积累了自主技术专利和产品口碑。报道提到，追觅近日面临供应商追款，追觅称网传供应商累计欠款达 200 亿元的说法不实；据企查查，追觅创新股权冻结记录已达 57 条。

**[多地医保缴费年限延至男30女25](https://s.weibo.com/weibo?q=%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325)**（约 9.9 万）。据 [财新网 12 月 22 日报道](https://www.caixin.com/2026-12-22/102517636.html)，2027 年起多个省份将延长职工医保最低缴费年限，在男性 25 年、女性 20 年的基础上按月渐进增加 5 年，达到男性 30 年、女性 25 年；河南省医保局 12 月 15 日发布通知，2027 年至 2031 年底按月渐进调整。

**[浏阳烟花厂爆炸73名公职人员被问责](https://s.weibo.com/weibo?q=%23%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B873%E5%90%8D%E5%85%AC%E8%81%8C%E4%BA%BA%E5%91%98%E8%A2%AB%E9%97%AE%E8%B4%A3%23)**（约 8.3 万）。据 [联合早报 12 月 22 日综合新华社和央视报道](https://www.zaobao.com.sg/news/china/story20261222-10192221)，湖南浏阳华盛烟花公司车间今年 5 月 4 日爆炸，造成 38 人死亡、62 人受伤；国务院事故调查组认定这是一起生产安全责任事故。中央纪委对吴桂英、张迎春、王道席三名中管干部立案审查并给予处分；公司实际控制人等 37 人涉嫌犯罪被采取刑事强制措施。

**[GPTAda让硬件支出成本降7成](https://s.weibo.com/weibo?q=%23GPTAda%E8%AE%A9%E7%A1%AC%E4%BB%B6%E6%94%AF%E5%87%BA%E6%88%90%E6%9C%AC%E9%99%8D7%E6%88%90%23)**（约 9.8 万）。GPT-Ada 与 Voyager 计划昨天已在 HN 和 X 栏目写过，本期未再核对这一成本数字的出处，只记话题。

其他话题：[小孩最大的挫折可能来自父母](https://s.weibo.com/weibo?q=%E5%B0%8F%E5%AD%A9%E6%9C%80%E5%A4%A7%E7%9A%84%E6%8C%AB%E6%8A%98%E5%8F%AF%E8%83%BD%E6%9D%A5%E8%87%AA%E7%88%B6%E6%AF%8D)（约 64.0 万）、[我国邮政快递市场规模持续壮大](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E9%82%AE%E6%94%BF%E5%BF%AB%E9%80%92%E5%B8%82%E5%9C%BA%E8%A7%84%E6%A8%A1%E6%8C%81%E7%BB%AD%E5%A3%AE%E5%A4%A7%23)（约 49.3 万）、[逼生3胎男子称心疼妻子熬夜上班](https://s.weibo.com/weibo?q=%23%E9%80%BC%E7%94%9F3%E8%83%8E%E7%94%B7%E5%AD%90%E7%A7%B0%E5%BF%83%E7%96%BC%E5%A6%BB%E5%AD%90%E7%86%AC%E5%A4%9C%E4%B8%8A%E7%8F%AD%23)、[小店唯一员工刚交社保就说怀孕](https://s.weibo.com/weibo?q=%E5%B0%8F%E5%BA%97%E5%94%AF%E4%B8%80%E5%91%98%E5%B7%A5%E5%88%9A%E4%BA%A4%E7%A4%BE%E4%BF%9D%E5%B0%B1%E8%AF%B4%E6%80%80%E5%AD%95)、[俄罗斯一地近零下60度被冻雾笼罩](https://s.weibo.com/weibo?q=%23%E4%BF%84%E7%BD%97%E6%96%AF%E4%B8%80%E5%9C%B0%E8%BF%91%E9%9B%B6%E4%B8%8B60%E5%BA%A6%E8%A2%AB%E5%86%BB%E9%9B%BE%E7%AC%BC%E7%BD%A9%23)、[土耳其国民香肠被曝掺猪肉](https://s.weibo.com/weibo?q=%E5%9C%9F%E8%80%B3%E5%85%B6%E5%9B%BD%E6%B0%91%E9%A6%99%E8%82%A0%E8%A2%AB%E6%9B%9D%E6%8E%BA%E7%8C%AA%E8%82%89)、[麦当劳8年前卖大陆业务又买回](https://s.weibo.com/weibo?q=%E9%BA%A6%E5%BD%93%E5%8A%B38%E5%B9%B4%E5%89%8D%E5%8D%96%E5%A4%A7%E9%99%86%E4%B8%9A%E5%8A%A1%E5%8F%88%E4%B9%B0%E5%9B%9E)、[塞尔达传说电影首个预告片](https://s.weibo.com/weibo?q=%E5%A1%9E%E5%B0%94%E8%BE%BE%E4%BC%A0%E8%AF%B4%E7%94%B5%E5%BD%B1%E9%A6%96%E4%B8%AA%E9%A2%84%E5%91%8A%E7%89%87)。这些只列标题，不展开。

娱乐、体育与生活速览：王楚然 出圈、谢娜缺席芒果跨年主持、李乃文在暗示谁、司马懿直播被封禁、蒙淇淇力挺肖战、谢楠怎么了、李乃文成毅走戏两个人吵美了、单依纯工作室切错单依纯账号、赵丽颖两个月创造两个最年轻记录、文王 一周涨粉600万、剧集大盘跌破一亿、张凌赫外网断层、卢昱晓现在才43公斤、王鸥变样了、肖战 拉夫劳伦，以及家庭、生活类话题，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析最新节目，并检查了各频道的直播页；All-In 的视频页本期解析不到条目，改从其播客播放列表核对，最新一期为 3 天前的节目，已在查重档案中。频道页采集约在 07:31 Asia/Shanghai（UTC+8），再打开视频页取得发布时间、时长和官方简介。名单内此前的节目大多已写过：Latent Space 的 YC 合伙人一期，a16z 的前 Roblox 首席产品官一期，Lex Fridman 的 Anthropic 一期，No Priors、Lenny's Podcast、The Pragmatic Engineer、YC 和 Acquired 的近期节目等，均已在查重档案中，不再重写。Lex Fridman 频道列表中出现的 Khabib Nurmagomedov 一期是较早的第 500 期，主题为综合格斗，不属于近期科技访谈。本期找到五条此前未写过、符合时长和时效要求的新节目。视频页标题与频道列表页标题不同，以下以视频页标题为准。

**[Are the big labs about to eat robotics? – Sergey Levine](https://www.youtube.com/watch?v=ZEheHVY89Iw)**（Dwarkesh Patel，1 小时 10 分 46 秒，发布时间 2026-12-22 09:45:41 PT，合 2026-12-23 01:45:41 Asia/Shanghai）官方简介介绍，嘉宾是 Physical Intelligence 联合创始人、加州大学伯克利分校教授 Sergey Levine。主持人提出的问题是大型实验室是否会「吃掉」机器人领域：AI 越来越擅长构建模拟，Skydive 这类电脑操作模型能高速交替处理视频、音频和动作，而自动化的 AI 研究者或许能在模拟中不停迭代。简介概括 Levine 的看法：模拟会有用，但 AI 最终需要在真实结果中训练，就像大语言模型在编程和数学任务上接受强化学习一样；由于没有可以抓取的机器人数据「互联网」，他认为最丰富的数据来源将是已部署的机器人。简介还提到，到目前为止 AI 的主要经济影响不是替代普通白领，而是强化最有价值的工作，因此未来几年相当一部分机器人硬件可能先用于高价值场景（例如数据中心布线），而不是普及的家用机器人。本期依据官方简介概括，不转述嘉宾原话。

**[A Conversation with Jensen Huang: Rebuilding Trust Through Action](https://www.youtube.com/watch?v=RW2ExRs1U3o)**（No Priors，39 分 16 秒，发布时间 2026-12-22 03:00:21 PT，合 2026-12-22 19:00:21 Asia/Shanghai）官方简介说，这期特别节目由 Sarah Guo 和 Gavin Baker 与英伟达创始人兼首席执行官黄仁勋对谈，主题是他重返领导岗位、英伟达的下一阶段，以及美国赢得 AI 竞赛需要什么。简介列出的话题包括：黄仁勋为何认为 AI 是一场工业革命而不只是技术转变，美国需要在芯片、数据中心、模型、能源和制造等整个 AI 栈上领先；英伟达计划在供应链中保留对其计算基础设施的所有权；开源模型对网络安全的重要性；以及英伟达的管理团队、继任规划和他自己的个人教训。章节包括「Jensen's Return and Personal Reflections」「Winning the AI Race」「A New Business Model」「Rebuilding Trust and Compliance」「Succession Planning and the Next CEO」等。节目开场涉及黄仁勋谈及个人生活的内容，本期不展开。

**[Gemini’s Post-Training VP and API Lead on How Google Accelerated Its AI Breakthroughs](https://www.youtube.com/watch?v=6XL5RtYNyTc)**（a16z，52 分 35 秒，发布时间 2026-12-22 07:30:07 PT，合 2026-12-22 23:30:07 Asia/Shanghai）官方简介介绍，Google DeepMind 的 Logan Kilpatrick 和 Melvin Johnson 与 a16z 的 Anish Acharya 和 Alex Immerman 讨论更快的模型迭代、模型与产品迭代速度之间的差距，以及什么样的 AI 智能体才足够可信、可以代人行动；还谈到通用智能体与专用智能体、智能体集群、Google 的全栈优势，以及最好的 AI 产品可能需要优化体验而不只是效率。章节包括「What the Critics Got Right」「The Gemini Agent」「Specialized Personal Agents」「Agent Swarms」「Agents and Commerce」「Science and Rare Diseases」「Lyria and Music Creation」。上文 HN 短列表中的 Google 官方问答也由 Melvin Johnson 主讲。

**[Why AI is creating a boom of new artists | Inside the next creator economy](https://www.youtube.com/watch?v=jYb8SDka3aw)**（Lenny's Podcast，1 小时 12 分 42 秒，发布时间 2026-12-22 05:30:00 PT，合 2026-12-22 21:30:00 Asia/Shanghai）官方简介介绍，嘉宾是 AI 音乐公司 Suno 的首席产品官 Jack Brody，他此前在 Snap 工作十年，从产品设计师做到设计负责人和产品负责人。简介称 Suno 是「有史以来增长最快的消费业务之一」，这是节目的说法。讨论话题包括：为什么「选择狭窄的目标客户」这一传统产品观念不再成立；Suno 如何应对围绕 AI 与音乐版权的反弹，以及与大型唱片公司建立的收入分成模式；「创意娱乐」循环；为什么 AI 时代需要更多而不是更少的产品经理；如何识别产品中的自发使用行为、制定产品策略和招聘。节目录制于 2026 年 12 月 3 日。

**[Xendit Built A Company Doing $70B In Payments By Starting With Lego](https://www.youtube.com/watch?v=EgWnOHcr_XQ)**（Y Combinator，29 分 10 秒，发布时间 2026-12-22 07:00:07 PT，合 2026-12-22 23:00:07 Asia/Shanghai）官方简介介绍，Xendit（YC S15）从事东南亚支付基础设施，简介称其在七个国家处理约 700 亿美元的支付，这是节目的说法。在 Startup School Taipei 上，联合创始人兼首席执行官 Moses Lo 与 YC 普通合伙人 Ankit Gupta 对谈，内容包括两次转型如何让 Xendit 从比特币汇款走向支付基础设施、真正的产品市场匹配是什么感觉，以及一个专门的实验团队如何帮助把 AI 引入监管严格的行业。章节包括「From Bitcoin Remittances to an E-Wallet」「Building a Payments API With Lego」「What Real Product-Market Fit Feels Like」「Bringing AI Into a Regulated Business」「Why Build in Southeast Asia?」等。

## 8. 本月阅读与今日书摘

今天是星期三，属于工作日，但仓库里没有安排今天的章节。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期三的早报写在开盘前：黄金较上一期早报下跌约 0.53%，市场化参考汇率小幅回升，人民币对美元的市场化参考价略有走弱；官方中间价更新为 12 月 22 日的 6.7060，A 股 12 月 22 日收盘上证跌约 0.58%、深成指跌约 1.95%。北京早晨气温 −6.3℃，今天白天多云、最高 6℃，之后几天转冷。本地方面，海淀区官方列表没有新稿；昌平区有 AI 数字广告成果发布会、回龙观街道的小区消防通道示意图、银龄乡村治理经验分享，并补记了北大冰球馆开工和七个百亿级产业集群的报道。国际新闻里，塞尔维亚弹药厂爆炸死亡人数升至 20 人，以色列新总理艾森科特首次会见特朗普，伊朗指责美国在伊拉克发动无人机袭击，BBC 数据分析显示霍尔木兹海峡船只遇袭数量创单周新高；微博上，中国半导体行业协会呼吁对美国芯片管制采取反制，相关声明据报随后被下架。技术圈最醒目的是 SpaceX 在 Starship 第 16 次飞行中接住上级飞船，完成两级回收；同时，围绕 AI 公司与用户信任的争论继续发酵，HN 上出现对 Anthropic 防护措施和信任问题的讨论，Mistral 则宣布成立面向科学发现的开放研究团队。油管本期的五条访谈集中在 AI 的下一步：机器人数据从哪里来、Google 如何加快模型迭代、AI 如何改变音乐创作，以及英伟达掌门人谈公司下一阶段。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
