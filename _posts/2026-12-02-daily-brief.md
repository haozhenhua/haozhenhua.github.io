---
layout: post
title: "早报 · 2026-12-02"
date: 2026-12-02 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-02 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/02/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 2 日（星期三）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:29–07:30 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:29–07:30，原文页约在 07:31–07:32；X 热榜约在 07:30，相关讨论约在 07:32–07:33；油管频道页约在 07:29，节目页约在 07:31。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World / International RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401；美联社经由 RSSHub 的源返回 403（Cloudflare 验证页），这三家本期不列入。《纽约时报》World RSS 可用，但正文页返回 403，相关条目只根据 RSS 标题与摘要改写。今天是星期三早晨，写稿时当日人民币中间价（通常约 09:15 公布）和 A 股开盘（09:30）尚未公布，人民币中间价采用 12 月 1 日已公布的官方中间价，A 股采用 12 月 1 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期三早晨，证券市场尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期连续三次返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,602.69 美元/盎司 | 较上一期早报（2026-12-01 07:32:31 Asia/Shanghai (UTC+8)）−53.18（−1.45%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3602.689941，报价单位为美元/盎司；接口 updatedAt 为 2026-12-01T23:29:44Z（合 2026-12-02 07:29:44 Asia/Shanghai）。涨跌按上一期早报入库的同源读数 3,655.87 计算。 | 采集 2026-12-02 07:29:57 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7069 | 较上一发布日（2026-11-30）的 6.7080 下调 0.0011 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。今天是星期三，写稿时当日中间价尚未公布，本条为 12 月 1 日（星期二）已公布的中间价，不是尚未发生的周三中间价。接口时间戳 tstext 为 2026-12-02 07:29:56。 | 采集 2026-12-02 07:29:57 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.667649 | 较上一期早报（2026-11-30 08:02:32 Asia/Shanghai (UTC+8)）+0.003736（+0.06%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Tue, 01 Dec 2026 00:02:31 +0000（合 2026-12-01 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Wed, 02 Dec 2026 00:35:41 +0000（合 2026-12-02 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 1 日这次日更。上一期早报采集时，该接口日更尚未切到 12 月 1 日，因而比较基准仍是 11 月 30 日那一笔入库读数 6.663913。 | 采集 2026-12-02 07:29:57 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,653.22 | 较昨收 3,674.49 −21.27（−0.58%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 1 日（星期二）收盘价，开盘 3,644.20，最高 3,667.18，最低 3,640.41，行情时间戳 20261201161428。今天是星期三，写稿时尚未开盘，本期采用该日收盘而非开盘或盘中价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,653.2225、−21.2697、−0.58%，价格一致。[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 本期三次请求均返回 502，未能交叉核对。 | 采集 2026-12-02 07:29:56 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 11,001.46 | 较昨收 11,153.74 −152.28（−1.37%） | 同一组腾讯财经接口，12 月 1 日收盘价，开盘 11,034.14，最高 11,137.79，最低 10,949.83，行情时间戳 20261201161415。新浪财经交叉核对为 11,001.46、−152.277、−1.37%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报继续回落；市场化参考汇率略走高。A 股和人民币中间价都是 12 月 1 日那一组已公布的官方数字，不是对今天开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；接口 https://weather.cma.cn/api/weather/view?stationid=54511 于 2026-12-02 07:29:56 Asia/Shanghai（UTC+8）返回成功，lastUpdate 为 2026/12/02 07:15。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。该接口本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有降水量字段，不编造雨量。预警列表 alarm 本期为空。

**当前实况**（接口 now，源站更新 2026/12/02 07:15）：气温 0.2℃，体感 −2.2℃，天气相关字段为东北风、风力「微风」、风速 1.0 米/秒，湿度 77%，气压 1020.0 百帕，降水量 0.0。

**今日（12 月 2 日，星期三）预报：** 白天多云，最高 9.0℃，北风微风；夜间多云，最低 0.0℃，北风 3–4 级。

**未来 2–3 天展望：**

- 12 月 3 日（星期四）：白天晴，最高 8.0℃，南风微风；夜间晴，最低 −2.0℃，南风微风。
- 12 月 4 日（星期五）：白天多云，最高 8.0℃，北风微风；夜间小雨，最低 0.0℃，东北风微风。
- 12 月 5 日（星期六）：白天小雨，最高 6.0℃，东北风微风；夜间多云，最低 −1.0℃，东北风微风。

### 海淀区与昌平区本地新闻

本地新闻列表于 07:29–07:30 前后抓取，原文页约在 07:31–07:32。已经写过的事件不重复展开。海淀区第十四次党代会此前已预告于 12 月 1 日至 4 日召开，今早区政要闻、政务动态等列表里仍未见开幕当日或其后的新稿，故不把旧预告再写一遍。

#### 海淀区

**[区委召开北部片区街镇工作座谈会议](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261201_4837706.shtml)**（[海淀时报](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261201_4837706.shtml)，发布 2026-12-01 09:10）。稿件写，11 月 30 日，区委召开北部片区街镇工作座谈会议，区委书记王少峰主持。温泉镇、清河街道、马连洼街道、上地街道、海淀镇、西北旺镇、苏家坨镇、上庄镇依次汇报。王少峰谈到整合盘活辖区资源、对接市区政策和项目、做强特色产业园区，以及发挥头部企业「链主」带动作用、壮大 OPC 新型个体经济集群等要求。区领导肖丹、齐慧超、邹凌、沈烨参加。同一栏目 11 月 30 日另有 **[区委召开西部片区街镇工作座谈会议](https://zyk.bjhd.gov.cn/ywdt/hdywx/202611/t20261130_4837427.shtml)**（海淀报，发布 2026-11-30 09:14），由四季青镇、青龙桥、香山、曙光、田村路、永定路等街镇发言，重点提到打造「畅春新园」科技文化集聚区、补齐城市功能配套，以及消防安全体检等，不展开成第二条长稿。

**[2026中关村两院科技创新和产业创新融合发展论坛举办](https://zyk.bjhd.gov.cn/ywdt/hdywx/202611/t20261130_4837434.shtml)**（海淀报，发布 2026-11-30 09:16）。稿件写，论坛于 11 月 29 日举办，北京市科委、中关村管委会党组书记、主任张继红，海淀区委书记王少峰，北京中关村学院党委书记、院长、中关村人工智能研究院理事长刘铁岩致辞；中关村人工智能研究院院长邵斌作《人工智能赋能产业创新的思考与实践》主旨报告。活动包括联合研发中心授牌、战略合作签约、智能艺术中心启动，「产业领军博士」项目发布和 Z-Hub 创新孵化生态系统发布等。王少峰称，院地双方在关键技术联合攻关、人才培养和人工智能安全治理等方面取得阶段性成果；稿件还写，海淀拟支持融合创新空间等载体，并以百年京张 AI 创新带为试点。上述项目名称和进展均为区政报道的表述。

**[北京市学习贯彻党的二十届五中全会精神宣讲团海淀区报告会举行](https://zyk.bjhd.gov.cn/ywdt/hdywx/202611/t20261130_4837431.shtml)**（海淀报，发布 2026-11-30 09:15）。稿件写，报告会于 11 月 27 日举行，市宣讲团成员、二十届中央候补委员、市科协副主席龚旗煌作宣讲，王少峰主持，区长许心超等区四套班子领导参加。会议要求把学习宣传贯彻全会精神作为重大政治任务，并对理论学习中心组、区委党校和基层党组织的学习安排提出要求。报告会后，龚旗煌到 AI 原点社区了解产业集聚与项目落地，并与创业者和基层干部座谈。会议以视频形式召开，各街镇和区属单位在分会场参加。同日栏目还有 **[区委理论学习中心组召开学习（扩大）会议](https://zyk.bjhd.gov.cn/ywdt/hdywx/202611/t20261130_4837430.shtml)**（海淀报，发布 2026-11-30 09:14），主题同属学习贯彻全会精神，不另作展开。

**征地公告：安阳西路道路工程及相关地块。** 区政府通知公告栏 12 月 1 日发布多份由北京市规划和自然资源委员会海淀分局出具的征地公告。其中 **[京（海）政地征〔2026〕21-1号](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837845.shtml)**（发布 2026-12-01 15:21）写，海淀区安阳西路（西六环–北清路）道路工程项目已经市政府批准（京政地字〔2026〕205 号），建设单位为北京海融达投资建设有限公司，土地用途为城市次干路用地，拟征收苏家坨镇北安河村经济合作社集体土地 6.0327 公顷；公告期限为 2026 年 12 月 2 日至 16 日。同批还有针对周家巷村的 [21-2 号公告](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837844.shtml)，以及 HD00-0205 街区两处市政综合服务站项目的 [22 号](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837847.shtml)、[23 号](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837846.shtml) 公告。此处只记公告本身，不是对补偿方案的评论。

#### 昌平区

**[未来科学城党工委2026年第四次全体（扩大）会议召开](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026120116313082488/index.html)**（北京未来科学城管理委员会，发布 2026-12-01）。稿件写，会议于 11 月 27 日召开，传达学习相关讲话精神，听取未来科学城 2026 年人才工作总结及 2027 年人才重点工作汇报。区委书记、未来科学城党工委书记甘靖中主持，区委副书记、区长、管委会主任刘晓东出席。会议谈到重大平台落地、人才集聚和公共服务配套，并点名清华南口国重基地、北大马池口全重基地，以及未来科学城科技文化交流中心、保利未来大都汇等项目。会议还研究了《关于深化央地协作以更高标准建设北京「廉洁工程」共建「廉洁未来」的工作方案（2026—2028年）》。项目进展和成效评估均来自这则区政报道。

**[北七家镇冠华苑西区社区 用心织密冬日民生保障网](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120109254463368/index.html)**（北京昌平 APP，发布 2026-12-01）。稿件写，该社区在供暖季开展入户摸排，重点查看独居、高龄老人的居家与用气安全，并为接收通知不便的老人建立「社区+家属」联系；同时调解一起楼上楼下噪音纠纷。这是社区服务现场稿，不是政策文件。

**[天通苑南街道「小苹果」亲子小屋公益课堂开课啦](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120115045829255/index.html)**（北京昌平 APP，发布 2026-12-01）。稿件写，面向 24 至 36 个月龄幼儿的公益亲子课在街道党群服务中心儿童之家举行，内容包括绘本阅读、手工和体能游戏，并称将常态化开展。

**[2026「创新链接」系列活动AI赋能生物医用材料与产业落地国际研讨会举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026113014035969833/index.html)**（北京昌平 APP，发布 2026-11-30）。稿件写，研讨会近日在中关村生命科学园举行，讨论人工智能与生物医用材料的融合及转化路径，并有企业路演与产学研对接。区科协称将继续搭建交流平台。同日还有 **[昌平新材料领域成果转化沙龙举办 助力新材料科研成果落地生根](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026113013563353512/index.html)**，活动在北京化工大学昌平校区举行；稿件提到沙河高教园、合成生物制造产业集聚区，以及「全市首家 AI +新材料全流程智能实验室落户沙河高教园」这一表述，这是报道中的说法。

**[区城管委召开「以租代建」模式推广会](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026120115130581459/index.html)**（区城市管理委，发布 2026-12-01）。稿件写，12 月 1 日召开「以租代建」监控租用模式推广培训会，各镇街 30 余名业务骨干参加，介绍试点街道昌盛小街用该模式建设「门前三包」智能监管场景。这是工作培训报道，不是已经全区铺开的结论。

## 3. 全球头条

BBC World、BBC 中文与《纽约时报》World RSS 于 2026-12-02 07:29:56–07:29:59 Asia/Shanghai（UTC+8）抓取成功。《卫报》World / International RSS 返回 403；路透社返回 401；美联社 RSSHub 源返回 403，这三家本期不列入。纽约时报正文页返回 403，相关条目只根据 RSS 标题与摘要改写，不假装读过全文。

**[Warren Buffett, legendary investor and the 'Oracle of Omaha,' dies at 96](https://www.nbcnews.com/business/business-news/warren-buffett-legendary-investor-oracle-omaha-dies-96-rcna130676)**（NBC News，页面可见突发标记时间为 Dec. 1, 2026, 11:05 PM UTC，合 2026-12-02 07:05 Asia/Shanghai）。这是今早最重要的突发之一，BBC World 与纽约时报 World 的 RSS 在采集时尚未出现对应条目。NBC 称，沃伦·巴菲特去世，享年 96 岁，并介绍他是伯克希尔·哈撒韦前董事长兼首席执行官；稿件引彭博亿万富豪指数，称截至 12 月其净资产为 1600 亿美元，为世界第八富。当次抓取的可见正文以生平、投资风格和既有公开言论为主，我没有在其中读到更完整的公司声明原文或去世地点的独立确认，不把其他平台转述的细节写成已核验事实。Hacker News 和 X、微博都在同一清晨迅速升温，见第 4–6 节。

**[Michael Caine Dead: Oscar-Winning Actor Of 'Hannah And Her Sisters', 'Alfie' Was 93.](https://deadline.com/2026/12/michael-caine-dead-2-1237237066/)**（Deadline，页面 datePublished 为 2026-12-01T16:49:36+00:00，合 2026-12-02 00:49:36 Asia/Shanghai）。稿件写，迈克尔·凯恩（Sir Michael Caine）于星期二在伦敦去世，享年 93 岁；家族向 Deadline 发表声明，称他「在这个早晨平静离世，一如他所愿」，在家中与妻子 Shakira 及家人在一起。报道回顾他出演超过 160 部影片，并以《汉娜姐妹》和《苹果酒屋的规则》两度获得奥斯卡最佳男配角。X 上也有一些把其去世与演艺圈内幕捆绑的帖文，来源不清，只视为流传，不写入事实。

**续报：黄仁勋到国会接受质询，并发表预先准备的书面说明。** 黄仁勋复任、与黄乐（Alice Huang）相关的调查传闻，11 月已多次写过。BBC **[Jensen Huang tells US Congress he doesn't believe he gave sensitive information to alleged China spy](https://www.bbc.co.uk/news/articles/cj5y12ge4rd3o)**（RSS 时间 Tue, 01 Dec 2026 21:10:26 GMT，合 2026-12-02 05:10:26 Asia/Shanghai）写，他于星期二在国会山与两个委员会闭门会面，并在会前公开预先准备的书面说明：不认为自己曾向黄乐提供有关英伟达或其他事项的敏感或机密信息；不认为对方是中国情报人员或间谍；也从未就她收到美国政府的防御性情报通报。他还称，就他所知，英伟达没有向其认为会把芯片转往中国的客户出售受限芯片，Megaspeed 也没有把芯片转往中国，公司遵守了适用的出口管制。书面说明同时承认他在个人生活上「犯了严重错误」。中国予以否认，称相关间谍指控是「毫无根据的臆测」。BBC 中文 **[黄仁勋涉「中国间谍」争议，赴国会接受质询](https://www.bbc.com/zhongwen/articles/cq8e0yexzd5go/simp)** 补充，闭门会由众议院外交委员会与中国问题特别委员会举行；黄仁勋还计划于星期四出席参议院银行委员会听证会，这将是他首次在国会公开作证。议员们的质疑、以及「芯片是否被转用于中国」等说法，仍是质询中的问题，不是已经查清的结论。

**续报：金正恩国事访问首日，习近平面谈并称「坚定支持」不会改变。** 昨报已写到他乘专列出发、预计星期四返回。BBC **[China's Xi Jinping vows 'firm support' to Kim Jong Un on first day of North Korean leader's state visit](https://www.bbc.co.uk/news/articles/c6zjrp3lk84zo)**（英文稿页面可见更新；RSS 时间 Tue, 01 Dec 2026 12:57:05 GMT，合 2026-12-01 20:57:05 Asia/Shanghai）写，这是金正恩执政约 15 年来首次对华国事访问。中方媒体引述习近平称，「我们坚定支持金正恩总书记领导朝鲜社会主义事业，这一点不会改变」；金正恩则称中国是「最可信赖、可以依靠」的邻邦。稿件还写，欢迎仪式在人民大会堂举行，金正恩与妻子李雪主走红毯。行程仍卡在习近平前往佛罗里达出席二十国集团峰会、并将与特朗普会面之前约两周。BBC 中文有综述 **[金正恩国事访问中国并与习近平会谈 目前我们都知道什么](https://www.bbc.com/zhongwen/articles/ck4gnjx4xee0o/simp)**。纽约时报 RSS **[What Did North Korea’s Kim Jong-un Get in Beijing?](https://www.nytimes.com/2026/12/01/world/asia/kim-jong-un-beijing-status-xi-nuclear.html)** 从金正恩寻求被接受为拥核国家、以及他对中国和俄罗斯的战略价值来写同一行程，正文页返回 403，不展开未读到的细节。

**续报：艾森科特称已与反对内塔尼亚胡的政党谈妥联合组阁。** 既有报道曾写到加迪·艾森科特（Gadi Eisenkot）仍在谈判、联合政府并未谈成。纽约时报 World RSS **[Israel’s Eisenkot Poised to Form New Government Without Netanyahu](https://www.nytimes.com/2026/12/01/world/middleeast/eisenkot-coalition-forming-new-government.html)**（Tue, 01 Dec 2026 19:38:42 +0000，合 2026-12-02 03:38:42 Asia/Shanghai）摘要写，艾森科特称已与反对本雅明·内塔尼亚胡的政党达成联合协议，投票和权力交接可能在数日内到来。正文页返回 403，只按标题与摘要记下这一节点，不把组阁写成已经完成。同日另一则 RSS **[Will Israel Get a New Prime Minister, or Will There Be New Strikes on Iran?](https://www.nytimes.com/2026/12/01/world/middleeast/netanyahu-eisenkot-iran.html)** 把组阁争夺与对伊朗动向并列，同样只读到摘要。

**[Israeli extremists set fire to West Bank churches as US envoy condemns 'disgusting acts'](https://www.bbc.co.uk/news/articles/cmn907005893o)**（BBC，RSS 时间 Tue, 01 Dec 2026 13:46:27 GMT，合 2026-12-01 21:46:27 Asia/Shanghai）。报道写，约旦河西岸两座教堂遭破坏，其中一座损毁严重，袭击者留下「圣战」字样涂鸦；美国相关使者谴责这些行为「令人厌恶」。纽约时报 RSS **[Israeli Extremists Attack 2 Churches in West Bank](https://www.nytimes.com/2026/12/01/world/middleeast/west-bank-settlers-violence.html)** 摘要称，当地官员指建筑物被破坏并纵火，美国大使称「以色列恐怖分子」应对此负责，并呼吁以色列逮捕肇事者。正文页 403，细节以 BBC 为准。

**[UN says Israel and Hezbollah may have committed war crimes in Lebanon conflict](https://www.bbc.co.uk/news/articles/cqj6l9z18rn5o)**（BBC，RSS 时间 Tue, 01 Dec 2026 17:47:29 GMT，合 2026-12-02 01:47:29 Asia/Shanghai）。这是联合国人权机构的调查结论表述：在以色列与真主党的冲突中，双方都可能实施了战争罪。以色列拒绝该报告，指其有偏见，并称联合国人权办公室的信息是「恐怖主义有好处」。纽约时报 RSS 有同题报道，正文页 403。这是调查报告的判断，不是已生效的司法判决。

**续报：西班牙人民党获胜后，费霍称要组建「稳定政府」，而不是「不惜一切抓住权力」。** 昨报已写到计票、桑切斯辞去社会党领袖，以及 PP 仍需与 Vox 谈判。BBC **[Spain's vote-winner vows to govern but not cling to power at all costs](https://www.bbc.co.uk/news/articles/cm1ew48pzg1jo)**（RSS 时间 Tue, 01 Dec 2026 15:36:57 GMT，合 2026-12-01 23:36:57 Asia/Shanghai）写，阿尔贝托·努涅斯·费霍表示，希望把选举胜利变成「目标是治理、而不是不惜一切抓住权力」的稳定政府；人民党尚未单独过半，仍需反移民的 Vox 支持。他未点名 Vox，但称已经拥有获得多数所需席位的 72%，将「迎接挑战」。Vox 领导人圣地亚哥·阿瓦斯卡尔已表明，将推动本国优先、减税和「再移民」（遣返移民）等基本诉求。组阁协议仍未谈成。

**[More than 220 migrants die after boat capsizes off Mauritania, official says](https://www.bbc.co.uk/news/articles/cqkg7d1z4yv1o)**（BBC，RSS 时间 Tue, 01 Dec 2026 17:24:49 GMT，合 2026-12-02 01:24:49 Asia/Shanghai）。一名官员称，一艘驶向西班牙加那利群岛的船在毛里塔尼亚附近倾覆，超过 220 名移民死亡。报道把它放在这条危险航线近期一连串悲剧之中。遇难人数以官方当时的说法为准，后续核查可能还会变化。

**[Mass trial of more than 560 alleged gang members begins in El Salvador](https://www.bbc.co.uk/news/articles/cmn50lx161g2o)**（BBC，RSS 时间 Tue, 01 Dec 2026 22:32:29 GMT，合 2026-12-02 06:32:29 Asia/Shanghai）。报道写，萨尔瓦多对 560 多名被指为帮派成员的人开始大规模审判；其中许多人已被羁押多年，尚未被起诉，也尚未向其出示证据。这是开庭节点，不是已经宣判。

## 4. Hacker News 近期文章

首页来自 [Algolia 前端接口](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集于 2026-12-02 07:29:56–07:30:00 Asia/Shanghai（UTC+8），共 30 条。下面先写讨论最热或最值得展开的条目，并同时给出原文与 [HN 讨论](https://news.ycombinator.com/)；其余用短列表。时间已换算为 Asia/Shanghai（UTC+8）。《Cause of FAA systems failure…》原文页返回 403，仍予列出；Advent of Code 首页返回 202 且正文为空，只根据 HN 条目记下活动本身；Amazon S3 更新页本次抓取失败，短列表从略。

**[Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)**（[HN 讨论](https://news.ycombinator.com/item?id=50718402)，781 分，335 条评论，提交 2026-12-02 01:52:30 Asia/Shanghai）。亚马逊 Frontier Model Research 于 2026-12-01 发布介绍页，称 Ergo 是面向企业代理和软件工程的「完全开放权重」模型，架构为混合专家（MoE）Transformer：总参数 1.1 万亿，每个 token 激活 550 亿，上下文窗口 100 万 token，最大输出 12.8 万 token。介绍页还写，它在 Amazon Bedrock 上由 Trainium3 提供服务，输出速度超过每秒 400 个 token，定价为每百万输入 token 1 美元、每百万输出 token 3 美元；权重可从 Hugging Face 下载，并支持 SGLang、vLLM。基准方面，亚马逊称它在其所列七项编码基准上是「美国开放权重模型中的第一」，DeepSWE pass@1 为 74.2%，在其对比表里低于 Kimi K3.1 Pro 的 77.9%，但高于所列若干闭源对照；内部 held-out 集 FMR-Bench 上，Ergo 为 65.4%，低于 Opus 5.5 的 85.3% 和 GPT-6 Astra 的 80.8%，但高于其所测其他开放权重模型和上一代闭源模型。以上规格、速度、定价和分数都是出品方自己的说法与测评，不是本期的独立复现。

**[Cryptopocalypse](https://www.argmin.net/p/cryptopocalypse)**（[HN 讨论](https://news.ycombinator.com/item?id=50716305)，429 分，247 条评论，提交 2026-12-01 23:37:49 Asia/Shanghai）。Ben Recht 在 argmin 的文章，批评围绕「人工智能公司是否已破解加密」的传言。他回顾，感恩节期间斯科特·亚伦森（Scott Aaronson）的博文和随后的社交讨论，催生了「某家公司已破解 2048 位 RSA」这类传言；而 Anthropic 于星期一公布的实际结果，在他看来只是一个「银河系尺度」的拟多项式时间量子算法，并称「这根本算不上什么结果」。文中还提到 Shor 算法早已在理论上威胁 RSA，但实用量子计算机仍未出现——这是作者的技术判断。他把论文结果、晚宴交谈和谣言区分开来，本期也不把「加密已被破解」写成事实。

**[Michael Caine has died](https://deadline.com/2026/12/michael-caine-dead-2-1237237066/)**（[HN 讨论](https://news.ycombinator.com/item?id=50717648)，418 分，155 条评论，提交 2026-12-02 01:09:12 Asia/Shanghai）。与全球头条为同一条讣告，HN 上的讨论随 Deadline 的家族声明展开，这里不重复生平。

**[Ty 1.0: Fast Python type checker and language server](https://astral.sh/blog/ty-1.0)**（[HN 讨论](https://news.ycombinator.com/item?id=50717444)，367 分，92 条评论，提交 2026-12-02 00:55:20 Asia/Shanghai）。Astral（uv、Ruff 的开发商）宣布 ty 1.0，称这是用 Rust 编写的 Python 类型检查器与语言服务器，已可在生产环境使用，并可作为 mypy、Pyright、Pyrefly 的替代。博客写，ty 现已成为 OpenAI 默认且部署最广的类型检查器，覆盖「数千万行」关键 Python；内部迁移的中位加速为 24 倍，提示噪声减少 73%。这些采用规模和速度数字都是 Astral 自己的说法。安装方式包括 `uv tool install ty@latest` 和 VS Code 扩展。

**[Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)**（[HN 讨论](https://news.ycombinator.com/item?id=50717029)，311 分，137 条评论，提交 2026-12-02 00:27:59 Asia/Shanghai）。Requesty 的文章根据 2026 年 10 月 24 日至 11 月 22 日共 30 天的编码代理流量，比较默认提示缓存 TTL：在 5 到 30 分钟的停顿里，Claude 一侧有 15.2% 的账单花在重建过期缓存上，GPT 一侧是 0.8%；超过 30 分钟后两边都失效，占比接近（文章写 Claude 7.8%、GPT 8.5%）。作者把差异主要归结为默认 TTL（5 分钟对 30 分钟），而不是费率乘数不同。这是一家代理路由服务商基于自身流量的测量，不是两家实验室的官方账单说明。

**[Advent of Code 2026](https://adventofcode.com/)**（[HN 讨论](https://news.ycombinator.com/item?id=50698717)，298 分，486 条评论，提交 2026-11-30 19:52:50 Asia/Shanghai）。年度编程谜题活动上线，是本期首页评论数最多的条目。采集时活动首页返回 202 且正文为空，不编造题目内容，只记下活动已经开始、讨论集中在解题语言、节奏和规则。

**[Goals don't work. Rely on your values](https://adam.ci/train/goals-do-not-work/)**（[HN 讨论](https://news.ycombinator.com/item?id=50713342)，388 分，154 条评论，提交 2026-12-01 19:00:09 Asia/Shanghai）。Adam Arutyunov 的个人写作：目标可以提供方向，但「设定目标」并不等于能够达成；他主张把规划建立在已经在做的事和价值观上，而不是一份与日常脱节的愿望清单。这是一篇方法论随笔，不是实证研究报告。

**[Micromorts – visualizing your chances of dying doing everyday activities](https://hugo0.com/micromorts)**（[HN 讨论](https://news.ycombinator.com/item?id=50715275)，284 分，151 条评论，提交 2026-12-01 22:13:59 Asia/Shanghai）。页面用「微死亡」（micromort，百万分之一的死亡概率）比较飞行、职业、运动和手术等风险，并称收录 177 项，每条都引用原始来源、给出 90% 区间，数据以 CC BY 4.0 发布。具体数字以页面及其引注为准，这里不转抄表中数值。

**[ATProto's private data protocol is now in beta](https://atproto.com/blog/the-spaces-public-beta-is-now-live)**（[HN 讨论](https://news.ycombinator.com/item?id=50719485)，170 分，68 条评论，提交 2026-12-02 03:07:37 Asia/Shanghai）。AT Protocol 团队宣布 Spaces 公开测试：让应用可以把数据分享给特定人群，而不是整个公开网络，从个人日记到数千人的社区都可以是一个 space。博文称，这是协议自创立以来最大的一次扩展；公开测试意味着开发者可以构建并发布 spaces 应用，现有账户即可登录。文中还写，Bluesky 及其他基础设施已启用支持，发布 24 小时内超过 1300 个 PDS 主机打开了该功能——这是出品方的统计。

**[Warren Buffett has Died](https://www.nbcnews.com/business/business-news/warren-buffett-legendary-investor-oracle-omaha-dies-96-rcna130676)**（[HN 讨论](https://news.ycombinator.com/item?id=50722372)，168 分，17 条评论，提交 2026-12-02 07:09:16 Asia/Shanghai）。条目很新，评论还不多，但与今早全球突发为同一件事，不在这里重写讣告。

**[CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)**（[HN 讨论](https://news.ycombinator.com/item?id=50717614)，161 分，39 条评论，提交 2026-12-02 01:06:27 Asia/Shanghai）。Google DeepMind 介绍 CellGemma，称其基于 Gemma 4 E4B 架构，训练数据超过 5.64 亿个细胞状态，用于预测细胞对四类生物学干预的反应，并可在单台工作站上做大规模虚拟筛选。博文还写，与学术合作者在实验室验证预测时，识别出能使先前耐药肿瘤细胞对人类 CAR-T 更敏感的候选药物。这些数字和实验结论都是出品方及其合作者的说法。

**[GTA 6 and the weaponization of copyright](https://blog.dera.page/posts/gta-6-weaponization-of-copyright/)**（[HN 讨论](https://news.ycombinator.com/item?id=50720975)，128 分，109 条评论，提交 2026-12-02 05:01:18 Asia/Shanghai）。作者 Mubelotix 写，自己出于技术兴趣 fork 了实验性重编译项目 VIctory，并未编写或运行其中代码，却在 12 月 1 日收到 GitHub 的下架通知；该 fork 网络约有 1000 个仓库。文章称，Take-Two 近两周对独立重编译项目发起版权执行，GitHub 在四份通知中报告约 10,100 次仓库移除。作者承认公司有理由反对泄露的 GTA 6 构建版被擅自传播，但认为执法范围扩到独立开发的软件，是更有争议的一步。仓库数量来自作者对 GitHub 通知的转述。这与此前写过的游戏发售报道不是同一件事。

**其余首页短列表：**

- [Cause of FAA systems failure that grounded flights identified, L3Harris says](https://www.local3news.com/regional-national/cause-of-faa-systems-failure-that-grounded-flights-nationwide-identified-contractor-says/article_194bc6e5-67cd-57e0-9cf9-ee66f381e067.html)（[HN](https://news.ycombinator.com/item?id=50710127)，184 分，173 评，2026-12-01 10:45:29 Asia/Shanghai）。承包商 L3Harris 就导致全美航班停飞的 FAA 系统故障给出原因说明。原文页本次返回 403，只按标题记下，不转述未读到的原因细节。
- [Roald Dahl's contribution to neurosurgery: the Wade-Dahl-Till shunt](https://pmc.ncbi.nlm.nih.gov/articles/PMC3029661/)（[HN](https://news.ycombinator.com/item?id=50681678)，147 分，39 评）。医学史文章，谈达尔参与的脑积水分流装置。本次打开原文时落到验证页，不展开。
- [Bacteria linked to inflammatory bowel disease identified with help from gamers](https://today.ucsd.edu/story/bacteria-linked-to-inflammatory-bowel-disease-identified-with-help-from-millions-of-gamers)（[HN](https://news.ycombinator.com/item?id=50720734)，64 分，19 评）。加州大学圣迭戈分校新闻稿，称借助游戏玩家的力量识别与炎性肠病相关的细菌。
- [The invention of the supermarket](https://www.worksinprogress.news/p/the-invention-of-the-supermarket)（[HN](https://news.ycombinator.com/item?id=50715208)，47 分，13 评）。超级市场起源的历史文章。
- [Z2RAM Claims SRAM Memory Speeds at Much Greater Density](https://spectrum.ieee.org/sram-memory-z2ram)（[HN](https://news.ycombinator.com/item?id=50720630)，47 分，10 评）。IEEE Spectrum 报道一种声称兼具 SRAM 速度与更高密度的存储器，标题中的性能是相关方的说法。
- [Unnatural Maths](https://www.lrb.co.uk/blog/2026/december/unnatural-maths)（[HN](https://news.ycombinator.com/item?id=50720969)，40 分，13 评）。《伦敦书评》博客的数学随笔。
- [The cost of a story, and how it’s gone since we removed the paywall](https://www.sltrib.com/annual-report-2026/)（[HN](https://news.ycombinator.com/item?id=50721097)，38 分，13 评）。《盐湖城论坛报》谈取消付费墙之后的成本与读者情况。
- [Caveling-2-Mini (post-trained/fine-tuned Inkling-2-Mini)](https://caveman.so/news/introducing-caveling-2-mini)（[HN](https://news.ycombinator.com/item?id=50721160)，38 分，8 评）。对 Inkling-2-Mini 做后训练或微调的新模型发布说明，规格以出品方页面为准。
- [TCP/IP over the air with LinHT](https://m17project.org/2026/11/27/tcp-ip-over-the-air-with-linht/)（[HN](https://news.ycombinator.com/item?id=50687515)，96 分，17 评）。业余无线电项目，通过 LinHT 在空中跑 TCP/IP。
- [Baggins End](https://www.bagginsend.net/)（[HN](https://news.ycombinator.com/item?id=50713737)，85 分，41 评）。站点名作为标题出现在首页，讨论指向该页面本身。
- [How Neo4j built a graph database in 20 years and 10 weeks](https://gdb-engines.com/blog/how-neo4j-built-a-graph-database/)（[HN](https://news.ycombinator.com/item?id=50611496)，78 分，27 评）。Neo4j 产品史回顾。

## 5. X 热门与科技圈

X 趋势采集于 2026-12-02 07:30 左右 Asia/Shanghai（UTC+8），分别查询全球（WOEID 1）、美国（23424977）和中国（23424781）；中国接口本期返回的榜单与全球高度重合，不能把它当成一份独立的「中国区热榜」。帖文检索约在 07:32–07:33。未核实的传言只标明在流传。

全球与美国榜上，占首位的是两条讣告。全球趋势里，[Michael Caine](https://x.com/search?q=Michael%20Caine) 显示约 51.7 万条，[Warren Buffett](https://x.com/search?q=Warren%20Buffett) 约 1.9 万条，并连带 [Berkshire Hathaway](https://x.com/search?q=Berkshire%20Hathaway)、[Omaha](https://x.com/search?q=Omaha)、日文「投资之神」「沃伦·巴菲特氏」等；美国榜还出现 [Oracle of Omaha](https://x.com/search?q=Oracle%20of%20Omaha) 和 [Rest in Peace](https://x.com/search?q=Rest%20in%20Peace)。帖文检索里，大量账号用几乎相同的句子转发「巴菲特 96 岁去世、由伯克希尔确认」——这些转帖本身不能代替新闻机构的原文，事实仍以第 3 节的 NBC 稿为准。迈克尔·凯恩的讨论里，家族「平静离世」的说法与 Deadline 一致；另有把此事写成演艺圈阴谋或名人崩溃的帖文，来源不清，只视为流传。

美国榜上的 [Schumer](https://x.com/search?q=Schumer)（约 14.2 万条）和黄仁勋国会质询是同一条线。美国之音中文 [帖文](https://x.com/VOAChinese/status/2127751948745200120) 写，质询重点不在个人丑闻，而在中国是否获取了美国最先进的芯片。也有帖文转述参议员民主党领袖查克·舒默（Chuck Schumer）的批评，要求公布英伟达与 Megaspeed、黄乐之间的往来——这是政客表态，不是调查结论。黄仁勋预先准备的书面说明，已在第 3 节按 BBC 写出。

科技圈里，美国趋势出现 [Ergo](https://x.com/search?q=Ergo)（约 1.6 万条）。讨论焦点是亚马逊把 Ergo 作为开放权重模型发布，以及介绍页上的基准数字；有人把它和 GPT-6 Astra、Claude Opus 5.5 直接对比。这些对比用的是亚马逊自己公布的分数，或二次转写，不能当成第三方跑分已经完成。X 的新闻摘要页也把 [Amazon Releases Ergo, Top U.S. Open AI Model for Coding](https://x.com/i/trending/2127200850527539638) 和 [Warren Buffett Dies at 96, Ending an Investing Era](https://x.com/i/trending/2127905855760749037) 列为最近故事；后者把「在奥马哈家中平静去世」写进摘要，这一细节我未在当次打开的 NBC 可见正文里读到，不当作已核验事实。

## 6. 微博热搜

接口 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch) 于 2026-12-02 07:29:57 Asia/Shanghai（UTC+8）返回成功。下面区分置顶或政务、自然热搜与广告；娱乐和体育放进速览。

**置顶 / 政务：** [#朱德同志的一生是光辉战斗的一生#](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E5%BE%B7%E5%90%8C%E5%BF%97%E7%9A%84%E4%B8%80%E7%94%9F%E6%98%AF%E5%85%89%E8%BE%89%E6%88%98%E6%96%97%E7%9A%84%E4%B8%80%E7%94%9F%23)（热，接口同时给出原帖 http://weibo.com/2656274875/RtW5G4Lpa）。这是纪念性政务置顶，不是自然热搜。

**重点：**

- [巴菲特去世](https://s.weibo.com/weibo?q=%E5%B7%B4%E8%8F%B2%E7%89%B9%E5%8E%BB%E4%B8%96) 高居实时榜第一（接口热度值 6,112,795，标记「新」），同榜还有「股神巴菲特讣告」「巴菲特生平」。国内讨论与国际讣告同步出现，事实仍以第 3 节的新闻稿为准，不把热搜词条里的细节当成补充确认。
- [黄仁勋穿西装打领带抵达美国国会](https://s.weibo.com/weibo?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E7%A9%BF%E8%A5%BF%E8%A3%85%E6%89%93%E9%A2%86%E5%B8%A6%E6%8A%B5%E8%BE%BE%E7%BE%8E%E5%9B%BD%E5%9B%BD%E4%BC%9A) 与第 3 节国会质询为同一事件，这里只记热度，不重复书面说明。
- [DeepSeek开源昇腾推理代码](https://s.weibo.com/weibo?q=DeepSeek%E5%BC%80%E6%BA%90%E6%98%87%E8%85%BE%E6%8E%A8%E7%90%86%E4%BB%A3%E7%A0%81)（标记「新」）。热搜词本身表明讨论集中在 DeepSeek 与昇腾生态的推理代码开源，本期未能打开可核对的官方说明或代码仓库页面，只记下话题在流传，不把开源范围、性能或适用硬件写成已核验事实。
- [半导体设备千亿订单待国产核心零部件](https://s.weibo.com/weibo?q=%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%AE%BE%E5%A4%87%E5%8D%83%E4%BA%BF%E8%AE%A2%E5%8D%95%E5%BE%85%E5%9B%BD%E4%BA%A7%E6%A0%B8%E5%BF%83%E9%9B%B6%E9%83%A8%E4%BB%B6)（标记「新」）。这是产业政策或供应链话题，标题中的「千亿」来自热搜表述，未在本期核对原始订单数据。
- [日本推人事件致3.8万人受影响](https://s.weibo.com/weibo?q=%E6%97%A5%E6%9C%AC%E6%8E%A8%E4%BA%BA%E4%BA%8B%E4%BB%B6%E8%87%B43.8%E4%B8%87%E4%BA%BA%E5%8F%97%E5%BD%B1%E5%93%8D) 与「日本推人下站台男子称清楚可能致死」并列出现。数字和案情应以可核对的新闻稿为准，热搜词不宜单独当成完整案情。
- [Anthropic到底给了唐飞虎多大筹码](https://s.weibo.com/weibo?q=Anthropic%E5%88%B0%E5%BA%95%E7%BB%99%E4%BA%86%E5%94%90%E9%A3%9E%E8%99%8E%E5%A4%9A%E5%A4%A7%E7%AD%B9%E7%A0%81)（标记「新」）。这是关于人才或薪酬的传闻性话题，未核实，只视为在流传。

**广告：** 第 4 位 [华为见非凡品牌计划](https://s.weibo.com/weibo?q=%E5%8D%8E%E4%B8%BA%E8%A7%81%E9%9D%9E%E5%87%A1%E5%93%81%E7%89%8C%E8%AE%A1%E5%88%92) 标记为「官宣」，按广告或品牌投放处理，不写入要点。

**速览：** 娱乐与影视占了榜单的很大一块，包括「杉杉来了赶上好时候了」「黄景瑜对王楚然秒变温柔」「王力宏称结婚因不愿放弃孩子」「这竟然是赵本山家晚饭吃的菜」「傅如乔退圈」「冯小刚赴美陪伴徐朵上学」等。社会与消费话题有「哈尔滨一初中2026级新生仅3人」「杭州一电车起火193秒发生7次爆炸」「雷克萨斯卖不动了」「工作人员解释乳腺彩超为何配备男医生」。体育方面，「U17世界杯亚洲仅日本进16强」「詹俊谈U17男足2比4塞尔维亚」「U17国足球员哭了」集中在同一场比赛。这些条目不逐一核实细节。

## 7. 油管科技访谈

频道视频页于 07:29 前后抓取，节目页约在 07:31。时长约 15 分钟以上、近约 7–10 天内的新访谈才展开；已经写过的同一条视频不重复。Y Combinator 的 *[We Built An AI Coworker At YC That You Can Use For Free](https://www.youtube.com/watch?v=2e0fJekCBxk)* 介绍开源代理框架 QM，但片长 13 分 30 秒，未达到约 15 分钟的访谈门槛，本期不展开。All-In 近几天更新的是一期与职业牌手的现场扑克，不是科技访谈，不写入正文。名单内本期新写下面三条。

**[Threat of Superintelligent AI and the Future of Human Civilization | Lex Fridman Podcast #506](https://www.youtube.com/watch?v=69lmLakvDdE)**（[Lex Fridman](https://www.youtube.com/@lexfridman)，3:40:01，发布 2026-12-01T12:53:53-08:00，合 2026-12-02 04:53:53 Asia/Shanghai）。官方简介写，嘉宾是 AI 研究者、AI Futures Project 执行主任丹尼尔·科科塔伊洛（Daniel Kokotajlo），也是 *AI 2027* 的主要作者和 *AI 2040* 的合作者；节目讨论超级智能过渡可能如何展开。章节目录包括「AI swarm attack」的细节、他对未来的噩梦场景、离开 OpenAI、人工智能取代工作、「永久性独裁」、中美人工智能竞赛、「2028 年前的不可逆点」、兵棋推演、意义危机、意识，以及大过滤器与善恶。这些都是节目标题和出品方对谈议程，不是对其中判断的核验。

**[Why AI Could Help Players Build the Next Minecraft?](https://www.youtube.com/watch?v=5SLCzk56hb8)**（[a16z](https://www.youtube.com/@a16z)，44:16，发布 2026-12-01T07:30:03-08:00，合 2026-12-01 23:30:03 Asia/Shanghai）。频道列表页标题是 *How Spawn Uses Claude to Build Games and Run the Company*，节目页标题以 Minecraft 作比。简介写，a16z 的 Anish Acharya 与 Josh Elman 对话 Spawn 创始人 Jacob Sansbury，并现场用与人工智能代理对话的方式改一个多人游戏的世界、规则和机制。他们还谈到这家「代理很重」的公司：人工智能承担工程、支持和运营中的部分工作，但人类仍要决定哪些问题值得解决。章节里有「一小时内交付的代理」「一部宪章加上每一条被记录的决策」「没有人工代码审查」、引擎被重建五次，以及「GTA 6 会不会是最后一款伟大的手作游戏」。简介中的工作方式和产品能力，是节目与出品方的陈述。

**[How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero](https://www.youtube.com/watch?v=RxhG9QCs7bI)**（[Latent Space](https://www.youtube.com/@LatentSpacePod)，28:59，发布 2026-12-01T12:17:41-08:00，合 2026-12-02 04:17:41 Asia/Shanghai）。简介写，这是在 AI Engineer CODE 上对 Google DeepMind 的 Melvin Johnson 与 Omar Sanseviero 的访问，谈 Gemini 4 如何学习做真正的工程工作。出品方特别说明：Gemini 4 Neon 是在这次谈话录制之后发布的，主持人开场会提到它的 Blender 演示，因此不宜把节目当成对发布当日新闻的复述。议题包括 Carbon 与 Hydrogen 该在什么任务上用哪一个模型、为什么「补丁正确」仍可能过不了可合并测试、代理接手持续数日的工程任务时会怎样变化，以及「10 万以上内部 Antigravity 用户如何影响后训练」、TPU 协同设计和 Decisions API。内部用户规模等数字是节目简介中的出品方说法。Gemini 4 Neon 本身此前已写过发布，本期只写这档新访谈，不重讲发布稿。

## 8. 本月阅读与今日书摘

今天是星期三。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。具体安排见仓库 [docs/reading-plan-2026-11.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md) 与站点 [本月阅读](/reading/)。

## 9. 今日总结

星期三早晨仍是开盘前的窗口：黄金较昨早再落一截，中间价和 A 股用的是星期二已经公布的官方数字，深证那一档回撤更明显一些。天气则转到多云，早晨 0.2℃，体感仍在 0℃ 以下，周末之前的预报里开始出现小雨。国际新闻被两则讣告打断——巴菲特和迈克尔·凯恩的消息几乎同时占领 X 和微博，而真正仍在推进的，是黄仁勋到国会提交书面说明、金正恩与习近平完成国事访问首日会谈，以及西班牙、以色列的组阁还没有收束。技术圈的头条则是亚马逊把 Ergo 作为开放权重模型放出来，Hacker News 上把它和缓存 TTL、Python 类型检查器放在同一块屏幕里；加密「已被人工智能破解」的说法，今天更多是被当作需要降温的传言。海淀栏是街镇座谈、中关村两院论坛和征地公告，党代会开幕稿仍未出现；昌平则是科学城人才会和社区供暖、托育一类冬日服务。阅读上，12 月的《人件》分期文稿还没写进计划，不硬塞章节。若从今天的访谈里留一句，Latent Space 那期更值得记住的，也许不是又一次模型排名，而是简介里那句提醒：补丁看起来正确，仍可能过不了「能不能合并」这一关。
