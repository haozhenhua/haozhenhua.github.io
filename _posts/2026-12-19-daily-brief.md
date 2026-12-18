---
layout: post
title: "早报 · 2026-12-19"
date: 2026-12-19 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-19 07:29:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/19/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 19 日（星期六）的定时早报。金融市场和北京市区天气首次采集约在 07:29 Asia/Shanghai（UTC+8），写稿前约 07:38 又刷新了一次，金融与天气数值以 07:38 这次刷新为准；国际 RSS、Hacker News、微博热搜和海淀区、昌平区本地新闻列表约在 07:29–07:30，油管频道页约在 07:31，X 热榜和平台新闻摘要约在 07:35。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 用 curl 请求时返回 403，改用其他抓取方式读取同一 RSS 后成功，本期照常列入；《卫报》和《纽约时报》正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。BBC 中文 RSS 条目链接为繁体路径，本期引用时改用对应的简体正文页。东方财富行情接口本期返回 502，A 股读数改用腾讯财经，并与新浪财经核对，两者一致。微博接口本次按模板要求带上请求头后返回成功；微博话题背景改用媒体报道的网页搜索结果核对。Hacker News 原文链接中，therecord.media 和 AP 的页面返回 403，路透社页面返回 401，都不是页面不存在，仍予列出。今天是星期六，A 股休市：上证指数与深证成指采用最近一个交易日 12 月 18 日（星期五）的收盘价；人民币中间价采用最近一个发布日 12 月 18 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期六，A 股休市，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,657.75 美元/盎司 | 较上一期早报（2026-12-18 07:36:58 Asia/Shanghai (UTC+8)）−30.99（−0.84%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3657.75，报价单位为美元/盎司；上一期早报入库的同源读数为 3,688.74。接口 updatedAt 为 2026-12-18T23:38:10Z（合 2026-12-19 07:38:10 Asia/Shanghai）。07:29 首次采集时同为 3,657.75。 | 采集 2026-12-19 07:38:39 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7060 | 较上一发布日（2026-12-17）的 6.7087 下调 0.0027 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 18 日（星期五）已公布的中间价；今天是星期六，不是中间价发布日。同批返回的上一发布日为 12 月 17 日的 6.7087，再上一发布日 12 月 16 日为 6.7061。 | 采集 2026-12-19 07:38 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.713024 | 较上一期早报（2026-12-18 07:36:58 Asia/Shanghai (UTC+8)）+0.001143（+0.017%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Fri, 18 Dec 2026 00:02:31 +0000（合 2026-12-18 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Sat, 19 Dec 2026 00:35:41 +0000（合 2026-12-19 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 18 日这次日更。上一期早报入库的市场化参考汇率为 6.711881，其接口更新时间为 2026-12-17 08:02:32 Asia/Shanghai。 | 采集 2026-12-19 07:38 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,619.74 | 较昨收 3,616.04 +3.70（+0.10%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 18 日（星期五）收盘价，开盘 3,625.95，最高 3,641.24，最低 3,603.73，行情时间戳 20261218161427。今天是星期六，A 股休市，本期采用最近一个交易日（12 月 18 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,619.7400、+3.6976、+0.10%，一致；东方财富本期返回 502，未能核对。 | 采集 2026-12-19 07:38 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,722.55 | 较昨收 10,813.23 −90.68（−0.84%） | 同一组腾讯财经接口，12 月 18 日收盘价，开盘 10,909.47，最高 10,917.91，最低 10,692.83，行情时间戳 20261218161406。新浪财经交叉核对为 10,722.55、−90.681、−0.84%，一致。 | 采集时间同上 |

黄金读数较上一期早报回落约 0.84%，回吐了上一期所记约 0.61% 的涨幅还有余；本栏只记录读数，不对涨跌原因作判断。市场化参考汇率较上一期早报高 0.001143，人民币对美元的市场化参考价小幅走弱。官方中间价更新为 12 月 18 日的 6.7060，较上一发布日 12 月 17 日下调 0.0027，方向与市场化参考汇率相反，两者口径不同，不宜直接比较。A 股 12 月 18 日收盘涨跌不一：上证上涨约 0.10%，深成指下跌约 0.84%；周末休市，下一次交易在 12 月 21 日（星期一）。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期两次请求均成功，本期数值取 07:38 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/19 07:25）：气温 −3.5℃，体感 −7.4℃，东北风、微风、风速 2.0 米/秒，湿度 37%，气压 1035.0 百帕，降水量 0.0。采集时间为 2026-12-19 07:38 Asia/Shanghai（UTC+8）。07:29 首次采集时（源站 lastUpdate 2026/12/19 07:15）气温 −3.9℃，体感 −7.8℃，东北风、微风、风速 2.0 米/秒，湿度 40%。预警列表本期为空。

**今日（12 月 19 日，星期六）预报：** 白天晴，最高 1℃，北风微风；夜间晴，最低 −8℃，西南风微风。

**未来 2–3 天展望：**

- 12 月 20 日：白天晴，最高 2℃，西风微风；夜间晴，最低 −8℃，北风微风。
- 12 月 21 日：白天晴，最高 3℃，西南风微风；夜间晴，最低 −7℃，北风微风。
- 12 月 22 日：白天晴，最高 3℃，东北风微风；夜间晴，最低 −7℃，北风微风。

早晨实况 −3.5℃，与昨天同一时段的 −4.0℃ 接近。今天白天最高 1℃，未来三天白天都预报晴，最高气温逐日升到 3℃，夜间最低在 −7℃ 到 −8℃ 之间。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区方面，区政府网站 12 月 18 日更新了「十五五」时期城市更新规划、高质量孵化器管理办法征求意见、区领导调研社会工作等稿件；海淀区两会已在前几期写过闭幕和选举结果，本期不再重复。昌平区方面，区政协七届一次会议 12 月 17 日闭幕，区七届人大一次会议 12 月 18 日通过各项决议，另有合成生物制造产业、创新型中小企业认定和街镇治理等稿件。

#### 海淀区

