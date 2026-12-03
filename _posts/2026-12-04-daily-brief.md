---
layout: post
title: "早报 · 2026-12-04"
date: 2026-12-04 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-04 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/04/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 4 日（星期五）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:36–07:37 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:36–07:37，原文页约在 07:39–07:40；X 热榜约在 07:37，相关检索约在 07:40–07:41；油管频道页约在 07:36–07:37，节目页约在 07:39–07:40。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401；美联社经由 RSSHub 的源返回 403（Cloudflare 验证页），这三家本期不列入。《纽约时报》World RSS 可用，但正文页返回 403，相关条目只根据 RSS 标题与摘要改写。BBC 中文简体 RSS 地址重定向至繁体源，本期按该源整理，部分条目另打开了简体正文页。今天是星期五早晨，写稿时当日人民币中间价（通常约 09:15 公布）和 A 股开盘（09:30）尚未公布，人民币中间价采用 12 月 3 日已公布的官方中间价，A 股采用 12 月 3 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期五早晨，证券市场尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,726.92 美元/盎司 | 较上一期早报（2026-12-03 07:34:46 Asia/Shanghai (UTC+8)）+76.61（+2.10%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3726.919922，报价单位为美元/盎司；接口 updatedAt 为 2026-12-03T23:36:44Z（合 2026-12-04 07:36:44 Asia/Shanghai）。涨跌按上一期早报入库的同源读数 3,650.31 计算。 | 采集 2026-12-04 07:36:55 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7052 | 较上一发布日（2026-12-02）的 6.7079 下调 0.0027 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。今天是星期五，写稿时当日中间价尚未公布，本条为 12 月 3 日（星期四）已公布的中间价，不是尚未发生的周五中间价。接口时间戳 tstext 为 2026-12-04 07:36:54。 | 采集 2026-12-04 07:36:54 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.674984 | 较上一期早报（2026-12-02 08:02:32 Asia/Shanghai (UTC+8)）−0.002374（−0.04%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Thu, 03 Dec 2026 00:02:31 +0000（合 2026-12-03 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Fri, 04 Dec 2026 00:35:41 +0000（合 2026-12-04 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 3 日这次日更。上一期早报入库的是 12 月 2 日那一笔读数 6.677358。 | 采集 2026-12-04 07:36:55 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,664.02 | 较昨收 3,667.76 −3.74（−0.10%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 3 日（星期四）收盘价，开盘 3,657.99，最高 3,673.76，最低 3,649.47，行情时间戳 20261203161427。今天是星期五，写稿时尚未开盘，本期采用该日收盘而非开盘或盘中价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,664.0214、−3.7337、−0.10%，价格一致。[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 本期返回 502，未能交叉核对。 | 采集 2026-12-04 07:36:54 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 11,035.20 | 较昨收 11,062.43 −27.23（−0.25%） | 同一组腾讯财经接口，12 月 3 日收盘价，开盘 11,010.16，最高 11,145.64，最低 10,996.98，行情时间戳 20261203161424。新浪财经交叉核对为 11,035.20、−27.229、−0.25%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报明显回升；市场化参考汇率略走低。A 股和人民币中间价都是 12 月 3 日那一组已公布的官方数字，不是对今天开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；接口 https://weather.cma.cn/api/weather/view?stationid=54511 于 2026-12-04 07:36:54 Asia/Shanghai（UTC+8）返回成功，lastUpdate 为 2026/12/04 07:25。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。该接口本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有降水量字段，不编造雨量。预警列表 alarm 本期为空。

**当前实况**（接口 now，源站更新 2026/12/04 07:25）：气温 −0.7℃，体感 −3.3℃，天气相关字段为东北风、风力「微风」、风速 1.3 米/秒，湿度 86%，气压 1014.0 百帕，降水量 0.0。

**今日（12 月 4 日，星期五）预报：** 白天多云，最高 10.0℃，东北风微风；夜间小雨，最低 1.0℃，东风微风。

**未来 2–3 天展望：**

- 12 月 5 日（星期六）：白天阴，最高 5.0℃，北风微风；夜间阴，最低 2.0℃，东风微风。
- 12 月 6 日（星期日）：白天雨夹雪，最高 3.0℃，北风微风；夜间小雪，最低 −2.0℃，东北风微风。
- 12 月 7 日（星期一）：白天多云，最高 2.0℃，东北风微风；夜间多云，最低 −4.0℃，北风微风。

### 海淀区与昌平区本地新闻

本地新闻列表于 07:36–07:37 前后抓取，原文页约在 07:39–07:40。已经写过的事件不重复展开。海淀区第十四次党代会此前已预告于 12 月 1 日至 4 日召开，昨早区政列表里还没有开幕稿；今早要闻栏出现 12 月 3 日见报的开幕报道，故作为新稿写入。区政要闻、通知公告等栏近期其余稿件多为已见条目，本期海淀只写这一条，不把 11 月旧闻补进目录。

#### 海淀区

**[中国共产党北京市海淀区第十四次代表大会隆重开幕](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261203_4838201.shtml)**（海淀时报；区政府要闻页标注发布时间 2026-12-03 09:06）稿件写明，大会于 12 月 2 日上午 9 时开幕。王少峰代表十三届区委作题为《勇担使命 向新而行 加快建设世界领先科技园区 奋力谱写北京率先基本实现社会主义现代化的海淀新篇章》的报告，许心超主持，王明哲、宋斌出席。报道称，大会主题是深入贯彻落实习近平总书记对北京重要讲话精神和对中关村重要指示精神，坚持以新时代首都发展为统领，加快建设世界领先科技园区。王少峰在报告中回顾过去五年，写到经济总量突破万亿元，并提到全力发展人工智能、超前布局新兴产业和未来产业等——这些表述均为区政稿口径。稿件还概述了未来五年的指导思想，强调以经济建设为中心、加快发展新质生产力。

#### 昌平区

**[区委常委会召开会议，传达学习习近平总书记近期重要讲话精神，研究「十五五」规划纲要任务分工方案等有关事项](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120221471618714/index.html)**（北京昌平 APP，2026-12-02）12 月 2 日，区委书记甘靖中主持区委常委会。会议除传达学习有关指示和会议精神外，研究了昌平区国民经济和社会发展第十五个五年规划纲要任务分工方案，要求相关单位对照分工按期完成，并加快专项规划报审，形成以纲要为统领、专项规划为支撑的规划体系。会议还听取了城乡环境高质量发展三年行动进展、2026 年生态环境损害赔偿、六届区委第十四轮巡察及区直机关党建等情况汇报；并通报纠治统计造假不到位、虚假包装项目骗取资金、考核指标脱离实际等典型问题，强调依法统计、管好项目资金、科学设置考核指标。

**[区领导到中国移动通信集团终端有限公司、中国移动数智事业部（九天公司）走访座谈](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120211071821876/index.html)**（北京昌平 APP，2026-12-02）12 月 1 日，区委副书记、区长，未来科学城党工委副书记、管委会主任刘晓东带队走访两家单位，分别与中国移动终端公司党委书记、董事长刘殿锋，以及九天公司党委书记、董事长、总经理徐海勇座谈。刘晓东介绍昌平在医药健康、先进能源、先进制造方面的布局，并提到在全市率先发布 6G 创新产业集聚区行动计划、挂牌北京 6G 实验室、建成「全球首个多频段融合 6G 试验网」等——后一组表述为区政稿口径。双方谈到希望在 6G、机器人、人工智能+等领域深化合作。

**[区领导与北京市药品监督管理局领导座谈交流](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120219253019633/index.html)**（北京昌平 APP，2026-12-02）12 月 2 日，区委书记、未来科学城党工委书记甘靖中与北京市药监局党组书记屈浩鹏座谈，市药监局局长曹巍、区长刘晓东一同参加。甘靖中谈到昌平作为医药健康产业集群主承载区，建设「生命谷」、沿京藏高速构建 G6 科创走廊，并规划中关村生命科学园、国际医疗器械城等园区。双方表示将加强市区联动，推动更多创新成果从研发走向生产和临床。

**[文明交通 共启新程！昌平区开展122「全国交通安全日」主题活动](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120215135588238/index.html)**（北京昌平 APP，2026-12-02）12 月 1 日，昌平交通管理支队在区交通安全教育基地组织「文明交通 共启新程」宣传活动，面向辖区客货运企业驾驶人代表，结合警示案例、醉酒模拟眼镜、货车盲区体验和隐患查找等互动项目开展体验式宣教。民警表示，下一步仍将围绕重点车辆和重点驾驶人群体做这类宣教。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。以下条目来自 BBC World、BBC 中文和《纽约时报》World RSS（后者只根据标题与摘要改写）。

**[Jensen Huang says AI chips were smuggled into China in bruising Senate hearing](https://www.bbc.co.uk/news/articles/cmrrgn7k29wdo)**（BBC，RSS 时间为 2026-12-04 07:02:31 Asia/Shanghai）英伟达首席执行官黄仁勋在美国参议院银行业委员会接受约三小时公开质询。他表示：「regretfully, I do believe that computers are being smuggled with our chips in it」，同时主张这类活动并非直接来自公司，而是来自客户。议员就其与被美方指称有中国情报背景的 Alice Huang 的婚外情、以及国家安全与出口管制问题追问；黄仁勋承认存在性关系，但否认分享敏感信息，并称对公司关联方将芯片转运至中国的指控，「Based on our investigation, we found no evidence that the claims were true」。报道写到，这场听证会出现在英伟达董事会在特朗普敦促下恢复其首席执行官职务之后约一周。《纽约时报》等正文页本期无法打开，不另转述。BBC 中文稍早一篇 [黄仁勋告诉国会，他不认为自己向所谓的中国间谍泄露了敏感资讯](https://www.bbc.com/zhongwen/articles/cqx2xe7x66n2o/simp) 已写过开场声明与复职背景，可与今日这篇对读；昨日早报已提过质询开始，本期补上芯片走私表态等新进展。

**[Russia strikes shopping centre as wave of deadly attacks causes chaos in Kyiv](https://www.bbc.co.uk/news/articles/ck879rx3ywxxo)**（BBC，RSS 时间为 2026-12-04 06:21:29 Asia/Shanghai）续报昨日基辅遇袭。报道称，星期四早晨基辅西北部奥博隆区一座购物中心遇袭，市长克利奇科称屋顶被击中，至少五人死亡；这是在星期三乌克兰全境据报至少 25 人死亡（其中基辅 10 人）之后的新一轮白天空袭。泽连斯基此前谴责星期三的袭击是「absolutely deliberate, brazen and vile Russian terror」。报道写到，高速喷气无人机和导弹的规模压过了防空系统。同一组稿件还提到，星期四别尔哥罗德州有平民在乌克兰无人机袭击中伤亡，俄占卢甘斯克也有人员伤亡的俄方说法。

**[Carney abandons 2030 climate target as his major projects bill advances](https://www.bbc.co.uk/news/articles/cmdx1jkl51wlo)**（BBC，RSS 时间为 2026-12-04 06:01:10 Asia/Shanghai；页面显示约 1 hour ago）加拿大总理卡尼在星期四的视频讲话中表示，加拿大将无法实现 2030 年气候目标，称既有目标「well-intentioned」，但已不适合当前挑战，并主张转向支持能源转型，而不是「简单地禁止燃油车或提高家庭和企业成本」。同一天，旨在缩短重大项目联邦审批期限的 C-39 法案在众议院勉强通过，将送交参议院；支持者认为现行审批过于复杂，批评者则认为它削弱环境规制。政府称这是「a change in process, not standards」。

**[China seeks to regulate relationships between humans and robots](https://www.bbc.co.uk/news/articles/ckpdwyxg0nn7o)**（BBC，RSS 时间为 2026-12-04 02:53:03 Asia/Shanghai）中国工业和信息化部拟就人形机器人伦理规则公开征求意见，重点是遏制其所称的「过度情感陪伴」：拟要求机器人不断提醒用户自己并非人类，并在发生身体接触前获得用户同意。工信部称，行业长期缺乏统一、严格的伦理标准，人机情感纽带的扭曲会威胁个人尊严和身心健康。报道提到，中国是全球最大的人形机器人生产国，并称今年预计产量超过 10 万台——这是报道转述的官方或行业口径。

**[Naval chief was killed during Saudi exercise, Syria says, as Houthis claim attack](https://www.bbc.co.uk/news/articles/cmwy8161dg59o)**（BBC，RSS 时间为 2026-12-04 03:10:57 Asia/Shanghai）叙利亚和沙特官方称，包括海军司令穆罕默德·沙乌德少将在内的四名叙利亚军官，在沙特一处海军基地的联合演练中死亡。叙利亚国防部长起初说是执行任务期间死亡，未披露细节；叙利亚官员向路透表示，他们死于也门胡塞武装的袭击。胡塞方面则宣称近期对两处基地的攻击造成沙特军官及其「增援力量」伤亡。叙利亚国防部另有一份说法，称星期四早晨在「海军营地」发生「一次军事项目中的意外失误」。上月两国签署防务合作协议后，有报道称叙利亚在考虑向沙特派遣部队协助应对胡塞袭击。各方说法并不一致，这里只并列记录，不作裁决。

**[Tech companies issue urgent call for advanced security over AI threat](https://www.bbc.co.uk/news/articles/cm9w9xrkqk5no)**（BBC，RSS 时间为 2026-12-03 22:55:41 Asia/Shanghai）续报昨日美国国家安全局关于转向后量子密码的建议。报道称，OpenAI、Anthropic、微软和谷歌等八家大型科技公司呼吁加强加密标准。唐宁街表示英国拥有「世界上最强的防御之一」，并称「没有迫在眉睫的风险」，同时提醒公众保持设备更新。报道写到，英国首相安迪·伯纳姆认为，人们对人工智能发展速度「都需要关注」，但不必「惊慌」。

**[Winner of Venezuela's 2024 Presidential Vote, Edmundo González, Will Return Home](https://www.nytimes.com/2026/12/03/world/americas/edmundo-gonzalez-venezuela-return.html)**（《纽约时报》World RSS，2026-12-04 03:57:54 Asia/Shanghai；正文页 403，只根据标题与摘要改写）RSS 写到，被该报称为 2024 年委内瑞拉总统选举获胜者的埃德蒙多·冈萨雷斯将回国，发生在其盟友、反对派领袖玛丽亚·科丽娜·马查多回国之后。细节以原文为准。

**[Boy drowns and thousands displaced in Gaza as heavy rain causes more flooding](https://www.bbc.co.uk/news/articles/ckx28y0zd5ero)**（BBC，RSS 时间为 2026-12-03 22:52:17 Asia/Shanghai）加沙地带本月第二次遭遇强降雨和大风。哈马斯政府下属的冬季应急委员会称，超过 4,900 个家庭流离失所，67 处营地或其他地点被淹。五岁男孩萨米尔·纳贾尔在汗尤尼斯以北一处被雨水灌满的农塘溺亡，星期四举行葬礼。汗尤尼斯的纳赛尔医院称，内科急诊帐篷进水后暂停服务。

**[Modi's bills to dramatically expand parliament cleared by lawmakers](https://www.bbc.co.uk/news/articles/c6d91e88kv40o)**（BBC，RSS 时间为 2026-12-03 18:41:17 Asia/Shanghai）印度联邦院以 177 票赞成、65 票反对通过一组扩大议会规模并重划选区的法案，获得所需的三分之二多数。法案寻求将人民院从 543 席扩大到最多 850 席，并加快三分之一席位留给女性的安排；联邦院本身仍维持 245 席。法案还须获得至少 14 个邦立法机构批准，再呈总统签署。反对党指责莫迪政府仓促重划选区以利 2029 年大选，执政的人民党否认。

其他可作背景、但不展开的条目包括：以色列前总参谋长艾森科特组阁遇到本内特最后通牒、埃塞俄比亚立法机构支持总理阿比出任总统的修宪安排、挪威罕见改换诺贝尔和平奖委员会主席，以及 BBC 所称「有记录以来最强」的厄尔尼诺推高全球气温（联合国世界气象组织口径，详见 [Record-breaking El Niño pushes global temperatures to new heights](https://www.bbc.co.uk/news/articles/cklyexwdev96o)）。

## 4. Hacker News 近期文章

首页于 2026-12-04 07:36:55 Asia/Shanghai 抓取 [Algolia 前端接口](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，共 30 条。以下先写讨论最多或分数最高的若干篇，其余用短列表。Politico 和 Bleeping Computer 的原文页返回 403，相关条目只保留标题、链接与讨论热度，不编造正文。

**[Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/)**（[HN](https://news.ycombinator.com/item?id=50744609)，722 分，397 评，发布 2026-12-03 20:26:38 Asia/Shanghai）Cloudflare 写道，公司几乎用了十年推动行业转向后量子密码，原计划 2029 年完成全面迁移，现把期限提前到 2027 年。博文把原因归于人工智能加速相关研究，并提到 12 月 2 日美国国家安全局、网络安全与基础设施安全局和白宫国家网络总监办公室的联合声明。声明一方面说新发现「影响目前使用的某些密码」，另一方面评估「不构成对该类密码的即时、普遍威胁」，同时要求加快升级。Cloudflare 称，目前约 73% 的浏览器对 Cloudflare 连接已使用后量子加密，但证书认证仍是经典算法；计划在 2027 年初开始签发基于 Merkle Tree Certificates 的后量子证书，并对代理在 Cloudflare 后的主机名提供保护。73% 和 2027 年初签发等数字均为公司博文口径。

**[Prelude 9B open European model](https://openeurollm.eu/blog/prelude-announcement)**（[HN](https://news.ycombinator.com/item?id=50749376)，719 分，177 评，发布 2026-12-04 01:32:51 Asia/Shanghai）OpenEuroLLM 联盟发布其第一个正式模型 Prelude 9B：稠密、纯文本的基座模型。公告称，权重、训练数据、配置与代码、W&B 日志和评测结果都以 Apache 2.0 开源；架构接近 Qwen 3，在欧洲超算 Leonardo 上用 1,024 块 GPU、约 10 万亿 token 训练，上下文由 4K 扩展到 256K。数据覆盖 35 种语言，顶层配比约 80% 为英语、数学和代码，其余 20% 分配给其他语言。公告强调这是基座模型，尚未做指令微调、对齐或安全过滤。多语和英语评测中的「具有竞争力」等判断，是出品方自己的评测表述。

**[How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)**（[HN](https://news.ycombinator.com/item?id=50748168)，455 分，377 评，发布 2026-12-04 00:22:57 Asia/Shanghai）Sebastian Raschka 用 Artificial Analysis Progress Index v1，把 2024 年 5 月至 2026 年 12 月开源权重模型相对专有前沿的滞后期画出来：以权重公开当天的分数，回看专有模型何时首次达到或超过同一分数。文中举例，Kimi K3.1 Pro 发布当天与 64 天前发布的 Claude Fable 5.1 相当；Llama 3.1 405B、DeepSeek-R1、Kimi K3、Amazon Ergo 在发布时分别落后 71、130、95、175 天。他写到，若干旗舰开源权重模型发布时大约落后两到六个月。文中称 2026 年 12 月 3 日 Claude Fable 5.2 以 368 分处在专有前沿，并估计中美开源权重领先者按这一尺度大约相差三个月。这些都是作者自己的计算，不是统一排行榜的官方结论。

**[MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4)**（[HN](https://news.ycombinator.com/item?id=50747624)，373 分，136 评，发布 2026-12-03 23:52:34 Asia/Shanghai）MiniMax 官方仓库介绍 M4 为原生多模态混合专家模型，总参数 2.74 万亿、每 token 激活 660 亿，上下文窗口 100 万 token，并提到 MiniMax Sparse Attention 2、把 KV 缓存卸载到 SSD 的 MFlashKV，以及先并行训练再经多教师在线蒸馏合并的强化学习策略。仓库写明「We will release the weights soon」，也就是公告时权重尚未放出。关于在昇腾 950DT 上吞吐和延迟优于许多更小开源模型跑在 GB300 上的比较，是项目自己的评测口径。

**[Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone)**（[HN](https://news.ycombinator.com/item?id=50749139)，560 分，211 评，发布 2026-12-04 01:20:53 Asia/Shanghai）Superlogical 宣布取消 Rex 等候名单，无需邀请或账号即可下载。产品被写成把终端前端和多路复用后端合在一起的「magical terminal」，有 macOS 原生应用，以及 iPhone、iPad 客户端和 Linux、Windows、FreeBSD 上的服务器，可经 SSH 或 Tailscale 连接。公告称，10 月 5 日起的公开测试向约 14 万人发出过邀请，并称现在已有数万人把它当作日常工具——这些是公司自己的说法。

**[Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange)**（[HN](https://news.ycombinator.com/item?id=50750276)，245 分，39 评，发布 2026-12-04 02:29:02 Asia/Shanghai）与 Cloudflare 那篇同属后量子转向的跟进。Tailscale 1.106 在两台均升级的设备之间，于标准 WireGuard 握手之外增加临时 ML-KEM-768 密钥协商；若有一端仍是旧版，则回退到普通 WireGuard。博文写明，目的是抵御「现在收获、将来解密」，并称与密码学者 Deirdre Connolly 一起审查了这一协议变更。

**[NixOS 26.11](https://nixos.org/blog/announcements/2026/nixos-2611/)**（[HN](https://news.ycombinator.com/item?id=50751083)，299 分，123 评，发布 2026-12-04 03:24:34 Asia/Shanghai）NixOS 26.11「Zokor」发布，发布经理为 Scrumplex 与 yayayayaka。公告称本版将提供七个月的缺陷和安全更新，至 2027-06-30；旧版 26.05「Yarara」将在 2026-12-31 后停止安全更新。自上一版以来有 3,348 名贡献者、73,910 次提交。GNOME 更新到 51「A Coruña」，GCC 到 16，LLVM 仍为 21。下一版预告为 27.05「Axolotl」。

**[Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main)**（[HN](https://news.ycombinator.com/item?id=50742379)，253 分，82 评，发布 2026-12-03 16:07:51 Asia/Shanghai）misa77 是一套偏向「一次写入、多次读取」的压缩库，作者把极高的解压吞吐放在第一位，并接受压缩更慢作为代价。README 在 Silesia 语料上的自测称，与同档 LZ4 或 zstd 相比，解压大约快 2 到 3 倍、压缩率相当；例如 level 11–13 的解压速度约为 zstd 高水平的 2.5 到 3 倍。这些数字是项目在特定机器和 lzbench 上的自测，不是本期复现的结果。

**[Redmond WA Police secretly implemented AI mass surveillance](https://eastsidewatch.com/news/2026/11/redmond-police-secretly-implemented-ai-mass-surveillance/)**（[HN](https://news.ycombinator.com/item?id=50752383)，185 分，140 评，发布 2026-12-04 04:58:47 Asia/Shanghai）Eastside Watch 报道称，华盛顿州雷德蒙德警方在未充分告知公众的情况下，把 115 台以上摄像头接入 Axon FUSUS 的 24/7 人工智能监控平台，具备车牌识别、人工智能检索和实时侦测等能力，并启用了「实时信息中心」。文章认为，这与该局自身关于技术使用须保持透明的政策不符。这是调查性报道的指控与梳理，不是已经由法院认定的结论。

**[Laravel for COBOL](https://github.com/pihedy/laravel-cobol)**（[HN](https://news.ycombinator.com/item?id=50748433)，348 分，113 评，发布 2026-12-04 00:37:44 Asia/Shanghai）仓库开篇就写明：这是非官方的讽刺项目，与 Laravel 公司无关。它把「AI 已经可以写代码，语言本身不再重要」推到极致，给 COBOL 套上一套 Laravel 风格的框架，并配上「每秒请求更少、但每条路由代码更长」的戏谑对比。适合当评论区里的玩笑来看，不必当成严肃的生产框架发布。

**[Mistral Crash Dynamics, aka Crashtral](https://mistral.ai/news/mistral-crash-dynamics/)**（[HN](https://news.ycombinator.com/item?id=50745806)，133 分，12 评，发布 2026-12-03 22:02:25 Asia/Shanghai）Mistral 发布其 Forged 系列中的物理基础模型 Crashtral，用于在数秒内预测车辆正撞时的结构变形，并称可在不同车型之间泛化撞击物理。公告称目前为早期预览，权重计划于 2027 年 1 月发布。「毫米级精度」「数秒内完成」等是公司自己的说法。

**其余首页条目：**

- [Show HN: ArchLang – floor plans as code, compiled to SVG/DXF/PDF](https://playground.archlang.uk/)（[HN](https://news.ycombinator.com/item?id=50706368)，173 分，55 评）浏览器里把平面图写成代码，现场编译为 SVG 等图纸。
- [All software sucks (2007)](https://harmful.cat-v.org/software/)（[HN](https://news.ycombinator.com/item?id=50745164)，170 分，203 评）2007 年的旧文再次上首页，讨论软件质量的老话题。
- [Steller's sea cow: First historical extinction of a marine mammal at human hands](https://www.nhm.ac.uk/discover/stellers-sea-cow-first-historical-extinction-of-marine-mammal-at-human-hands.html)（[HN](https://news.ycombinator.com/item?id=50713045)，138 分，44 评）自然史博物馆介绍斯特勒海牛被人类消灭的历史。
- [Launching S3 Wormhole](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html)（[HN](https://news.ycombinator.com/item?id=50736311)，137 分，37 评）Colin Percival 宣布 S3 Wormhole，试图降低同一区域内跨可用区传输的费用；文中提到当前跨 AZ 流量按每方向 0.01 美元/GB 计费，这是作者对 AWS 计价的转述。
- [Man Hooks Up His 1994 Jeep Cherokee to ChatGPT](https://www.thedrive.com/news/man-hooks-up-his-1994-jeep-cherokee-to-chatgpt-and-the-results-are-astounding)（[HN](https://news.ycombinator.com/item?id=50736151)，130 分，79 评）把一辆 1994 年 Jeep 接到 ChatGPT 上做语音控车的趣闻。
- [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium)（[HN](https://news.ycombinator.com/item?id=50746009)，116 分，43 评）用在学校机房的 NixOS 机群管理工具。
- [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090)（[HN](https://news.ycombinator.com/item?id=50751970)，114 分，27 评）Axel Labs 称在单张 24GB 的 RTX 4090 和一颗 CPU 上，以发布精度跑通未修改的 7480 亿参数 DeepSeek-V4.1-Flash，并公布了录像和收据；这是实验室自己的复现声明。
- [How to hard-fork to save most funds in a quantum emergency (2024)](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901)（[HN](https://news.ycombinator.com/item?id=50751763)，111 分，33 评）2024 年讨论若量子计算危及现有签名，以太坊可如何硬分叉保全多数资金。
- [macOS 27.3: New "Accessibility" Permission Warning Is Beyond Ridiculous](https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/)（[HN](https://news.ycombinator.com/item?id=50752861)，101 分，58 评）批评 macOS 新版辅助功能权限提示过于扰人。
- [Flux 3.1 Image](https://bfl.ai/blog/flux-3-1)（[HN](https://news.ycombinator.com/item?id=50750293)，87 分，19 评）Black Forest Labs 的图像模型更新。
- [This Lady Is Hitting Every Shop in NYC (2024)](https://annekadet.substack.com/p/locavore)（[HN](https://news.ycombinator.com/item?id=50702816)，84 分，36 评）2024 年旧文再上榜。
- [Critical 21-year-old Linux flaw lets hackers bypass firewall rules](https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/)（[HN](https://news.ycombinator.com/item?id=50751730)，72 分，26 评）原文页本期 403，只保留标题与讨论热度。
- [What Could Object Pascal Look Like in 2030?](https://blogs.remobjects.com/2026/12/02/a-vision-for-pascal-2030-at-ekon/)（[HN](https://news.ycombinator.com/item?id=50745638)，62 分，30 评）
- [Fingerprinting Chess Players by Their Move Timings](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings)（[HN](https://news.ycombinator.com/item?id=50747426)，61 分，20 评）
- [Jensen Huang Bombs in the Senate](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031)（[HN](https://news.ycombinator.com/item?id=50753804)，35 分，25 评，发布 2026-12-04 07:09:47 Asia/Shanghai）与上面全球头条同一事件；Politico 正文页本期 403，不展开。
- [Show HN: ArkType 3.0 – Set-theoretic precompiled TS validator](https://arktype.io/docs/blog/3.0)（[HN](https://news.ycombinator.com/item?id=50749041)，33 分，7 评）
- [Honeypots that hack the hacking agent back](https://github.com/NebuSec/ArtexPot)（[HN](https://news.ycombinator.com/item?id=50752625)，13 分，0 评）
- [Video-rate wavefront capture and replay: toward holographic telepresence](https://www.oejournal.org/oea/article/doi/10.29026/oea.2026.260001)（[HN](https://news.ycombinator.com/item?id=50753330)，7 分，2 评）
- [How I Stopped Dreading 9000-Line PRs and Remain the Engineer](https://technology.doximity.com/articles/how-i-stopped-dreading-9000-line-prs-and-remain-the-engineer)（[HN](https://news.ycombinator.com/item?id=50752914)，5 分，0 评）

## 5. X 热门与科技圈

X 趋势于 07:37 前后分别请求全球（WOEID 1）、美国（23424977）和中国（23424781）。中国这条接口返回的条目与全球热榜高度重合，不能当成中国内地自己的话题榜来用。美国榜上最显眼的是 [Huang](https://x.com/search?q=Huang)（约 31.2 万帖），与全球榜一致；此外还有 [Kennedy](https://x.com/search?q=Kennedy)、[Elizabeth Warren](https://x.com/search?q=Elizabeth%20Warren)、[Swalwell](https://x.com/search?q=Swalwell)、[Warnock](https://x.com/search?q=Warnock)、[Clean Air Act](https://x.com/search?q=Clean%20Air%20Act)、[Bitcoin](https://x.com/search?q=Bitcoin)（全球约 25.3 万帖），以及 Pepsi、YouTube TV、Iron Man、Halo、Twitch、Fulham 等消费和体育词。

黄仁勋听证会是今天美国科技和政治讨论的主轴。检索到的帖子多在转述他在参议院承认「电脑连同芯片被走私」的表态，以及「没有任何一家公司能独自阻止走私」之类引语；这些是社交平台上的二次传播，具体措辞以 [BBC 报道](https://www.bbc.co.uk/news/articles/cmrrgn7k29wdo) 为准。Warren、Swalwell、Warnock 等议员姓名同时出现在美国热榜上，讨论方向与这场质询以及国会政治重叠，但不把未核的只言片语写成结论。

[Clean Air Act](https://x.com/search?q=Clean%20Air%20Act) 在美国热榜上的另一条线，是特朗普再次签署一批赦免和减刑。有帖转述白宫官员向媒体确认，此次共 63 人，名单包括毒品犯罪和《清洁空气法》相关定罪；另有帖称其中九人与《清洁空气法》有关，完整名单当时尚未公布。这些细节仍在流传，以官方或主流报道为准，这里只记下热度从何而来。

比特币同时出现在全球和美国热榜。X 的新闻摘要和部分帖文把跌势与后量子密码警告、ETF 资金流和利率预期联系起来，但平台上的具体价位并不一致（有的写跌破 57,000 美元，X 新闻摘要又写到 53,000 美元以下），本期未用独立行情接口核对，不当成已核实的收盘或盘中价。更稳妥的读法是：同一则 NSA 建议，在 HN 和 Cloudflare、Tailscale 那边是工程迁移，在加密货币讨论里则被理解成对现有椭圆曲线和比特币安全假设的冲击。X 新闻摘要 [Tech Giants Back Urgent Shift to Post-Quantum Cryptography](https://x.com/i/trending/2127763890771755264) 与昨日已记录的 NSA 建议是同一组事件，不另当新新闻展开。

## 6. 微博热搜

接口 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch) 于 2026-12-04 07:36:55 Asia/Shanghai 返回成功。置顶政务为 [#总书记常念的县委书记#](https://s.weibo.com/weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%B8%B8%E5%BF%B5%E7%9A%84%E5%8E%BF%E5%A7%94%E4%B9%A6%E8%AE%B0%23)。[2026网络执法成效主题宣传](https://s.weibo.com/weibo?q=%232026%E7%BD%91%E7%BB%9C%E6%89%A7%E6%B3%95%E6%88%90%E6%95%88%E4%B8%BB%E9%A2%98%E5%AE%A3%E4%BC%A0%23) 位置靠前，更像主题宣传，不展开。[#央视见证领克10硬核防护#](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E8%A7%81%E8%AF%81%E9%A2%86%E5%85%8B10%E7%A1%AC%E6%A0%B8%E9%98%B2%E6%8A%A4%23) 带广告标记，不写入正文要点。

**科技、国际与社会：** [#金价翻盘了#](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7%E7%BF%BB%E7%9B%98%E4%BA%86%23) 与本期黄金较上一期早报回升约 2.1% 同向，但热搜本身不是行情来源，仍以第一节的接口读数为准。[#我国癌症从感染型向生活型转变#](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E7%99%8C%E7%97%87%E4%BB%8E%E6%84%9F%E6%9F%93%E5%9E%8B%E5%90%91%E7%94%9F%E6%B4%BB%E5%9E%8B%E8%BD%AC%E5%8F%98%23) 和 [#长寿靠的是基因还是习惯#](https://s.weibo.com/weibo?q=%23%E9%95%BF%E5%AF%BF%E9%9D%A0%E7%9A%84%E6%98%AF%E5%9F%BA%E5%9B%A0%E8%BF%98%E6%98%AF%E4%B9%A0%E6%83%AF%23) 是健康讨论，未在本期核对具体研究论文，只记录话题在榜。[#日右翼去中国使馆闹事东京难辞其咎#](https://s.weibo.com/weibo?q=%23%E6%97%A5%E5%8F%B3%E7%BF%BC%E5%8E%BB%E4%B8%AD%E5%9B%BD%E4%BD%BF%E9%A6%86%E9%97%B9%E4%BA%8B%E4%B8%9C%E4%BA%AC%E9%9A%BE%E8%BE%9E%E5%85%B6%E5%92%8E%23)、[#马克龙称要把俄罗斯赶回草原#](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%85%8B%E9%BE%99%E7%A7%B0%E8%A6%81%E6%8A%8A%E4%BF%84%E7%BD%97%E6%96%AF%E8%B5%B6%E5%9B%9E%E8%8D%89%E5%8E%9F%23)、[#纽约市长回应华裔厨师遭围殴瘫痪#](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%B8%82%E9%95%BF%E5%9B%9E%E5%BA%94%E5%8D%8E%E8%A3%94%E5%8E%A8%E5%B8%88%E9%81%AD%E5%9B%B4%E6%AE%B4%E7%98%AB%E7%97%AA%23) 都是国际或涉外社会话题在榜，具体事实未经本期逐条核对，只标明在流传。[#GTA6被曝涉台错误标识后仍未修改#](https://s.weibo.com/weibo?q=%23GTA6%E8%A2%AB%E6%9B%9D%E6%B6%89%E5%8F%B0%E9%94%99%E8%AF%AF%E6%A0%87%E8%AF%86%E5%90%8E%E4%BB%8D%E6%9C%AA%E4%BF%AE%E6%94%B9%23) 与邻近的 [#GTA6把台湾地区旗帜混进主权国家#](https://s.weibo.com/weibo?q=%23GTA6%E6%8A%8A%E5%8F%B0%E6%B9%BE%E5%9C%B0%E5%8C%BA%E6%97%97%E5%B8%9C%E6%B7%B7%E8%BF%9B%E4%B8%BB%E6%9D%83%E5%9B%BD%E5%AE%B6%23) 属于游戏地图标识争议，同样只记热搜，不把未核的截图当成事实认定。[#教师轮岗学区房还买吗#](https://s.weibo.com/weibo?q=%23%E6%95%99%E5%B8%88%E8%BD%AE%E5%B2%97%E5%AD%A6%E5%8C%BA%E6%88%BF%E8%BF%98%E4%B9%B0%E5%90%97%23) 把教师轮岗政策延伸到学区房计价，是教育与房产的交叉讨论。[#微信都适配了 抖音呢#](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E4%BF%A1%E9%83%BD%E9%80%82%E9%85%8D%E4%BA%86%20%E6%8A%96%E9%9F%B3%E5%91%A2%23) 和 [#苹果用户暂不换机等iPhone20#](https://s.weibo.com/weibo?q=%23%E8%8B%B9%E6%9E%9C%E7%94%A8%E6%88%B7%E6%9A%82%E4%B8%8D%E6%8D%A2%E6%9C%BA%E7%AD%89iPhone20%23) 是消费电子话题，后者明显带有调侃，不必当成产品日程。[#爱情公寓AI短片作者向娄艺潇道歉#](https://s.weibo.com/weibo?q=%23%E7%88%B1%E6%83%85%E5%85%AC%E5%AF%93AI%E7%9F%AD%E7%89%87%E4%BD%9C%E8%80%85%E5%90%91%E5%A8%84%E8%89%BA%E6%BD%87%E9%81%93%E6%AD%89%23) 是生成式视频再次碰到肖像和授权问题。[#女童被60岁男子多次猥亵确诊抑郁#](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E7%AB%A5%E8%A2%AB60%E5%B2%81%E7%94%B7%E5%AD%90%E5%A4%9A%E6%AC%A1%E7%8C%A5%E4%BA%B5%E7%A1%AE%E8%AF%8A%E6%8A%91%E9%83%81%23) 是重大社会案件在榜，这里只记录话题，不转述未核细节。

**续报：** [任正非感谢特朗普](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E6%AD%A3%E9%9D%9E%E6%84%9F%E8%B0%A2%E7%89%B9%E6%9C%97%E6%99%AE%23) 昨日已写，今日仍在榜，不重复展开。[#金正恩参观天津随行人员一路记笔记#](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E5%8F%82%E8%A7%82%E5%A4%A9%E6%B4%A5%E9%9A%8F%E8%A1%8C%E4%BA%BA%E5%91%98%E4%B8%80%E8%B7%AF%E8%AE%B0%E7%AC%94%E8%AE%B0%23) 是中朝访问日程里的花絮，主体访问昨日已经写过。[#巴菲特语录#](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E8%8F%B2%E7%89%B9%E8%AF%AD%E5%BD%95%23) 仍是其去世后的余波，不新开一条。

**娱乐与体育速览：** 红楼梦的小戏骨们就这样暴力长开；后会友期变质；没想到是我们冤枉了许飞；中戏演员说 600 一天没法接；那威去世；杨洋拍完吻戏为啥擦嘴；世界泳联回应张展硕夺冠；汪顺潘展乐为张展硕鼓掌；潘展乐 100 混刷新 PB 晋级；吴宜泽 6 比 5 丁俊晖晋级八强；王楚钦倒地爆冲名场面；王曼昱女单女双双线兜底；杨幂唯一尖叫年度演员；曝尖叫之夜剧王；顾居居晒青稚白小纯夏决数据；站姐因 jayjay 恋情曝光出车祸；檀健次狼爪舞最严厉的父亲；张真源被曝录全女综艺；Viper 与 BLG 的约定；奶茶大战又要来了吗；睡前 9 分钟修复皮质醇快速入睡等。

## 7. 油管科技访谈

对照 [docs/youtube-sources.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/youtube-sources.md) 的名单，于 07:36–07:37 抓取各频道 `/videos` 页，并在 07:39–07:40 打开候选节目页读取发布时间、时长和官方简介。筛选近约 7–10 天、时长约 15 分钟以上的访谈或对谈；已写过的视频不重复。Lex Fridman、Dwarkesh Patel、Y Combinator、Lenny's Podcast、The Pragmatic Engineer 今日列表顶端仍是近日已报节目。All-In 近七日列表上可见的最新长视频是扑克赛事特辑，不是科技对谈，故不展开。Acquired 仍无新的长访谈。今天合格的新访谈有三条。

**[Why ChatGPT and Claude Still Don't Write Like Humans](https://www.youtube.com/watch?v=2q3hhDDmgpQ)**（a16z；50 分 44 秒；发布 2026-12-03 07:30:01−08:00，合 2026-12-03 23:30:01 Asia/Shanghai）主持人 Olivia Moore 对话 Pangram 联合创始人兼首席执行官 Max Spero。官方简介写的是：在人工智能生成的文字、图像和视频铺开之后，问题越来越不是「人工智能是不是坏事」，而是「我们是否知道自己在看什么」。对谈谈检测如何工作、更强的模型为何不一定更难识别，以及信号如何从明显的用词（简介举了 "delve"）变成整篇文本里更细的模式；章节还涉及学校场景、YC 申请、Substack 上未披露的人工智能写作，以及 Pangram 从文本扩展到图像和视频检测。文中不转述他们在节目里的具体断言，只根据官方简介和章节目录作 brief。

**[Why AGI Misses the Real Manufacturing Problem with Lumaril Founders Ben Duffield and Mark Elliot](https://www.youtube.com/watch?v=ml0IsJkoBsw)**（No Priors；37 分 54 秒；发布 2026-12-03 03:00:33−08:00，合 2026-12-03 19:00:33 Asia/Shanghai）嘉宾是 Lumaril 创始人 Ben Duffield 与 Mark Elliot。官方简介称，节目讨论如何把人工智能带进现有工厂、定制强化学习模型如何向最优秀的人类操作员学习，以及简介所举的一个例子：在不增加新设备的情况下，一座谷物提升机吞吐量提高约 20%——这是节目或出品方的说法，不是本期独立核对的生产数据。简介还谈到熟练操作员退休带来的经验断档、再工业化为何应先从闲置工厂起步、公司按产量而非按软件收费，以及他们在 Palantir 的经历里保留和放弃了什么。最后提出：关于「工厂会自己建造自己」的 AGI 想象，漏掉了一个关键问题——谁来运营这些工厂。

**[Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](https://www.youtube.com/watch?v=lOqm7UGEbwo)**（Latent Space；1 小时 28 分 57 秒；发布 2026-12-02 18:14:34−08:00，合 2026-12-03 10:14:34 Asia/Shanghai）Octant 联合创始人兼首席执行官 Sri Kosuri 对谈。官方简介提出的问题是：会不会出现这样的情况——模型还没真正理解细胞内发生了什么，却已经擅长选择下一个实验。简介列举的话题包括：对「虚拟细胞」做神谕测试会意味着什么、为何科学方法对大语言模型可能比生物学本身更容易学、SwabSeq 如何把测序做成新冠检测平台、Octant 内部的仪器应用商店，以及 OpenADMET 如何用盲测数据评估药物发现模型。

## 8. 本月阅读与今日书摘

今天是星期五。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。具体安排见仓库 [docs/reading-plan-2026-11.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md) 与站点 [本月阅读](/reading/)。

## 9. 今日总结

星期五早晨仍是开盘前的窗口：黄金较昨早再升一截，中间价和 A 股用的是星期四已经公布的官方数字，沪深都小幅收绿。天气是多云转夜间小雨，早晨已低于 0℃，体感 −3.3℃；预报里周日会从雨夹雪转到夜间小雪。国际新闻一边是基辅购物中心再遭白天袭击，一边是黄仁勋在参议院把「芯片被走私进中国」说成他现在相信的事实——这句比昨日开场声明更硬，也把美国 X 热榜上的 Huang 推到最前。技术圈几乎被后量子密码的同一条线索串起来：NSA 的建议变成 Cloudflare 把全面迁移从 2029 年提前到 2027 年，Tailscale 则先在新版本里加上 ML-KEM。开源模型这边，Prelude 9B 把训练数据和中间检查点一并公开，Raschka 的图表则提醒：开源权重要追上专有前沿，按他的算法往往还得再等两三个月。油管上，Pangram 把问题从「要不要用人工智能」改成「你能不能看出自己在看什么」；Lumaril 那期更值得记住的，也许不是又一个工厂案例，而是那句更干的反问——若工厂真能自己建造自己，谁来操作它们。阅读上，12 月的《人件》分期文稿还没写进计划，不硬塞章节。
