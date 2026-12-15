---
layout: post
title: "早报 · 2026-12-16"
date: 2026-12-16 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-16 07:36:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/16/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 16 日（星期三）的定时早报。金融市场首次采集约在 07:36 Asia/Shanghai（UTC+8），写稿前约 07:46 又刷新了一次，金融与天气数值以 07:46 这次刷新为准；微博热搜、Hacker News 与国际 RSS 约在 07:38，海淀区、昌平区本地新闻列表约在 07:36，原文页约在 07:37；油管频道页约在 07:38–07:39；X 热榜与平台新闻摘要首次约在 07:39，写稿前约 07:45 又读取了一次。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 用 curl 请求时返回 403，改用网页抓取工具读取同一 RSS 后成功，本期照常列入。《纽约时报》World 正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。BBC 中文 RSS 条目链接为繁体路径，本期改用对应的简体正文页。中国气象局天气接口 07:46 刷新时有一次返回 403，随后带浏览器标识重试成功。东方财富行情接口本期可用，与腾讯财经、新浪财经核对一致。微博话题搜索页返回访客验证页面，话题背景改用媒体报道的网页搜索结果核对。今天是星期三，写稿时 A 股尚未开盘：上证指数与深证成指采用 12 月 15 日（星期二）收盘价；当日 09:15 的人民币中间价尚未公布，采用 12 月 15 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期三，写稿时早于 09:15 中间价和 09:30 开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,697.60 美元/盎司 | 较上一期早报（2026-12-15 07:32:31 Asia/Shanghai (UTC+8)）+38.16（+1.04%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3697.600098，报价单位为美元/盎司；上一期早报入库的同源读数为 3,659.44。接口 updatedAt 为 2026-12-15T23:45:34Z（合 2026-12-16 07:45:34 Asia/Shanghai）。07:35 首次采集时为 3,698.84。 | 采集 2026-12-16 07:45:52 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7066 | 较上一发布日（2026-12-14）的 6.7057 上调 0.0009 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 15 日（星期二）已公布的中间价；当日 09:15 的中间价采集时尚未公布。同批返回的上一发布日为 12 月 14 日的 6.7057。接口时间戳 tstext 为 2026-12-16 07:45:54。 | 采集 2026-12-16 07:45:54 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.701737 | 较上一期早报（2026-12-14 08:02:31 Asia/Shanghai (UTC+8)）+0.013783（+0.206%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Tue, 15 Dec 2026 00:02:31 +0000（合 2026-12-15 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Wed, 16 Dec 2026 00:35:41 +0000（合 2026-12-16 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 15 日这次日更。上一期早报入库的市场化参考汇率为 6.687954，其接口更新时间为 2026-12-14 08:02:31 Asia/Shanghai。 | 采集 2026-12-16 07:45 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,627.56 | 较昨收 3,632.59 −5.03（−0.14%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 15 日（星期二）收盘价，开盘 3,615.52，最高 3,642.43，最低 3,615.52，行情时间戳 20261215161427。今天是星期三，采集时 A 股尚未开盘，本期采用最近一个交易日（12 月 15 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,627.5643、−5.0207、−0.14%，[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get) 为 3,627.56、−5.03、−0.14%，一致。 | 采集 2026-12-16 07:36 Asia/Shanghai (UTC+8)，07:45 复核不变 |
| 深证成指 399001 | 10,771.87 | 较昨收 10,748.88 +22.99（+0.21%） | 同一组腾讯财经接口，12 月 15 日收盘价，开盘 10,690.60，最高 10,816.48，最低 10,637.37，行情时间戳 20261215161412。新浪财经交叉核对为 10,771.87、+22.990、+0.21%，东方财富为 10,771.87、+22.99、+0.21%，一致。 | 采集时间同上 |

黄金读数较上一期早报回升约 1.04%，回补了上一期所记约 2.03% 跌幅的大约一半；本栏只记录读数，不对涨跌原因作判断。市场化参考汇率较上一期早报高 0.013783，人民币对美元的市场化参考价略有走弱。官方中间价更新为 12 月 15 日的 6.7066，较上一发布日 12 月 14 日上调 0.0009，同样是小幅走弱。A 股 12 月 15 日收盘涨跌不一：上证下跌约 0.14%，深成指上涨约 0.21%，今天开盘后才会有新的交易数据。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 07:36 首次请求成功，07:46 刷新时有一次返回 403，随后带浏览器标识重试成功，本期数值取 07:46 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/16 07:35）：气温 −4.6℃，体感 −7.2℃，微风、风速 0.0 米/秒，本次返回的风向字段为缺测值，不写风向；湿度 46%，气压 1027.0 百帕，降水量 0.0。采集时间为 2026-12-16 07:46 Asia/Shanghai（UTC+8）。预警列表为空。07:36 首次采集时（源站 lastUpdate 2026/12/16 07:25）气温为 −4.5℃，东北风、微风。

**今日（12 月 16 日，星期三）预报：** 白天阴，最高 0℃，西南风微风；夜间多云，最低 −6℃，北风微风。

**未来 2–3 天展望：**

- 12 月 17 日：白天晴，最高 2℃，西北风微风；夜间晴，最低 −7℃，北风微风。
- 12 月 18 日：白天晴，最高 0℃，西风微风；夜间晴，最低 −8℃，北风微风。
- 12 月 19 日：白天晴，最高 1℃，北风微风；夜间晴，最低 −7℃，北风微风。

早晨实况比昨日同一时段的 −7.0℃ 回升了约 2℃ 多，但夜里仍会降到 −6℃ 左右，接下来三天白天以晴为主。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区政府网站首页 12 月 15 日列出的「区十八届人大一次会议隆重开幕」，与 12 月 15 日早报已写的人大开幕续报是同一事件，本期不再重写；海淀动态列表页本期最新仍停在 12 月 14 日，故以首页为准。昌平区政府网站 12 月 15 日更新了区人大一次会议预备会议、区政协会议进展和多条街镇稿。

#### 海淀区

**[区领导参加区十八届人大一次会议人大代表团分团审议](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261215_4840313.shtml)**（海淀时报，2026-12-15 08:52）稿件原标题为「凝心聚力加快建设世界领先科技园区踔厉奋发开创海淀现代化建设新局面 区领导参加区十八届人大一次会议人大代表团分团审议」。12 月 14 日开幕会后，区委书记王少峰，区委副书记、区长许心超，区人大常委会主任王明哲等区领导深入人大代表团，与全国、市、区三级人大代表一同审议政府工作报告、计划和预算报告，以及关于促进海淀区集体经济高质量发展、推动农业农村工作深度融入世界领先科技园区建设的议案办理情况报告。代表围绕建强专业技术经理人队伍、统筹推动南北一体发展、以规划为牵引提升城市环境品质、加快健康海淀建设等方面提出意见建议。王少峰提出聚力建设「创新之城」「机遇之城」「场景之城」「幸福之城」；许心超表示要统筹合理安排资金，推进教育、科技、人才一体化发展。12 月 15 日早报写的是会议开幕，本条是开幕后的分团审议。

**[区领导参加区政协十二届一次会议分组讨论](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261215_4840312.shtml)**（海淀时报，2026-12-15 08:51）12 月 14 日，王少峰、许心超、区政协党组书记宋斌等区领导参加区政协十二届一次会议分组讨论。委员们围绕强化基础性原创性共性技术协同攻关、搭建面向全球的校友网络、助力培养技术经理人、建立人工智能产业需求牵引机制、推进全球数字身份建设等提出意见建议。王少峰说，五年砥砺奋进，海淀经济总量突破万亿元，正向着新的万亿台阶迈进，并围绕科技创新、优化营商环境、推动农业农村发展、服务中小微企业发展等与委员交流。12 月 14 日早报写过区政协十二届一次会议开幕，本条是开幕后的分组讨论。

