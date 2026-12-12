---
layout: post
title: "早报 · 2026-12-13"
date: 2026-12-13 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-13 07:31:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/13/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 13 日（星期日）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:27–07:28 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表与原文页约在 07:27–07:29；油管频道页、直播页与播客播放列表约在 07:30，节目页随后再取发布时间、时长和官方简介；X 热榜与平台新闻摘要约在 07:30。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这三家本期不列入。《纽约时报》World 正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。BBC 中文 RSS 条目链接为繁体路径，本期改用对应的繁体正文页。今天是星期日，A 股休市：上证指数与深证成指采用 12 月 11 日（星期五）收盘价；人民币中间价采用 12 月 11 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期日，A 股休市，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,731.42 美元/盎司 | 较上一期早报（2026-12-12 07:28:55 Asia/Shanghai (UTC+8)）0.00（0.00%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3731.419922，报价单位为美元/盎司，与上一期早报入库的同源读数 3,731.42 相同；接口 updatedAt 为 2026-12-12T23:27:27Z（合 2026-12-13 07:27:27 Asia/Shanghai）。周末现货市场休市，接口读数与上一期一致。 | 采集 2026-12-13 07:27 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7088 | 较上一发布日（2026-12-10）的 6.7053 上调 0.0035 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条仍为 12 月 11 日（星期五）已公布的中间价，与上一期早报相同；同批返回的上一发布日为 12 月 10 日的 6.7053。接口时间戳 tstext 为 2026-12-13 07:27:37。 | 采集 2026-12-13 07:27:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.692041 | 较上一期早报（2026-12-11 08:02:31 Asia/Shanghai (UTC+8)）+0.003805（+0.057%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Sat, 12 Dec 2026 00:02:32 +0000（合 2026-12-12 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Sun, 13 Dec 2026 00:35:42 +0000（合 2026-12-13 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 12 月 12 日这次日更。上一期早报入库的市场化参考汇率为 6.688236，其接口更新时间为 2026-12-11 08:02:31 Asia/Shanghai。 | 采集 2026-12-13 07:27 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,629.10 | 较昨收 3,652.71 −23.61（−0.65%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 11 日（星期五）收盘价，开盘 3,616.70，最高 3,634.02，最低 3,604.43，行情时间戳 20261211161427。今天是星期日，A 股休市，本期采用该日收盘价，与上一期早报相同。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,629.0979、−23.6099、−0.65%，价格一致。东方财富本期返回 502，未能交叉核对。 | 采集 2026-12-13 07:27 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,684.36 | 较昨收 10,795.10 −110.74（−1.03%） | 同一组腾讯财经接口，12 月 11 日收盘价，开盘 10,571.95，最高 10,741.99，最低 10,530.46，行情时间戳 20261211161412。新浪财经交叉核对为 10,684.36、−110.742、−1.03%，一致。东方财富同期不可用。 | 采集时间同上 |

周末行情基本停在上一期的位置：黄金读数与上一期早报完全相同；官方中间价仍是 12 月 11 日那一笔，较上一发布日上调 0.0035；市场化参考汇率完成了一次日更，较上一期早报高 0.003805，人民币对美元的市场化参考价略弱。A 股仍是 12 月 11 日的收盘：上证下跌约 0.65%，深成指下跌约 1.03%。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期返回成功。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/13 07:15）：气温 −1.8℃，体感 −4.5℃，东北风、风力「微风」、风速 1.0 米/秒，湿度 68%，气压 1031.0 百帕，降水量 0.0。采集时间为 2026-12-13 07:27 Asia/Shanghai（UTC+8）。预警列表为空。

**今日（12 月 13 日，星期日）预报：** 白天多云，最高 1℃，北风微风；夜间晴，最低 −8℃，北风微风。

**未来 2–3 天展望：**

- 12 月 14 日：白天晴，最高 −1℃，北风微风；夜间晴，最低 −10℃，北风微风。
- 12 月 15 日：白天多云，最高 0℃，北风微风；夜间阴，最低 −6℃，西风微风。
- 12 月 16 日：白天多云，最高 0℃，西南风微风；夜间晴，最低 −7℃，西北风微风。

公开页与接口均标明站点为「北京」。早晨实况比昨日同一时段的 −2.9℃ 略暖，今日白天最高气温预报为 1℃。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。周末两区官网更新很少：海淀区的海淀动态、政务动态列表最新仍停在 12 月 11 日的两条区领导调研稿，部门动态、街镇动态停在 12 月 9 日，媒体报道栏最新是 12 月 9 日，均已写过；昌平区本期找到一条此前未写的党代会闭幕稿，另补几条 12 月 10 日发布、前几期未选用的街镇稿。

#### 海淀区

本期海淀区各列表页没有新发布的本地稿件，已发布的近期稿件均在查重档案中，故本期海淀栏不新增条目。

#### 昌平区

