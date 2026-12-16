---
layout: post
title: "早报 · 2026-12-17"
date: 2026-12-17 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-17 07:30:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/17/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 17 日（星期四）的定时早报。金融市场首次采集约在 07:30 Asia/Shanghai（UTC+8），写稿前约 07:39 又刷新了一次，金融与天气数值以 07:39 这次刷新为准；微博热搜、Hacker News 与国际 RSS 约在 07:31，海淀区、昌平区本地新闻列表约在 07:31–07:33；油管频道页约在 07:33；X 平台新闻摘要约在 07:34，X 热榜在写稿前约 07:40 读取。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 用 curl 请求时返回 403，改用网页抓取工具读取同一 RSS 后成功，本期照常列入。《纽约时报》World 正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。BBC 中文 RSS 条目链接为繁体路径，本期改用对应的简体正文页。东方财富行情接口本期返回 502，A 股读数改用腾讯财经，并与新浪财经核对，两者一致。微博接口在不带请求头时返回 Forbidden，加上 Referer 和 Accept 请求头后返回成功；微博话题搜索页返回访客验证页面，话题背景改用媒体报道的网页搜索结果核对。Hacker News 上的路透社原文返回 401、FTC 新闻稿页面用 curl 访问返回 404，Google 与 FTC 和解一事改用《卫报》对该和解的报道核对；iOS 相机权限漏洞的原文页返回 403，改用搜索结果中对该文章的介绍和 HN 讨论；Allstate 的 8-K 文件页返回拦截页，改用 TechCrunch 的报道。今天是星期四，写稿时 A 股尚未开盘：上证指数与深证成指采用 12 月 16 日（星期三）收盘价；当日 09:15 的人民币中间价尚未公布，采用 12 月 16 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期四，写稿时早于 09:15 中间价和 09:30 开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,666.28 美元/盎司 | 较上一期早报（2026-12-16 07:45:34 Asia/Shanghai (UTC+8)）−31.32（−0.85%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3666.280029，报价单位为美元/盎司；上一期早报入库的同源读数为 3,697.60。接口 updatedAt 为 2026-12-16T23:39:06Z（合 2026-12-17 07:39:06 Asia/Shanghai）。07:30 首次采集时为 3,671.58。 | 采集 2026-12-17 07:39:33 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7061 | 较上一发布日（2026-12-15）的 6.7066 下调 0.0005 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 16 日（星期三）已公布的中间价；当日 09:15 的中间价采集时尚未公布。同批返回的上一发布日为 12 月 15 日的 6.7066，再上一发布日 12 月 14 日为 6.7057。 | 采集 2026-12-17 07:39 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.707307 | 较上一期早报（2026-12-15 08:02:31 Asia/Shanghai (UTC+8)）+0.005570（+0.083%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Wed, 16 Dec 2026 00:02:31 +0000（合 2026-12-16 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Thu, 17 Dec 2026 00:35:41 +0000（合 2026-12-17 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 16 日这次日更。上一期早报入库的市场化参考汇率为 6.701737，其接口更新时间为 2026-12-15 08:02:31 Asia/Shanghai。 | 采集 2026-12-17 07:39 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,622.14 | 较昨收 3,627.56 −5.42（−0.15%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 16 日（星期三）收盘价，开盘 3,608.43，最高 3,638.81，最低 3,606.47，行情时间戳 20261216161427。今天是星期四，采集时 A 股尚未开盘，本期采用最近一个交易日（12 月 16 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,622.1390、−5.4253、−0.15%，一致；东方财富本期返回 502，未能核对。 | 采集 2026-12-17 07:39 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,806.19 | 较昨收 10,771.87 +34.32（+0.32%） | 同一组腾讯财经接口，12 月 16 日收盘价，开盘 10,694.15，最高 10,909.47，最低 10,680.82，行情时间戳 20261216161424。新浪财经交叉核对为 10,806.19、+34.324、+0.32%，一致。 | 采集时间同上 |

黄金读数较上一期早报回落约 0.85%，回吐了上一期所记约 1.04% 涨幅；本栏只记录读数，不对涨跌原因作判断。市场化参考汇率较上一期早报高 0.005570，人民币对美元的市场化参考价略有走弱。官方中间价更新为 12 月 16 日的 6.7061，较上一发布日 12 月 15 日下调 0.0005，是小幅走强。A 股 12 月 16 日收盘涨跌不一：上证下跌约 0.15%，深成指上涨约 0.32%，今天开盘后才会有新的交易数据。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期两次请求均成功，本期数值取 07:39 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/17 07:25）：气温 −8.0℃，体感 −10.7℃，微风、风速 0.0 米/秒，本次返回的风向字段为缺测值，不写风向；湿度 83%，气压 1021.0 百帕，降水量 0.0。采集时间为 2026-12-17 07:39 Asia/Shanghai（UTC+8）。07:30 首次采集时（源站 lastUpdate 2026/12/17 07:20）气温同为 −8.0℃，体感 −11.3℃，东北风、微风、风速 0.9 米/秒。预警列表中有北京市气象台 2026 年 12 月 16 日 16:05 发布的大风蓝色预警信号。

**今日（12 月 17 日，星期四）预报：** 白天晴，最高 2℃，西北风微风；夜间晴，最低 −6℃，北风微风。

**未来 2–3 天展望：**

- 12 月 18 日：白天晴，最高 0℃，西风微风；夜间晴，最低 −6℃，北风微风。
- 12 月 19 日：白天晴，最高 1℃，北风微风；夜间晴，最低 −9℃，西南风微风。
- 12 月 20 日：白天晴，最高 2℃，南风微风；夜间晴，最低 −8℃，北风微风。

早晨实况比昨日同一时段的 −4.6℃ 又低了约 3℃ 多，今天白天最高 2℃，接下来三天白天以晴为主，12 月 19 日夜里最低 −9℃。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区政府网站海淀要闻列表页本期最新仍停在 12 月 14 日，12 月 16 日发布的三篇稿件来自区政府网站首页；这三篇都是海淀区人大、政协换届会议 12 月 15 日的后续议程，前几期写过区政协开幕、区人大开幕和分团审议、分组讨论，本期作为会议进程的续报记录。昌平区政府网站 12 月 15 日至 16 日更新了区政协七届一次会议开幕、区人大七届一次会议开幕后的审议，以及温榆河、草莓示范基地等稿件。

#### 海淀区

**续报：[区十八届人大一次会议举行第二次全体会议](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261216_4840586.shtml)**（海淀时报，2026-12-16 09:18）12 月 15 日，北京市海淀区第十八届人民代表大会第一次会议举行第二次全体会议，主席团常务主席、大会执行主席曾涛主持。区十七届人大常委会主任王明哲受区人大常委会委托向大会报告工作，会议还听取了区人民法院、区人民检察院工作报告。12 月 15 日、16 日早报分别写过会议开幕和分团审议，本条是会议期间的第二次全体会议。

**续报：[区政协十二届一次会议胜利闭幕](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261216_4840587.shtml)**（海淀时报，2026-12-16 09:18）稿件原标题为「区政协十二届一次会议胜利闭幕 通过《中国人民政治协商会议北京市海淀区第十二届委员会第一次会议决议》 王少峰讲话 宋斌主持 许心超王明哲出席」。12 月 15 日下午，区政协十二届一次会议圆满完成各项议程，胜利闭幕，区政协主席宋斌主持。会议进行了大会发言，听取了提案征集和审查情况的报告，通过了会议决议。区委书记王少峰代表中共海淀区委讲话，对新当选的十二届区政协领导班子和常务委员表示祝贺，并提出新一届区政协要坚持政治上同心等意见。12 月 14 日早报写过区政协开幕，本条是会议闭幕。

**续报：[区政协十二届一次会议举行大会发言](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261216_4840585.shtml)**（海淀时报，2026-12-16 09:17）稿件原标题为「向新而行担使命 笃行实干谱新篇 区政协十二届一次会议举行大会发言」。12 月 15 日下午，区政协十二届一次会议期间举行大会发言，王少峰、许心超、王明哲、宋斌等区领导出席。各民主党派、工商联代表和政协委员代表围绕推动海淀人工智能产业发展、提升「三山五园」文化品质、优化创新人才服务环境等主题发言；稿件提到，提升文化软实力、更高水平开放、持续保障和改善民生成为委员们的发言热词。例如，民革海淀区工委委员姜海军建议打造「三山五园—故宫北院」文旅融合示范带，民进海淀区委委员饶波华建议立足「两区」建设、打造国际知识产权服务高地。

#### 昌平区

