---
layout: post
title: "早报 · 2026-12-15"
date: 2026-12-15 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-15 07:33:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/15/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 15 日（星期二）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:33 Asia/Shanghai（UTC+8）；油管频道页约在 07:33，a16z 节目页随后再取发布时间、时长和官方简介；海淀区、昌平区本地新闻列表约在 07:33，原文页约在 07:36–07:37；X 热榜与平台新闻摘要约在 07:34–07:40。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 和正文页用 curl 请求时返回 403，改用网页抓取工具读取同一 RSS 后成功，本期照常列入。《纽约时报》World 正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这两家本期不列入。BBC 中文 RSS 条目链接为繁体路径，本期改用对应的简体正文页。海淀人大网站 hdrd.bjhd.gov.cn 的 https 请求跳回 http，http 请求返回空响应，本期改用网页抓取工具和搜索结果读取其专题页与新闻列表。今天是星期二，写稿时 A 股尚未开盘：上证指数与深证成指采用 12 月 14 日（星期一）收盘价；当日 09:15 的人民币中间价尚未公布，采用 12 月 14 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期二，写稿时早于 09:15 中间价和 09:30 开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,659.44 美元/盎司 | 较上一期早报（2026-12-14 07:31:59 Asia/Shanghai (UTC+8)）−75.78（−2.03%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3659.439941，报价单位为美元/盎司；上一期早报入库的同源读数为 3,735.22。接口 updatedAt 为 2026-12-14T23:32:31Z（合 2026-12-15 07:32:31 Asia/Shanghai）。 | 采集 2026-12-15 07:33 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7057 | 较上一发布日（2026-12-11）的 6.7088 下调 0.0031 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 14 日（星期一）已公布的中间价；当日 09:15 的中间价采集时尚未公布。同批返回的上一发布日为 12 月 11 日的 6.7088（12 月 12、13 日为周末，无中间价发布）。接口时间戳 tstext 为 2026-12-15 07:33:01。 | 采集 2026-12-15 07:33:01 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.687954 | 较上一期早报（2026-12-13 08:02:32 Asia/Shanghai (UTC+8)）−0.007646（−0.114%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Mon, 14 Dec 2026 00:02:31 +0000（合 2026-12-14 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Tue, 15 Dec 2026 00:35:41 +0000（合 2026-12-15 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 14 日这次日更。上一期早报入库的市场化参考汇率为 6.6956，其接口更新时间为 2026-12-13 08:02:32 Asia/Shanghai。 | 采集 2026-12-15 07:33 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,632.59 | 较昨收 3,629.10 +3.49（+0.10%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 14 日（星期一）收盘价，开盘 3,630.06，最高 3,648.41，最低 3,622.70，行情时间戳 20261214161427。今天是星期二，采集时 A 股尚未开盘，本期采用最近一个交易日（12 月 14 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,632.5850、+3.4871、+0.10%，一致。东方财富本期返回 502，未能交叉核对。 | 采集 2026-12-15 07:33 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,748.88 | 较昨收 10,684.36 +64.52（+0.60%） | 同一组腾讯财经接口，12 月 14 日收盘价，开盘 10,753.41，最高 10,859.45，最低 10,681.53，行情时间戳 20261214161436。新浪财经交叉核对为 10,748.88、+64.521、+0.60%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金读数较上一期早报下跌约 2.03%；本栏只记录读数，不对下跌原因作判断。市场化参考汇率较上一期早报低 0.007646，人民币对美元的市场化参考价略有走强。官方中间价更新为 12 月 14 日的 6.7057，较上一发布日 12 月 11 日下调 0.0031。A 股 12 月 14 日收盘小幅回升：上证上涨约 0.10%，深成指上涨约 0.60%，今天开盘后才会有新的交易数据。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期返回成功。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/15 07:20）：气温 −7.0℃，体感 −10.7℃，东北风、微风、风速 1.2 米/秒，湿度 36%，气压 1036.0 百帕，降水量 0.0。采集时间为 2026-12-15 07:33 Asia/Shanghai（UTC+8）。预警列表为空。

**今日（12 月 15 日，星期二）预报：** 白天多云，最高 0℃，北风微风；夜间阴，最低 −8℃，西风微风。

**未来 2–3 天展望：**

- 12 月 16 日：白天阴，最高 0℃，西南风微风；夜间多云，最低 −6℃，北风微风。
- 12 月 17 日：白天晴，最高 2℃，西北风微风；夜间晴，最低 −5℃，北风微风。
- 12 月 18 日：白天多云，最高 1℃，北风微风；夜间多云，最低 −7℃，西北风微风。

公开页与接口均标明站点为「北京」。早晨实况比昨日同一时段的 −6.1℃ 又低了近 1℃，是连续第二个寒冷的早晨。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区政府网站的海淀动态列表 12 月 14 日新增三篇稿件，其中「区政协十二届一次会议隆重开幕」与 12 月 14 日早报写过的区政协开幕是同一事件，「区十八届人大一次会议代表询问活动举行」也已在 12 月 14 日早报中作为会前活动写过，本期不再重写。昌平区政府网站 12 月 14 日更新了区政协七届一次会议预备会、街镇活动和部门稿。

#### 海淀区

