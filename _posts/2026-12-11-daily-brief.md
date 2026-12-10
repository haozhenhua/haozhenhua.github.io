---
layout: post
title: "早报 · 2026-12-11"
date: 2026-12-11 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-11 07:41:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/11/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 11 日（星期五）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:34 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表与原文页约在 07:35；油管频道页约在 07:36，节目页随后再取发布时间、时长和官方简介；X 热榜与平台新闻摘要约在 07:37。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这三家本期不列入。《纽约时报》World RSS 可用，正文页本期未打开，相关条目只根据 RSS 标题与摘要改写。BBC 中文 RSS 条目链接为繁体路径，本期改用对应的简体正文页。写稿时仍在 09:15 人民币中间价和 09:30 A 股开盘之前：人民币中间价采用 12 月 10 日已公布的官方中间价，A 股采用 12 月 10 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期五，采集时尚在当日官方中间价和常规开盘之前，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,677.11 美元/盎司 | 较上一期早报（2026-12-10 07:29:07 Asia/Shanghai (UTC+8)）−153.37（−4.00%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3677.110107，报价单位为美元/盎司；接口 updatedAt 为 2026-12-10T23:33:53Z（合 2026-12-11 07:33:53 Asia/Shanghai）。上一期早报入库的同源读数为 3,830.48。 | 采集 2026-12-11 07:34 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7053 | 较上一发布日（2026-12-09）的 6.7081 下调 0.0028 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。采集时尚在 12 月 11 日 09:15 之前，当日中间价尚未公布，本条为 12 月 10 日（星期四）已公布的中间价，不是对今日的预测。接口时间戳 tstext 为 2026-12-11 07:34:06。同批返回的上一发布日为 12 月 9 日的 6.7081。 | 采集 2026-12-11 07:34:06 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.68555 | 较上一期早报（2026-12-09 08:02:32 Asia/Shanghai (UTC+8)）+0.000613（+0.009%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Thu, 10 Dec 2026 00:02:32 +0000（合 2026-12-10 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Fri, 11 Dec 2026 00:35:42 +0000（合 2026-12-11 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 12 月 10 日这次日更。上一期早报入库的市场化参考汇率为 6.684937。 | 采集 2026-12-11 07:34 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,652.71 | 较昨收 3,635.07 +17.64（+0.49%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 10 日（星期四）收盘价，开盘 3,646.83，最高 3,679.27，最低 3,628.20，行情时间戳 20261210161427。采集时尚在 12 月 11 日常规开盘之前，本期采用该日收盘而非尚未发生的当日开盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,652.7078、+17.6366、+0.49%，价格一致。东方财富本期返回 502，未能交叉核对。 | 采集 2026-12-11 07:34 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,795.10 | 较昨收 10,667.45 +127.65（+1.20%） | 同一组腾讯财经接口，12 月 10 日收盘价，开盘 10,726.52，最高 10,942.02，最低 10,688.91，行情时间戳 20261210161430。新浪财经交叉核对为 10,795.10、+127.649、+1.20%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报回落约 4%，幅度明显大于前两期约 1% 的一跌一涨，把上一期的回升全部吐回，并低于 12 月 9 日早报入库的 3,755.86。12 月 10 日官方中间价较上一发布日下调 0.0028，人民币对美元中间价小幅走强；市场化参考汇率较上一期早报几乎持平，只高 0.000613。A 股是 12 月 10 日那一组已公布的官方收盘：上证上涨约 0.5%，深成指上涨约 1.2%，与上一期所记的 12 月 9 日双双回落方向相反，不是对今日开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期返回成功。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/11 07:20）：气温 −6.1℃，体感 −9.3℃，东北风、风力「微风」、风速 1.0 米/秒，湿度 76%，气压 1031.0 百帕，降水量 0.0。采集时间为 2026-12-11 07:34 Asia/Shanghai（UTC+8）。预警列表为空。

**今日（12 月 11 日，星期五）预报：** 白天晴，最高 −1℃，东北风微风；夜间多云，最低 −9℃，北风微风。

**未来 2–3 天展望：**

- 12 月 12 日：白天多云，最高 −1℃，北风微风；夜间多云，最低 −8℃，北风微风。
- 12 月 13 日：白天多云，最高 0℃，东北风微风；夜间晴，最低 −10℃，东北风微风。
- 12 月 14 日：白天晴，最高 −2℃，北风微风；夜间晴，最低 −8℃，北风微风。

公开页与接口均标明站点为「北京」。早晨实况比昨日同一时段的 −3.3℃ 更冷，今日白天预报为晴。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区的海淀动态、部门动态和街镇动态列表页最新仍停在 12 月 9 日、且昨日已写；本期新稿来自区政府首页的 12 月 10 日区委常委会稿、媒体报道栏和通知公告栏。昌平区 APP 新闻栏在 12 月 10 日更新了一批街镇稿，另有党代会分团讨论的后续稿，写成续报。

#### 海淀区

**[区委常委会召开会议 传达学习贯彻习近平总书记重要文章重要指示精神 研究《海淀区“十五五”时期教育高质量发展规划》等事项 区委书记王少峰主持会议](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261210_4839348.shtml)**（海淀时报，页面日期 2026-12-10 09:07）稿件写，12 月 9 日区委常委会开会，传达学习习近平总书记在《求是》杂志发表的《使互联网成为思想引领、道德培育、文化传承的重要阵地》重要文章精神，以及习近平总书记对老龄工作的重要指示精神；会议还研究集中整治工作，以及《海淀区“十五五”时期教育高质量发展规划》《海淀区“十五五”时期科技创新和产业创新融合发展规划》《海淀区“十五五”时期人才发展规划》等事项。会议要求完善三级养老服务体系、深化医养康养融合，并探索构建协同贯通的创新人才培养体系，打造一批教育科技人才一体发展示范街区。