**[北京市海淀区人民政府关于印发《海淀区“十五五”时期城市更新规划》的通知](https://zyk.bjhd.gov.cn/zwdt/zcwj/202612/t20261218_4840940.shtml)**（海淀区人民政府，文件发布日期 2026-12-07，本期见于区政府网站政策文件栏）规划以建设世界领先科技园区为牵引，提出到 2027 年探索建立常态化体检、组团化推进、全闭环运营的可持续城市更新模式，到 2030 年力争成为在全国具有显著影响力的城市更新示范区。主要指标包括：五年累计更新老旧、低效楼宇不少于 100 万平方米，低效产业园区、老旧厂房不少于 75 万平方米，老旧商业街区和传统商业设施不少于 50 万平方米；城中村改造不少于 9 个，一刻钟社区服务圈覆盖率达到 100%，实施综合化城市更新组团项目不少于 15 个。配套的[一图读懂](https://zyk.bjhd.gov.cn/zwdt/zcjd/202612/t20261218_4840942.shtml)同日列在政策解读栏。

**[关于对《海淀高质量孵化器管理办法（2026年修订）》公开征集意见的公告](https://zyk.bjhd.gov.cn/zwdt/ygk/202612/t20261218_4841049.shtml)**（中关村科学城管委会，2026-12-18 20:42）中关村科学城管委会称，为巩固企业孵化服务效能、引进和建设新型孵化器，并落实《公平竞争审查条例》《地方财政补贴负面清单（2026年版）》等要求，草拟了该办法修订稿，向社会公开征求意见。公告正文写的征集时间是「2025年 12 月 18 日至 12 月 24 日」，与公告日期 2026 年 12 月 18 日不一致，原文如此，这里照录并提示读者留意。

**[区领导围绕“落实区第十四次党代会精神，以高质量党建引领高质量发展”调研社会工作](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261218_4840907.shtml)**（海淀时报，2026-12-18 08:50）12 月 17 日，区委书记王少峰调研社会工作并主持召开区委专题会。他先到清河街道的海小筑·美合驿城市公寓，了解公寓通过「清河夜校·小哥学堂」和积分参与治理活动，把安居保障转化为新就业群体参与共建共治的做法；随后到西三旗街道建材东里社区，察看党群服务中心、养老助餐「中央厨房」等。同一系列的调研此前已覆盖宣传思想文化、组织、统战、政法等系统，本条是社会工作系统这一站。

**[海淀探索大中小学艺术疗愈协同育人新路径](https://zyk.bjhd.gov.cn/ywdt/bmdt/202612/t20261218_4840955.shtml)**（区教委，2026-12-18 11:02）12 月 15 日，「以美润心·健康成长」大中小学艺术疗愈协同育人实践研讨会在北京大学附属中学举行，高校专家、各区及外省市案例学校代表、海淀区「艺术疗愈」群体课题校代表等参加，围绕艺术疗愈的理论研究、课程建设、实践应用与协同育人交流，探索美育与心理健康教育的融合。

**[“长河共读”荣获2026年市、区两级“终身学习品牌项目”](https://zyk.bjhd.gov.cn/ywdt/jzdt/202612/t20261218_4840958.shtml)**（紫竹院街道，2026-12-18 11:12）在北京市第二十二届全民终身学习活动周系列评选中，紫竹院街道「长河共读」全民阅读项目获评 2026 年北京市「终身学习品牌项目」，同时获得海淀区终身学习品牌奖项。稿件称，项目联动辖区 22 个社区及文旅单位、学校、商圈、协会等。

#### 昌平区

**续报：[中国人民政治协商会议北京市昌平区第七届委员会第一次会议闭幕](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121720252375615/index.html)**（北京昌平 APP，2026-12-17）12 月 17 日上午，区政协七届一次会议完成各项议程后闭幕。会议宣布选举结果：蒋达峰当选区政协七届委员会主席，王建、宁澈、桑先军、鲍志华、金圣海、李永峰当选副主席，杨玉文当选秘书长，另有 49 人当选常务委员。区委书记甘靖中代表区委祝贺并讲话。前几期早报写过这次会议的预备会议、开幕和委员讨论，本条是会议闭幕和选举结果。

**续报：[北京市昌平区第七届人民代表大会第一次会议主席团举行第七次会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121817204378802/index.html)**（北京昌平 APP，2026-12-18）12 月 18 日，区七届人大一次会议主席团举行第七次会议，听取计票结果报告并确定选举结果，还听取了各代表团审议各项决议草案情况的汇报。同日发布的[关于政府工作报告的决议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121820300980278/index.html)注明 12 月 18 日经大会通过，批准区长刘晓东所作的政府工作报告；同批发布的还有关于计划、预算、人大常委会、法院、检察院工作报告的决议。12 月 17 日的[第二次全体会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121719325017869/index.html)上，区人大常委会主任王燕庆作了常委会工作报告。前几期写过这次大会的预备会议和代表团审议，本条是大会后期的选举结果确认和决议通过。截至本期采集，区政府网站列表中尚未见到这次大会闭幕的稿件。

**[昌平合成生物制造产业收入，今年破百亿！](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121714012727852/index.html)**（北京昌平 APP，2026-12-17）稿件援引区政府工作报告说，昌平「成功打造7个百亿级产业集群」，继机器人、美丽健康等产业之后，合成生物制造产业收入也将于今年底突破百亿级。稿件称，昌平目前合成生物制造企业已超 200 家，获评全国首个合成生物制造领域「国家中小企业特色产业集群」，并吸引中粮、丹纳赫、华熙生物等企业落地。

**[17家！昌平新增一批北京市创新型中小企业](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026121809464735319/index.html)**（区投资促进服务中心，2026-12-18）2026 年度第十二批北京市创新型中小企业认定名单中，全市共有 232 家企业入选，其中昌平区 17 家。

**[东小口镇联合夜查渣土车 回应群众诉求](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121716455212337/index.html)**（北京昌平 APP，2026-12-17）针对居民反映的奥北公园西路夜间大车噪音问题，东小口镇多部门联动开展夜间专项执法，重点核查渣土车电子运单、密闭运输和行驶规范，当晚查处无电子运单渣土车 1 辆。

**[从“追声”到“降噪” 北七家镇望都新地社区用心抚平邻里隔阂](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121817201360107/index.html)**（北京昌平 APP，2026-12-18）北七家镇望都新地社区居民反映夜间楼内异响扰民。社区经两轮逐层走访、张贴降噪提示，把声源锁定在三层一户新入住的租户，历时半个月化解了这起邻里噪音纠纷。

## 3. 全球头条

《卫报》World RSS 本次 curl 请求返回 403，改用其他抓取方式读取同一 RSS 后成功，本期列入。《纽约时报》和《卫报》只根据 RSS 标题与摘要改写。路透社、美联社本期不可用。此前已写过的爱泼斯坦档案法案、英国上议院改革、梁杰财案此前进展等，不再重写；曼乔内案量刑、克里米亚大桥遇袭、秘鲁山体滑坡和梁杰财案有新进展，以续报记录。

**续报：[Luigi Mangione sentenced to more than 35 years in prison for killing healthcare CEO](https://www.bbc.co.uk/news/articles/ck1l00re22gyo)**（BBC，发布 2026-12-18 22:41 UTC，合 2026-12-19 06:41 Asia/Shanghai）路易吉·曼乔内（Luigi Mangione）因跟踪并杀害联合健康集团高管布赖恩·汤普森（Brian Thompson）被判处 35 年以上联邦监禁，另有 5 年监督释放，并须接受心理健康治疗。28 岁的他今年 8 月已就 2024 年这起案件的跟踪指控认罪。检方和汤普森家属要求终身监禁，其律师此前请求最高 25 年。BBC 说，联邦刑期将与其他判决同时执行，他仍面临包括谋杀在内的州级审判。12 月 6 日早报写过律师请求最高 25 年刑期，本条是量刑结果。

**[US soldier found guilty of wire fraud in $400,000 bet on Maduro's ouster](https://www.bbc.co.uk/news/articles/cwkgrrjdgek1o)**（BBC，发布 2026-12-18 23:17 UTC，合 2026-12-19 07:17 Asia/Shanghai）美国特种部队士兵甘农·肯·范戴克（Gannon Ken Van Dyke）因在预测平台 Polymarket 上押注委内瑞拉前领导人马杜罗被推翻、获利 40 多万美元，被判电信欺诈罪成立，但另外四项罪名被判无罪，其中包括非法利用机密政府信息谋取私利。检方称他利用参与 1 月突袭马杜罗住所获得的信息下注；辩方不否认下注，但称他依据的是公开报道。电信欺诈罪最高可判 20 年联邦监禁。

**续报：[Ukraine strikes Russian bridge to Crimea, Russia says](https://www.bbc.co.uk/news/articles/cvglrr7804rro)**（BBC，RSS 时间 2026-12-19 05:45 Asia/Shanghai）俄罗斯方面称，乌克兰夜间袭击了连接俄罗斯与克里米亚的克里米亚大桥，俄方任命的克里米亚负责人谢尔盖·阿克肖诺夫说列车一度停运，俄罗斯交通部称已恢复。俄罗斯副总理马拉特·胡斯努林说「没有造成严重损坏」，没有人员受伤的报告。BBC 提到，一个月前乌克兰已摧毁这座大桥的公路部分和两座拱之一。乌克兰方面没有就此次袭击表态。11 月中下旬早报写过当时的克里米亚大桥遇袭，本条是新一轮袭击。

**[Chile firefighters and forestry workers get long jail terms for starting deadly blazes](https://www.bbc.co.uk/news/articles/cw7v2vep53yvo)**（BBC，发布 2026-12-18 21:18 UTC，合 2026-12-19 05:18 Asia/Shanghai）智利一家法院判处 7 名前消防员和林业部门人员 20 至 38 年监禁，罪名是纵火致人死亡并参加犯罪组织；他们被认定引发了 2024 年 2 月造成 138 人死亡的大火，这场火灾波及比尼亚德尔马、瓦尔帕莱索等地，并造成 2 万多人无家可归。检方要求的终身监禁未获法院支持，另有两名被告被判无罪。《纽约时报》[Firefighters in Chile Started a Deadly Fire. Police Still Ask Why.](https://www.nytimes.com/2026/12/18/world/americas/chile-wildfire-arson-firefighters.html) 有同题报道。

**[UN peacekeepers to phase out Lebanon withdrawal over next year](https://www.bbc.co.uk/news/articles/c65y1yde4ke1o)**（BBC，发布 2026-12-18 19:57 UTC，合 2026-12-19 03:57 Asia/Shanghai）联合国安理会通过决议，允许驻黎巴嫩维和部队（联黎部队）在任务期限结束后继续开展部分工作，包括排雷。去年安理会曾决定这支部队于 12 月 31 日结束任务；法国起草的决议规定在一年内分阶段撤出。联黎部队自 1978 年起部署在黎巴嫩南部，由来自 45 个国家的约 7,500 名维和人员组成。黎巴嫩政府曾支持延长任期，美国和以色列反对，法国推动了这一折中方案。

**[German states back commission to assess possible ban on far-right AfD](https://www.bbc.co.uk/news/articles/cm7022219kl4o)**（BBC，RSS 时间 2026-12-18 23:51 Asia/Shanghai）德国联邦参议院投票决定设立一个委员会，研究是否有可能禁止极右翼的德国选择党（AfD）。16 个州中有 12 个支持设立这个由联邦和各州共同组成的工作组。此前 AfD 在东部的萨克森-安哈尔特州取得了州政府领导权，该州州长乌尔里希·西格蒙德称此举是「对我们民主的攻击」。工作组将以开放态度审查禁令的法律依据，也会考虑取消国家资助等其他措施，须在 2027 年 11 月 1 日前报告；是否禁党最终由联邦宪法法院决定。《纽约时报》[German States Vote to Explore a Ban on the Far-Right AfD Party](https://www.nytimes.com/2026/12/18/world/europe/germany-afd-far-right.html) 和《卫报》[German states appoint working group to examine possible AfD ban](https://www.theguardian.com/world/2026/dec/18/german-states-working-group-ban-the-afd) 有同题报道。

**[Black man stopped by police nearly a dozen times wins landmark Canada court case](https://www.bbc.co.uk/news/articles/c64gnge034p7o)**（BBC，发布 2026-12-18 18:08 UTC，合 2026-12-19 02:08 Asia/Shanghai）加拿大最高法院以 6 比 2 裁定，魁北克公路安全法规中允许随机拦车检查的条款违宪，理由是它侵犯平等权和免受任意拘禁的权利。起诉方是蒙特利尔一名黑人男子，他说自己近十二次被警方无故拦下。多数意见认为，警方在决定拦查对象时把种族作为因素，构成种族定性。《卫报》[Canada’s top court cites racial profiling in forbidding arbitrary police stops](https://www.theguardian.com/world/2026/dec/18/canada-court-racial-profiling-police) 有同题报道。

**[At least 15 migrants dead as dinghy hits rocks off Italian island](https://www.bbc.co.uk/news/articles/c9gklllyxd5xo)**（BBC，RSS 时间 2026-12-19 00:24 Asia/Shanghai）意大利官员说，一艘橡皮艇星期五凌晨在兰佩杜萨岛附近撞上礁石，至少 15 名移民死亡，其中 8 名女性、7 名儿童；意大利红十字会说 32 名幸存者获救，海岸警卫队仍在搜寻两名据信失踪者。幸存者称船星期三从利比亚出发。

**[美国国会通过法案禁售中国汽车至2042年](https://www.bbc.com/zhongwen/articles/cm2kllw0702eo/simp)**（BBC 中文，发布 2026-12-18 07:22 UTC，合 2026-12-18 15:22 Asia/Shanghai）美国国会通过《联网车辆安全法》，获两党支持，将禁止进口、制造和销售中国汽车及相关技术，禁令持续到 2042 年，法案已送交特朗普决定是否签署。BBC 中文说，由于高关税已使中国汽车实际上被排除在美国市场之外，这一措施在很大程度上只具象征意义；禁令也适用于来自俄罗斯、伊朗和朝鲜的公司。中国驻美使馆发言人称，这「违反市场经济与公平竞争原则」。

**[美国人口成长率创有纪录以来最低 迁出移民首次超过迁入](https://www.bbc.com/zhongwen/articles/cm1wrrx3138go/simp)**（BBC 中文，发布 2026-12-18 09:26 UTC，合 2026-12-18 17:26 Asia/Shanghai）美国人口普查局 12 月 17 日公布的估算显示，2025 年 7 月至 2026 年 7 月美国人口仅增加约 50.7 万人，低于新冠疫情期间的 52.2 万人，为有记录以来最低；同期全国净移民流失 2.8 万余人，为数十年来首次。白宫发言人把移民减少称为「重大胜利」，一些经济学家则担心劳动人口减少难以支撑老龄化社会。

**续报：[梁傑財出殯前夕 紐約法官下令釋放15歲女孩](https://www.bbc.com/zhongwen/articles/cvn0ddp7wpx4o/simp)**（BBC 中文，发布 2026-12-18 02:31 UTC，合 2026-12-18 10:31 Asia/Shanghai）一名因涉嫌参与纽约地铁袭击梁杰财案被起诉的 15 岁少女，12 月 17 日被布鲁克林家事法庭法官下令交由母亲监护，在家接受教育，并接受非营利组织监督。她面临的是企图袭击、恐吓和逃票等较轻指控；同案另外两名少年被控谋杀，继续被羁押。另据[中国侨网报道](http://finance.sina.com.cn/wm/2026-12-19/doc-inkeqyya0446717.shtml)，梁杰财家属 12 月 18 日在布鲁克林举行告别式，纽约市长马姆达尼、州长霍楚尔等到场，上千名市民送别。前几期早报多次写过此案进展，本条是出殡前后的新情况。

**[Japan announces record defence spending as it tells citizens to prepare for conflict](https://www.theguardian.com/world/2026/dec/18/japan-announces-record-defence-spending-tells-citizens-prepare-for-conflict)**（《卫报》，页面时间 Fri 18 Dec 2026 05.14 EST，合 2026-12-18 18:14 Asia/Shanghai）《卫报》说，日本内阁星期五批准了自 2022 年以来首次对国家安全战略的重大修订，新计划把中国称为日本「最大战略挑战」，并呼吁社会各界为冲突做准备；批评者认为这明显背离战后和平主义。《纽约时报》[With Wary Eye on China, Japan Increases Military Spending to Record $410 Billion](https://www.nytimes.com/2026/12/18/world/asia/japan-china-takaichi-military-defense.html) 的摘要说，首相高市早苗表示将增加 54% 的开支。中国外交部对此的回应见下文微博一节。

**[Germany Gives Vast New Powers to Intelligence Agencies](https://www.nytimes.com/2026/12/18/world/europe/germany-new-intelligence-law.html)**（《纽约时报》，RSS 时间 2026-12-18 21:58 Asia/Shanghai）据 RSS 摘要，德国一项新法律旨在加强被盟国认为效率不高的情报机构，背景是与俄罗斯的紧张关系加剧；批评者说该立法侵犯公民自由。正文页 403，细节未能核对。

**[Nightly Clashes in Lebanon Test Whether Hezbollah Still Calls the Shots](https://www.nytimes.com/2026/12/18/world/middleeast/lebanon-hezbollah.html)**（《纽约时报》，RSS 时间 2026-12-18 18:27 Asia/Shanghai）据 RSS 摘要，尽管真主党处于一代人以来最弱的位置，其武装人员和支持者仍让首都贝鲁特陷入停摆，而黎巴嫩政府正采取更强硬的立场。12 月初早报写过黎巴嫩推动解除真主党武装引发的贝鲁特街头抗议，本条是此后夜间冲突的后续报道；正文页 403，细节未能核对。


**[Mexican Journalist Gets Justice Against the Man Convicted of Ordering Her Torture](https://www.nytimes.com/2026/12/18/world/americas/mexico-lydia-cacho-governor-sentence.html)**（《纽约时报》，RSS 时间 2026-12-19 03:21 Asia/Shanghai）据 RSS 摘要，墨西哥记者莉迪亚·卡乔（Lydia Cacho）为案件抗争数十年后，一名被判指使折磨她的前州长终于被定罪并获刑，这在墨西哥是对有罪不罚现象的一次少见胜利。正文页 403，刑期等细节未能核对。

**[Australia Inquiry Finds Flawed Process Allowed Bondi Gunmen to Obtain Forearms](https://www.nytimes.com/2026/12/18/world/australia/bondi-beach-shooting-public-inquiry.html)**（《纽约时报》，RSS 时间 2026-12-19 04:46 Asia/Shanghai）据 RSS 摘要，澳大利亚皇家委员会对邦迪海滩恐袭的最终报告详述了反犹主义的普遍程度，但认为不存在情报失误，并指出有缺陷的程序让枪手得以获得枪支（标题中的 Forearms 原文如此）。12 月上旬早报写过邦迪海滩悼念周年，本条是调查报告的结论。正文页 403。

**续报：[Landslide kills 21 in Peru as El Niño causes havoc in Latin America](https://www.theguardian.com/environment/2026/dec/18/landslide-kills-20-in-peru-as-el-nino-continues-to-devastate-latin-america)**（《卫报》，RSS 时间 2026-12-19 03:23 Asia/Shanghai）据 RSS 摘要，秘鲁一处山体滑坡已造成 20 多人死亡，标题写 21 人；厄尔尼诺引发的洪水还使巴拉圭 3 万多户家庭流离失所。12 月 18 日早报写过秘鲁万卡韦利卡地区泥石流至少 13 人死亡，本条是死亡人数上升后的后续报道；摘要未说明是否为同一处滑坡。

**[Equatorial Guinea could send man deported by US back to Eritrea, UN warns](https://www.theguardian.com/us-news/2026/dec/18/equatorial-guinea-eritrea-us-deportation)**（《卫报》转载美联社，页面时间 Fri 18 Dec 2026 15.06 EST，合 2026-12-19 04:06 Asia/Shanghai）联合国人权专家说，一名在美国寻求庇护、却被遣送到赤道几内亚的厄立特里亚男子菲利蒙·吉尔迈（Filimon Ghirmay）被告知将于星期日被送回厄立特里亚，尽管美国移民法官曾裁定他不能被送回厄立特里亚。专家呼吁赤道几内亚立即暂停遣返。

**[First showings of Dune: Part Three in China reportedly cancelled after Dalai Lama comment](https://www.theguardian.com/world/2026/dec/18/first-showings-of-dune-part-three-in-china-reportedly-cancelled-after-dalai-lama-comment)**（《卫报》，RSS 时间 2026-12-19 03:13 Asia/Shanghai）据 RSS 摘要，《好莱坞报道》援引北京的消息人士称，在《沙丘 3》服装设计师说蒂莫西·柴勒梅德的一套服装灵感来自达赖喇嘛后，中国电影局星期五通知影院取消原定周末的首批点映。国内影院的退票公告见下文微博一节。

其他可看：[US man who faced nine execution dates told by judge he can walk free from court](https://www.bbc.co.uk/news/articles/cmkgvvgqwwwno)（BBC，曾九次面临执行日期的美国死囚理查德·格洛西普被判已服刑期满加缓刑，当庭获释）；[We have never seen this many cyber-attacks. This is why they're happening](https://www.bbc.co.uk/news/articles/cm879zv1v791o)（BBC 分析，11 月以来网络攻击激增，英国信息专员办公室称 2026 年收到的网络事件报告将创历史新高）。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集约在 2026-12-19 07:29 Asia/Shanghai（UTC+8）。30 条首页条目按条目 ID 和链接对照查重档案，此前都没有以 HN 条目写过；其中 Anna's Archive 相关的三条是 12 月 17 日所写「Anna's Archive 停止运营」的后续，Redis 一条与 12 月 17 日写过的 Redis 安全事件是同一事件，曼乔内量刑与上文全球头条相同。本期检查了各条目的原文链接：therecord.media 和 AP 返回 403，路透社返回 401，都不是页面不存在，仍予列出。本期重点整理 11 篇。

**续报：[Long Live Anna's Archive](https://murugappan.com/long-live-annas-archive/)**（[HN 讨论](https://news.ycombinator.com/item?id=50951237)，1,090 点，294 条评论，发布 2026-12-18 21:33 Asia/Shanghai）这是当前首页最热的一条。作者 Murugappan 12 月 17 日发文，称 Anna's Archive「这个有记录以来最大的公共图书馆」被无限期关停，并把自己的愤怒指向反盗版执法与 AI 公司之间的双重标准：他认为 Anthropic 为训练 Claude 购买并扫描大量珍稀图书的「Project Panama」所受处罚很轻。作者说自己做过作家、电影人、音乐人和艺术家，身边同行都反感前沿 AI 实验室用他们的作品牟利。这是一篇个人评论，不是事件通报。HN 评论区有人指出 WeLib 仍在运行，并给出其藏书量数字与 Anna's Archive 的对比；也有人更担心论文的损失，讨论 Sci-Hub 是否还能补上新论文。12 月 17 日早报写过 Anna's Archive 宣布被锁在服务器之外、可能走到终点，本条及下一条是关停后的社区反应。

**续报：[Anna's Archive Torrent Swarm Triage](https://project-elyx.github.io/ATor/)**（[HN 讨论](https://news.ycombinator.com/item?id=50955002)，778 点，241 条评论，发布 2026-12-19 02:06 Asia/Shanghai）这是一个名为 ATor 的实时面板，用来查看 Anna's Archive 种子群的健康状况，把种子按做种人数分为 Dead（0）、Critical（1–2）、Endangered（3–5）和 Healthy（>5），并统计对应的数据量。页面给出的保存方法是：找到适合自己硬盘空间的死种或危急种子，复制磁力链接，用 BT 客户端持续做种；也可以按可用空间自动挑选最危急的种子。面板以 2026 年 12 月 10 日的 Anna's Archive 合并种子目录为基线。它反映的是关停后社区转向依靠分布式做种保存资料。

**[Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)**（[HN 讨论](https://news.ycombinator.com/item?id=50953587)，557 点，459 条评论，发布 2026-12-19 00:33 Asia/Shanghai）Google 12 月 18 日发布 Gemini Helium，定位为面向速度、效率和高并发任务的新模型，已在 Gemini API、Google AI Studio 开放，也可在 Gemini 应用和 Google 搜索中使用。官方称，在默认思考设置下，Helium 达到 Gemini Hydrogen 的最高智能得分，同时输出 token 少 40% 以上；内部实时编程测试中，中等思考设置下估计成本降低 20% 到 30%。这些性能和成本数字是 Google 自己的说法。HN 评论区讨论较多的反而是命名：有人认为 Gemini 的元素命名不如 Pro、Flash 直观。

**[Anthropic's Rattle Language](https://github.com/anthropics/rattle)**（[HN 讨论](https://news.ycombinator.com/item?id=50953345)，520 点，336 条评论，发布 2026-12-19 00:15 Asia/Shanghai）Anthropic 在 GitHub 公开了 Rattle，仓库标明是「研究预览」，不维护、不接受贡献，也未经安全审计。README 介绍，Rattle 是一种类似 Rust、带依赖类型的语言，目标是对通用程序做端到端验证，一直验证到在目标处理器上运行的可执行文件字节；它还希望调试构建比 Rust 快 10 倍。仓库包含语言本身、用于书写契约和证明的依赖类型理论 AnTT，以及用 Lean 和 AnTT 写成的 x86 处理器与 Linux 进程形式化模型。README 说，当 LLM 编写大部分代码时，形式化验证是保证软件正确和安全的关键技术。

**[Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/)**（[HN 讨论](https://news.ycombinator.com/item?id=50948647)，453 点，169 条评论，发布 2026-12-18 16:44 Asia/Shanghai）Hamel Husain 和 Antaripa Saha 12 月 17 日发文，主张「不要用别人的分数来选模型」。文章列举了他们在公开基准中看到的问题：基准实际测的任务与作者声称的不一致；评分器因未说明的规则判错正确答案，或覆盖了智能体写出的解法；智能体通过查找答案作弊；数据集答案错误；分数报告掩盖了高方差或超时。作者建议在相信一个基准之前，至少花一小时读几条运行记录，并认为之后多数人会转向为具体产品构建评测。

**[IP address retention by ISPs approved in Germany](https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-ip-adressspeicherung-1245328)**（[HN 讨论](https://news.ycombinator.com/item?id=50950000)，446 点，348 条评论，发布 2026-12-18 19:30 Asia/Shanghai）德国联邦议院网站介绍，12 月 18 日（星期五），联邦议院以执政联盟 CDU/CSU 和 SPD 的票数通过一项法律，要求互联网接入服务商把分配给终端客户的 IP 地址保存三个月，以便执法机关根据 IP 地址识别接入用户；反对党投票反对。支持者希望借此更有效地追查犯罪，批评者认为这是不当监控，并质疑其是否合宪。HN 上这条引发了关于隐私和数据留存的大量讨论。

**[GPT‑Live‑1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/)**（[HN 讨论](https://news.ycombinator.com/item?id=50953208)，370 点，163 条评论，发布 2026-12-19 00:04 Asia/Shanghai）OpenAI 12 月 18 日发布语音模型 GPT‑Live‑1.2，原生支持全双工视频，ChatGPT 可以同时听、说和看。官方举例说，用户可以把摄像头对准正在组装的家具获得逐步指导，或在旅行时翻译路牌，也可以共享手机屏幕讨论当前显示的内容。GPT‑Live‑1.2 成为 ChatGPT Plus、Pro、Business 和 Enterprise 用户的默认语音模型，免费和 Go 用户的默认模型是 GPT‑Live‑1.2 Quip。OpenAI 还推出 15 个新声音，称 ChatGPT 目前共有 11 种语言、41 个声音；开发者也可在 API 中使用。

**[British tax agency was hacked and never told 8.5M people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)**（[HN 讨论](https://news.ycombinator.com/item?id=50955223)，306 点，59 条评论，发布 2026-12-19 02:20 Asia/Shanghai）按标题，The Record 报道英国税务机构遭黑客入侵，却从未告知 850 万名数据被盗的当事人。原文页本期返回 403，未能打开核对细节，这里只保留标题所述。

**[Contabo got pwned. How bad is it? They'd like to know too](https://chalmovsky.com/posts/contabo)**（[HN 讨论](https://news.ycombinator.com/item?id=50951711)，305 点，78 条评论，发布 2026-12-18 22:10 Asia/Shanghai）一位 Contabo 客户撰文批评这家德国主机商的安全事件沟通。他说，Contabo 11 月遭入侵，而他直到 12 月 17 日才收到邮件，被告知自己的两台服务器「属于风险较高的一组」，且「不能排除」未授权方曾访问；作者认为「没有证据表明数据被修改、复制或删除」实际上等于并不清楚发生了什么。文章也提到 Contabo 11 月 17 日发过关于「潜在安全事件」的邮件。HN 评论区分歧明显，有用户说自己 11 月 17 日就收到了通知，认为「33 天没有任何沟通」的说法不成立；也有人指出不同客户群在不同时间收到不同邮件。

**[The Future of Libjpeg-Turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959)**（[HN 讨论](https://news.ycombinator.com/item?id=50951802)，234 点，107 条评论，发布 2026-12-18 22:18 Asia/Shanghai）libjpeg-turbo 维护者 12 月 18 日（北京时间）在 GitHub 讨论区发帖，说项目前景「非常不确定」。帖子称，AI 让缺陷报告的速度至少提高了 10 倍，但发现的问题往往非常琐碎；维护者说过去 6 个月为此投入了 300 小时无资金支持的劳动，并因 AI 垃圾内容关闭了拉取请求和安全公告系统的公开访问。帖子还说，一些原本会付费请他在上游实现功能的公司，现在愿意维护一个「够用」的 AI 生成下游分支。HN 评论中有人预言会出现「单向开源」，即项目不再接受任意贡献。

**[New versions of CockroachDB are going to be closed source](https://www.cockroachlabs.com/blog/source-code-protection/)**（[HN 讨论](https://news.ycombinator.com/item?id=50957123)，140 点，94 条评论，发布 2026-12-19 04:50 Asia/Shanghai）Cockroach Labs 在一篇日期为 2026 年 9 月 15 日的博文中说，今后 CockroachDB 新版本的源代码将不再发布到公共仓库，存储引擎 Pebble 也将转为私有开发。公司把原因归于 AI 改变了代码被分析、复制的方式，使公开源码面临新的安全和知识产权风险；它强调许可条款不变，现有开源仓库保留但不再维护更新。HN 评论中有人认为这本质上是商业决定，也有人讨论风投资金与开源基础设施公司改变授权之间的关系。

其余首页条目：

- [Swarmholler: Search Anna's Archive and other book and paper catalogs offline](https://github.com/emberian/swarmholler)（[HN 讨论](https://news.ycombinator.com/item?id=50954980)，175 点，10 条评论）：一个可离线检索 Anna's Archive 及其他图书、论文目录的开源工具，与上面 Anna's Archive 的后续相关。
- [Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer)（[HN 讨论](https://news.ycombinator.com/item?id=50957517)，173 点，51 条评论）：Meta 介绍 Muse Glimmer 1.5，称其为 300 亿参数的稠密多模态模型，面向常驻智能体，开放权重采用 Apache 2.0 许可，可在单张消费级 GPU 的 Mac 或 PC 上运行；性能描述是 Meta 的说法。
- [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp)（[HN 讨论](https://news.ycombinator.com/item?id=50956530)，155 点，58 条评论）：作者称在单张 24 GB 的 RTX 3090 上让 Mistral 5 Nano 达到每秒 107.9 个 token，这是项目方的说法。
- [Run Gemma 4 faster on desktop with new LiteRT accelerators](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/)（[HN 讨论](https://news.ycombinator.com/item?id=50952346)，154 点，37 条评论）：Google 为端侧推理运行时 LiteRT 增加新的 GPU 和 NPU 后端，称桌面应用运行 Gemma 4 最多可快 1.6 倍。
- [M 7.1 – East of Hokkaido, Japan](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u727/executive)（[HN 讨论](https://news.ycombinator.com/item?id=50955630)，141 点，28 条评论）：美国地质调查局记录的日本北海道以东 7.1 级地震，发生时间 2026-12-18 12:54 UTC，合 20:54 Asia/Shanghai；日本气象厅速报值为 7.2 级，见下文微博一节。
- [续报：Luigi Mangione sentenced to 35 years in prison for killing health insurance CEO](https://www.reuters.com/legal/government/mangione-due-sentencing-health-insurance-ceo-killing-case-2026-12-18/)（[HN 讨论](https://news.ycombinator.com/item?id=50957554)，137 点，160 条评论）：路透社报道曼乔内被判 35 年，详见上文全球头条；路透社页面返回 401。
- [Ask HN: What is the point of LICENCE in the AI age?](https://news.ycombinator.com/item?id=50954030)（119 点，182 条评论）：提问者说，既然大家都在用 AI，而且普遍认为各家实验室都在不顾许可证地吸收人类产出的知识，那么从社会和法律角度看，为什么还有人要尊重许可证。
- [Redis confirms GitHub breach: Hijacked accounts hit signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key)（[HN 讨论](https://news.ycombinator.com/item?id=50957204)，119 点，34 条评论）：第三方博客梳理 Redis 12 月确认的 GitHub 账户被劫持事件及签名密钥更换时间线；12 月 17 日早报已写过 Redis 官方的事件说明，不再展开。
- [GTA VI Now Playable at 30 FPS on Linux](https://portwatch-vi.xyz/)（[HN 讨论](https://news.ycombinator.com/item?id=50957790)，94 点，49 条评论）：PortWatch VI 是一个追踪社区把泄露的 GTA VI 移植或模拟到 PC 进度的排行榜页面，页面本身的提问是「GTA VI 能在 PC 上玩了吗？还不能」。
- [Trees Before Trees: A Natural History of Billions of Years of Plant Evolution](https://lithub.com/trees-before-trees-a-natural-history-of-billions-of-years-of-plant-evolution/)（[HN 讨论](https://news.ycombinator.com/item?id=50942995)，80 点，14 条评论）：Lit Hub 上关于植物数十亿年演化史的书摘。
- [Academic Conferences Are Overloaded. Peer Review Is Broken](https://rohan.padhye.org/posts/peer-review-is-broken.html)（[HN 讨论](https://news.ycombinator.com/item?id=50953837)，72 点，53 条评论）：作者认为学术会议同时承担质量把关、反馈指导、资格认证等太多功能，并讨论同行评审的问题。
- [Immich v4.0](https://immich.app/blog/v4.0.0-release)（[HN 讨论](https://news.ycombinator.com/item?id=50957839)，72 点，19 条评论）：自托管照片管理软件 Immich 发布 v4.0.0，FUTO Backups 进入公开测试，版本包含若干破坏性变更。
- [Ask HN: Should HN have its own /meet page?](https://news.ycombinator.com/item?id=50950472)（304 点，132 条评论）：meet.hn 的作者提议 HN 增设 /meet 页面，方便用户结识彼此。
- [Bongo Cat](https://bongo.cat/)（[HN 讨论](https://news.ycombinator.com/item?id=50956647)，61 点，6 条评论）：一个 Bongo Cat 互动页面。
- [Ask HN: Intentional Typos on HN?](https://news.ycombinator.com/item?id=50953555)（46 点，93 条评论）：有用户询问是否有人故意在评论里留错别字，以证明文字是人写的。
- [I Love APL and Tacit Programming [video]](https://www.youtube.com/watch?v=qE5JRyqj7Ck)（[HN 讨论](https://news.ycombinator.com/item?id=50903730)，31 点，7 条评论）：一段关于 APL 和无参数编程风格的视频。
- [PiSKuit: WPA2/WPA3 Bypasses (and More) on GL.iNet's Fixed Mediatek Driver](https://subjective.work/blog/piskuit/en.html)（[HN 讨论](https://news.ycombinator.com/item?id=50957129)，17 点，1 条评论）：研究者测试 GL.iNet 修复后的 4.11.5 固件，称多数此前公开的攻击已失效，但仍有部分可用。
- [Once a year, millions of marine worms rise from American Samoa's reefs](https://apnews.com/article/palolo-worms-american-samoa-spawning-coral-reefs-f05c504c7380094f20bb56196aea64a4)（[HN 讨论](https://news.ycombinator.com/item?id=50931992)，6 点，1 条评论）：美联社关于美属萨摩亚每年一次的沙蚕集体浮出礁盘的报道；页面返回 403。
- [Glasskube (YC S24) Is Hiring a Founding GTM in Chicago](https://www.ycombinator.com/companies/glasskube/jobs/RUjNOvW-founding-gtm)（招聘帖）：Y Combinator 招聘链接，不展开。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要约在 2026-12-19 07:35 Asia/Shanghai（UTC+8）读取；使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）和美国（23424977）。星期六早晨的全球榜上，与新闻相关的有 [Luigi Mangione](https://x.com/search?q=Luigi%20Mangione)（约 2.3 万次）和 [Brian Thompson](https://x.com/search?q=Brian%20Thompson)（约 9,400 次），对应上文曼乔内被判刑一事；科技相关的有 [Gemini Helium](https://x.com/search?q=Gemini%20Helium)（约 1.4 万次）和 [Muse Glimmer 1.5](https://x.com/search?q=Muse%20Glimmer%201.5)，分别对应上文 HN 中的 Google 和 Meta 模型发布。全球榜其余多为体育、娱乐和日语、西语话题，如 #ParenseDeManosIV、Lazio、Alabama 等。

美国榜同样由 [Luigi Mangione](https://x.com/search?q=Luigi%20Mangione) 居首，另有 [Brian Thompson](https://x.com/search?q=Brian%20Thompson)、[Only 35](https://x.com/search?q=Only%2035)（约 4,200 次）、[Margaret Garnett](https://x.com/search?q=Margaret%20Garnett)；后两者本期没有进一步核对背景，但从名称看与量刑讨论有关，不作展开。美国榜上还有 [CAIR](https://x.com/search?q=CAIR)（约 3.6 万次）、[#Avengers](https://x.com/search?q=%23Avengers)（约 1.9 万次）和 Gemini Helium、Muse Glimmer 1.5。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。已在前几期写过的 Anthropic 智能体数量、AI「slop」反弹、四州起诉 AI 企业等，不再重写。

[U.S. Adds 47 Entities to Trade Blacklist Over AI Chip Diversion to China](https://x.com/i/trending/2134051559050715319)（更新时间 2026-12-18T22:35:50Z，合 2026-12-19 06:35 Asia/Shanghai）称，美国把 47 个实体加入贸易黑名单，其中包括 Megaspeed 的印尼关联公司，以及在马来西亚、新加坡设有数据中心的云服务商和未通过最终用途核查的空壳公司；对被列入者，先进半导体和 AI 服务器的出口许可将推定拒绝。摘要说，此事发生在商务部长卢特尼克出席参议院听证之后。12 月上旬早报写过美国拟将 Megaspeed 列入实体清单，本条是平台摘要所说的新一批列入，本期未找到官方名单核对。上文全球头条写过卢特尼克在听证会上的回应。

[OpenAI Report Reveals Researchers Often Can't Explain AI Agents' Key Decisions](https://x.com/i/trending/2134035953945596254)（更新时间 2026-12-18T21:30:28Z，合 2026-12-19 05:30 Asia/Shanghai）称，OpenAI 12 月 18 日的一份报告显示，其内部编程智能体 Codex 从 4 月到 11 月做出的研究设计决策增加了 16 倍，出现在 20% 的员工对话中；研究人员在测验中对 43% 的智能体决策表示不确定，总体只答对 45%。这些数字来自平台摘要对报告的转述。

[Claude Launches Quick Write for Dictation Across Desktop Apps](https://x.com/i/trending/2133632302785994928)（更新时间 2026-12-18T23:17:12Z，合 2026-12-19 07:17 Asia/Shanghai）称，Anthropic 12 月 17 日推出测试版 Quick Write，用户按住快捷键即可把语音输入到 Mac、Windows 或 Linux 的应用和网页中，再用另一个快捷键让 Claude 润色文字或起草回复；摘要说听写支持 60 种语言，并称不会记录密码、不保存音频。

[OpenAI Launches ChatGPT for Marketing Workspace](https://x.com/i/trending/2134020370080391561)（更新时间 2026-12-18T23:15:31Z，合 2026-12-19 07:15 Asia/Shanghai）称，OpenAI 12 月 18 日推出 ChatGPT for Marketing，连接近 50 个工具，用于策划、制作和衡量营销活动，合作方包括 Adobe、Canva、Notion 和 Figma。

[OpenAI Models Build Custom Chip Kernels in 28 Hours](https://x.com/i/trending/2134062127623414043)（更新时间 2026-12-18T23:15:31Z，合 2026-12-19 07:15 Asia/Shanghai）称，OpenAI 与芯片初创公司 Etched 合作，让模型在训练数据之外的定制推理硬件上从零编写 Kimi-K3 内核，并提升了若干已优化工作负载的吞吐量。性能提升数字是平台摘要的说法。

[US Banks Face AI-Driven Cyberattacks at DEFCON 1 Alert Level](https://x.com/i/trending/2133777932321472704)（更新时间 2026-12-18T22:13:28Z，合 2026-12-19 06:13 Asia/Shanghai）称，美国大型银行怀疑中国、俄罗斯和朝鲜的国家行为体参与了一波利用 AI 的攻击，用于侦察和窃取凭据；摘要还提到 81 台美国政府服务器在不到 13 小时内被攻破。这些归因和数字未经独立核实，只是在流传。上文 BBC 的分析也写到 11 月以来网络攻击激增。

[Study Finds AI Homework Help Hurts Chinese Students' Exam Scores](https://x.com/i/trending/2133774627939721280)（更新时间 2026-12-18T17:57:51Z，合 2026-12-19 01:57 Asia/Shanghai）称，一项覆盖 2.6 万多名中学生、时间跨度为 2023 年 1 月至 2025 年 6 月的研究发现，用生成式 AI 做作业的学生考试成绩在六个月内下降 20%，而作业分数上升、完成时间缩短。研究结论来自平台摘要，本期未找到原论文核对。

[Huawei Targets Over 2 Million AI Chip Shipments in 2027 Amid Memory Shortages](https://x.com/i/trending/2133838652128326131)（更新时间 2026-12-18T15:35:23Z，合 2026-12-18 23:35 Asia/Shanghai）称，华为计划把昇腾系列出货量从 2026 年的 100 多万颗提高到 2027 年的 200 多万颗，但高带宽内存短缺是主要障碍。出货目标是平台摘要的说法。

[Anthropic CEO Compares AI Claude to Golden Retriever](https://x.com/i/trending/2134056818855043098)（更新时间 2026-12-18T22:56:00Z，合 2026-12-19 06:56 Asia/Shanghai）称，Anthropic 首席执行官达里奥·阿莫代伊在 Cleo Abram 的访谈中把 Claude 比作友善、忠诚、想当「好孩子」的金毛犬，并把这个比喻与谨慎对待 AI 伦理联系起来。这是个人说法，网上也出现了不少二次创作。

[Eric Raymond Calls AI Bans in Open Source Deeply Stupid](https://x.com/i/trending/2133752867605582295)（更新时间 2026-12-18T06:18:49Z，合 2026-12-18 14:18 Asia/Shanghai）称，埃里克·雷蒙德认为开源项目禁止 AI 的做法很不明智，主张按补丁质量而非来源判断，并提到 Debian 和 LLVM 在人工监督下允许负责任地使用 AI。这与 HN 上 libjpeg-turbo 维护者对 AI 缺陷报告的抱怨形成对照：一边是维护者被 AI 生成的报告压垮，一边是支持按质量接纳 AI 贡献。

[TLA-ts Tool Uncovers 1,000 Bugs in Top TypeScript Projects](https://x.com/i/trending/2133998534798241963)（更新时间 2026-12-18T19:06:57Z，合 2026-12-19 03:06 Asia/Shanghai）称，TLA-ts 把 TypeScript 代码转换为 TLA+ 规约并检查所有可能状态，作者展示它在 Next.js、Vite 和 TypeScript 编译器等项目中找出 1,004 个问题。数字是平台摘要的说法。

综合来看，X 上的科技讨论今天有三条线索：一是模型发布密集，Google 的 Gemini Helium、OpenAI 的 GPT‑Live‑1.2 和 Meta 的 Muse Glimmer 1.5 同时出现在热榜或 HN 首页；二是 AI 芯片出口管制在卢特尼克听证之后继续推进；三是 AI 与开源维护、学术诚信之间的摩擦，从 libjpeg-turbo 的维护困境到 AI 辅助作业与考试成绩的研究，都在讨论技术进步的代价由谁承担。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-19 07:30 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#习近平总书记心系乡村全面振兴#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%BF%83%E7%B3%BB%E4%B9%A1%E6%9D%91%E5%85%A8%E9%9D%A2%E6%8C%AF%E5%85%B4%23)。实时榜中「云南白药气血康热爱回响共声之夜」和「格力100小时极寒挑战」两条带广告标记，本期不列入正文。话题背景用媒体报道的网页搜索结果核对。

**[2027年三农工作怎么干](https://s.weibo.com/weibo?q=2027%E5%B9%B4%E4%B8%89%E5%86%9C%E5%B7%A5%E4%BD%9C%E6%80%8E%E4%B9%88%E5%B9%B2)**（约 48.2 万）。据[中国政府网刊发的新华社消息](https://www.gov.cn/yaowen/liebiao/202612/content_7089290.htm)，中央农村工作会议 12 月 17 日至 18 日在北京召开，部署 2027 年「三农」工作。习近平作出重要指示，要求抓好粮食等重要农产品稳产保供，持续巩固拓展脱贫攻坚成果，多渠道促进农民稳定增收，推进宜居宜业和美乡村建设。会议讨论了《中共中央、国务院关于持续筑牢农业农村发展基础扎实推进乡村全面振兴的意见（讨论稿）》，并强调加强农产品质量安全监管，严厉打击各类违法违规行为。

**[日本北海道7.2级地震](https://s.weibo.com/weibo?q=%E6%97%A5%E6%9C%AC%E5%8C%97%E6%B5%B7%E9%81%937.2%E7%BA%A7%E5%9C%B0%E9%9C%87)**（约 14.1 万），相关话题还有「日本北海道7.2级地震现场画面」。据[日本气象厅 12 月 19 日发布的资料](https://www.jma.go.jp/jma/press/2612/19a/202612190000.html)，12 月 18 日 21 时 54 分左右（日本时间，与北京时间相同），北海道东方海域发生地震，震源深度约 40 公里，震级为 7.2（速报值）；北海道别海町观测到最大震度 5 强。气象厅说，预计会出现轻微海面变动，但不必担心灾害；这一地区过去有大地震后一周左右接连发生同等规模地震的事例，提醒震后一周左右注意强震。美国地质调查局的记录为 7.1 级，上文 HN 列表有其页面，两家机构的震级口径不同。

**[外交部连发4个严重](https://s.weibo.com/weibo?q=%E5%A4%96%E4%BA%A4%E9%83%A8%E8%BF%9E%E5%8F%914%E4%B8%AA%E4%B8%A5%E9%87%8D)**（约 13.6 万）。据[国际在线转载的央视新闻](https://news.cri.cn/20261218/514b1e6e-2ecf-4404-b9d7-82702e220a83.html)，外交部发言人就日本政府 12 月 18 日通过新版「安保三文件」答问，称此举「严重背离日方承诺的『专守防卫』原则，严重违背日方应遵守的国际义务，严重挑战战后国际秩序，严重威胁地区和平稳定」，中方强烈不满、坚决反对，已向日方提出严正交涉。答问提到，新版文件提出未来 5 年防卫预算增加 54%，并继续把中国称作「最大战略挑战」。这与上文《卫报》关于日本新安全计划的报道是同一事件。

**[章莹颖遇害近10年连头发都找不到](https://s.weibo.com/weibo?q=%E7%AB%A0%E8%8E%B9%E9%A2%96%E9%81%87%E5%AE%B3%E8%BF%9110%E5%B9%B4%E8%BF%9E%E5%A4%B4%E5%8F%91%E9%83%BD%E6%89%BE%E4%B8%8D%E5%88%B0)**（约 27.9 万），相关话题还有「章莹颖父亲想到女儿还在垃圾场就愧疚」。据[看看新闻Knews 12 月 18 日报道](https://c.m.163.com/news/a/LEFAHJSS0514EGPO.html)，2017 年 6 月在美国伊利诺伊大学厄巴纳-香槟分校交流期间遇害的访问学者章莹颖，遗体至今没有找到；凶手克里斯滕森 2019 年被判终身监禁不得假释。章莹颖的父亲章荣高说，一家人至今没有找到女儿哪怕一根头发，挖掘搜寻垃圾填埋场需要花费两三百万美元，难以承受；他还说，希望当年女儿的案件能像如今的梁杰财案一样有人帮忙。

**[917吨猪肉跨三省无人拦](https://s.weibo.com/weibo?q=917%E5%90%A8%E7%8C%AA%E8%82%89%E8%B7%A8%E4%B8%89%E7%9C%81%E6%97%A0%E4%BA%BA%E6%8B%A6)**（约 13.5 万）。这与 12 月 18 日早报写过的哈尔滨病死猪肉事件相关。此前报道提到，哈尔滨联合调查组的通报勾勒出一条横跨黑龙江、山东两省、总量 917.4 吨的猪胴体流通链条，下游采购记录涉及学校食堂；国务院食安办已挂牌督办。本期话题标题中的「跨三省」和「无人拦」是热搜措辞，本期没有找到可核对这一说法的新通报，不作为事实展开。

**[梁杰财葬礼](https://s.weibo.com/weibo?q=%E6%A2%81%E6%9D%B0%E8%B4%A2%E8%91%AC%E7%A4%BC)**（约 10.1 万）。续报：据上文引用的中国侨网报道，梁杰财家属 12 月 18 日在布鲁克林举行告别式并出殡安葬，上千名市民到场送别。

**[因男方是试管婴儿退婚合理吗](https://s.weibo.com/weibo?q=%E5%9B%A0%E7%94%B7%E6%96%B9%E6%98%AF%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E9%80%80%E5%A9%9A%E5%90%88%E7%90%86%E5%90%97)**（约 85.2 万），相关话题还有「男子订婚后因是试管婴儿被退婚」（约 60.9 万）。据[新浪财经转载的荔枝视频报道](https://finance.sina.com.cn/jjxw/2026-12-18/doc-inkeqkak0627293.shtml)，一对男女相亲并订婚后，女方得知男方是试管婴儿而提出退婚，双方因纠纷诉至法庭，经调解已达成和解。报道引述律师观点称，法律只明确要求婚前如实告知重大疾病，试管婴儿是辅助生殖技术，不代表本人有健康问题；医生表示，试管婴儿的缺陷率和子代健康问题与自然妊娠没有统计学差异。

**[劲牌AI转型不裁员还涨薪](https://s.weibo.com/weibo?q=%E5%8A%B2%E7%89%8CAI%E8%BD%AC%E5%9E%8B%E4%B8%8D%E8%A3%81%E5%91%98%E8%BF%98%E6%B6%A8%E8%96%AA)**（约 5.1 万）。据[每日经济新闻 12 月 18 日评论](https://www.mrjjxw.com/articles/2026-12-18/4681759.html)，据媒体报道，劲牌宣布从 2027 年起实行全员每周 4.5 天工作制，每月涨薪 500 元，人员总量只增不减；评论认为，这与「技术增效伴随岗位压缩」的常见印象形成反差，但也提到这可能是品牌话题营销。另有媒体标题称「全员涨薪6000元」，与每经所说的每月 500 元口径不同，本期不采用前者。

**[沙丘3点映退票](https://s.weibo.com/weibo?q=%E6%B2%99%E4%B8%983%E7%82%B9%E6%98%A0%E9%80%80%E7%A5%A8)**（约 5.1 万）。据[界面新闻报道](http://finance.sina.com.cn/jjxw/2026-12-19/doc-inkeqqkh0603633.shtml)，中国电影博物馆 12 月 19 日公告，接院线紧急通知，原定 12 月 19 日、20 日的《沙丘3》超前点映场次因故取消，将为已购票观众原路退款。公告没有说明取消原因；上文《卫报》报道称，取消与服装设计师提到达赖喇嘛有关，这是外媒转述的消息。

**[大多数985高校已本研倒挂](https://s.weibo.com/weibo?q=%E5%A4%A7%E5%A4%9A%E6%95%B0985%E9%AB%98%E6%A0%A1%E5%B7%B2%E6%9C%AC%E7%A0%94%E5%80%92%E6%8C%82)**（约 13.8 万）。[中国教育在线 12 月 15 日文章](https://news.qq.com/rain/a/20261215A0AWDO00)梳理各校公开迎新数据说，复旦大学 2026 级研究生新生 13,664 人，本科新生约 5,100 人，浙江大学、南京大学等研究生新生也多于本科生；文章认为研究生规模扩张是高等教育发展的结果，关键仍在培养质量。

其他社会话题：[网贷坦白金额只有实际十分之一](https://s.weibo.com/weibo?q=%E7%BD%91%E8%B4%B7%E5%9D%A6%E7%99%BD%E9%87%91%E9%A2%9D%E5%8F%AA%E6%9C%89%E5%AE%9E%E9%99%85%E5%8D%81%E5%88%86%E4%B9%8B%E4%B8%80)、[高学历不迁就低薪资是在救所有人](https://s.weibo.com/weibo?q=%E9%AB%98%E5%AD%A6%E5%8E%86%E4%B8%8D%E8%BF%81%E5%B0%B1%E4%BD%8E%E8%96%AA%E8%B5%84%E6%98%AF%E5%9C%A8%E6%95%91%E6%89%80%E6%9C%89%E4%BA%BA)、[Anthropic砸1亿美元求科学家验AI猜想](https://s.weibo.com/weibo?q=Anthropic%E7%A0%B81%E4%BA%BF%E7%BE%8E%E5%85%83%E6%B1%82%E7%A7%91%E5%AD%A6%E5%AE%B6%E9%AA%8CAI%E7%8C%9C%E6%83%B3)（12 月 18 日早报 HN 一节写过 Anthropic 发布生物学猜想目录并提供最高 1 亿美元资助）、考研、考研时间。这些只列标题，不展开。

娱乐、体育与生活速览：QQ音乐2026年度单曲播放量TOP50、刘宇宁回丹东哭了、虞书欣喝水出神图、曝短剧演员赵早儿死因、孔刘宋慧乔新剧半裸镜头、后会友期观众不满节目组、樊振东3比0拉罗什、刘德华与妻子低调同框十指紧扣、TFBOYS 私下聚会、泡泡玛特 星星人、检疫犬发现香蕉高兴到打滚、牙线估计没有几个人能用对、在外裤里穿宽松的裤子才会暖和等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析最新节目，并检查了各频道的直播页和播客播放列表，频道页采集约在 07:31 Asia/Shanghai（UTC+8），再打开视频页取得发布时间、时长和官方简介。名单内近 7–10 天的节目大多已在前几期写过：Latent Space 的 LangSmith Engine、Dyno Therapeutics 两期，No Priors 的年终一期，a16z 的风投规模一期和 11 位投资人一期，All-In 的 Andy Jassy 一期，Lenny's Podcast、The Pragmatic Engineer、YC 的近期节目等，均已在查重档案中，不再重写。本期只找到两条此前未写过、符合时长和时效要求的新节目，少于通常的四至六条。

**[Would You Send an AI Agent to a Meeting in Your Place? — Atlassian CEO Mike Cannon-Brookes | Latent Space](https://www.youtube.com/watch?v=5AC_gIAjrtg)**（Latent Space，55 分 44 秒，发布时间 2026-12-18 07:00:26 PT，合 2026-12-18 23:00:26 Asia/Shanghai）频道视频页上这条的标题是「Dark Factories Are Total Bullshit — Atlassian CEO Mike Cannon-Brookes」，视频页标题如上，这里以视频页为准。嘉宾是 Atlassian 首席执行官迈克·坎农-布鲁克斯（Mike Cannon-Brookes）。官方简介回顾，swyx 在 Atlassian 2015 年 IPO 时写过看多文章，当时公司年收入约 3 亿美元；简介提到的「2027 年 78 亿美元 ARR」是节目方的说法。章节显示，节目谈到带智能体参加会议与派智能体代替自己开会的区别、Jira 如何把需求说明和团队决策接入 Claude Code、Codex 和 Cursor、Teamwork Graph 如何为一个 Jira 议题挑选上下文，以及 DX 从 500 多家机构、34 万多名工程师那里得到的数据；还讨论了代码评审的成本、「巫师塔」里的优秀 AI 工程师如何走向「城镇广场」、Dex Horthy 的 No AI Slop Manifesto，以及按故事点付费时由谁来估算工作量。

**[How Blue Owl Went From Lending Money to Building Data Centers With Meta | a16z](https://www.youtube.com/watch?v=TBuAG_EuwH4)**（a16z，49 分 44 秒，发布时间 2026-12-18 07:30:34 PT，合 2026-12-18 23:30:34 Asia/Shanghai）a16z 直播页上这条的标题是「How Blue Owl Is Financing the Physical Infrastructure of AI」。a16z 的 David Haber 与 Blue Owl 联席首席执行官 Marc Lipschultz 对谈。官方简介说，AI 看起来像一场软件革命，但其融资正在变成以万亿美元计的基础设施问题。章节显示，节目从 Lipschultz 离开 KKR 创立 Owl Rock 讲起，谈到私募信贷的演变、「SaaS 末日论」的误解、以公司而非基金为形态的发展、Oak Street 与实物资产，然后讨论数据中心和数字基础设施的资本需求、建设资金从哪里来，以及硅谷与另类资产管理日益融合。简介中关于资金规模的描述是节目方的说法。

## 8. 本月阅读与今日书摘

今天是星期六，不是计划中的工作日分期，按模板只保留书单和进度指引，不硬塞新的章节摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期六的早报面对的是休市后的市场：黄金较上一期早报回落约 0.84%，人民币官方中间价（12 月 18 日）小幅走强，而市场化参考汇率略有走弱，A 股 12 月 18 日上证微涨、深成指下跌约 0.84%。北京早晨气温 −3.5℃，今天白天晴、最高 1℃，未来三天仍以晴为主。本地方面，海淀区公布「十五五」时期城市更新规划并就高质量孵化器管理办法征求意见；昌平区政协七届一次会议闭幕，区人大会议通过各项决议。国际新闻里，曼乔内被判 35 年以上监禁，美国士兵因押注马杜罗下台被判电信欺诈罪，德国各州启动评估禁止 AfD 的委员会，日本通过新版安保文件并引发中方强烈回应，北海道以东发生 7 级以上地震。技术圈的焦点之一是 Anna's Archive 关停后的社区自救，另一条线索是 AI 给开源维护者和软件授权带来的压力：libjpeg-turbo 维护者诉说 AI 缺陷报告带来的负担，CockroachDB 宣布新版本不再公开源码，Anthropic 则公开了面向形式化验证的 Rattle 语言。模型方面，Google 发布 Gemini Helium，OpenAI 发布支持全双工视频的 GPT‑Live‑1.2。油管本期只有两条新节目，其中 Latent Space 与 Atlassian CEO 的一期把「派智能体替自己开会」作为标题问题，值得留意的是它把团队上下文的组织方式放在讨论中心。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
