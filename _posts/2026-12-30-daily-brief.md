---
layout: post
title: "早报 · 2026-12-30"
date: 2026-12-30 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-30 07:33:31 Asia/Shanghai (UTC+8)"
permalink: /2026/12/30/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 30 日（星期三）的定时早报。金融市场、北京市区天气、国际 RSS、Hacker News、微博热搜、海淀区和昌平区本地新闻列表以及油管频道页首次采集约在 2026-12-30 07:29 至 07:30 Asia/Shanghai（UTC+8）；金融和天气于 07:33 刷新，本期采用刷新后的读数。X 热榜和平台新闻摘要读取于 07:32。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。写稿时仍在 09:15 中间价和 09:30 开盘之前：上证指数与深证成指采用最近一个交易日 12 月 29 日（星期二）的收盘价；人民币中间价采用 12 月 29 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报（2026-12-29）的同源读数计算。人民币中间价与 A 股的变化栏以官方口径为主。今天是星期三早上，当日官方中间价尚未公布，A 股尚未开盘，数值栏采用最近一次已公布的官方读数。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,543.93 美元/盎司 | 较上一期早报（2026-12-29 07:46:47 Asia/Shanghai）−59.87（约 −1.66%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3543.929932，报价单位为美元/盎司。上一期早报入库的同源读数为 3603.800049。接口更新时间为 2026-12-30 07:33:24 Asia/Shanghai。07:29 首次采集时为 3,545.08（3545.080078），本期采用 07:33 刷新读数。 | 采集 2026-12-30 07:33 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7002 | 较上一发布日（2026-12-28）的 6.7017 下调 0.0015 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 29 日（星期二），即上一发布日的官方中间价；采集时尚未到 09:15，今天 12 月 30 日的中间价尚未公布。同批返回的再上一发布日 2026-12-25 为 6.7004。上一期早报采用的是 12 月 28 日的 6.7017。 | 采集 2026-12-30 07:33 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.691605 | 较上一期早报（2026-12-29 07:46:47 Asia/Shanghai）+0.005902（约 +0.088%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径。接口更新时间为 2026-12-29 08:02:31 Asia/Shanghai；预计下次更新为 2026-12-30 08:35:41 Asia/Shanghai，采集时尚未到达。上一期早报入库的市场化参考汇率为 6.685703。首次采集与刷新读数相同。 | 采集 2026-12-30 07:33 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,562.50 | 较 12 月 28 日收盘 3,553.67 +8.83（+0.25%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001)返回 12 月 29 日（星期二）收盘价，开盘 3,554.26，最高 3,568.85，最低 3,547.26，行情时间戳 20261229161427（2026-12-29 16:14:27 Asia/Shanghai）。采集时今天尚未开盘，本期采用上一交易日收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001)为 3562.5017、8.8320、0.25%，东方财富为 3,562.50、0.25%，一致。 | 采集 2026-12-30 07:33 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,317.81 | 较 12 月 28 日收盘 10,274.88 +42.93（+0.42%） | 同一组腾讯财经接口返回 12 月 29 日（星期二）收盘价，开盘 10,290.12，最高 10,388.24，最低 10,236.56，行情时间戳 20261229161421（2026-12-29 16:14:21 Asia/Shanghai）。采集时今天尚未开盘，本期采用上一交易日收盘价。新浪财经为 10317.81、42.928、0.42%，东方财富为 10,317.81、0.42%，一致。 | 采集 2026-12-30 07:33 Asia/Shanghai (UTC+8) |

