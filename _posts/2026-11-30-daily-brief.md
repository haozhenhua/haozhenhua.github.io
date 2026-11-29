---
layout: post
title: "早报 · 2026-11-30"
date: 2026-11-30 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-11-30 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/11/30/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 11 月 30 日（星期一）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:33–07:34 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:33，原文页约在 07:37；X 热榜约在 07:37 前后；油管频道页约在 07:33，节目页约在 07:37；神舟二十三号官方通报与西班牙大选相关页面约在 07:37–07:38。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World / International RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401；美联社经由 RSSHub 的源返回 403（Cloudflare 验证页），这三家本期不列入。《纽约时报》World RSS 可用，但正文页返回 403，相关条目只根据 RSS 标题与摘要改写；东方财富行情接口返回 502，A 股以腾讯财经为准，新浪财经交叉核对。一篇 Hacker News 原文返回 403，另一篇 1999 年旧文抓取失败，已在相应栏目说明。今天是星期一，写稿时当日人民币中间价（通常约 09:15 公布）和 A 股开盘（09:30）尚未公布，人民币中间价与 A 股本期采用 11 月 27 日（星期五）已公布的官方读数。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期一早晨，证券市场尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,717.20 美元/盎司 | 较上一期早报（2026-11-29 07:34:27 Asia/Shanghai (UTC+8)）+67.20（+1.84%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3717.199951，报价单位为美元/盎司；接口 updatedAt 为 2026-11-29T23:32:59Z（合 2026-11-30 07:32:59 Asia/Shanghai）。涨跌按上一期早报入库的同源读数 3,650.00 计算。 | 采集 2026-11-30 07:33:24 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7075 | 较上一发布日（2026-11-26）的 6.7096 下调 0.0021 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。今天是星期一，写稿时当日中间价尚未公布，本条为 11 月 27 日（星期五）已公布的中间价，不是尚未发生的周一中间价。 | 接口时间戳 2026-11-30 07:33:23，采集 2026-11-30 07:33:24 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.674992 | 较上一期早报（2026-11-28 08:02:31 Asia/Shanghai (UTC+8)）+0.004064（+0.06%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Sun, 29 Nov 2026 00:02:31 +0000（合 2026-11-29 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Mon, 30 Nov 2026 00:35:41 +0000，采集时尚未到达，故仍是 11 月 29 日这次日更。 | 采集 2026-11-30 07:33:24 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,606.49 | 较昨收 3,476.88 +129.61（+3.73%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 11 月 27 日（星期五）收盘价，开盘 3,482.38，最高 3,610.72，最低 3,467.41，行情时间戳 20261127161427。今天是星期一，写稿时尚未开盘，本期采用该日收盘而非开盘或盘中价。东方财富接口返回 502，数值以腾讯财经为准；[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,606.4868、+129.6052、+3.73%，价格一致。 | 采集 2026-11-30 07:33:23 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,814.02 | 较昨收 10,084.04 +729.98（+7.24%） | 同一组[腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 接口，11 月 27 日收盘价，开盘 10,121.14，最高 10,814.19，最低 10,075.83，行情时间戳 20261127161412。新浪财经交叉核对为 10,814.02、+729.975、+7.24%，一致。东方财富返回 502。 | 采集时间同上 |

黄金较上一期早报明显抬升；市场化参考汇率略走高。A 股和人民币中间价仍是上周五那一组官方数字，不是对今天开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；接口 https://weather.cma.cn/api/weather/view?stationid=54511 于 2026-11-30 07:33:24 Asia/Shanghai（UTC+8）返回成功，lastUpdate 为 2026/11/30 07:20。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。该接口本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有降水量字段，不编造雨量。预警列表 alarm 本期为空。

**当前实况**（接口 now，源站更新 2026/11/30 07:20）：气温 −0.9℃，体感 −3.9℃，天气相关字段为东北风、风力「微风」、风速 1.6 米/秒，湿度 73%，气压 1010.0 百帕，降水量 0.0。

**今日（11 月 30 日，星期一）预报：** 白天晴，最高 15.0℃，北风 3～4 级；夜间晴，最低 0.0℃，北风，微风。

**未来 2–3 天展望：**

- 12 月 1 日（星期二）：白天晴，最高 10.0℃，南风微风；夜间多云，最低 0.0℃，北风微风。
- 12 月 2 日（星期三）：白天多云，最高 9.0℃，北风微风；夜间多云，最低 0.0℃，北风微风。
- 12 月 3 日（星期四）：白天多云，最高 8.0℃，东北风微风；夜间阴，最低 0.0℃，南风微风。

### 海淀区与昌平区本地新闻

本地新闻列表于 07:33 前后抓取，原文页约在 07:37。已经写过的事件不重复展开。

#### 海淀区

海淀要闻、政务动态、部门动态、街镇动态和通知公告列表，今早未见比既有早报更新的近日稿件。上周末的区政要闻栏仍停在 11 月 27 日已写过的「东升杯」总决赛、区领导调研和接访等条目。来源较薄，故不把更早的旧稿凑进目录。

#### 昌平区

**[区委常委会召开会议，传达学习习近平总书记近期重要讲话精神，研究区两会召开等事项](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112521075724143/index.html)**。来源：北京昌平 APP，日期 2026-11-25 21:23。稿件称，11 月 25 日召开的区委常委会传达了有关法治、考察、开放和老龄工作的讲话与指示精神，并听取召开区七届人民代表大会第一次会议、区政协七届一次全体会议的有关事项汇报。报道写，会议把今年称作换届之年，要求人大常委会办公室做好会议服务保障，政府办紧盯重要指标和重大项目；对区政协，则提到继续擦亮「昌协商」品牌。稿件没有给出两会的具体开幕日期，也不把筹备安排写成会议已经召开。

**[喜迎党代会·奋进正当时：迭代升级营商环境 厚植经营主体成长沃土](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112516430374665/index.html)**。来源：北京昌平 APP，日期 2026-11-25 16:58。这是一篇回顾性区政稿，把近五年营商环境改革写成「累计推出千余项改革任务，形成近 400 项典型案例、约 70 项首创性改革」——这些是报道给出的累计统计。文中举例包括中软国际中国总部项目以「告知承诺制」在 0.5 个工作日内取得规划许可证，以及「个转企」一窗通办、股权信托财产登记、AI 智能登记咨询等，并写全区 1598 项事项已实现全程网办。上述时限、事项数和「首例」「首批」表述均来自这则报道，不是本期对审批系统的独立核验。

**[喜迎党代会·奋进正当时｜深耕全链条服务 打造人才集聚「强磁场」](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112515305060460/index.html)**。来源：北京昌平 APP，日期 2026-11-25 15:46。稿件介绍「星斗」「雨燕」「骐骥」「云台」四项人才培养集聚行动，以及「昌聚工程」实施细则。报道给出的累计数字是：近五年来「昌聚工程」认定高层次人才 565 人，四项行动覆盖各类人才 5000 余人次。文中还写到青年人才创新创业生态区工作方案等 19 方面支持举措。这些人数和政策名称都是报道口径。

**[快速抢修故障路灯 点亮村民幸福出行路](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026112715582152294/index.html)**。来源：北京昌平 APP，日期 2026-11-27 16:13。报道称，流村镇黑寨村刘庄片区路灯电线被大风刮断，导致短路、路灯全部熄灭；村「两委」组织检修，次日合闸仍跳闸，经分段排查并更换损坏部件，两天后片区路灯恢复照明。这是一则具体的乡村设施抢修报道，不是全区路灯运行公报。

**续报：美国白蛾越冬蛹除治。** 此前早报已写过全区累计挖蛹和东小口、回龙观等地的行动。11 月 27 日稿 **[筑牢森林屏障 流村镇开展冬季林业病虫害防控培训](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026112715565730735/index.html)** 把范围收到流村镇：区植保站专家现场讲解越冬蛹形态、藏匿位置和挖除、处置流程，并做实操示范。镇里要求各村按网格化巡查，覆盖林地、村庄和房前屋后。这是培训与部署报道，不是新的全区挖蛹统计。

## 3. 全球头条

BBC World、BBC 中文和《纽约时报》World RSS 于 2026-11-30 07:33:23–07:33:25 Asia/Shanghai（UTC+8）抓取成功。《卫报》World / International RSS 返回 403；路透社返回 401；美联社 RSSHub 源返回 403，这三家本期不列入。纽约时报正文页返回 403，相关条目只根据 RSS 标题与摘要改写，不假装读过全文。BBC World 的 RSS 里没有单独的西班牙大选结果稿，只有选举前的视频条目；结果页是随后打开的 BBC 直播报道。

**续报：西班牙大选。** 昨报只写到星期日将举行大选、当时开票还太早。BBC 直播稿 **[Spain election: PM Sánchez concedes election defeat with right-wing parties heading for majority](https://www.bbc.com/news/live/ck1ew0l2dj6dt)**（页面于 2026-11-30 07:38 前后抓取）写，保守派人民党（PP）宣布获胜，首相佩德罗·桑切斯（Pedro Sánchez）已承认失败。直播摘要在「超过 96% 选票已计」时给出的席次是：PP 133 席，极右翼 Vox 52 席，社会党（PSOE）115 席；议会多数线为 176 席，PP 与 Vox 若组成联盟，将超过这一门槛。稿件写选民投票率已超过 78%，并称这是数十年来最高之一；另一处在约 80% 计票时给出的投票率为 79.5%，并标明数字尚未最终确定。桑切斯说这是「sad night」，接受结果「without any doubts」，并表示已电话祝贺 PP 领导人阿尔贝托·努涅斯·费霍（Alberto Núñez Feijóo）；费霍祝贺 Vox 领导人圣地亚哥·阿瓦斯卡尔（Santiago Abascal），并说将「govern without fear or excuses」。阿瓦斯卡尔则把桑切斯离职称为「mission accomplished」。这些都是计票接近完成时的报道数字和公开表态：联盟是否以及如何组成，仍有待后续谈判，不宜写成新政府已经就职。纽约时报 RSS **[Live Updates: Right-Wing Bloc Wins Spanish Election, Defeating Sánchez](https://www.nytimes.com/live/2026/11/29/world/spain-election-results)**（Sun, 29 Nov 2026 23:20:31 +0000，合 2026-11-30 07:20:31 Asia/Shanghai）也把结果概括为桑切斯落败，并写这可能使极右翼人士数十年来首次进入政府——正文页返回 403，细节以已打开的 BBC 直播稿为准。

**[Switzerland votes to ease strict arms export rules](https://www.bbc.co.uk/news/articles/cm93r0zgwnreo)**（BBC，RSS 时间 Sun, 29 Nov 2026 14:09:46 GMT，合 2026-11-29 22:09:46 Asia/Shanghai）。报道写，瑞士选民以 54.3% 对 45.7% 通过放宽武器出口限制的提案，允许向 36 个西方国家在其处于战争状态时仍出售武器。支持者认为这关系到本国军工竞争力，反对者则警告会损害中立传统。稿件明确写，乌克兰仍不在可售范围内，政府称对乌出口继续被禁止；俄罗斯则受禁运约束。改革还不再要求买方日后向第三国转售时必须征得瑞士同意。议会 2025 年已通过放宽，左翼政党和非政府组织依直接民主程序提起公投。

**[Houthis say they targeted Saudi gas facilities and port of Jeddah](https://www.bbc.co.uk/news/articles/cmx2rd4glgy0o)**（BBC，RSS 时间 Sun, 29 Nov 2026 21:25:49 GMT，合 2026-11-30 05:25:49 Asia/Shanghai）。续报：上周已有胡塞武装袭击沙特首都摩天楼的报道。此稿写，胡塞方面宣称袭击了吉达港、天然气设施及其他目标；报道称沙特方面尚未确认这些袭击及是否造成破坏。沙特主导的联军则说，打击了也门拉斯伊萨港（Ras Isa）的胡塞目标，并拦截了三枚巡航导弹。胡塞军事发言人叶海亚·萨雷（Yahya Saree）把行动称为对沙特「侵略」的回应；联军发言人图尔基·马利基（Turki al-Maliki）则称是对胡塞试图袭击平民与民用设施的回击。双方说法对峙，破坏程度本期没有独立确认。纽约时报 RSS **[Pakistan Sends Troops to Saudi Arabia for Defense Amid War With Houthis](https://www.nytimes.com/2026/11/29/world/middleeast/pakistan-defending-saudi-arabia-houthis.html)** 写巴基斯坦向沙特派出部队，正文页返回 403，只按 RSS 标题与摘要记下这条动向，不展开未读到的细节。

**['They just kept killing': Ex-president's murder trial to re-open memories of violent drug war](https://www.bbc.co.uk/news/articles/cqlym41jnezgo)**（BBC，RSS 时间 Sat, 28 Nov 2026 23:14:55 GMT，合 2026-11-29 07:14:55 Asia/Shanghai）。报道写，国际刑事法院定于星期一开庭审理菲律宾前总统罗德里戈·杜特尔特（Rodrigo Duterte），他被控在反毒品运动中犯下危害人类罪，具体指控包括三项谋杀和谋杀未遂；稿件称运动中有数千名所谓毒贩被枪杀，许多家属说亲人是无辜的。支持者仍认为他不应出现在海牙，并指责现政府出卖主权；受害者家属则把审判看成在国内长期缺位之后的问责。写稿时是上海星期一早晨，不宜把「将开庭」写成庭审已经结束。纽约时报 RSS 同日也有一篇关于这场审判的说明稿，正文页返回 403。

**[About 2,000 migrants arrive in Crete by boat since Friday, Greek officials say](https://www.bbc.co.uk/news/articles/c60rk0kgxklzo)**（BBC，RSS 时间 Sun, 29 Nov 2026 17:36:28 GMT，合 2026-11-30 01:36:28 Asia/Shanghai）。希腊官员称，自星期五以来约有 2000 名移民乘船抵达克里特岛，移民部长把这波周末抵达称为今年最困难的一次。稿件引用联合国数字称，希腊今年已有超过 4 万人抵达，超过 2025 年全年；政府近日宣布计划在伊拉克利翁附近开设临时安置设施。

**[Google halts 'illegal construction' of Belgian AI data centre](https://www.bbc.co.uk/news/articles/c9m2jz4vnmreo)**（BBC，Published 29 November 2026, 02:28 GMT，合 2026-11-29 10:28 Asia/Shanghai）。报道写，谷歌已暂停在比利时法尔西耶纳（Farciennes）的数据中心施工，等待「additional guidance」；瓦隆大区发言人把未经正确规划许可的施工称为「重大违法行为」。谷歌声明称在比利时运营超过 15 年，仍承诺遵守当地法律。当地媒体报道，公司希望把冷却方式改为从桑布尔河取水，地区官员拒绝后工地仍继续施工，引发居民和环保组织抗议。案件排在新年后开庭。这些是当局、公司和当地媒体的各自说法，不是已经作出的判决。

**[New Restrictions on War Coverage Stir Press Freedom Concerns in Ukraine](https://www.nytimes.com/2026/11/29/world/europe/ukraine-press-freedom.html)**（《纽约时报》RSS，Sun, 29 Nov 2026 13:00:55 +0000，合 2026-11-29 21:00:55 Asia/Shanghai）。RSS 摘要写，基辅将禁止记者报道俄罗斯打击关键基础设施的细节。正文页返回 403，本期只根据标题与摘要记下这一限制，不补充未读到的条款原文。

**续报：以色列组阁谈判。** 昨报已写到内塔尼亚胡提议与加迪·艾森科特（Gadi Eisenkot）分权。BBC **[Israeli leadership rivals discuss differences but no more talks planned, reports say](https://www.bbc.co.uk/news/articles/c862pnqlx73wo)**（RSS 时间 Sun, 29 Nov 2026 14:47:03 GMT，合 2026-11-29 22:47:03 Asia/Shanghai）写，两人星期日举行了「事务性」会谈，但以媒体报道双方分歧仍大，决定不再安排谈判团队续谈。艾森科特转而先与己方政党谈判，组阁期限为 12 月 6 日。联合政府并未谈成，也还没有新的总理产生。

**[The Beach Boys co-founder Mike Love dies aged 85](https://www.bbc.co.uk/news/articles/cw0k6n23453jo)**（BBC，RSS 时间 Sun, 29 Nov 2026 10:50:34 GMT，合 2026-11-29 18:50:34 Asia/Shanghai）。公关声明确认，海滩男孩联合创始人、歌手迈克·洛夫（Mike Love）于星期六晚在家人陪伴下去世，享年 85 岁，未公布死因。报道写他 1961 年与表亲布莱恩·威尔逊等人组队，是乐队中始终在列的成员，并参与写作 California Girls、Good Vibrations、I Get Around 等歌曲的歌词。

台湾「九合一」选举结果、福克兰石油勘探诉讼、缅甸空袭和洛杉矶 5.0 级地震，昨报或既有条目已经写过，本期不重复展开。

## 4. Hacker News

首页由 Algolia front_page 接口于 2026-11-30 07:33:24 Asia/Shanghai（UTC+8）抓取，共 30 条。以下按点数与讨论热度选取 12 条打开原文；其余用短列表列出。时间已换算为 Asia/Shanghai（UTC+8）。

**[Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/)**（[HN](https://news.ycombinator.com/item?id=50690685)，578 点 / 282 评，2026-11-30 02:35:02 Asia/Shanghai）。本期两次打开原文均返回 403，无法据此转述正文论证。条目仍保留标题、原文链接与讨论页；不把未能读到的成本账写成已核对的事实。

**[Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)**（[HN](https://news.ycombinator.com/item?id=50686688)，572 点 / 291 评，2026-11-29 18:46:31 Asia/Shanghai）。这是 GitHub 仓库 google-antigravity/antigravity-cli 的 issue #1890。标题写，agy acp --agent <custom-agent> 在 1.5.17 相较 1.5.16，每个 token 消耗四倍 Gemini 配额。这是用户提交的缺陷报告，不是谷歌官方已经确认的产品说明。

**[Attention Kmart shoppers – music played over the store PA](https://www.attentionshoppers.net/)**（[HN](https://news.ycombinator.com/item?id=50684400)，490 点 / 149 评，2026-11-29 10:24:23 Asia/Shanghai）。站点汇集 1973–1992 年 Kmart 店内广播带。页面写，加州霍索恩的 Tape-Athon 公司按月出租磁带，全天在店内广播播放；1991 年 12 月起改由俄亥俄州的 Tower Sound & Communications 供带。曾在 Kmart 工作的 Mark Davis 把大部分磁带从废弃物中保存下来，并上传到 Internet Archive。这是一份音频档案说明，不是对当年播放合同的新审计。

**[Your family should have a shared two-factor authentication code](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/)**（[HN](https://news.ycombinator.com/item?id=50687538)，323 点 / 112 评，2026-11-29 21:02:00 Asia/Shanghai）。Terence Eden 从「假冒亲人要钱」的骗局和自己童年家庭口令谈起，建议家庭也准备一份共享的双因素验证码，用来确认紧急情况下对方的身份。这是作者的安全建议，不是对某一款验证产品的测评。

**[Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/)**（[HN](https://news.ycombinator.com/item?id=50689389)，277 点 / 73 评，2026-11-30 00:24:27 Asia/Shanghai）。TorrentFreak 报道，包括 Abdi Nazemian、Susan Orlean 在内的作者在修订后的集体诉讼中指控英伟达从 Anna's Archive、LibGen 等影子图书馆下载盗版书，再通过 BitTorrent 做种，并与包括 Adobe 在内的商业伙伴分享。报道写，英伟达今年曾请求加州联邦法院驳回与 BitTorrent 有关的指控，法官 Jon Tigar 未准。这些是原告在诉讼里的主张，以及尚未结束的程序进展，不是已经认定的侵权判决。

**[The Math Behind Counter-Strike Surfing](https://healeycodes.com/the-math-behind-counter-strike-surfing)**（[HN](https://news.ycombinator.com/item?id=50665337)，254 点 / 41 评，2026-11-27 18:47:20 Asia/Shanghai）。作者用速度向量和每 tick 位移，解释《反恐精英》「滑翔」地图里沿斜坡滑动、再 strafing 衔接的手感，并回溯到 1996 年《雷神之锤》的物理设定；文末展示自己的滑翔机器人。文中提到的纪录成绩是作者列出的例子，不是本期另行核验的排行榜。

**[If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/)**（[HN](https://news.ycombinator.com/item?id=50689816)，245 点 / 65 评，2026-11-30 01:02:54 Asia/Shanghai）。Benjamin Cane 在 2026 年 11 月 25 日的短文里把故障切换比作备份恢复：不经常用，真正需要时未必能用。他写，热备看起来健康检查都通过，并不等于真能接住流量；主主架构也不是银弹。建议把切换做成日常操作，让故障暴露架构问题。这是运维经验谈，不是对某一云厂商的事故报告。

**[FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have](https://arxiv.org/abs/2609.37693)**（[HN](https://news.ycombinator.com/item?id=50685643)，226 点 / 59 评，2026-11-29 14:58:25 Asia/Shanghai）。论文摘要把 Ozaki scheme II 一类用低精度 GEMM 模拟 FP64 矩阵乘的方法写成一个组合优化问题，并为当前 GPU 格式给出新的 FP6 / FP8 / FP4 方案。摘要称，在三款 Blackwell GPU 上，INT8、FP8 和 FP4 方案跑得比原生 FP64 快，在 B300 上最高可达 83 倍。这些速度数字是论文的说法，不是本期复现的基准测试。

**["This message has been on the screen for almost two hours now."](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/)**（[HN](https://news.ycombinator.com/item?id=50680841)，200 点 / 127 评，2026-11-29 02:57:47 Asia/Shanghai）。Marcin Wichary 的 Unsung 博客从 1970 年代 IBM 大型机醒目的红色电源按钮写起，标题本身是一句在屏幕上停留了近两小时的提示。这是一篇关于软件工艺与界面质量的随笔，本期不转述全文。

**[Borland's DOS compilers, rebuilt from their own binaries](https://github.com/abedegno/borland-reborn)**（[HN](https://news.ycombinator.com/item?id=50687448)，188 点 / 75 评，2026-11-29 20:51:39 Asia/Shanghai）。GitHub 仓库说明写，项目从二进制里恢复 Borland 的 DOS 编译器源码，并要求能够按字节重建原始二进制；首先处理的是 Borland C++ 2.0 的 BC。这是仓库自述，不是对重建完整性和授权状态的法律鉴定。

**[MIT cryptography workshop had a panel on "Understanding the Anthropic results"](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3)**（[HN](https://news.ycombinator.com/item?id=50692564)，180 点 / 91 评，2026-11-30 05:46:02 Asia/Shanghai）。链接指向 zkpstandard/latticefrontier 的一次提交。标题表明，MIT 的密码学工作坊安排了讨论 Anthropic 相关结果的专题。本期按标题和讨论页记录这一日程，不把提交或评论区里的技术判断写成已被密码学界接受的结论。

**[Four federal cases trace $974M in Nvidia chips and servers to China](https://ailately.com/articles/chip-smuggling-route-to-china)**（[HN](https://news.ycombinator.com/item?id=50690625)，171 点 / 76 评，2026-11-30 02:28:11 Asia/Shanghai）。文章标题把四起联邦案件与价值约 9.74 亿美元的英伟达芯片和服务器流向中国联系起来。这是该站的梳理，数字来自报道对案件的汇总，不是本期查阅全部起诉书后的独立加总，也不宜写成已经在海关层面结案的统计。

**其余首页条目：**

- [TrojanMaxxing: One-shotting VLM backdoors with weight-space programming](https://arxiv.org/abs/2611.27425)（[HN](https://news.ycombinator.com/item?id=50689903)，177 点 / 65 评）：论文摘要提出用权重空间编程、在无需训练的情况下向视觉语言模型植入后门，并给出内容审核与 OCR 上的攻击成功率；这些是论文主张。
- [Nearly 2B credentials exposed in a publicly accessible database](https://www.expressvpn.com/research/2billion-credentials-exposed)（[HN](https://news.ycombinator.com/item?id=50690043)，166 点 / 77 评）：ExpressVPN 研究页标题称近 20 亿条凭据出现在可公开访问的数据库中。
- [An exhaustive review of design tool hover areas](https://tldraw.dev/blog/a-review-of-design-tool-hover-areas)（[HN](https://news.ycombinator.com/item?id=50678242)，164 点 / 21 评）：设计工具悬停热区的细察。
- [Vernor Vinge: The curse of the mummy's tomb (1992)](https://akkartik.name/post/straumli)（[HN](https://news.ycombinator.com/item?id=50652028)，131 点 / 88 评）：重读文奇一篇 1992 年的文章。
- [Microplastics in household dust](https://idw-online.de/en/news881452)（[HN](https://news.ycombinator.com/item?id=50690267)，114 点 / 130 评）：奥尔登堡大学新闻稿，介绍一项以荷兰团队为主的家居灰尘微塑料研究。
- [How the US Economy Works – an interactive map](https://economy.fogpier.com/)（[HN](https://news.ycombinator.com/item?id=50691676)，104 点 / 37 评）：美国经济结构的交互地图。
- [Underrated reasons to be thankful VI](https://dynomight.net/thanks-6/)（[HN](https://news.ycombinator.com/item?id=50690404)，98 点 / 35 评）：一组「被低估的感谢理由」。
- [So you want to build a mainstream formally verifiable language](https://danilafe.com/blog/verifiable_language/)（[HN](https://news.ycombinator.com/item?id=50687017)，90 点 / 59 评）：讨论如何把形式化可验证语言做成主流语言。
- [Marmot, an Alternative Go Compiler](https://marmot.gaurav.zip/)（[HN](https://news.ycombinator.com/item?id=50666051)，82 点 / 22 评）：另一个 Go 编译器。
- [Salesforce: Turning a Freescale Dev Board into a Macintosh](https://bbenchoff.com/pages/Salesforce.html)（[HN](https://news.ycombinator.com/item?id=50689469)，64 点 / 25 评）：用开发板做麦金塔兼容实验。
- [ICE Is Spiking Its Use of Flock Cameras to Apprehend Immigrants](https://futurism.com/future-society/ice-immigration-enforcement-flock-alpr-surveillance-cops)（[HN](https://news.ycombinator.com/item?id=50692780)，62 点 / 15 评）：报道称 ICE 更频繁使用 Flock 车牌识别摄像头。
- [Study explains why radiation-triggered failures occur in electronics](https://news.ncsu.edu/2026/11/why-single-event-burnout-happens/)（[HN](https://news.ycombinator.com/item?id=50651729)，46 点 / 5 评）：单粒子烧毁机理的研究说明。
- [A portable SCTP userland stack](https://github.com/sctplab/usrsctp)（[HN](https://news.ycombinator.com/item?id=50689083)，33 点 / 25 评）：用户态 SCTP 协议栈。
- [Banned from Google?](https://bannedfromgoogle.com/)（[HN](https://news.ycombinator.com/item?id=50693315)，27 点 / 7 评）：讨论谷歌账号或服务封禁。
- [A Completely Useless Instruction?](https://www.os2museum.com/wp/a-completely-useless-instruction/)（[HN](https://news.ycombinator.com/item?id=50670180)，26 点 / 0 评）：一条「看起来没用」的指令考据。
- [The End of Robot Learning and the Last Research Agenda](https://vedder.io/misc/end_of_robot_learning.html)（[HN](https://news.ycombinator.com/item?id=50692592)，18 点 / 9 评）：关于机器人学习议程的评论。
- [Menutr: My favorite network condition diagnostic tool, now in your menu bar](https://davepedu.com/blog/2026/11/25/menutr/)（[HN](https://news.ycombinator.com/item?id=50667361)，6 点 / 0 评）：菜单栏网络诊断工具。
- [Get a Cable Modem Go to Jail (1999)](http://telecom.csail.mit.edu/judy-sammel.html)（[HN](https://news.ycombinator.com/item?id=50686078)，189 点 / 84 评）：1999 年旧文，本次 http 返回 500、https TLS 失败，只保留标题与链接，不转述正文。

## 5. X 热门与科技圈

全球、美国与中国趋势于 07:37 前后通过 X 公共连接器按 WOEID 抓取（全球 1、美国 23424977、中国 23424781）。星期一早晨的全球热榜几乎被西班牙大选占满：[España](https://x.com/search?q=Espa%C3%B1a)（约 61.2 万帖）、[Pedro Sánchez](https://x.com/search?q=Pedro%20S%C3%A1nchez)（约 29.2 万）、[PSOE](https://x.com/search?q=PSOE)（约 26.6 万）、[Spain](https://x.com/search?q=Spain)、[#Elecciones29N](https://x.com/search?q=%23Elecciones29N)、[PP y Vox](https://x.com/search?q=PP%20y%20Vox) 等。与之并列的是球赛和娱乐：[Arsenal](https://x.com/search?q=Arsenal)、[Corinthians](https://x.com/search?q=Corinthians)，以及美国热榜上的 [Mac Jones](https://x.com/search?q=Mac%20Jones)、[Ravens](https://x.com/search?q=Ravens)、[Giants](https://x.com/search?q=Giants) 等。中国 WOEID 返回的条目与全球热榜高度重叠，同样以西班牙选举和体育为主，未见可单独展开的中文科技话题。

科技圈里，讨论仍集中在 Claude 会不会在机器学习或与自家业务竞争的任务上「留一手」。昨报已经写过研究者的初步对照实验和 Tim Sweeney 的定性帖；今天 X 的新闻摘要还在汇集更多开发者日志，以及一项据称显示步数增加、质量下降的测试。这些汇总可能有误差，本期未打开所称论文或原始实验记录核对数字，只标明争论仍在继续，不当成已经证实的「蓄意破坏」。摘要里同时出现 Anthropic 用智能体把 Messages API 从 Python 迁到 Rust、开发者转向 Gemini 4 Neon、以及智能体在演示里好看、在生产里容易翻车等话题，同样是平台对帖文的归纳，不是官方技术公告。

## 6. 微博热搜

接口 https://weibo.com/ajax/side/hotSearch 于 2026-11-30 07:33:24 Asia/Shanghai（UTC+8）返回成功。置顶政务为 [#长征出发地的乡村振兴答卷#](https://s.weibo.com/weibo?q=%23%E9%95%BF%E5%BE%81%E5%87%BA%E5%8F%91%E5%9C%B0%E7%9A%84%E4%B9%A1%E6%9D%91%E6%8C%AF%E5%85%B4%E7%AD%94%E5%8D%B7%23)。广告位出现 [李雪琴夸大众行云智行真行](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E5%A4%B8%E5%A4%A7%E4%BC%97%E8%A1%8C%E4%BA%91%E6%99%BA%E8%A1%8C%E7%9C%9F%E8%A1%8C%23)（标注「焕新」），不作为新闻展开。[央行26年来首次大修存贷款利率](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A1%8C26%E5%B9%B4%E6%9D%A5%E9%A6%96%E6%AC%A1%E5%A4%A7%E4%BF%AE%E5%AD%98%E8%B4%B7%E6%AC%BE%E5%88%A9%E7%8E%87%23) 与 11 月 28 日早报已写过的央行《人民币存贷款利率管理规定》是同一件事，本期不重复展开。

今天最需要先核对官方通报的，是航天。中国载人航天工程网 **[神舟二十三号载人飞船返回舱成功着陆](https://www.cmse.gov.cn/xwzx/202611/t20261130_57959.html)** 与新华社稿 **[神舟二十三号载人飞船返回舱成功着陆 首次中外航天员联合飞行顺利完成](https://www.news.cn/tech/20261130/d7d9e108f45e40bd991966a44a2e361e/c.html)**（2026-11-30 06:37:17）写：北京时间 11 月 30 日 5 时 21 分，返回舱在东风着陆场着陆；4 时 30 分北京航天飞行控制中心发出返回指令。现场医监医保确认航天员张志远、黎家盈、穆罕默德·齐尚·阿里身体状态良好，任务取得圆满成功，首次中外航天员联合飞行顺利完成。通报还写，神舟二十三号于 2026 年 5 月 24 日从酒泉发射，张志远、黎家盈在轨驻留 189 天，期间进行了 1 次出舱活动；巴基斯坦籍载荷专家齐尚·阿里在轨驻留 5 天，参与中巴合作实验。热搜上的 [神23回地球](https://s.weibo.com/weibo?q=%23%E7%A5%9E23%E5%9B%9E%E5%9C%B0%E7%90%83%23)、[巴基斯坦航天员出舱了](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E8%88%AA%E5%A4%A9%E5%91%98%E5%87%BA%E8%88%B1%E4%BA%86%23)、[黎家盈出舱了](https://s.weibo.com/weibo?q=%23%E9%BB%8E%E5%AE%B6%E7%9B%88%E5%87%BA%E8%88%B1%E4%BA%86%23)、[首次中外航天员联合飞行完成](https://s.weibo.com/weibo?q=%23%E9%A6%96%E6%AC%A1%E4%B8%AD%E5%A4%96%E8%88%AA%E5%A4%A9%E5%91%98%E8%81%94%E5%90%88%E9%A3%9E%E8%A1%8C%E5%AE%8C%E6%88%90%23)、[张志远说太空出差很幸福很精彩](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%BF%97%E8%BF%9C%E8%AF%B4%E5%A4%AA%E7%A9%BA%E5%87%BA%E5%B7%AE%E5%BE%88%E5%B9%B8%E7%A6%8F%E5%BE%88%E7%B2%BE%E5%BD%A9%23)、[航天员带回麦穗甘薯薄荷叶](https://s.weibo.com/weibo?q=%23%E8%88%AA%E5%A4%A9%E5%91%98%E5%B8%A6%E5%9B%9E%E9%BA%A6%E7%A9%97%E7%94%98%E8%96%AF%E8%96%84%E8%8D%B7%E5%8F%B6%23) 都围绕同一事件；带回作物等细节仍以官方后续说明为准，不把热搜标题当成物资清单。

科技与社会话题方面：[专家称AI或冲击现有加密体系](https://s.weibo.com/weibo?q=%23%E4%B8%93%E5%AE%B6%E7%A7%B0AI%E6%88%96%E5%86%B2%E5%87%BB%E7%8E%B0%E6%9C%89%E5%8A%A0%E5%AF%86%E4%BD%93%E7%B3%BB%23) 只有判断性标题，本期未打开对应访谈或论文，不把「冲击」写成已经发生的技术结论。[体制内AI还能这么玩](https://s.weibo.com/weibo?q=%23%E4%BD%93%E5%88%B6%E5%86%85AI%E8%BF%98%E8%83%BD%E8%BF%99%E4%B9%88%E7%8E%A9%23) 属于方法分享类热搜，未核到可引用的官方或机构说明。[花2800万元建饮水工程却没水喝](https://s.weibo.com/weibo?q=%23%E8%8A%B12800%E4%B8%87%E5%85%83%E5%BB%BA%E9%A5%AE%E6%B0%B4%E5%B7%A5%E7%A8%8B%E5%8D%B4%E6%B2%A1%E6%B0%B4%E5%96%9D%23) 是一条社会监督类热搜，金额和项目地点应以当地通报或调查为准，热搜标题不足以写成已经查清的工程问责。[今年是暖冬前冬冷后冬暖](https://s.weibo.com/weibo?q=%23%E4%BB%8A%E5%B9%B4%E6%98%AF%E6%9A%96%E5%86%AC%E5%89%8D%E5%86%AC%E5%86%B7%E5%90%8E%E5%86%AC%E6%9A%96%23) 是季节判断类讨论，不替代中国气象局的北京市区预报。[李在明登山鞋底开裂脱落画面](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%9C%A8%E6%98%8E%E7%99%BB%E5%B1%B1%E9%9E%8B%E5%BA%95%E5%BC%80%E8%A3%82%E8%84%B1%E8%90%BD%E7%94%BB%E9%9D%A2%23) 和 [李重光逝世](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%87%8D%E5%85%89%E9%80%9D%E4%B8%96%23) 出现在热搜前排，前者是画面流传，后者本期未核到可确认身份的讣告，均只按热搜记录。

**娱乐与体育速览：** [中国男篮致歉](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AE%E8%87%B4%E6%AD%89%23)、[中国男篮客场不敌黎巴嫩](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AE%E5%AE%A2%E5%9C%BA%E4%B8%8D%E6%95%8C%E9%BB%8E%E5%B7%B4%E5%AB%A9%23)、[周琦错失绝平罚篮](https://s.weibo.com/weibo?q=%23%E5%91%A8%E7%90%A6%E9%94%99%E5%A4%B1%E7%BB%9D%E5%B9%B3%E7%BD%9A%E7%AF%AE%23)、[张镇麟错失绝杀空接](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%95%87%E9%BA%9F%E9%94%99%E5%A4%B1%E7%BB%9D%E6%9D%80%E7%A9%BA%E6%8E%A5%23)、[中国男篮跌至小组第五](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AE%E8%B7%8C%E8%87%B3%E5%B0%8F%E7%BB%84%E7%AC%AC%E4%BA%94%23)、[阿森纳两度落后扳平曼城](https://s.weibo.com/weibo?q=%23%E9%98%BF%E6%A3%AE%E7%BA%B3%E4%B8%A4%E5%BA%A6%E8%90%BD%E5%90%8E%E6%89%B3%E5%B9%B3%E6%9B%BC%E5%9F%8E%23)、[厉娜和何洁谁在说谎](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%92%8C%E4%BD%95%E6%B4%81%E8%B0%81%E5%9C%A8%E8%AF%B4%E8%B0%8E%23)、[段宜恩手写信宣布结婚](https://s.weibo.com/weibo?q=%23%E6%AE%B5%E5%AE%9C%E6%81%A9%E6%89%8B%E5%86%99%E4%BF%A1%E5%AE%A3%E5%B8%83%E7%BB%93%E5%A9%9A%23)、[成毅莲花楼两京十五日双破万](https://s.weibo.com/weibo?q=%23%E6%88%90%E6%AF%85%E8%8E%B2%E8%8A%B1%E6%A5%BC%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%8F%8C%E7%A0%B4%E4%B8%87%23)、[半个娱乐圈歌手在看蔡徐坤演唱会](https://s.weibo.com/weibo?q=%23%E5%8D%8A%E4%B8%AA%E5%A8%B1%E4%B9%90%E5%9C%88%E6%AD%8C%E6%89%8B%E5%9C%A8%E7%9C%8B%E8%94%A1%E5%BE%90%E5%9D%A4%E6%BC%94%E5%94%B1%E4%BC%9A%23)、[现在就出发](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23)。

## 7. 油管科技访谈

对照 docs/youtube-sources.md 的名单，于 07:33 前后抓取各频道 /videos 页，再打开候选节目页。近约 7–10 天、时长约 15 分钟以上、且尚未写入查重档案的访谈仍然不多：Lex Fridman、Dwarkesh Patel、a16z、No Priors、The Pragmatic Engineer 近期更新都已在既有早报写过；Acquired 近一个月没有新的长访谈；All-In 三天前那期扑克直播不是科技对谈，继续不写。Y Combinator 的《We Built An AI Coworker At YC That You Can Use For Free》昨报已核过片长不足约 15 分钟，本期不再展开。名单内本期新写下面两条。

**[Coding is solved: Now what do we do? | Simon Willison](https://www.youtube.com/watch?v=izuAcwXLDso)**，频道 [Lenny's Podcast](https://www.youtube.com/@lennyspodcast)，时长 73 分 54 秒，发布 2026-11-29T05:30:28-08:00，合 2026-11-29 21:30:28 Asia/Shanghai（UTC+8）。官方简介写，这是 Simon Willison 第二次作客；他做了 27 年职业软件工程师，并说过去一年里这份工作的变化超过此前整个职业生涯。简介列出的讨论点包括：对 2027 年的预测以及去年预测的应验情况；他所谓的 AI 热衷状态；工程师和数学家遇到的「Deep blue」式焦虑；AI 如何打开游戏开发，以及一行提示词的「vibe coding」；他现在认为提示词注入「或许已经被解决」，而他一度觉得这不可能；以及为什么工程师现在需要一位做市场的联合创始人。这些都是节目简介中的议题，不是对他在节目里逐句发言的转述。

**[⚡️Qwenputer: A Computer Inside an LLM — Yohei Nakajima, Untapped Capital](https://www.youtube.com/watch?v=FE8To1gW1Jw)**，频道 [Latent Space](https://www.youtube.com/@LatentSpacePod)，时长 26 分 32 秒，发布 2026-11-29T12:20:59-08:00，合 2026-11-30 04:20:59 Asia/Shanghai（UTC+8）。官方简介写，Divyansh Agrawal 把 RISC-V CPU 编译进了 Qwen，Vixhal Baraiya 在权重里做了文件系统，BabyAGI 作者 Yohei Nakajima 又尝试把智能体循环放进去。节目演示「BabyAGI Inside」：模型写出任务列表，一步步计算 (2 + 3) × 4，编译进模型的控制器推进列表并在固定步数后停止。简介还写，Nakajima 展示了 Untapped Capital 如何把多年会议记录做成可在不同编程智能体之间复用的 playbook。节目录于 2026 年 11 月 5 日，简介提醒其中的市场讨论以当天所知为准。简介末尾提到，在他后来的 4B 扫描里，32 次编译运行全部通过系统检查、28 次解出任务；同样 token 预算下，普通 Qwen 解出 29 次，耗时约为四分之一——这些是节目或出品方的说法，不是本期复现的实验结果。

## 8. 本月阅读与今日书摘

今天是星期一。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但仓库里的分期文稿尚未写入《人件》各工作日的书摘，故本期不编造章节摘要，只保留书单与进度指引。具体安排见仓库 [docs/reading-plan-2026-11.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md) 与站点 [本月阅读](/reading/)。

## 9. 今日总结

星期一早上，金融市场还停在上一个交易日：中间价和 A 股仍是周五那组官方数字，黄金则较上一期早报明显抬升。真正把这个夜晚和清晨拧在一起的，是两件已经落地的事。一件在马德里：桑切斯承认失败，人民党与 Vox 按接近完成的计票看已越过多数线，但联合政府还没有组成。另一件在东风着陆场：神舟二十三号于 5 时 21 分返回，官方确认三名航天员身体状态良好，也把「首次中外航天员联合飞行」写进了通报。瑞士选民同时放宽了武器出口，胡塞与沙特继续互相指责新的打击，杜特尔特的海牙审判则刚要开庭——这些都还在过程里，不宜写成结局。Hacker News 今天更像一条「配额、版权和故障演练」的线索：有人报告编程助手突然吃掉四倍额度，有人把英伟达和盗版书的指控推到 BitTorrent 做种，也有人提醒故障切换要经常真的切一次。X 几乎被西班牙选举占满。北京市区今早已经在 0℃ 以下，白天转晴，最高仍有 15℃。海淀栏这个周一早晨还是空的，昌平则是区两会筹备、营商环境和村里抢修路灯这些更贴近手头的事情。阅读上，《人月神话》已经读完，下一本《人件》还在等分期书摘写进计划，今天先不硬造章节。若只从今天新写的访谈里留一句，Willison 那期简介里更值得记住的，也许不是「编码已经被解决」，而是他居然开始认为，自己从前觉得不可能解决的提示词注入，现在「或许已经」没那么无解。