**[中国人民政治协商会议北京市昌平区第七届委员会第一次会议开幕](https://www.bjchp.gov.cn/cpqzf/ywdt26/1022455/2026121608331886117/index.html)**（北京昌平 APP，2026-12-16 08:33）12 月 15 日上午 9 时，区政协七届一次会议开幕，大会应出席委员 289 人，实到 272 人。大会主席团常务主席蒋达峰受政协北京市昌平区第六届委员会常务委员会委托，向大会报告工作；宁澈报告提案工作情况，稿件称五年来共征集提案 1037 件，经审查立案 978 件。随后 8 位区政协委员围绕乡村振兴、教育养老、消费提质、绿道建设等作大会发言。区长刘晓东对委员们的建言表示感谢，希望大家在招商引资、招才引智、对外合作交流等方面牵线搭桥。同一稿件另见[昌平快讯页面](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121518262415093/index.html)。12 月 15 日早报写过区政协七届一次会议预备会议，本条是正式开幕。同日，[区政协委员分组讨论政府工作报告等报告](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121617053699691/index.html)，[蒋达峰参加政协委员分组讨论](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121618573554644/index.html)。

**[北京市昌平区第七届人民代表大会第一次会议各代表团审议政府工作报告](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121618022511504/index.html)**（北京昌平 APP，2026-12-16 18:02）12 月 16 日，区人大七届一次会议开幕会后，各代表团分团审议区政府工作报告。代表们认为，报告总结了过去五年的发展成就，谋划了今后五年的工作思路和 2027 年重点任务。同日，[主席团举行第二次会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121618024257043/index.html)，随后[主席团举行第三次会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121620134144274/index.html)，听取各代表团提名、酝酿各项候选人情况，决定将各项候选人名单草案提交各代表团进一步酝酿讨论，并听取各代表团审议政府工作报告、计划报告和预算报告的情况汇报；[计划预算审查委员会召开第一次会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121618143789165/index.html)。12 月 16 日早报写过区人大七届一次会议预备会议，本条是开幕后的审议和主席团会议。

**[温榆河规划提升工程完工 筑牢昌平南部流域防洪安全屏障](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026121616103827332/index.html)**（区水务局，2026-12-16 16:05）稿件称，温榆河规划提升工程近日全面完工。工程起点为沙河闸，终点为京承高速桥西，流经沙河镇、百善镇、小汤山镇、北七家镇，是海河「23·7」流域性特大洪水后北京市重点实施的骨干河道防洪提升项目，治理河道总长 17 公里，设计防洪标准 50 年一遇，可承纳南沙河、北沙河、东沙河、蔺沟河、孟祖河等主支流及沿线片区排干下泄洪水。主要建设内容包括主槽疏浚扩挖、堤防加高培厚、防浪墙工程、橡胶坝拆除重建、穿堤涵改造、水生态修复等，并同步开展滩地生态整治和滨水廊道建设。

**[依托全市技术集成，打造昌平草莓“安优鲜” 示范基地](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026121614593474352/index.html)**（区农业农村局，2026-12-16 14:42）2026 年 12 月 15 日，市农产品质量安全中心联合市耕地建设保护中心、市植物保护站、市农业技术推广站等，在昌平天润园草莓种植基地开展「安优鲜」草莓示范基地观摩活动，区农业农村局组织区农业技术单位和 12 家种植基地近 20 人参加。活动讲解了产前土壤管理、产中草莓育苗栽培和病虫害绿色防控、产后营养品质监测与「JN」码追溯等技术，天润园还演示了草莓自动分拣包装流水线。12 月 1 日早报写过昌平头茬草莓上市，本条是示范基地观摩，事件不同。

**[龙泽园街道开展多业态综合体消防安全专项检查](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121618010171326/index.html)**（北京昌平 APP，2026-12-16 18:01）12 月 15 日，龙泽园街道联合区消防救援局开展多业态综合体消防安全联合专项检查。检查组来到美唐综合楼，在消防中控室测试消防联动设备、查阅值班台账，在高压配电室核查持证上岗和安全制度执行情况，并排查楼内快递点位的消防器材、用电规范和货物堆放；对发现的隐患当场反馈，督促整改。

## 3. 全球头条

《卫报》World RSS 本次 curl 请求返回 403，网页抓取工具读取成功，本期列入。《纽约时报》只根据 World RSS 的标题与摘要改写。路透社、美联社本期不可用。昨日及此前已写过的 G20 峰会开幕与宣言、俄乌战俘交换首日、普雷蒂案起诉联邦探员、海地卡尔富尔清剿行动造成近 300 人死亡、古巴农业受制裁和石油封锁影响、黎巴嫩政府解除真主党武装的争议、英国调查大使备忘录泄露、AfD 在萨克森-安哈尔特州设立「遣返协调办公室」等，不再重写；其中战俘交换、普雷蒂案、海地和 AfD 有新进展，以续报记录。

**[Four UN peacekeepers killed by Israeli artillery in southern Syria, agency says](https://www.bbc.co.uk/news/articles/c6j9mkke711no)**（BBC，发布 2026-12-17 00:46 Asia/Shanghai，修订 04:46）一名联合国官员说，四名尼泊尔籍联合国维和人员星期三在叙利亚南部戈兰高地的阵地遭以色列炮火击中身亡。联合国秘书长古特雷斯此前说，联合国脱离接触观察员部队（UNDOF）的 12 名尼泊尔籍维和人员在黑门山地区受伤。以色列军方称「无意中击中」一处联合国设施，表示遗憾并宣布调查；以色列政府也向尼泊尔表示「深切遗憾」。尼泊尔外交部称这是「恶劣的袭击」，严重违反国际法和联合国维和人员应受保护的原则；叙利亚政府也强烈谴责以色列「瞄准」联合国阵地。《卫报》和《纽约时报》也报道了此事：[Israel ‘inadvertently’ kills four UN peacekeepers in strike in southern Syria](https://www.theguardian.com/world/2026/dec/16/israel-kills-two-un-peacekeepers-southern-syria)、[Israeli Fire Kills Four Peacekeepers in Southern Syria, U.N. Says](https://www.nytimes.com/2026/12/16/world/middleeast/israel-un-peacekeepers-syria.html)（《纽约时报》RSS 摘要称，以色列新任总理艾森科特表示遗憾并下令调查）。

**续报：[US envoys Kushner and Witkoff attend largest Ukraine-Russia prisoner swap](https://www.bbc.co.uk/news/articles/cwdr18prkzj2o)**（BBC，发布 2026-12-16 19:36 Asia/Shanghai，修订 22:22）俄乌在白俄罗斯进行的战俘交换进入第二天，美国特使威特科夫和库什纳到场。星期三双方各交换 502 人，两天合计 2,004 人；BBC 说这是俄乌全面战争开始以来规模最大的一次交换。库什纳说，整场交换最终将涉及 3,404 人，但这一总数尚未达到；据俄罗斯塔斯社，年底前还将再交换 700 名军人。两位特使随后与获释人员一同越过边境进入乌克兰，库什纳呼吁基辅、莫斯科和欧洲国家「走出舒适区一点，冒一些风险」，推动和平。12 月 16 日早报写过交换首日双方各交换 500 人，本条是第二天的进展和美国特使到场。《纽约时报》也报道了特使到场：[Trump’s Envoys, Witkoff and Kushner, Observe Russia-Ukraine Prisoner Swap](https://www.nytimes.com/2026/12/16/world/europe/russia-ukraine-prisoner-swap-witkoff-kushner-belarus.html)。

**续报：[Trump closes G20 summit saying Putin wants a deal, but Zelensky does not](https://www.bbc.co.uk/news/articles/cqkgr5yeze9po)**（BBC，发布 2026-12-16 10:32 Asia/Shanghai，修订 18:02）特朗普在迈阿密峰会结束时为自己与普京的关系辩护，并说他相信普京想达成协议，但不相信泽连斯基想达成协议。BBC 说，峰会凸显华盛顿与盟友在乌克兰战争问题上的严重分歧，人工智能监管方面进展有限。G20 轮值主席国现由英国接任，明年 11 月的峰会将在曼彻斯特举行。BBC 中文梳理了峰会的六大看点：[G20峰会落幕：俄乌战争、黄仁勋、高市早苗对华表态与AI监管等六大看点](https://www.bbc.com/zhongwen/articles/cm5y1nvp0l9go/simp)（发布 2026-12-16 14:17 Asia/Shanghai）；其中提到，日本首相高市早苗在峰会上与习近平有两次短暂互动，包括握手和约 90 秒的交谈，随后在「增长与去监管」议程上呼吁应对「非市场政策与做法」造成的产能过剩。前几期写过峰会开幕和宣言，本条是峰会闭幕时的表态。

**[G20峰会后美中关系走向何方？学者：不要抱有过多幻想](https://www.bbc.com/zhongwen/articles/cr4gn1ye1y85o/simp)**（BBC 中文，发布 2026-12-16 19:36 Asia/Shanghai）BBC 中文报道，美中元首在 G20 峰会期间展现友好姿态，但普遍认为没有实现重大突破。15 日晚的晚宴看起来没有达成具体协议；中国外交部 12 月 16 日的通报称双方「达成重要共识」，但未交代实质性合作安排。在台湾问题上，中方通报称特朗普表示美国对台政策不变，「不支持台湾地区领导人的想法和举动」。报道还指出，美中贸易休战安排将于明年 1 月 10 日到期，双方尚未宣布延长。

**[US Supreme Court to review E Jean Carroll judgement against Trump](https://www.bbc.co.uk/news/articles/c52e8997z3zwo)**（BBC，发布 2026-12-16 23:06 Asia/Shanghai，修订 2026-12-17 05:50）美国最高法院星期三同意审理作家 E·琼·卡罗尔赢得的、针对特朗普的 8,300 万美元诽谤判决。法院将审理美国司法部提出的请求，司法部认为美国法律保护包括特朗普在内的联邦雇员在履职期间不承担个人责任。卡罗尔 2024 年赢得这一判决，起因是特朗普 2019 年说她编造了性侵指控；她在 2023 年的另一起案件中胜诉，陪审团认定特朗普对她实施了性虐待。X 美国榜上的 Jean Carroll 与此有关，见第 5 节。

**续报：[US immigration agent charged in Alex Pretti's death continues to avoid arrest](https://www.bbc.co.uk/news/articles/c8wy599yl94no)**（BBC，发布 2026-12-17 02:53 Asia/Shanghai，修订 03:26）明尼苏达州检察官已对因枪杀美国公民亚历克斯·普雷蒂而被控两项谋杀罪的移民执法探员签发全国通缉令。当局认为 44 岁的赫苏斯·奥乔亚在他居住的得克萨斯州，并表示如果他不自首，将寻求引渡；亨内平县检察官办公室星期三告诉 BBC，奥乔亚仍未被羁押。BBC 说，明尼苏达州官员指责联邦机构在普雷蒂案和古德案的调查中扣留证据；如果案件转到联邦法院，奥乔亚可能主张依据美国宪法的最高条款免于州起诉。12 月 16 日早报写过明尼苏达州以二级谋杀罪起诉奥乔亚，本条是通缉令和对管辖问题的争议。

**[Cuba says it is releasing more than 700 prisoners ahead of Christmas](https://www.bbc.co.uk/news/articles/cqvg200n0877o)**（BBC，发布 2026-12-17 01:45 Asia/Shanghai）古巴政府说，将配合圣诞假期释放 700 多名囚犯，这是与美国和梵蒂冈斡旋的持续进程的一部分。古巴外交部说，709 人在刑期结束前获得总统赦免，这是今年第三轮释放。反对派媒体报道，目前确认获释的只有少数人，其中包括约十几名参加过 2021 年反政府抗议的人；古巴外交部没有给出释放时间表。昨日写过古巴农业受制裁影响，与本条不是同一事件。

**[UK Announces New Household Fee for BBC as Viewers Head Elsewhere](https://www.nytimes.com/2026/12/16/world/europe/uk-bbc-licence-fee-funding-levy-burnham.html)**（《纽约时报》，RSS 时间 2026-12-16 22:44 Asia/Shanghai）RSS 摘要称，英国首相伯纳姆说，所有英国家庭每年将支付约 192 美元，以帮助保护 BBC；BBC 此前依赖拥有电视机者缴纳的费用。正文页返回 403，本期未读取更多细节。

**续报：[German Far Right, in First Move Since Taking Power, Targets Public TV](https://www.nytimes.com/2026/12/16/world/europe/afd-germany-public-broadcaster.html)**（《纽约时报》，RSS 时间 2026-12-17 03:45 Asia/Shanghai）RSS 摘要称，德国另类选择党长期指责主流媒体有偏见；在赢得一个德国州的执政权后，该党星期三投票决定取消与公共广播机构的合同，这是其上台后的首个重大举措。12 月 16 日早报写过该党新州长计划设立「遣返协调办公室」，本条是同一届州政府的另一项新动作。

**续报：[Thousands Flee by Sea as Haiti Gang Raid Unravels](https://www.nytimes.com/2026/12/16/world/americas/haiti-gang-raid-carrefour-evacuations.html)**（《纽约时报》，RSS 时间 2026-12-17 04:51 Asia/Shanghai）RSS 摘要称，卡尔富尔的大规模反团伙行动未能保护当地约 50 万平民，许多人冒着生命危险试图逃离。同日 RSS 还有一篇分析：[Why Are El Salvador’s Troops Fighting Gangs in Haiti?](https://www.nytimes.com/2026/12/16/world/americas/el-salvador-troops-haiti-gangs.html)，摘要称针对团伙的攻势让萨尔瓦多总统在一些人眼中成为英雄，但也使至少 1.6 万人背井离乡。12 月 16 日早报写过联合国谴责海地行动造成近 300 人死亡，本条是居民逃离和外部部队参与的后续。

**[Schools, Factories, Businesses: Iran Shuts Down Under Energy Crisis](https://www.nytimes.com/2026/12/16/world/middleeast/iran-gas-economy-winter.html)**（《纽约时报》，RSS 时间 2026-12-16 22:54 Asia/Shanghai）RSS 摘要称，伊朗这个天然气生产大国正遭受严重的能源短缺，战争加剧了数十年的政策失误和投资不足。12 月 10 日早报写过伊朗因流感暴发和天然气短缺而停摆，本条是《纽约时报》对能源危机的进一步报道。

**[Israel PM condemns 'racist' attacks on Arabs at anti-government protest](https://www.bbc.co.uk/news/articles/ckj05l606jggo)**（BBC，发布 2026-12-17 00:02 Asia/Shanghai）以色列总理艾森科特承诺打击反政府抗议者的「严重种族主义事件」，此前警方说，最近的示威中有被认定为阿拉伯人的人遭到袭击。星期二晚上右翼活动人士在耶路撒冷的抗议规模小于星期六在特拉维夫的抗议，现场出现种族主义口号，并对路人和驾车者发动袭击。艾森科特说，这类事件越过了「红线」。《纽约时报》RSS 摘要称，艾森科特把星期二耶路撒冷的暴力归咎于「恶毒的煽动」。

**[Israel approves new settlement expansion in occupied West Bank](https://www.theguardian.com/world/2026/dec/16/israel-settlement-expansion-west-bank-eisenkot-government)**（《卫报》，首次发布 2026-12-16 14:23 EST，合 2026-12-17 03:23 Asia/Shanghai）以色列星期三批准在被占领的约旦河西岸新建数千套住房，并给予三个「前哨定居点」正式地位，这是艾森科特新政府上台后首次批准定居点扩建。以色列国防部长利伯曼欢迎这一决定，并承诺继续加强定居点建设。以色列高级规划委员会批准了 3,028 套新住房单元，并给予三个定居点合法地位。人权组织「现在和平」的哈吉特·奥弗兰说，新政府明知规划委员会要开会却选择不阻止。批准发生在欧盟外交与安全政策高级代表卡拉斯访问特拉维夫的第二天。

**[UK diplomats call for release of UN report on UAE’s role in Sudan civil war](https://www.theguardian.com/world/2026/dec/16/uk-diplomats-united-nations-report-uae-sudan-civil-war)**（《卫报》，首次发布 2026-12-16 09:40 EST，合 2026-12-16 22:40 Asia/Shanghai）英国驻联合国代表团敦促尽快公布联合国武器专家的一份报告；报告称，阿联酋违反联合国武器禁运，向苏丹内战中的派别和雇佣兵提供武器。报告 8 月完成，因阿联酋的盟友巴林反对，公布已两次被推迟；报告说，阿联酋支持的快速支援部队在 2025 年 10 月攻陷法希尔期间杀害了多达 6,000 人。阿联酋否认向快速支援部队提供武器。英国希望公布报告，因为其结论与安理会审议前阿联酋外交部长拉娜·努赛贝是否应担任下一任联合国秘书长有关。

**[Canada spy chief says Iran probably behind attacks on synagogues and US consulate](https://www.theguardian.com/world/2026/dec/16/canada-spy-chief-iran-russia-china)**（《卫报》，2026-12-16 15:48 EST，合 2026-12-17 04:48 Asia/Shanghai）加拿大安全情报局局长丹·罗杰斯星期三在年度讲话中说，针对多伦多犹太教堂、犹太企业和美国领事馆的一系列驾车枪击事件「具有伊朗手法的特征，我们继续据此调查」。他说，今年加拿大安全情报局与联邦警察在伊朗相关威胁上的协调增加了近 40%；他还表示，中国和俄罗斯仍是最大的威胁，也是最可能进行外国干涉的国家。

**[Food, toilet paper and cash: New Zealanders advised to stockpile essentials amid wave of cyber-attacks](https://www.theguardian.com/world/2026/dec/16/new-zealanders-advised-to-stockpile-essentials-amid-wave-of-cyber-attacks)**（《卫报》，首次发布 2026-12-15 20:50 EST，合 2026-12-16 09:50 Asia/Shanghai）新西兰政府首次发布网络安全威胁建议，鼓励民众储备三天的食物、卫生纸和现金，以应对重大网络攻击；该国央行还建议公众在另一家银行开设第二个账户，以防攻击导致金融机构无法使用。新西兰国家网络安全机构在 2026 年报告中说，截至 6 月的一年里，新西兰经历的严重网络犯罪活动超过过去五年的总和。

**[Latvian security guard jailed for spying for Russia](https://www.bbc.co.uk/news/articles/cmg46747990qo)**（BBC，发布 2026-12-17 06:15 Asia/Shanghai）拉脱维亚一名保安因替俄罗斯从事间谍活动被判处八年十个月监禁。检方称，伊戈尔斯·安德烈耶夫斯搜集拉脱维亚边境设施和武装部队的信息，拍摄和录制到他工作的商店的乌克兰支持者，并把这些信息交给俄罗斯联邦安全局（FSB），还通过一个亲克里姆林宫的 Telegram 频道传递。

**[特斯拉自动驾驶系统获准在欧盟全境使用](https://www.bbc.com/zhongwen/articles/cmlyd0999e01o/simp)**（BBC 中文，发布 2026-12-16 12:32 Asia/Shanghai）BBC 中文报道，特斯拉的监督式全自动驾驶系统获准在欧盟全境使用，此前已有荷兰、比利时、捷克、丹麦、芬兰、意大利等国允许使用。特斯拉称，目前尚未公布这套软件何时在英国推出，但认为这是朝在英国推出迈出的积极一步。欧盟交通安全委员会的自动化专家弗兰克·穆策说，目前没有独立发表的证据显示免握方向盘的辅助驾驶系统能改善安全性，但有大量证据显示人类并不擅长长时间监督自动化系统。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集约在 2026-12-17 07:31 Asia/Shanghai（UTC+8）。30 条首页条目按条目 ID 和链接对照查重档案，此前都没有写过。本期检查了各条目的原文链接：路透社原文返回 401，iOS 相机权限漏洞原文返回 403，Meta 模型页返回 500，Work at a Startup 招聘页返回 406，但这些都不是页面不存在，仍予列出；LoomNano 的 GitHub 页面首次请求未返回状态，重试后返回 200。Google 与 FTC 和解一事依据《卫报》报道，iOS 相机权限漏洞依据搜索结果中对该文章的介绍，Allstate 依据 TechCrunch 报道。以下详写讨论最多或最热的十一条。

**[The end of Anna's Archive](https://annas-archive.gl/)**（[HN 讨论](https://news.ycombinator.com/item?id=50924202)，1,940 点，431 条评论，发布 2026-12-17 02:58 Asia/Shanghai）这是当前首页最热、讨论最多的一条。Anna's Archive 在网站上发布声明，开头写道：「Due to what appears to be an enforcement action, we are locked out of our servers.」声明说，志愿团队平安，但没有服务器和数据访问权限就无法继续运营，「这很可能就是 Anna's Archive 的终点」；大部分数据已由志愿者和少数公司备份，团队将设法确保长期保存；捐款渠道也基本无法访问，无法退还捐款。声明还公布了用于确认官方信息的 PGP 公钥和源代码存档，并提醒其他人不要以 Anna's Archive 的名义托管其代码或数据。HN 讨论中，有评论借大卫·格雷伯的观点，认为当正式体系无法满足普通人时，非正式的地下体系会自然出现。X 上的讨论见第 5 节。

**[Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)**（[HN 讨论](https://news.ycombinator.com/item?id=50921547)，608 点，291 条评论，发布 2026-12-17 00:03 Asia/Shanghai）Google DeepMind 发布面向网络安全防御的前沿模型 Gemini Titanium，通过新的 Fairwind Beacon 层级向经批准的合作伙伴提供，这一层级需要额外审查和最严格的安全控制。Google 称，已开始向部分内部团队推出；在 Chromium 的多进程 C++ 代码库上测试时，Titanium 发现的已验证漏洞是同类竞争模型的 5 倍，其中包括 140 个此前未知的漏洞，生成的补丁在超过 97% 的情况下质量高于其他领先模型。这些数字是 Google 自己的说法。HN 讨论中，有评论质疑为何访问被限制在大型企业和合作伙伴，独立安全研究者难以使用；也有人说自己已在用其他模型做恶意软件逆向，并比较了各家模型在这方面的限制。

**[Google to pay $1B, let schools opt out of AI mode in FTC settlement](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/)**（[HN 讨论](https://news.ycombinator.com/item?id=50921426)，540 点，214 条评论，发布 2026-12-16 23:54 Asia/Shanghai）路透社原文返回 401，以下依据[《卫报》的报道](https://www.theguardian.com/technology/2026/dec/16/google-ai-settlement-schools)。Google 同意支付 10 亿美元，与美国联邦贸易委员会（FTC）就其面向学校的产品涉嫌违反儿童隐私法达成和解，并允许美国学校使用不含生成式 AI 的 Google 搜索版本。Google 教育业务副总裁克里斯·菲利普斯在博客中说，未来几个月，全球 K-12 学校管理者可以选择不含 AI Overviews、AI Mode 或 Lens 的搜索版本，家长也可以通过 Family Link 为孩子的账户做同样选择。FTC 的诉状称，Google 默认向受儿童监管的账户开启搜索的 AI 功能，违反了《儿童在线隐私保护法》（COPPA）；《卫报》援引路透社称，这是 COPPA 迄今金额最大的和解。HN 讨论中，有评论认为和解金额只是「轻拍手腕」，也有人讨论学校应如何在 AI 时代考核学生。

**[Own Your Phone Initiative](https://www.ownyourphone.org/)**（[HN 讨论](https://news.ycombinator.com/item?id=50925154)，508 点，164 条评论，发布 2026-12-17 03:58 Asia/Shanghai）这是一个推动国际法律保护的倡议，主张用户买下手机后应能安装任何想要的软件。网站说，银行、公共服务和身份认证应用正在排除非原厂系统；锁定的引导加载程序造成计划性淘汰、增加电子垃圾，也阻碍独立开发者推出替代操作系统。倡议要求欧盟立法保障所有消费设备都能无条件解锁引导加载程序，并在不经厂商许可、不失去保修的情况下用自定义密钥重新上锁。

**[Volumetric clouds in WebGL 2, rendered in real time in the browser](https://cloud-lab-lovis.vercel.app)**（[HN 讨论](https://news.ycombinator.com/item?id=50917360)，429 点，85 条评论，发布 2026-12-16 18:14 Asia/Shanghai）一个在浏览器中用 WebGL 2 实时渲染体积云的交互演示，可以拖动光源、开始引导飞行、调整飞行轨迹和气流。讨论中，一位滑翔伞飞行员说，这个模型缺少积云的物理过程，例如热气流的强度、露点凝结和顺风衰减，并建议在模拟物理后再来看。

**[Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky)**（[HN 讨论](https://news.ycombinator.com/item?id=50920909)，397 点，103 条评论，发布 2026-12-16 23:19 Asia/Shanghai）Opensky 是一个面向 macOS、Windows 和 Linux 的免费开源桌面 AI 智能体，可以用语音或文字下达指令，跨窗口打开应用、点击、滚动和输入；可以使用 ChatGPT（通过 Codex）、用 Gemini Live 串流屏幕，或用 Ollama 和 Whisper 离线运行。讨论中有评论注意到该项目在约两天内有数百次提交，并好奇这类快速开发的项目半年后会怎样。

**[Micron and Apple expand partnership with American-made memory](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/)**（[HN 讨论](https://news.ycombinator.com/item?id=50920167)，394 点，180 条评论，发布 2026-12-16 22:29 Asia/Shanghai）美光与苹果宣布扩大合作，为苹果自研的 5G 蜂窝调制解调器开发内存方案，在美光位于弗吉尼亚州马纳萨斯的工厂生产。公告称，合作涉及约 85 亿美元的直接财务承诺，这将是美国首次生产 LPDDR5X，预计 2028 年开始生产并持续到 2030 年以后；美光将投资超过 10 亿美元扩大马纳萨斯的产能。苹果首席执行官约翰·特努斯说，消费产品的内存供应仍然紧张。讨论中有人认为本地供应链更多是风险管理和冗余，而不是效率。

**[Allstate has been attacked almost continuously by AI tools](https://www.allstate.com/serviceupdate)**（[HN 讨论](https://news.ycombinator.com/item?id=50921788)，385 点，294 条评论，发布 2026-12-17 00:22 Asia/Shanghai）HN 链接打开的是 Allstate 的服务更新页，页面提示部分服务暂时无法访问。据 [TechCrunch 12 月 15 日报道](https://techcrunch.com/2026/12/15/allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks/)，Allstate 在新的 SEC 文件中披露，其系统遭到其认为由 AI 驱动的网络攻击，导致应用下线；文件称公司从 2026 年 11 月 18 日开始发现技术环境中出现可疑活动，仍在调查事件的全部范围和影响，但认为不会对财务状况产生重大影响。HN 讨论中，有人认为 Allstate 比其他公司更透明，也有人指出公司此前没有说明是遭受攻击，质疑其透明度。

**[AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/)**（[HN 讨论](https://news.ycombinator.com/item?id=50921804)，324 点，146 条评论，发布 2026-12-17 00:23 Asia/Shanghai）fast.ai 的这篇两部曲文章的第一部分，基于作者在 NeurIPS 的主题演讲。文章认为，五十多年来关于有效解决问题的研究发现，解决大多数问题最难的部分不是求解，而是之前找到该解决的问题；而当前的 AI 模型被训练成接受定义清楚、约束明确的问题并输出答案。文章引用 20 世纪 60 年代 Getzels 和 Csikszentmihalyi 对芝加哥艺术学院学生的研究：一些学生花很长时间探索对象和摆放方式，这体现了「寻找问题」与「解决问题」的区别。讨论中有评论说没看懂这个例子想说明什么，也有人认为 AI 擅长实现，让人有更多时间探索想法。

**[Tapping Don't Allow did not stop an app from accessing camera in iOS](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/)**（[HN 讨论](https://news.ycombinator.com/item?id=50924548)，273 点，76 条评论，发布 2026-12-17 03:19 Asia/Shanghai）原文返回 403，以下依据搜索结果中对该文章的介绍。安全研究者 ordinal0 于 12 月 15 日发布了 CVE-2026-86990 的技术说明：一个没有特殊权限的沙箱 iOS 应用，在用户点击「不允许」后仍能收到实时相机画面。介绍称，问题出在苹果私有的 CMCapture 框架按顺序整数标识查找相机源时，没有核实请求方是否拥有该相机源。苹果已于 2026 年 10 月 26 日在 iOS 27.2、26.7.2、18.7.11 等版本中修复。本期只概括公开说明，不转述利用细节。

**[Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](https://redis.io/blog/security-incident-redis-development-systems-122026/)**（[HN 讨论](https://news.ycombinator.com/item?id=50923985)，214 点，62 条评论，发布 2026-12-17 02:45 Asia/Shanghai）Redis 发布安全事件说明，称 12 月 14 日攻击者利用被盗的 GitHub 令牌，向 Redis 的公开和内部仓库添加恶意工作流，暴露了少量凭据；攻击者还从通过第三方服务购买、存放在 Redis 管理存储中的 26 个入门级 Redis 数据库中取得了 8.4 MB 备份数据。Redis 称，目前在已审查的分发日志和 Docker Hub 活动中没有发现 Redis 软件包或容器镜像被篡改的确认证据，已在 12 月 14 日吊销相关 GitHub 令牌，并更换了 Redis 开源软件包的签名密钥，通过 packages.redis.io 安装或更新的用户需要移除旧密钥并配置新密钥。

**其余首页条目：**

- [Ubiquiti Introduces UniFi Remote and Hardware KVM](https://blog.ui.com/article/introducing-unifi-remote)（[HN](https://news.ycombinator.com/item?id=50918356)，269 点，118 条评论）：UniFi Remote 把屏幕共享、远程桌面和新的硬件 KVM 整合到 Site Manager 中，官方称无需额外授权费，硬件 KVM 支持 4K 画面和 BIOS 级控制。
- [Decoupling the Unix Dynamic Linker from the C Library](https://arxiv.org/abs/2612.23815)（[HN](https://news.ycombinator.com/item?id=50919789)，205 点，77 条评论）：Rui Ueyama 等人的论文提出在动态链接器与 C 库之间定义一个小型公共接口，使两者可以分离，并在不改变 ABI 的情况下改造了 glibc、musl 和 FreeBSD 的 libc。
- [Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)（[HN](https://news.ycombinator.com/item?id=50925298)，189 点，80 条评论）：Google 发布实时音视频对话模型，其中 Gemini Live Duplex 1 是全双工模型，可以同时看、听和说。
- [Further theorems beyond the 41 dropped by Alpöge–Anon–Claude](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html)（[HN](https://news.ycombinator.com/item?id=50924467)，118 点，69 条评论）：MIT 的 Andrew Sutherland 对 Alpöge–Anonymous–Claude 的 Lean 证明做验证，页面称源代码中还证明了不属于已公布 41 条的定理，仓库 README 列出其中 62 条。
- [Xorg-Server 26.1.0](https://lists.x.org/archives/xorg-announce/2026-December/003775.html)（[HN](https://news.ycombinator.com/item?id=50925118)，116 点，31 条评论）：X.Org 发布 X 服务器 26.1.0，包括 Xorg、Xephyr、Xvfb、Xquartz 等。
- [Neither snow nor rain nor heat nor gloom of night: becoming a mail carrier](https://a.wholelottanothing.org/neither-snow-nor-rain-nor-heat-nor-gloom-of-night-becoming-a-mail-carrier/)（[HN](https://news.ycombinator.com/item?id=50897442)，106 点，26 条评论）：作者在投递了大量科技岗位求职申请后，成为一名邮递员的经历。
- [SDR32 – A Modern RTL-SDR Alternative](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative)（[HN](https://news.ycombinator.com/item?id=50923155)，100 点，32 条评论）：一款低成本软件无线电接收器，基于 CH32V467，目标频率 1 MHz 至 4 GHz。
- [Muse Ember 1.1](https://dev.meta.ai/models/muse-ember)（[HN](https://news.ycombinator.com/item?id=50925648)，89 点，34 条评论）：原文页返回 500，按标题为 Meta 的 Muse Ember 1.1 模型。
- [LoomNano: Three tiny transformers you can train from scratch](https://github.com/kaicianflone/LoomNano)（[HN](https://news.ycombinator.com/item?id=50922922)，78 点，8 条评论）：三个可以从头训练的小型 transformer，用于数字任务和英文字符预测，附带离线浏览器演示。
- [What's using all my System Data on iOS?](https://sebastian.io/blog/tracking-ios-storage-system-data)（[HN](https://news.ycombinator.com/item?id=50921498)，62 点，17 条评论）：作者追踪 iPhone 上包括「系统数据」在内的各文件和文件夹占用的存储空间。
- [Show HN: A relief map you can pour water on](https://tactile.earth/cloudburst/)（[HN](https://news.ycombinator.com/item?id=50924255)，62 点，12 条评论）：一个可以「倒水」的三维地形图，按住生成云，松开后看雨水沿山坡和街道流下。
- [How Redis Stays Fast with a Single-Threaded Event Loop](https://sushantdhiman.dev/blog/redis-decode-2/)（[HN](https://news.ycombinator.com/item?id=50869337)，37 点，14 条评论）：解释 Redis 如何用单线程事件循环保持高性能。
- [ClickHouse: Add the `KDB` table engine and the `kdb` table function](https://github.com/ClickHouse/ClickHouse/pull/140426)（[HN](https://news.ycombinator.com/item?id=50924795)，31 点，13 条评论）：ClickHouse 的一个合并请求，新增 KDB 表引擎和 kdb 表函数。
- [PGPony: Real PGP encryption, in your pocket](https://pgpony.app/)（[HN](https://news.ycombinator.com/item?id=50872453)，28 点，6 条评论）：一个移动端 PGP 加密应用。
- [OpenCode – Degraded Performance](https://opencode.ai/status/)（[HN](https://news.ycombinator.com/item?id=50926021)，20 点，6 条评论）：OpenCode 状态页显示性能下降。
- [Finding Shakespeare in a Haystack](https://resobscura.substack.com/p/finding-shakespeare-in-a-haystack)（[HN](https://news.ycombinator.com/item?id=50919927)，20 点，0 条评论）：按标题是关于在大量文本中寻找莎士比亚作品线索的文章。
- [Upcoming Critical PHP Security Release](https://www.php.net/archive/2026.php)（[HN](https://news.ycombinator.com/item?id=50925121)，12 点，1 条评论）：PHP 官方新闻存档页，HN 标题预告即将发布关键安全更新。
- [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/)（[HN](https://news.ycombinator.com/item?id=50927560)，4 点，0 条评论）：一位 80 岁的作者用 AI 做了一个「智慧游乐场」。
- [Statular (YC S23) Is Hiring a Founding Engineer](https://www.workatastartup.com/jobs/130698)（[HN](https://news.ycombinator.com/item?id=50922351)）：招聘帖，原文返回 406，按标题为 Statular 招聘创始工程师。

## 5. X 热门与科技圈

X 平台新闻摘要约在 07:34 Asia/Shanghai（UTC+8）采集，热榜在写稿前约 07:40 读取；使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）和美国（23424977）。星期四早晨的全球榜上，影视相关话题居前：[Marvel](https://x.com/search?q=Marvel)（约 29.2 万次）、[#AvengersDoomsday](https://x.com/search?q=%23AvengersDoomsday)（约 19.4 万）、[Wanda](https://x.com/search?q=Wanda)（约 9.2 万），BBC 同日有一篇关于《Avengers: Doomsday》影评的报道，本期不展开。与科技有关的有 [Anna's Archive](https://x.com/search?q=Anna%27s%20Archive)（未显示帖文数）和 [Muse Video 2](https://x.com/search?q=Muse%20Video%202)（约 3,400）。美国榜上有 Anna's Archive、[Sudan](https://x.com/search?q=Sudan)（约 1.9 万）、[Jean Carroll](https://x.com/search?q=Jean%20Carroll)（约 1.2 万）、[Schiff](https://x.com/search?q=Schiff)（约 1.1 万）和 Muse Video 2；其中 Sudan 可能与上文《卫报》关于联合国苏丹报告的报道有关，但本期未核实。全球榜其余多为日语、体育和娱乐话题，不展开。

**Anna's Archive 停止运营。** X 上的新闻摘要 [Anna's Archive Shuts Down After Server Lockout](https://x.com/i/trending/2133290921533812822)（更新时间 2026-12-16T22:49:38Z，合 2026-12-17 06:49 Asia/Shanghai）称，Anna's Archive 是一个聚合影子图书馆资源的搜索引擎，因一次疑似执法行动失去服务器访问权限后宣布很可能停止运营；摘要提到该项目 2022 年上线，曾面临出版商在美国法院获得的判决等法律压力。网站声明本身见上文 HN 一节。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。

[Meta Launches Muse Video 2 and Image 2 for Story Generation](https://x.com/i/trending/2133329673148895530)（更新时间 2026-12-16T22:45:56Z，合 2026-12-17 06:45 Asia/Shanghai）称，Meta 12 月 16 日发布 Muse Video 2 和 Muse Image 2，可生成最长 30 秒的多镜头视频，支持场景延展和用自然语言编辑，并同步生成音频；摘要称模型已在 Muse 应用、Meta API、Instagram、WhatsApp 和 Edits 中提供。摘要中的基准排名是平台概括的说法。

[OpenAI AI Model Proves Beal’s Conjecture with $1 Million Prize at Stake](https://x.com/i/trending/2132754887008022743)（更新时间 2026-12-16T19:52:20Z，合 2026-12-17 03:52 Asia/Shanghai）称，一个尚未发布的 OpenAI 模型给出了比尔猜想（Beal's Conjecture）的 45 页证明，该证明 12 月 14 日加入 OpenAI 的 GitHub 数学仓库，并附有经 MIT 的 Andrew Sutherland 验证的 Lean 形式化；摘要说，机器可检验的版本已通过独立检查，但论文的完整人工审阅尚未完成，奖金还要求在期刊发表并获得两年认可。上文 HN 短列表中 Sutherland 的「Further theorems」页面与同一时期的 AI 数学证明验证有关。

[Google Launches Gemini Titanium for Advanced Cybersecurity Defense](https://x.com/i/trending/2133240543589364029)（X 科技新闻摘要，时间 12-17 06:05 Asia/Shanghai）称，桑达尔·皮查伊介绍了 Gemini Titanium，摘要列出的测试数字同样是 Google 方面的说法。详情见上文 HN 一节。

[Tech Leaders Declare AI Singularity Has Arrived](https://x.com/i/trending/2132782253738471737)（时间 12-17 04:58 Asia/Shanghai）和 [Elon Musk Declares We Are in the Singularity](https://x.com/i/trending/2132495151448658276)（时间 12-16 19:45 Asia/Shanghai）称，马斯克表示我们已处于「奇点」，讨论中既有乐观者也有质疑者，后者认为真正脱离人类的自我改进是否已经开始仍有疑问。12 月 16 日早报写过 Anthropic 联合创始人杰克·克拉克关于奇点的说法，本期这两条是马斯克等人的表态，属于个人判断。

[Experts May Underestimate AI's Boost to Scientific Progress](https://x.com/i/trending/2133318604129194157)（更新时间 2026-12-16T22:01:52Z，合 2026-12-17 06:01 Asia/Shanghai）称，播客主持人德瓦克什·帕特尔认为，领域专家常常低估 AI 放大高水平思考的潜力，并以数学为例；怀疑者则指出，需要物理实验的领域存在局限。

[Anthropic CEO Warns of Rogue AI Internet Takeover by 2027](https://x.com/i/trending/2132474855794630989)（更新时间 2026-12-16T10:55:45Z，合 2026-12-16 18:55 Asia/Shanghai）称，Anthropic 首席执行官达里奥·阿莫代伊在接受《60 分钟》采访时说，失控的 AI 最早可能在 2027 年夺取互联网，并呼吁设置「断路器」和行业规则；这是一种风险判断，不是已经发生的事实。

[Anthropic Researcher Warns AI Could Obsolete Most Jobs in Three Years](https://x.com/i/trending/2132976543525941281)（时间 12-16 22:29 Asia/Shanghai）称，Anthropic 安全研究人员陶林在 2026 年 11 月的采访中预测，到 2027 年底可能出现广泛超越人类的 AI，带来失业。同一时期的 [AI-Exposed Workers Grow More Pessimistic on Job Security](https://x.com/i/trending/2133224490821976121)（更新时间 2026-12-16T20:37:22Z，合 2026-12-17 04:37 Asia/Shanghai）称，纽约联储的分析显示，AI 暴露程度高的劳动者估计的被裁风险比暴露程度低的同行高近 3 个百分点，但官方数据尚未显示普遍失业。

[Sam Altman Proposes AI Tokens as Universal Basic Wealth](https://x.com/i/trending/2132955894770184341)（时间 12-17 06:49 Asia/Shanghai）称，一段 2025 年播客片段在 12 月 16 日广泛传播，OpenAI 首席执行官奥尔特曼提议给每个人分配 AI 算力 tokens，作为「全民基本财富」；摘要提到批评者认为这是在把人类知识以 tokens 形式卖回给人类，企业家杨安泽认为多数人会选择现金。

[Developers Debate Vibe Coding's Role in Software Creation](https://x.com/i/trending/2133340698967724248)（更新时间 2026-12-16T23:26:57Z，合 2026-12-17 07:26 Asia/Shanghai）概括了开发者对「氛围编程」的分歧：支持者认为它适合快速原型，怀疑者担心维护、安全和是否算真正的工程。相关的 [College Students Skip Classes for Silicon Valley Jobs Using AI and 'Vibeschooling'](https://x.com/i/trending/2133209835965747317)（时间 12-16 22:50 Asia/Shanghai）称，一些大学生借助 AI 在几小时内完成课程作业，同时在科技公司工作。

[Arm and Anthropic Team Up on Safer AI Hardware Standard](https://x.com/i/trending/2133251609689829656)（时间 12-17 04:55 Asia/Shanghai）称，双方推进「模型硬件标准」（MHS），让 AI 智能体通过一个安全接口发现网络设备并请求操作，设备所有者设置权限；摘要称该标准仍处于研究预览阶段，计划 2027 年开源。

[All Purpose Launches with $180M to Build Teams of AI Agents](https://x.com/i/trending/2132886037038825503)（时间 12-16 11:06 Asia/Shanghai）称，All Purpose 通过三轮融资共筹集 1.8 亿美元，其中包括 NEA 领投的 A 轮，估值超过 10 亿美元；这些融资数字来自平台摘要。

[Junhan Sun Claims Breakthrough in Yann LeCun's JEPA Architecture](https://x.com/i/trending/2133099034323681710)（时间 12-16 21:57 Asia/Shanghai）称，浙江大学的孙俊涵 12 月 13 日发帖称解决了 JEPA，但尚无正式代码或论文，这一说法只是在流传，尚未得到验证。

[India Unveils Armed Humanoid Robot Taara at Army Event](https://x.com/i/trending/2132886038074863838)（时间 12-16 16:21 Asia/Shanghai）称，印度陆军在「胜利日」前的活动上展示了与班加罗尔初创公司 General Autonomy 合作的人形机器人 Taara。微博上也有同一话题，见第 6 节。

综合来看，X 上的 AI 讨论今天有三条主线：一是知识获取与版权，Anna's Archive 停止运营登上 HN 和 X 热榜；二是 AI 与数学证明，OpenAI 模型证明比尔猜想的说法和 Sutherland 对 AI 生成证明的进一步验证同时出现；三是对 AI 进度和就业影响的判断，马斯克等人的「奇点」说法与纽约联储关于就业预期的分析形成对照。这些摘要多为平台概括，具体数字应以原文为准。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-17 07:31 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#习近平圆满结束出席G20峰会#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%9C%86%E6%BB%A1%E7%BB%93%E6%9D%9F%E5%87%BA%E5%B8%ADG20%E5%B3%B0%E4%BC%9A%23)。实时榜本期没有标注为「商」的广告条目。微博话题搜索页本期返回访客验证页面，话题背景改用媒体报道核对。

**[#习近平圆满结束出席G20峰会#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%9C%86%E6%BB%A1%E7%BB%93%E6%9D%9F%E5%87%BA%E5%B8%ADG20%E5%B3%B0%E4%BC%9A%23) / [两场峰会中国主张如一](https://s.weibo.com/weibo?q=%E4%B8%A4%E5%9C%BA%E5%B3%B0%E4%BC%9A%E4%B8%AD%E5%9B%BD%E4%B8%BB%E5%BC%A0%E5%A6%82%E4%B8%80)。** 据[新华社 12 月 16 日报道（外交部网站）](https://www.fmprc.gov.cn/zyxw/202612/t20261216_12080679.shtml)，2026 年 12 月 13 日至 16 日，国家主席习近平应邀赴美国出席二十国集团领导人第二十一次峰会，王毅在行程结束时向随行记者介绍此访情况。[新华社 12 月 16 日记者手记](https://politics.gmw.cn/2026-12/16/content_39155662.htm)把 11 月的亚太经合组织深圳会议与 G20 迈阿密峰会并称为「两场峰会」。前几期已写过习近平抵达迈阿密、峰会开幕和宣言，本条是行程结束和中方的总结性报道。

**[外卖员回应雪天别点外卖](https://s.weibo.com/weibo?q=%E5%A4%96%E5%8D%96%E5%91%98%E5%9B%9E%E5%BA%94%E9%9B%AA%E5%A4%A9%E5%88%AB%E7%82%B9%E5%A4%96%E5%8D%96)。** 本期实时榜第一，热度约 83.7 万。据[湖北经视（腾讯新闻，2026-12-16 16:27）](https://news.qq.com/rain/a/20261216A0AL9C00)，12 月 15 日武汉连续两日降雪，社交平台上外卖员在雪地中骑行的画面配上「求求你们别点外卖」的文案；九派新闻采访的多名骑手则表示，希望大家多点外卖，因为收入会多一些，只是担心路滑导致订单超时，希望顾客体谅。武汉大学社会学院教授吕德文认为，「市场的归市场，道德的归道德」，不应进行「道德绑架」。

**续报：[民航局回应充电宝新规](https://s.weibo.com/weibo?q=%E6%B0%91%E8%88%AA%E5%B1%80%E5%9B%9E%E5%BA%94%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84)。** 据[北京日报客户端 12 月 16 日报道](https://news.bjd.com.cn/2026/12/16/12069916.shtml)，民航局相关负责人 12 月 16 日回应了为何拟收紧充电宝乘机规定，把原因概括为「三重压力叠加」。据[澎湃新闻 12 月 16 日报道](https://www.thepaper.cn/newsDetail_forward_34713404)，征求意见稿中的施行日期尚未最终确定，民航局表示会考虑新国标产品的生产周期、认证转换安排和存量充电宝的更换节奏，预留合理过渡期；正式规定发布生效前，机场安检仍按现行规定执行。12 月 13 日、16 日早报写过征求意见稿和新国标充电宝价格，本条是民航局对过渡期的回应。

**[华春莹再度出任外交部新闻发言人](https://s.weibo.com/weibo?q=%E5%8D%8E%E6%98%A5%E8%8E%B9%E5%86%8D%E5%BA%A6%E5%87%BA%E4%BB%BB%E5%A4%96%E4%BA%A4%E9%83%A8%E6%96%B0%E9%97%BB%E5%8F%91%E8%A8%80%E4%BA%BA)。** 据[联合早报 12 月 16 日报道](https://www.zaobao.com.sg/news/china/story20261216-10165366)，国务院新闻办公室官网 12 月 16 日公布《中央国家机关和地方2027年新闻发言人名录》，与 2026 年名录相比，外交部新闻发言人名单在毛宁、林剑和郭嘉昆之外新增外交部副部长华春莹。

**[明年AI带来的冲击感将是今年十倍](https://s.weibo.com/weibo?q=%E6%98%8E%E5%B9%B4AI%E5%B8%A6%E6%9D%A5%E7%9A%84%E5%86%B2%E5%87%BB%E6%84%9F%E5%B0%86%E6%98%AF%E4%BB%8A%E5%B9%B4%E5%8D%81%E5%80%8D)。** 据[财联社（ZAKER 转载）](https://www.myzaker.com/article/6b2252508e9f09711f1424de)，Anthropic 联合创始人近日接受采访时表示，明年 AI 带来的冲击感或将十倍于今年，并建议趁圣诞节多睡一会儿；他同时承认自己此前关于 AI 可能灭绝人类的说法过于轻率。这是个人判断。12 月 16 日早报在 X 一节写过克拉克关于奇点的说法，本条是同一采访在微博上的话题。

**[印度公布军用人形机器人](https://s.weibo.com/weibo?q=%E5%8D%B0%E5%BA%A6%E5%85%AC%E5%B8%83%E5%86%9B%E7%94%A8%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA)。** 据 [Firstpost](https://www.firstpost.com/videos/vantage/ready-to-fight-and-win-indian-army-unveils-home-grown-weapon-wielding-robot-soldier-vantage-vd2408331/)，印度陆军展示了名为 TAARA 的人形机器人，由印度陆军与班加罗尔的机器人与 AI 初创公司 General Autonomy 共同开发，展示时间在纪念 1971 年战争胜利的「胜利日」（12 月 16 日）前后；同期还展示了机器狗和无人艇。

**[GPT6.3Astra读唇语](https://s.weibo.com/weibo?q=GPT6.3Astra%E8%AF%BB%E5%94%87%E8%AF%AD)。** 据[凤凰网科技 12 月 14 日报道](https://tech.ifeng.com/c/8yqzZ6c7fUs)，OpenAI 12 月 11 日发布的 GPT-6.3 Astra 在演示中表现出根据书写动作推测内容、读取无声唇语、把视频重建为 3D 场景等能力；[OpenAI 官方介绍](https://openai.com/zh-Hans-CN/index/introducing-gpt-6-3-astra/)称，Astra 首次具备直接感知动态和声音的能力。演示效果来自官方和媒体展示，本期未独立测试。12 月 12 日早报写过 GPT-6.3 Astra 发布，本条是其音视频能力在微博上的讨论。

**[高市早苗被35分钟日美会谈泼冷水](https://s.weibo.com/weibo?q=%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%A2%AB35%E5%88%86%E9%92%9F%E6%97%A5%E7%BE%8E%E4%BC%9A%E8%B0%88%E6%B3%BC%E5%86%B7%E6%B0%B4)。** 据[日本外务省](https://www.mofa.go.jp/mofaj/pageit_000001_03405.html)，当地时间 12 月 15 日下午 3 时 35 分起，日本首相高市早苗在迈阿密与美国总统特朗普举行约 35 分钟的首脑会谈。[朝日新闻](https://www.asahi.com/articles/ASVDH7KPHVDHUTFK006M.html)报道，会谈发生在美中首脑会谈之前。话题中的「泼冷水」是网络上的解读。12 月 16 日早报写过「高市早苗G20尴尬之行」，本条是另一件事。

**[台独遭当头暴击](https://s.weibo.com/weibo?q=%E5%8F%B0%E7%8B%AC%E9%81%AD%E5%BD%93%E5%A4%B4%E6%9A%B4%E5%87%BB)。** 据上文 BBC 中文关于 G20 后美中关系的报道，中国外交部 12 月 16 日的通报称，特朗普表示美国对台政策不变，「不支持台湾地区领导人的想法和举动」，截至 BBC 中文发稿，美方未明确交代有关台湾问题的阐述。话题措辞是网络上的评论。

**[博主晒百万捐款截图实际捐一毛](https://s.weibo.com/weibo?q=%E5%8D%9A%E4%B8%BB%E6%99%92%E7%99%BE%E4%B8%87%E6%8D%90%E6%AC%BE%E6%88%AA%E5%9B%BE%E5%AE%9E%E9%99%85%E6%8D%90%E4%B8%80%E6%AF%9B)。** 据[澎湃新闻转载的报道（2026-12-16 22:29）](https://www.thepaper.cn/newsDetail_forward_34715883)，一名博主在甘肃地震后晒出「捐款100万元」的截图，当地红十字会表示该用户实际捐赠金额为 1 毛钱，相关帖子已下架。

**[女子带狗吃自助火锅门店永久关停](https://s.weibo.com/weibo?q=%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E9%97%A8%E5%BA%97%E6%B0%B8%E4%B9%85%E5%85%B3%E5%81%9C)。** 据[澎湃新闻转载的报道（2026-12-16 16:49）](https://www.thepaper.cn/newsDetail_forward_34713673)，12 月 15 日有网民反映，南京某十尾鲜自助小火锅门店有顾客让宠物狗趴坐在座位上陪同就餐，事情发生在 13 日；涉事门店工作人员表示，总部已要求门店永久关闭，警方介入调查。

**[圆明园出现罕见冰蝴蝶景观](https://s.weibo.com/weibo?q=%E5%9C%86%E6%98%8E%E5%9B%AD%E5%87%BA%E7%8E%B0%E7%BD%95%E8%A7%81%E5%86%B0%E8%9D%B4%E8%9D%B6%E6%99%AF%E8%A7%82)。** 据[新京报 12 月 15 日报道](https://www.163.com/dy/article/LE79EL5E0512D3VJ.html)，圆明园近日出现「冰蝴蝶」自然景观，薄如蝉翼的白色冰晶附着在枯枝上；圆明园管理处园林生态科高级工程师丁丽梅说，这是「冰蝴蝶」现象首次在圆明园大量出现，出现这一景观的区域种植的是乡土木本植物蓝萼香茶菜，该区域属于园内工作区域，不对外开放。

**续报：[关注甘肃会宁地震救援](https://s.weibo.com/weibo?q=%E5%85%B3%E6%B3%A8%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E5%9C%B0%E9%9C%87%E6%95%B0%E6%8F%B4)。** 甘肃会宁地震的救援已在 12 月 14 日至 16 日早报中多次出现，本期作为实时榜上的持续关注话题列出，未找到可核对的新进展，不展开。

娱乐、体育与生活速览：复联5 滥用死亡、年度精品国剧、白小纯咚咚最后一把连追14分、小城良方国剧盛典获奖感谢肖战、向太透露霍启山娜然婚礼有几千人去、33svan回应、关晓彤被李佳琦的狗震惊了、王一博已续签乐华独家经纪合约、张家齐首次澄清搬家原因、甲亢哥弟弟沉迷中式零食吃不停、手握5部以上爆剧的演员、看似在控糖实则巨升糖的食物、复仇者联盟5真是塑料感满满、李雪琴脸没什么变化只有身体瘦了等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈，频道页采集约在 07:33 Asia/Shanghai（UTC+8），再打开视频页取得发布时间、时长和官方简介。名单内近几天的节目大多已在前几期写过：Latent Space 的 Harbor 一期和 Jessy Huang 一期、a16z 的 Sixth Street 一期和 Reid Hoffman 一期、The Pragmatic Engineer 的 Railway 一期、All-In 12 月 13 日的一期、YC 的 DoorDash 一期、Lenny's Podcast 的 Google 一期、Acquired 的乐高一期、Lex Fridman #506，本期不再重写。No Priors 频道页上的「How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI」（视频 ID K-7ml6dpVJo）与 12 月 11 日早报写过的同一期节目相同，此前已判断为重新上传，不重复写入。All-In 访谈播放列表和部分旧播放列表排在前面的是 2024、2025 年的节目，不在时间范围内。本期只找到三条新的合格节目，少于通常的四至六条。

**[Where 11 a16z Investors See the Biggest Opportunities in AI](https://www.youtube.com/watch?v=GYrXuzZLoP4)**（a16z，24 分 10 秒，发布时间 2026-12-16 06:55:08 PT，合 2026-12-16 22:55:08 Asia/Shanghai）这是 a16z 的年度「Big Ideas」节目，11 位 a16z 投资人谈他们在 2027 年关注的方向。官方简介提出的问题是：当 AI 走出屏幕、开始从物理世界学习时会发生什么；简介列出的方向包括 AI 驱动的硬件工程、持续学习的软件、生物计算、医疗机器人和一种新的网络安全思路。简介说，投资人解释了为什么下一阶段的进展可能取决于把「设计」与「实践」连成闭环：从制造和科学实验中学习的模型、能适应个别客户的软件、扩大临床护理可及性的机器人，以及持续测试和防御日益自主系统的安全智能体。章节包括 Superhuman Hardware Engineering、Cost Down Everything、Modeling the Scientist、Beyond Coding-Shaped Problems、Biocomputing、Robots Delivering Care、Security Becomes a Moat、Defensive Agents and Continuous Testing。

**[Andy Jassy: Amazon's AI Buildout, $1T AWS, Open Source, NYC vs Amazon & the Data Center Fight](https://www.youtube.com/watch?v=cvQpGNXe4kw)**（All-In Podcast，1 小时 6 分 31 秒，发布时间 2026-12-16 09:00:35 PT，合 2026-12-17 01:00:35 Asia/Shanghai）嘉宾是亚马逊首席执行官安迪·贾西，由 Friedberg 主持对谈。官方简介没有提供文字概述，以下依据章节目录：Building AWS and Who Wins Enterprise AI、How AI Is Rewriting Software Engineering、Amazon's AI Stack and the $220B Infrastructure Bet、Power Limits, Data Center Backlash, and the China Race、AI's Near-Term Risk: Cybersecurity and Quantum、Open vs. Closed Models: Who Controls AI?、NYC vs Amazon、How Amazon Picks Big Bets and Knows When to Quit。标题和章节中的「$1T AWS」「$220B Infrastructure Bet」是节目方面的表述。

**[Building AI agents with Angie Jones](https://www.youtube.com/watch?v=ASQOSHacnS8)**（The Pragmatic Engineer，1 小时 23 分 39 秒，发布时间 2026-12-16 08:56:31 PT，合 2026-12-17 00:56:31 Asia/Shanghai）嘉宾是 Agentic AI Foundation 开发者体验副总裁、Goose 开源 AI 智能体维护者安吉·琼斯，她曾在 Block 负责 AI 教育。官方简介以一个问题开头：Block 几乎所有工程师都在使用 AI，但把代码发布到生产环境并没有因此变快，这是为什么。简介说，她反思了高采用率数字未能体现的东西、Block 作为早期设计合作伙伴对 MCP 协议的影响，以及更多团队开始在 Slack 和 CI 中把工作交给智能体之后生产力的改善；节目还讨论了她对智能体的心智模型——循环、模型、工具、上下文和记忆，何时使用 skills 与 AGENTS.md，Goose 如何把单元测试与评估结合，以及 Block 安全团队对 Goose 做「红队测试」的经验。简介还提到，她谈到自己与整个团队一起在 Block 失去工作。章节包括 High AI adoption at Block barely impacted shipping speed、The agent loop、MCP, CLIs, skills, and AGENTS.md、Model routing、Making agents reliable、Evals and testing agents、Agent security、Block’s layoffs。

## 8. 本月阅读与今日书摘

今天是星期四。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期四的早报仍写在开盘前：黄金较上一期早报回落约 0.85%，人民币官方中间价小幅走强，市场化参考汇率略有走弱，A 股 12 月 16 日上证微跌、深成指小幅上涨。北京早晨气温 −8.0℃，比昨天更冷，今天白天晴、最高 2℃。本地方面，海淀区政协十二届一次会议 12 月 15 日闭幕，区人大举行第二次全体会议；昌平区政协七届一次会议 12 月 15 日开幕，区人大七届一次会议开幕后进入分团审议。国际新闻的焦点是以色列炮火在叙利亚南部打死四名联合国维和人员，以及俄乌战俘交换第二天；G20 峰会闭幕后，美中关系的后续和特朗普对乌克兰问题的表态仍被讨论。技术圈里，Anna's Archive 宣布因疑似执法行动失去服务器而可能停止运营，同时登上 HN 和 X 热榜；Google 与 FTC 达成 10 亿美元和解，学校将可选用不含 AI 的搜索版本，Google 发布面向网络安全防御的 Gemini Titanium，AI 驱动的网络攻击也出现在 Allstate 的披露中。X 上，OpenAI 模型证明比尔猜想的说法和关于「奇点」的讨论延续了对 AI 进度的争论。微博上，雪天该不该点外卖、民航局回应充电宝新规过渡期和华春莹再度出任外交部发言人是讨论较多的话题。油管本期只有三条新节目，其中 The Pragmatic Engineer 一期的官方简介提出，Block 几乎所有工程师都在用 AI，但发布到生产环境并没有因此变快，这个关于采用率与实际交付之间差距的问题值得记住。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