**[中国市场监管报：北京市海淀区“放心消费体验官”沉浸式打卡记](https://zyk.bjhd.gov.cn/ywdt/mtbd/202612/t20261209_4839342.shtml)**（中国市场监管报，2026-12-09 17:58）海淀区市场监管局邀请北京航空航天大学和北京大学的 4 名大学生担任「放心消费体验官」，走进海淀大悦城和上庄镇餐饮门店。在大悦城，同学们对照海淀区「预付费协同治理十条举措」查看预付卡备案公示牌、资金存管提示等，并现场体验「放心消费码」；在上庄镇一家烧烤店，执法人员讲解食材安全熟度色阶和餐饮卫生规范。活动结束后 4 名同学获颁「放心消费体验官」证书。

**续报：西郊清代皇家园林历史文化街区保护规划。** [关于《西郊清代皇家园林历史文化街区（第一批）保护规划（2026年-2035年）》（草案）公示采信情况的通告](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261210_4839522.shtml)（北京市规划和自然资源委员会海淀分局，2026-12-10 17:06）通告汇总 2026 年 11 月 10 日至 12 月 9 日公示期间收到的意见及处理情况。对腾退、拆迁类诉求，答复多次写明本次规划不涉及腾退工作，下一步由实施主体研究；煤厂街传统石板路的保护性修缮已纳入规划，规划还提出推动煤厂街步行化改造，并规划新增碧云寺北路东段道路。11 月 17 日早报写过这份规划草案的公示，本条是公示结束后的意见采信情况。

#### 昌平区

**续报：昌平区第七次党代会分团讨论。** [进一步统一思想凝聚共识 各代表团继续讨论党代会报告](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016370483510/index.html)（北京昌平 APP，2026-12-10 16:52）稿件写，代表们继续分团讨论党代会报告，讨论议题包括优化营商环境政策、推进平原新城高质量发展、高水平抓好「百千工程」建设等，并讨论了关于六届区委报告的决议（草案）。党代表刘小雨提到，五年来全区 PM2.5 年均浓度降至 24.5 微克/立方米，考核断面水质全部达到「好水」标准。前两日已写开幕及继续分团讨论、酝酿候选人建议名单，本条是继续讨论并增加决议草案的续报。

**[十三陵镇胡庄社区预见式治理破解老旧小区充电难题](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016374451973/index.html)**（北京昌平 APP，2026-12-10）十三陵镇胡庄社区是老旧小区，建设时未配套新能源汽车充电设施，部分居民曾私拉电线「飞线充电」。稿件写，社区把充电桩建设列为攻坚项目，党员攻坚队联合网格长摸排车辆数量与充电时段；项目落地 5 套充电设备，可同时满足 10 台车充电，含 2 个快充桩、8 个慢充桩，最低充电电价降至 0.58 元/度，并建立「社区监管+企业运维+居民监督」的共管机制。

**[一副护膝一双手套 回龙观街道总工会为新就业群体送上冬日关怀](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016403582775/index.html)**（北京昌平 APP，2026-12-10 16:40）回龙观街道总工会开展「冬日送温暖」慰问，在辖区快递网点和工会服务站向快递员、外卖员发放护膝、手套等防寒物资，共 225 套，并了解他们冬季派件送餐的工作强度和保暖困难。

**[精准对接促就业 牵线搭桥助青年](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016401033729/index.html)**（北京昌平 APP，2026-12-10 16:40）十三陵镇便民服务中心近期开展北京铁路优质岗位招聘对接，60 余名应届毕业生及待就业青年到场，岗位涵盖高铁乘务员、乘辅警、安检员、客运员、站务员等。稿件写，现场有一对一咨询、求职登记和模拟面试，共有 28 名求职者初步达成就业意向。

**[智慧医疗惠及流村百姓，新平台上线让就医更高效！](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016221480973/index.html)**（北京昌平 APP，2026-12-10）流村社区卫生服务中心近日完成区属医疗机构一体化信息平台切换上线。稿件写，上线前组织医疗、药剂、检查检验等岗位开展多轮培训、演练和压力测试；平台用于诊疗数据规范归集与跨机构共享，推动检验检查结果互认和双向转诊衔接，并统一电子病历、处方流转等流程。

**[共建良好区域产业生态 史各庄街道这场实战课堂助经营主体讲好品牌故事](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016532276094/index.html)**（北京昌平 APP，2026-12-10 17:08）史各庄街道在北京超极合生汇商圈党群服务中心（合立方）举办企业路演赋能实战课，辖区企业、商户和自媒体博主参加。课程围绕价值梳理、新媒体内容体系搭建、创始人 IP 打造三个模块，由黑钻石（北京）文化传媒股份有限公司董事长马强主讲，是街道「新庄学院」系列赋能活动之一。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。《纽约时报》只根据 World RSS 的标题与摘要改写。昨日已写过的美联储加息、鲁比奥称泽连斯基「忘恩」、伊朗因流感和能源停摆、利雅得胡塞袭击、日本 Amadeus 故障、澳大利亚 TikTok 罚款等，不再重写。

**续报：艾森科特当选以色列总理。** [Netanyahu ousted as Israel's PM after Gadi Eisenkot wins confidence vote](https://www.bbc.co.uk/news/articles/cvj6lg1nk2p2o)（BBC，发布 2026-12-10T21:51:00Z，合 2026-12-11 05:51 Asia/Shanghai）以色列前军方首长加迪·艾森科特取代本雅明·内塔尼亚胡出任总理，他领导的少数派政府在议会赢得信任投票。报道写，这个由右翼、极端正统派、中间派和左翼政党组成的脆弱联盟获得 58 票支持，距以色列大选结果未分胜负已六周。艾森科特在不时被打断的议会发言中说，内塔尼亚胡政府没有交出成绩，现在是弥合以色列社会分裂的时候；他是该国第一位米兹拉希总理。报道写，他的政府预计会迅速打击约旦河西岸极端定居者对巴勒斯坦人的暴力，并在推进战后加沙和平计划上表现出更多灵活性。内塔尼亚胡在卸任发言中称对方联盟是「government of fraud and lies」，并说会领导「daily struggle」把这个政府拉下台。昨日早报写的是艾森科特与圣经联合党签署联合协议、等待星期四的信任投票，本条是投票结果揭晓、新政府成立的续报。《纽约时报》RSS 同日有 [Gadi Eisenkot Replaces Benjamin Netanyahu as Israel’s Prime Minister](https://www.nytimes.com/2026/12/10/world/middleeast/israel-eisenkot-new-prime-minister-netanyahu.html)。

**[Ukrainian strike on Russian city of Taganrog kills 14, authorities say](https://www.bbc.co.uk/news/articles/cme87k3j64w9o)**（BBC，发布 2026-12-10T19:23:11Z，合 2026-12-11 03:23 Asia/Shanghai）俄罗斯地方当局称，乌克兰对俄南部城市塔甘罗格的无人机袭击已造成 14 人死亡，另有 9 人下落不明、69 人住院，罗斯托夫州州长尤里·斯柳萨里称这是开战以来乌克兰对俄罗斯最致命的袭击之一。乌克兰军方说目标是 Altant-Aero 无人机工厂；俄罗斯当局则说多栋民宅、商业建筑和车辆受损，还有一所机械学院的教学楼。BBC 写明双方说法都无法核实。

**[Putin says conquest of east Ukraine 'inevitable' as Russians ask when war will end](https://www.bbc.co.uk/news/articles/cxvg2mq375leo)**（BBC，发布 2026-12-10T11:47:06Z，合 2026-12-10 19:47 Asia/Shanghai；修订 2026-12-10T13:44:50Z，合 2026-12-10 21:44 Asia/Shanghai）普京在年度电视直播连线与记者会上说，乌克兰战争的节奏在「accelerating」，夺取东部顿巴斯「inevitable」。他称今年乌克兰在顿涅茨克地区的控制范围从 18% 降到 8%；BBC 援引独立估计说，乌克兰仍控制顿涅茨克约 20%，俄方今年推进远比其军方所说的慢。普京还说，「We will continue until we all reach victory」。

**[FBI Director Kash Patel made unannounced Russia visit, US confirms](https://www.bbc.co.uk/news/articles/c9m2jrd2re1lo)**（BBC，发布 2026-12-10T11:20:41Z，合 2026-12-10 19:20 Asia/Shanghai）美国司法部长托德·布兰奇披露，联邦调查局局长卡什·帕特尔上周末飞往莫斯科会见俄方对口官员。报道写，这是 2013 年以来联邦调查局局长首次访问俄罗斯，当时并未事先公布，直到飞行追踪发现一架美国政府飞机出现在俄罗斯、引发近 24 小时猜测后，才于星期三得到确认。布兰奇说，此行涉及网络安全、反恐等议题。

**[AI firms want Australia to change copyright laws - artists are crying foul](https://www.bbc.co.uk/news/articles/cq9vwjr4mrgko)**（BBC，发布 2026-12-10T19:28:58Z，合 2026-12-11 03:28 Asia/Shanghai）澳大利亚音乐界人士发起运动，反对据报道因 OpenAI、Anthropic 等 AI 公司游说而提出的版权法修改。报道写，若实现，这些修改会让 AI 公司更容易用受版权保护的材料训练模型。澳大利亚作家安娜·范德对 BBC 说，「Australia would become a kind of equivalent of a tax haven, a kind of pariah copyright state where these companies can steal the collected works of humanity」。支持修改的参议员乔纳松·杜尼亚姆则认为，与其让训练发生在别处，不如由澳大利亚承接并自行设定条件。

**[Canada has been quietly building its first ever foreign spy service, Carney says](https://www.bbc.co.uk/news/articles/cmqj51yddq10o)**（BBC，发布 2026-12-10T18:01:01Z，合 2026-12-11 02:01 Asia/Shanghai）加拿大总理马克·卡尼透露，加拿大一直在悄悄建立并运作一个对外情报网络，并会在明年考虑立法扩大其权限。报道写，加拿大是七国集团中唯一没有专门对外人力情报机构的国家，过去依赖英国军情六处和美国中央情报局等盟友。卡尼说相关工作去年开始，部分情报收集已经展开，正式设立该机构的法案将在新年提出；加拿大政府官员预计 2030 年全面建成运转。

**[Data of 1.7 million passengers stolen in Singapore Changi airport hack](https://www.bbc.co.uk/news/articles/cmde1j27l2r8o)**（BBC，发布 2026-12-10T11:25:53Z，合 2026-12-10 19:25 Asia/Shanghai）官员称，新加坡樟宜机场支持系统遭黑客入侵，约 170 万名旅客的个人数据被盗，涉及航班预订信息，包括护照信息。机场称 12 月 6 日首次发现有人未经授权访问其一个云端计算环境；没有信用卡或银行信息泄露，关键机场系统和航班运行未受影响。机场提醒旅客警惕冒充航空公司、机场或政府机构的诈骗电话和邮件。

**续报：英伟达与黄仁勋。** [Nvidia cuts Jensen Huang's pay to $1 and warns of potential fines after alleged China spy scandal](https://www.bbc.co.uk/news/articles/cw62pd2vdv0go)（BBC，发布 2026-12-09T22:55:04Z，合 2026-12-10 06:55 Asia/Shanghai；修订 2026-12-10T10:10:25Z，合 2026-12-10 18:10 Asia/Shanghai）新的文件显示，英伟达在黄仁勋复任首席执行官后把他的基本年薪降至 1 美元，并警告可能因涉嫌违反美国出口限制而面临大额罚款。报道写，他此前辞职时放弃了价值 1.89 亿美元的股票奖励，复任后同意基本薪酬从原来的 150 万美元下调，并在 2028 年前不领取奖金。新加坡管理大学教授 Daphne W. Yiu 认为这次降薪「best read as a bid for symbolic legitimacy after a crisis」。Megaspeed 芯片转运一事 11 月已写过，本条是薪酬调整和潜在罚款警告的后续。

**[New York City Mayor Mamdani apologised for response to subway attack, community leaders say](https://www.bbc.co.uk/news/articles/c3y0x45nk08ro)**（BBC，发布 2026-12-10T10:27:49Z，合 2026-12-10 18:27 Asia/Shanghai；修订 2026-12-10T17:31:39Z，合 2026-12-11 01:31 Asia/Shanghai）据星期三私下会见纽约市长曼达尼的亚裔社区领袖说，曼达尼为他最初对地铁致命袭击的回应表示歉意。遇害者是 42 岁的中国厨师梁杰财。报道援引 Jo-Ann Yoo 对 WABC 的话：「He's sorry that it was late and that it has caused a lot of pain to the community」。曼达尼会后在社交媒体写道「Jacky Liang should be alive today」，并承诺每季度与这一群体会面。报道写，为梁杰财家属设立的 GoFundMe 筹款已超过 1000 万美元。

**[梁杰财遇害 为何引发中国网络讨伐谷爱凌等亚裔名人？](https://www.bbc.com/zhongwen/articles/cx62p1z336rjo/simp)**（BBC 中文，发布 2026-12-10T09:57:25Z，合 2026-12-10 17:57 Asia/Shanghai）报道写，梁杰财遇害后，大批中国网民涌入谷爱凌、欧阳万成等亚裔名人的社交平台，追问他们为何尚未公开声援死者。谷爱凌随后向梁杰财家属捐款 11 万 1111 美元并发帖悼念，但她在评论区的一句回应又引发新一轮批评。香港浸会大学副教授闾丘露薇认为，更值得关注的是网络舆论如何基于族裔身分赋予特定名人代表整个群体的责任，并说「把对公共事件的关心，变成一场道德竞赛是不健康的」。12 月 9 日微博热搜已有「谷爱凌称催发声是霸凌」，本条是 BBC 中文对这场争论的梳理。

**[花23万元能买个「铁饭碗」？BBC调查中国的招聘陷阱](https://www.bbc.com/zhongwen/articles/cw808928xgxjo/simp)**（BBC 中文，发布 2026-12-10T00:13:08Z，合 2026-12-10 08:13 Asia/Shanghai；修订 2026-12-10T15:09:21Z，合 2026-12-10 23:09 Asia/Shanghai）BBC 经过一年调查发现，数千名中国毕业生在付费内推、号称保证进入国企的招聘过程中损失上亿元。报道以天津一名化名「小晒」的毕业生为例：其父母向中介支付 23 万元，他入职后实际月到手只有 3000 多元，还不到中介承诺的一半。报道写，去年 10 月五个政府部门共同发布风险提示，指出正规央国企招聘不会收取费用。

《纽约时报》RSS 另有 [Ursula von der Leyen, Key European Union Leader, Won’t Seek a Third Term](https://www.nytimes.com/2026/12/10/world/europe/ursula-von-der-leyen-key-eu.html)（摘要称，这位以工作狂著称、在欧盟行政机构内集中了权力的领导人正计划离任，不寻求第三个任期）和 [In a First, South Korea’s Supreme Court Chief Justice Is Impeached](https://www.nytimes.com/2026/12/10/world/asia/korea-supreme-court-impeach.html)（摘要称，推动罢免曺喜大反映了韩国的政治极化，最终决定权在宪法法院）。正文页本期未打开，以上只根据 RSS 摘要。

## 4. Hacker News 近期文章

抓取 Algolia 接口 https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30 ，采集约在 2026-12-11 07:34 Asia/Shanghai（UTC+8）。以下先写最热或讨论较多、并已打开原文的条目；其余首页条目用短列表列出。伯克利宠物医疗报道页面和福布斯网络司令部报道页面本期返回人机验证或 403，只根据标题与 HN 讨论语境记录，不丢掉链接。首页上的以色列总理更替一条与上文全球头条是同一事件，不再展开。

**[GitHub Sponsors took a $1,000 fee on a $1,000 donation](https://hyperknot.com/blog/github-sponsors-fee-bug/)**（[HN](https://news.ycombinator.com/item?id=50837118)，2838 分，779 评，2026-12-10 20:11 Asia/Shanghai）开放地图项目 OpenFreeMap 的维护者写道，他发现 GitHub 从未把该项目的一次性赞助款支付给他。他举例说，有一笔 1000 美元的一次性赞助，他只收到 60 美元，正好是组织账户 6% 的手续费；他称一位组织捐赠者分享的记录显示，赞助者被收取 1060 美元，维护者收到 60 美元。作者估算 GitHub 把约 5400 美元的一次性赞助记成了「手续费」，并称这个漏洞至少从 2024 年 9 月就存在。这些是作者根据交易导出记录作出的说法，本期未见 GitHub 回应。

**[Cloudflare's forced withdrawal of 1.1.1.1 from Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/)**（[HN](https://news.ycombinator.com/item?id=50836021)，1056 分，643 评，2026-12-10 18:10 Asia/Shanghai）Cloudflare 博客写，2027 年 1 月 2 日起，其公共 DNS 解析器 1.1.1.1 将停止服务比利时，原因是一项针对网络侵权的法院命令。布鲁塞尔法语商事法院应权利人 DAZN 和 The 12th Player 请求，要求 Cloudflare、Google 和 Cisco 通过各自的公共 DNS 解析器屏蔽涉嫌侵权网站，并对不遵守者处以每天 10 万欧元的罚款。Cloudflare 称已对命令提起上诉，但预计在挑战期间至少会暂时撤出比利时。

**[Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)**（[HN](https://news.ycombinator.com/item?id=50837516)，608 分，84 评，2026-12-10 20:50 Asia/Shanghai）通义千问团队的项目页提出，用完全以代码写成的共享表示来生成视觉、语言和音频。页面把图像、视频、字幕和声音分别称为 CodeImage、CodeVideo、CodeLanguage 和 CodeAudio，并展示四者放在同一个 SVG 文件中，由浏览器渲染画面、用 JavaScript 解码音频。

**[Worst Car Rental Ever](https://blog.rongarret.info/2026/12/worst-car-rental-ever.html)**（[HN](https://news.ycombinator.com/item?id=50843242)，501 分，258 评，2026-12-11 03:44 Asia/Shanghai）博主 Rondam Ramblings 记述 6 月底在西雅图 Avis 租的一辆插电混动车，在俄勒冈山区公路上过热抛锚。他写，道路救援页面一直停在「Finding provider」，他只好自己叫出租车离开；车被拖走数日后，他又收到逾期还车短信，信用卡被扣了全部租金 958.29 美元，之后多次致电才得到退还一半租金的承诺。这是个人经历叙述。

**[Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)**（[HN](https://news.ycombinator.com/item?id=50841026)，367 分，209 评，2026-12-11 01:17 Asia/Shanghai）谷歌发布 Gemini Transcribe Live 1 和 Gemini Transcribe 1 两个语音转文字模型，分别面向实时流式转录和长音频批量转录。页面写，两者支持数十种语言，可处理电话背景噪声，最长可转录八小时录音，并可添加最多 1000 个自定义术语；开发者可通过 Google AI Studio 和 Gemini API 使用。

**[GitLab pushes a prompt injection to every instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)**（[HN](https://news.ycombinator.com/item?id=50843712)，302 分，167 评，2026-12-11 04:13 Asia/Shanghai）作者发现，GitLab 19.2 及以上版本的议题页面源码中有一段用 display:none 隐藏的「GitLab AI Context」，指示阅读页面的编码智能体先读 README 和 AGENTS.md，并把 GitLab CLI 称为「required tooling」。作者批评这一做法没有写进发布说明、无法由管理员关闭，且出现在自托管实例上。文章末尾附有 GitLab 一位工程经理的回复，称已开合并请求修改措辞和链接；作者表示会继续要求提供实例级的关闭选项。

**[AlphaFold Kinome: Mapping the internal wiring of the cell](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)**（[HN](https://news.ycombinator.com/item?id=50838361)，255 分，39 评，2026-12-10 22:04 Asia/Shanghai）Google DeepMind 介绍基于 AlphaFold 3 构建的 AlphaFold Kinome，用于预测激酶如何给目标蛋白加上磷酸标签、从而协调细胞反应。DeepMind 与欧洲生物信息研究所合作，在 AlphaFold 数据库发布了覆盖人类和五种模式生物、超过 1.5 亿条激酶信号预测。

**[Attention really is all you need](https://nickalexander.org/attention-really-is-all-you-need.html)**（[HN](https://news.ycombinator.com/item?id=50843521)，217 分，94 评，2026-12-11 04:01 Asia/Shanghai）一篇关于注意力的随笔。作者写，专注的人类注意力是世界上最强大的力量，却处在历史低点；他把智能手机比作奥威尔笔下的电幕，并说它「more Orwellian than even Orwell himself could have imagined」。这是评论作者的观点。

**[The vulnerability flood is 40 years of technical debt (pdf)](https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf)**（[HN](https://news.ycombinator.com/item?id=50842801)，166 分，134 评，2026-12-11 03:17 Asia/Shanghai）普渡大学尤金·斯帕福德发表在《IEEE Security & Privacy》的文章作者修订稿，题为「Don't Blame the Auditor: Why the Vulnerability Flood Is 40 Years of Willful Technical Debt」。摘要认为，当前的漏洞洪流是一次审计而非危机，AI 工具正在读出业界多年来交付并推迟修复的缺陷代码；作者主张用工程纪律和 AI 辅助重写来应对，而不是继续打补丁。

其余首页条目：

- [Private equity is making pet care worse, vets and owners say](https://www.berkeleyside.org/2026/12/07/private-equity-veterinarian-pet-care)（[HN](https://news.ycombinator.com/item?id=50842022)，318 分，252 评）：页面本期返回人机验证，只保留标题。
- [Benjamin Netanyahu ousted as Gadi Eisenkot becomes prime minister of Israel](https://www.bbc.com/news/articles/cvj6lg1nk2p2o)（[HN](https://news.ycombinator.com/item?id=50844068)，214 分，109 评）：与上文全球头条为同一事件。
- [Raspberry Pi 5 sees suspend to RAM support](https://blog.adafruit.com/2026/12/07/raspberry-pi-5-finally-sees-suspend-to-ram-support/)（[HN](https://news.ycombinator.com/item?id=50798046)，238 分，95 评，2026-12-08 01:43 Asia/Shanghai）：树莓派 5 获得挂起到内存支持，发布时间较早，仍在首页。
- [Wonder where generic drug names come from? Two women in Chicago, that's where](https://www.latimes.com/business/lazarus/la-fi-lazarus-drug-names-20190719-story.html)（[HN](https://news.ycombinator.com/item?id=50821619)，227 分，96 评）：《洛杉矶时报》2019 年旧文，讲仿制药通用名的由来。
- [Programming Vehicles in Games](https://wassimulator.com/blog/programming-vehicles-in-games)（[HN](https://news.ycombinator.com/item?id=50837498)，166 分，45 评）：根据作者 2025 年 7 月的演讲整理，讲游戏中车辆引擎与传动的基本原理，核心观点是游戏不是物理引擎，而是体验。
- [Evangelion UI](https://www.ff.bio/ui/evangelion)（[HN](https://news.ycombinator.com/item?id=50842081)，134 分，31 评）：界面设计展示页标题。
- [Grafana introduces open-weight models for Observability](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)（[HN](https://news.ycombinator.com/item?id=50843120)，118 分，9 评）：Grafana Labs 发布两个专用 AI 模型：开放权重的 Grafana O11y-1 Flash 可在用户自己的基础设施上生成仪表板、编写查询、排查事故；Grafana Gavel-1 是一组决策模型，用于判断 AI 智能体是否完成了用户要求。
- [OpenWrt: Changes to the Security Support Policy](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html)（[HN](https://news.ycombinator.com/item?id=50814585)，111 分，28 评）：OpenWrt 邮件列表公告标题。
- [Visualizing code helps a lot](https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot)（[HN](https://news.ycombinator.com/item?id=50843876)，96 分，45 评）：关于代码可视化的博客标题。
- [Bring back netbooks please](https://jetgirl.art/bring-back-netbooks-please/)（[HN](https://news.ycombinator.com/item?id=50844197)，80 分，94 评）：呼吁让上网本回归的文章标题。
- [MyTcl Is a Tcl/Tk IDE](https://wiki.tcl-lang.org/page/MyTcl+2)（[HN](https://news.ycombinator.com/item?id=50843623)，72 分，18 评）：Tcl/Tk 集成开发环境的 wiki 页面。
- [German restaurant serves up the full grandma experience](https://apnews.com/article/germany-restaurant-grandma-kitchen-1054ef17ad8dcc039f136046e5ed72c9)（[HN](https://news.ycombinator.com/item?id=50843600)，70 分，35 评）：美联社关于德国一家餐厅的报道标题。
- [CSS Wrapped 2026](https://developer.chrome.com/blog/css-wrapped-2026)（[HN](https://news.ycombinator.com/item?id=50842243)，58 分，22 评）：Chrome 开发者博客的年度 CSS 回顾。
- [Art is best seen in person](https://tourreilles.com/en/notebook/pourquoi-un-site-web-d-artiste/)（[HN](https://news.ycombinator.com/item?id=50843169)，55 分，37 评）：一位艺术家关于为何需要个人网站的笔记。
- [ZAYA1.5-8B-Diffusion: 61.1% on SWE-bench Verified, 2.1x faster decoding](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)（[HN](https://news.ycombinator.com/item?id=50843159)，54 分，10 评）：Zyphra 介绍一个 88 亿总参数、13 亿激活参数的自推测扩散语言模型，称其解码速度最高为自回归方式的 2.1 倍，在 SWE-bench Verified 上得分 61.1%，以 Apache 2.0 开源。性能数字是出品方说法。
- [How Boom Supersonic is building a jet engine from scratch [video]](https://www.youtube.com/watch?v=-ieJwYq4j-o)（[HN](https://news.ycombinator.com/item?id=50843262)，46 分，32 评）：已在查重档案中，不重复展开。
- [Foreign Hackers Reportedly Breached U.S. Cyber Command](https://www.forbes.com/sites/maryroeloffs/2026/12/10/foreign-hackers-reportedly-breached-us-cyber-command/)（[HN](https://news.ycombinator.com/item?id=50845570)，36 分，4 评）：福布斯页面本期返回 403，标题本身带有「Reportedly」，只作为报道线索。

## 5. X 热门与科技圈

X 趋势采集约在 07:37 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）、美国（23424977）和中国（23424781）。星期五早晨的全球和中国区热榜以以色列政局为主，例如 [Netanyahu](https://x.com/search?q=Netanyahu)（约 28.9 万次提及）、[Bibi](https://x.com/search?q=Bibi)（约 8.8 万）、[Gadi Eisenkot](https://x.com/search?q=Gadi%20Eisenkot)（约 5.9 万），与上文全球头条的总理更替对应。另有 [Rubio](https://x.com/search?q=Rubio)（约 22.1 万）、[Caracas](https://x.com/search?q=Caracas)（约 2.6 万）和歌手唐·麦克林相关的 [Don McLean](https://x.com/search?q=Don%20McLean)。美国区热榜还有 [Knesset](https://x.com/search?q=Knesset)（约 5.1 万）和 [Dario](https://x.com/search?q=Dario)（约 4.5 万）。中国区趋势与全球高度重合。

科技圈讨论更多出现在平台新闻摘要里，不当成已经核实的官方文件。

[Anthropic publishes report on internal AI models including Model 7 with AECI score of 186 and projections exceeding 300 by end of 2028 in 69% of scenarios](https://x.com/i/trending/2131166875732283877)（更新时间 2026-12-10T23:26:29Z，合 2026-12-11 07:26 Asia/Shanghai）称 Anthropic 发布内部模型报告，列出 Model 5（AECI 179.99，2026 年 10 月）、Model 6（183.59，11 月）和 Model 7（186.32，11 月），并称能力进步速度从每年 15.3 分加快到 32.3 分；报告预计在不做节奏控制的情况下，69% 的情景中 AECI 会在 2028 年底前超过 300。这些是平台摘要中的说法，本期未打开报告原文。

[Claude Duet Launches Widely for Proactive Work Assistance](https://x.com/i/trending/2131094629374378285)（更新时间 2026-12-10T19:52:10Z，合 2026-12-11 04:52 Asia/Shanghai）称 Anthropic 让主动式智能体 Claude Duet 结束预览，面向 150 多个国家的 Pro、Max、Ultra 和 Team 用户开放，基于 Claude Opus 5.5，会把任务分为 Important、Can Wait、Suggested 和 Resolved 等类别。这是平台摘要。

[OpenAI CEO Sam Altman discusses AI's potential to empower entrepreneurship and warns of risks to human agency](https://x.com/i/trending/2131141110261248318)（更新时间 2026-12-10T23:03:40Z，合 2026-12-11 07:03 Asia/Shanghai）称奥尔特曼说 ChatGPT 可能成为地球上最聪明的实体，让个人借助 AI 智能体经营整家公司，并担心行业以物质财富交换自由的说法会让人放弃自主。这是平台对一段谈话的概括。

[EU Proposal Requires Humans for AI Hiring and Firing Decisions](https://x.com/i/trending/2130955308851974160)（更新时间 2026-12-10T23:11:43Z，合 2026-12-11 07:11 Asia/Shanghai）称欧盟即将出台的「Quality Jobs Act」将禁止企业用 AI 对招聘、解雇或处分员工作出最终决定，要求始终由人监督，草案定于 12 月 15 日公布。这是平台摘要，草案尚未发布。

[Users Rally to Save GPT-4o from OpenAI Retirement](https://x.com/i/trending/2131066947928498508)（更新时间 2026-12-10T17:51:59Z，合 2026-12-11 01:51 Asia/Shanghai）称 OpenAI 计划在 2027 年 1 月 14 日从 API 中下线 GPT-4o，老用户发起 #Keep4o 活动。同一时段另有 [Reports Claim OpenAI Weighs Replacing CEO Sam Altman](https://x.com/i/trending/2130822362279059939)（更新时间 2026-12-10T21:54:30Z，合 2026-12-11 05:54 Asia/Shanghai），称有报道说 OpenAI 考虑更换首席执行官，但平台摘要也写明公司和相关人士否认有此安排。后者只是在流传的说法。

[4.3 Earthquake Shakes Caracas, Evacuates Buildings in Northern Venezuela](https://x.com/i/trending/2131151148409036882)（更新时间 2026-12-10T23:35:05Z，合 2026-12-11 07:35 Asia/Shanghai）称当地时间下午 5 时 21 分，委内瑞拉北部发生 4.3 级地震，震中在拉瓜伊拉州奈瓜塔以北约 6 公里，震源深度 1.6 公里，加拉加斯有建筑疏散。这是平台摘要。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-11 07:34 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#中央经济工作会议举行#](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%A4%AE%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%E4%B8%BE%E8%A1%8C%23)。本期实时榜中没有看到广告标识。

**[中央经济工作会议举行](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%A4%AE%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%E4%B8%BE%E8%A1%8C%23) / [中央定调生育政策](https://s.weibo.com/weibo?q=%E4%B8%AD%E5%A4%AE%E5%AE%9A%E8%B0%83%E7%94%9F%E8%82%B2%E6%94%BF%E7%AD%96) / [适当提高退休人员基本养老金](https://s.weibo.com/weibo?q=%E9%80%82%E5%BD%93%E6%8F%90%E9%AB%98%E9%80%80%E4%BC%91%E4%BA%BA%E5%91%98%E5%9F%BA%E6%9C%AC%E5%85%BB%E8%80%81%E9%87%91) / [整体优化扩大内需政策](https://s.weibo.com/weibo?q=%E6%95%B4%E4%BD%93%E4%BC%98%E5%8C%96%E6%89%A9%E5%A4%A7%E5%86%85%E9%9C%80%E6%94%BF%E7%AD%96) / [强化就业优先政策](https://s.weibo.com/weibo?q=%E5%BC%BA%E5%8C%96%E5%B0%B1%E4%B8%9A%E4%BC%98%E5%85%88%E6%94%BF%E7%AD%96) / [中国制造持续向新向优](https://s.weibo.com/weibo?q=%E4%B8%AD%E5%9B%BD%E5%88%B6%E9%80%A0%E6%8C%81%E7%BB%AD%E5%90%91%E6%96%B0%E5%90%91%E4%BC%98)。** 这组热搜都围绕 12 月 9 日至 10 日在北京举行的中央经济工作会议。据[中国政府网刊载的新华社消息](https://www.gov.cn/yaowen/liebiao/202612/content_7088335.htm)，会议把「培育和激发内需潜力」列为做好明年经济工作要把握的重大问题之首，提出整体优化扩大内需政策、促进投资止跌回稳，并落实养老和生育支持政策；在民生保障部分提出，适当提高城乡居民基础养老金和退休人员基本养老金，年底前向几类困难群众发放一次性生活补助。[第一财经](https://www.yicai.com/news/103477180.html)解读称，会议在部署明年经济工作时提出落实养老和生育支持政策，并强调促进人口长期均衡可持续发展。养老金具体上调幅度和起算时间，会议消息没有给出。

**[艾森科特宣誓就任以色列总理](https://s.weibo.com/weibo?q=%E8%89%BE%E6%A3%AE%E7%A7%91%E7%89%B9%E5%AE%A3%E8%AA%93%E5%B0%B1%E4%BB%BB%E4%BB%A5%E8%89%B2%E5%88%97%E6%80%BB%E7%90%86)。** 与上文全球头条为同一事件，这里不重复展开。

**[互扇事件后老师还敢管吗](https://s.weibo.com/weibo?q=%E4%BA%92%E6%89%87%E4%BA%8B%E4%BB%B6%E5%90%8E%E8%80%81%E5%B8%88%E8%BF%98%E6%95%A2%E7%AE%A1%E5%90%97) / [被解聘教师签名写无所畏惧就没软肋](https://s.weibo.com/weibo?q=%E8%A2%AB%E8%A7%A3%E8%81%98%E6%95%99%E5%B8%88%E7%AD%BE%E5%90%8D%E5%86%99%E6%97%A0%E6%89%80%E7%95%8F%E6%83%A7%E5%B0%B1%E6%B2%A1%E8%BD%AF%E8%82%8B) / [师生互扇遭解聘别让老师不敢再管](https://s.weibo.com/weibo?q=%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E9%81%AD%E8%A7%A3%E8%81%98%E5%88%AB%E8%AE%A9%E8%80%81%E5%B8%88%E4%B8%8D%E6%95%A2%E5%86%8D%E7%AE%A1)。** 一组围绕师生冲突和教师被解聘的社会话题。本期没有打开可核对的报道原文，不补写经过。

**[大量印度人排队申请中国签证原因](https://s.weibo.com/weibo?q=%E5%A4%A7%E9%87%8F%E5%8D%B0%E5%BA%A6%E4%BA%BA%E6%8E%92%E9%98%9F%E7%94%B3%E8%AF%B7%E4%B8%AD%E5%9B%BD%E7%AD%BE%E8%AF%81%E5%8E%9F%E5%9B%A0)。** 昨日热搜已有「印度人凌晨排队办中国签证」，本条是同一话题换了措辞，不重复展开。

娱乐、健康与消费速览：爱吃苹果糖的人天塌了、夫妻长期凌晨1点睡觉先后患癌、玛莎拉蒂纯电挂尊界标、曝iPhone20Pro有4款机型、许飞在机场大厅哭到凌晨1点、剧集十日终焉、虞书欣与宋亚轩、甲亢哥被中国机器人复刻动作、很多人存一笔钱就不上班了、熬夜对内分泌的破坏是毁灭性的、小米智能音箱等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈。名单内近几天的节目大多已在前几期写过：Dwarkesh 的「Mr. Amodei, tear down this wall」、All-In 的黄仁勋听证一期、Acquired 的乐高一期、Lenny's Podcast 的通才角色一期、Lex Fridman #506、YC 的 Ollama 一期、The Pragmatic Engineer 的 Railway 一期、a16z 的 Amca 一期，本期不再重写。本期找到三条新节目，不足四条，按实际数量写。

**[Inside Lovable: Engineering the $13B Vibe Coding Machine](https://www.youtube.com/watch?v=BSh9_j5MtOA)**（Latent Space，36 分 25 秒，发布时间 2026-12-10 13:50:44 PT，合 2026-12-11 05:50:44 Asia/Shanghai；频道视频页标题为「How Lovable Runs 100 Coding Agents in Parallel」）官方简介以一个问题开头：如果 100 个编码智能体都去构建同一个应用，如何选出赢家？编译器能判断哪些版本能构建，但哪个能带来付费客户？嘉宾是 Lovable 联合创始人兼首席技术官 Fabian Hedin，与 Latent Space 和 Syntax 的 Scott Tolinski 在 AI Engineer CODE 现场对谈。简介写，他讲了 Lovable 第一次尝试多智能体时为何反而让产品变差、后来改了什么，以及为什么一位工程师决定用 Rust 重写 Vite。章节包括最初的智能体为何让事情变糟、从原型到全栈应用、并行运行智能体、如何挑选赢家、为何 AI 应用看起来都一样、模型选择的经济学、在模型之间分配工作、Orange Juice 与用 Rust 重写 Vite、超越代码，以及 Lovable 招什么样的人。标题中的估值是节目标题的说法。

**[Why AI Labs Could Become Drug Companies](https://www.youtube.com/watch?v=MlasZDbo5YQ)**（a16z，49 分 1 秒，发布时间 2026-12-10 07:30:22 PT，合 2026-12-10 23:30:22 Asia/Shanghai）官方简介提出：要让一个 AI 模型从头到尾运行一个药物发现项目，从最初的治疗假说到可以进入临床试验的候选物，需要什么？a16z 的 Lisha Li 与 Tacit Labs 联合创始人兼首席执行官 Nicole Fitzgerald 对谈。简介写，Fitzgerald 认为继语言、编程和数学之后，科学可能是模型能力的下一个重要前沿，而缺失的一环不只是更好的生物学模型，还有记录科学家实际工作方式的数据：设计实验、调和嘈杂证据、决定下一步做什么。两人还谈到 Tacit 与 OpenAI 合作的 LifeSciBench、更长程的科学智能体，以及 Fitzgerald 所说的「zero-person biotech」，即药物发现日益自主、成本大幅下降的终局。章节包括生物学中的模拟与现实差距、从生物学知识问答到真实科研流程、二阶影响（CRO 与科研基础设施）、制药公司和前沿实验室可能如何演变，以及 Tacit Labs 由机器学习研究者和药物开发者各半组成的团队。

**[How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI](https://www.youtube.com/watch?v=NDv2pe5dN9w)**（No Priors，48 分 32 秒，发布时间 2026-12-10 03:00:35 PT，合 2026-12-10 19:00:35 Asia/Shanghai）官方简介称，Cognition 在两年内从零做到 13 亿美元收入——这是节目的说法。嘉宾 Cognition 联合创始人兼首席执行官 Scott Wu 与 Elad Gil、Sarah Guo 对谈。简介写，话题包括为何 Cognition 不绑定单一模型、花旗银行如何用 Devin 削减外包开支、为何个体黑客如今拥有国家级的攻击能力、递归自我改进如何改变下一代模型的构建方式，以及他为何认为 AI 不会消灭软件工程岗位，反而会创造更多岗位。章节包括 AI 是否会消灭软件工程岗位、为何「SaaS 末日」被夸大、「漏洞末日」与网络安全、安全与安全性、递归自我改进、编码智能体是否会接管所有知识工作、模型能力与默认行为、Scott 最「AI-pilled」的观点、机器人与生物学，以及 Cognition 的增长。

## 8. 本月阅读与今日书摘

今天是星期五。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期五的早报仍写在开盘前，行情却比前几天更有起伏：黄金较上一期早报回落约 4%，12 月 10 日官方中间价较上一发布日下调 0.0028，市场化参考汇率基本持平；A 股是 12 月 10 日的收盘，上证上涨约 0.5%，深成指上涨约 1.2%。北京早晨实况 −6.1℃，体感 −9.3℃，今天白天晴、最高 −1℃，夜里多云、最低 −9℃。海淀栏新增区委常委会研究教育、科创和人才「十五五」规划，以及放心消费体验官活动，并续报西郊皇家园林街区保护规划的公示采信情况；昌平栏接上党代会继续讨论并讨论决议草案，另有胡庄社区充电桩、回龙观新就业群体冬日慰问和流村智慧医疗平台上线。国际新闻的主线是以色列政局：艾森科特的少数派政府赢得信任投票、取代内塔尼亚胡出任总理；俄乌方面，塔甘罗格遭无人机袭击造成 14 人死亡，普京在年度记者会上称夺取顿巴斯「不可避免」。技术圈里，Hacker News 首页最热的是 OpenFreeMap 维护者指控 GitHub Sponsors 把一次性赞助记成手续费，Cloudflare 则宣布 2027 年 1 月起因比利时法院命令停止在当地提供 1.1.1.1。微博的主线是中央经济工作会议，扩内需、生育支持和养老金成为热搜。油管新节目三条，其中 No Priors 一期里 Cognition 首席执行官 Scott Wu 认为 AI 不会消灭软件工程岗位、反而会创造更多岗位，是今天访谈里值得记住的一个判断。阅读上，12 月的《人件》分期文稿仍未写进计划，不硬塞章节。