**续报：昌平区第七次党代会闭幕。** [中国共产党北京市昌平区第七次代表大会胜利闭幕](https://www.bjchp.gov.cn/cpqzf/ywdt26/ywdt/2026121114305152976/index.html)（北京昌平 APP，页面日期 2026-12-12）稿件写，12 月 11 日上午，中国共产党北京市昌平区第七次代表大会在完成各项议程后闭幕，甘靖中主持大会并讲话。大会选举产生中共北京市昌平区第七届委员会委员 41 名、候补委员 8 名，以及第七届纪律检查委员会委员 29 名，并通过关于六届区委报告和六届区纪委工作报告的两项决议。讲话提出建设国际科创中心承载区、改革开放试验区、城乡治理先行区、生态宜居示范区。前几期写过这次党代会的预备会议和分团讨论，本条是大会闭幕与选举结果。

**[流村镇溜石港村将举办“云上梯田·揽星宇”观星主题活动](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016215481895/index.html)**（北京昌平 APP，2026-12-10）溜石港村将在村委会北面健身园设置球幕影院，放映《筑梦天宫》《从地球到宇宙》等科普影片。影院于 12 月 13 日至 17 日面向公众开放，每场限 20 人、播放 2 部影片；村里还安排了流星雨星空转播，直播时间为 12 月 13 日、14 日、15 日晚间。稿件称活动意在推动乡村文旅与科普体验结合。

**[延寿镇开展“无痕山野”文明徒步主题活动](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016381425357/index.html)**（北京昌平 APP，2026-12-10）延寿镇城乡建设服务中心（林业站）以 FUGA 训练赛·延寿冬季赛为契机，开展「无痕山野·守护延寿绿水青山」文明徒步公益活动。参赛选手和徒步爱好者在奔跑、徒步途中拾起步道沿线的纸屑、包装袋和塑料瓶；镇里表示将常态化开展无痕山野、净山护林、森林防火等宣传与实践活动。

**[流村镇开展“反诈+禁毒”宣讲进校园活动](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016211547650/index.html)**（北京昌平 APP，2026-12-10）流村镇平安建设办公室联合北流村派出所走进流村中学，开展反诈与禁毒宣传。民警讲解了冒充熟人、冒充公检法、游戏账号交易、低价充值等诈骗套路，并以案释法介绍出租、出借电话卡、银行卡及社交账号涉及的「帮信罪」后果；工作人员还介绍了伪装成奶茶、巧克力、电子烟等样式的新型毒品。

**[健康讲座暖心开讲 长陵园村守护村民冬日安康](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121016393435771/index.html)**（北京昌平 APP，2026-12-10）长陵园村邀请十三陵镇社区卫生服务中心医护人员和村医开展健康讲座，结合冬季特点讲解肠道健康防护，倡导科学饮食、适度运动，并分享常见疼痛的预防与居家缓解方法；讲座结束后医护人员现场为村民测量血压、血糖。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。《纽约时报》只根据 World RSS 的标题与摘要改写。昨日已写过的乌俄节日停火、基辅汽车炸弹、护照资料外泄、气旋袭击马尔代夫、印度与孟加拉国水条约等，不再重写。BBC 中文 RSS 本期最新条目仍是 12 月 11 日的稿件，其中 Muse 登陆台湾、香港一篇此前未写。

**[Blast at Serbia explosives factory kills 11 and injures more than 1,700](https://www.bbc.co.uk/news/articles/c6vg2xje8mz2o)**（BBC，发布 2026-12-13 02:15 Asia/Shanghai，修订 2026-12-13 05:08 Asia/Shanghai）BBC 报道，贝尔格莱德附近 Barič 镇的 Prva Iskra 炸药厂在当地时间星期六 03:14（合 2026-12-12 10:14 Asia/Shanghai）发生大爆炸，当地官员称至少 11 人死亡、1,772 人受伤。塞尔维亚地震部门记录到 15 分钟内发生 10 多次爆炸，引发相当于 2.8 级地震的震动；当地宣布紧急状态并大规模疏散，担心再次爆炸。代理国防部长加希奇称事发时厂内员工不多，尚未排除蓄意破坏的可能。塞尔维亚从 12 月 13 日起举行为期三天的全国哀悼。《纽约时报》RSS 摘要称，目前尚不清楚多次大爆炸的原因，但官员表示不能排除蓄意破坏：[Blasts at Serbian Explosives Factory Kill at Least 11 and Injure Hundreds](https://www.nytimes.com/2026/12/12/world/europe/serbia-explosives-factory-disaster.html)。BBC 另有幸存者讲述：[Serbia explosion survivors describe waking to screams and blasts rocking homes](https://www.bbc.co.uk/news/articles/crjeqjz25z27o)。

**[Belgium's prime minister resigns after failed budget negotiations](https://www.bbc.co.uk/news/articles/c9772g3v4ng6o)**（BBC，发布 2026-12-12 23:57 Asia/Shanghai，修订 2026-12-13 03:03 Asia/Shanghai）比利时首相德韦弗在政府多次未能就预算达成一致后辞职。王宫星期六表示，国王菲利普已接受辞呈，并要求政府继续处理日常事务，德韦弗将以看守首相身份留任。他领导的五党联合政府数月来陷入僵局，原因是其中一个党派拒绝支持另外四方商定的预算方案；国王 11 月曾拒绝他此前的辞呈。BBC 写，政府倒台后可能重新组阁，也可能很快举行议会选举。几周前，比利时曾爆发反对紧缩计划的罢工，航班取消、公共交通受阻；德韦弗在辞职声明中仍坚持拟议的削减，称公共债务「has become untenable」。《纽约时报》RSS 称国王于星期六下午接受辞呈：[Belgian Prime Minister Resigns as Budget Woes Topple Government](https://www.nytimes.com/2026/12/12/world/europe/belgium-prime-minister-bart-de-dewever-resigns.html)。

**[One person killed in 'targeted attack on Muslim community' at Milwaukee mosque](https://www.bbc.co.uk/news/articles/cq4gnd3v81dro)**（BBC，发布 2026-12-12 07:51 Asia/Shanghai，修订 2026-12-12 22:21 Asia/Shanghai）一名身穿带纳粹标志防弹衣的 19 岁枪手在美国威斯康星州密尔沃基的一座伊斯兰中心开枪，造成一人死亡、一人受伤，随后被一名持枪者击毙。警方称，枪手星期五下午从车里出来后开始射击，当时礼拜者正在 Islamic Dawah Center 参加礼拜。密尔沃基警察局长称之为针对穆斯林社区的「targeted attack」，并称这名持枪者的行动阻止了更多伤亡。据 BBC 的美国合作方 CBS 援引执法官员，枪手在 Telegram 上分享了袭击的直播链接，其文字涉及新纳粹意识形态并显示针对穆斯林的敌意。

**[Senate passes funding bill to avert US government shutdown](https://www.bbc.co.uk/news/articles/cwj0538ngd21o)**（BBC，发布 2026-12-12 03:48 Asia/Shanghai，修订 2026-12-13 02:35 Asia/Shanghai）美国参议院在截止时间前数小时以 82 票对 14 票通过众议院已通过的拨款方案，避免了节日前的政府停摆。方案为大多数联邦机构提供资金至 3 月 19 日，退伍军人事务、军事建设和立法机构的资金则到 9 月 30 日财年末。法案没有加入对伊朗战争的限制，参议院民主党人此前曾试图禁止五角大楼资金用于对伊朗的军事打击。特朗普星期六表示政府将继续获得拨款，「there'll be no shutdown」。

**[Ryanair and Jet2 hit by data breach on 575,000 passengers](https://www.bbc.co.uk/news/articles/cwgkl47djn35o)**（BBC，发布 2026-12-12 05:22 Asia/Shanghai，修订 2026-12-12 19:14 Asia/Shanghai）瑞安航空星期五称，第三方支付服务商 Apexx 的数据泄露影响了约 50 万名乘客的个人信息，但支付信息未被访问；维珍航空约 100 名客户受影响。Jet2 称 7.5 万名客户的「limited personal data」受影响，其中 23 名客户的支付信息被访问，这些客户均已接到通知。Apexx 向 BBC 确认发生了「security incident」，并称事件已被迅速控制。同一时期，Gumtree 和 Premier Inn 也报告了安全事件，Premier Inn 称与 Apexx 事件无关。

**续报：以色列新政府与加沙。** [Gaza doctors save baby delivered from mother killed in Israeli air strike](https://www.bbc.co.uk/news/articles/c6y4jkvm2lkvo)（BBC，发布 2026-12-12 19:25 Asia/Shanghai，修订 2026-12-12 20:44 Asia/Shanghai）加沙医生称，37 岁的 Rawya Abu Musa 和丈夫在以色列空袭中遇难后，医护人员实施紧急手术，从其体内娩出一名男婴；院方称婴儿也在空袭中受伤，情况危急。BBC 写，在艾森科特就任以色列总理后的头两个完整日子里，以色列对加沙各地发动一系列空袭，救援人员称至少 15 人死亡；以色列军方告诉法新社，其目标是「military operatives」。报道称，这些袭击打破了部分巴勒斯坦人对新政府可能改变加沙政策的谨慎乐观。前几期写的是艾森科特就任和就任后的首次空袭，本条是其后的新一轮袭击。

**[Ex-Catalan president renews independence call after returning to Spain from exile](https://www.bbc.co.uk/news/articles/cjr4g9q5k1eko)**（BBC，发布 2026-12-12 21:56 Asia/Shanghai）加泰罗尼亚前分离主义领导人普伊格德蒙特在自我流亡九年后回到西班牙，并再次呼吁独立。西班牙最高法院 10 月裁定他可以回国而不必担心被捕，维持了撤销与 2017 年独立公投相关逮捕令的决定。他星期六从布鲁塞尔乘包机抵达巴塞罗那，随后在加泰罗尼亚议会发表讲话。

**[How Canada's Carney and India's Modi are mending ruptured ties](https://www.bbc.co.uk/news/articles/cxq6e15l223vo)**（BBC，发布 2026-12-12 00:56 Asia/Shanghai，修订 2026-12-12 07:37 Asia/Shanghai）BBC 写，两年多来，加拿大与印度因 2023 年一名锡克教分离主义领袖在加拿大遇害、加方指称与印度政府特工有关而关系紧张，印度否认指控，两国互相驱逐外交官并暂停贸易谈判。莫迪星期五开始 2015 年以来首次对加拿大的正式访问；两国领导人都在通过签署贸易协议来减轻美国关税政策的影响。《纽约时报》RSS 在 12 月 13 日 07:22 Asia/Shanghai 发布 [Canada and India Reach Sweeping Trade Deal](https://www.nytimes.com/2026/12/12/world/canada/canada-india-trade-deal.html)，摘要称加拿大总理卡尼表示这项「historic」贸易协议将降低或取消两国间 95% 贸易的关税；正文页本期返回 403，只按摘要记录。

《纽约时报》RSS 另有两条，正文页本期返回 403，只按摘要记录：[Strike on Yemen Prison Kills More Than 50, Houthi Health Ministry Says](https://www.nytimes.com/2026/12/12/world/middleeast/yemen-prison-strike-fatalities.html)，摘要称胡塞武装将这次袭击归咎于沙特阿拉伯，事发前几天胡塞武装曾袭击沙特首都的一座大型摩天楼；[How Kaliningrad, a Russian Exclave on the Baltic Sea, Became a Flashpoint With Europe](https://www.nytimes.com/2026/12/12/world/europe/russia-kaliningrad-putin.html)，摘要称克里姆林宫在指责欧洲企图吞并或切断加里宁格勒后宣布在当地加强军力，西方官员坚称并无此类计划。

**[Muse登陸台灣香港：AI代理能做什麼？風險怎麼防？](https://www.bbc.com/zhongwen/articles/cq702yd3896yo/trad)**（BBC 中文，发布 2026-12-11 18:07 Asia/Shanghai）BBC 中文报道，Meta 近日在香港、台湾推出名为「Muse」的 AI 代理，迅速登上两地苹果 App Store 免费应用榜首位。与只做问答的聊天机器人不同，AI 代理可以按用户设定的目标代为处理比价、订票、邮件等事务。Muse 今年 9 月先在美国推出，12 月 7 日在欧盟 27 国开放，12 月 10 日在台湾和香港开放，中国大陆和澳门尚未开放。报道援引专家提醒，免费应用背后有代价，大量个人数据可能被利用，并讨论哪些关键步骤应由人来把关。

## 4. Hacker News 近期文章

抓取 Algolia 接口 https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30 ，采集约在 2026-12-13 07:27 Asia/Shanghai（UTC+8）。首页 29 条中，Acorn Computers co-founder Chris Curry dies aged 80 对应的事件昨日已在 X 部分写过，本期只在短列表中注明，不重复展开。链接检查中，《华尔街日报》原文返回 401，不是 404，仍予列出；其余原文均返回 200。以下先写最热或讨论较多、并已打开原文的条目；其余首页条目用短列表列出。

**[Stop the STOP CSAM Act](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/)**（[HN](https://news.ycombinator.com/item?id=50854703)，861 分，269 评，2026-12-11 23:49 Asia/Shanghai）约翰斯·霍普金斯大学密码学教授 Matthew Green 12 月 11 日发文称，STOP CSAM 法案被并入 2027 财年国防授权法案（NDAA）。他认为，法案通过取消对服务商的责任保护，让第三方可以用诉讼迫使其扫描用户内容，包括端到端加密数据和个人备份，实际上把自愿扫描变成强制扫描；一旦匹配，服务商须人工检查并向美国国家失踪与受剥削儿童中心（NCMEC）报告。文章把这与 2021 年苹果拟扫描 iCloud 照片、后因公众反对放弃的计划相比，并称法案目前因同期审议的 FISA 第 702 条续期而在众议院暂时搁置。HN 评论有分歧：有人指出法案的支持者包括反性侵组织，认为文章从「服务商须及时下架」跳到「必须扫描云端」跨度过大；也有人认为这是以保护儿童为名扩大监控。

**[How Diplomats See the World](https://asteriskmag.com/issues/15/how-diplomats-see-the-world)**（[HN](https://news.ycombinator.com/item?id=50861500)，612 分，159 评，2026-12-12 09:09 Asia/Shanghai）Asterisk 杂志刊登的一篇文章，副题为「Inside the boring-by-design U.S. fact-checking machine.」。作者曾任美国外交官，认为国家安全体系在最好的状态下是一台分布式的事实核查机器：外交官追求小幅、审慎、准确的更新，建立一个正确但「乏味」的世界模型；相比之下，新闻业偏向戏剧性和负面消息，倡导组织则以求变为主。作者以驻埃及任经济官员时的经历为例，说明在官方贫困统计发布间隔长的情况下，如何用电水壶、足球等商品的进口量作为替代指标，并通过广泛建立联系人网络核实信息。文章也承认这一体系并不总是有效，提到 2003 年伊拉克问题和 1979 年伊朗革命前的判断失误。HN 评论中有人联想到情报分析机构的类似角色，也有人讨论特朗普任内对国务院的削减。

**[The abc conjecture [pdf]](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)**（[HN](https://news.ycombinator.com/item?id=50867875)，434 分，429 评，2026-12-13 02:11 Asia/Shanghai）OpenAI 在 GitHub 仓库 openai/math 发布的预印本，署名 OpenAI，日期 2026 年 12 月 11 日。摘要称，对满足 a + b = c 的互素正整数 a、b、c，论文给出了每个实数 ε > 0 下 c / rad(abc)^(1+ε) 的显式上界，并在每个固定的数域上证明 abc 猜想。仓库说明写，这些稿件由一个未具名的 OpenAI 内部模型生成，结果处于不同的验证阶段，并非都有 Lean 形式化；OpenAI 称部分未形式化的结果可能存在问题，并把这些稿件定位为「raw research data」，在署名、优先权等问题上完全交给数学界判断。同一首页还有 [OpenAI claims a proof of Schanuel's conjecture [pdf]](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf)（[HN](https://news.ycombinator.com/item?id=50869920)，99 分，52 评）和 [Algebraic Independence of Odd Zeta Values [pdf]](https://github.com/openai/math/blob/main/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/paper.pdf)（[HN](https://news.ycombinator.com/item?id=50870425)，5 分，1 评），后者摘要称证明 π、ζ(3)、ζ(5) 等在有理数上代数无关。HN 讨论集中在优先权：有评论提到 Anthropic 的 Levent Alpöge 此前预告过 abc 猜想的证明但未发布，质疑 OpenAI 抢先发布；也有人认为，比起谁先发布，更重要的是让人类能够理解这些证明。这些说法是评论者的观点，本期未见 Anthropic 方面的说明。

**[MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more](https://www.openwall.com/lists/oss-security/2026/12/12/5)**（[HN](https://news.ycombinator.com/item?id=50867581)，243 分，61 评，2026-12-13 01:42 Asia/Shanghai）研究者 Mohammed al-Ramadany 在 oss-security 邮件列表发布，称联发科专有的 Wi-Fi 接入点驱动 mt_wifi 存在多项安全问题，包括 WPA2/WPA3 认证绕过、会话密钥可被被动恢复、认证前即可触发的拒绝服务等。他说明 mt_wifi 不是开源软件，但随 GL.iNet、华硕、小米、TP-Link、Cudy 等品牌许多路由器的原厂固件一同发布；测试在他自己的 GL.iNet GL-MT6000 上隔空进行，且未事先协调披露。他称，在所检查的固件镜像中，没有一个修复了其中编号为 1、2、4、7、8 的问题，并建议许多用户改用 OpenWrt 与开源的 mt76 驱动。这里只概括披露内容，不转述复现细节。

**[I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/)**（[HN](https://news.ycombinator.com/item?id=50870018)，157 分，64 评，2026-12-13 05:44 Asia/Shanghai）作者称，用自己的科研错误发现工具检查阿尔茨海默病研究，在被引最多的 200 个研究团队中，有 17 个存在较明显的图像重复使用，花费不到 100 美元的模型调用费用和几天的单张桌面 GPU 时间。文章逐一列出相关论文和图版，并排展示，但明确表示不对发生原因、责任人或作者是否有意欺骗下结论，因为重复图像可能来自制图失误、文件标注错误等。文章回顾了该领域过去二十年多起撤稿和调查，并估计多数科研错误仍未被发现；这些比例是作者的估算。

**[Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)**（[HN](https://news.ycombinator.com/item?id=50867211)，127 分，117 评，2026-12-13 01:04 Asia/Shanghai）Home Assistant 发布 2026.12.2 紧急更新。官方称，安全研究机构 Trail of Bits 12 月 10 日公开披露了 Home Assistant 用于处理 JSON 的 Python 库 orjson 中的严重漏洞，可能在序列化不可信数据时导致任意代码执行，或在解析时让攻击者改变程序读到的内容；官方表示目前没有证据表明漏洞已被利用。更新把 orjson 替换为 Trail of Bits 修复后的分支 meteorjson；Nabu Casa 暂停了 2026.12.1 及更早版本通过 Home Assistant Link 的远程访问，升级后恢复。HN 评论更多转向 Home Assistant 升级时的破坏性变更和稳定性。

**[QEMU is wasting your time](https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time)**（[HN](https://news.ycombinator.com/item?id=50867684)，117 分，49 评，2026-12-13 01:52 Asia/Shanghai）作者讨论 NixOS 测试在 QEMU 中运行时大量时间花在等待服务启动、定时器触发和缓存过期上，并称 nixos/tests 下 1,662 个文件中有 1,424 个存在等待。文章介绍确定性虚拟机 Rewind：它自己控制时钟，客户机空闲时可以直接跳到下一个定时器，客户机仍经历完整的虚拟时间，但不必按真实时间等待；作者举例，一个在 QEMU 中需要约 90 秒等待的测试，在 Rewind 中约 2 秒完成。运行具有确定性，偶发失败的测试每次都会以同样方式失败，便于重放调试。HN 评论多在讨论是否值得为此引入 Nix 生态。

**[Show HN: Building a peer to peer "internet"](https://github.com/plainprince/pwb)**（[HN](https://news.ycombinator.com/item?id=50864434)，199 分，118 评，2026-12-12 18:35 Asia/Shanghai）PlainWeb 项目自称是一个点对点「互联网」，带原生的去中心化搜索和可选的身份标识，没有中央服务器，索引、排序、验证和域名分配都由网络自身分片完成，用 Rust 编写。项目说明称，新用户通过一个已签名的加入描述符接入，该描述符目前列出 1 个种子节点，增加种子节点需要维护者持有的发布密钥签名。HN 评论中有人追问它与 DN42、I2P、Freenet 等已有项目的区别，也有人认为去中心化网络的关键在于普通用户能否方便地使用。

**[Where we live, and where we don't](https://wherewelive.bogachev.fr/)**（[HN](https://news.ycombinator.com/item?id=50866224)，146 分，57 评，2026-12-12 23:10 Asia/Shanghai）一个交互式地球仪可视化。网站称，约 1 公里见方的格子若每平方公里至少有 1 人居住，即算作有人居住；这些格子约占全部陆地的 16%，容纳了地图上 81.8 亿人中除 180 万以外的全部人口。网站把其余陆地几乎无人居住的原因分为六类：过于干燥、过于寒冷、多为水域和湿地、过于陡峭或高海拔，以及森林、农田与牧场。网站说明该比例把南极洲计入陆地，不含南极洲时为 17.4%。

其余首页条目：

- [TableTop-Beamer: Atmospheric projection mapping for tabletop board games](https://github.com/McFredward/TableTop-Beamer)（[HN](https://news.ycombinator.com/item?id=50867196)，234 分，51 评）：用吊装在天花板的短焦投影仪把动画投射到桌游棋盘上，可通过手机按房间触发；在 Nemesis 系列中还可用摄像头识别棋盘状态。
- [Ask HN: What are your favorite niche books?](https://news.ycombinator.com/item?id=50865757)（179 分，232 评）：征集各领域被忽视但有趣的小众书目。
- [Acorn Computers co-founder Chris Curry dies aged 80](https://www.bbc.co.uk/news/articles/cw62p1pevy79o)（[HN](https://news.ycombinator.com/item?id=50861722)，110 分，27 评）：BBC 报道 Acorn 联合创始人 Chris Curry 去世，终年 80 岁；昨日早报已在 X 部分写过此事。
- [OpenAI claims a proof of Schanuel's conjecture [pdf]](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf)（[HN](https://news.ycombinator.com/item?id=50869920)，99 分，52 评）：与上文 abc 猜想同属 openai/math 仓库；摘要称证明了 Schanuel 猜想，并推出 e、π、log π、e^π、π^e 联合代数无关。
- [Ptolemy – A 3D-accelerated Mac OS 9 and X emulator for Apple Silicon](https://github.com/dadanobel/ptolemy)（[HN](https://news.ycombinator.com/item?id=50866006)，88 分，27 评）：在 Apple 芯片 Mac 上运行未经修改的 Mac OS 9.2.2 和 PowerPC 版 Mac OS X，图形由 Mac 的 GPU 通过 Metal 加速。
- [Show HN: No Slop UI](https://no-slop-ui.dev/)（[HN](https://news.ycombinator.com/item?id=50865101)，76 分，56 评）：面向 Claude Code、Codex 等编码智能体的免费前端设计技能，并提供盲测对比。
- [Show HN: Turning an old iPad into an always-on wall dashboard](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html)（[HN](https://news.ycombinator.com/item?id=50863119)，59 分，31 评）：把停留在旧版 iOS 的旧 iPad 改造成常亮墙面信息板。
- [The First Tandy Business Computer](https://tandy10.com/)（[HN](https://news.ycombinator.com/item?id=50838492)，51 分，13 评）：介绍 Tandy 首款商用电脑的历史，以及已知唯一完整存世机器的故事。
- [A Brain Tumor Patient's Journey](https://www.denizcemonduygu.com/2026/12/a-brain-tumor-patients-journey/)（[HN](https://news.ycombinator.com/item?id=50842627)，51 分，5 评）：作者记录自己十年来为脑瘤诊疗制作并更新病例可视化的经历。
- [OpenAI reportedly sees major revenue slowdown](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98)（[HN](https://news.ycombinator.com/item?id=50869544)，50 分，20 评）：《华尔街日报》原文返回 401。据 [Bloomberg 转述](https://www.bloomberg.com/news/articles/2026-12-11/openai-misses-product-revenue-goal-by-42-wsj-says)，该报称 OpenAI 企业产品的季度销售目标落后 42%；12 月 7 日早报已列出该报关于 OpenAI 落后内部营收目标的报道，本条是同一话题的后续报道。
- [Zinc: An OCaml Bytecode CPU on FPGA](https://www.tunbury.org/2026/12/02/zinc-fpga/)（[HN](https://news.ycombinator.com/item?id=50869674)，49 分，0 评）：作者在 FPGA 上实现以 OCaml 字节码为指令集的 CPU，称未经修改的 OCaml 5.5.2 顶层环境可在其上运行。
- [Cat Petting Simulator](https://pet-the-cat.pages.dev/)（[HN](https://news.ycombinator.com/item?id=50869171)，43 分，27 评）：网页上的撸猫互动小游戏。
- [Sony's Camera BootROM Backdoor](https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html)（[HN](https://news.ycombinator.com/item?id=50855927)，41 分，31 评）：研究者分析索尼 Alpha 7 IV 相机的安全机制。
- [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome)（[HN](https://news.ycombinator.com/item?id=50868134)，41 分，14 评）：为宜家 ALPSTUGA 空气质量传感器加装 ESP32 模块，修正其偏高约 1.7℃ 的温度读数并接入 Home Assistant。
- [Ask HN: How unsafe are old devices?](https://news.ycombinator.com/item?id=50869932)（24 分，14 评）：提问者担心交给孩子玩的旧安卓手机存在多大安全风险。
- [Interoperable Context](https://interoperable-context.org/en/letter)（[HN](https://news.ycombinator.com/item?id=50806711)，19 分，5 评）：一封公开信，主张用户能在不同 AI 工具之间共享自己的上下文。
- [At the Mountains of Madness](https://antithesis.com/blog/madness/)（[HN](https://news.ycombinator.com/item?id=50833541)，17 分，3 评）：Antithesis 关于可靠性与分布式系统的通讯文章。
- [Debian Linux on 2020 iPad Pro with A12Z SoC](https://github.com/Pauli1Go/a12z-linux)（[HN](https://news.ycombinator.com/item?id=50869295)，7 分，0 评）：在 2020 款 iPad Pro 上运行 Debian 13 与 GNOME，保留 iPadOS。
- [Algebraic Independence of Odd Zeta Values [pdf]](https://github.com/openai/math/blob/main/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/paper.pdf)（[HN](https://news.ycombinator.com/item?id=50870425)，5 分，1 评）：openai/math 仓库的另一篇预印本，见上文。
- [BMDS – Bare Metal Do Stuff](https://github.com/jthwho/bmds)（[HN](https://news.ycombinator.com/item?id=50870327)，5 分，1 评）：把一块 RISC-V 小板做成带窗口、命令行和编辑器的单用户个人电脑系统，设计思路类似 DOS。

## 5. X 热门与科技圈

X 趋势采集约在 07:30 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）、美国（23424977）和中国（23424781）。中国区返回的列表与全球榜基本相同，没有单独的中国区话题。星期日早晨的全球榜以足球、选美和娱乐话题为主，例如 [#MissFrance2027](https://x.com/search?q=%23MissFrance2027)（约 6.8 万次提及）、[Chelsea](https://x.com/search?q=Chelsea)（约 22.9 万）等；美国榜上的 [Milwaukee](https://x.com/search?q=Milwaukee)（约 41.0 万）与上文全球头条中的密尔沃基清真寺枪击相对应。榜单中没有明显的科技话题。

科技圈讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。

[AI Agent Builders Ditch Heavy Constraints for Safer Flexibility](https://x.com/i/trending/2131645281775305188)（更新时间 2026-12-12T15:33:00Z，合 2026-12-12 23:33 Asia/Shanghai）称 Box 的 Aaron Levie 注意到，团队正在移除智能体上的基础可靠性脚手架，改用沙箱、工具访问和评估来安全地处理更大的任务；摘要还提到 Anthropic 的指南提醒，频繁验证会推高成本却未必提高前沿模型的准确率。这与昨日写过的「智能体框架是否过度复杂」属于同一讨论的延续。

[Anthropic CEO Dario Amodei Discusses AI Safety and Consults Claude on Decisions in 60 Minutes Interview Preview](https://x.com/i/trending/2131748253410660634)（更新时间 2026-12-12T17:58:56Z，合 2026-12-13 01:58 Asia/Shanghai）称 Amodei 在《60 Minutes》采访预告中说，他会就公司决策征求 Claude 的意见，让它列出利弊以抵消自身偏见；他还反对把模型训练成削弱人的自主性，并批评把 AI 当作可以修补的传统软件缺陷来对待。完整采访据称将在 CBS 播出。

[Meta's AI Reconstructs Video and Sound from Brain Scans](https://x.com/i/trending/2131377954915483663)（更新时间 2026-12-12T19:29:17Z，合 2026-12-13 03:29 Asia/Shanghai）称 Meta 的 Brain Perception Decoder 利用四名志愿者在核磁共振中观看影视约 65 小时的脑扫描数据，从 30 秒的脑活动中生成大致的视频、声音和话语，能捕捉大意、场景和动作，但有时会改写对话或添加细节；系统仍处于研究阶段。

[Levent Alpöge Releases AI-Assisted Formal Proof of Riemann Hypothesis in Lean](https://x.com/i/trending/2131771406341767508)（更新时间 2026-12-12T15:27:30Z，合 2026-12-12 23:27 Asia/Shanghai）称 Alpöge 发布了借助 Claude 完成、在 Lean 中验证的黎曼猜想形式化证明，并称已在 48 小时内被数学界机器检查。11 月下旬早报已记录过 Alpöge 宣称完成黎曼猜想相关形式化、仍待验证的消息；这条平台摘要中的「已被验证」说法本期没有找到可核对的数学界公开结论，只作为在流传的说法记录。

[Greg Brockman: Software Is Disposable, Taste Is the Moat](https://x.com/i/trending/2131729147168711041)（更新时间 2026-12-12T22:55:59Z，合 2026-12-13 06:55 Asia/Shanghai）称 OpenAI 总裁 Brockman 发帖认为软件正变得可随时丢弃，而对做什么、做成什么样的判断力成为产品的护城河；开发者回应称，经典 SaaS 工具如今几周就能重建，但持久价值在于团队工作流、数据和边缘情况。

[Reflection AI's Beam 2.0 Checkpoint Jumps 13 Points on Intelligence Index](https://x.com/i/trending/2131488034356949146)（更新时间 2026-12-12T02:54:59Z，合 2026-12-12 10:54 Asia/Shanghai）称 Reflection AI 的 Beam 2.0 早期检查点在 Artificial Analysis 智能指数上得 31 分，比 Beam 1.0 的 18 分高 13 分，训练 token 翻倍至 1.6 万亿，上下文扩展到 100 万 token。这些分数是平台摘要转述的说法。

[Linear Evolves into Hub for Agent-Driven Development at Orbit Conference](https://x.com/i/trending/2131520156652261405)（更新时间 2026-12-12T06:10:24Z，合 2026-12-12 14:10 Asia/Shanghai）称 Linear 在 12 月 9 日于旧金山举行的 Orbit 大会上推出 Workbench，用于运行与 issue 直接关联的本地或云端智能体，以及 Linear Code 和一个按产品计划检查代码的 Review Agent；也有用户担心这会分散对核心项目管理的专注。

另有 [Frustration Builds Over AI-Generated 'Slop' in Ads and Art](https://x.com/i/trending/2131018470775193670)（更新时间 2026-12-12T13:07:51Z，合 2026-12-12 21:07 Asia/Shanghai），称用户批评广告、节日投影和海报中低质量的 AI 生成内容，呼吁在创意领域克制使用 AI。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-13 07:27 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#大家都好世界才能更美好#](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%AE%B6%E9%83%BD%E5%A5%BD%E4%B8%96%E7%95%8C%E6%89%8D%E8%83%BD%E6%9B%B4%E7%BE%8E%E5%A5%BD%23)。本期返回的实时榜条目中没有 is_ad 字段，未见标注为广告的话题。今天是 12 月 13 日，[国家公祭日](https://s.weibo.com/weibo?q=%E5%9B%BD%E5%AE%B6%E5%85%AC%E7%A5%AD%E6%97%A5)、[南京大屠杀](https://s.weibo.com/weibo?q=%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%B1%A0%E6%9D%80)、[南京大屠杀死难者国家公祭日](https://s.weibo.com/weibo?q=%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%B1%A0%E6%9D%80%E6%AD%BB%E9%9A%BE%E8%80%85%E5%9B%BD%E5%AE%B6%E5%85%AC%E7%A5%AD%E6%97%A5)和[南京大屠杀正在日本消失](https://s.weibo.com/weibo?q=%23%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%B1%A0%E6%9D%80%E6%AD%A3%E5%9C%A8%E6%97%A5%E6%9C%AC%E6%B6%88%E5%A4%B1%23)同时在榜。

**续报：[谷爱凌悼念帖回wow品牌方撤封面](https://s.weibo.com/weibo?q=%23%E8%B0%B7%E7%88%B1%E5%87%8C%E6%82%BC%E5%BF%B5%E5%B8%96%E5%9B%9Ewow%E5%93%81%E7%89%8C%E6%96%B9%E6%92%A4%E5%B0%81%E9%9D%A2%23)。** 据[澎湃新闻转载的钱江视频报道](https://www.thepaper.cn/newsDetail_forward_34678182)和[联合早报](https://www.zaobao.com.sg/news/china/story20261212-10143120)，纽约华人厨师梁杰财遇袭身亡后，谷爱凌因被指表态迟缓陷入争议；她 12 月 8 日发文悼念并捐款，但质疑并未消散。12 月 11 日，钱江视频记者查询发现，波司登天猫及抖音旗舰店已撤下谷爱凌的宣传内容，搜索「谷爱凌同款」等关键词也未显示商品链接；波司登客服称已向相关部门反馈，未说明原因，也未透露代言合作是否有变化。12 月 11 日早报写过网民要求谷爱凌等亚裔名人表态的报道，本条是争议波及代言品牌的后续。

**[坐飞机带充电宝要求再升级](https://s.weibo.com/weibo?q=%23%E5%9D%90%E9%A3%9E%E6%9C%BA%E5%B8%A6%E5%85%85%E7%94%B5%E5%AE%9D%E8%A6%81%E6%B1%82%E5%86%8D%E5%8D%87%E7%BA%A7%23) / [充电宝 新国标](https://s.weibo.com/weibo?q=%E5%85%85%E7%94%B5%E5%AE%9D%20%E6%96%B0%E5%9B%BD%E6%A0%87)。** 据[中国民航局公告](https://www.caac.gov.cn/PHONE/HDJL/YJZJ/202612/t20261211_232202.html)，民航局运输司 12 月 11 日公布《中国民航局关于旅客携带充电宝乘机的规定（征求意见稿）》，征求意见截至 12 月 24 日。据[财联社整理的征求意见稿内容](https://api3.cls.cn/share/article/2559816?app=CailianpressWeb&os=web&sv=8.4.6)，征求意见稿提出禁止携带没有 CCC 标识、标识不清晰、已被召回型号批次等充电宝乘坐境内航班或境内始发的国际（地区）航班，并把旧规中的「不得在飞行过程中使用充电宝给电子设备充电」拟改为「不得在机上使用充电宝」；还提出自 2027 年某一日期起，所有旅客携带境内购买的充电宝均须符合移动电源新国标 GB 47372-2026。据[新浪财经转载的环球时报报道](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcwzty5122019.shtml)，新国标已于 2026 年 3 月 31 日发布，将于 2027 年 4 月 1 日实施；若相关要求正式出台，此前购买了有 CCC 认证但不符合新国标充电宝的旅客可能需要更换。

**[塞尔维亚爆炸已超1000人受伤](https://s.weibo.com/weibo?q=%23%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E7%88%86%E7%82%B8%E5%B7%B2%E8%B6%851000%E4%BA%BA%E5%8F%97%E4%BC%A4%23) / [塞尔维亚首都郊区多次爆炸](https://s.weibo.com/weibo?q=%23%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E9%A6%96%E9%83%BD%E9%83%8A%E5%8C%BA%E5%A4%9A%E6%AC%A1%E7%88%86%E7%82%B8%23) / [航拍塞尔维亚爆炸现场](https://s.weibo.com/weibo?q=%23%E8%88%AA%E6%8B%8D%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E7%88%86%E7%82%B8%E7%8E%B0%E5%9C%BA%23)。** 与上文 BBC 报道为同一事件，BBC 所引当地官员数字为至少 11 人死亡、1,772 人受伤。

**续报：[互扇事件教师称吃不下睡不着](https://s.weibo.com/weibo?q=%23%E4%BA%92%E6%89%87%E4%BA%8B%E4%BB%B6%E6%95%99%E5%B8%88%E7%A7%B0%E5%90%83%E4%B8%8D%E4%B8%8B%E7%9D%A1%E4%B8%8D%E7%9D%80%23) / [互扇事件教师对学校公布其姓名不适](https://s.weibo.com/weibo?q=%23%E4%BA%92%E6%89%87%E4%BA%8B%E4%BB%B6%E6%95%99%E5%B8%88%E5%AF%B9%E5%AD%A6%E6%A0%A1%E5%85%AC%E5%B8%83%E5%85%B6%E5%A7%93%E5%90%8D%E4%B8%8D%E9%80%82%23)。** 据[凤凰网转载报道](https://feng.ifeng.com/c/8ynlLrFpYx5)，烟台科技学院课堂师生冲突中，涉事外聘教师已被解除劳务合同，涉事学生被留校察看；12 月 12 日，涉事教师在社交平台发布视频，称连日来每天只能睡三四个小时，反复看到冲突视频如同再次经历，并对学校对外公布其姓名感到不适。她表示那名学生平时表现并不恶劣，主要问题是课堂玩手机，并自认在事件中存在过错。前两期已写过此事引发的教师管教边界讨论，本条是当事教师的新表态。

**[昇腾芯片国产替代机会](https://s.weibo.com/weibo?q=%E6%98%87%E8%85%BE%E8%8A%AF%E7%89%87%E5%9B%BD%E4%BA%A7%E6%9B%BF%E4%BB%A3%E6%9C%BA%E4%BC%9A)。** 据[每经网 12 月 12 日报道](https://www.nbd.com.cn/articles/2026-12-12/4677022.html)，在 2026 昇腾开源软件大会期间，华为昇腾发言人称，除 DeepSeek 外，其他大模型厂商也在围绕算子、推理、训练适配及超节点与昇腾开展类似合作，各家进度不一；他还表示，昇腾与 CUDA 生态在功能与使用效率上已基本相当，并称「我们不是说去替代谁，而是在构建全新的生态体系」。12 月 2 日早报写过 DeepSeek 开源昇腾推理代码，本条是昇腾生态合作面扩大的后续报道。

**[从业者不希望AI作品被看成是免费的](https://s.weibo.com/weibo?q=%23%E4%BB%8E%E4%B8%9A%E8%80%85%E4%B8%8D%E5%B8%8C%E6%9C%9BAI%E4%BD%9C%E5%93%81%E8%A2%AB%E7%9C%8B%E6%88%90%E6%98%AF%E5%85%8D%E8%B4%B9%E7%9A%84%23)。** 本期没有打开可核对的报道原文，只记录话题在榜。

**[专家解读中央经济工作会议](https://s.weibo.com/weibo?q=%23%E4%B8%93%E5%AE%B6%E8%A7%A3%E8%AF%BB%E4%B8%AD%E5%A4%AE%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%23)。** 前两期已写过这次会议的内容与通稿措辞，本期不重复展开。

娱乐、体育与生活速览：王楚钦孙颖莎颁奖笑料不断、十年真爆剧没有现偶、发现大家入冬后的保暖思路好清晰、王嘉尔演唱会取消、杨颖一块手表500万、霍启山娜然婚礼相关多个话题、郭晶晶越来越富态气场好强、王一博排位赛破个人纪录、C罗生涯989球、王俊凯演唱会电影票房破纪录等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈。名单内近几天的节目大多已在前几期写过：Latent Space 的 Lovable 一期、a16z 的「The Two Things That Changed in AI This Year」、The Pragmatic Engineer 的 Railway 一期、Acquired 的乐高一期、Lenny's Podcast 的通才角色一期、YC 的 Ollama 一期、All-In 的黄仁勋听证一期、Dwarkesh 的「Mr. Amodei, tear down this wall」、Lex Fridman #506，本期不再重写。No Priors 频道页出现一条 21 小时前发布的「How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI」（视频 ID K-7ml6dpVJo），与 12 月 11 日早报写过的同一期节目（视频 ID NDv2pe5dN9w）标题、时长和简介相同，视为同一条视频的重新上传，不重复写入。The Pragmatic Engineer 播客列表中 9 天前的「Platform and product engineers should rotate」时长只有 62 秒，属片段，不收录。本期只找到一条新的合格节目，不足四条，按实际数量写。

**[Anthropic Captures Washington, Regulatory Panic, Open Source Targeted, Fed Hikes, Recession Risk](https://www.youtube.com/watch?v=6wnC6cTiHW0)**（All-In Podcast，1 小时 24 分 28 秒，发布时间 2026-12-11 18:02:43 PT，合 2026-12-12 10:02:43 Asia/Shanghai）官方简介以章节形式列出本期话题：第 300 期节目与 Dario 获《时代》年度人物；开源模型与闭源模型在 token 用量和支出上的对比；「Anthropic's power grab, the end of open source?」；潜在开源限制的巨大负面影响；英伟达新的端到端合规与芯片追踪业务模式，以及数据中心与国家安全方面的「hypocrisy」；衰退风险、美联储再次加息与 AI 债务传染。简介列出的参考链接包括 Gottheimer 与 Moolenaar 提出的针对利用开源 AI 实施网络犯罪的两党法案页面，与昨日 HN 部分写过的 TRACE Act 讨论相关；这部分是对已写新闻的讨论，这里不重复展开。以上章节标题是节目方的概括。

## 8. 本月阅读与今日书摘

今天是星期日，不是计划中的工作日分期，按模板只保留书单和进度指引，不硬塞新的章节摘要。

本期检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要。

## 9. 今日总结

星期日的早报里，行情几乎停在上一期的位置：黄金读数与上一期完全相同，官方中间价仍是 12 月 11 日那一笔，市场化参考汇率小幅走弱；A 股沿用 12 月 11 日的收盘。北京早晨实况 −1.8℃，体感 −4.5℃，今天白天多云、最高 1℃，夜里转晴、最低 −8℃。本地新闻方面，海淀区周末没有新稿；昌平区补上了第七次党代会 12 月 11 日闭幕并选出新一届区委的续报，以及溜石港村从今天开始的观星活动等街镇稿。国际新闻最突出的是塞尔维亚 Barič 炸药厂的连环爆炸，至少 11 人死亡、1,700 多人受伤，原因仍在调查；比利时首相因预算谈判失败辞职，美国参议院则通过拨款方案避免政府停摆。技术圈里，Hacker News 首页最热的是密码学家 Matthew Green 反对把 STOP CSAM 法案并入国防授权法案的文章，OpenAI 在 GitHub 上集中发布了包括 abc 猜想在内的一批数学预印本，并自称这些稿件是「raw research data」；微博上，民航局就充电宝乘机新规征求意见，梁杰财案的舆论争议则波及谷爱凌的代言品牌。油管本期只有 All-In 第 300 期一条新节目，其章节把开源模型的处境与监管讨论放在一起。阅读上，今天是周末，12 月的《人件》分期文稿仍未写进计划，只保留书单。