**续报：海淀区第十八届人民代表大会第一次会议开幕。** 据海淀人大网站专题页 [北京市海淀区第十八届人民代表大会第一次会议](https://hdrd.bjhd.gov.cn/ztzl/1801/) 的标题和导语，12 月 14 日，北京市海淀区第十八届人民代表大会第一次会议隆重开幕；专题页同日还列出「人大代表分团审议政府工作报告及其它报告」「区十八届人大一次会议主席团召开第二次会议」等条目。专题页列出的议程包括听取和审议区政府工作报告，审议 2026 年国民经济和社会发展计划执行情况与 2027 年计划草案、2026 年预算执行情况和 2027 年预算草案的报告，以及选举区十八届人大常委会、区政府、区监察委员会、区法院、区检察院的领导人员。据海淀人大新闻列表中的 [区十八届人大一次会议主席团召开第二次会议](http://hdrd.bjhd.gov.cn/xwzx/jdxw/202612/t20261214_4840033.htm)，12 月 14 日上午主席团第二次会议听取了各项候选人建议人选情况的介绍，决定以主席团名义推荐，交由代表酝酿讨论，并听取了秘书处汇报的代表询问活动情况。12 月 14 日早报写过代表报到、预备会和开幕前的代表询问活动，并提到会议将于 12 月 14 日开幕；本条是会议已开幕并进入审议和酝酿候选人人选阶段。海淀人大网站的原文页本机未能直接下载，以上内容来自网页抓取工具和搜索结果读取的同一网站页面。

**[海淀区学习贯彻党的二十届五中全会精神宣讲报告会举行](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261214_4839932.shtml)**（海淀时报，2026-12-14）稿件原标题为「以更高标准更实举措持之以恒推进全面从严治党 为奋力开创海淀现代化建设新局面提供坚强保障」。区委书记王少峰在会上强调，要深刻理解、全面把握持之以恒推进全面从严治党的战略任务和重大举措，把学习贯彻全会精神作为重点，认认真真读原著、学原文、悟原理。会上，年轻干部代表结合岗位实际畅谈学习体会；王少峰与大家互动时说，海淀的发展进入持续深化创新引领的新阶段，对年轻干部提出了更高要求，要主动拥抱新技术、新方法、新理念。区领导齐慧超、沈烨，区宣讲团成员和年轻干部代表参加。

**[区领导围绕“落实区第十四次党代会精神，以高质量党建引领高质量发展”调研政法系统工作](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261214_4839931.shtml)**（海淀区政府网站，列表日期 2026-12-14）区委专题会上，区委常委、区委政法委书记武凯汇报了全区政法系统工作情况。王少峰要求围绕构建大政法工作和大平安建设格局加强政法系统建设，坚持预防为主、守住安全底线，充分运用大数据等数字信息技术全面掌握辖区安全风险动态，并深化区级综治中心建设。副区长、公安分局局长谭强参加相关环节。同一系列的组织、统战、宣传思想文化系统调研此前已写过，本条是政法系统这一场。

#### 昌平区

**[政协北京市昌平区第七届委员会第一次会议举行预备会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121418325480270/index.html)**（北京昌平 APP，2026-12-14）预备会议审议通过了七届一次会议主席团成员、主席团会议主持人、秘书长名单，提案审查委员会委员和会议主持人名单，会议议程、日程，以及委员分组办法和各组召集人名单，宣布了大会提案截止时间，并传达了昌平区第七次党代会精神。会议还进行了换届纪律教育集体谈话，与会人员集体观看了严肃换届纪律专题教育片《清风护航》。同日，[区政协七届一次会议主席团举行第一次会议](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121418332963096/index.html)，主席团常务主席蒋达峰主持，审议通过了主席团常务主席和各次全体会议主持人名单、新闻发言人名单。这说明昌平区「两会」继区党代会之后进入区政协换届阶段。

**[寒冬有暖意，昌平柠檬黄守好每一段归途](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121409585115589/index.html)**（北京昌平 APP，2026-12-14）稿件回顾 12 月 7 日北京今冬首场降雪的清晨，昌平各中队公共文明引导员提前一小时到岗，在公交站台、斑马线、人行便道扫雪除冰，并在早高峰维护通行秩序；高峰值守后，一些引导员继续到地铁口、路口和社区清雪。稿件还介绍了沙河中队组织队员到沙河消防救援站学习消防安全，以及沿地铁沿线、商业街和公园开展环境清洁等日常志愿服务。

**[昌平区“北京优农”品牌建设再创新高 品牌矩阵日趋完善](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026121416515747160/index.html)**（区农业农村局，2026-12-14）2026 年「北京优农」品牌遴选公告发布，昌平区共有 19 个品牌入选，较 2025 年再创新高。昌平草莓、昌平苹果两大核心公用品牌纳入「北京优农」市级品牌目录，区域公用品牌总数位居全市第一；另有企业品牌 9 个、产品品牌 8 个。

**[十三陵镇把交通安全送到村民身边](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026121409045894065/index.html)**（北京昌平 APP，2026-12-14）十三陵镇针对老年人和学生的出行特点开展交通安全宣讲，各村（居）依托广播、宣传栏和微信群普及出行常识。镇平安建设办公室联合昌平交通管理支队、区交通局、镇综合行政执法队，对镇域内大货车开展专项执法，严查超载、道路遗撒等问题。近日召开的交通安全责任网推进会上，交管部门民警结合近期案例讲解「开门杀」、酒驾等隐患。

**[聚焦技术攻关与产业应用 2026产创协同创新活动脑机专场在昌举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026121219150668654/index.html)**（北京昌平 APP，2026-12-12）12 月 11 日，以「脑智融合·创领未来」为主题的 2026 年产创协同创新活动脑机接口专场在昌平举办，由中国科协、全国工商联主办。稿件称，昌平已聚集脑机接口相关企业 49 家、占全市近一半，2025 年脑科学与脑机接口产业收入超 21 亿元，并力争 2027 年建成成熟产业集聚区。此前早报写过的是 2026 脑机接口大会，本条是另一场活动。

## 3. 全球头条

《卫报》World RSS 本次 curl 请求返回 403，网页抓取工具读取成功，本期列入。《纽约时报》只根据 World RSS 的标题与摘要改写。路透社、美联社本期不可用。昨日已写过的习近平抵达迈阿密与 G20 看点、塞尔维亚爆炸死亡人数升至 14 人、邦迪海滩枪击案一周年、梁杰财家属呼吁团结、以军截获俄研究船等，不再重写。

**[G20邁亞密峰會登場 習特今年四度碰面 貝安德首亮相](https://www.bbc.com/zhongwen/articles/c6grev7jgpdko/simp)**（BBC 中文，发布 2026-12-15 02:17 Asia/Shanghai）BBC 中文直播回放写道，中国国家主席习近平与美国总统特朗普在 G20 迈阿密峰会上实现今年第四度碰面，两人预计也将再次举行双边会谈。特朗普 12 月 14 日（星期一）的开场白中不少篇幅谈论俄乌战争，强调美国参与斡旋圣诞节等期间的短暂停火，同时批评俄乌之间嫌隙甚深、难以达成协议。特朗普随后邀请习近平发言，习近平说世界各国应避免经济问题政治化和泛安全化，中国经济正在为世界提供越来越多机遇。英国首相安迪·伯纳姆首次亮相 G20，在发言中促请普京结束战争。

**[Putin tells G20 Ukraine war is not an invasion as Burnham urges him to 'end killing now'](https://www.bbc.co.uk/news/articles/cwe9kepe14mdo)**（BBC，发布 2026-12-15 02:17 Asia/Shanghai，修订 2026-12-15 03:35 Asia/Shanghai）BBC 报道，普京通过视频连线向 G20 峰会发言，否认俄罗斯对乌克兰的战争是入侵，并批评西方对俄制裁；在他发言前，英国首相伯纳姆谴责了对乌克兰的「非法入侵」。BBC 说，这是多年来普京第一次有机会直接向这么多他视为对俄不友好的国家领导人讲话。BBC 并写道，峰会在迈阿密的 Trump National Doral 举行，为期两天。《卫报》G20 直播的 RSS 摘要称，被问及伯纳姆此前「只有普京能结束战争」的说法时，特朗普与盟友立场不同，表示「it takes two to tango」：[G20 live updates](https://www.theguardian.com/world/live/2026/12/14/g20-donald-trump-putin-zelenskyy-ukraine-burnham-economy-ai-latest-news-updates)。

**续报：[China earthquake kills 61 as rescuers search for survivors in freezing weather](https://www.bbc.co.uk/news/articles/c6p9d30727jro)**（BBC，发布 2026-12-14 09:18 Asia/Shanghai，修订 2026-12-14 23:03 Asia/Shanghai）BBC 援引中国官方媒体报道，甘肃西北部山区发生 5.8 级地震，至少 61 人死亡、100 多人受伤；地震发生在 12 月 14 日当地时间 05:13，震源深度 10 公里。数千栋建筑和房屋受损，部分倒塌，数十人被困；降雪和结冰路面给搜救带来困难。据新华社，超过 6,300 间房屋受损或被毁；正在美国出席 G20 峰会的习近平要求全力搜救、最大限度减少人员伤亡。BBC 中文报道同一事件：[中國甘肅地震致61人死亡 應急人員在嚴寒下搜救](https://www.bbc.com/zhongwen/articles/cmx2rzpqvzq3o/simp)。《纽约时报》和《卫报》的 RSS 标题写的死亡人数为至少 62 人，并称震级为 5.4 级，与 BBC 援引的数字不同：[Earthquake in Northwest China Kills at Least 62](https://www.nytimes.com/2026/12/14/world/asia/china-earthquake-gansu.html)。12 月 14 日早报在微博栏目写过这次地震的初步消息，本条补充伤亡、受损和救援情况。

**[Israel's new cabinet approves inquiry into 7 October 2023 attack](https://www.bbc.co.uk/news/articles/cm930evq1nv1o)**（BBC，发布 2026-12-14 17:52 Asia/Shanghai，修订 2026-12-15 00:03 Asia/Shanghai）以色列新政府一致批准成立针对 2023 年 10 月 7 日哈马斯领导的袭击的最高级别调查。总理艾森科特说，内阁正在「为我们的过去承担责任」。这个国家调查委员会将审视袭击前十年的政治和安全失误，以及随后战争期间的情况；那次袭击造成约 1,200 人死亡、251 人被挟持为人质。前总理内塔尼亚胡称该委员会是「洗白」，他一直反对成立调查委员会。BBC 说，成立独立的国家调查委员会是多数遇难者和人质家属的核心诉求，也是艾森科特阵营的重要竞选承诺。《纽约时报》RSS 摘要称，调查将部分审视内塔尼亚胡在任期间的行为：[Israel Starts Oct. 7 Inquiry, Including Into Netanyahu’s Actions Before](https://www.nytimes.com/2026/12/14/world/middleeast/october-7-inquiry-israel-eisenkot.html)。

**续报：[Russia confirms Christmas and New Year ceasefires in Ukraine](https://www.bbc.co.uk/news/articles/ckq6e3jy6gv5o)**（BBC，发布 2026-12-15 00:23 Asia/Shanghai）俄罗斯国防部表示，俄方同意在天主教圣诞节、新年和东正教圣诞节期间遵守停火，分为三段各 48 小时：12 月 24–25 日、12 月 31 日–1 月 1 日、1 月 6–7 日。基辅此前已同意这一提议，提议来自上周特朗普与普京的通话。BBC 说，泽连斯基没有受邀前往迈阿密，他在星期一早些时候呼吁 G20 盟友推动美国加快交付拦截导弹；他在 Telegram 上写道，美方告知因软件问题，已批准的 NASAMS 拦截弹交付无法在 1 月前完成，但他认为这个解释「难以当真」。12 月 12 日早报写过乌俄双方表示支持美方推动的圣诞和新年停火，本条是俄方正式确认停火时段，以及拦截弹交付受阻的新情况。

**[India's biggest airline cancels more than 200 flights after Microsoft outage](https://www.bbc.co.uk/news/articles/cmlyd4k9gk25o)**（BBC，发布 2026-12-14 15:54 Asia/Shanghai）BBC 报道，微软云平台 Azure 发生故障后，印度最大航空公司 IndiGo 取消了 280 多个航班，德里和孟买受影响最严重。印度民航部称，星期一 IndiGo 约 12% 的计划航班被取消。IndiGo 说系统已恢复，运营正回到正常，但建议乘客前往机场前查询航班状态；航空公司把故障归因于软件问题，称没有网络攻击的证据。这与 12 月 14 日早报 HN 栏目写过的 Azure 多区域存储故障，以及本期 HN 上微软 365 服务降级的讨论，属于同一波微软云服务问题的外溢。

**[Morocco appoints first ambassador to Israel after Eisenkot becomes PM](https://www.bbc.co.uk/news/articles/c820q7g14q55o)**（BBC，发布 2026-12-14 18:55 Asia/Shanghai，修订 2026-12-15 06:17 Asia/Shanghai）摩洛哥国王穆罕默德六世任命 Zineb Bentahila 为摩洛哥首任驻以色列大使，摩洛哥在以色列的代表机构由联络处升格为大使馆。国王此前表示，希望有摩洛哥犹太血统的艾森科特能改变其前任的强硬政策。《卫报》RSS 摘要也报道了这一任命：[Morocco appoints first ambassador to Israel to deepen ties](https://www.theguardian.com/world/2026/dec/14/morocco-appoints-first-israel-ambassador)。

**[Race to find survivors as dozens feared trapped in India coal mine](https://www.bbc.co.uk/news/articles/c32l5875vrpqo)**（BBC，发布 2026-12-14 14:57 Asia/Shanghai）印度西孟加拉邦一座煤矿星期日发生爆炸，至少 1 名工人死亡，50 多人据报被困。救援人员彻夜工作，但有毒气体浓度过高阻碍了进入矿井；初步调查显示爆炸可能由甲烷积聚引发。矿方称，通风扇损坏、浓烟降低能见度，救援队被迫返回地面。

**[At least 13 killed in armed attack in Colombia, president says](https://www.bbc.co.uk/news/articles/cjy5xz7y7y0do)**（BBC，发布 2026-12-14 20:38 Asia/Shanghai，修订 2026-12-15 02:16 Asia/Shanghai）哥伦比亚总统德拉斯普列拉说，卡利以南 Yarumales 村一处正在开会的房屋遭多名武装人员袭击，至少 13 人死亡、7 人受伤。这是近几天该国一系列袭击中的最新一起，其中包括星期日在哥伦比亚北部造成 6 名士兵死亡的两次无人机袭击；目前没有武装组织宣称负责。《卫报》RSS 摘要称，这波暴力是游击队对右翼总统打击行动的报复：[Gunmen kill at least 13 people in guerrilla-controlled region of Colombia](https://www.theguardian.com/world/2026/dec/14/colombia-gunmen-attack-padilla)。

**续报：[Teenager pleads not guilty to murder of chef in New York subway attack](https://www.bbc.co.uk/news/articles/cjlyd4pxkg47o)**（BBC，发布 2026-12-15 01:24 Asia/Shanghai，修订 2026-12-15 06:25 Asia/Shanghai）一名 17 岁少年对杀害华裔厨师梁杰财的谋杀指控表示不认罪；法官星期一裁定他将作为成年人在布鲁克林刑事法院受审，另外两名分别为 13 岁和 15 岁的嫌疑人因年龄原因在家事法院受审。此前几期写过梁杰财家属呼吁团结、悼念游行等，本条是案件进入审理程序的新进展。

**[Revered Indigenous leader Raoni Metuktire dies in Brazil](https://www.theguardian.com/world/2026/dec/14/indigenous-leader-raoni-metuktire-dies-brazil)**（《卫报》，RSS 时间 2026-12-15 04:12 Asia/Shanghai）RSS 摘要称，巴西最受尊敬的原住民领袖拉奥尼·梅图克蒂雷去世，他因反对环境破坏、保护原住民土地而获得国际声誉，标志性形象是唇盘和亮黄色羽毛头饰。《纽约时报》RSS 摘要称他享年 94 岁：[Raoni Metuktire, Amazonian Chief Who Defended Indigenous Rights, Has Died](https://www.nytimes.com/2026/12/14/world/americas/raoni-metuktire-dead.html)；《卫报》摘要则说他的年龄估计为 89 岁或 94 岁。

**[Xi Warns Europe Not to Try to Cut China Out](https://www.nytimes.com/2026/12/14/world/asia/china-europe-g20-trade-tensions-tariffs.html)**（《纽约时报》，RSS 时间 2026-12-14 20:40 Asia/Shanghai）RSS 摘要称，习近平把欧洲的贸易抱怨淡化为暂时的困难，而欧洲对华贸易逆差已超过每天 10 亿美元。另一篇报道讨论「第二次中国冲击」令欧洲警惕：[Fries, Coffins, Cars: A Second ‘China Shock’ Alarms Europe](https://www.nytimes.com/2026/12/14/world/europe/europe-china-shock-fries-coffins-cars.html)。

**[「雙城論壇」：蔣萬安連任後首次在台北舉行  有哪些看點？](https://www.bbc.com/zhongwen/articles/cqp830jvvnzeo/simp)**（BBC 中文，发布 2026-12-14 17:13 Asia/Shanghai）BBC 中文报道，台北上海城市论坛（双城论坛）将于本周三举行。上海代表团此次共有 100 人来台，包括上海市副市长卢山，但上海市台办正、副主任均未获准入境，是历年首次没有台办领导层参与论坛。

**[Somalia’s national airline takes off again 35 years after outbreak of civil war](https://www.theguardian.com/world/2026/dec/14/somalia-national-airline-takes-off-again-ceremony-mogadishu)**（《卫报》，RSS 时间 2026-12-14 17:57 Asia/Shanghai）RSS 摘要称，索马里正式重启国家航空公司，索马里航空的飞机 35 年来首次起飞；在摩加迪沙机场举行仪式后，一架载有 164 名乘客的飞机星期日飞往内罗毕。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集约在 2026-12-15 07:33 Asia/Shanghai（UTC+8）。30 条首页条目此前都没有写过。原文页中，Medium、Science.org、迈阿密大学医学院新闻页返回 403，华尔街日报返回 401，Ars Technica 返回 405，Gemini Agent 页面跳转到 Google 登录页；这些页面并非不存在，仍予列出，相关摘要依据 HN 标题、HN 附带链接和讨论。以下详写讨论最多或最热的十条。

**[DeepSeek-v4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/updates/)**（[HN 讨论](https://news.ycombinator.com/item?id=50889013)，1,775 点，771 条评论，发布 2026-12-14 20:40 Asia/Shanghai）这是当前首页最热的一条。DeepSeek 更新日志写明，DeepSeek V4.1 Flash 通过英伟达 GPU 和昇腾 950DT 联合训练，现已迭代至 DeepSeek-V4.1-Flash-1214，官方网页端、APP 与 API 模型同步变更，API 调用方式与价格不变。官方列出的基准分数包括 Terminal Bench 4.1 61.1、OSWorld V2.1 83.3、THU-ResearchMath 65.7，并称新模型借助并行工具调用显著缩短端到端任务耗时；这些是官方自报的数字。更新重点是自主使用电脑执行长程复杂任务的能力，可在 DeepSeek Harness、Codex、Claude Code、OpenCode 等框架中调用。[官方发布说明](https://api-docs.deepseek.com/zh-cn/news/news261214.md)称，新版本整体性能已媲美参数规模为其数倍的其他开源模型，但仍与海外顶尖模型存在差距，并给出了模型权重下载地址。HN 评论里有人讨论这是否意味着新的蒸馏来源，也有人认为更多来自基于大量用户数据的后训练。

**[Skydive](https://openai.com/index/meet-skydive/)**（[HN 讨论](https://news.ycombinator.com/item?id=50895017)，873 点，827 条评论，发布 2026-12-15 03:02 Asia/Shanghai）OpenAI 在 12 月 14 日发布 Skydive，称它是一种把语言转成操作的电脑界面：用户用语音或文字说出想做的事，它会实时查看屏幕、点击、输入并在桌面应用之间切换，用户可以观看、反馈并随时改变方向。OpenAI 称其速度比 ChatGPT 现有的电脑操作能力快 10 倍以上，基于 GPT-6 系列模型；在 OSWorld 2.1 上，准确率与同一模型此前的电脑操作功能相近，但每个任务约 2 分钟，此前约 11 分钟，这些是 OpenAI 自报的测试结果。首发在 macOS 版 ChatGPT 桌面应用中向欧洲经济区、英国和瑞士以外的 Pro 用户，以及全球 Business Premium 用户推出。OpenAI 还列出各套餐每周可用时长，例如 Pro 100 为每周 5 小时。HN 评论对演示评价不一，有人认为演示场景刻意，也有人认为这种能接入现有软件的方式更适合传统企业。

**[Permission received from Arm to keep running this site](https://arm.jonpalmisc.com/?date=20261214)**（[HN 讨论](https://news.ycombinator.com/item?id=50894458)，627 点，77 条评论，发布 2026-12-15 02:28 Asia/Shanghai）社区维护的 Arm 指令集参考站首页顶部更新写道：「This site is here to stay! :)」，站长 Jon 说，得益于社区对撤稿通知的大量回应，他得以联系到 Arm 的相关人员，并获得继续运营该网站的许可。该站提供 Armv8-A 和 Armv9-A 架构文档，并注明是社区资源，与 Arm 没有关联、也未获其背书。HN 评论中有人欢迎这一结果，也有人认为，运营一个信息网站需要公司许可本身就令人不安，问题并没有真正解决。

**续报：[HashiCorp HCP Terraform is still down after the weekend](https://status.hashicorp.com)**（[HN 讨论](https://news.ycombinator.com/item?id=50889233)，519 点，322 条评论，发布 2026-12-14 20:58 Asia/Shanghai）HashiCorp 状态页显示，HCP Terraform（原 Terraform Cloud）环境中发现未授权访问，服务暂停后正在准备恢复，预计在 2026 年 12 月 14 日美东时间晚 8 点（合 2026-12-15 09:00 Asia/Shanghai）前恢复服务；恢复后将新增一项功能，要求客户自行重新启用其租户的操作。该事件标注已持续 5 天，影响 HCP Waypoint 和 HCP Terraform。状态页同时列出 HCP Infragraph 快照和 HCP Vault Dedicated 部分功能的服务降级，均已持续 3 天。HN 评论中有人质疑为何要把 Terraform 状态交给托管服务，也有人认为事故处理中的沟通不足比故障本身更严重。12 月 9 日至 12 日的早报写过这次安全事件的早期消息，本条是服务在周末后仍未恢复的后续。

**[Google Antigravity CLI: 287 GB written in ~3.5h for a 25 MB background task log](https://github.com/google-antigravity/antigravity-cli/issues/1641)**（[HN 讨论](https://news.ycombinator.com/item?id=50888073)，467 点，194 条评论，发布 2026-12-14 18:40 Asia/Shanghai）GitHub 上的 issue 报告，Antigravity CLI 1.5.11 在 Linux 上，一个转入后台且一直没有结束的命令，其输出文件在运行期间每秒被整体重写一次；约 3.5 小时内写入约 287 GB，而日志文件本身只有 25 MB。报告者通过高频采样文件大小和读取进程写入字节数来佐证，并指出问题与后台任务在模型回合结束后未被取消或读取有关。issue 标签显示与 1.5.30 版本相关。HN 评论里有人列举其他软件也出现过类似的大量磁盘写入。

**续报：[Tell Congress: No ID Checks for Open Models](https://osaidefense.org/campaigns/stop-the-trace-act/)**（[HN 讨论](https://news.ycombinator.com/item?id=50892409)，384 点，71 条评论，发布 2026-12-15 00:32 Asia/Shanghai）这是 OSAI Defense 发起的游说页面，页面标注更新于 2026 年 12 月 12 日。页面称，2026 年 12 月 9 日，众议员 Gottheimer 和 Moolenaar 提出 H.R. 11301，即 TRACE Act：托管相关 AI 模型的网站须在下载前收集姓名、国家、所属机构和经验证的电子邮箱与电话号码，上传相关模型的个人须提供政府身份证件；法案覆盖来自「受关注外国实体」的模型及其衍生模型，目前在众议院能源和商务委员会，尚未成为法律。页面主张，对外来 AI 模型的安全担忧应认真回应，但不应要求所有下载者登记身份。12 月 12 日早报写过 HN 上「Dario Amodei wants to destroy open LLMs through the TRACE Act?」的讨论，本条是围绕该法案的新一轮动员页面。

**[Gemini Agent](https://gemini.google/overview/agent/)**（[HN 讨论](https://news.ycombinator.com/item?id=50893169)，358 点，191 条评论，发布 2026-12-15 01:12 Asia/Shanghai）本期打开该链接时被跳转到 Google 登录页，未能读取产品页内容。HN 评论中有人说，在美国访问时页面显示「Coming soon」和「Meet the new Gemini agent」，描述为「Personal, proactive, and powerful」，并有「One conversation. Built around your day.」等宣传语；也有欧洲用户表示看到的是「Coming Soon」，或被转到普通 Gemini 页面。有评论者认为这与其他公司的常驻智能体产品相似。以上页面内容来自评论者描述，未经本机直接核实。

**[No home](https://ethanmarcotte.com/wrote/no-home/)**（[HN 讨论](https://news.ycombinator.com/item?id=50894248)，264 点，97 条评论，发布 2026-12-15 02:15 Asia/Shanghai）网页设计师 Ethan Marcotte 写道，他在为客户网站做设计时，屏幕上突然弹出一个小窗口，里面有一个亮着的麦克风图标。他一度非常不安，担心录音被存储、访问或用于训练模型；后来确认它并没有在录音，点击麦克风图标时弹出的是 macOS 权限询问。他由此延伸到一个观点：「Every product feature is a story about the organization that shipped it」，并说这些年使用电脑的感受，就像看着不认识的人未经询问就往自己家里搬家具。文末注明配图是他自己做的示意图，并非真实弹窗，他也无意针对某个具体应用。

**[Service Degradation on Microsoft 365](https://status.cloud.microsoft/#2026-12-14)**（[HN 讨论](https://news.ycombinator.com/item?id=50891222)，243 点，102 条评论，发布 2026-12-14 23:21 Asia/Shanghai）状态页需要 JavaScript 才能显示，本机未能读取内容。HN 评论中有人贴出微软 2026 年 12 月 14 日 15:15 UTC（合 12 月 14 日 23:15 Asia/Shanghai）的状态更新：西欧地区出现网络层面的问题，影响多个 Microsoft 365 服务，大部分报告来自欧洲，影响范围仍在调查。评论里也有人注意到 OpenAI 服务同期出现问题，但只是猜测两者是否相关。

**[I cut GTA Online loading times by 70% (2021)](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/)**（[HN 讨论](https://news.ycombinator.com/item?id=50893962)，225 点，92 条评论，发布 2026-12-15 02:00 Asia/Shanghai）这是 2021 年的一篇性能分析文章重新登上首页。作者发现 GTA Online 的加载时间约为 6 分钟，而故事模式约 1 分 10 秒，随后通过调试定位到游戏在解析一份很大的 JSON 数据时，底层反复调用效率很低的字符串处理函数。HN 评论中有人回忆作者后来获得了漏洞赏金，也有人讨论为什么这类性能问题能长期存在。

**其余首页条目：**

- [US cybersecurity firm Kryptos Logic provided code which powered Predator spyware](https://www.lighthousereports.com/investigation/hidden-exploits/)（[HN](https://news.ycombinator.com/item?id=50893491)，191 点，20 条评论）：Lighthouse Reports 的调查称，曾因协助阻止 WannaCry 而闻名的美国公司 Kryptos Logic，长期向 Intellexa 的 Predator 间谍软件提供零日漏洞利用代码；Kryptos Logic 确认曾与 Intellexa 有业务关系，但称在得知相关制裁认定后已停止合作。
- [GPUI Kit 1.0](https://github.com/longbridge/gpui-kit/releases/tag/v1.0.0)（[HN](https://news.ycombinator.com/item?id=50890140)，176 点，45 条评论）：基于 Rust GPUI 的组件库发布首个稳定版，默认后端改为官方独立的 GPUI 0.3.0 crate。
- [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad)（[HN](https://news.ycombinator.com/item?id=50893397)，137 点，14 条评论）：面向开发者的开源后训练工具，用于把生产数据训练成路由、安全分类等专用小模型，目前为测试版。
- [Simulating iOS and Android](https://peachsim.com/why)（[HN](https://news.ycombinator.com/item?id=50894740)，129 点，17 条评论）：Peach 是一个「洁净室」实现的 iOS 和 Android 模拟器，用自研的平台框架实现运行未经修改的应用源码。
- [I got hacked and now treat local security with more care](https://mrlokans.work/posts/towards-a-more-secure-local-environment/)（[HN](https://news.ycombinator.com/item?id=50895210)，125 点，44 条评论）：作者记述 OpenAI API 密钥疑似泄露、账户被异常使用的经历，并反思本地智能体开发环境的安全习惯。
- [MacBooks can feel what you type: read keystrokes from the built-in motion sensor](https://github.com/ds-kimi/keytremor)（[HN](https://news.ycombinator.com/item?id=50896804)，117 点，40 条评论）：项目 keytremor 展示普通应用无需权限即可读取 MacBook 内置运动传感器，并用小型神经网络从敲击振动还原输入内容，项目自称在未见过的输入中恢复了 87.9% 的字符。
- [Agent Orange associated with higher myelodysplastic syndromes in Vietnam vets](https://news.med.miami.edu/agent-orange-exposure-higher-risk-myelodysplastic-syndromes-vietnam-veterans/)（[HN](https://news.ycombinator.com/item?id=50892628)，100 点，69 条评论）：原文返回 403，按标题为一项关于橙剂暴露与越南战争退伍军人骨髓增生异常综合征风险的研究。
- [Technical Review at Oxide](https://rfd.shared.oxide.computer/rfd/0801)（[HN](https://news.ycombinator.com/item?id=50895419)，95 点，26 条评论）：Oxide 的一份内部设计文档，介绍公司如何在从早期想法到代码评审的不同正式程度上开展技术审查。
- [NIH director says "Havana syndrome" research was manipulated, unethical](https://arstechnica.com/health/2026/12/nih-director-says-havana-syndrome-research-was-manipulated-unethical/)（[HN](https://news.ycombinator.com/item?id=50892557)，80 点，79 条评论）：原文返回 405，按标题为美国国立卫生研究院院长称「哈瓦那综合征」相关研究存在数据操纵和不道德问题。
- [Ant Colony Simulation](https://antcolonysimulation.com/)（[HN](https://news.ycombinator.com/item?id=50896194)，76 点，22 条评论）：一个由简单规则驱动的蚂蚁群落模拟，可以点击蚂蚁查看它在做什么及原因。
- [How AI is impacting Math 55 at Harvard](https://www.wsj.com/tech/ai/harvard-math-class-ai-future-34aa87fa)（[HN](https://news.ycombinator.com/item?id=50886353)，66 点，66 条评论）：华尔街日报文章，原文返回 401，按标题讨论 AI 对哈佛 Math 55 课程的影响。
- [Unauthorized access to the information system of France's Ministry of Finance](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/)（[HN](https://news.ycombinator.com/item?id=50897197)，62 点，8 条评论）：法国经济部 12 月 11 日的新闻稿称，财政部下属国库总司的信息系统遭网络攻击，12 月 9 日至 10 日夜间，攻击者利用一个与微软应用相关的严重漏洞入侵。
- [The 18th-century moral panic over reading novels](https://www.openculture.com/2026/12/when-a-reading-plague-swept-across-18th-century-europe.html)（[HN](https://news.ycombinator.com/item?id=50830528)，59 点，54 条评论）：回顾 18 世纪欧洲把沉迷阅读小说视为道德危机的历史。
- [Launch HN: AgentJam (YC W25) – Allow your agent to speak to any agent on the web](https://agentjam.com)（[HN](https://news.ycombinator.com/item?id=50891739)，55 点，33 条评论）：一个让智能体与网络上其他智能体协作的项目发布。
- [Generating Images Without Neural Networks: A Probabilistic Approach](https://medium.com/@sofiane.beloucif.contact/generating-images-without-neural-networks-a-probabilistic-approach-3a4ed5771a69)（[HN](https://news.ycombinator.com/item?id=50855993)，53 点，5 条评论）：原文返回 403，按标题是一种不使用神经网络、基于概率方法生成图像的尝试。
- [An offline computer fed through a webcam data diode](https://dataswamp.org/~solene/2026-12-09-offline-computer-data-diode.html)（[HN](https://news.ycombinator.com/item?id=50867840)，38 点，11 条评论）：用摄像头作为单向数据通道，向离线电脑传入数据的做法。
- [One Postgres branch after another](https://boringsql.com/posts/how-postgresql-branching/)（[HN](https://news.ycombinator.com/item?id=50825167)，22 点，0 条评论）：讨论 PostgreSQL 数据库分支的实现方式。
- [German, Anyone? (2006)](https://www.science.org/content/blog-post/german-anyone)（[HN](https://news.ycombinator.com/item?id=50851329)，19 点，12 条评论）：2006 年的旧文，原文返回 403。
- [Using Metadata in RTF](https://eclecticlight.co/2026/12/12/using-metadata-in-rtf/)（[HN](https://news.ycombinator.com/item?id=50870150)，7 点，0 条评论）：介绍在 RTF 文档中使用元数据。
- [LLM Memory Calculator](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/)（[HN](https://news.ycombinator.com/item?id=50891904)，6 点，0 条评论）：估算大模型推理和训练显存占用的计算器。

## 5. X 热门与科技圈

X 趋势采集约在 07:34 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）和美国（23424977）。星期二早晨的全球榜上，提及量最高的是 [Miami](https://x.com/search?q=Miami)（约 31.3 万次）和 [Putin](https://x.com/search?q=Putin)（约 24.3 万次），与 G20 迈阿密峰会相关；榜上还有影视相关的 [Gollum](https://x.com/search?q=Gollum)（约 6.1 万）、[Gray](https://x.com/search?q=Gray)（约 4.9 万）、[Hull](https://x.com/search?q=Hull)（约 4.2 万）、[Fernandes](https://x.com/search?q=Fernandes)（约 2.9 万）、[Tottenham](https://x.com/search?q=Tottenham)（约 2.7 万）。科技相关的 [Skydive](https://x.com/search?q=Skydive)（约 1.7 万次）同时出现在全球榜和美国榜。美国榜上还有 [Doral](https://x.com/search?q=Doral)（约 6.7 万）、[Talarico](https://x.com/search?q=Talarico)（约 3.3 万）、[Oracle](https://x.com/search?q=Oracle)（约 2.4 万）、[Don Lemon](https://x.com/search?q=Don%20Lemon)（约 2.1 万）、[Comey](https://x.com/search?q=Comey)（约 1.5 万）和 [Ten Commandments](https://x.com/search?q=Ten%20Commandments)（约 1.3 万）。

**Comey 案被驳回。** 美国榜上的 Comey 和 [Trevor McFadden](https://x.com/search?q=Trevor%20McFadden) 与同一件事有关。X 上多个账号转述，美国地区法官 McFadden 星期一以超过诉讼时效为由，驳回了司法部对前联邦调查局局长科米的指控，案件涉及科米被指在 2016 年授权向《纽约时报》泄露机密信息，例如 [NewsTongue 的帖子](https://x.com/NewsTongueX/status/2132585583805665680)。一些帖子补充说，司法部这次是以检察官签署的「criminal information」而非大陪审团起诉书提起指控，法官认为这种做法不能满足诉讼时效要求。本期没有打开法院文件或主流媒体报道核对，以上是 X 上的转述。同一天早些时候还有[帖子宣称](https://x.com/TruthExpostu2a/status/2132492290673217789)已对科米发出逮捕令、要求法警将其拘留，回复中有说法指出这指的是 2026 年 4 月北卡罗来纳州另一案的旧逮捕令，并非新情况；该说法应视为未经核实的传言。

**Oracle 财报。** 美国榜上的 Oracle 和 [$ORCL](https://x.com/search?q=%24ORCL) 围绕甲骨文财报。财报前，有[帖子](https://x.com/Creedopuffs/status/2132131724612034980)称甲骨文股价较 52 周高点低约 61%，另有[帖子转述](https://x.com/MarcJacksonLA/status/2132529563129504142)分析师 Dan Ives 在 CNBC 称这是一次「white knuckle」财报时刻；财报后，多个帖子称业绩超出预期、盘后股价上涨，但给出的涨幅不一，约 1% 到 7% 都有，例如[这条帖子](https://x.com/Creedopuffs/status/2132620640263843864)称调整后每股收益 2.04 美元、营收 221 亿美元，但积压订单从 6,640 亿美元降至 6,380 亿美元。这些数字和涨幅是 X 用户的说法，本期未用公司公告核对。

**Ten Commandments。** 《卫报》美国政治直播的 RSS 摘要称，美国最高法院拒绝审理得克萨斯州公立学校张贴「十诫」的案件，尽管 1980 年最高法院曾推翻肯塔基州的类似法律：['We are devastated': Texas plaintiffs in Ten Commandments in schools case condemn US supreme court decision – live](https://www.theguardian.com/us-news/live/2026/dec/14/house-farm-bill-vote-nvidia-g20-politics-blog-latest-updates)。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。

[DeepSeek Releases V4.1-Flash Update Boosting Agent Speed and Scores](https://x.com/i/trending/2132444181377273980)（更新时间 2026-12-14T19:01:18Z，合 2026-12-15 03:01 Asia/Shanghai）概括了 DeepSeek 12 月 14 日发布的 V4.1-Flash-1214，称其提升了智能体速度和基准分数，支持长时间的电脑操作任务，并已在 Hugging Face 等平台开放权重。与本期 HN 头条是同一事件。

[OpenAI Announces Surprise Livestream on Computer Use Featuring Sam Altman and Team](https://x.com/i/trending/2132546363850440849)（更新时间 2026-12-14T18:48:30Z，合 2026-12-15 02:48 Asia/Shanghai）称 OpenAI 临时安排了一场关于电脑操作能力的直播，宣传语是「Use your computer at the speed of thought」，与 Skydive 的发布页口号一致。Skydive 的讨论在 X 上以介绍和转述为主，例如 [fourweekmba 的帖子](https://x.com/fourweekmba/status/2132574604841435513)复述了 OpenAI 所称基准桌面任务从约 11 分钟缩短到约 2 分钟。

[Software Founders Question Future as AI Agents Clone Products](https://x.com/i/trending/2131924187983851555)（更新时间 2026-12-14T03:48:58Z，合 2026-12-14 11:48 Asia/Shanghai）称微软 AI 高管、前创业公司 CEO Nicolas Bustamante 说，创业公司创始人私下担心自己的产品可能沦为先进 AI 模型的一个功能，AI 智能体可以通过查看界面、复制用户流程，在几天内仿制软件；摘要称 YC 总裁 Garry Tan 认同这一趋势，并提出品味、个人能力和公司记忆系统等新的护城河。

[AI Pioneers Jordan and LeCun Call Out Altman and Amodei at Paris Summit](https://x.com/i/trending/2132347862029635842)（更新时间 2026-12-14T19:41:32Z，合 2026-12-15 03:41 Asia/Shanghai）称在 12 月 12 日巴黎举行的 AI Frontiers Summit 2026 上，加州大学伯克利分校的 Michael I. Jordan 和 Meta 的 Yann LeCun 批评 OpenAI 的 Altman 和 Anthropic 的 Amodei 等非研究者主导了公众讨论，两人主张把智能放在医疗、交通等集体系统中，而不是单一的超级智能体。

[Engineer Graduates with AI Agent Completing Entire Degree](https://x.com/i/trending/2132482857478283718)（更新时间 2026-12-14T20:03:06Z，合 2026-12-15 04:03 Asia/Shanghai）称软件工程师 Riley Walz 用自己搭建的 AI 智能体完成了 Newlane University 的 22 门课程并获得副学士学位，学校正在审查是否违反 AI 使用规定；教育界人士认为这暴露了在线学位在衡量学习成果上的缺陷。这是流传中的个案说法。

[South Korea Launches Free Public AI Service Tomorrow](https://x.com/i/trending/2132389612769395097)（更新时间 2026-12-14T16:49:20Z，合 2026-12-15 00:49 Asia/Shanghai）称韩国政府支持的「AI for All」项目于 12 月 15 日上午 10 点通过 SK Telecom、Kakao 和 KT 的服务上线，可通过电话、短信、即时通讯或电视免费使用；[Canada Launches Free Bilingual AI Course for All Citizens](https://x.com/i/trending/2132551582851969401)（更新时间 2026-12-14T22:14:37Z，合 2026-12-15 06:14 Asia/Shanghai）称加拿大政府推出免费双语课程「AI for All: Essentials for Canadians」。两条都是政府对公众普及 AI 的举措。

[OpenAI and Anthropic Publish AI-Generated Preprints Claiming Proofs of Major Mathematical Conjectures Including Riemann Hypothesis and abc Conjecture](https://x.com/i/trending/2132556723739394505)（更新时间 2026-12-14T23:06:41Z，合 2026-12-15 07:06 Asia/Shanghai）称 OpenAI 发布了 12 篇由未公开模型生成的预印本，提出广义黎曼猜想、abc 猜想等的证明，Anthropic 的 Levent Alpöge 也宣布了与 Claude 合作得到的黎曼猜想等结果。11 月下旬以来，早报多次写过 Alpöge 的黎曼猜想形式化声明及其验证进展，OpenAI 这批预印本是新的相关消息；这些证明是否成立仍需数学界检验，不能视为已证实。

[Paul Graham predicts AI will expose bogus papers in humanities and social sciences](https://x.com/i/trending/2132611671021486218)（更新时间 2026-12-14T23:06:35Z，合 2026-12-15 07:06 Asia/Shanghai）称保罗·格雷厄姆发帖说，揭穿造假的科学论文只是开始，AI 很快也会审视一直因读者少而较少受到检验的人文和社会科学论文。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-15 07:33 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#习近平出席G20第二十一次峰会#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%87%BA%E5%B8%ADG20%E7%AC%AC%E4%BA%8C%E5%8D%81%E4%B8%80%E6%AC%A1%E5%B3%B0%E4%BC%9A%23)。实时榜中标注为广告（「官宣」）的有「张亮麻辣烫官宣张亮」，不展开。

**[#习近平出席G20第二十一次峰会#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%87%BA%E5%B8%ADG20%E7%AC%AC%E4%BA%8C%E5%8D%81%E4%B8%80%E6%AC%A1%E5%B3%B0%E4%BC%9A%23) / [G20迈阿密峰会开幕](https://s.weibo.com/weibo?q=G20%E8%BF%88%E9%98%BF%E5%AF%86%E5%B3%B0%E4%BC%9A%E5%BC%80%E5%B9%95) / [专家解读G20迈阿密峰会](https://s.weibo.com/weibo?q=%E4%B8%93%E5%AE%B6%E8%A7%A3%E8%AF%BBG20%E8%BF%88%E9%98%BF%E5%AF%86%E5%B3%B0%E4%BC%9A) / [G20迈阿密峰会合影](https://s.weibo.com/weibo?q=G20%E8%BF%88%E9%98%BF%E5%AF%86%E5%B3%B0%E4%BC%9A%E5%90%88%E5%BD%B1) / [特朗普将送G20领导人高尔夫球杆](https://s.weibo.com/weibo?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%B0%86%E9%80%81G20%E9%A2%86%E5%AF%BC%E4%BA%BA%E9%AB%98%E5%B0%94%E5%A4%AB%E7%90%83%E6%9D%86)。** 12 月 14 日早报写过习近平抵达迈阿密和「G20迈阿密峰会」话题，本条是峰会开幕和首日议程的后续，内容见上文全球头条中 BBC 中文和 BBC 的报道：习近平与特朗普今年第四度碰面，普京视频发言，英国首相首次亮相 G20。

**[买车买首饰消费税新规来了](https://s.weibo.com/weibo?q=%E4%B9%B0%E8%BD%A6%E4%B9%B0%E9%A6%96%E9%A5%B0%E6%B6%88%E8%B4%B9%E7%A8%8E%E6%96%B0%E8%A7%84%E6%9D%A5%E4%BA%86) / [消费税调整影响解读](https://s.weibo.com/weibo?q=%E6%B6%88%E8%B4%B9%E7%A8%8E%E8%B0%83%E6%95%B4%E5%BD%B1%E5%93%8D%E8%A7%A3%E8%AF%BB) / [调整消费税](https://s.weibo.com/weibo?q=%E8%B0%83%E6%95%B4%E6%B6%88%E8%B4%B9%E7%A8%8E) / [消费税和老百姓有啥关系](https://s.weibo.com/weibo?q=%E6%B6%88%E8%B4%B9%E7%A8%8E%E5%92%8C%E8%80%81%E7%99%BE%E5%A7%93%E6%9C%89%E5%95%A5%E5%85%B3%E7%B3%BB)。** 据[财政部、海关总署、税务总局公告（财政部网站）](https://szs.mof.gov.cn/zhengcefabu/202612/t20261214_4006479.htm)，自 2027 年 1 月 1 日起，小汽车、摩托车、游艇、贵重首饰及珠宝玉石的消费税在零售环节征收，烟花爆竹在生产、委托加工、批发和进口环节征收，并取消木制一次性筷子税目。据[三部门有关司负责人答记者问（中国政府网）](https://www.gov.cn/zhengce/202612/content_7088782.htm)，这是落实「推进消费税征收环节后移并稳步下划地方」的部署，改革初期暂不调整消费税收入归属，仍为中央收入；负责人表示，此次调整涉及的税目税率水平基本不变，对全产业链条的税负水平影响不大，企业不得借税收政策调整恶意调价、虚假宣传。贵重首饰和珠宝玉石中，此前已在零售环节征税的金银首饰、铂金首饰和钻石及钻石饰品税率保持 5%，其他贵重首饰和珠宝玉石税率由 10% 降为 5%。微博上的讨论集中在买车、买首饰会不会涨价，官方口径是消费者不需要自行申报纳税。

**[DeepSeek正式发布新模型](https://s.weibo.com/weibo?q=DeepSeek%E6%AD%A3%E5%BC%8F%E5%8F%91%E5%B8%83%E6%96%B0%E6%A8%A1%E5%9E%8B) / [DeepSeek成本仅GPT零头](https://s.weibo.com/weibo?q=DeepSeek%E6%88%90%E6%9C%AC%E4%BB%85GPT%E9%9B%B6%E5%A4%B4)。** 对应 DeepSeek 12 月 14 日更新的 DeepSeek-V4.1-Flash-1214，详见上文 HN 栏目。据 [DeepSeek 官方价格页](https://api-docs.deepseek.com/zh-cn/quick_start/pricing.md)，`deepseek-flash` 目前对应这一版本，高峰时段每百万 tokens 输入（缓存未命中）2 元、输出 8 元，空闲时段价格减半。「成本仅 GPT 零头」是话题本身的说法，本期未找到可核对的成本对比数据。

**[问GPT6.3如何毁掉年轻人](https://s.weibo.com/weibo?q=%E9%97%AEGPT6.3%E5%A6%82%E4%BD%95%E6%AF%81%E6%8E%89%E5%B9%B4%E8%BD%BB%E4%BA%BA)。** 话题在榜，本期没有打开可核对的原始内容，只记录话题名称，不作展开。

**续报：[会宁5.8级地震已安置甘肃受灾群众7525人](https://s.weibo.com/weibo?q=%E4%BC%9A%E5%AE%815.8%E7%BA%A7%E5%9C%B0%E9%9C%87%E5%B7%B2%E5%AE%89%E7%BD%AE%E7%94%98%E8%82%83%E5%8F%97%E7%81%BE%E7%BE%A4%E4%BC%977525%E4%BA%BA) / [会宁震后第一夜村民怎么样了](https://s.weibo.com/weibo?q=%E4%BC%9A%E5%AE%81%E9%9C%87%E5%90%8E%E7%AC%AC%E4%B8%80%E5%A4%9C%E6%9D%91%E6%B0%91%E6%80%8E%E4%B9%88%E6%A0%B7%E4%BA%86)。** 据[新华社 12 月 14 日报道](https://www.news.cn/20261214/b87c802b96df46d2aa0b9bee36cc94b1/c.html)，记者从会宁 5.8 级地震新闻发布会上了解到，地震共造成甘肃 60 人遇难、142 人受伤；甘肃在灾区设立转移安置点 22 个，已妥善安置受灾群众 2,180 户、7,525 人。12 月 14 日早报写过地震发生的消息，本条是伤亡数字和安置进展。

**[男护工因百元嫖资杀害53岁女子](https://s.weibo.com/weibo?q=%E7%94%B7%E6%8A%A4%E5%B7%A5%E5%9B%A0%E7%99%BE%E5%85%83%E5%AB%96%E8%B5%84%E6%9D%80%E5%AE%B353%E5%B2%81%E5%A5%B3%E5%AD%90) / [因百元嫖资被害母亲曾担心影响孩子](https://s.weibo.com/weibo?q=%E5%9B%A0%E7%99%BE%E5%85%83%E5%AB%96%E8%B5%84%E8%A2%AB%E5%AE%B3%E6%AF%8D%E4%BA%B2%E6%9B%BE%E6%8B%85%E5%BF%83%E5%BD%B1%E5%93%8D%E5%AD%A9%E5%AD%90) / [女儿曾劝遇害母亲转行却未有出路](https://s.weibo.com/weibo?q=%E5%A5%B3%E5%84%BF%E6%9B%BE%E5%8A%9D%E9%81%87%E5%AE%B3%E6%AF%8D%E4%BA%B2%E8%BD%AC%E8%A1%8C%E5%8D%B4%E6%9C%AA%E6%9C%89%E5%87%BA%E8%B7%AF)。** 据[《南方周末》报道「百元命案：嫖客、母亲、高学历女儿们」](https://www.infzm.com/contents/346889)，53 岁的李芳 2025 年 7 月在西部某市遇害，起诉书显示嫌疑人因 100 元嫖资纠纷杀害了她，检察机关以故意杀人罪、盗窃罪、传播性病罪提起公诉，案件 2026 年 8 月开庭审理。报道写到，李芳的三个女儿中两人已取得硕士学位，小女儿在读博士，她们事后对未能帮助母亲脱离处境感到自责。网络讨论在对嫌疑人追责之外，也延伸到子女是否应为母亲的处境负责；无论起因如何，暴力行为的责任在行凶者。

**[男子假死了19年](https://s.weibo.com/weibo?q=%E7%94%B7%E5%AD%90%E5%81%87%E6%AD%BB%E4%BA%8619%E5%B9%B4)。** 据[澎湃新闻转载的媒体报道](https://www.thepaper.cn/newsDetail_forward_34698072)，浙江玉环 2002 年一起绑架案中逃脱的男子陈二（化名），在 2007 年其双胞胎哥哥车祸身亡后，谎称死者是自己并注销户籍，冒用哥哥身份躲避追查 19 年，后被警方在广东珠海抓获。

**[日本男偷拍被抓英语道歉后日语喊痛](https://s.weibo.com/weibo?q=%E6%97%A5%E6%9C%AC%E7%94%B7%E5%81%B7%E6%8B%8D%E8%A2%AB%E6%8A%93%E8%8B%B1%E8%AF%AD%E9%81%93%E6%AD%89%E5%90%8E%E6%97%A5%E8%AF%AD%E5%96%8A%E7%97%9B)。** 话题在榜，本期没有打开可核对的报道，只记录话题名称。

娱乐、体育与生活速览：儿子400元帽子被亲妈给牛犊戴上了、2026国剧盛典阵容发布、沈腾晒现发4收官合照、李嘉欣全程低头没看何超琼、郭晶晶在霍家的家庭地位有多高、许飞发文称我永远爱着这片国土、吴彤拿病危通知单后暂停工作、何超琼许晋亨离婚18年后再同框、痞幼与梅尼耶合照被指没边界感、我求你们都去吃水煮蛋、郑钦文获年度最佳复出球员、脂肪含量超级高的6种肉等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈。名单内近几天的节目大多已在前几期写过：Latent Space 的 Lovable 一期和 Jessy Huang 一期、a16z 的「The Two Things That Changed in AI This Year」、The Pragmatic Engineer 的 Railway 一期、Acquired 的乐高一期、Lenny's Podcast 的 Jeff Patton 一期、YC 的 Ollama 一期、All-In 第 300 期、Dwarkesh 的「Mr. Amodei, tear down this wall」、Lex Fridman #506，本期不再重写。No Priors 频道页上的「How Devin Hit $1.3B in 2 Years: Cognition CEO Scott Wu on Agentic AI」（视频 ID K-7ml6dpVJo）与 12 月 11 日早报写过的同一期节目相同，此前已判断为重新上传，不重复写入。本期只找到一条新的合格节目，不足四条，按实际数量写。

**[Reid Hoffman on How AI Will Reach the Rest of the Economy](https://www.youtube.com/watch?v=-UcrbIE1Mu0)**（a16z，59 分 50 秒，发布时间 2026-12-14 07:30:09 PT，合 2026-12-14 23:30:09 Asia/Shanghai）主持人是 a16z 的 Erik Torenberg 和 Josh Elman，嘉宾是 Reid Hoffman。官方简介说，AI 正在让编程、实验和创办公司变得便宜得多，但 Hoffman 认为这种转变会不均衡地到来，而不是一下子全面铺开。简介概括的讨论包括：回顾过去一年 AI 的变化，从编程智能体的爆发，到智能体工作流在经济其他领域较慢的采用；为什么 AI 原生公司可能需要重新设计整个流程，而不是把新工具叠加在旧流程上；创始人应如何重新思考实验、资本和持久性；以及 Hoffman 认为年轻人选择不用 AI 是严重的错误。节目还涉及消费级 AI、大学、中国、公众信任，以及 Hoffman 认为面对 AI 转型，更有用的回应是发挥能动性，而不是抗拒技术变化。章节包括 What Changed in AI、What's Next After Coding?、Transformation, Not Replacement、Why AI Adoption Is Uneven、Advice for Young Founders、Durability and Theory of Capital、The Next Consumer Shift、Why Americans Distrust AI、Co-Evolution With China、AI Companions vs. Human Friends。以上均为节目官方简介的概括，不代表对节目内容的逐字记录。

## 8. 本月阅读与今日书摘

今天是星期二。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期二的早报仍写在开盘前：黄金较上一期早报下跌约 2.03%；官方中间价更新为 12 月 14 日的 6.7057，A 股 12 月 14 日小幅收涨。北京早晨继续寒冷，实况 −7.0℃，今天白天多云、最高 0℃，夜里最低 −8℃。本地方面，海淀区十八届人大一次会议 12 月 14 日开幕，昌平区政协七届一次会议举行预备会议，两区都在换届会议期间。国际新闻围绕 G20 迈阿密峰会首日展开，普京视频发言否认「入侵」，俄方确认圣诞和新年停火时段；甘肃会宁地震的死亡人数已超过 60 人，以色列新内阁批准成立 10 月 7 日袭击调查委员会。技术圈里，AI 操作电脑成为共同焦点：DeepSeek 更新 V4.1-Flash，强化自主操作电脑的能力；OpenAI 发布面向 macOS 的 Skydive；X 和微博上都有相应讨论。另一条线索是基础设施的可靠性：HCP Terraform 在周末后仍未恢复，微软云故障导致印度 IndiGo 取消大量航班。微博上，消费税征收环节后移的新规引发对买车、买首饰价格的讨论。油管本期只有 a16z 一条新节目，官方简介里最值得记住的判断是：AI 带来的转变会不均衡地到来，而不是一下子全面铺开。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