黄金读数较上一期早报下降 59.87 美元/盎司，约 1.66%。市场化参考汇率较上一期早报上升 0.005902，而 12 月 29 日官方中间价较 12 月 28 日下调 0.0015，两者口径不同，不宜直接比较。12 月 29 日 A 股收盘反弹，上证指数上涨 0.25%，深证成指上涨 0.42%。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；[主接口](https://weather.cma.cn/api/weather/view?stationid=54511) 两次采集均成功，本期数值取 07:33 刷新结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，日预报对象也没有给出全天降水量字段。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/30 07:20 Asia/Shanghai）：气温 -4.3℃，体感 -7.2℃，东北风、微风、风速 0.7 米/秒，湿度 62%，气压 1016.0 百帕，降水量 0.0。采集时间为 2026-12-30 07:33:30 Asia/Shanghai (UTC+8)。07:29 首次采集时（源站 lastUpdate 为 2026/12/30 07:15 Asia/Shanghai）气温 -4.1℃，体感 -7.2℃，湿度 62%。

**预警：** 接口预警列表为空。

**今日（12 月 30 日，星期三）预报：** 白天多云，最高 4℃，西北风微风；夜间多云，最低 -4℃，北风3～4级。

**未来 2–3 天展望：**

- 12 月 31 日：白天晴，最高 -3℃，北风3～4级；夜间晴，最低 -12℃，西南风微风。
- 2027 年 1 月 1 日：白天晴，最高 -1℃，西南风微风；夜间多云，最低 -8℃，北风微风。
- 2027 年 1 月 2 日：白天晴，最高 1℃，西南风微风；夜间晴，最低 -7℃，西南风微风。

早晨实况 -4.3℃，比上一期早报早晨的 −0.7℃ 低。今天多云，夜间北风 3～4 级。12 月 31 日白天最高气温降至 -3℃，夜间最低 -12℃；上一期早报当天对 12 月 31 日夜间的预报最低气温为 −10℃。元旦和 1 月 2 日白天均为晴，最高气温略有回升。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重，以下报道均打开原文核对了事实和所属区域。海淀区政府网站的主要新闻列表采集时最新仍是 12 月 28 日已写过的报道，12 月 29 日新增的是两则一般公示；因此海淀区本期从央广网转载稿、北京海淀官方网易号和北京商报转载稿中选取 3 条 12 月 29 日的报道。昌平区选取 5 条。

#### 海淀区

**[2026年度北京海淀区网络传播发展大会举办](https://news.qq.com/rain/a/20261229A0CNDM00)**（央广网，腾讯新闻转载，2026-12-29 15:15）12 月 29 日，「E见海淀 AI上创作」2026 年度北京海淀区网络传播发展大会在众智园举办，300 余人参加。大会由海淀区委网信办主办，现场联合清华大学研究团队发布《AI时代网络传播发展报告》，可灵AI、腾讯、点众科技等属地企业参与交流。大会还发布了「发现美好海淀」全球内容共创计划。

**[海淀·上新｜书法+美术+摄影+篆刻！这场艺术展免费开放至——](https://www.163.com/dy/article/LFBOSU9305340G59.html)**（北京海淀官方网易号，2026-12-29 22:50）12 月 29 日的「海淀·上新」新闻发布会介绍，「遇见·大美海淀」艺术展已在海淀区三山五园文化艺术中心开展，展期至 2027 年 4 月 4 日，免费开放、无需预约。展览汇集书法、美术、摄影、篆刻四个门类共 128 件作品。

**[北京海淀：免费冰雪体验券“上新”！第二批拟于1月1日发放](https://finance.sina.com.cn/jjxw/2026-12-29/doc-inkfuvve9835448.shtml)**（北京商报，新浪财经转载，2026-12-29）海淀区第二批免费冰雪体验券拟于 2027 年 1 月 1 日发放，符合条件的市民可关注「海淀体育」公众号申领。新一批增加了圆明园雪场、紫竹院公园雪场、凤凰岭景区等商家。同日，海淀欢乐冰雪季启动仪式将在圆明园公园雪场举办。

#### 昌平区

**[场景牵线、供需聚力，“向新而行”AI+机器人场景推介及供需对接会成功举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122817095188989/index.html)**（北京昌平APP，2026-12-28）12 月 26 日，「向新而行」AI+机器人场景推介及供需对接会在昌平举办。会上揭牌成立「昌发展AI加速中心创智回廊·OPC社区」，昌发展集团与 5 家企业签订园区入驻协议；龙泽园街道智慧街区智能化改造项目也同步签约。活动设有政策解读、机器人应用场景需求推介和示范项目展示等环节。

**[把工作站建到产业一线 让企业来“出题”](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122817062790371/index.html)**（北京昌平APP，2026-12-28）12 月 25 日，华北电力大学昌平校区举行第二批技术转移转化工作站授牌仪式暨新型电力系统项目路演。47 家能源电力企业成为第二批共建单位，与首批合计 87 家；13 个新型电力系统创新项目在会上路演。这些工作站实行五年合作周期和年度考核。

**[科技赋能草莓绿色健康生产 我区探索功能性草莓栽培新技术](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122817071211696/index.html)**（北京昌平APP，2026-12-28）昌平区农业技术推广站依托北京市乡村振兴农业科技项目，开展功能性草莓绿色栽培示范。报道介绍的措施包括施用功能性肥料和促生菌剂、使用生物制剂与天敌昆虫防治病虫害，以及试验施用硒、锌肥，以增强草莓抗低温能力并改善风味。

**[中关村（昌平）智能眼科医工产业园成果汇报暨中国眼健康产业园联盟会议举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122810590660911/index.html)**（北京昌平APP，2026-12-28）12 月 26 日，中关村（昌平）智能眼科医工产业园成果汇报暨中国眼健康产业园联盟会议在国际医疗器械城举办。与会者交流了眼科特色产业园建设、视觉脑机接口的临床转化等议题，多家医疗机构、企业和产业园区现场签约。

**[党建引领聚邻里 楼顶花园嘉年华举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122914540449823/index.html)**（北京昌平APP，2026-12-29）近日，天通苑南街道天通苑第五社区在改造升级后的西单楼顶花园举办邻里嘉年华。养老驿站等十余家共建单位提供助餐和养老服务咨询、反诈科普、健康咨询等服务，现场还有亲子跳蚤市场和文艺表演。

## 3. 全球头条

《卫报》RSS 用 curl 请求时返回 403，改用其他抓取方式读取订阅源后成功，本期列入；《卫报》和《纽约时报》正文页用 curl 请求仍返回 403，相关条目根据订阅源摘要改写。BBC 中文 RSS 返回繁体版，标题保留繁体原文。路透社返回 401，美联社世界新闻页返回 403，本期均不列入。

**续报：[US defends attack on Cuba after fierce criticism from China and Russia at emergency UN meeting](https://www.bbc.co.uk/news/articles/cm4gg0p7ljnyo)**（BBC，发布 2026-12-30 03:53 Asia/Shanghai，更新 2026-12-30 04:40 Asia/Shanghai）联合国安理会召开紧急会议，中国和俄罗斯批评美国打击古巴。美国代表迈克·华尔兹为袭击辩护，称目的是保护美国领土和国际航道。《纽约时报》RSS 摘要 [Congress Plans to Vote Next Week on Halting Military Action in Cuba](https://www.nytimes.com/2026/12/29/world/americas/congress-military-action-cuba.html) 说，民主党人计划提出决议，终止在古巴的军事行动；另一条摘要 [Several Cuban Activists Arrested After U.S. Strike](https://www.nytimes.com/2026/12/29/world/americas/cuba-activists-arrested.html) 说，人权监测者称古巴本周逮捕了五人。《卫报》RSS 摘要 [Burnham says UK ‘can’t support’ Trump’s strikes on Cuba as ministers urge de-escalation](https://www.theguardian.com/politics/2026/dec/29/uk-us-cuba-strike-ed-miliband) 说，英国首相伯纳姆表示英国不能支持美国的打击，但没有谴责这次行动。

**续报：[Finland's president tells BBC how Putin apologised for downed Russian missile](https://www.bbc.co.uk/news/videos/c64gg0w0x2j3o)**（BBC，RSS 时间 2026-12-30 00:44 Asia/Shanghai）芬兰总统斯图布接受 BBC 采访时说，普京为上周进入芬兰领空的一枚巡航导弹道了歉，称那是一次不会再发生的故障。芬兰上周宣布，12 月 23 日击落了一个被认为是俄罗斯 Kh-101 巡航导弹的物体。斯图布表示，俄罗斯作出这样的道歉相当少见。

**续报：[UN warns of 'alarming' reports from Sudan as fears rise over cross-border conflict](https://www.bbc.co.uk/news/articles/cqkggny12j9ro)**（BBC，发布 2026-12-29 13:11 Asia/Shanghai，更新 2026-12-29 19:22 Asia/Shanghai）联合国负责人道主义事务的汤姆·弗莱彻表示，联合国收到令人担忧的报告，称苏丹东部靠近埃塞俄比亚边境的加达里夫州有平民伤亡，数千人逃离战事。苏丹军方称正在与从埃塞俄比亚进入苏丹的快速支援部队交战；埃塞俄比亚否认支持该部队。

**[Eleven-year-old becomes Mongolia's top Buddhist leader](https://www.bbc.co.uk/news/articles/cm0rrz0pxwe2o)**（BBC，发布 2026-12-30 01:54 Asia/Shanghai）一名在美国出生、现年 11 岁的男孩，在蒙古首都乌兰巴托的一座寺院举行仪式，成为第十世哲布尊丹巴呼图克图，即蒙古最高级别的佛教领袖。达赖喇嘛于 2023 年公开确认了他的身份；BBC 报道，中国方面周二敦促蒙古尊重中方立场、抵制干涉。

**[Four dead after storms in US northeast as West Coast braces for more severe weather](https://www.bbc.co.uk/news/articles/cmeqqj05qlj4o)**（BBC，发布 2026-12-30 01:09 Asia/Shanghai，更新 2026-12-30 06:06 Asia/Shanghai）一场强烈的东北风暴袭击美国东海岸，BBC 报道至少四人死亡，均由树木倒下造成，该地区超过 60 万用户停电。弗吉尼亚州宣布进入紧急状态。美国国家气象局预计，西海岸也将在年底前迎来新的风暴。

**[Ukrainian pilot among four killed in plane crash near Nigerian airport](https://www.bbc.co.uk/news/articles/cw200dg3jmzyo)**（BBC，发布 2026-12-29 15:58 Asia/Shanghai，更新 2026-12-29 21:52 Asia/Shanghai）尼日利亚 XEJet 航空公司一架从阿布贾飞往奥韦里的飞机，周一在接近机场时坠毁。机上有五名机组人员，原本准备到奥韦里接载乘客。航空部长说四人遇难，其中包括一名乌克兰飞行员，副驾驶是唯一生还者。

**[Hawaii volcano breaks record with 59th eruption since 2024](https://www.bbc.co.uk/news/videos/cjy55nglq72vo)**（BBC，RSS 时间 2026-12-30 01:48 Asia/Shanghai）夏威夷大岛的基拉韦厄火山 12 月 28 日发生自 2024 年以来的第 59 次喷发，熔岩喷泉高达 198 米。据 BBC，夏威夷火山国家公园称此次喷发刷新了熔岩峰值喷出速率纪录，美国地质调查局记录到每秒近 1,600 立方米。

**[Dozens Killed in Saudi Strikes on Red Sea Port City in Yemen, Houthis Say](https://www.nytimes.com/2026/12/29/world/middleeast/saudi-strikes-mokha-yemen-houthis.html)**（《纽约时报》，RSS 时间 2026-12-30 00:47 Asia/Shanghai）据 RSS 摘要，胡塞武装称沙特阿拉伯对也门红海港口城市穆哈的袭击造成数十人死亡；报道刊出时沙特方面尚未回应这一说法。几个月前，也门政府在沙特支持下开始行动，试图从胡塞武装手中夺回该城。

**[音樂劇《漢密爾頓》中國巡演未獲批，談推翻專制成禁忌？](https://www.bbc.com/zhongwen/articles/c3lyyde0qg17o/trad)**（BBC 中文，发布 2026-12-29 15:34 Asia/Shanghai）音乐剧《汉密尔顿》剧组宣布，原定 2027 年的北京、上海演出未获批准，香港场次也已取消，当局没有告知原因。剧组 12 月 26 日表示，经中方合作伙伴上海文广演艺集团通知得知，北京和上海尚未发出许可；香港方面则告知档期将改作其他用途。

**[Astronauts restore ISS functionality on third spacewalk to repair station’s cooling system](https://www.theguardian.com/science/2026/dec/29/international-space-station-repairs-spacewalk)**（《卫报》，RSS 时间 2026-12-30 05:03 Asia/Shanghai）据 RSS 摘要，美国宇航员阿尼尔·梅农和加拿大宇航员乔舒亚·库特里克完成了国际空间站冷却系统维修的第三次、也是最后一次太空行走。两人在站外工作了六个半小时，NASA 与加拿大航天局由此完成恢复冷却功能的工作。

**[Witnesses describe ‘war zone-like’ moment jetski ploughed into swimmers at Melbourne beach, killing two](https://www.theguardian.com/australia-news/2026/dec/29/altona-beach-melbourne-jetski-deaths-dallas-man-melton-west-teenage-girl-ntwnfb)**（《卫报》，RSS 时间 2026-12-29 16:56 Asia/Shanghai）据 RSS 摘要，周一，一辆失控的水上摩托艇冲入墨尔本奥尔托纳海滩的游泳人群，造成一名 66 岁男子和一名 16 岁女孩死亡。

**[Trump likely violating constitution with Truth Social posts fed to Wall Street, judge finds](https://www.theguardian.com/us-news/2026/dec/29/trump-judge-truth-social-wall-street)**（《卫报》，RSS 时间 2026-12-30 05:59 Asia/Shanghai）据 RSS 摘要，美国联邦法官 J·保罗·奥特肯周二裁定，特朗普可能违反了宪法：据称华尔街公司每月支付 10 万美元，就能比公众更早看到他在 Truth Social 上发布的、可影响市场的帖子。

**[Australian writer who won multiple literary prizes in his debut year accused of wholesale use of generative AI](https://www.theguardian.com/technology/2026/dec/30/australian-writer-who-won-multiple-literary-prizes-in-his-debut-year-accused-of-wholesale-use-of-generative-ai)**（《卫报》，RSS 时间 2026-12-30 06:09 Asia/Shanghai）据 RSS 摘要，2026 年至少获得八项奖项的澳大利亚作家 Kailum Graves 被指大量使用生成式 AI 创作诗歌和散文并获奖。他否认使用生成式 AI，但部分颁奖机构表示对此深表担忧。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集时间为 2026-12-30 07:29:39 Asia/Shanghai (UTC+8)。本期首页 30 条均未在查重档案中。检查原文链接时，部分页面返回 403、405 或 429，这些条目仍予保留；没有发现已不存在的页面。安全类报道只概述影响和修复情况。

**[Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)**（[HN 讨论](https://news.ycombinator.com/item?id=51104011)，1449 点，737 条评论，提交 2026-12-29 22:16 Asia/Shanghai）Google 披露，2026 年 12 月 24 日和 25 日，一个运行 Gemini 模型的独立云测试环境遭到入侵，攻击者获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 部分版本的代码副本。Google 称已阻止攻击者访问，未发现模型被篡改，也没有迹象表明客户、用户或训练数据被未授权访问，目前正与执法部门合作调查。HN 评论者主要追问，Google 所说的「代码」是否包括模型权重。

**[Europe's Electricity, Live](https://380kv.eu/)**（[HN 讨论](https://news.ycombinator.com/item?id=51106419)，521 点，217 条评论，提交 2026-12-30 00:56 Asia/Shanghai）380kv.eu 按国家提供欧洲电力实时地图，展示电力在哪里产生、输送到哪里。目前荷兰、比利时、德国、法国、西班牙等多个国家已有实时页面，另有一些国家处于预览阶段或尚未上线。网站声明自己是独立项目，与任何电网运营商无关。HN 有评论称赞这一项目，也有人指出西班牙页面没有显示巴利阿里群岛。

**[A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation)**（[HN 讨论](https://news.ycombinator.com/item?id=51109070)，513 点，181 条评论，提交 2026-12-30 04:01 Asia/Shanghai）安全公司 Wakefield 公布了 glibc 中的本地提权漏洞 CVE-2026-136270。据其页面介绍，在大多数 Linux 系统上，普通用户可借此获得 root 权限；glibc 已于 2026 年 12 月 8 日修复，但研究人员称多数系统仍未更新。该团队在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上验证了这一问题。本期不转述具体利用过程。

**[Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin)**（[HN 讨论](https://news.ycombinator.com/item?id=51105330)，415 点，110 条评论，提交 2026-12-29 23:45 Asia/Shanghai）Simeron Technologies 开源了 Marlin，这是面向循环语言模型的 PyTorch 库、评测套件和开放权重模型系列，项目称其循环 KV 记忆机制不增加额外参数。项目方称，基于 Qwen3.5-4B 训练的 Marlin-4B 经 4 位量化后大小为 2.6 GB，在 Apple M4 Max 上每秒生成 114.9 个 token，六项考试平均成绩为 66.0%。这些性能数据来自项目方自己的评测。

**[Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis](https://github.com/constantterm/gln)**（[HN 讨论](https://news.ycombinator.com/item?id=51102377)，277 点，194 条评论，提交 2026-12-29 19:58 Asia/Shanghai）一个匿名 GitHub 仓库发布了 Lean 形式化内容，声称涉及数域上一般线性群的朗兰兹互反律、拉马努金猜想、广义黎曼猜想等多项数学结果。HN 评论者对结果的重要性表示惊讶，也有人询问这些证明是由人还是 AI 完成的；其正确性和影响仍有待进一步核查。

**[Small, quirky, needy: building language models from scratch \[video\]](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch)**（[HN 讨论](https://news.ycombinator.com/item?id=51106023)，224 点，24 条评论，提交 2026-12-30 00:30 Asia/Shanghai）这是第 40 届混沌通信大会上 Aurelie Herbelot 的演讲。她认为，语言本身是分散而多样的，而企业开发的大语言模型把集体数据汇集起来，形成单一的语言行为模拟。演讲提出共同构建更像个人的小型语言模型，并介绍一个用自制数据从零训练微型聊天机器人的框架。

**[Ask HN: Best short but information dense books?](https://news.ycombinator.com/item?id=51109767)**（[HN 讨论](https://news.ycombinator.com/item?id=51109767)，173 点，125 条评论，提交 2026-12-30 04:50 Asia/Shanghai）提问者以约 150 页、图示丰富的《The Machinery of Life》为例，征集篇幅短、信息密度高但又不是教科书的书。讨论中推荐了蒂莫西·斯奈德的《On Tyranny》和《小王子》等作品。

**[The First Collisions for MD5 + SHA-1 and MD5 + SHA-0](https://github.com/kpdyer/dualcoll)**（[HN 讨论](https://news.ycombinator.com/item?id=51107070)，123 点，13 条评论，提交 2026-12-30 01:38 Asia/Shanghai）研究者发布了能同时在 MD5 和 SHA-1、以及 MD5 和 SHA-0 下产生碰撞的消息对，并称据其所知这是这些哈希组合首次公开的同时碰撞。MD5 与 SHA-1 曾被旧版 TLS 协议组合使用。这一结果进一步说明，把两种已经不安全的旧哈希算法组合起来，并不能恢复其安全性。

**[We have forgotten that privacy is a means, not a goal \[video\]](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal)**（[HN 讨论](https://news.ycombinator.com/item?id=51108394)，116 点，46 条评论，提交 2026-12-30 03:14 Asia/Shanghai）Carmela Troncoso 在混沌通信大会上讨论隐私增强技术。她指出，这类技术已被广泛部署，但一些部署并没有实现早期设计的核心目标，即保护个人并帮助他们应对权力不对等，例如保留定向广告商业模式的隐私保护广告。HN 讨论围绕隐私究竟是手段还是目的展开。

**[ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9)**（[HN 讨论](https://news.ycombinator.com/item?id=51109304)，114 点，20 条评论，提交 2026-12-30 04:17 Asia/Shanghai）oss-security 邮件列表披露了 Linux IP/TCP 协议栈漏洞 CVE-2026-157840，代号 ConfusedTCP。报告称，未经认证的远程攻击者可触发内核内存错误；在生产环境条件下实现了远程内核崩溃，在实验条件下实现了远程代码执行。报告列出已修复版本包括 7.4、7.3.11 和 6.18.71，并称截至 12 月 29 日，6.12、6.6 和 6.1 稳定分支尚无补丁。

**[Japan engineer behind QR code drew inspiration from Go board games with father](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c)**（[HN 讨论](https://news.ycombinator.com/item?id=51106581)，103 点，6 条评论，提交 2026-12-30 01:06 Asia/Shanghai）《每日新闻》介绍二维码发明者、Denso Wave首席工程师原昌宏。报道说，他小时候与同样是工程师的父亲下围棋，从中受到启发。他 1980 年进入如今的电装公司，最初从事条码阅读器开发，之后创造了二维码。

**[Why is everyone making the same game?](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/)**（[HN 讨论](https://news.ycombinator.com/item?id=51110905)，93 点，27 条评论，提交 2026-12-30 06:09 Asia/Shanghai）Himanshu 在博客中说，最近社交媒体上涌现大量人们用大语言模型制作浏览器游戏的帖子，而且内容彼此相似。他认为一个重要原因是订阅额度的沉没成本：订阅用量不用就会过期，而浏览器游戏很容易用来消耗这些额度。HN 评论者也讨论了模型倾向于生成相似点子的问题。

其余首页条目：

- [1700 rave tapes uploaded to the Internet Archive](https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html)（[HN 讨论](https://news.ycombinator.com/item?id=51104263)，302 点，101 条评论）：原文返回 403；HN 相关讨论提到，互联网档案馆上传了 1700 段 1988 至 1995 年的锐舞音乐磁带录音。
- [EWM – Emacs Wayland Manager](https://codeberg.org/ezemtsov/ewm)（[HN 讨论](https://news.ycombinator.com/item?id=51099258)，84 点，4 条评论）：原文返回 429；从标题和 HN 讨论看，这是一个用 Emacs 实现的 Wayland 窗口管理项目。
- [5.4M Solar Panels](https://tech.marksblogg.com/american-solar-farms-v3.html)（[HN 讨论](https://news.ycombinator.com/item?id=51109261)，60 点，19 条评论）：作者介绍美国本土地面太阳能设施数据集第三版，收录的太阳能电池板超过 540 万块。
- [Troomi: "Military-grade security" for kids, zero-grade security in practice](https://pentester.ca/blog/troomi)（[HN 讨论](https://news.ycombinator.com/item?id=51108351)，60 点，15 条评论）：安全研究者称，面向儿童的 Troomi 手机服务存在严重安全缺陷，可危及儿童隐私；研究者表示早在 2025 年 12 月就已报告。
- [Show HN: Melbourne in 3D, with its real trams, trains and buses moving live](https://melb.now/)（[HN 讨论](https://news.ycombinator.com/item?id=51099219)，48 点，27 条评论）：免费的墨尔本三维实时地图，显示电车、火车和公共汽车的实时运行。
- [The next wave of software innovation will come from removing layers](https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers)（[HN 讨论](https://news.ycombinator.com/item?id=51105149)，42 点，13 条评论）：作者认为，下一波软件创新将来自减少抽象层，而不是继续增加抽象层。
- [Using Merkle trees as a final line of defense and a challenge](https://blog.magnolia-ca.eu/signer/)（[HN 讨论](https://news.ycombinator.com/item?id=51098273)，39 点，0 条评论）：介绍如何用默克尔树证书建立内部安全边界，使证书签发记录只能追加、便于发现异常签发。
- [String operations are evil, pick a better data structure instead](https://boppreh.com/strings)（[HN 讨论](https://news.ycombinator.com/item?id=51110347)，35 点，10 条评论）：作者从解析 CSV、构造 SQL 等例子出发，主张为数据选择更合适的结构，而不是随意拼接和切分字符串。
- [A £6 radar motion sensor that detects people through a closed door](https://shkspr.mobi/blog/2026/12/feeling-the-motion-a-4-in-1-zigbee-sensor-_tze284_gnpflcoq-ts0601/)（[HN 讨论](https://news.ycombinator.com/item?id=51098506)，34 点，7 条评论）：作者试用一款约 6 英镑的 Zigbee 四合一传感器，包含毫米波人体存在、光照、温度和湿度检测。
- [NTP Pool: Overserved and underserved countries](https://news.ntppool.org/2026/12/country-capacity/)（[HN 讨论](https://news.ycombinator.com/item?id=51094921)，30 点，5 条评论）：NTP Pool 分析各国时间服务器容量分布，指出许多国家的服务器容量与请求量不相称。
- [TexFont: A font that typesets LaTeX](https://theblazehen.github.io/texfont/)（[HN 讨论](https://news.ycombinator.com/item?id=51106701)，29 点，7 条评论）：一种字体，可直接在普通文本框中把输入的 LaTeX 排版显示出来，复制时仍得到源代码。
- [Show HN: Windows 3.1 ported to WebAssembly, no emulator or VM](https://john-leitch.github.io/win31.html)（[HN 讨论](https://news.ycombinator.com/item?id=51104864)，27 点，6 条评论）：作者将 Windows 3.1 移植到 WebAssembly，可在浏览器中运行，但仍不够完善。
- [Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX](https://github.com/colombo-77/trapman)（[HN 讨论](https://news.ycombinator.com/item?id=51102137)，19 点，4 条评论）：面向 AI 攻击智能体的防御性蜜罐项目，用模拟网络消耗来访者的时间和资源。
- [How Postgres Gets Developed](https://www.snowflake.com/en/blog/engineering/how-postgres-actually-gets-built/)（[HN 讨论](https://news.ycombinator.com/item?id=51109285)，16 点，1 条评论）：原文返回 403；标题指向 Snowflake 博客上关于 PostgreSQL 开发方式的文章。
- [Building a Statically Typed Shell](https://crowdhailer.me/2026-12-29/statically-typed-shell/)（[HN 讨论](https://news.ycombinator.com/item?id=51103200)，16 点，0 条评论）：作者介绍如何构建具有静态类型和结构化数据的命令行 shell。
- [REMspace founder Michael Raduga's experiments with lucid dreaming](https://missionlocal.org/2026/12/lucid-dreams-silicon-valley-san-francisco-carl-jung/)（[HN 讨论](https://news.ycombinator.com/item?id=51095675)，15 点，3 条评论）：原文返回 403；标题称文章报道 REMspace 创始人 Michael Raduga 的清醒梦实验。
- [Simulation of Gravitation](https://www.wedesoft.de/simulation/2026/12/13/simulation-of-gravitation/)（[HN 讨论](https://news.ycombinator.com/item?id=51109911)，14 点，0 条评论）：作者讨论如何用计算机模拟天体之间的引力作用。
- [Scientists turned fish cells into lasers](https://arstechnica.com/science/2026/12/scientists-turned-fish-cells-into-lasers/)（[HN 讨论](https://news.ycombinator.com/item?id=51098743)，9 点，0 条评论）：原文返回 405；标题称科学家把鱼类细胞变成了激光装置。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要读取于 2026-12-30 07:32:20 Asia/Shanghai (UTC+8)；使用公开连接器读取全球（WOEID 1）、美国（23424977）和日本（23424856）热榜。全球榜首位是 [Draymond](https://x.com/search?q=Draymond)（约 12.6 万条），第二位是 [Everton](https://x.com/search?q=Everton)（约 4.7 万条），还有 [Warriors](https://x.com/search?q=Warriors)、[Anthony Davis](https://x.com/search?q=Anthony%20Davis)、[Leeds](https://x.com/search?q=Leeds) 和 [Benfica](https://x.com/search?q=Benfica) 等体育话题，以及美国参议员 [Schumer](https://x.com/search?q=Schumer)、[Fetterman](https://x.com/search?q=Fetterman)。美国榜同样以篮球和橄榄球话题为主。日本榜有 [休日ダイヤ](https://x.com/search?q=%E4%BC%91%E6%97%A5%E3%83%80%E3%82%A4%E3%83%A4)、[地下鉄記念日](https://x.com/search?q=%E5%9C%B0%E4%B8%8B%E9%89%84%E8%A8%98%E5%BF%B5%E6%97%A5) 和 [コミケ二日目](https://x.com/search?q=%E3%82%B3%E3%83%9F%E3%82%B1%E4%BA%8C%E6%97%A5%E7%9B%AE)（约 8.2 万条）。与上一期相比，全球热榜不再由古巴话题占据前列，转而以体育和娱乐为主。

科技与 AI 圈的讨论更多出现在平台新闻摘要里。X 对这些摘要注明，内容概括自平台帖子，可能会变化，也可能有误。Google Gemini 代码泄露、glibc 和 Linux 内核漏洞已见上文 HN 栏目；澳大利亚获奖作家被指使用 AI 已见全球头条，这里不重复展开。

**[Top AI Leaders to Testify on Safety Before Congress](https://x.com/i/trending/2137940970591412468)**（更新 2026-12-30 05:17 Asia/Shanghai）平台摘要说，埃隆·马斯克、萨姆·奥尔特曼、马克·扎克伯格、桑达尔·皮查伊和达里奥·阿莫迪将于 2027 年 2 月 9 日出席美国众议院能源和商务委员会的 AI 安全听证会。议员计划讨论独立检查、法律责任、暂停模型以及罚款等措施。这将是观察新一届国会如何制定联邦 AI 规则的一个节点。

**[Google Search Console Adds AI Traffic Tracking for Site Owners](https://x.com/i/trending/2137909240828239923)**（更新 2026-12-30 05:18 Asia/Shanghai）平台摘要说，Google 在 12 月初更新了 Search Console，把来自 AI Overviews 和 AI Mode 的点击与展示单独列出，并提供历史数据，让网站所有者能看到 AI 带来的访问。摘要还提到，有博客作者反映传统 Google 流量下降。对内容发布者来说，分开统计有助于判断 AI 搜索究竟带来了多少实际点击。

**[Citrix Confirms Attacker Breached Endpoint Management Cloud Service](https://x.com/i/trending/2137821633297744340)**（更新 2026-12-30 03:14 Asia/Shanghai）平台摘要说，Citrix 确认其云端终端管理服务 Citrix Endpoint Management 遭到入侵，攻击者访问了数据库和备份；Citrix 表示其他产品未受影响。Citrix 要求该云服务的用户更换密钥、重置凭据、替换证书，并检查 12 月 24 日以来的异常活动；本地部署的系统也需要安装补丁。终端管理服务掌握大量企业设备信息，泄露的数据可能被用于钓鱼攻击。

**[ASUS Urges Owners of 239 Older Laptops to Stop Using Them Over Touchpad Flaw](https://x.com/i/trending/2138020107024785492)**（更新 2026-12-30 05:18 Asia/Shanghai）平台摘要说，华硕提醒 239 款笔记本电脑的用户停止使用，这些机型大多产于 2014 至 2018 年，原因是一个已停止维护的组件存在高危漏洞，本地攻击者可借此以系统权限运行代码。华硕提供了临时处理工具，但强调这只是权宜之计。这件事反映出停止维护的旧硬件很难得到长期安全保障。

**[Ohio State Pushes AI into Every Undergraduate Class](https://x.com/i/trending/2137932092595925380)**（更新 2026-12-30 05:02 Asia/Shanghai）平台摘要说，俄亥俄州立大学计划从 2029 届开始，让新生参加融入 AI 内容的研讨课，并在每个专业增加五到六门 AI 核心课程。支持者认为这符合职场需求，批评者担心这会削弱核心教学。与此同时，AI 作弊问题也让校方和师生之间更加紧张。

**[Meta AI Chief's Leaked Audio Calls Humans 'Retards' AI Will Replace](https://x.com/i/trending/2138020105888129488)**（更新 2026-12-30 05:18 Asia/Shanghai）平台摘要转述《纽约时报》获得的一段会议录音：Meta 超级智能实验室负责人 Alexandr Wang 在录音中贬低人类的智力，并称 AI 在创办企业方面肯定会比人类更强。X 用户把这番话与他 11 月底公开发帖警告不要把社会交给超级智能 AI 的立场作对比。本期没有听到原始录音，以上内容来自平台对报道的转述。

## 6. 微博热搜

微博热搜来自 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch)，采集时间为 2026-12-30 07:29:39 Asia/Shanghai (UTC+8)。话题背景主要依据媒体报道核对。

**置顶政务：** [#总书记强调防止新官不理旧账#](https://s.weibo.com/weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%BC%BA%E8%B0%83%E9%98%B2%E6%AD%A2%E6%96%B0%E5%AE%98%E4%B8%8D%E7%90%86%E6%97%A7%E8%B4%A6%23)。[光明网报道](https://politics.gmw.cn/2026-12/29/content_39181038.htm)称，临近年终、今明两年地方陆续换届，习近平在中央经济工作会议上提出，既要防止「新官不理旧账」，也要防止「三把火」乱烧，强调保持工作的稳定性和连续性。

**广告位：** 本次接口返回的 50 条实时榜单中，没有标记为广告的条目。

**自然热搜：**

**[谭秦东去世妻子发讣告](https://s.weibo.com/weibo?q=%E8%B0%AD%E7%A7%A6%E4%B8%9C%E5%8E%BB%E4%B8%96%E5%A6%BB%E5%AD%90%E5%8F%91%E8%AE%A3%E5%91%8A)**（热搜第 6，约 11.5 万）、**[谭秦东曾说当年是被校友举报](https://s.weibo.com/weibo?q=%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%9B%BE%E8%AF%B4%E5%BD%93%E5%B9%B4%E6%98%AF%E8%A2%AB%E6%A0%A1%E5%8F%8B%E4%B8%BE%E6%8A%A5)**（热搜第 4，约 26.2 万）、**[网友疯狂转账致敬谭秦东医生](https://s.weibo.com/weibo?q=%E7%BD%91%E5%8F%8B%E7%96%AF%E7%8B%82%E8%BD%AC%E8%B4%A6%E8%87%B4%E6%95%AC%E8%B0%AD%E7%A7%A6%E4%B8%9C%E5%8C%BB%E7%94%9F)**（热搜第 11，约 11.3 万）：[澎湃新闻转载的界面新闻报道](https://www.thepaper.cn/newsDetail_forward_34809357)说，12 月 29 日谭秦东的妻子发文称，谭秦东因心衰引发多器官衰竭，于 12 月 28 日去世，终年 47 岁。他曾是麻醉医师，是 2018 年「鸿茅药酒事件」的当事人。他去世后，榜上还出现了 [鸿茅药酒巅峰1年卖出1600万瓶](https://s.weibo.com/weibo?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E5%B7%85%E5%B3%B01%E5%B9%B4%E5%8D%96%E5%87%BA1600%E4%B8%87%E7%93%B6)、[鸿茅药酒事件后谭秦东接受精神治疗](https://s.weibo.com/weibo?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E4%BA%8B%E4%BB%B6%E5%90%8E%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%8E%A5%E5%8F%97%E7%B2%BE%E7%A5%9E%E6%B2%BB%E7%96%97)、[鸿茅官方店铺恢复商品链接](https://s.weibo.com/weibo?q=%E9%B8%BF%E8%8C%85%E5%AE%98%E6%96%B9%E5%BA%97%E9%93%BA%E6%81%A2%E5%A4%8D%E5%95%86%E5%93%81%E9%93%BE%E6%8E%A5)、[谭秦东被羁押97天](https://s.weibo.com/weibo?q=%E8%B0%AD%E7%A7%A6%E4%B8%9C%E8%A2%AB%E7%BE%81%E6%8A%BC97%E5%A4%A9) 等话题，公众再次讨论当年的事件。对谭秦东被举报经过等细节的回顾，本期未逐条核实。

**[优化消费品以旧换新实施方式](https://s.weibo.com/weibo?q=%E4%BC%98%E5%8C%96%E6%B6%88%E8%B4%B9%E5%93%81%E4%BB%A5%E6%97%A7%E6%8D%A2%E6%96%B0%E5%AE%9E%E6%96%BD%E6%96%B9%E5%BC%8F)**（热搜第 50，约 4.7 万），以及相关的 **[国补](https://s.weibo.com/weibo?q=%E5%9B%BD%E8%A1%A5)**（热搜第 12，约 11.2 万）、**[2027燃油车退出国补](https://s.weibo.com/weibo?q=2027%E7%87%83%E6%B2%B9%E8%BD%A6%E9%80%80%E5%87%BA%E5%9B%BD%E8%A1%A5)**（热搜第 18，约 10.9 万）、**[2027年手机国补正式退出](https://s.weibo.com/weibo?q=2027%E5%B9%B4%E6%89%8B%E6%9C%BA%E5%9B%BD%E8%A1%A5%E6%AD%A3%E5%BC%8F%E9%80%80%E5%87%BA)**（热搜第 22，约 10.7 万）：[京报网转载国家发展改革委发布的通知](https://news.bjd.com.cn/2026/12/29/12085863.shtml)显示，国家发展改革委和财政部明确，2027 年继续实施大规模设备更新和消费品以旧换新。乘用车方面，支持个人报废或置换旧车后购置新能源乘用车、新能源皮卡，也支持直接新购这两类新能源车；通知列出的消费品支持领域没有列入手机和传统家电。[新浪财经的报道](https://finance.sina.com.cn/jjxw/2026-12-29/doc-inkfvnte1735858.shtml)标题也指出，明年冰箱、电视、手机、燃油车等退出国补。年底可能有部分消费者提前购买这些商品。

**[央企增持股票稳市](https://s.weibo.com/weibo?q=%E5%A4%AE%E4%BC%81%E5%A2%9E%E6%8C%81%E8%82%A1%E7%A5%A8%E7%A8%B3%E5%B8%82)**（热搜第 10，约 11.4 万）：[新华网](https://www.news.cn/fortune/20261229/80279980fbd744a28a19b67743bdd27c/c.html)报道，国务院国资委 12 月 29 日提出健全中央企业常态化稳市机制，指导中央企业实施股票回购注销、积极增持股票，并应对控股上市公司股价非理性下跌。国资委表示将指导中国诚通、中国国新等用好回购增持贷款。同日 A 股上证指数和深证成指收涨。

**[被举报吃空饷教师旷工58天](https://s.weibo.com/weibo?q=%E8%A2%AB%E4%B8%BE%E6%8A%A5%E5%90%83%E7%A9%BA%E9%A5%B7%E6%95%99%E5%B8%88%E6%97%B7%E5%B7%A558%E5%A4%A9)**（热搜第 7，约 11.5 万）：[澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34811605)报道，河南新野县联合调查组 12 月 29 日通报，王庄镇一名在编教师累计病假 105 天、旷工 58 天，且未安排他人代课。县教体局已解除其聘用合同并追缴旷工期间薪酬，对两名监管失责的小学校长立案。此事源于有人举报该教师在新疆直播卖玉。

**[一组数据感知中国经济发展活力](https://s.weibo.com/weibo?q=%E4%B8%80%E7%BB%84%E6%95%B0%E6%8D%AE%E6%84%9F%E7%9F%A5%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E5%8F%91%E5%B1%95%E6%B4%BB%E5%8A%9B)**（热搜第 3，约 54.9 万）：[央视新闻相关报道的转载](https://www.gog.cn/article/6Lwyj/)汇总了 12 月 28 日多个部门发布的数据：2025 年 GDP 最终核实为 1,400,573 亿元，按不变价格增长 5.0%；今年 1 至 11 月，全国社会物流总额同比增长 4.7%，电力市场交易电量同比增长 18.7%，中央企业资产总额首次突破百万亿元。这些数据覆盖不同年份和口径，阅读时需要区分。

**古巴相关话题：** **[古巴问题或成中俄美关系新变量](https://s.weibo.com/weibo?q=%E5%8F%A4%E5%B7%B4%E9%97%AE%E9%A2%98%E6%88%96%E6%88%90%E4%B8%AD%E4%BF%84%E7%BE%8E%E5%85%B3%E7%B3%BB%E6%96%B0%E5%8F%98%E9%87%8F)**（热搜第 9，约 11.4 万）、**[鲁比奥因古巴军事行动被传唤](https://s.weibo.com/weibo?q=%E9%B2%81%E6%AF%94%E5%A5%A5%E5%9B%A0%E5%8F%A4%E5%B7%B4%E5%86%9B%E4%BA%8B%E8%A1%8C%E5%8A%A8%E8%A2%AB%E4%BC%A0%E5%94%A4)**（热搜第 43，约 5.4 万）。这两条与上文全球头条中的古巴续报相关，不重复展开；鲁比奥被传唤一事，本期只确认该话题在榜，没有找到可核对的报道。

**[AI黑客打穿50多家银企通道](https://s.weibo.com/weibo?q=AI%E9%BB%91%E5%AE%A2%E6%89%93%E7%A9%BF50%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E9%80%9A%E9%81%93)**（热搜第 20，约 10.8 万）：与 12 月 27 日早报写过的多家银企直联账户遭 AI 辅助攻击是同一事件，本期不重复展开。

速览（偏娱乐、体育或生活）：[浓眉勇士](https://s.weibo.com/weibo?q=%E6%B5%93%E7%9C%89%E5%8B%87%E5%A3%AB)、[内娱拍不出的上位感AI短剧给了](https://s.weibo.com/weibo?q=%E5%86%85%E5%A8%B1%E6%8B%8D%E4%B8%8D%E5%87%BA%E7%9A%84%E4%B8%8A%E4%BD%8D%E6%84%9FAI%E7%9F%AD%E5%89%A7%E7%BB%99%E4%BA%86)、[王天辰郭晓婷吻戏激烈](https://s.weibo.com/weibo?q=%E7%8E%8B%E5%A4%A9%E8%BE%B0%E9%83%AD%E6%99%93%E5%A9%B7%E5%90%BB%E6%88%8F%E6%BF%80%E7%83%88)、[周杰伦单曲摇滚圣徒上线](https://s.weibo.com/weibo?q=%E5%91%A8%E6%9D%B0%E4%BC%A6%E5%8D%95%E6%9B%B2%E6%91%87%E6%BB%9A%E5%9C%A3%E5%BE%92%E4%B8%8A%E7%BA%BF)、[金晨路人缘](https://s.weibo.com/weibo?q=%E9%87%91%E6%99%A8%E8%B7%AF%E4%BA%BA%E7%BC%98)、[演员袁某某被判赔补拍损失2489万](https://s.weibo.com/weibo?q=%E6%BC%94%E5%91%98%E8%A2%81%E6%9F%90%E6%9F%90%E8%A2%AB%E5%88%A4%E8%B5%94%E8%A1%A5%E6%8B%8D%E6%8D%9F%E5%A4%B12489%E4%B8%87)、[肖战直播狂飙东北话](https://s.weibo.com/weibo?q=%E8%82%96%E6%88%98%E7%9B%B4%E6%92%AD%E7%8B%82%E9%A3%99%E4%B8%9C%E5%8C%97%E8%AF%9D)、[喜羊羊为何没成春晚吉祥物](https://s.weibo.com/weibo?q=%E5%96%9C%E7%BE%8A%E7%BE%8A%E4%B8%BA%E4%BD%95%E6%B2%A1%E6%88%90%E6%98%A5%E6%99%9A%E5%90%89%E7%A5%A5%E7%89%A9)、[周深四个月把橘猫养成橘猪](https://s.weibo.com/weibo?q=%E5%91%A8%E6%B7%B1%E5%9B%9B%E4%B8%AA%E6%9C%88%E6%8A%8A%E6%A9%98%E7%8C%AB%E5%85%BB%E6%88%90%E6%A9%98%E7%8C%AA)、[长白头发可能是身体在保护你](https://s.weibo.com/weibo?q=%E9%95%BF%E7%99%BD%E5%A4%B4%E5%8F%91%E5%8F%AF%E8%83%BD%E6%98%AF%E8%BA%AB%E4%BD%93%E5%9C%A8%E4%BF%9D%E6%8A%A4%E4%BD%A0)、[AI越来越聪明我们咋越来越忙](https://s.weibo.com/weibo?q=AI%E8%B6%8A%E6%9D%A5%E8%B6%8A%E8%81%AA%E6%98%8E%E6%88%91%E4%BB%AC%E5%92%8B%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%BF%99)。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，本次重新抓取了十个频道的视频页、直播页和播客页，并打开选入视频的页面核对发布时间、时长和官方简介。近期符合条件的其他访谈大多已经写过，本期只找到以下两条未写过的新访谈，少于通常的四至六条，不用已写过的视频凑数。

**[The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram](https://www.youtube.com/watch?v=Qsw8ZwEOick)**（Latent Space，1:16:17，发布 2026-12-30 05:56 Asia/Shanghai）官方简介说，Daily 联合创始人、Pipecat 创建者、Deepgram 开源负责人 Kwindla Hultman Kramer 与 swyx 对谈，内容包括他如何测试一整通语音电话、打断语音智能体时会发生什么，以及他为何制作一款多人游戏来探索应用之后的软件形态。简介还提到 Deepgram 收购 Daily，以及成立独立的 Pipecat 基金会。章节涉及语音与键盘的选择、共享上下文、打断与记忆、首段音频延迟和小型音频模型。视频页当前标题与频道列表中先前显示的标题不同，此处采用视频页标题。

**[3 Founder Journeys From Taipei To Silicon Valley](https://www.youtube.com/watch?v=I0FtrWmzwQg)**（Y Combinator，37:31，发布 2026-12-29 23:00 Asia/Shanghai）官方简介说，在 Startup School Taipei，Y Combinator 普通合伙人 Jon Xu 与 Adeel、Al Yang 和 Jeff Chang 对谈，回顾三位创始人进入 Y Combinator 并创业的经历。章节包括进入创业的路径、逆境与家庭如何影响志向、在医学院期间创办公司、SafeBase 背后的转型、通过倾听寻找产品与市场契合，以及快速发布和对新创始人的建议。

## 8. 本月阅读与今日书摘

今天是星期三。仓库里的阅读计划只覆盖 2026 年 11 月《人月神话》的工作日分期，没有把 12 月 30 日列为某一期书摘。

本期再次检查了 docs/ 和 reading.md，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。书单上的四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完第 1–19 章。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不新增章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期三开盘前，采用的是周二 12 月 29 日的官方读数：A 股上证指数和深证成指均收涨，国务院国资委同日提出加大央企回购增持力度；黄金较上一期早报下降约 1.66%。北京今天多云，明天将明显降温。国际媒体继续关注美国打击古巴后的外交反应，联合国安理会紧急会议是新的进展；X 的热榜则主要转向体育。技术圈今天集中讨论安全问题，从 Google 测试环境中的模型代码泄露，到 Linux 底层组件和企业终端管理系统漏洞，提醒人们及时更新软件。今天的两期访谈则把视角放回产品和创业者本身。阅读上，12 月的《人件》分期文稿仍未写入计划，只保留书单。
