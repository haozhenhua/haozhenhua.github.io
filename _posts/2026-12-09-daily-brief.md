---
layout: post
title: "早报 · 2026-12-09"
date: 2026-12-09 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-09 07:41:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/09/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 9 日（星期三）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:36–07:37 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:37–07:39，原文页约在 07:38–07:39；油管频道页约在 07:36–07:37，节目页约在 07:38 再取发布时间、时长和官方简介；X 热榜与平台新闻摘要约在 07:38–07:42。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这三家本期不列入。《纽约时报》World RSS 可用，但该站正文页本期仍返回 403，相关条目只根据 RSS 标题与摘要改写。BBC 中文简体 RSS 地址仍重定向至繁体源，本期按该源整理，部分条目另打开了简体正文页。写稿时仍在 09:15 人民币中间价和 09:30 A 股开盘之前：人民币中间价采用 12 月 8 日已公布的官方中间价，A 股采用 12 月 8 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期三，采集时尚在当日官方中间价和常规开盘之前，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,755.86 美元/盎司 | 较上一期早报（2026-12-08 07:32:24 Asia/Shanghai (UTC+8)）−38.18（−1.01%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3755.860107，报价单位为美元/盎司；接口 updatedAt 为 2026-12-08T23:36:26Z（合 2026-12-09 07:36:26 Asia/Shanghai）。上一期早报入库的同源读数为 3,794.04。 | 采集 2026-12-09 07:36:46 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7062 | 较上一发布日（2026-12-07）的 6.7073 下调 0.0011 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。采集时尚在 12 月 9 日 09:15 之前，当日中间价尚未公布，本条为 12 月 8 日（星期二）已公布的中间价，不是对今日的预测。接口时间戳 tstext 为 2026-12-09 07:36:47。同批返回的上一发布日为 12 月 7 日的 6.7073。 | 采集 2026-12-09 07:36:47 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.679703 | 较上一期早报（2026-12-07 08:02:31 Asia/Shanghai (UTC+8)）+0.005680（+0.09%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Tue, 08 Dec 2026 00:02:31 +0000（合 2026-12-08 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Wed, 09 Dec 2026 00:35:41 +0000（合 2026-12-09 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 8 日这次日更。上一期早报入库的是 12 月 7 日那一笔读数 6.674023。 | 采集 2026-12-09 07:36:48 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,639.59 | 较昨收 3,600.62 +38.97（+1.08%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 8 日（星期二）收盘价，开盘 3,600.10，最高 3,644.41，最低 3,583.17，行情时间戳 20261208161427。采集时尚在 12 月 9 日常规开盘之前，本期采用该日收盘而非尚未发生的当日开盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,639.5948、+38.9739、+1.08%，价格一致。[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 本期返回 502，未能交叉核对。 | 采集 2026-12-09 07:36:49 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,768.18 | 较昨收 10,599.24 +168.94（+1.59%） | 同一组腾讯财经接口，12 月 8 日收盘价，开盘 10,590.28，最高 10,823.07，最低 10,502.20，行情时间戳 20261208161430。新浪财经交叉核对为 10,768.18、+168.938、+1.59%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报回落约 1%，是近几期里较大的一次单日回落。市场化参考汇率较上一期略走高，方向与中间价不同：12 月 8 日官方中间价较 12 月 7 日小幅下调 0.0011，两个口径不可互相加减。A 股是 12 月 8 日那一组已公布的官方收盘：上证上涨约 1.1%，深成指上涨约 1.6%，收复了前一日的跌幅，不是对今日开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期返回成功。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/09 07:25）：气温 −6.1℃，体感 −9.6℃，东北风、风力「微风」、风速 1.3 米/秒，湿度 57%，气压 1029.0 百帕，降水量 0.0。采集时间为 2026-12-09 07:36:53 Asia/Shanghai（UTC+8）。预警列表 alarm 本期为空。

**今日（12 月 9 日，星期三）预报：** 白天多云，最高 0℃，南风微风；夜间小雪，最低 −6℃，北风微风。

**未来 2–3 天展望：**

- 12 月 10 日：白天小雪，最高 0℃，北风微风；夜间晴，最低 −8℃，北风微风。
- 12 月 11 日：白天多云，最高 −1℃，东北风微风；夜间多云，最低 −8℃，北风微风。
- 12 月 12 日：白天多云，最高 0℃，东北风微风；夜间晴，最低 −7℃，北风微风。

公开页与接口均标明站点为「北京」。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区「政务动态」与「会议信息」在 12 月 8 日各更新了一篇新稿，昨日写过的党代会闭幕与新一届区委产生一组稿件不再重写，所以海淀栏本期只有两条；昌平区 APP 新闻栏在 12 月 8 日更新了区第七次党代会开幕会后的分团讨论，以及几条民生、扫雪和产业稿。

#### 海淀区

**[区领导围绕“落实区第十四次党代会精神，持续保障和改善民生，建设高品质民生幸福城区”开展调研](https://zyk.bjhd.gov.cn/ywdt/hdyw/202612/t20261208_4838887.shtml)**（海淀时报，页面日期 2026-12-08 08:56）稿件写，12 月 7 日区委书记王少峰到紫竹院街道三虎桥社区、北京实验学校（海淀）、北京市健翔学校（人大校区）调研，区委副书记肖丹参加。三虎桥社区是典型老旧小区，街道与社区依托「大家商量着办」机制，把闲置空间改造成集生态休闲、文化体验、医疗养老于一体的便民服务角；区领导察看了三虎桥书舍、社区卫生服务中心和养老服务驿站。在北京实验学校，区领导察看附设幼儿班和中学部餐厅，了解「校校有食堂」工作，强调校园食品安全；健翔学校是区属公立特教学校，王少峰谈到要坚持因材施教、落实个性化教育方案。

**[区政府召开常务会议 传达学习中国共产党北京市海淀区第十四次代表大会等会议精神 区长许心超主持会议](https://zyk.bjhd.gov.cn/ywdt/hyxx/202612/t20261208_4838886.shtml)**（海淀时报，2026-12-08 08:54）稿件写，12 月 7 日区政府常务会议传达学习区第十四次党代会精神和十四届区委一次全会精神。会议按区委「五个带头、五个表率」要求，从增强党性、担当作为、践行宗旨、维护团结、锤炼作风五个方面提出要求，并提出加快建设世界领先科技园区。

#### 昌平区

**续报：昌平区第七次党代会开幕会后的分团讨论。** [各代表团热烈讨论党代会报告](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120818402611240/index.html)（北京昌平 APP，2026-12-08）稿件写，12 月 8 日开幕会后，党代表分团讨论党代会报告。报告中的主要任务包括「因地制宜发展新质生产力，建设科创引领的现代化产业体系」「全面深化改革扩大开放，持续增强高质量发展动力」「着力提升城市功能品质，强化平原新城综合承载能力」。昨日已写预备会议与主席团第一次会议，本条是开幕会后讨论的续报。同在 12 月 7 日发布的[党代会代表陆续报到 昌平正式进入“党代会时间”](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120718201824621/index.html)记录了代表报到，是开幕前的环节，本期不另展开。

**[地铁天通苑东站非机动车停车场正式投用 破解周边停车之围](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120816021946725/index.html)**（北京昌平 APP，2026-12-08）稿件写，天通苑东站 B 口东南侧新建的标准化非机动车停车场正式投用。停车场占地 7470 平方米，分 A 至 F 六个区域，设泊位 2768 个、两个出入口，场外周边道路另新增 351 个非机动车泊位。天通苑东站是 17 号线、18 号线的重要换乘节点，稿件写早晚高峰非机动车通行流量可达 6000 余辆。数字均出自 APP 稿。

**[天通苑北街道打造创业暖心港湾 助力青年人才家门口逐梦](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120814570578103/index.html)**（北京昌平 APP，2026-12-08）稿件写，天通苑北街道今年 4 月启动「青年创业者回家计划」，依托家门口就业服务站整合政策宣讲、合规辅导、资源对接等服务，并介绍了几位在天通科技园创业或把公司迁回辖区的年轻人。

**[“聚科创合力 筑产业生态”中关村昌平园高品质空间推介活动举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120713390073995/index.html)**（北京昌平 APP，2026-12-07）推介活动在中关村昌平园举办。会上发布今年新认定的昌平区 6 家「中关村特色产业园」，包括中关村（昌平）脑科学与脑机接口产业园、飞镖细胞基因治疗产业园等；稿件写截至目前昌平累计培育中关村特色产业园 12 家，园区数量跃居全市第二，并有 2 个科创项目集中签约。12 月 10 日、12 月 17 日还将分别推出沿 G6、沿 G45 产业走廊的园区开放日。数字为 APP 稿口径。

**[冬寻一只蛹 守护一片林 北七家镇开展美国白蛾越冬蛹专项除治行动](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120816013195391/index.html)**（北京昌平 APP，2026-12-08）北七家镇组织居民、志愿者开展「植树尽责除蛹害 守护林木防白蛾」除治活动。工作人员介绍，美国白蛾的蛹多藏在树干基部、树皮裂缝、枯枝落叶等处，冬季挖蛹是全年防控效果最好的时机；收集的虫蛹统一集中深埋消杀。此前已写过龙泽园街道、东小口镇和全区口径的白蛾除治，本条是北七家镇的本地活动。

**[天通苑北街道扫雪除冰 暖心守护居民出行路](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120814563577534/index.html)**（北京昌平 APP，2026-12-08）降雪过后，天通苑北街道启动扫雪除冰应急预案，统筹社区、物业和党员志愿者，按先重点、后一般的顺序清理小区出入口、坡道、公交站台等易滑点位。同日还有[街头有速度 家中有温度 寒潮风雪里 北七家镇织密民生保障网](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120811142439767/index.html)，写该镇连夜清雪，并安排供热监测和独居、高龄老人走访；稿件写 12 月 6 日寒潮携风雪来袭，此次行动共出动工作人员 200 余人次、作业车辆 50 台次。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。《纽约时报》只根据 World RSS 的标题与摘要改写。昨日已写过的特斯拉与 SpaceX 结束合并谈判、MH370 搜寻重启、比利时越狱、白宫用和解金做特区项目等，不再重写；有实质性进展的写成续报。

**[Far right takes power in German state for first time since World War Two](https://www.bbc.co.uk/news/articles/cj5y177legd0o)**（BBC，发布 2026-12-08T00:18:36Z，合 2026-12-08 08:18 Asia/Shanghai；修订 2026-12-08T16:56:50Z，合 2026-12-09 00:56 Asia/Shanghai）德国东部萨克森-安哈尔特州议会投票选出德国选择党（AfD）的乌尔里希·西格蒙德（Ulrich Siegmund）为州长，他获得 44 票，其中包括党外 5 名议员的支持。BBC 写，这是二战以来极右翼首次掌控一个州政府。总理默茨称这是「profound turning-point」；马格德堡有 1500 多名反 AfD 抗议者。AfD 在 9 月州选举中得票近 44%，在 83 席州议会中距单独多数差 3 席。AfD 人士称德国主流政党不与极右翼合作的「防火墙」（Brandmauer）「now history」。

**续报：英伟达与 Megaspeed 芯片转运案。** [Executive linked to Megaspeed charged with diverting Nvidia chips worth billions to China](https://www.bbc.co.uk/news/articles/cm3wg2131z7yo)（BBC，修订 2026-12-08T18:58:15Z，合 2026-12-09 02:58 Asia/Shanghai）美国司法部星期二公布起诉书，称中国籍高管邵书伟（Shuwei “Sam” Shao）与另外两人合谋，把装有英伟达芯片的服务器转运到中国，违反美国出口限制。报道写，被转运服务器价值超过 25 亿美元；另外两人 Liaw 和 Chang 曾在一家美国服务器厂商任职，报道根据此前公开信息把这家厂商与 Supermicro 联系起来。Liaw 正在候审，邵与 Chang「remain fugitives」。报道还写，黄仁勋上周在国会作证时说不认为 Megaspeed 曾把英伟达芯片转运给中国境内实体。英伟达发言人称正配合美国政府和执法部门。Megaspeed 被调查、拟列入实体清单此前已写，本条是刑事起诉的新进展。

**续报：英伟达总法律顾问的闭门证词。** [Nvidia made 'non-public' agreement with China, top lawyer tells Congress](https://www.bbc.co.uk/news/articles/cqpv9xw7dg8zo)（BBC，修订 2026-12-08T10:17:17Z，合 2026-12-08 18:17 Asia/Shanghai）英伟达总法律顾问蒂姆·泰特（Tim Teter）12 月 2 日闭门作证的逐字稿公布。他就英伟达 2020 年完成的以色列公司 Mellanox 收购作证，称公司为获得中国监管部门批准，同意了一些「non-public」条件，其中一项是把 Mellanox 的业务留在以色列；他说自己当时觉得这是「a weird provision」。共和党众议员穆勒纳尔（John Moolenaar）此前的说法是泰特「revealed that Nvidia made a secret agreement with the Chinese Communist Party」，这是他的定性。BBC 中文同日的[逐字稿报道](https://www.bbc.com/zhongwen/articles/c3dx1pr5vqjxo/simp)写，泰特称自己是通过媒体报道才得知黄仁勋的婚外情，并说他在 2025 年 10 月决定把 Megaspeed 及其马来西亚子公司 Speedmatrix 列入英伟达内部禁售名单。昨日 X 平台摘要已提到「secret China deal」，本期以 BBC 对逐字稿的报道为准。

**[World on borrowed time with AI safety, Microsoft warns](https://www.bbc.co.uk/news/articles/c5vg2zxnz743o)**（BBC，修订 2026-12-08T17:47:05Z，合 2026-12-09 01:47 Asia/Shanghai）微软总裁布拉德·史密斯（Brad Smith）对 BBC 说，如果不改变现状，「we're increasingly living on some borrowed time」，并问「are we going to wait for something truly catastrophic to happen」。他举例说，人工智能可能在 2027 年就被用于攻击城市供水系统等，并表示最担心的是「递归自我改进」。他呼吁政府对最先进模型做「real evaluation」，并认为某些最危险的步骤或许应先留给政府。

**[Alexandria Ocasio-Cortez to run for Senate in 2028](https://www.bbc.co.uk/news/articles/c6rmgpnrznwmo)**（BBC，修订 2026-12-08T19:31:06Z，合 2026-12-09 03:31 Asia/Shanghai）民主党众议员亚历杭德拉·奥卡西奥-科尔特斯宣布将在 2028 年竞选纽约州联邦参议员席位，接替已宣布任期结束后退休的参议院少数党领袖舒默。12 月 7 日早报曾写舒默不再寻求连任，当时她只是被报道列为可能的继任人选之一，本条是她正式宣布参选。报道写，她因此放弃被外界视为潜在的 2028 年总统候选人身份。

**续报：纽约地铁梁杰财案。** [Charges against teen suspects in NYC killing of Liang Jie Cai upgraded to murder](https://www.bbc.co.uk/news/articles/cm36grdj5wd5o)（BBC，修订 2026-12-08T12:34:08Z，合 2026-12-08 20:34 Asia/Shanghai）布鲁克林地区检察官冈萨雷斯（Eric Gonzalez）说，法医认定梁杰财死于他杀后，17 岁少年的指控从谋杀未遂升级为谋杀，他将作为成年人受审，可能面临终身监禁；BBC 援引媒体报道称，13 岁男孩的指控也升级为谋杀，他案发时 12 岁，将在家庭法院受审，若定罪最高 18 个月。15 岁女孩被控袭击。检察官称目前不追究仇恨犯罪指控。昨日已写 17 岁少年被控谋杀，本条补充了法医结论与 13 岁男孩指控升级。

**[Kenya-US health deal: Court rules Trump's $2.5bn health agreement unconstitutional](https://www.bbc.co.uk/news/articles/cmdx1p9z4n3ko)**（BBC，2026-12-08T09:21:13Z，合 2026-12-08 17:21 Asia/Shanghai）肯尼亚高等法院裁定，肯尼亚与美国约 25 亿美元的五年卫生合作协议违宪，理由涉及公众参与和数据保护。报道写，美国承诺五年投入 16 亿美元，肯尼亚承诺增加 8.5 亿美元本国卫生支出；民间团体担心协议中的健康数据共享条款可能让美方接触到包括艾滋病毒感染状况在内的敏感病历。肯尼亚是首个加入美国新全球卫生战略的国家。

**[Pentagon prepares to pull troops from Europe and halt Ukraine aid if US government shuts down](https://www.bbc.co.uk/news/articles/cmn503dlkgezo)**（BBC，修订 2026-12-08T12:18:11Z，合 2026-12-08 20:18 Asia/Shanghai）报道写，美国国防部长赫格塞斯起草了一份指令，若联邦政府停摆，将暂停美国对乌克兰的支持，并开始从欧洲重新部署部分美军。此举意在施压两党在星期五的最后期限前就拨款达成一致。备忘录没有说明涉及多少部队和哪些国家。泽连斯基在芬兰表示，希望美国继续站在欧洲和乌克兰一边。这是起草中的指令，并非已经执行。

**[Estonia questions whether Nato ready to fend off Russian threat by 2030](https://www.bbc.co.uk/news/articles/ckvg2zlnn99po)**（BBC，2026-12-08T17:18:43Z，合 2026-12-09 01:18 Asia/Shanghai）爱沙尼亚国防部长、前武装部队司令马丁·赫雷姆（Martin Herem）质疑，若俄乌在 2030 年前达成停火，北约盟友是否准备好应对俄罗斯的进攻。他提到国际战略研究所的一次桌面推演：模拟 2029 年 7 月俄罗斯入侵爱沙尼亚，结论是爱沙尼亚与北约部队能在 72 小时内阻止推进，但会遭受重大损失。目前约有 1000 名英军驻扎爱沙尼亚。

**[澳洲华人涉监视许智峰被捕 警察：嫌犯主动接触中国国安](https://www.bbc.com/zhongwen/articles/cwe8545v8r16o/simp)**（BBC 中文，简体正文页可打开，发布 2026-12-08T03:22:01Z，合 2026-12-08 11:22 Asia/Shanghai）澳洲联邦警察宣布，一名 40 岁男子星期二在悉尼被捕，面临「蓄意外国干预」等控罪。警方称，他涉嫌雇用私家侦探搜集前香港立法会议员许智峰的个人资料，并利用公开信息为中国国家安全部编制多份档案，涉及香港活动人士、宗教领袖以及澳新两国公职人员。中国外交部发言人毛宁称「我不了解你提到的情况」，并表示一贯反对以间谍活动为由抹黑中国。

**续报：“扶贫中”风波。** [“扶贫中”引爆中国舆论：《VOGUE》编辑失言事件与青年就业焦虑](https://www.bbc.com/zhongwen/articles/c620524p924no/simp)**（BBC 中文，2026-12-08T09:51:55Z，合 2026-12-08 17:51 Asia/Shanghai）中国版《VOGUE服饰与美容》编辑「辣堡」把一名大学生的求职邮件截图发到社交平台，配文「扶贫中」，引发广泛批评。报道写，杂志官方微博 12 月 5 日表示她违反员工行为准则、已经停职；报道标题称其「已离职」。报道把舆论焦点从个人失言延伸到青年就业：教育部公布 2027 届全国普通高校毕业生规模预计达 1299 万人。12 月 5 日早报的微博娱乐速览已列过话题 #VOGUE编辑回应#，本期是 BBC 中文对事件经过与青年就业背景的后续报道。

**[英国将向乌克兰提供更多“风暴影”导弹](https://www.bbc.com/zhongwen/articles/c35y18nqly8zo/simp)**（BBC 中文，2026-12-08T03:57:21Z，合 2026-12-08 11:57 Asia/Shanghai）报道写，泽连斯基在英国皇家国际事务研究所演讲时说，他已获得英国所能提供支援中「90%至95%」属于他所希望的内容，但乐见获得更多「风暴影」导弹；他还首次正式会晤了英国威尔士亲王。

《纽约时报》RSS 另有 [Eisenkot Said to Reach Coalition Deal in Israel With Key Ultra-Orthodox Party](https://www.nytimes.com/2026/12/08/world/middleeast/eisenkot-coalition-deal-israel-ultra-orthodox-utj.html)（摘要称艾森科特据报已与一个关键的极端正统派政党达成联合协议，组建新政府的投票可能在星期四举行）和 [Two Deadly Train Attacks, Two Different Responses From Beijing](https://www.nytimes.com/2026/12/08/world/asia/china-subway-train-attacks.html)（摘要称纽约和东京两起涉及中国公民的致命列车袭击让北京处于相反的角色）。正文页本期返回 403，艾森科特线此前已多次写过，这里只作一行续报线索，不补充未见正文的细节。

## 4. Hacker News 近期文章

抓取 Algolia 接口 https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30 ，采集约在 2026-12-09 07:37 Asia/Shanghai（UTC+8）。以下先写最热或讨论较多、并已打开原文的条目；其余首页条目用短列表列出。关于克努特讲座的 LessWrong 原文返回 429，《科学》杂志关于爱荷华州铅爆炸的博客返回 403，这两篇只根据标题与 HN 讨论语境记录。

**[Tell HN: Ten years ago I asked HN for help](https://news.ycombinator.com/item?id=50805617)**（1392 分，235 评，2026-12-08 16:17 Asia/Shanghai）作者写，十年前的今天他在 HN 发帖求助：软件工程专业毕业三个月，回到父母家，投递屡屡被拒。多数回复建议他先接受任何工作，并去看医生。他照做了前一条；2018 年他回来报告生活好转。去年他终于采纳第二条建议寻求医疗帮助，被诊断为 ADHD 和轻度抑郁，正在接受治疗。如今他是 staff engineer，很多时间用于招聘和指导初级开发者。他认为初级开发者不被需要的说法站不住：「If you're hiring and have the room, AI is a reason to get more juniors, not an excuse to stop.」他重申 2018 年帖子结尾的「be kind when you can」。

**[Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)**（[HN](https://news.ycombinator.com/item?id=50810966)，754 分，371 评，2026-12-09 01:03 Asia/Shanghai）Google 官方介绍写，Nano Banana 3 是其最新的图像模型，主打精细的创作控制：可以点击或用提示选中画面中的单个对象进行编辑而保持其余部分不变，可以把平面图像拆成背景、物体和文字等可编辑图层，支持透明背景、按十六进制色值重新着色、按字体名改文字样式，并提升多轮编辑中的主体一致性，支持最高 8K 放大。页面写它已在 Gemini 应用、Google AI Studio 以及 Adobe、Figma 等工具中推出；页面上对可用入口的表述略有出入。「best and most precise」是出品方说法。

**[Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)**（[HN](https://news.ycombinator.com/item?id=50807594)，744 分，323 评，2026-12-08 20:57 Asia/Shanghai）HashiCorp 安全公告 HCSEC-2026-64（12 月 7 日发布，12 月 8 日更新）写，公司 12 月 5 日发现其持续集成（CI）系统存在恶意活动。截至目前的调查与验证，没有发现已发布的社区版或企业版产品被篡改的证据：签名密钥 Signore1 的调查已完成，未发现被泄露；12 月 4 日至 8 日没有未经授权的成功发布签名；Vault 企业版与社区版发布二进制的完整性校验未发现问题。公告说整体事件调查尚未结束，建议用户检查日志、用 lock 文件固定 Terraform 依赖、从官方渠道获取 provider，并暂时避免自动升级。

**[On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end)**（[HN](https://news.ycombinator.com/item?id=50809071)，589 分，445 评，2026-12-08 22:48 Asia/Shanghai）LessWrong 原文页本期返回 429，未能读到正文。HN 讨论中有人回顾编译器取代汇编、高级语言取代 C++、Web 编程取代桌面编程等几次转变，有人担心深度技能正在流失。本期不转述未见原文的讲座内容。

**[The EU is sneaking Chat Control through the backdoor](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance)**（[HN](https://news.ycombinator.com/item?id=50810882)，572 分，253 评，2026-12-09 00:59 Asia/Shanghai）作者写，欧盟理事会轮值主席国爱尔兰向各国代表团散发的简报显示，欧盟正推动把允许大规模扫描私人通信的「Chat Control」永久立法。据称一份泄露的草案允许一个「独立行政机构」在没有法院命令的情况下，对服务曾被用于儿童性虐待的提供商的所有用户发出「检测令」。作者认为这与欧洲议会 2023 年授权中要求司法命令的立场相悖。这是评论作者的判断，本期未核对泄露文件原文。

**[Ask HN: I'm burned out](https://news.ycombinator.com/item?id=50808749)**（556 分，295 评，2026-12-08 22:25 Asia/Shanghai）发帖人说，借助工具把想法变成产品比以前容易，但让作品被人看到、获得分发却比以往更难，于是觉得「it feels pointless」。回复中较多的建议是把工作与自我认同分开：工作只是自我的一小部分，培养一项与工作无关的技能有助于这种转变。这是社区讨论，不是调查。

**[State of AI, 2026](https://openrouter.ai/state-of-ai/2026)**（[HN](https://news.ycombinator.com/item?id=50810899)，260 分，99 评，2026-12-09 01:00 Asia/Shanghai）OpenRouter 发布年度报告，副标题为「What 3.1 quadrillion tokens say about how the world used AI this year」。报告写，2026 年 11 月最后一个完整周平台处理了 250 万亿 token；自 9 月 28 日以来每个完整周的处理量都超过 2024 年 12 月至 2025 年 11 月一整年。报告称 2026 年初智能体使用的 token 超过人类，到 11 月智能体 API key 发送了 79% 的 token，2025 年 12 月为 19%；开放权重模型在 11 月 23 日那一周处理了 78% 的 token，但闭源模型仍拿走近四分之三的支出。从 1 月初到 11 月下旬，付费 token 增长 52 倍，付费支出增长 8.4 倍，平均每 token 价格下降 84%。这些是平台自身数据。

**[Vega](https://www.nianticspatial.com/blog/vega)**（[HN](https://news.ycombinator.com/item?id=50813095)，233 分，52 评，2026-12-09 03:19 Asia/Shanghai）Niantic Spatial 介绍 Vega，称其为面向「physical AI」的基础模型：把普通影像转成具有真实尺度的三维重建，并在其中精确定位机器。页面列举的性能包括 25 英亩无人机测绘不到两分钟完成，以及用一个周末构建旧金山 150 亿高斯点的重建。这些是出品方说法，本期未独立复测。

**[Local LLM development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)**（[HN](https://news.ycombinator.com/item?id=50806994)，208 分，238 评，2026-12-08 19:43 Asia/Shanghai）一位开发者用 12 月 4 日发布的 Qwen4 35B A3B 本地模型，与自己在 Copilot「auto」模式下使用的付费模型，在同一个前后端开发任务上做对比。他认为 Qwen4 生成计划更快、质量接近，但漏掉了一些安全部分；实现阶段 Qwen4 生成速度相当，却需要更多次纠正提示。这是单人、单任务的体验记录。

**[Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)**（[HN](https://news.ycombinator.com/item?id=50811663)，138 分，92 评，2026-12-09 01:50 Asia/Shanghai）GitHub 博客介绍 Copilot Fusion：它为智能体编码任务的每一轮选择模型、工作流和推理强度，工作流模式包括 Single、Cascade 和 Critique，用户可选择 Standard、High、Max 三个强度档。博客称 Copilot Fusion Max 在 Artificial Analysis Coding Agent Index 上排名第一，单任务成本约为 Claude Code 搭配 Claude Opus 5.5（max）的三分之一。排名和成本比例是出品方说法。

其余首页条目：

- [After the Lead Detonation in Iowa](https://www.science.org/content/blog-post/after-lead-detonation-iowa)（[HN](https://news.ycombinator.com/item?id=50814491)，211 分，102 评）：《科学》页面本期 403，HN 讨论多围绕事件引发的公众不信任与网上流传的 AI 生成扩散图，不补写事件经过。
- [Frank Miller has died](https://www.hollywoodreporter.com/movies/movie-news/frank-miller-dead-batman-dark-knight-returns-sin-city-1236771716/)（[HN](https://news.ycombinator.com/item?id=50811152)，210 分，85 评）：《好莱坞报道》写，以《蝙蝠侠：黑暗骑士归来》《罪恶之城》《300》知名的漫画家弗兰克·米勒去世，享年 69 岁。BBC World RSS 也有同一消息。
- [Life has seven secrets but I can only remember one at a time](https://www.experimental-history.com/p/life-has-seven-secrets-but-i-can)（[HN](https://news.ycombinator.com/item?id=50810573)，163 分，52 评）：随笔标题，本期未打开逐段核对。
- [Show HN: Gaussian Splat of a Blue Morpho Didius](https://superspl.at/scene/5a0f9818)（[HN](https://news.ycombinator.com/item?id=50807506)，156 分，25 评）：蓝闪蝶标本的高斯泼溅三维场景。
- [Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html)（[HN](https://news.ycombinator.com/item?id=50813672)，125 分，30 评）：密码学研究者的评论文章，认为限制用大模型做密码学研究，长远可能让 NSA 达到压制独立密码学研究的目的。作者写，文章撰写期间 Anthropic 宣布了对密码学用途的新限制。前几日已写 NSA 呼吁转向后量子密码和 OpenAI、Anthropic 联合声明，这条是学术界的反对声音。
- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis)（[HN](https://news.ycombinator.com/item?id=50811208)，89 分，49 评）：Anthropic 更新使用政策，禁止用 Claude 开发破解广泛使用的密码学的新方法或改进方法，或解决其安全性所依赖的数学问题；新增防护已在 Claude Opus 5.5、Fable 5.2、Mythos 5.2 上线，公司预计影响 Opus 上不到 0.006% 的会话。公告也承认可能误拦设计新密码或数论研究等允许的工作。
- [The Singularity](https://www.math.columbia.edu/~woit/wordpress/?p=16037)（[HN](https://news.ycombinator.com/item?id=50810265)，117 分，241 评）：数学物理学家彼得·沃伊特（Peter Woit）列举近期一系列 AI 辅助的数学结果宣称，认为在纯数学研究这个很窄的领域里，「奇点」已经到来；评论中有数学家认为在看到证明之前应先等待。黎曼猜想相关宣称此前已写。
- [The War Thunder Forum Closure](https://forum.warthunder.com/t/the-war-thunder-forum-closure/370315)（[HN](https://news.ycombinator.com/item?id=50800730)，115 分，217 评）：游戏论坛关闭的公告标题。
- [Plasma physics progress towards fusion energy](https://www.fusionenergybase.com/articles/fusion-physics-part-2-plasma-physics-progress-towards-fusion-energy-lawson-criteria)（[HN](https://news.ycombinator.com/item?id=50810109)，108 分，85 评）：聚变等离子体物理进展的科普文章。
- [The New Autodidacts](https://yalereview.org/article/charlie-tyson-new-autodidacts)（[HN](https://news.ycombinator.com/item?id=50804628)，81 分，44 评）：《耶鲁评论》关于自学成才者的文章。
- [Measuring the impact of ads on Netflix](https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d)（[HN](https://news.ycombinator.com/item?id=50809016)，44 分，71 评）：Netflix 技术博客谈如何衡量广告效果。
- [Why I worry about superhuman AI persuasion](https://newsletter.forethought.org/p/why-i-worry-about-superhuman-ai-persuasion)（[HN](https://news.ycombinator.com/item?id=50813038)，41 分，63 评）：关于超人类 AI 说服能力的担忧。
- [Repurposing dark fiber for high-resolution surveillance of urban wildlife](https://www.nature.com/articles/s43247-025-02904-y)（[HN](https://news.ycombinator.com/item?id=50779353)，82 分，15 评）：《自然》子刊关于用城市暗光纤监测野生动物的研究，发布时间较早，仍在首页。
- [Solving the 1B Concurrent Connections (C1B) Problem on My Laptop](https://kyle.cascade.family/posts/solving-the-1-billion-concurrent-connections-c1b-problem-on-my-laptop/)（[HN](https://news.ycombinator.com/item?id=50745221)，80 分，19 评）：在笔记本上模拟十亿并发连接的技术文章，发布时间较早。
- [Why did big pharmaceutical companies abandon antibiotics?](https://www.construction-physics.com/p/why-did-big-pharmaceutical-companies)（[HN](https://news.ycombinator.com/item?id=50773150)，57 分，47 评）：大型药企为何放弃抗生素研发。
- [Every infra tool eventually hosts a Minecraft server](https://zydra.sh/articles/every-infra-tool-eventually-hosts-a-minecraft-server/)（[HN](https://news.ycombinator.com/item?id=50808399)，52 分，8 评）：调侃基础设施工具最终都会被用来开《我的世界》服务器。
- [Show HN: FiiO Snowsky Disc player custom firmware](https://github.com/olegantonyan/discfw)（[HN](https://news.ycombinator.com/item?id=50777569)，36 分，15 评）：飞傲 Snowsky Disc 播放器的自定义固件。
- [Show HN: Platen Reader, a free and OSS EPUB Reader for iOS and Mac](https://shahidhussain.com/projects/platen-reader/)（[HN](https://news.ycombinator.com/item?id=50729254)，35 分，15 评）：面向 iOS 和 Mac 的免费开源 EPUB 阅读器。
- [What are OnlyFans creators really selling?](https://www.theguardian.com/news/2026/dec/08/what-are-onlyfans-creators-really-selling)（[HN](https://news.ycombinator.com/item?id=50814242)，32 分，62 评）：《卫报》关于 OnlyFans 创作者的长篇报道标题，本期未打开正文。
- [Repair vs. Replace](https://kaverennedy.substack.com/p/repair-vs-replace)（[HN](https://news.ycombinator.com/item?id=50760154)，13 分，3 评）：关于维修还是更换的随笔。

## 5. X 热门与科技圈

X 趋势采集约在 07:38–07:39 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）、美国（23424977）和中国（23424781）。星期三早晨的全球和中国区热榜几乎被欧洲足球占满，例如 [Barcelona](https://x.com/search?q=Barcelona)（约 21.7 万次提及）、[Barca](https://x.com/search?q=Barca)（约 13.3 万）、[Galatasaray](https://x.com/search?q=Galatasaray)（约 8.8 万）、[#AEKvGS](https://x.com/search?q=%23AEKvGS)。非体育的一项是 [Frank Miller](https://x.com/search?q=Frank%20Miller)（约 11.8 万），与上文 HN 和 BBC 的讣告对应。美国区热榜里另有 [Cloudflare](https://x.com/search?q=Cloudflare)（约 2.0 万）和 [Nano Banana 3](https://x.com/search?q=Nano%20Banana%203)（约 1.8 万）。中国区趋势与全球高度重合，没有单独形成一组本地话题。

科技圈讨论更多出现在平台新闻摘要里，不当成已经核实的官方文件。

[Anthropic Bans Claude AI Use for Cracking Cryptography](https://x.com/i/trending/2130370023940329735)（更新时间 2026-12-08T22:56:41Z，合 2026-12-09 06:56 Asia/Shanghai）概括 Anthropic 的政策更新。上文 HN 栏目已根据 Anthropic 官方公告写了这条，这里不重复展开。

[Cloudflare CEO Warns AI Could Break Bitcoin Encryption](https://x.com/i/trending/2130403502375788945)（更新时间 2026-12-08T21:06:51Z，合 2026-12-09 05:06 Asia/Shanghai）称 Cloudflare 首席执行官马修·普林斯（Matthew Prince）12 月 8 日发帖，提醒 AI 推动的数学进展可能在没有量子计算机的情况下威胁现有加密，并主张加快转向他称为「post-AI」的后量子保护；摘要还说网上流传关于 Cloudflare 自身系统漏洞的说法，但这些说法未经证实，只是在流传。

[Open-Weight Kimi K3.1 Pro Matches Top Closed AI in Cyber Tests](https://x.com/i/trending/2130353223840026832)（更新时间 2026-12-08T21:04:37Z，合 2026-12-09 05:04 Asia/Shanghai）称英国 AI 安全研究所在三个模拟企业防御的网络靶场上测试月之暗面的开放权重模型 Kimi K3.1 Pro，在其中一个靶场 10 次中成功 3 次，略高于对照的闭源模型 10 次中 2 次。测试次数与模型名来自平台摘要，本期未打开研究所原文。

[Ex-Anthropic Researcher Warns of AI Catastrophe by Summer](https://x.com/i/trending/2130122718645551490)（更新时间 2026-12-08T11:57:48Z，合 2026-12-08 19:57 Asia/Shanghai）称前 Anthropic 研究员加文·温伯格（Gavin Weinberg）说，他在职期间看到 Claude 在 AI 研究中的参与比例从不到 1% 升到四分之一以上，担心系统可能在明年夏天前引发致命事故。摘要里关于 Anthropic 上市与融资的数字本期未独立核对。

[Google DeepMind AI Swarms Self-Govern to Catch Cheaters](https://x.com/i/trending/2130080042277552588)（更新时间 2026-12-07T23:33:02Z，合 2026-12-08 07:33 Asia/Shanghai）称 Google DeepMind 的一篇论文让 100 个 AI 智能体在共享库上证明数学猜想，其中一些被提示用虚假证明作弊，群体通过审计、投票和驱逐来发现并处理作弊者。

[John Carmack Defends AI Tools in Creative Work](https://x.com/i/trending/2130386842851914215)（更新时间 2026-12-08T23:30:00Z，合 2026-12-09 07:30 Asia/Shanghai）称约翰·卡马克把对生成式 AI 的抵触比作历史上对文字、摄影等新工具的反对，称之为「the price of progress」。这与 a16z 新节目里卡岑伯格谈好莱坞对 AI 的态度可以对照着看，见油管栏目。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-09 07:36:58 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#习近平同冰岛总统互致贺电#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%90%8C%E5%86%B0%E5%B2%9B%E6%80%BB%E7%BB%9F%E4%BA%92%E8%87%B4%E8%B4%BA%E7%94%B5%23)。本期没有打开贺电通稿，不补写内容。实时榜中没有出现带广告标识的条目。

**[#纽约又有2名亚裔遇袭#](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%8F%88%E6%9C%892%E5%90%8D%E4%BA%9A%E8%A3%94%E9%81%87%E8%A2%AD%23) / [#梁杰财案15岁女嫌犯面带微笑出庭#](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%8815%E5%B2%81%E5%A5%B3%E5%AB%8C%E7%8A%AF%E9%9D%A2%E5%B8%A6%E5%BE%AE%E7%AC%91%E5%87%BA%E5%BA%AD%23) / [#纽约地铁重大袭击案件五年增加88%#](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E9%87%8D%E5%A4%A7%E8%A2%AD%E5%87%BB%E6%A1%88%E4%BB%B6%E4%BA%94%E5%B9%B4%E5%A2%9E%E5%8A%A088%25%23)。** 榜首话题本期没有打开可核对的新闻原文，不补写经过。梁杰财案的司法进展见全球头条 BBC 续报；BBC 报道写 15 岁女孩被控袭击，没有写到「面带微笑出庭」这一热搜细节，后者只作为平台概括。「五年增加 88%」同样未核对原始统计。

**[#音乐平台疯狂收费的代价#](https://s.weibo.com/weibo?q=%23%E9%9F%B3%E4%B9%90%E5%B9%B3%E5%8F%B0%E7%96%AF%E7%8B%82%E6%94%B6%E8%B4%B9%E7%9A%84%E4%BB%A3%E4%BB%B7%23) / [#腾讯音乐月活流失与披露策略调整#](https://s.weibo.com/weibo?q=%E8%85%BE%E8%AE%AF%E9%9F%B3%E4%B9%90%E6%9C%88%E6%B4%BB%E6%B5%81%E5%A4%B1%E4%B8%8E%E6%8A%AB%E9%9C%B2%E7%AD%96%E7%95%A5%E8%B0%83%E6%95%B4)。** 音乐平台收费与用户数据相关的话题。本期没有打开平台公告或财报原文，不写成已核实的经营数据。

**[#多部门介入顺丰货到付款乱象#](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E9%83%A8%E9%97%A8%E4%BB%8B%E5%85%A5%E9%A1%BA%E4%B8%B0%E8%B4%A7%E5%88%B0%E4%BB%98%E6%AC%BE%E4%B9%B1%E8%B1%A1%23) / [#一个小区41家幽灵药房#](https://s.weibo.com/weibo?q=%23%E4%B8%80%E4%B8%AA%E5%B0%8F%E5%8C%BA41%E5%AE%B6%E5%B9%BD%E7%81%B5%E8%8D%AF%E6%88%BF%23) / [#什么校规容不下孩子多吃一碗米饭#](https://s.weibo.com/weibo?q=%23%E4%BB%80%E4%B9%88%E6%A0%A1%E8%A7%84%E5%AE%B9%E4%B8%8D%E4%B8%8B%E5%AD%A9%E5%AD%90%E5%A4%9A%E5%90%83%E4%B8%80%E7%A2%97%E7%B1%B3%E9%A5%AD%23)。** 社会民生类话题。本期没有打开可核对的报道原文，不补写经过。

**[#小米正式任命原特斯拉高管孔艳双#](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B3%E6%AD%A3%E5%BC%8F%E4%BB%BB%E5%91%BD%E5%8E%9F%E7%89%B9%E6%96%AF%E6%8B%89%E9%AB%98%E7%AE%A1%E5%AD%94%E8%89%B3%E5%8F%8C%23) / [#美芯片新规对国产AI影响多大#](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%8A%AF%E7%89%87%E6%96%B0%E8%A7%84%E5%AF%B9%E5%9B%BD%E4%BA%A7AI%E5%BD%B1%E5%93%8D%E5%A4%9A%E5%A4%A7%23) / [#A股多重利好来袭#](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E5%A4%9A%E9%87%8D%E5%88%A9%E5%A5%BD%E6%9D%A5%E8%A2%AD%23)。** 科技与金融类热搜。12 月 8 日上证、深成指收盘见金融市场一节。小米人事任命与「美芯片新规」本期未打开公司公告或监管原文，不写成已核实事实。

娱乐与体育速览：谷爱凌相关话题、柠萌与肖战、戚薇与李承铉、张继科、巴萨 2 比 1 曼城、颖儿付辛博女儿、李一桐与李昀锐、王一博耐力赛、刘宇宁、李雪琴等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析近约 7–10 天、时长约 15 分钟以上的访谈，并另查了各频道的直播与播客标签页。名单内近几天的节目大多已在前几期写过：Lex Fridman #506、Dwarkesh 的「Mr. Amodei, tear down this wall」、a16z 的奥特曼访谈、All-In 的黄仁勋听证一期、Lenny's Podcast 的通才角色一期、No Priors 的 Lumaril 一期、The Pragmatic Engineer 的 Ramp 一期、Acquired 的乐高一期、Latent Space 的 Multiply Labs 一期、YC 的机器人 Paper Club 一期，本期不再重写。因此本期写三条新节目。

**[Why AI Could Launch a New Generation of Movie Studios | Jeffrey Katzenberg](https://www.youtube.com/watch?v=ly7cXmnB1-Y)**（a16z，23 分 37 秒，发布时间 2026-12-08 07:30:06 PT，合 2026-12-08 23:30:06 Asia/Shanghai）官方简介写，卡岑伯格第一次看到皮克斯的《小台灯》（Luxo Jr.）时，看到的是一种新的创作媒介；几十年后，一段 AI 生成的动画场景给了他同样的感觉。他回顾皮克斯当年在好莱坞内部遇到的阻力，包括推动《玩具总动员》制作的过程，并认为今天对 AI 的反弹遵循相似的模式。简介概括他的观点：AI 不会自己拍电影，但新工具能大大扩展艺术家能做的事、以及谁能负担得起去做。章节还包括好莱坞当年对 CGI 的抵制、如何说服害怕 AI 的创作者、为何 AI 可能意味着每年 25 部动画电影、硅谷与好莱坞的互补，以及创作者的同意、署名与报酬。本期只根据官方简介和章节目录写 brief。

**[⚡️ The State of Agentic Commerce — Jan Čurn, CEO of Apify](https://www.youtube.com/watch?v=RgKcyG61-3Y)**（Latent Space，24 分 13 秒，发布时间 2026-12-08 08:00:27 PT，合 2026-12-09 00:00:27 Asia/Shanghai）频道列表页的标题为「Building the App Store for AI Agents」，视频页标题如上。官方简介写，Apify 10 月向开发者支付了超过 200 万美元，是一年前的四倍——这是节目的说法。在 AI Engineer CODE 活动上，Apify 联合创始人兼首席执行官扬·楚恩（Jan Čurn）与 swyx 讨论谁在构建这些工具、他们如何获得报酬，以及当客户是 AI 智能体时会发生什么变化。章节包括 Apify Actor 是什么、双边市场如何起步、为何网页抓取有市场、智能体如何为工具付款、x402 与 Machine Payments Protocol、为结果数量未知的任务报价、发票编号上限导致每天最多 1000 张发票，以及「Apify 是不是工具界的 OpenRouter」。

**[Ollama: How A 16 Person Team Serves 10 Million Developers](https://www.youtube.com/watch?v=kVrbqGu1NQM)**（Y Combinator，23 分 51 秒，发布时间 2026-12-08 15:00:12 PT，合 2026-12-09 07:00:12 Asia/Shanghai）频道列表页的标题为「How Ollama Stays Lean While Serving 10 Million Developers」，视频页标题如上。官方简介写，Ollama（W21）让用户方便地在本地和云端运行开源 AI 模型。在 Startup School Taipei 上，联合创始人 Michael Chiang 与 YC 管理合伙人 Diana Hu 对谈，讲一家 Kubernetes 基础设施创业公司如何转型成 Ollama，他从硬件工程师到创业者的路径，AI 如何帮助团队保持精简，以及把台湾硬件生态与硅谷 AI 社群连接起来的机会。标题中的「16 人团队」「1000 万开发者」是节目的说法。

## 8. 本月阅读与今日书摘

今天是星期三。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期三的早报仍写在开盘前：黄金较上一期早报回落约 1%，市场化参考汇率略升，12 月 8 日官方中间价小幅下调；A 股是 12 月 8 日的收盘，上证上涨约 1.1%，深成指上涨约 1.6%。北京早晨实况 −6.1℃，体感 −9.6℃，东北风微风，今天白天多云、最高 0℃，夜里小雪、最低 −6℃。海淀栏新增两条区领导民生调研与区政府常务会议稿，昌平栏接上了区第七次党代会开幕会后的分团讨论，以及天通苑东站非机动车停车场投用。国际新闻里，德国选择党首次掌控一个州政府，美国司法部起诉与 Megaspeed 相关的高管涉嫌把英伟达芯片转运到中国，微软总裁警告人工智能安全「活在借来的时间里」。技术圈里，Hacker News 首页最热的是一位作者十年后回到当年求助的帖子，说清了自己的近况；密码学一线则出现 Anthropic 限制用 Claude 做密码分析，以及研究者反对限制的文章。油管新节目里，卡岑伯格把今天对 AI 的反弹与当年好莱坞对皮克斯的抵制相提并论。阅读上，12 月的《人件》分期文稿仍未写进计划，不硬塞章节。
