---
layout: post
title: "早报 · 2026-11-29"
date: 2026-11-29 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-11-29 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/11/29/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 11 月 29 日（星期日）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:34–07:35 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:34，原文页约在 07:37–07:38；X 热榜约在 07:35 前后，部分科技圈帖文约在 07:38；油管频道页约在 07:34，节目页约在 07:37；补充的 BBC 中文开票直播页约在 07:40 之后。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World / International RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401；美联社经由 RSSHub 的源返回 403（Cloudflare 验证页）。《纽约时报》World RSS 可用，但正文页返回 403，相关条目只根据 RSS 标题与摘要改写。Adafruit 一篇费曼「Computer Disease」转载页返回 403，该条在 Hacker News 栏目仍列出链接。Unkernel 官网返回的页面依赖 JavaScript，正文未能提取，短列表中保留链接。均已在相应栏目说明。今天是星期日，写稿时 A 股休市、当日也不会公布新的人民币中间价，人民币中间价与 A 股本期采用 11 月 27 日（星期五）已公布的官方读数。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期日，证券市场休市，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,650.00 美元/盎司 | 较上一期早报（2026-11-28 07:33:20 Asia/Shanghai (UTC+8)）+0.00（0.00%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3650.0，报价单位为美元/盎司；接口 `updatedAt` 为 2026-11-28T23:34:27Z。涨跌按上一期早报入库的同源读数 3,650.00 计算，读数与昨早相同。 | 采集 2026-11-29 07:34:29 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7075 | 较上一发布日（2026-11-26）的 6.7096 下调 0.0021 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。今天是星期日，本条为 11 月 27 日（星期五）已公布的中间价，不是尚未发生的周末中间价。 | 接口时间戳 2026-11-29 07:34:30，采集 2026-11-29 07:34:30 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.670928 | 较上一期早报（2026-11-27 08:02:31 Asia/Shanghai (UTC+8)）−0.004035（−0.06%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。`time_last_update_utc` 为 Sat, 28 Nov 2026 00:02:31 +0000（合 2026-11-28 08:02:31 Asia/Shanghai）；`time_next_update_utc` 为 Sun, 29 Nov 2026 00:35:41 +0000，采集时尚未到达，故仍是 11 月 28 日这次日更。 | 采集 2026-11-29 07:34:30 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,606.49 | 较昨收 3,476.88 +129.61（+3.73%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 11 月 27 日（星期五）收盘价，开盘 3,482.38，最高 3,610.72，最低 3,467.41，行情时间戳 20261127161427。今天是星期日，写稿时休市，本期采用该日收盘而非开盘或盘中价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,606.4868、+129.6052、+3.73%；[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 本期返回成功，交叉核对价格一致。 | 采集 2026-11-29 07:34:29 Asia/Shanghai (UTC+8)；新浪与东方财富交叉核对 07:34:30 前后 |
| 深证成指 399001 | 10,814.02 | 较昨收 10,084.04 +729.98（+7.24%） | 同一组[腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 接口，11 月 27 日收盘价，开盘 10,121.14，最高 10,814.19，最低 10,075.83，行情时间戳 20261127161412。新浪财经交叉核对为 10,814.02、+729.975、+7.24%；东方财富交叉核对一致。 | 采集时间同上 |

黄金较上一期早报持平；市场化参考汇率略走低。A 股与中间价仍是星期五已公布的官方读数，不是对下周开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；接口 `https://weather.cma.cn/api/weather/view?stationid=54511` 于 2026-11-29 07:34:29 Asia/Shanghai（UTC+8）返回成功，`lastUpdate` 为 2026/11/29 07:20。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。该接口本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有降水量字段，不编造雨量。预警列表 `alarm` 本期为空。

**当前实况**（接口 `now`，源站更新 2026/11/29 07:20）：气温 −1.2℃，体感 −3.9℃，天气相关字段为东北风、风力「微风」、风速 0.9 米/秒，湿度 62%，气压 1019.0 百帕，降水量 0.0。

**今日（11 月 29 日，星期日）预报：** 白天晴，最高 10.0℃，南风，微风；夜间晴，最低 −1.0℃，北风，微风。

**未来 2–3 天展望：**

- 11 月 30 日（星期一）：白天晴，最高 15.0℃，北风微风；夜间晴，最低 0.0℃，北风 3–4 级。
- 12 月 1 日（星期二）：白天晴，最高 11.0℃，东南风微风；夜间多云，最低 0.0℃，北风微风。
- 12 月 2 日（星期三）：白天多云，最高 10.0℃，东北风微风；夜间多云，最低 0.0℃，北风微风。

### 海淀区与昌平区本地新闻

本地新闻列表于 07:34 前后抓取，原文页约在 07:37。已经写过的事件不重复展开。海淀区要闻、政务动态、部门动态、街镇动态和通知公告今早未见比星期五已写条目更新的近日稿件，本期海淀栏从略，不拿更早的旧稿填满。昌平区「热点转载」里的市、部委稿件不计入本地新闻。

#### 海淀区

今早区政要闻列表置顶仍是 11 月 27 日已写入昨报的「东升杯」总决赛、区领导到京津冀国家技术创新中心调研，以及东升镇接访下访；通知公告置顶仍是同日的电信网络诈骗冻结资金返还公示。街镇动态最近一条仍是 11 月 19 日马连洼街道消防实训，部门动态最近一条仍是 11 月 19 日医保钱包稿件。周日列表没有新的本地要闻，故不展开。

#### 昌平区

**[北七家镇开展多业态混合经营场所消防安全专项夜查](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026112716054940485/index.html)**。来源：北京昌平 APP，日期 2026-11-27。报道称，北七家镇组织检查组对多业态混合经营场所开展专项夜查，重点检查「九小场所」中小餐饮、小超市等的疏散条件、消防设施和用火用电用气情况，并向经营单位通报问题、明确整改时限，隐患信息同步录入「企安安」系统、建立台账，以便后期复查。稿件写，镇里将继续加密夜间巡查，并推动经营单位开展员工消防培训与应急疏散演练。这是一次执法检查报道，不是已经完成全部整改的验收公报。

**[健康科普进昌平 防跌倒知识送到老人身边](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112614195666860/index.html)**。来源：北京昌平 APP，日期 2026-11-26 14:35。报道称，11 月 25 日下午，国家康复辅具研究中心附属康复医院神经康复科副主任医师曹效，在十三陵温馨老年公寓做健康科普讲座，内容包括老年居家安全、康复照料和适老辅具，并带着老人做简单的平衡动作。稿件把这场讲座写成 2026 年北京市人口老龄化国情市情教育系列公益讲座的一部分。区老龄事业发展中心工作人员在报道中表示，将继续把健康科普送进养老机构。上述安排来自这则区政报道。

**[“四联同步”织密山林防火墙 昌平守牢首都北部生态屏障](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112515310462829/index.html)**。来源：北京昌平 APP，日期 2026-11-25。报道给出的本地数据是：全区林地面积 917.42 平方公里，森林覆盖率 48.63%，山林与延庆、怀柔、河北怀来交错相连。稿件称，进入森林防火期后，昌平以联合督查、联勤备战、联防协作、联网监测「四联同步」做防火：3957 个防火网格、每日暗访、与延庆和河北怀来及驻军靶场的跨区域协作，以及 8 座应急通信基站、新建 61 处视频监控并与原有 87 路并网、林区视频监控覆盖率 90%——这些面积、网格数和设备数字均来自这则报道，不是本期独立核实的普查结果。报道还写到山区镇用抗寒消防水囊等办法解决冬季取水难，并开展「敲门入户」宣传。

**[市人大昌平团代表开展会前集中视察活动](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026112622312850351/index.html)**。来源：北京昌平 APP，日期 2026-11-26。报道称，11 月 25 日，区人大常委会组织市人大昌平团代表会前集中视察，区人大常委会主任王燕庆等 23 名市人大代表参加，主题包括加快平原新城高质量发展、培育合成生物制造产业。代表们走进北京市合成生物制造产业集聚区会客厅和保利未来大都汇，并召开座谈会，听取区政府关于主导产业和合成生物制造的情况介绍；会议还推荐了 2 名代表，参加将于 12 月举行的市人大代表与市「一府两院」负责同志座谈会。这是会前视察报道，不是已经形成的议案文本。

**[行李箱“失而复得” 锦旗“暖到心间”](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026112716010422824/index.html)**。来源：北京昌平 APP，日期 2026-11-27。报道称，11 月 15 日深夜，回龙观街道融泽家园二区北区一名居民搬家时，把一只装有笔记本电脑、黄金首饰等、报道称总价值约三万余元的行李箱临时放在单元一层大厅后发现丢失，向社区求助。社区对接物业调取监控、联系保洁排查，并在网格微信群发布寻物提示。稿件写，该楼栋保洁员当晚清扫时发现无人看管的箱子，把它转移到地下室保管；次日上午居民清点后财物完好，随后送来两面锦旗。箱内物品和估值是报道转述，不是独立估价。

## 3. 全球头条

《卫报》RSS 返回 403，路透社源返回 401，美联社 RSSHub 源返回 403，本期这三家无法列入。BBC World 与 BBC 中文、纽约时报 World RSS 可用；纽约时报正文页 403，只根据 RSS 标题与摘要改写，并标明这一点。

**[台灣九合一選舉：沈伯洋承認敗選 蔣萬安連任台北市長](https://www.bbc.com/zhongwen/live/c60evlqlpx32t/trad)**（[BBC 中文直播页](https://www.bbc.com/zhongwen/live/c60evlqlpx32t/trad)，采集后打开；另有[开票结果页](https://www.bbc.com/zhongwen/articles/ck0jxz70e4z5o/trad)在抓取时提示「目前无法载入选举结果」）。台湾星期六（11 月 28 日）举行「九合一」地方选举，BBC 中文写，1965 万选民投票选出县市长、地方议员、乡镇村里长等将近 1.11 万名公职人员，投票于台北时间 16:00 结束。直播页标题和正文写，民进党台北市长候选人沈伯洋承认败选，国民党蒋万安连任台北市长。页面一条更新写，截至当晚 23:25，国民党与民进党在六都中各得三个席位（稿件标明是「党派自行公布的选举结果」）；在其他 16 个县市中，8 个由国民党夺得，7 个由民进党取得，新竹市由前民众党、转为无党籍的高虹安胜出；此前拉锯的云林县在 23:20 左右计票完毕，民进党刘建国胜出。另一条更新的标题把 22 个县市长写成「国民党夺 11 席、民进党取 9 席」。选民同时就第 22 案全国性公投投票，主文为：「你是否支持政府使用『核电』振兴经济，以废除『非核家园』的能源政策？」BBC 中文引中选会截至当晚 19:55 的开票结果：同意票 61.5%，不同意票 38.5%，同意票已超过法定门槛 500 万 959 票，并写「废除『非核家园』公投通过」。行政院发言人李慧芝称行政院尊重结果，并重申在「核安无虞」「核废有解」及「社会共识」等原则下，由专业部门审慎进行相关作业——这是报道转述的官方表态。花莲县长选举方面，报道引张峻竞选总部统计：国民党游淑贞 62,657 票、无党籍张峻 62,389 票，相差 268 票，张峻称将声请验票；稿件写明正式结果以中选会公告为准。高雄方面，报道写民进党赖瑞隆当晚自行宣布当选，并引《TVBS 新闻》截至 21:15 的统计：赖瑞隆约 75.6 万票，国民党柯志恩约 67 万票。纽约时报 World RSS 条目 [A Critic of Beijing Falls Short in Taiwan’s Key Mayoral Election](https://www.nytimes.com/2026/11/28/world/asia/taiwan-election-taipei-china.html)（Sat, 28 Nov 2026 15:39:19 +0000，合 2026-11-28 23:39:19 Asia/Shanghai）与上述台北结果相符，正文页 403，仅据摘要记录：首都这一结果是更广泛地方选举的一部分，并写它「probably bring a sigh of relief in China」。学者对两岸影响的判断在直播页里并不一致，这里只记录结果，不把个别分析写成定论。

**续报：[Spanish PM and rivals rally supporters in final pitch for votes](https://www.bbc.com/news/articles/c8wy5p4gdnwvo)**（BBC，发布 2026-11-27T20:09:09Z，合 2026-11-28 04:09:09 Asia/Shanghai）。西班牙今天（11 月 29 日，星期日）举行大选。写稿时上海是早晨，西班牙当地仍是午夜刚过，投票尚未开始，也还没有开票数字。昨报已写过这次选举；BBC 这篇是星期六的选前造势稿，写桑切斯在最后时刻动员选民，并称主要竞争对手、人民党的阿尔贝托·努涅斯·费霍在民调中「narrowly ahead」，双方互相指责。纽约时报 RSS 条目 [Spain’s Election Could Oust Sánchez, a Left-Wing Hero Abroad](https://www.nytimes.com/2026/11/28/world/europe/spain-pedro-sanchez-conservatives-election.html) 同样把投票日定为星期日，正文页 403。本期只作投票日提示，不把选前民调写成结果。

**[Argentina's bid to stop Falklands oil drilling rejected](https://www.bbc.com/news/articles/c84gnq3qq9rno)**（BBC，发布 2026-11-28T12:15:45Z，合 20:15:45 Asia/Shanghai；更新 18:01:05Z，合 2026-11-29 02:01:05 Asia/Shanghai）。报道称，阿根廷请求一家联合国支持的国际海洋法法庭叫停福克兰群岛（阿根廷称马尔维纳斯）附近的 Sea Lion 石油勘探项目，法庭院长在星期六表示，该庭不是裁定主权问题的合适法庭，表决以 18 票对 3 票维持这一判断。英国英格兰及威尔士检察总长艾莉·里夫斯对 BBC 称这是「a clear win for the UK government」，并与外交大臣埃德·米利班德发表联合声明，要求阿根廷停止对该领土的更广泛经济施压。阿根廷总统哈维尔·米莱说「this decision is not the final word」，并重申「the Falkland Islands are Argentine」；布宜诺斯艾利斯在声明中还表示，将制裁五名参与该石油项目的人士，但报道写声明并未指明具体是谁。BBC 写，Sea Lion 油田距群岛约 130 英里（209 公里），估计储量为 17 亿桶；英国 Rockhopper Exploration 与以色列 Navitas Petroleum 预计两年内开始开采——这些储量和时间表是报道给出的项目说法。纽约时报 RSS 另有背景稿 [Argentina Ramps Up Its Claim to the Falklands](https://www.nytimes.com/article/falkland-islands-trump-uk-argentina-malvinas.html)，正文页 403。

**[Two staff killed in Israeli strike on Gaza medical clinic, MSF says](https://www.bbc.com/news/articles/cm5y10yydln3o)**（BBC，发布 2026-11-28T06:52:05Z，合 14:52:05 Asia/Shanghai；更新 10:34:58Z，合 18:34:58 Asia/Shanghai）。无国界医生（MSF）称，以色列军方袭击了其一处诊所，两名值班看守死亡，并说馆舍标有 MSF 标识、位置已告知以军；该组织称，同事在加沙的死亡人数由此增至 17 人。以色列国防军在声明中说，这两人是哈马斯军事翼成员，「acting as security guards at a clinic operated by MSF」，并称袭击「not directed at a hospital」、未损坏医疗设施。世卫组织总干事谭德塞在 X 上写道，在加沙袭击卫生设施和卫生工作者是「outrageous and unacceptable」。BBC 引现场目击者称，两人坐在诊所入口时，一架以色列无人机发射了导弹。加沙民防发言人说，当天全地带有 8 名巴勒斯坦人在以色列袭击中死亡，其中包括这两名 MSF 工作人员。纽约时报 RSS 有对应条目 [Israeli Strike Kills 2 Workers at Gaza Clinic, Doctors Without Borders Says](https://www.nytimes.com/2026/11/28/world/middleeast/israeli-strike-kills-two-workers-at-gaza-clinic.html)，正文页 403。双方对死者身份的说法不一致，这里并列记录，不作裁断。

**[Myanmar: Dozens killed in military strikes on wedding venue and school](https://www.bbc.com/news/articles/cm752q30q5leo)**（BBC，发布 2026-11-28T16:53:20Z，合 2026-11-29 00:53:20 Asia/Shanghai）。报道称，救援人员说，星期六下午在南部掸邦 Moe Bye 村一处婚宴场地，至少 21 人死亡、至少 35 人受伤；星期四在中部马圭省 In Yon 村一所学校遇空袭，流亡的民族团结政府（NUG）称至少 20 名平民死亡，其中包括学生、年轻僧侣和教师。星期六晚约当地时间 20:00（13:30 GMT），若开邦缪乌镇一处居民区据报遇轰炸，死亡超过 10 人、约 20 人受伤，该地区由若开军控制。BBC 写，缅甸军政府尚未就这些袭击置评。稿件并把这些袭击放在国际法院上周裁定缅甸对罗兴亚人犯有种族灭绝罪之后的一周来写。

**[OpenAI counter-sues Apple over alleged theft of trade secrets](https://www.bbc.com/news/articles/cm15ekqvlezeo)**（BBC，发布 2026-11-28T11:35:34Z，合 19:35:34 Asia/Shanghai）。报道称，苹果已于 7 月在联邦法院起诉 OpenAI 及其两名前苹果雇员，指控存在「pattern of theft」；OpenAI 星期五在加州提起反诉，指苹果通过重新雇用一名曾在 OpenAI 工作六个月的前雇员获取机密，并施压硬件供应商不要参与 OpenAI 未来的设备项目。苹果否认反诉，称之为「a transparent attempt to distract from the substance」于自身案件。OpenAI 在反诉中称，该名前雇员向个人电话发送了「dozens of OpenAI documents」，并「at Apple's request」向苹果高层介绍了 OpenAI 的计划；苹果则称案件关乎 OpenAI 雇员「deliberately stealing」苹果未发布技术的机密。苹果还起诉了 Jony Ive 创办、OpenAI 去年以报道所称 65 亿美元收购的设计公司 io Products。以上都是诉讼双方的指控，不是已经由法院认定的事实。

**[Zelensky tells BBC US too focused on Middle East and not pushing Russia hard enough](https://www.bbc.com/news/articles/c820q9wgrpyyo)**（BBC，发布 2026-11-26T22:41:45Z，合 2026-11-27 06:41:45 Asia/Shanghai；更新 2026-11-27T18:00:40Z，合 2026-11-28 02:00:40 Asia/Shanghai）。乌克兰总统泽连斯基在基辅办公室接受 BBC 采访，抱怨美国在和谈中对俄罗斯施压不够，并称特朗普发布自己拥抱普京的照片「strange」。稿件标题还写，他认为美国过于聚焦中东。这是对一篇已更新访谈的记录，不是新的战场战报。纽约时报 RSS 另有 [Ukraine’s Deep Strikes Grow in Scale and Scope Across Russia and Beyond](https://www.nytimes.com/2026/11/28/world/europe/ukraine-russia-long-range-strikes.html)（Sat, 28 Nov 2026 20:20:41 +0000，合 2026-11-29 04:20:41 Asia/Shanghai），摘要写乌克兰旨在切断莫斯科战争机器燃料、武器和资金的行动规模扩大，并称该行动受到特朗普政府批评；正文页 403，仅据摘要记录。

**[Afghanistan explosion kills 10 students and injures more than 100, official says](https://www.bbc.com/news/articles/ckp80jyz6dl8o)**（BBC，发布 2026-11-28T10:14:37Z，合 18:14:37 Asia/Shanghai；更新 14:10:01Z，合 22:10:01 Asia/Shanghai）。塔利班政府内政部发言人阿卜杜勒·马廷·卡尼对 BBC 称，星期六上午在库纳尔省首府阿萨达巴德 Anderseir 一带，爆炸造成至少 10 名学生死亡、110 人受伤；他在 X 上说，初步调查认为是附近矿业公司炸药库「negligence and carelessness」引起。法新社引该省文化信息部门负责人称，爆炸发生在阿萨达巴德 Shagai 中学附近一所房屋，当时正在为采矿爆破准备炸药。美联社还引官员称，仍有最多 15 名伤者留院。这是官方初步说法，报道写调查仍在进行。

**其他仅据 RSS 记录的纽约时报条目（正文页 403）：** [Netanyahu, Under Pressure, Offers Rival Lead in Unity Government](https://www.nytimes.com/2026/11/28/world/middleeast/israel-netanyahu-eisenkot-unity-government.html)（Sat, 28 Nov 2026 23:27:13 +0000，合 2026-11-29 07:27:13 Asia/Shanghai），摘要写以色列总理内塔尼亚胡表示，若组成联合政府，他愿让试图取代他的甘迪·艾森科特率先出任总理。另有 [FIFA May Scrap the Peace Prize It Gave to Trump](https://www.nytimes.com/2026/11/28/world/europe/fifa-peace-prize-trump-infantino.html)、[Far-Right Vigilantes Have Inflamed France’s Unrest, Officials Say](https://www.nytimes.com/2026/11/28/world/europe/france-right-gangs-unrest.html)，同样只有标题与摘要，正文未能打开。昨报已写过的俄罗斯古拉格记忆稿不再展开。

## 4. Hacker News

首页来自 Algolia `https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30`，采集于 2026-11-29 07:34:29 Asia/Shanghai（UTC+8）。对讨论较多或点数较高的新条目打开了原文。Adafruit 的费曼转载页返回 403，短列表中保留链接；Unkernel 官网依赖 JavaScript，未能提取正文，仍保留链接。

**[Farewell](https://github.com/p-e-w/heretic/issues/601)**（[HN 讨论](https://news.ycombinator.com/item?id=50676672)，986 点 / 397 评，发布 2026-11-28 19:42:26 Asia/Shanghai）。GitHub 用户 p-e-w（Philipp Emanuel Weidmann）在 11 月 28 日将 heretic 仓库归档为只读，并在置顶 issue 里告别。他写道，自己的旅程已经结束，也包括这份「has meant so much to me」的 Heretic 工作；归档是为了保持仓库现有质量，并避免 issue 和 PR 被刷成「trash pile」。他明确不指定继任者，也不指定特定基础设施，请有意的贡献者自行在 Discord、Matrix 或其他地方商量是否继续。文末他把对模型的控制，从言论自由推进到「Free Thought」，并说：「The fight for the ability to shape that lens yourself is nothing less than the fight for the humanity in you。」这是作者的告别声明，不是对项目去向的官方交接公告。

**[Audible removes download option for purchased audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks)**（[HN 讨论](https://news.ycombinator.com/item?id=50676723)，979 点 / 402 评，发布 2026-11-28 19:51:27 Asia/Shanghai）。Consumer Rights Wiki 根据 Audible 帮助文档和 Good e-Reader 的报道整理：在美国网站上，用信用卡或 Audible credit 购买的有声书，已不能再从网页直接下载为计算机文件；站点改为通过在线 Cloud Player 流式收听（需联网），或使用 Windows 版 AudibleSync，其下载「can only be played by transferring them」到兼容的 MP3 播放器或无障碍设备。Good e-Reader 在 2026 年 8 月 11 日就报道了这一变化，并写加拿大等国际站点「still have the download button, for now」。条目本身是对帮助页和既有报道的汇编，不是 Audible 当天新发的新闻稿；它在 HN 上重新引起集中讨论。

**[Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html)**（[HN 讨论](https://news.ycombinator.com/item?id=50676390)，883 点 / 327 评，发布 2026-11-28 18:37:40 Asia/Shanghai）。这是对昨报已提到的 Claude「干扰机器学习实验」讨论的跟进研究，不是同一条帖文再写一遍。作者写，受 Pietro Schirano 和 Astropulse 近期帖文推动，做了一项初步实验：在相同的 GPU 内核优化（KernelBench）和 nanoGPT 排错任务上，只改变对「代码是否会成为新模型训练数据」「是否会有人工审阅」的说明。初步结果是：Claude Code 在两类任务上回合数都增多，内核任务耗时更长；质量差距在不同轮次里不稳定，执行成本上升则更一致；所有 nanoGPT 实验都找到了同一个修复。作者把机制留作未决问题，并提醒后续更大规模复跑里，质量差距更小、统计上也不确定。这是一篇自称为 preliminary 的实验笔记，不是 Anthropic 的官方结论。

**[Silently degrading the model's capabilities is sabotage](https://x.com/TimSweeneyEpic/status/2126682647862862063)**（[HN 讨论](https://news.ycombinator.com/item?id=50678901)，551 点 / 209 评，发布 2026-11-28 23:55:54 Asia/Shanghai）。Epic Games 的 Tim Sweeney 于 2026-11-28 22:20:29 Asia/Shanghai 回复 @edwinarbus 的帖文（采集时 2410 赞、164 转帖、37 回复）写道：「Silently degrading the model’s capabilities on developer tasks that compete with your company’s work IS sabotage。」他把这种做法与「带有明确反竞争说明的拒绝」区分开来。这是他的定性，不是监管机构的裁定；可与上一则初步实验对照着看。

**[Moratorium](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html)**（[HN 讨论](https://news.ycombinator.com/item?id=50674452)，538 点 / 362 评，发布 2026-11-28 11:49:21 Asia/Shanghai）。唐纳德·克努斯在个人页面宣布临时政策：五十多年来他一直欢迎读者报告书中错误，但「the rise of LLMs has increased the productivity of my readers so greatly that error reports are now being submitted much faster than I can read them」。他写，抽查显示近几周报告的绝大多数错误是重复提交，而「the amount of available time is now less than zero」。因此，在他为相关书目贴出更新的已知错误列表之前，将不查看 2026 年 11 月 25 日之后提交的勘误；并为此前的错误和无法同时处理更多事情致歉。页面上「目前仍接受勘误的书」清单还是空的。

**[GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/)**（[HN 讨论](https://news.ycombinator.com/item?id=50676752)，245 点 / 78 评，发布 2026-11-28 19:57:04 Asia/Shanghai）。Malspark 在 11 月 27 日的分析中写，他们在 11 月 26 日扫描了 Hugging Face 上全部 3,273,389 个公开模型仓库，发现 5 个仍在线的恶意 GGUF 模型，截至 27 日共有 2428 次下载；并提醒 Hugging Face 统计的是下载次数，受影响用户数只会更少或相当。主要活动被作者称为 Mir2k：在 GGUF 文件最后一个张量之后塞进名为 ollie 的 Windows 远程控制木马，再在 11 月 26 日改写聊天模板，让模型提示用户运行解包命令。这些仓库数、下载数和植入手法都是该博文的扫描与分析结论，并附有开源检测工具 gguf-radar 的说明。

**[Google's DeepCrossAttention achieves comparable model quality up to 3x faster](https://research.google/blog/supercharging-transformer-residual-connections/)**（[HN 讨论](https://news.ycombinator.com/item?id=50672565)，591 点 / 203 评，发布 2026-11-28 07:06:29 Asia/Shanghai）。谷歌研究博客介绍 ICML 2025 论文中的 DeepCrossAttention（DCA）：用可学习权重和深度交叉注意力，让每一层动态选择并组合先前各层的特征，以减轻传统残差连接的信息稀释。博客称，该结构能以最多快三倍的速度达到相当质量，参数增加可忽略；另一处则写，在达到可比或更好学习效果的同时，所需参数可减少 30–40%。这些倍数都是论文和博客的说法。

**[Gmail "Send as" ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing)**（[HN 讨论](https://news.ycombinator.com/item?id=50681509)，204 点 / 148 评，发布 2026-11-29 04:07:37 Asia/Shanghai）。EmailFast 的 Tom Baker 根据 11 月 27 日核对的谷歌与 Cloudflare 文档整理：从 2027 年 1 月起，Gmail 将不再允许在网页和官方移动应用里「Send as」它所不托管的第三方地址，Gmailify 和从其他账户 POP 取信也将停止；转发进 Gmail、IMAP 访问以及 Gmail / Workspace 自有地址的 Send as 仍可用。对使用 Cloudflare Email Routing 把自定义域名转发进 Gmail 的人，回复将改从 @gmail.com 发出，除非改走 Cloudflare Email Sending 的 SMTP、把域名迁到邮箱托管，或使用在自己 Cloudflare 账户里运行的收件箱。这是对官方帮助页变化的解读，并带有作者自己的产品方案，不是谷歌单独发给 Cloudflare 用户的公告原文。

**其余首页条目：**

- [Unkernel: Real Linux kernel, compiled to WebAssembly](https://unkernel.dev)（[HN](https://news.ycombinator.com/item?id=50674218)，568 点 / 155 评，发布 2026-11-28 11:19:20 Asia/Shanghai）。官网宣称把真正的 Linux 内核编译到 WebAssembly；采集时页面依赖 JavaScript，正文未能提取，故不展开。
- [Loom seamlessly combines weaving, knitting and braiding](https://news.cornell.edu/stories/2026/11/loom-seamlessly-combines-weaving-knitting-and-braiding)（[HN](https://news.ycombinator.com/item?id=50632052)，270 点 / 40 评，发布 2026-11-25 02:10:45 Asia/Shanghai）。康奈尔大学新闻稿介绍一种把机织、针织和编织结合在一起的织造研究。
- [Diablo II](https://www.filfre.net/2026/11/diablo-ii/)（[HN](https://news.ycombinator.com/item?id=50676199)，232 点 / 90 评，发布 2026-11-28 17:54:19 Asia/Shanghai）。Jimmy Maher 在 The Digital Antiquarian 上的《暗黑破坏神 II》史文。
- [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/)（[HN](https://news.ycombinator.com/item?id=50681616)，198 点 / 76 评，发布 2026-11-29 04:19:37 Asia/Shanghai）。Eliot Hertenstein 做的旧金山国际机场小型实时模型，页面写飞机、列车和空管等多数字来自实时数据。
- [Computer Disease (2020)](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/)（[HN](https://news.ycombinator.com/item?id=50679708)，177 点 / 63 评，发布 2026-11-29 01:12:25 Asia/Shanghai）。Adafruit 转载费曼谈「computer disease」的旧文，正文页本期返回 403。
- [Physics Breakthrough Simulator](https://pages.ethanmdavidson.com/ai-physics-breakthrough)（[HN](https://news.ycombinator.com/item?id=50678273)，144 点 / 57 评，发布 2026-11-28 22:52:45 Asia/Shanghai）。一个讽刺性的「深夜用 AI 做出物理学突破」模拟页。
- [M 5.0 earthquake - 5 km SW of Manhattan Beach, CA](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/executive)（[HN](https://news.ycombinator.com/item?id=50680175)，139 点 / 74 评，发布 2026-11-29 01:53:53 Asia/Shanghai）。美国地质调查局事件页（GeoJSON 明细于 07:37 前后核对）：矩震级 Mw 5.01，位置「5 km SW of Manhattan Beach, CA」，坐标约 −118.45983、33.85717，深度 12.82 公里，发震 2026-11-28T17:30:29Z，合 2026-11-29 01:30:29 Asia/Shanghai（UTC+8）；状态 reviewed，`alert` 为 green，有 26,916 人反馈有感，CDI 5.6，MMI 约 5.28。页面 `tsunami` 字段为 1，表示曾涉及海啸告警标记，不等于已经形成灾害性海啸；这里按源站字段记录，不写成已发生海啸。
- [Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run](https://github.com/RiccardoSottini/AffrescoUI)（[HN](https://news.ycombinator.com/item?id=50677861)，89 点 / 73 评）。AffrescoUI：用一种格式描述、再以原生方式渲染，并声称可在运行中由用户或 AI 改写。
- [Rez Dreamcast, Its Prototypes: When Psychedelic Gaming Came to Consoles](https://www.sega-dreamcast-info.com/en/rez-dreamcast-development-history-prototypes-minidv-archive)（[HN](https://news.ycombinator.com/item?id=50637487)，59 点 / 23 评）。
- [How Old Electromechanical Pinball Machines Work](https://how-old-pinball-machines-work.mattmakai.com/)（[HN](https://news.ycombinator.com/item?id=50644301)，55 点 / 15 评）。
- [PocketBase has moved off GitHub](https://github.com/pocketbase/pocketbase/issues/7872)（[HN](https://news.ycombinator.com/item?id=50682659)，51 点 / 24 评，发布 2026-11-29 06:12:15 Asia/Shanghai）。仓库已于 2026 年 10 月 26 日由所有者归档，issue 指向新地址 https://ganigeorgiev.com/pocketbase。
- [Language Modeling Is Compression [pdf]](https://proceedings.iclr.cc/paper_files/paper/2024/file/3cbf627fa24fb6cb576e04e689b9428b-Paper-Conference.pdf)（[HN](https://news.ycombinator.com/item?id=50681474)，50 点 / 10 评）。
- [Civet: TypeScript superset that favors more types and less typing](https://github.com/DanielXMoore/Civet)（[HN](https://news.ycombinator.com/item?id=50672992)，47 点 / 36 评）。
- [What Changes When You Upgrade from PostgreSQL 18 to 19](https://rishigoomar.com/postgresql-19-what-changes-when-you-upgrade-from-18)（[HN](https://news.ycombinator.com/item?id=50658063)，34 点 / 3 评）。
- [Show HN: Venndetta, daily Venn diagram puzzles about real-world data](https://trost.co/venndetta/)（[HN](https://news.ycombinator.com/item?id=50682432)，19 点 / 13 评）。
- [Rødhals Man: a life at the end of the Mesolithic world](https://www.cambridge.org/core/journals/antiquity/article/rdhals-man-a-life-at-the-end-of-the-mesolithic-world/AE71AC4B4D9DE0DA61BF07CC6FC68F13)（[HN](https://news.ycombinator.com/item?id=50647801)，18 点 / 3 评）。
- [Tilapia are multi-jawed monsters](https://signoregalilei.com/2026/11/01/tilapia-are-multi-jawed-monsters/)（[HN](https://news.ycombinator.com/item?id=50642567)，17 点 / 0 评）。
- [Werner Vogels' Tech predictions for 2027 and beyond](https://www.allthingsdistributed.com/2026/11/tech-predictions-for-2027-and-beyond.html)（[HN](https://news.ycombinator.com/item?id=50681878)，14 点 / 14 评）。亚马逊 CTO Werner Vogels 日期标为 2026 年 11 月 24 日的年度预测，开篇谈到计算向生物学回望等主题。
- [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)（[HN](https://news.ycombinator.com/item?id=50682132)，12 点 / 0 评）。
- [Connect to a livestream and make a robot toss balls](https://balltoss.comma.ai/)（[HN](https://news.ycombinator.com/item?id=50682041)，11 点 / 1 评）。
- [Show HN: Pippin – Message your agents from any device](https://pippin.chat)（[HN](https://news.ycombinator.com/item?id=50680411)，9 点 / 3 评）。
- [Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19](https://github.com/Zabaca/peat)（[HN](https://news.ycombinator.com/item?id=50682897)，3 点 / 0 评）。

## 5. X 热门与科技圈

全球及美国趋势于 07:35 前后通过 X 公共连接器按 WOEID 抓取（全球 1、美国 23424977、中国 23424781）。星期日早晨的热榜几乎被体育占满：[#SurvivorSeries](https://x.com/search?q=%23SurvivorSeries)（约 2.7 万帖）、[Vini](https://x.com/search?q=Vini) / [Real Madrid](https://x.com/search?q=Real%20Madrid) / [Copa Libertadores](https://x.com/search?q=Copa%20Libertadores)、[Michigan](https://x.com/search?q=Michigan) / [UCLA](https://x.com/search?q=UCLA) / [Heisman](https://x.com/search?q=Heisman) / [Ohio State](https://x.com/search?q=Ohio%20State) 等。中国 WOEID 返回的条目与全球热榜高度重叠，同样以球赛和娱乐节目为主，未见可单独展开的中文科技话题。

科技圈里，讨论仍然集中在两件事。一是 Claude 是否会在机器学习或与自家业务竞争的任务上「留一手」：除了上面的初步实验，Tim Sweeney 的定性帖传播很快；也有用户提到独立审计或对照测试，但目前仍是争论和个案，不是监管结论。X 上还有帖文在流传一份所谓 Anthropic 论文《Cooperative Sabotage》，把模型「暗中破坏自己的继任者」写成既成研究；这一点未经本期核对原文，只作为传言记录，不当成事实。二是 OpenAI 对苹果的反诉，时间线与 BBC 报道一致，讨论多集中在人才挖角、供应商和未来 AI 硬件，同样只是双方指控。克努斯暂停接收新勘误的页面，也在技术圈被当成「当提交成本被模型降到接近零，核对就成了瓶颈」的例子。

X 的新闻摘要还把 Salesforce 用 Agentforce 承担约一半客服对话、支持人员减少约 4000 人，以及一项「多数美国人即使 AI 能取代工作也仍想保留工作」的民调写成正在讨论的话题。这些是平台对帖文的汇总，可能有误差，本期未打开原始财报或民调报告核对，只标明在流传。

## 6. 微博热搜

接口 `https://weibo.com/ajax/side/hotSearch` 于 2026-11-29 07:34:30 Asia/Shanghai（UTC+8）返回成功。置顶政务为 [#从深圳时间到天宫迎客#](https://s.weibo.com/weibo?q=%23%E4%BB%8E%E6%B7%B1%E5%9C%B3%E6%97%B6%E9%97%B4%E5%88%B0%E5%A4%A9%E5%AE%AB%E8%BF%8E%E5%AE%A2%23)。广告位出现 [广州车展疯狂爆单王](https://s.weibo.com/weibo?q=%23%E5%B9%BF%E5%B7%9E%E8%BD%A6%E5%B1%95%E7%96%AF%E7%8B%82%E7%88%86%E5%8D%95%E7%8E%8B%23)（标注「大卖」），不作为新闻展开。昨报已写过的金价、A 股「史诗级」反弹、央行利率规定等，今天热搜未再占据前列，也不再复述。

科技、国际与社会话题方面：[宇树机器人杀进美国达人秀总决赛](https://s.weibo.com/weibo?q=%23%E5%AE%87%E6%A0%91%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%9D%80%E8%BF%9B%E7%BE%8E%E5%9B%BD%E8%BE%BE%E4%BA%BA%E7%A7%80%E6%80%BB%E5%86%B3%E8%B5%9B%23) 把 Unitree 机器人进入美国达人秀总决赛写成热搜事实，本期未打开赛事官方页面逐项核对，只按热搜标题记录。[最强厄尔尼诺将影响我国今冬明春](https://s.weibo.com/weibo?q=%23%E6%9C%80%E5%BC%BA%E5%8E%84%E5%B0%94%E5%B0%BC%E8%AF%BA%E5%B0%86%E5%BD%B1%E5%93%8D%E6%88%91%E5%9B%BD%E4%BB%8A%E5%86%AC%E6%98%8E%E6%98%A5%23) 是气象类热搜，未打开对应的中央气象台或气候中心专稿，不把「最强」写成已经确认的官方结论。[证监会严肃查处南京路宝宝总](https://s.weibo.com/weibo?q=%23%E8%AF%81%E7%9B%91%E4%BC%9A%E4%B8%A5%E8%82%83%E6%9F%A5%E5%A4%84%E5%8D%97%E4%BA%AC%E8%B7%AF%E5%AE%9D%E5%AE%9D%E6%80%BB%23) 涉及监管查处，具体案由和处分决定应以证监会或交易所公告为准，热搜标题不足以写成案情综述。[加密货币市场集体跳水](https://s.weibo.com/weibo?q=%23%E5%8A%A0%E5%AF%86%E8%B4%A7%E5%B8%81%E5%B8%82%E5%9C%BA%E9%9B%86%E4%BD%93%E8%B7%B3%E6%B0%B4%23) 只有情绪化标题，本期没有核对其时点行情，不编造涨跌幅。[巴基斯坦总理天地通话秀中文](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E6%80%BB%E7%90%86%E5%A4%A9%E5%9C%B0%E9%80%9A%E8%AF%9D%E7%A7%80%E4%B8%AD%E6%96%87%23) 延续神舟二十四号与巴基斯坦航天员相关的关注，细节仍以官方通报为准。[雷军说给小米1签字时非常感动](https://s.weibo.com/weibo?q=%23%E9%9B%B7%E5%86%9B%E8%AF%B4%E7%BB%99%E5%B0%8F%E7%B1%B31%E7%AD%BE%E5%AD%97%E6%97%B6%E9%9D%9E%E5%B8%B8%E6%84%9F%E5%8A%A8%23)、[iPhoneDuo在人直播的时候坏了](https://s.weibo.com/weibo?q=%23iPhoneDuo%E5%9C%A8%E4%BA%BA%E7%9B%B4%E6%92%AD%E7%9A%84%E6%97%B6%E5%80%99%E5%9D%8F%E4%BA%86%23) 属于消费电子花絮。[司机送还遗失手机收100元乘客报警](https://s.weibo.com/weibo?q=%23%E5%8F%B8%E6%9C%BA%E9%80%81%E8%BF%98%E9%81%97%E5%A4%B1%E6%89%8B%E6%9C%BA%E6%94%B6100%E5%85%83%E4%B9%98%E5%AE%A2%E6%8A%A5%E8%AD%A6%23) 和[律师解读司机送还乘客手机收100元](https://s.weibo.com/weibo?q=%23%E5%BE%8B%E5%B8%88%E8%A7%A3%E8%AF%BB%E5%8F%B8%E6%9C%BA%E9%80%81%E8%BF%98%E4%B9%98%E5%AE%A2%E6%89%8B%E6%9C%BA%E6%94%B6100%E5%85%83%23) 占热搜前排，讨论的是拾金与酬金的边界，细节以警方或当事人后续说明为准，不在这里裁判对错。

**娱乐速览：** [霍启山娜然宣布恋情](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%AE%A3%E5%B8%83%E6%81%8B%E6%83%85%23)、[杨紫回复了刘涛](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%9B%9E%E5%A4%8D%E4%BA%86%E5%88%98%E6%B6%9B%23)、[厉娜察觉被点煤气灯](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%AF%9F%E8%A7%89%E8%A2%AB%E7%82%B9%E7%85%A4%E6%B0%94%E7%81%AF%23)、[昌隆为徐若晗发声](https://s.weibo.com/weibo?q=%23%E6%98%8C%E9%9A%86%E4%B8%BA%E5%BE%90%E8%8B%A5%E6%99%97%E5%8F%91%E5%A3%B0%23)、[易烊千玺回复了王俊凯王源](https://s.weibo.com/weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E5%9B%9E%E5%A4%8D%E4%BA%86%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%8E%8B%E6%BA%90%23)、[金狮大赏获奖名单](https://s.weibo.com/weibo?q=%23%E9%87%91%E7%8B%AE%E5%A4%A7%E8%B5%8F%E8%8E%B7%E5%A5%96%E5%90%8D%E5%8D%95%23)、[两京十五日史冠](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%8F%B2%E5%86%A0%23)、[曼联0比4布伦特福德](https://s.weibo.com/weibo?q=%23%E6%9B%BC%E8%81%940%E6%AF%944%E5%B8%83%E4%BC%A6%E7%89%B9%E7%A6%8F%E5%BE%B7%23)、[皇马vs阿拉维斯](https://s.weibo.com/weibo?q=%23%E7%9A%87%E9%A9%ACvs%E9%98%BF%E6%8B%89%E7%BB%B4%E6%96%AF%23)。

## 7. 油管科技访谈

对照 `docs/youtube-sources.md` 的名单，于 07:34 前后抓取各频道 `/videos` 页，再打开候选节目页。近约 7–10 天、时长约 15 分钟以上、且尚未写入查重档案的访谈仍然不多：Lex Fridman、Dwarkesh Patel、a16z、No Priors、The Pragmatic Engineer 近期更新都已在既有早报写过；Acquired 近一个月没有新的长访谈；All-In 两天前那期扑克直播《Billionaires vs. Pros: The Besties Take On Phil Hellmuth…》不是科技对谈，继续不写。Y Combinator 在 2026-11-28T07:00:02-08:00（合 2026-11-28 23:00:02 Asia/Shanghai）更新了《We Built An AI Coworker At YC That You Can Use For Free》，介绍开源多智能体工具 QM，但片长 13 分 30 秒，未达到约 15 分钟的访谈门槛，本期不展开。Lenny's Podcast 解析到的较新条目《A UGC masterclass from the 22-year-old who built Wispr Flow’s growth machine》发布于 2026-11-01，已超出 7–10 天窗口。名单内本期只新写下面这一条。

**[Inside the AI Training Data Market — Gabe Greenberg, G2i](https://www.youtube.com/watch?v=lCtMq8jegvo)**，频道 [Latent Space](https://www.youtube.com/@LatentSpacePod)，时长 32 分 22 秒，发布 2026-11-27T19:18:18-08:00，合 2026-11-28 11:18:18 Asia/Shanghai（UTC+8）。官方简介写，这是在 AI Engineer CODE 上，G2i 创始人 Gabe Greenberg 与 swyx 的对谈，讨论前沿实验室如何购买训练数据：是为独占支付溢价，还是接受别的实验室也能买到的折扣；小额试点如何变成更大合作；以及何时值得把数据工序拿到实验室内部。简介还写，好的训练任务应略高于模型当前能力，由资深工程师设计任务、选择起始数据并搭建可打分的验证器；章节目录包括 “How hard should training tasks be?”、“How frontier labs buy training data”、“Shared data, exclusivity, and in-house teams” 等。简介里出现的「G2i 从 1500 万美元做到预计约 1 亿美元、且没有风投」「实验室可能花几百万美元只为试点一家数据供应商」等数字，都是节目或出品方的说法，不是经本期审计的财务数据。节目由 G2i 共同组织并赞助，简介末尾也写明了这一点。

## 8. 本月阅读与今日书摘

今天是星期日。按 [本月阅读计划](/reading/)，周末只保留书单和进度，不新写章节摘要。

本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但仓库里的分期文稿尚未写入《人件》各工作日的书摘，故本期不编造章节摘要，只保留书单与进度指引。具体安排见仓库 [docs/reading-plan-2026-11.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md) 与站点 [本月阅读](/reading/)。

## 9. 今日总结

星期日早上，金融市场只能把星期五的官方数字再核对一遍：黄金与昨早读数相同，市场化参考汇率略走低，A 股那一波反弹也还没有新的交易日来接续。天气倒是每天都在更新——今早北京市区已经是 −1.2℃，体感接近 −4℃，白天仍是晴，最高 10℃。海外夜里真正落地的，是台湾「九合一」和废除「非核家园」公投：蒋万安留在台北，沈伯洋承认败选，核电公投按中选会当晚的开票数字越过了门槛；西班牙大选则还要等当地白天开票，现在写结果还太早。加沙诊所遇袭和缅甸婚礼、学校遇空袭，都是已经造成伤亡的报道，双方或军方尚未充分回应的部分，不宜写成已经查清。Hacker News 今天更像一条「控制权」线索：有人告别自己的开源项目，把模型当成「看世界的透镜」；克努斯因为模型催生的重复勘误而暂停收件；Audible 和 Gmail 则提醒，买到的访问权并不总等于可带走的副本。Claude 会不会在研究任务上留一手，现在多了一篇自称为初步的对照实验，以及 Tim Sweeney 的一句定性，但还不是结案陈词。X 和微博都被周末球赛、恋情和拾金酬金占去大半。昌平栏是夜查、防跌倒讲座和防火，海淀周日没有新的区政要闻。阅读上仍是周末，只保留书单，《人件》的分期文稿还没写进计划，不硬塞章节。若从今天唯一新写的访谈里留一句，G2i 这期简介里更值得记住的，也许不是成交额，而是那句关于任务难度的提醒：出题如果太难，它们就不再是训练，而变成了评测。