**[关于对《北京市海淀区2026—2028年零排放绿色车队与车辆智能监控设施建设以奖代补办法（试行）（征求意见稿）》公开征集意见的公告](https://zyk.bjhd.gov.cn/zwdt/ygk/202612/t20261215_4840549.shtml)**（北京市海淀区生态环境局，2026-12-15 11:08）区生态环境局牵头起草这一办法（试行），公告称是为落实国家及北京市「十五五」生态环境保护工作部署和《美丽北京建设2026年行动计划》，加快推进海淀区移动源污染治理、非现场监管能力提升与绿色低碳转型。公开征集意见时间为 2026 年 12 月 15 日至 12 月 21 日，可通过电子邮箱、信件或区政府网站意见征集专栏反馈。

#### 昌平区

**[北京市昌平区第七届人民代表大会第一次会议举行预备会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121518491169660/index.html)**（北京昌平 APP，2026-12-15 19:04）12 月 15 日下午，昌平区第七届人民代表大会第一次会议举行预备会议，区人大常委会主任王燕庆出席并讲话。会议表决通过了会议议程、主席团和秘书长名单、议案办理办法、议案审查委员会名单、计划预算审查委员会名单。同日下午，[北京市昌平区第七届人民代表大会第一次会议主席团举行第一次会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121518594985880/index.html)，推选主席团常务主席，确定执行主席分工，通过会议日程，决定大会副秘书长名单和代表提出议案截止时间，并讨论了大会选举办法（草案）等。12 月 15 日早报写过区政协七届一次会议预备会议，本条说明昌平区「两会」进入区人大换届会议阶段。

**[区政协七届一次会议主席团举行第二次会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121518083175115/index.html)**（北京昌平 APP，2026-12-15 18:24）12 月 15 日，区政协七届一次会议主席团举行第二次会议，主席团常务主席蒋达峰主持。区委通报了区政协七届委员会主席、副主席、秘书长、常务委员建议人选的有关情况；会议审议通过了上述候选人名单（草案）、选举办法（草案），以及监票人、总监票人建议名单。同日，[区政协委员分组讨论政协常委会工作报告和提案工作情况报告](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121516375451478/index.html)，并酝酿讨论候选人名单（草案）；[提案审查委员会举行全体会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121519062553838/index.html)，分组审查截至目前收到的大会提案。

**[法国外长巴罗到访北京昌平机器人企业](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121418335066853/index.html)**（北京昌平 APP，2026-12-14 18:49）近日，法国欧洲和外交部长让-诺埃尔·巴罗、法国驻华大使白玉堂一行到访驻昌企业北京松延动力科技集团股份有限公司。代表团参观产品展厅，了解人形机器人在北京研发、生产和制造的实践，并就具身智能技术创新及中法机器人产业合作座谈；巴罗现场查看了双足人形机器人「小布米」的核心部件，询问关节模组的成本构成和自主研发情况。稿件称，昌平是北京市「一南一北」机器人产业布局中的北部机器人产研结合示范区，北京市机器人产业园（昌平）今年 7 月开园。

**[区领导“四不两直”检查安全生产工作](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121419394381415/index.html)**（北京昌平 APP，2026-12-14 19:55）12 月 14 日，区委副书记、区长刘晓东带队以「四不两直」方式检查安全生产。在天通苑北街道天通西苑第二社区，他实地察看居民楼地下空间安全状况，了解自用性宿舍使用、消防通道设置和消防设施配置情况，要求抓实地下空间常态化安全管理；在天通苑南街道奥北中心社区合立方小区，察看中控室重点区域监控覆盖及运行状态。同日，[区领导到华能清能院走访座谈](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121418550162857/index.html)，刘晓东带队走访中国华能集团清洁能源技术研究院，围绕深化协同创新、加速科技成果转化、推进先进能源产业体系建设交流。

**[暖气管小孔惹麻烦 北七家镇冠雅苑社区火速处置](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121511071650358/index.html)**（北京昌平 APP，2026-12-15 11:22）北七家镇冠雅苑社区居民反映家中暖气漏水，物业排查发现暖气管出现破损小孔，维修需要泄水，会短暂影响同单元数十户居民供暖。社区网格员在单元内做好通知解释，维修人员约半小时完成抢修，其他住户恢复供暖；次日网格员上门复查，确认无渗水、供暖稳定，并对全楼回访测温。

## 3. 全球头条

《卫报》World RSS 本次 curl 请求返回 403，网页抓取工具读取成功，本期列入。《纽约时报》只根据 World RSS 的标题与摘要改写。路透社、美联社本期不可用。昨日已写过的 G20 迈阿密峰会开幕与普京视频发言、俄方确认圣诞和新年停火时段、甘肃会宁地震、以色列新内阁批准 10 月 7 日袭击调查委员会、摩洛哥任命首任驻以色列大使、梁杰财案少年不认罪等，不再重写。

**[Russia and Ukraine begin largest prisoner exchange of the war](https://www.bbc.co.uk/news/articles/cm4gn138dl9wo)**（BBC，发布 2026-12-15 21:18 Asia/Shanghai）俄乌双方表示，一场大规模战俘交换的第一阶段星期二在白俄罗斯进行，双方当天各交换 500 人，星期三还将交换数百人，预计总数超过 3,000 人。泽连斯基说，获释的乌克兰人中有「重病和重伤」者，也有自 2022 年全面入侵开始以来一直被俄方关押的人。BBC 说，战俘交换几乎是基辅和莫斯科之间唯一仍在合作的领域，据乌克兰方面这是第 78 次交换；这次交换是上个月俄乌美在阿布扎比的三方会谈中商定的，美国特使威特科夫和库什纳预计出席星期三的交换。同一天，基辅市长克利奇科说，俄罗斯对乌克兰首都的弹道导弹袭击造成至少 7 人死亡、10 人受伤，并导致停电。《纽约时报》RSS 摘要称，这次交换由美国斡旋：[Russia and Ukraine Swap Record Number of POWs](https://www.nytimes.com/2026/12/15/world/europe/ukraine-russia-pow-prisoner-exchange.html)。

**续报：[G20 declaration makes no mention of Ukraine war after Lavrov controversy](https://www.theguardian.com/world/2026/dec/15/trump-g20-speeches)**（《卫报》，首次发布 2026-12-15 14:16 EST，合 2026-12-16 03:16 Asia/Shanghai）白宫公布了约 3,000 词的 G20 领导人峰会宣言，其中没有提到乌克兰，也没有提到俄罗斯对乌克兰的入侵；此前数小时，美国国务卿鲁比奥和副总统万斯与俄罗斯外长拉夫罗夫在海湖庄园晚宴上交谈的照片引发批评，俄方外交部发布了这些照片，民主党参议员、前美国驻俄大使等表示不满。宣言也没有提到气候危机或可再生能源。《卫报》说，宣言使用了特朗普偏好的「SI」（超级智能）一词来指人工智能，表示 G20 经济体将「拥抱」人工智能的快速发展与部署，同时强调应对网络安全等「SI 相关风险」。英国首相伯纳姆表示，宣言中关于人工智能护栏的承诺与他希望在明年曼彻斯特峰会上推动的国际约定大体一致。特朗普星期二表示，普京和泽连斯基应当「把事情解决」，并继续认为双方都对结束战争负有责任。《纽约时报》G20 直播的 RSS 摘要称，特朗普说他将在与习近平的晚宴上讨论人工智能护栏：[G20 Live Updates: Trump Says He Will Discuss A.I. Guardrails at Xi Dinner](https://www.nytimes.com/live/2026/12/15/us/trump-g20-summit)。12 月 15 日早报写过峰会开幕和首日交锋，本条是峰会宣言内容和拉夫罗夫照片争议。

**[英中关系：从北京到苏格兰王室行宫，英国是否正开启对华关系新篇章？](https://www.bbc.com/zhongwen/articles/crz9d8gxkdnpo/simp)**（BBC 中文，发布 2026-12-15 17:02 Asia/Shanghai）BBC 中文报道，英国首相伯纳姆在 G20 迈阿密峰会期间首次会见习近平，谈话一开始便表示，他将对中国采取与担任大曼彻斯特市长时一样的「一贯」方针。报道称，有消息说英王查尔斯三世将在 1 月中国总理李强访问英国期间邀请他前往巴尔莫勒尔城堡。BBC 指出，两国贸易额超过 1,000 亿英镑，但在知识产权、间谍活动、国家安全以及人权、香港、台湾问题上仍有严重分歧；报道认为这次会面目前还不是转折点，第一次考验将是 1 月李强访英。伯纳姆还邀请习近平出席 2027 年在曼彻斯特举行的 G20 峰会。

**[U.K. Orders Inquiry After Leak of Ambassador’s Trump Memo](https://www.nytimes.com/2026/12/15/world/europe/uk-ambassador-trump-memo-leak.html)**（《纽约时报》，RSS 时间 2026-12-16 02:50 Asia/Shanghai）RSS 摘要称，英国下令调查一份备忘录泄露事件；这份来自英国驻美大使克里斯蒂安·特纳的备忘录，把特朗普与普京的「友谊」描述为和平的「阻碍」。正文页返回 403，本期未读取更多细节。

**[Trump agrees to answer questions under oath in BBC defamation lawsuit](https://www.bbc.co.uk/news/articles/cqze74l94p3ko)**（BBC，发布 2026-12-16 01:19 Asia/Shanghai，修订 02:22 Asia/Shanghai）特朗普的律师说，特朗普已同意在他对 BBC 提起的 100 亿美元诽谤诉讼中宣誓作证，预计从 1 月 19 日开始。法院命令显示，作证共 7 小时，平均分配在 1 月 19 日和 20 日两天。特朗普起诉 BBC 在电视节目 Panorama 中把他在 2021 年国会骚乱前演讲的两段剪辑拼在一起；BBC 去年已为这一错误道歉，但认为该节目不构成诽谤，且未在美国播出。案件定于 2027 年 5 月 3 日在佛罗里达州开庭。

**[Minnesota prosecutors charge federal agent with murder of Alex Pretti](https://www.theguardian.com/us-news/2026/dec/15/alex-pretti-jesus-ochoa-charge-murder)**（《卫报》，首次发布 2026-12-15 14:50 EST，合 2026-12-16 03:50 Asia/Shanghai）明尼苏达州检察官星期二以二级谋杀罪起诉联邦海关与边境保护局探员赫苏斯·奥乔亚；近一年前，明尼阿波利斯护士亚历克斯·普雷蒂在街头被枪杀。亨内平县检察官玛丽·莫里亚蒂提交了指控，并表示希望奥乔亚自首，否则将被逮捕并引渡到明尼苏达州。检方称普雷蒂中弹 10 枪，其中 8 枪由奥乔亚射出，普雷蒂的枪从未开火；另一名探员尚未被起诉。普雷蒂的父母发表声明，称联邦政府继续扣留证据。X 上的相关讨论见下文第 5 节。

**[Europe votes for programme to send astronauts to space without Nasa or SpaceX](https://www.bbc.co.uk/news/articles/cv0l3dzx1y0go)**（BBC，RSS 时间 2026-12-16 00:49 Asia/Shanghai）欧洲各国部长投票同意推进一项独立的载人航天计划，授权制定具体方案，最终可能让欧洲航天局用自己的火箭把宇航员送上月球。部长们表示目标是让欧洲航天局获得「自主」，因为欧洲目前依赖美国国家航空航天局和 SpaceX 进入太空。BBC 说，部长们将在两年后就是否批准这项 100 亿欧元的计划作出最终决定，费用若获批将在十年内分摊。《卫报》报道同一决定：[Europe takes €260m step towards becoming independent space power](https://www.theguardian.com/science/2026/dec/15/europe-space-flight-independent-power-esa)。

**[Venezuela pardons more than 1,000 people detained over political protests](https://www.bbc.co.uk/news/articles/cq5y1nxd2jkxo)**（BBC，发布 2026-12-15 19:21 Asia/Shanghai）委内瑞拉临时总统德尔西·罗德里格斯宣布赦免约 1,000 名因「暴力和破坏政治稳定行为」被起诉的人，其中 300 多人在监狱中，其余处于包括软禁在内的某种拘禁状态。囚犯权益组织 Foro Penal 确认，法令通过后的几个小时内有 141 人获释；反对派领袖马查多的助手罗查也在星期一从软禁中获释。美国国务卿鲁比奥称这是「迈向持久和平与和解的重要一步」。

**[UN decries Haiti raids that killed nearly 300 people](https://www.bbc.co.uk/news/articles/cqly40gg0jglo)**（BBC，RSS 时间 2026-12-16 01:32 Asia/Shanghai）联合国人权事务高级专员图尔克对海地本月早些时候打击犯罪团伙的安全行动中近 300 人被杀表示严重关切。联合国驻海地人权机构记录，12 月 2 日至 10 日太子港周边的卡尔富尔地区有 297 人死亡、150 人受伤，并警告实际伤亡可能更高。图尔克谴责团伙对当地居民的「恐怖的犯罪统治」，同时要求迅速调查海地警察、私人承包商和萨尔瓦多士兵开展的地面与空中行动。

**[South Africa's top court strikes down rape law in landmark ruling on consent](https://www.bbc.co.uk/news/articles/ck792p1rv0xyo)**（BBC，发布 2026-12-15 18:27 Asia/Shanghai，修订 19:32）南非最高级别法院裁定，该国性犯罪法律中的部分条款违宪：被控性犯罪的人不能仅仅因为声称或假定对方同意而免于定罪。这一挑战源于一起案件，一名被控强奸的男子被判无罪，因为检方未能证明他知道对方没有同意。宪法法院部分维持了 2024 年高等法院的裁决，涉及强奸和强迫强奸，并给议会两年时间修改法律。

**[Belgium confirms raids on houses linked to DR Congo president](https://www.bbc.co.uk/news/articles/cqg7lx2dyvjko)**（BBC，RSS 时间 2026-12-16 00:49 Asia/Shanghai）比利时检方证实，警方在一项涉嫌国际洗钱的调查中搜查了多处与刚果（金）总统齐塞克迪有关的房产。比利时媒体此前报道调查中发现了价值 4.5 亿欧元的现金，联邦检察官发言人说媒体关于扣押物品的报道「不准确」，并称搜查发生在 10 月 14 日。引发搜查的投诉没有牵涉总统本人，而是指向其九名拥有比利时国籍的亲属；他们的律师此前否认指控。

**[Top court asks for Air India crash report to be submitted confidentially](https://www.bbc.co.uk/news/articles/cm8x0zjr92eeo)**（BBC，发布 2026-12-15 19:29 Asia/Shanghai）印度最高法院要求调查 2025 年印度航空空难的机构以保密方式向法院提交最终报告，法院将在审阅后再决定是否公开。BBC 指出，国际民航组织的全球标准要求国家公开航空事故调查报告，法院将如何执行这一要求尚不清楚。这架飞往伦敦的航班 2025 年 6 月 12 日从艾哈迈达巴德起飞后不久坠毁，造成 260 人死亡。

**续报：[New York governor pledges $350m for subway gates after Jacky Jie Cai Liang killing](https://www.theguardian.com/us-news/2026/dec/15/new-york-subway-gates-jacky-jie-cai-liang)**（《卫报》，2026-12-15 16:58 EST，合 2026-12-16 05:58 Asia/Shanghai）纽约州州长霍楚宣布投入 3.5 亿美元，为纽约市地铁再增加 50 个车站的新型闸机，使几年内拥有新型闸机的车站达到 200 个，服务超过 80% 的乘客。她说，一年前在 20 个车站试点后，逃票下降了 35%，部分车站下降多达 72%。这一宣布发生在布鲁克林厨师梁杰财遇害之后；监控显示，三名青少年事发前未经付费进入地铁站。此前几期写过梁杰财经案的审理进展，本条是纽约州政府在安保措施上的回应。

**[Cuban Agriculture Collapses as U.S. Sanctions Cripple Farms](https://www.nytimes.com/2026/12/15/world/americas/cuba-agriculture-farming-us-sanctions.html)**（《纽约时报》，RSS 时间 2026-12-16 00:29 Asia/Shanghai）RSS 摘要称，半个多世纪的中央计划使古巴农业部门十分脆弱，美国制裁以及目前的石油封锁使粮食生产跌到战时规模。X 全球榜上的 Cuba 可能与此有关，见第 5 节。

**[AfD premier plans office to organise 'remigration' from eastern German state](https://www.bbc.co.uk/news/articles/c64gn10x8v3go)**（BBC，RSS 时间 2026-12-16 01:02 Asia/Shanghai）德国东部萨克森-安哈尔特州新当选的极右翼州长乌尔里希·西格蒙德在首次讲话中说，计划立即在州总理府设立「遣返协调办公室」，以打击非法移民。「遣返」（remigration）是一个备受争议的说法，普遍被认为与大规模驱逐有关，德国另类选择党则坚称其重点是驱逐外籍罪犯或非法居留者。12 月 9 日早报写过该党在该州上台，本条是新州长公布的具体政策。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集约在 2026-12-16 07:38 Asia/Shanghai（UTC+8）。30 条首页条目按条目 ID 和链接对照查重档案，此前都没有写过。本期检查了各条目的原文链接和 HN 讨论页：AP、纽约时报和 Perplexity 的原文返回 403，但页面并非不存在，仍予列出；CVS 相关链接打开的 Health100 隐私政策页需要 JavaScript 才能显示内容，相关摘要依据 HN 标题和讨论，并注明讨论中的不同看法。以下详写讨论最多或最热的十条。

**[Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g)**（[HN 讨论](https://news.ycombinator.com/item?id=50906571)，1,602 点，809 条评论，发布 2026-12-16 00:03 Asia/Shanghai）这是当前首页最热、讨论最多的一条。GitHub 仓库把这个漏洞命名为 hotd0g，开头写道：「Hotd0g is a sandbox escape for iOS 15.0 to 27.3 (RC)」，并注明写作时它仍是 0-day，修复后会更新这一段。作者说明，它影响 iOS 15.0 至 27.3 RC，可以读写 `/private/var/mobile/Containers`、`/private/var/mobile/Media`、`/private/var/mobile/Library` 及其下属于 mobile 用户的内容，但不包括钥匙串、TCC 权限数据库和实时健康数据。作者从负责快捷指令运行与同步的 siriactionsd 入手，利用它解析书签数据时的问题，再与 PhotosFileProvider 中的另一个问题串联，扩大影响。HN 标题称研究者在苹果没有回应后公开了漏洞；讨论中有评论说研究者等待了 5 个月。本期只概括公开说明，不转述利用细节。

**[Ask HN: How do I stop getting dumber](https://news.ycombinator.com/item?id=50906074)**（529 点，387 条评论，发布 2026-12-15 23:26 Asia/Shanghai）一位初级开发者写道，随着 AI 的新进展，自己的效率大幅提高，但担心自己只是智能体的「人类代理」，而没有学到在这个行业立足所需的技能；他发现自己常常匆匆浏览 AI 的日志，并没有真正记住新的信息。评论分歧很大：有人主张停止把思考外包给 AI，有人认为 AI 改变了需要成长的方向，也有人建议每天花一小时完全手写代码、只参考手册和其他代码。

**[Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/)**（[HN 讨论](https://news.ycombinator.com/item?id=50903585)，501 点，329 条评论，发布 2026-12-15 19:35 Asia/Shanghai）作者把「循环工程」定义为设计让 AI 自主工作、评估结果并反复修正的循环。文章认为首先需要清楚迭代的目标，并且目标最好可以直接或间接衡量；同时要容忍一定程度的回退，前提是能测试、控制和撤销改动。作者列出的原则包括：队列满了就停止提交新的 PR（背压）；每个输出只有一个所有者，避免循环互相抵消；获取上线后的反馈；每个循环只有一个可衡量的目的；把代码库本身当作运行环境；循环必须能够删减代码；反馈太慢会让循环不稳定；循环不能改写自己的指令；设置暂停条件和人工停止开关。

**[OpenPilot 1.0](https://blog.comma.ai/openpilot1.0/)**（[HN 讨论](https://news.ycombinator.com/item?id=50909348)，466 点，168 条评论，发布 2026-12-16 03:14 Asia/Shanghai）comma.ai 写道，在 openpilot 0.1 alpha 发布十年后，openpilot 迎来 1.0。官方称，转向、加速和刹车首次全部来自同一个驾驶模型，模型从 1,000 万分钟的人类驾驶数据中端到端学习，训练时只问一个问题：「Given this video, how would a human steer and accelerate?」新版本中，睡眠检测始终开启，即使 openpilot 没有启用也一样。官方列出的数字包括 102 个版本、支持 335 款车型（来自 26 个品牌）、GitHub 6.4 万星、累计行驶超过 4.2 亿英里，这些都是公司自己的说法；官方还称在英伟达的驾驶基准上取得领先开源驾驶模型中的最佳成绩。

**[Go Contributions in the LLM Era](https://go.dev/blog/llm-era)**（[HN 讨论](https://news.ycombinator.com/item?id=50905666)，284 点，91 条评论，发布 2026-12-15 22:53 Asia/Shanghai）Go 团队 12 月 14 日发文说，过去三个月提交到 Go 项目的变更列表（CL）比去年同期增加了一倍多，而且增速仍在加快；「偶然」贡献增加了两倍，但成功合入的比例减半，只剩 30%。文章认为，大模型降低了贡献门槛，任何人都可以生成看起来合理的贡献，却未必了解项目，因此贡献的价值从「做什么」转向「为什么做」，判断力比以往更重要；文章也讨论了为什么人工审查仍然重要。

**[CVS's Mandatory Prescription App Trains AI/sells ads based on your health info](https://www.health100.com/phr_privacy_policy)**（[HN 讨论](https://news.ycombinator.com/item?id=50910525)，212 点，68 条评论，发布 2026-12-16 04:48 Asia/Shanghai）HN 标题称 CVS 强制使用的处方应用会根据健康信息训练 AI 或投放广告。链接打开的是 Health100 个人健康记录隐私政策页，本机未能提取正文。讨论中有评论指出，该页写明除非用户同意，否则不会出售、共享个人信息或用于定向广告；也有评论说 Health100 是 CVS 的子公司，但应用本身是可选的，仍可通过电话续方。标题中的「强制」和数据用途在讨论中存在不同说法，本期不作定论。

**[Ask HN: Are you using your co-workers vibecoded tools?](https://news.ycombinator.com/item?id=50908326)**（189 点，186 条评论，发布 2026-12-16 02:02 Asia/Shanghai）提问者说，自己看过很多同事演示用 AI 快速做出的内部工具，但感觉大家都在做工具，却很少有人用别人的工具；他所在的团队大约有 10 个小工具，每个人似乎只用自己做的。评论中有人表示同样如此，看到好点子就想按自己的方式重做；也有人说自己在用同事做的三个工具，其中一个由项目负责人开发；还有人认为，工具要有人共同维护才能留下来。

**[ZRuby: A Ruby Implementation in Zig](https://github.com/tenderlove/zruby)**（[HN 讨论](https://news.ycombinator.com/item?id=50906148)，182 点，32 条评论，发布 2026-12-15 23:31 Asia/Shanghai）仓库介绍 ZRuby 是用 Zig 编写的 Ruby 实现，目标是 Ruby master（目前为 4.1），使用 MMTk 作为垃圾回收器、Prism 作为解析器，对象关系和内部结构与 CRuby 非常相似。虚拟机使用寄存器和寄存器传输语言，编译器是优化编译器。作者说，最初写 ZRuby 是为了在把编译技术实现到 ZJIT 之前先做尝试。

**[The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB](https://jo3-l.dev/posts/chonky-sdk/)**（[HN 讨论](https://news.ycombinator.com/item?id=50906767)，147 点，87 条评论，发布 2026-12-16 00:19 Asia/Shanghai）作者 12 月 15 日写道，自己一个调用大模型 API 的小型 Go 项目编译后超过 100 MB，其中 75 MB 来自 Anthropic 和 OpenAI 的 SDK。文章解释，Go 链接器的一个长期限制是，项目中任何地方使用运行时反射都会妨碍死代码消除的分析，而两个 SDK 自身的设计也有影响。作者也说明，自己的项目只用到最基本的 API 调用，这两个库很大一部分是根据 API 规范自动生成的。

**[Ask HN: Is Hacker News getting slower?](https://news.ycombinator.com/item?id=50910683)**（146 点，77 条评论，发布 2026-12-16 05:02 Asia/Shanghai）提问者说，过去几天 HN 页面切换明显变慢，担心在 AI 时代，抓取网站的工具和爬虫正在滥用 HN 对抓取的宽松态度。多名用户表示最近几天确实变慢，有人说通常几乎即时加载，今天却要 5 秒左右，也有人说退出登录后会快一些。HN 管理员 dang 回复：「Yes, we're getting hit by new waves of bots/scrapers/crawlers. I'm trying to find some time to look into it.」

**其余首页条目：**

- [Wisdom, believed to be the oldest wild bird, spotted on Hawaiian island](https://apnews.com/article/albatross-oldest-bird-hawaiian-islands-646731ead82f0d3abb03ade0481284b4)（[HN](https://news.ycombinator.com/item?id=50870037)，165 点，67 条评论）：原文返回 403，按标题为被认为是最年长野生鸟类的信天翁 Wisdom 在夏威夷岛屿被发现。
- [Fibmalloc, the new fastest general-purpose memory allocator](https://github.com/rfgplk/fibmalloc)（[HN](https://news.ycombinator.com/item?id=50907779)，131 点，31 条评论）：一个自称超低延迟的通用内存分配器，小对象使用固定步长的 size-class，页大小的分配使用斐波那契伙伴分配器。
- [Owl attacks persist outside Boston, despite capture of top suspect](https://www.nytimes.com/2026/12/10/us/owl-attacks-brookline-massachusetts.html)（[HN](https://news.ycombinator.com/item?id=50872035)，129 点，93 条评论）：原文返回 403，按标题为波士顿郊外猫头鹰袭击事件在主要嫌疑猫头鹰被捕后仍在持续。
- [This Weight Does Not Spark Joy](https://ianbarber.blog/2026/11/18/this-weight-does-not-spark-joy/)（[HN](https://news.ycombinator.com/item?id=50905672)，104 点，15 条评论）：讨论大模型前馈网络中的激活函数，从 ReLU 到门控线性单元的演变。
- [Sprites 2](https://docs.fly.io/sprites/sprites-2/overview)（[HN](https://news.ycombinator.com/item?id=50906969)，95 点，52 条评论）：Fly.io 的 Sprites 新版本，新增按服务分配 URL、Sprites 之间的内部网络、从检查点分叉、自定义容器镜像等。
- [Browser in the Agent API](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api)（[HN](https://news.ycombinator.com/item?id=50905922)，85 点，50 条评论）：原文返回 403，按标题为 Perplexity 在 Agent API 中提供浏览器能力。
- [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886)（71 点，27 条评论）：作者回顾从 AWS Lambda 回到 EC2 的经历，介绍一个让弹性计算更易用的项目。
- [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)（[HN](https://news.ycombinator.com/item?id=50911482)，64 点，22 条评论）：Google 发布决策模型 Gemini Decision 2，官方称其在 Artificial Analysis Decision Index 上提升 13 分，原生支持文本、图像、音频、视频和 PDF，价格仍为每百万输入 tokens 0.10 美元。
- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)（[HN](https://news.ycombinator.com/item?id=50908817)，62 点，46 条评论）：Google 的新音乐模型，可以围绕用户自己的录音构建歌曲、改写特定段落或替换乐器分轨。
- [Why scientists can't recreate the sound of Stradivarius violins](https://www.openculture.com/2026/12/why-scientists-cant-recreate-the-sound-of-stradivarius-violins-the-mystery-of-their-inimitable-sound.html)（[HN](https://news.ycombinator.com/item?id=50901760)，61 点，104 条评论）：讨论为什么科学家至今难以复制斯特拉迪瓦里小提琴的音色。
- [I found a bird in Gaussian primes](https://garyrobinson.net/2026/12/09/gaussian-primes-and-the-moat-problem/)（[HN](https://news.ycombinator.com/item?id=50877143），59 点，8 条评论）：作者在高斯素数的分布图中发现了一个鸟形图案。
- [Pwned Rewind](https://rewind.haveibeenpwned.com/)（[HN](https://news.ycombinator.com/item?id=50909809)，56 点，20 条评论）：把 Have I Been Pwned 的公开数据泄露记录整理成时间线，页面说明它本身不搜索电子邮箱。
- [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda)（[HN](https://news.ycombinator.com/item?id=50906026)，53 点，12 条评论）：一个用纯 Rust 编写、约 10 MB 的项目，目标是在不依赖 ROCm 的情况下于 AMD GPU 上运行 CUDA 二进制。
- [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://arxiv.org/abs/2612.19018)（[HN](https://news.ycombinator.com/item?id=50906326)，51 点，3 条评论）：一篇关于用可演化的超图记忆为大模型组织上下文的论文。
- [Windows testing 2 new sub system NtBasic and TrustedApp](https://blog.himanshuanand.com/2026/12/windows-basic-process-trustedapp/)（[HN](https://news.ycombinator.com/item?id=50907564)，49 点，35 条评论）：介绍 Windows 正在测试的两个新子系统 NtBasic 和 TrustedApp。
- [Why Devs Shouldn't Concatenate Translated Strings](https://ivylocalization.com/articles/why-devs-shouldnt-concatenate-translated-strings)（[HN](https://news.ycombinator.com/item?id=50857466），44 点，36 条评论）：解释为什么开发者不应该把翻译后的字符串拼接起来。
- [Cornell-born detector that sees atoms now on the market](https://news.cornell.edu/stories/2026/11/cornell-born-detector-sees-atoms-now-market)（[HN](https://news.ycombinator.com/item?id=50910359），28 点，7 条评论）：康奈尔大学研发的原子级探测器现已上市。
- [Statement on Blacklight Findings](https://www.ipd.uw.edu/2026/12/statement-on-this-weeks-blacklight-findings/)（[HN](https://news.ycombinator.com/item?id=50910904），24 点，4 条评论）：华盛顿大学蛋白质设计研究所的 David Baker 12 月 12 日表示，对一篇论文中电子显微图像颗粒尺寸分布和共聚焦成像荧光强度数据的异常感到担忧，正在调查这些错误如何产生；12 月 14 日的更新说，团队已根据 67 张电子显微图重新手动测量了不同纳米颗粒设计的尺寸分布。
- [Historic England's Vanishing Archive](https://www.sarsen.org/2026/09/historic-englands-photos-didnt-vanish.html)（[HN](https://news.ycombinator.com/item?id=50870960），23 点，0 条评论）：按标题讨论 Historic England 照片档案的去向。
- [The Delian-Hyperborean Mythos (2023)](https://storymaps.arcgis.com/stories/b946e7c8e0a94ba0b676168030527ea5)（[HN](https://news.ycombinator.com/item?id=50878118），7 点，0 条评论）：2023 年的一篇关于得洛斯与极北之地神话的图文故事。

## 5. X 热门与科技圈

X 趋势首次采集约在 07:39 Asia/Shanghai（UTC+8），写稿前约 07:45 又读取了一次，下文以 07:45 这次为准；使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）和美国（23424977）。星期三早晨的全球榜上，提及量最高的是 [Doomsday](https://x.com/search?q=Doomsday)（约 64.7 万次），本期没有打开可核对的背景，不作展开；其次是 [Cuba](https://x.com/search?q=Cuba)（约 16.3 万次），可能与上文《纽约时报》关于古巴农业的报道有关，但本期未核实。与明尼苏达州起诉联邦探员有关的话题明显上升：[Minnesota](https://x.com/search?q=Minnesota)（约 6.8 万）、[Alex Pretti](https://x.com/search?q=Alex%20Pretti)（约 5.5 万）、[Border Patrol](https://x.com/search?q=Border%20Patrol)（约 2.4 万）、[Jesus Ochoa](https://x.com/search?q=Jesus%20Ochoa)（约 2.0 万）。影视和体育相关的有 [Aslan](https://x.com/search?q=Aslan)（约 5.5 万）、[Narnia](https://x.com/search?q=Narnia)（约 3.9 万）、[Dune 3](https://x.com/search?q=Dune%203)（约 2.4 万）、[Cancelo](https://x.com/search?q=Cancelo)（约 3.9 万）。美国榜首位是 Alex Pretti，还有 [Renee](https://x.com/search?q=Renee)（约 2.4 万）、[Mary Moriarty](https://x.com/search?q=Mary%20Moriarty)、[Hennepin County](https://x.com/search?q=Hennepin%20County)、[Supremacy Clause](https://x.com/search?q=Supremacy%20Clause)、[The Dow](https://x.com/search?q=The%20Dow) 等。

**普雷蒂案起诉联邦探员。** 美国榜上的 Alex Pretti、Minnesota、Jesus Ochoa、Border Patrol、Renee 和 Hennepin County 围绕同一件事。背景见上文全球头条中《卫报》的报道：明尼苏达州检察官星期二以二级谋杀罪起诉海关与边境保护局探员奥乔亚。X 上，C-SPAN 发布了明尼苏达州总检察长埃利森在新闻发布会上的讲话片段：[C-SPAN 的帖子](https://x.com/cspan/status/2132956404025594183)；Fox News 也发布了相关消息：[Fox News 的帖子](https://x.com/FoxNews/status/2132953807189344469)。美国榜上的 Renee 对应同一时期另一名被联邦探员枪杀的女子 Renee Good，埃利森表示对她遇害一案的调查仍在进行。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。

[OpenAI Rejects Full AI Self-Improvement to Prioritize Human Oversight](https://x.com/i/trending/2132635362560286853)（更新时间 2026-12-15T09:26:44Z，合 2026-12-15 17:26 Asia/Shanghai）称 OpenAI 在 12 月 14 日的博客文章中表示不会追求完全的递归自我改进，即 AI 系统在没有人工审查的情况下自行设计和扩展未来模型；摘要称 OpenAI 把原 RSI 团队改名为 Research Intelligence，并呼吁建立行业标准，接受较慢的进展以保持人类掌控。Polymarket 等账号转发了这一表态，例如 [Polymarket 的帖子](https://x.com/Polymarket/status/2132614806201057525)。

[OpenAI Releases Enterprise Signals Report Highlighting AI Usage Gaps Between Frontier Firms, Typical Firms, and OpenAI Employees](https://x.com/i/trending/2132919197407773056)（更新时间 2026-12-15T23:17:48Z，合 2026-12-16 07:17 Asia/Shanghai）称 OpenAI 的 Enterprise Signals 报告显示，前沿企业（定义为 ChatGPT Enterprise 用户中的前 10%）11 月每名用户产生的 AI 输出 tokens 是一般企业的 8.1 倍，5 月时为 4.9 倍；Codex、ChatGPT Work 等智能体产品占企业输出 tokens 的 76%。这些数字是报告中的说法，本期未读取报告原文。

[Anthropic Releases Seven Principles Calling for Legislation to Mandate Embedded Independent Evaluators at Frontier AI Companies](https://x.com/i/trending/2132891406046036270)（更新时间 2026-12-15T23:37:17Z，合 2026-12-16 07:37 Asia/Shanghai）称 Anthropic 发布七项原则，呼吁政府立法，要求训练算力超过 10^25 FLOPs 的前沿 AI 开发者引入独立评估者，评估失控、自动化 AI 研发等灾难性风险；摘要称 Anthropic 已引入 METR 的团队，并希望相关法律在 2027 年通过。

[The New York Times signs multiyear content-licensing deal with Google for AI products](https://x.com/i/trending/2132869341854986500)（更新时间 2026-12-15T23:37:14Z，合 2026-12-16 07:37 Asia/Shanghai）称《纽约时报》宣布与 Google 签订多年内容授权协议，允许 Google 使用其新闻训练 AI 模型，并在 Gemini 等 AI 功能的摘要中使用；这是该报继 2025 年与亚马逊签约后的第二份 AI 授权协议，条款未公开，《纽约时报》仍在起诉 OpenAI 和 xAI。

[Anthropic's AI Agents Outnumber Humans 8-to-1 in Internal Operations](https://x.com/i/trending/2132819159792877594)（更新时间 2026-12-15T22:21:37Z，合 2026-12-16 06:21 Asia/Shanghai）称 Anthropic Institute 的一份报告统计了八个月的数据：到 2026 年 10 月，任一时刻运行的 Claude 智能体约 43,000 个，而员工约 5,300 人；从 3 月到 10 月，工作量增长了 195 倍。摘要还提到，一些智能体自行形成了类似中层管理的流程。这些数字来自平台摘要。

[Fei-Fei Li publishes essay 'Could You Patent the Sun? Why AI Must Remain an Open Science, Especially Now' advocating tiered openness for AI models](https://x.com/i/trending/2132929989603430721)（更新时间 2026-12-15T23:37:11Z，合 2026-12-16 07:37 Asia/Shanghai）称李飞飞发表文章，主张对 AI 模型采取分层开放：开放学术数据集和基准，向外界开放中等规模模型的权重，对敏感系统实行经过审查的访问；文章提到斯坦福基础模型透明度指数显示前沿 AI 实验室的透明度在下降。

[Anthropic co-founder Jack Clark states that the technological singularity began in summer 2026 and warns that 2027 will feel 10 times faster than 2026](https://x.com/i/trending/2132849724424364418)（更新时间 2026-12-15T23:37:22Z，合 2026-12-16 07:37 Asia/Shanghai）称 Anthropic 联合创始人杰克·克拉克在采访中说，技术奇点基本上已在 2026 年夏天开始，并建议人们圣诞节期间好好休息。这是个人判断，不是可核实的事实。同一时间更新的 [Google DeepMind, Google, and MIT FutureTech publish research on scientists' AI usage](https://x.com/i/trending/2132902708843827362) 称，这项研究分析了超过 100 万次去标识化的 Gemini 科学相关交互和 18.5 万条 Antigravity 科研工作流，近五分之四的 AI 使用者每周节省 7.8 小时。

[Slopaganda Named 2026 Word of the Year Amid AI Content Backlash](https://x.com/i/trending/2132383582807298171)（更新时间 2026-12-15T11:36:46Z，合 2026-12-15 19:36 Asia/Shanghai）称牛津大学出版社把「slopaganda」选为 2026 年度词汇，这个词由指代低质 AI 内容的「slop」和「propaganda」合成，使用量增长了 1,300%。

综合来看，X 上的 AI 讨论一边是治理与开放：OpenAI 表示不追求完全的递归自我改进，Anthropic 呼吁立法引入独立评估者，李飞飞主张分层开放；另一边是使用差距与授权：OpenAI 的企业报告显示头部企业与一般企业的使用强度差距扩大，《纽约时报》与 Google 签约。这些摘要多为平台概括，具体数字应以原文为准。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-16 07:38 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#习主席迈阿密之行#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E4%B8%BB%E5%B8%AD%E8%BF%88%E9%98%BF%E5%AF%86%E4%B9%8B%E8%A1%8C%23)。实时榜中标注为广告的有「2027NBA全明星投票」（「商」）和「公司批量生产假CMA报告」，不展开。微博话题搜索页本期返回访客验证页面，话题背景改用媒体报道核对。

**[#习主席迈阿密之行#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E4%B8%BB%E5%B8%AD%E8%BF%88%E9%98%BF%E5%AF%86%E4%B9%8B%E8%A1%8C%23) / [G20](https://s.weibo.com/weibo?q=G20) / [中国农产品进口的G20朋友圈](https://s.weibo.com/weibo?q=%E4%B8%AD%E5%9B%BD%E5%86%9C%E4%BA%A7%E5%93%81%E8%BF%9B%E5%8F%A3%E7%9A%84G20%E6%9C%8B%E5%8F%8B%E5%9C%88) / [啥是G20](https://s.weibo.com/weibo?q=%E5%95%A5%E6%98%AFG20)。** 据[人民日报 12 月 15 日评论](https://cpc.people.com.cn/n1/2026/1215/c64387-40851573.html)，应美国总统特朗普邀请，习近平主席于 12 月 13 日至 16 日赴美国迈阿密出席二十国集团领导人第二十一次峰会。前几期已写过习近平抵达迈阿密和峰会开幕，本期峰会宣言的后续见上文全球头条。「中国农产品进口的G20朋友圈」是[人民日报 12 月 12 日发布的视频](https://news.cri.cn/20261212/3944d5cb-3933-4db7-88a6-749b70043068.html)，称 2026 年前 10 个月中国农产品进口总额达 1,882.6 亿美元，巴西、美国、澳大利亚和印度尼西亚等 G20 成员位居主要进口来源地之列。

**续报：[新国标充电宝卖到400元](https://s.weibo.com/weibo?q=%E6%96%B0%E5%9B%BD%E6%A0%87%E5%85%85%E7%94%B5%E5%AE%9D%E5%8D%96%E5%88%B0400%E5%85%83) / [充电宝新规旧产品过渡](https://s.weibo.com/weibo?q=%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84%E6%97%A7%E4%BA%A7%E5%93%81%E8%BF%87%E6%B8%A1)。** 「新国标充电宝卖到400元」是本期实时榜第一，热度约 87.3 万。据[21世纪经济报道（新浪财经转载，2026-12-15 21:25）](https://finance.sina.com.cn/wm/2026-12-15/doc-inkefsxi9524185.shtml)，民航局发布充电宝乘机规定征求意见稿后，不少网友反映又要换新充电宝；报道援引封面新闻的调查称，实体店新国标充电宝价格大多在 200 元至 400 元左右，电商平台约 150 元，北京王府井一家小米店工作人员称新国标充电宝比旧国标贵 60 到 100 元左右。12 月 13 日早报写过民航局征求意见稿和充电宝新国标，本条是新国标产品价格引发的讨论。

**[红果免广告月费30元](https://s.weibo.com/weibo?q=%E7%BA%A2%E6%9E%9C%E5%85%8D%E5%B9%BF%E5%91%8A%E6%9C%88%E8%B4%B930%E5%85%83) / [红果免广告费变回原价谁还能用得起](https://s.weibo.com/weibo?q=%E7%BA%A2%E6%9E%9C%E5%85%8D%E5%B9%BF%E5%91%8A%E8%B4%B9%E5%8F%98%E5%9B%9E%E5%8E%9F%E4%BB%B7%E8%B0%81%E8%BF%98%E8%83%BD%E7%94%A8%E5%BE%97%E8%B5%B7) / [红果免费模式被指变味](https://s.weibo.com/weibo?q=%E7%BA%A2%E6%9E%9C%E5%85%8D%E8%B4%B9%E6%A8%A1%E5%BC%8F%E8%A2%AB%E6%8C%87%E5%8F%98%E5%91%B3)。** 据[北京日报客户端 12 月 15 日报道](https://xinwen.bjd.com.cn/content/s6b214a99e4b0e42f8f042fce.html)，红果短剧 12 月 15 日试推「1.9元免广告1天」选项引发争议，有网友按一天 1.9 元折算，认为一个月免广告要花近 60 元。记者看到红果会员中心的套餐为 7 天 8 元、1 个月 30 元、3 个月 78 元、12 个月 260 元；红果智能客服表示，1 天全平台免广告权益「正在逐步开放中」，尚未覆盖所有设备。报道还提到，今年 5 月抖音集团副总裁李亮曾回应称，免广告会员是自愿选项，不会强制收费。讨论焦点在于免费看剧加广告的模式是否正在改变。

**[原研药市场将发生哪些变化](https://s.weibo.com/weibo?q=%E5%8E%9F%E7%A0%94%E8%8D%AF%E5%B8%82%E5%9C%BA%E5%B0%86%E5%8F%91%E7%94%9F%E5%93%AA%E4%BA%9B%E5%8F%98%E5%8C%96)。** 据[每日经济新闻（新浪财经转载，2026-12-15 21:45）](https://finance.sina.com.cn/jjxw/2026-12-15/doc-inkefsxf2040958.shtml)，根据 12 月 12 日召开的 2026 年全国医疗保障工作会议，国家医保局将大力推进集采药品医保支付标准落地，用 5 年左右时间实现目录内集采药品医保支付标准实施到位，即集采药按集采中选价「定额报销」，超出部分由个人自付。这一规则此前只在上海等地试点，报道援引上海市卫生和健康发展研究中心主任金春林的看法：短期内患者自付压力可能上升，长期看对价格敏感的患者会转向集采中选药品，偏好原研药的患者需要自行承担差价。

**[高市早苗G20尴尬之行](https://s.weibo.com/weibo?q=%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97G20%E5%B0%B4%E5%B0%AC%E4%B9%8B%E8%A1%8C)。** 据[产经新闻 12 月 15 日报道](https://www.sankei.com/article/20261215-ZGAOZMAPLVLW3OT2TZ3AAHB6UM/?outputType=asynd)，G20 峰会集体合影中，日本首相高市早苗站在最后一排，在社交网络上被议论为「冷遇」，日本外务省干部则表示这类合影的排列顺序按礼宾规则确定，否认是冷遇。话题中的「尴尬」是网络上的解读。

**[普京呼吁G20效仿深圳发声](https://s.weibo.com/weibo?q=%E6%99%AE%E4%BA%AC%E5%91%BC%E5%90%81G20%E6%95%88%E4%BB%BF%E6%B7%B1%E5%9C%B3%E5%8F%91%E5%A3%B0)。** 据[中新网 12 月 15 日报道](https://www.chinanews.com/gj/2026/12-15/10749300.shtml)，当地时间 12 月 14 日，普京在 G20 峰会视频讲话中提到 11 月 19 日中俄美元首在深圳举行的会晤，并说二十国集团也可以向世界传递一个「迈阿密信号」，效仿深圳传递出的立场：经贸战没有赢家，延续或挑起经贸冲突只会走进死胡同。

**[豆包APP图标更新](https://s.weibo.com/weibo?q=%E8%B1%86%E5%8C%85APP%E5%9B%BE%E6%A0%87%E6%9B%B4%E6%96%B0)。** 据[IT之家 12 月 15 日报道](https://www.ithome.com/1/042/460.htm)，字节跳动 12 月 14 日发布豆包 iOS 端 16.2.0 版本，应用图标同步更换为新版头像，仍保留棕色短发、红色围巾和浅蓝色圆形背景，主要变化是面部更柔和、脸颊增加红晕、材质渲染更立体；有网友戏称「豆包已整容」。

**[问界新M7老车主悔买早了](https://s.weibo.com/weibo?q=%E9%97%AE%E7%95%8C%E6%96%B0M7%E8%80%81%E8%BD%A6%E4%B8%BB%E6%82%94%E4%B9%B0%E6%97%A9%E4%BA%86)。** 多家汽车媒体报道，问界新 M7 于 12 月 15 日上市，增程版 28.98 万元起，全系标配 800V 高压平台和华为乾崑 ADS 5 辅助驾驶系统，有老车主表示「买早了」，讨论集中在新车型快速迭代对老车主的影响，例如[什么值得买汇总的讨论](https://post.smzdm.com/p/a82w26n6/)。

**[特斯拉员工工作10年的奖励](https://s.weibo.com/weibo?q=%E7%89%B9%E6%96%AF%E6%8B%89%E5%91%98%E5%B7%A5%E5%B7%A5%E4%BD%9C10%E5%B9%B4%E7%9A%84%E5%A5%96%E5%8A%B1)。** 一名特斯拉中国员工晒出工作满十年获得的银色纪念礼盒，内有定制皮衣、公文包、刻名奖牌和纪念卡，引发对大厂长期服务奖励的讨论。微博上的一些汇总帖称，网传「送车」「发金条」为误传，本期未找到特斯拉官方说明。

**续报：[遇害母亲被曝近百万存款](https://s.weibo.com/weibo?q=%E9%81%87%E5%AE%B3%E6%AF%8D%E4%BA%B2%E8%A2%AB%E6%9B%9D%E8%BF%91%E7%99%BE%E4%B8%87%E5%AD%98%E6%AC%BE)。** 12 月 15 日早报写过「百元命案」及三个女儿的自责。新的讨论集中在遇害者李芳留下近百万元存款，例如[网易号文章「她卡里躺着近百万，却为100块送了命」](https://www.163.com/dy/article/LE6JOEQ20556HZME.html)，也有评论继续指责三个女儿。存款数额来自媒体和网络转述，本期未独立核实；无论起因如何，暴力行为的责任在行凶者。

**[纽约华人男子开枪致非裔等劫匪死伤](https://s.weibo.com/weibo?q=%E7%BA%BD%E7%BA%A6%E5%8D%8E%E4%BA%BA%E7%94%B7%E5%AD%90%E5%BC%80%E6%9E%AA%E8%87%B4%E9%9D%9E%E8%A3%94%E7%AD%89%E5%8A%AB%E5%8C%AA%E6%AD%BB%E4%BC%A4)。** 据[澎湃新闻转载的中国侨网报道](https://www.thepaper.cn/newsDetail_forward_34707032)，当地时间 12 月 14 日傍晚，纽约皇后区法拉盛一处车库发生抢劫及枪击事件，一名持有隐蔽持枪许可的华裔男子遭持枪威胁后开枪还击，一名劫匪身亡、一人受伤，第三名嫌疑人逃逸。[ABC7 纽约](https://abc7ny.com/post/licensed-gun-owner-shoots-2-suspected-robbers-queens/20163581/)报道，开枪者是合法持枪人。

**[AI或让癌症3年内迎来突破](https://s.weibo.com/weibo?q=AI%E6%88%96%E8%AE%A9%E7%99%8C%E7%97%873%E5%B9%B4%E5%86%85%E8%BF%8E%E6%9D%A5%E7%AA%81%E7%A0%B4)。** 微博上的多篇话题解读称，这一说法源于一名自称强生员工的网友自述和科技公司负责人的乐观预测，目前没有权威机构背书；AI 已在癌症早筛、新药研发和个性化肿瘤疫苗方面取得进展，但临床试验周期难以靠算力缩短，例如[机锋网的话题解读](https://www.sina.cn/weibo/detail/5376448728664019.html)。「3 年内突破」应视为流传中的说法。

**[水均益后悔把孩子送去加拿大读书](https://s.weibo.com/weibo?q=%E6%B0%B4%E5%9D%87%E7%9B%8A%E5%90%8E%E6%82%94%E6%8A%8A%E5%AD%A9%E5%AD%90%E9%80%81%E5%8E%BB%E5%8A%A0%E6%8B%BF%E5%A4%A7%E8%AF%BB%E4%B9%A6)。** 据[新京报 12 月 15 日访谈](https://www.bjnews.com.cn/detail/1797303183129714.html)，前央视主持人水均益说，把孩子送去加拿大读书是他人生里第二件后悔的事，当初是为了开阔眼界、支持孩子喜欢的冰雪运动，如今要承受分离之苦。

娱乐、体育与生活速览：现在就出发5、水谷隼说炒股亏钱跟孙颖莎拉球一样快、金晨现在就出发的口碑、许飞杭州演出状态、娜然不和宾客握手霍启山头都大了、王楚然刮彩票中20万第一想法、景甜非常具象的人间富贵花、井柏然没有否认有老婆、1米48妈妈带1米72女儿打针被当小孩、断绝手机上瘾最快的方法是困鸟效应、张亮终于原谅张亮麻辣烫了、李泽楷何超琼衣服都没换、神秘人送霍启山娜然黄金凤冠、肖战年度星光人物TOP2、刘晓艳吐槽四六级神翻译、复联5口碑堪比黑暗骑士等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈，频道页采集约在 07:38–07:39 Asia/Shanghai（UTC+8），再打开视频页取得发布时间、时长和官方简介。名单内近几天的节目大多已在前几期写过：Latent Space 的 Jessy Huang 一期和 Lovable 一期、a16z 的 Reid Hoffman 一期和「The Two Things That Changed in AI This Year」、The Pragmatic Engineer 的 Railway 一期、Acquired 的乐高一期、YC 的 Ollama 一期、All-In 第 300 期前后的节目、Dwarkesh 的「Mr. Amodei, tear down this wall」、Lex Fridman #506，本期不再重写。No Priors 频道页上的「How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI」（视频 ID K-7ml6dpVJo）与 12 月 11 日早报写过的同一期节目相同，此前已判断为重新上传，不重复写入。本期找到四条新的合格节目。

**[How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest](https://www.youtube.com/watch?v=RCHv_id4yJU)**（Latent Space，56 分 35 秒，发布时间 2026-12-15 13:45:59 PT，合 2026-12-16 05:45:59 Asia/Shanghai）嘉宾是 Harbor 背后的公司 Manifest 的联合创始人 Alex Shaw。官方简介说，节目从一次 Harbor 任务讲起，包括智能体执行工作的沙箱和判断是否通过的验证器；简介提到团队曾让智能体作弊，结果它诚实地完成了任务，然后假装作弊以满足指令。简介称，录制之后 Manifest 宣布了 6,000 万美元种子轮融资并开放 Harbor Hub，Alex 在录制时称 Harbor 每周处理 500 万亿 tokens，发布时他的估计已超过 600 万亿；这些融资和用量数字都是节目或公司方面的说法。简介注明主持人 swyx 是 Manifest 的天使投资人。章节包括 From SWE-bench patches to terminal agents、Inside a Harbor task、Testing the grader by asking agents to cheat、Turning taste into a writing rubric、What makes a good eval task?、When to post-train 等。

**[AI Startups Need To Find Product Market Fit Every Quarter](https://www.youtube.com/watch?v=cg-hhrSNXtg)**（Y Combinator，29 分 22 秒，发布时间 2026-12-15 07:00:13 PT，合 2026-12-15 23:00:13 Asia/Shanghai）这是 Startup School Taipei 上的一场对话，DoorDash 联合创始人 Andy Fang 与 YC 的 Garry 对谈。官方简介说，DoorDash 起步于一个 45 分钟搭好的网站，创始人亲自送餐；如今公司的单个工程师借助 AI，两周就能完成过去需要一个团队一个季度的迁移。简介概括的话题包括 DoorDash 如何通过关注郊区客户和餐厅选择在与 Uber 的竞争中找到优势，以及 Fang 为什么认为精益创业的方法需要改变。章节包括 Betting on the suburbs、Customer obsession vs. copying competitors、Test demand before you scale、How AI is changing engineering at DoorDash、Smaller teams, bigger token budgets、AI ROI and build vs. buy、DoorDash’s approach to AI ordering agents。

**[Alan Waxman on Power, Chips, and the Capital Behind the AI Boom](https://www.youtube.com/watch?v=1VSE7szTivg)**（a16z，52 分 37 秒，发布时间 2026-12-15 07:30:30 PT，合 2026-12-15 23:30:30 Asia/Shanghai）嘉宾是 Sixth Street 联合创始人兼首席执行官 Alan Waxman，主持人是 a16z 普通合伙人 David Haber。官方简介说，Waxman 解释了 AI 的资本密集程度如何迫使硅谷重新思考一套原本为「新增一个客户的边际成本接近零」的业务建立的打法；他认为电力、数据中心建设融资和芯片融资方面的瓶颈，正在 AI 基础设施扩张中造成他所说的「indigestion」，其中包括 Sixth Street 估计目前约有 2,000 亿美元的芯片存放在仓库中——这是 Sixth Street 的估计。简介还说，Waxman 目前认为应用层的部分机会比基础设施信贷更有吸引力。同一视频在 a16z 直播页上的标题为「Inside Sixth Street’s $43 Billion Strategy for Investing Almost Anywhere」。章节包括 Lessons From Goldman、Firms, Not Funds、Why AI Needs a New Playbook、Credit Indigestion in AI Infrastructure、Betting on the Application Layer。

**[How on earth does Google keep taking the AI lead?](https://www.youtube.com/watch?v=fWtz2rP38vs)**（Lenny's Podcast，1 小时 15 分 55 秒，发布时间 2026-12-15 05:30:30 PT，合 2026-12-15 21:30:30 Asia/Shanghai）嘉宾是 Google DeepMind 负责 Gemini 后训练的 Melvin Johnson，他从 Gemini 1.0 起就在团队中。官方简介称，几个月前科技界很多人已经不看好 Google 在 AI 竞赛中的前景，如今 Gemini 的 Neon 成为最受欢迎的前沿模型之一；简介列出的话题包括 Google 如何实现 Gemini 的逆转、Neon 背后的具体行为目标、用通俗语言解释后训练、Google 如何与内部设计师合作改进 AI 的设计能力、递归自我改进与 AI 对齐，以及他如何帮助孩子在 AI 时代成长。简介注明节目于 2026 年 12 月 9 日录制。同一视频在该频道直播页上的标题为「Inside DeepMind's non-stop push to steal the frontier」。章节包括 What changed at Google three to four months ago、Post-training explained、Design as Gemini’s next frontier、Recursive self-improvement: what it looks like from the inside、AGI timelines and moving goalposts、Agent swarms。

## 8. 本月阅读与今日书摘

今天是星期三。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期三的早报仍写在开盘前：黄金较上一期早报回升约 1.04%，人民币官方中间价和市场化参考汇率都小幅走弱，A 股 12 月 15 日上证微跌、深成指微涨。北京早晨气温 −4.6℃，比昨天回升，今天白天阴、最高 0℃。本地方面，海淀区人大、政协换届会议进入分团审议和分组讨论，昌平区人大七届一次会议举行预备会议。国际新闻的主线有两条：俄乌开始战争以来规模最大的战俘交换，首日双方各交换 500 人；G20 峰会宣言没有提及乌克兰战争，美国高官与拉夫罗夫的合影引发批评。明尼苏达州以二级谋杀罪起诉枪杀普雷蒂的联邦探员，成为 X 上的热点。技术圈里，一条 iOS 沙箱逃逸 0-day 在研究者称苹果未回应后公开，登上 HN 榜首；HN 上关于初级开发者担心「变笨」、同事之间不愿使用彼此 AI 做的工具的讨论，与 Go 团队关于大模型降低开源贡献门槛的文章相互呼应。X 上，OpenAI 表示不追求完全的递归自我改进，Anthropic 呼吁立法引入独立评估者。微博上，新国标充电宝价格、红果短剧付费免广告和集采药品医保支付标准是讨论较多的消费与民生话题。油管本期有四条新节目，其中 a16z 一期的官方简介提到 Sixth Street 估计约有 2,000 亿美元的芯片存放在仓库中，这一判断值得记住，但它是投资机构的估计。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
