---
layout: post
title: "早报 · 2026-12-03"
date: 2026-12-03 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-03 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/03/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 3 日（星期四）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:35 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:35，原文页约在 07:38；X 热榜与相关新闻摘要约在 07:36–07:37；油管频道页约在 07:38，节目页约在 07:38–07:39。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401；美联社经由 RSSHub 的源返回 403（Cloudflare 验证页），这三家本期不列入。《纽约时报》World RSS 可用，但正文页返回 403，相关条目只根据 RSS 标题与摘要改写。BBC 中文简体 RSS 地址重定向至繁体源，本期按该源整理，部分条目另打开了简体正文页。今天是星期四早晨，写稿时当日人民币中间价（通常约 09:15 公布）和 A 股开盘（09:30）尚未公布，人民币中间价采用 12 月 2 日已公布的官方中间价，A 股采用 12 月 2 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期四早晨，证券市场尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,650.31 美元/盎司 | 较上一期早报（2026-12-02 07:29:44 Asia/Shanghai (UTC+8)）+47.62（+1.32%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3650.310059，报价单位为美元/盎司；接口 updatedAt 为 2026-12-02T23:34:46Z（合 2026-12-03 07:34:46 Asia/Shanghai）。涨跌按上一期早报入库的同源读数 3,602.69 计算。 | 采集 2026-12-03 07:35:03 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7079 | 较上一发布日（2026-12-01）的 6.7069 上调 0.0010 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。今天是星期四，写稿时当日中间价尚未公布，本条为 12 月 2 日（星期三）已公布的中间价，不是尚未发生的周四中间价。接口时间戳 tstext 为 2026-12-03 07:35:03。 | 采集 2026-12-03 07:35:03 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.677358 | 较上一期早报（2026-12-01 08:02:31 Asia/Shanghai (UTC+8)）+0.009709（+0.15%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Wed, 02 Dec 2026 00:02:32 +0000（合 2026-12-02 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Thu, 03 Dec 2026 00:35:42 +0000（合 2026-12-03 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 12 月 2 日这次日更。上一期早报入库的是 12 月 1 日那一笔读数 6.667649。 | 采集 2026-12-03 07:35:03 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,667.76 | 较昨收 3,653.22 +14.54（+0.40%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 2 日（星期三）收盘价，开盘 3,655.25，最高 3,682.58，最低 3,649.23，行情时间戳 20261202161427。今天是星期四，写稿时尚未开盘，本期采用该日收盘而非开盘或盘中价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,667.7551、+14.5326、+0.40%，价格一致。[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 本期返回 502，未能交叉核对。 | 采集 2026-12-03 07:35:03 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 11,062.43 | 较昨收 11,001.46 +60.97（+0.55%） | 同一组腾讯财经接口，12 月 2 日收盘价，开盘 11,046.89，最高 11,140.06，最低 10,946.99，行情时间戳 20261202161433。新浪财经交叉核对为 11,062.43、+60.975、+0.55%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报回升；市场化参考汇率略走高。A 股和人民币中间价都是 12 月 2 日那一组已公布的官方数字，不是对今天开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；接口 https://weather.cma.cn/api/weather/view?stationid=54511 于 2026-12-03 07:35:04 Asia/Shanghai（UTC+8）返回成功，lastUpdate 为 2026/12/03 07:25。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。该接口本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有降水量字段，不编造雨量。预警列表 alarm 本期为空。

**当前实况**（接口 now，源站更新 2026/12/03 07:25）：气温 3.5℃，体感 −1.1℃，天气相关字段为东北风、风力「3级」、风速 4.2 米/秒，湿度 35%，气压 1027.0 百帕，降水量 0.0。

**今日（12 月 3 日，星期四）预报：** 白天晴，最高 8.0℃，南风微风；夜间晴，最低 −1.0℃，南风微风。

**未来 2–3 天展望：**

- 12 月 4 日（星期五）：白天多云，最高 9.0℃，东北风微风；夜间小雨，最低 1.0℃，东北风微风。
- 12 月 5 日（星期六）：白天小雨，最高 5.0℃，北风微风；夜间阴，最低 1.0℃，东风微风。
- 12 月 6 日（星期日）：白天小雨，最高 4.0℃，东北风微风；夜间小雪，最低 −3.0℃，东南风微风。

### 海淀区与昌平区本地新闻

本地新闻列表于 07:35 前后抓取，原文页约在 07:38。已经写过的事件不重复展开。海淀区第十四次党代会此前已预告于 12 月 1 日至 4 日召开，今早区政要闻、政务动态等列表里仍未见开幕或会议进程的新稿，故不把旧预告再写一遍。

#### 海淀区

**[2026第二届“人工智能+”产业生态大会举行](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261202_4837910.shtml)**（海淀时报，余婧雯；区政府要闻 12 月 2 日稿）大会在中关村展示中心会议中心举行，中国互联网协会理事长杨杰，国家数据局副局长夏冰，工业和信息化部科技司司长魏巍，海淀区委书记王少峰致辞，中国工程院院士邬贺铨作主旨报告。王少峰在致辞中称，人工智能正进入赋能实体经济的应用创新阶段，并介绍海淀在算力与数据布局、基础教育、智能交通、防灾减灾等场景上的做法；面向未来，稿件写到将推进百年京张 AI 创新带、开放城市治理与民生服务测试场景等。开幕会上发布了 2026 年「人工智能+」应用案例征集成果，并启动「智擎」工程化人才计划与「人工智能+医疗健康」共建计划。大会为期三天，安排开幕会、专题论坛等 20 余场次。

**[征地公告-京（海）政地征〔2026〕21-2号-海淀区安阳西路（西六环-北清路）道路工程项目(周家巷村)](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837844.shtml)** 安阳西路工程此前已就北安河村地块发布 21-1 号公告。本期新见针对苏家坨镇周家巷村经济合作社的补偿安置公告：用地为城市次干路，征收集体土地 0.0466 公顷，北京市人民政府批准文号为京政地字〔2026〕205 号，公告期限自 2026 年 12 月 2 日起至 12 月 16 日止。建设单位为北京海融达投资建设有限公司。

**[征地公告-京（海）政地征〔2026〕22号、23号-上庄镇市政综合服务站](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837847.shtml)** 两份公告均由北京海淀城市服务集团有限责任公司作为建设单位，土地用途为 U22 环卫设施用地，批准文号分别为京政地字〔2026〕212 号、223 号，公告期限均为 2026 年 12 月 2 日至 12 月 15 日。[22 号](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837847.shtml)对应 HD00-0205 街区 0116 地块，征收上庄镇永泰庄村集体土地 0.1200 公顷（林地）；[23 号](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261201_4837846.shtml)对应同街区 0084 地块，征收上庄镇梅所屯村集体土地 0.1200 公顷（耕地）。

#### 昌平区

**[京蒙协作结硕果 昌太同心谱新篇](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120119094210420/index.html)**（北京昌平 APP，2026-12-01 19:25）稿件回顾昌平区与内蒙古太仆寺旗自 1996 年结成帮扶对子以来的协作：称近 4 亿元协作资金、200 余个惠民项目落地，并列举脱毒种薯繁育、智能温室、「甄选太旗」农特产品进京等例子。文章写到对口帮扶任务「圆满收官」，两地将转入常态化协作。文中「近 4 亿元」「累计销售额突破十亿元」等数字均为区政稿口径。

**[中德生命健康产业跨境合作（昌平）交流会成功举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120110530286075/index.html)**（北京昌平 APP，2026-12-01 11:08）11 月 27 日，区商务局联合德国东部国际经济合作委员会、国际健康与环境产业联合会召开交流会，方向包括协助区内企业对接德国医疗器械、数智骨科、康复养老等场景，并介绍引进相关项目与技术。区内未来科学城管委会、昌发展、王府医院、爱康宜诚等代表参加座谈。

**[区政府与区总工会联席会议暨推进产业工人队伍建设改革协调小组工作会召开](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120119055036422/index.html)**（北京昌平 APP，2026-12-01 19:21）会议于 11 月 27 日召开，区委副书记冷强田出席。报道称会议强调党建引领产业工人队伍建设改革，做强「昌平工匠杯」「昌平金蓝领」竞赛，并审议通过协调小组成员单位名单；区国资委、雪迪龙科技与福田康明斯分享了相关工作。

**[高雅艺术唱响科创之城 国家大剧院百场公益演出走进未来科学城](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120110514716933/index.html)**（北京昌平 APP，2026-12-01 11:07）11 月 27 日，「深入生活，扎根人民」国家大剧院百场公益演出专场在未来科学城举行，稿件称现场有入驻央企、科研机构、服务保障单位员工及部分居民共 200 余人观演。

**[老城街道空间美学指引研究启动 续写魅力永安新章](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120115353596344/index.html)**（北京昌平 APP，2026-12-01 15:50）市规划自然资源委昌平分局会同城北、城南街道开展昌平老城街道空间美学指引研究，计划以鼓楼十字街、松园路作为第一批重点示范街道，稿件写到将以低扰动、微更新方式推进街巷空间提质。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。以下条目来自 BBC World、BBC 中文和《纽约时报》World RSS（后者只根据标题与摘要改写）。

**[German embassy in Kyiv damaged as 25 killed in Russian attacks across Ukraine, officials say](https://www.bbc.co.uk/news/articles/cx7v2m90p87qo)**（BBC，2026-12-02 16:31 GMT 首发，页面显示随后有更新；合 2026-12-03 00:31 Asia/Shanghai 起）乌克兰官员称，俄罗斯无人机袭击在全国造成至少 25 人死亡，基辅至少 10 人死亡、数十人受伤；德国大使馆外墙受损，无人员伤亡。泽连斯基称袭击是「绝对蓄意、公然而卑劣的俄罗斯恐怖」。哈尔科夫主公交站、扎波罗热、敖德萨、波尔塔瓦和斯洛维扬斯克等地也有人员伤亡，内政部长称全国受伤超过 90 人。《纽约时报》RSS 同时以 [Russian Strikes, Including on Opera House, Kill Civilians in Kyiv](https://www.nytimes.com/2026/12/02/world/europe/kyiv-russian-strikes-civilians.html) 报道歌剧院一带遇袭。

**[Rubio warns Ukraine war risks spreading into other countries](https://www.bbc.co.uk/news/articles/cqe85n2mmkg3o)**（BBC，2026-12-02 17:43:20 GMT，合 2026-12-03 01:43:20 Asia/Shanghai）美国国务卿鲁比奥在布鲁塞尔北约峰会上表示，乌克兰战争存在向其他国家扩散的风险；报道称盟友对敌对行动可能蔓延到北约领土感到担忧。

**[US Supreme Court divided over bans on assault-style rifles used in many mass shootings](https://www.bbc.co.uk/news/articles/c3174x15x75wo)**（BBC，2026-12-02 23:01:50 GMT，合 2026-12-03 07:01:50 Asia/Shanghai）美国最高法院就多州及华盛顿特区禁止 AR-15 等突击风格步枪的法律举行口头辩论，历时逾两小时。特朗普政府的美国总检察长 Sauer 主张推翻相关禁令；挑战方律师称数千万美国人拥有此类步枪。这组辩论也解释了今晨美国 X 热榜上 AR-15、Second Amendment、SCOTUS 等高频话题。

**[美国国防部称中国测试新型太空武器，可击中卫星](https://www.bbc.com/zhongwen/articles/cw3dg0nl3ym0o/simp)**（BBC 中文，2026-12-02 07:11 GMT，合 15:11 Asia/Shanghai）五角大楼表示中国近期测试了一套太空武器系统，但未公布细节。BBC 中文转述路透社稍早引述匿名消息人士的说法，称这是 10 月底在近地轨道进行的动能武器系统测试，可用导弹或其他投射物击中卫星。中国驻美大使馆回复美联社时称，中方主张和平利用外空，反对外空武器化和军备竞赛。报道并写到，特朗普被问及此事时表示美方正在「关注」，并称「我们也在太空测试很多东西」。上述测试细节来自匿名转述，并非五角大楼的逐条证实。

**[North Korea and China pledged closer ties in Kim's first state visit](https://www.bbc.co.uk/news/articles/c6j9myvpx1xvo)**（BBC，2026-12-02 05:04 GMT，合 13:04 Asia/Shanghai；续报）金正恩与习近平的国事访问会谈已见诸官方报道。朝中社称双方同意进一步加强政治与经济协作；中国官方媒体称习近平对金正恩的领导表示「坚定支持」。BBC 写到，这是 1982 年以来朝鲜领导人首次对华「国事访问」，与此前常在回国后才公布的「工作访问」不同。相关背景亦见 BBC 中文 [金正恩国事访问中国并与习近平会谈 目前我们都知道什么](https://www.bbc.com/zhongwen/articles/ck4gnjx4xee0o/trad)。

**[US considering new Arctic strategy that would push allies to ramp up security spending](https://www.bbc.co.uk/news/articles/c6y80j3yexgyo)**（BBC，2026-12-02 10:18:44 GMT，合 18:18:44 Asia/Shanghai）BBC 获得一份仍在审阅、尚未公布的五角大楼北极战略草案，称其将以比拜登政府框架更强硬的口径，要求加拿大、英国及其他北约成员国增加该地区安全开支，并涉及格陵兰等区域。一名看过草案的欧洲官员称，盟友不会喜欢这种语气。报道强调计划仍可能在发布前修改。

**[South Africa police investigate funeral parlour fraud after 122 bodies found in Cape Town](https://www.bbc.co.uk/news/articles/ck7v2mqd93mgo)**（BBC，2026-12-02 14:53:53 GMT，合 22:53:53 Asia/Shanghai）南非警方称，11 月两周内在开普敦发现 122 具遗体，怀疑与殡仪馆欺诈有关：10 具在两处公墓的合葬棺木中，其余在一处存放设施。目前已确认 30 具身份，另有 30 具因腐烂严重暂无法辨认；已立 4 起诈骗案并逮捕 1 人。警方尚未说明涉及多少家殡仪馆或具体动机。

**[Confusion as hundreds feared dead in boat incident off Mauritania](https://www.bbc.co.uk/news/videos/cqy80jm9497go)**（BBC 视频报道，页面显示近期更新；续报）昨日早报已写毛里塔尼亚沿岸沉船。BBC 今日称细节仍有混乱：联合国称这是「悲剧性船只事件」，船大约两周前从塞内加尔巴尔尼（Bargny）出发、载有 300 多人；一名地方官员对 BBC 表示约 224 人下落不明。联合国称船只在风浪中返回并在毛里塔尼亚搁浅。《纽约时报》RSS 条目 [Migrant Boat From Senegal Capsizes off Mauritania, Killing at Least 100](https://www.nytimes.com/2026/12/01/world/africa/migrants-capsized-mauritania-senegal.html) 给出的死亡数字是「至少 100」——与昨日「220 多人死亡」及今日「约 224 人失踪」并不完全一致，本期只记下各源口径，不采信单一确数。

**[台湾九合一选举：国民党丢六县市，郑丽文鞠躬道歉但未提辞职](https://www.bbc.com/zhongwen/articles/cqx2e55k1z8eo/simp)**（BBC 中文，吕嘉鸿，2026-12-02 09:47 GMT，合 17:47 Asia/Shanghai；续报）选举结果已在此前早报写过。12 月 2 日，国民党主席郑丽文在选后首场中常会上率党务主管鞠躬致歉，但未宣布辞职，并称将展开「全台请益检讨之旅」。报道写到党内有人要求至少秘书长请辞；同时有 8 席因当选县市长而空出的立法委员席次须补选。

其他仍在进展、但今日只作索引的条目：《纽约时报》RSS 称 [以森科特（Eisenkot）组阁并取代内塔尼亚胡的安排可能取决于与极端正统派政党的协议](https://www.nytimes.com/2026/12/02/world/middleeast/israel-ultra-orthodox-party-netanyahu-eisenkot.html)；[西班牙警方申请调查看守首相桑切斯](https://www.nytimes.com/2026/12/02/world/europe/sanchez-spain-investigation.html)；[黎巴嫩推动解除真主党武装的行动蔓延到贝鲁特街头](https://www.nytimes.com/2026/12/02/world/middleeast/lebanon-hezbollah-beirut-protests.html)。杜特尔特海牙审判、金正恩访华收获等亦有后续报道，不重复展开。

## 4. Hacker News 近期文章

首页抓取自 [Algolia 前端接口](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集 2026-12-03 07:35:04 Asia/Shanghai（UTC+8）。对讨论最多或最热的条目打开了原文；美国国家安全局官网返回 403，该条依据检索到的官方新闻稿文本与独立评述改写，并保留原链接。The Next Platform 原文页先遇到验证墙，后经抓取工具打开。GameMaker 博客在本机 curl 被重定向到限制页，后经抓取工具打开正文。Meta 宣布 IRL App 的 irl.meta.com 返回 404，该条不列入。CellGemma 昨日已写过，只作一行续报。

**[NSA advises immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)**（[HN 讨论](https://news.ycombinator.com/item?id=50730738)，1460 分，818 评；提交 2026-12-02 15:52:27Z，合 23:52:27 Asia/Shanghai）12 月 2 日，美国国家安全局发布新闻稿，建议国家安全系统（NSS）的所有者、运营方和供应商立即加快转向后量子密码（PQC）。稿件称，前沿「SI」公司已向美国政府负责任披露近期发现，这些发现影响目前仍在使用的部分密码系统；叠加量子计算风险，以及对手已经在收集密文以便将来解密（即所谓「现在收获、将来解密」），拖延现代化会增加成本和任务中断。建议包括优先落实 CNSA 2.0、清点密码依赖、制定现代化计划，并关注固件签名与硬件信任根等难以事后更换的环节。官网页面本期直接请求返回 403，以上内容来自对该新闻稿公开文本的检索摘录。

**[What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)**（Filippo Valsorda，[HN 讨论](https://news.ycombinator.com/item?id=50734452)，421 分，129 评；2026-12-02 19:24:41Z，合 2026-12-03 03:24:41 Asia/Shanghai）密码工程师 Valsorda 迅速写了一篇解读，强调这是他结合 NSA 既有建议「读出来」的判断，而不是新闻稿里的逐句结论。他的摘要是：256 位椭圆曲线（P-256 与 Curve25519/X25519/Ed25519）「很可能已被攻破或明显弱于原先估计」；RSA 与 P-384 或许可以作过渡，但攻击只会增强，量子计算仍在到来，因此只能是权宜之计；ML-DSA 与 ML-KEM「目前看来仍好」，需要尽快迁移，而且要比原计划更快。这是专业评述，不是官方点名某条曲线已经作废。

**[Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)**（Jason A. Donenfeld，[HN 讨论](https://news.ycombinator.com/item?id=50736464)，290 分，57 评；2026-12-02 21:26:00Z，合 2026-12-03 05:26:00 Asia/Shanghai）WireGuard 维护者在邮件列表说明项目已在关注近期与人工智能相关的密码学讨论，并提醒协议本就有 256 位预共享密钥选项：若能经由安全离线渠道预共享，安全性取决于 ChaCha20 密钥而非非对称原语。他同时提到，可在已建立的隧道中运行后量子或多种密钥交换，再把结果写入预共享密钥槽。OpenSSH 也有专门的 [Post-Quantum Cryptography](https://www.openssh.org/pq.html) 说明页出现在首页（149 分，13 评）。

**[Anthropic and OpenAI should release their secret internal models](https://www.dwarkesh.com/p/no-internal-external-gap)**（Dwarkesh Patel，[HN 讨论](https://news.ycombinator.com/item?id=50735572)，398 分，224 评；2026-12-02 20:28:54Z，合 2026-12-03 04:28:54 Asia/Shanghai）Patel 认为实验室若把最强模型留在内部、只对外放出较弱版本，公众就无法看见真实能力，也难以形成对齐与监管所需的反馈。章节标题包括「对公众太危险的东西，对递归自我改进也太危险」「现实世界是我们仅有的对齐评测」以及「实验室可以单方面缩小内外差距」。这是评论，不是对哪一家实验室内部模型清单的核验。

**[The end of freelance web development](https://marcarea.com/weblog/2026/11/04/ai-and-me)**（[HN 讨论](https://news.ycombinator.com/item?id=50732864)，277 分，243 评；2026-12-02 18:00:41Z，合 2026-12-03 02:00:41 Asia/Shanghai）从业 17 年的自由职业者 Marc 写道，客户如今用少量 token 就能得到更好结果，他的网页开发业务难以为继；管理工作在他看来更接近「微管理」，因为仍需通读模型产出以免出错。「等管理编程代理不再是微管理的那一天，才是编程被解决的那一天。」这是个人经验之谈，不是行业统计。

**[Nvidia Partners with SpaceX to Launch Datacenters into Space](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)**（The Next Platform，Jeff Burt，[HN 讨论](https://news.ycombinator.com/item?id=50730556)，250 分，715 评；2026-12-02 15:41:51Z，合 23:41:51 Asia/Shanghai）文章写于 Nvidia 在华盛顿举办 GTC DC、黄仁勋到国会作证的同一周，引述公司超算与 HPC 业务副总裁 Ian Buck，讨论把数据中心送入太空以缓解地面选址、电力和社区反对。检索还显示 Nvidia 投资者关系页有题为 [NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in Partnership With SpaceX](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Vera-Rubin-NVL72-Space-Computing-Platform-in-Partnership-With-SpaceX/default.aspx) 的新闻稿；文中 PwC 关于 AI 基础设施开支的估计是文章引用的咨询机构说法。地面反对与轨道方案仍是正在讨论的产业叙事，实施节点以官方与报道口径为准。

**[GameMaker adopts Godot's AI policy, hoping to establish consistency](https://gamemaker.io/en/blog/gamemaker-ai-contributions)**（Russell Kay，2026-12-01，[HN 讨论](https://news.ycombinator.com/item?id=50729675)，186 分，190 评；2026-12-02 14:48:05Z，合 22:48:05 Asia/Shanghai）GameMaker 在扩大源码开放的同时，宣布采用 Godot 引擎既有的 AI 贡献准则：架构、规划、缺陷修复和批准必须有人审阅，不接受「不再手写代码」的路线，也不会用聊天机器人替换编辑器。稿件称，AI 降低了提交门槛，也容易产生不理解架构的低质量补丁；与 Godot 对齐是为了在争议很大的时期给贡献者一套更清楚的预期。

**[B.C. home suspected of hosting North Korean 'laptop farm' raided by RCMP](https://www.cbc.ca/news/canada/north-korea-remote-workers-home-raid-9.7432396)**（CBC，Matthew Pierce、Scott Anderson、Mark Kelley，[HN 讨论](https://news.ycombinator.com/item?id=50731512)，119 分，130 评；2026-12-02 16:35:22Z，合 2026-12-03 00:35:22 Asia/Shanghai）加拿大皇家骑警突击搜查不列颠哥伦比亚省萨里一处住宅，怀疑其是朝鲜 IT 人员使用的「笔记本电脑农场」。CBC《第五庄园》称已追踪相关问题一年以上，包括以虚假加拿大公司身份进入私营部门和政府项目；报道写到这处住所的计算机与包括 Telus 在内的多家公司有关联。此为调查报道中的指控与执法行动，案件细节以官方后续说明为准。

**[AI adoption is an org design problem](https://cottageindustry.ai/p/ai-adoption-is-an-org-design-problem)**（[HN 讨论](https://news.ycombinator.com/item?id=50733215)，100 分，64 评；2026-12-02 18:22:32Z，合 2026-12-03 02:22:32 Asia/Shanghai）作者把企业采用人工智能的瓶颈写成组织设计问题，而不是模型或工具清单本身。适合与上面自由职业者那篇对照：一边是个人业务被 token 价格击穿，一边是公司内部仍过不了流程与权责这一关。

**[Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)**（Google DeepMind，[HN 讨论](https://news.ycombinator.com/item?id=50731215)，92 分，19 评；2026-12-02 16:20:23Z，合 2026-12-03 00:20:23 Asia/Shanghai）DeepMind 介绍用智能体加形式化验证寻找更快量子算法的工作。它与 NSA 顾问、Anthropic 格密码论文不是同一件事，但同处「人工智能开始改写密码与量子算法时间表」的讨论里。

CellGemma 昨日已介绍，今日首页另有 [DeepMind 模型页](https://deepmind.google/models/gemma/cellgemma/)（559 分，109 评）指向同一项目，不重复展开。

**其余首页条目（短列表）：**

- [Ask HN: Who is hiring? (December 2026)](https://news.ycombinator.com/item?id=50716606)（153 分，199 评）：十二月招聘帖。
- [Ask HN: Who wants to be hired? (December 2026)](https://news.ycombinator.com/item?id=50716605)（72 分，439 评）：求职帖，评论数很高。
- [Amber Eye: a Slay the Spire engine approaching top-level play](https://8e9f.github.io/amber_eye/)（[HN](https://news.ycombinator.com/item?id=50733552)，151 分，79 评）：接近高水平对局的《杀戮尖塔》引擎。
- [Zig gets improved float parser/formatter](https://codeberg.org/ziglang/zig/pulls/37793)（[HN](https://news.ycombinator.com/item?id=50733624)，141 分，33 评）：本机打开 Codeberg 拉取请求页返回 403，链接仍列出。
- [Subminute CI](https://engineering.moab.com/posts/subminute-ci/)（[HN](https://news.ycombinator.com/item?id=50732761)，123 分，46 评）：把持续集成做到一分钟以内的工程笔记。
- [Laravel Go](https://github.com/laravel/go)（[HN](https://news.ycombinator.com/item?id=50733083)，118 分，105 评）：Laravel 官方 GitHub 仓库 laravel/go 进入首页。
- [Truss: A programming language optimized for agent-written software](https://github.com/finiteloop/truss)（[HN](https://news.ycombinator.com/item?id=50733838)，89 分，63 评）：面向「由智能体编写软件」的编程语言仓库。
- [The Michigan Left is a clever highway fix for cutting left-turn crashes](https://www.jalopnik.com/2329199/highway-michigan-left-turn-crashes-median-u-turn/)（[HN](https://news.ycombinator.com/item?id=50719276)，74 分，111 评）：密歇根式掉头左转与交通事故。
- [NPM crossed 1T monthly downloads in September](https://jonchurch.com/npm-global-trend/)（[HN](https://news.ycombinator.com/item?id=50733695)，52 分，28 评）：作者称 npm 在 9 月越过每月 1 万亿次下载，数字以原文统计为准。
- [Kagi Us-East4 Outage](https://status.kagi.com/cmx6g51q90c2t1bp7gdhw9x95)（[HN](https://news.ycombinator.com/item?id=50733106)，72 分，20 评）：Kagi 状态页上的区域故障。
- [Show HN: Pryzmera – Fast PDF viewer, over 1200x faster rendering than Acrobat](https://pryzmera.com/)（[HN](https://news.ycombinator.com/item?id=50730306)，91 分，36 评）：作者自称的渲染速度比较，未作独立基准测试。
- [The Rights Monster Legal, Ethical, and Scientific Problems with AI Personhood](https://therightsmonster.org/)（[HN](https://news.ycombinator.com/item?id=50736019)，26 分，25 评）
- [The Uberization of Software](https://lsrx.net/blog/the-uberization-of-software)（[HN](https://news.ycombinator.com/item?id=50735630)，25 分，9 评）
- [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://guitarist.tools)（[HN](https://news.ycombinator.com/item?id=50735795)，46 分，16 评）
- [Getting to Go: The Journey of Go's Garbage Collector (2018)](https://go.dev/blog/ismmkeynote)（[HN](https://news.ycombinator.com/item?id=50701715)，40 分，4 评）
- [Canard Digérateur de Vaucanson (Vaucanson's Digesting Duck)](https://www.atlasobscura.com/places/canard-digerateur-de-vaucanson-vaucansons-digesting-duck)（[HN](https://news.ycombinator.com/item?id=50703811)，7 分，1 评）
- [Autostep (YC P26) Is Hiring – AI/Software Engineering Contractor](https://jobs.dover.com/autostep/6464a6d6-7483-4496-83c3-4e373e7b9244)（谁在招人类帖）

## 5. X 热门与科技圈

采集约在 07:36–07:37 Asia/Shanghai（UTC+8）。全球趋势接口 [woeid=1](https://x.com/explore)；美国趋势 [woeid=23424977](https://x.com/explore)。X 的「新闻摘要」是平台对帖文的归纳，可能有误，只作线索，事实以原报道或官方文本为准。

全球热榜几乎被足球与 Spotify 占据：Spotify 以约 225 万帖高居全球和美国榜首，其余多为切尔西、纽卡斯尔、拉明·亚马尔等比赛相关词。美国榜则另有一组与枪支和最高法院相关的词——[AR-15](https://x.com/search?q=AR-15)（约 7.0 万）、[Supreme Court](https://x.com/search?q=Supreme%20Court)、[Constitution](https://x.com/search?q=Constitution)、[SCOTUS](https://x.com/search?q=SCOTUS)、[2nd Amendment](https://x.com/search?q=2nd%20Amendment)、[Sotomayor](https://x.com/search?q=Sotomayor)、[SHALL NOT BE INFRINGED](https://x.com/search?q=SHALL%20NOT%20BE%20INFRINGED)——与上面 BBC 报道的口头辩论一致。Chi McBride、Boston Public 等也在美国榜上，未在本期核到权威讣告或官方说明，不当成既定事实。

科技圈今天几乎被同一条线牵动。X 新闻摘要 [NSA Urges Immediate Shift to Post-Quantum Cryptography After AI Discoveries](https://x.com/i/trending/2127763890771755264)（更新 2026-12-02T21:29:40Z，合 2026-12-03 05:29:40 Asia/Shanghai）归纳的是上面那份 12 月 2 日顾问。讨论里既有人把它读成「立即行动」，也有人提醒：清点依赖、转向 CNSA 2.0 是正文里更硬的部分，至于「哪一种现用曲线已经被攻破」，仍要回到 Filippo 那类专业评述，而不能把社交平台上的简化说法当成 NSA 原文。Anthropic 格密码论文昨日已写过，今日摘要仍在引用，不重复展开。

另一则摘要 [Terence Tao Warns Congress on AI Outpacing Math Understanding](https://x.com/i/trending/2128155080939475224)（更新 2026-12-02T21:49:54Z，合 05:49:54 Asia/Shanghai）称陶哲轩 12 月 1 日在众议院听证会上谈到，前沿模型能在数小时内解开长期未决的数学问题，并呼吁增加可解释性与安全研究。这是平台对帖文的归纳，本期未打开听证会记录，不引用其未核原文的句子。

与 Nvidia、空间数据中心相关的讨论和黄仁勋国会作证叠在同一周，后者昨日已报，今日微博仍有「被质询超 10 小时」的续议。Amazon Ergo、巴菲特去世等昨日热度已高的话题，不再当作新事件展开。

## 6. 微博热搜

接口 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch) 于 2026-12-03 07:35:04 Asia/Shanghai（UTC+8）返回成功。置顶政务来自 hotgov；实时榜 50 条。下列热度数字为接口 `num` 字段，不是独立统计。链接指向 s.weibo.com 搜索页。

**置顶 / 政务：** [#中朝交往史上具有特殊意义的年份#](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E6%9C%9D%E4%BA%A4%E5%BE%80%E5%8F%B2%E4%B8%8A%E5%85%B7%E6%9C%89%E7%89%B9%E6%AE%8A%E6%84%8F%E4%B9%89%E7%9A%84%E5%B9%B4%E4%BB%BD%23)（政务，标记为「热」）。与金正恩国事访问同一事件，官方把今年写成交往史上「具有特殊意义」的年份。访问本身昨日已报，这里只记下官方话术的热搜置顶，不重复展开行程。

**科技 / 政策 / 重大社会：**

- [华为6万员工工资升一等](https://s.weibo.com/weibo?q=%E5%8D%8E%E4%B8%BA6%E4%B8%87%E5%91%98%E5%B7%A5%E5%B7%A5%E8%B5%84%E5%8D%87%E4%B8%80%E7%AD%89)（热，realpos 2，num 613533）：多家报道称，华为 12 月 2 日举行「鸿蒙生态集体大功连」表彰，61987 名员工获集体大功、工资升一等，9356 名研发 OD 人员发放两个月工资作为特别服务激励，奖励自当天起生效；余承东在会上公布，截至 12 月 2 日，搭载 HarmonyOS 5/6/7 的终端设备数量已突破 1.03 亿台。上述人数、薪酬和设备数字均为公司或转述报道口径，不是全员普调。
- [任正非 特朗普](https://s.weibo.com/weibo?q=%E4%BB%BB%E6%AD%A3%E9%9D%9E%20%E7%89%B9%E6%9C%97%E6%99%AE)（热，realpos 5，num 447770）：讨论指向任正非 10 月接受《纽约时报》采访、11 月下旬见报的内容。他请记者向特朗普转达感谢，并提到华为总部那条被称为「特朗普走廊／川普走廊」的通道，称制裁倒逼公司更加自力更生。这是对已刊采访的再讨论，不是今天新发布的访谈。
- [#两办发文将探索延长义务教育年限#](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E5%8A%9E%E5%8F%91%E6%96%87%E5%B0%86%E6%8E%A2%E7%B4%A2%E5%BB%B6%E9%95%BF%E4%B9%89%E5%8A%A1%E6%95%99%E8%82%B2%E5%B9%B4%E9%99%90%23)（新，realpos 10，num 166072）：据新华社报道，中共中央办公厅、国务院办公厅近日印发《关于深入推进基础教育高质量发展的意见》。在「推进基础教育均衡发展」一节中，写有「探索延长义务教育年限」；同件还提到全面实行中小学生每天一节体育课、综合体育活动时间不低于 2 小时，以及逐步推广可调节课桌椅等。关键词是「探索」，不是已经公布新的法定年限。
- [#沈晓明被查#](https://s.weibo.com/weibo?q=%23%E6%B2%88%E6%99%93%E6%98%8E%E8%A2%AB%E6%9F%A5%23)（realpos 18，num 110290）：新华社 12 月 2 日电，十四届全国人大社会建设委员会副主任委员沈晓明涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查。他此前曾任海南省委书记、湖南省委书记，今年 11 月转任全国人大职务。
- [曝腾讯阿里字节转国产芯片](https://s.weibo.com/weibo?q=%E6%9B%9D%E8%85%BE%E8%AE%AF%E9%98%BF%E9%87%8C%E5%AD%97%E8%8A%82%E8%BD%AC%E5%9B%BD%E4%BA%A7%E8%8A%AF%E7%89%87)（realpos 33，num 100882）：热搜标题以「曝」字开头，本期未核到三家公司的官方确认，只作为在流传的话题记下，不当成已经发生的采购决定。
- [黄仁勋被质询超10小时](https://s.weibo.com/weibo?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E8%A2%AB%E8%B4%A8%E8%AF%A2%E8%B6%8510%E5%B0%8F%E6%97%B6)（realpos 42，num 100632）：昨日已报黄仁勋到美国国会说明。今日热搜强调质询时长，作为续报记下，不重复证词内容。
- [#男子日本推人事件更多细节披露#](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E6%97%A5%E6%9C%AC%E6%8E%A8%E4%BA%BA%E4%BA%8B%E4%BB%B6%E6%9B%B4%E5%A4%9A%E7%BB%86%E8%8A%82%E6%8A%AB%E9%9C%B2%23)（realpos 19，num 110162）：昨日已写「日本推人事件致 3.8 万人受影响」。今日热搜称有更多细节，本期未逐条打开新的权威稿，不编造细节。
- [#巴菲特去世给我们留下了什么#](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E8%8F%B2%E7%89%B9%E5%8E%BB%E4%B8%96%E7%BB%99%E6%88%91%E4%BB%AC%E7%95%99%E4%B8%8B%E4%BA%86%E4%BB%80%E4%B9%88%23)、[巴菲特 A股](https://s.weibo.com/weibo?q=%E5%B7%B4%E8%8F%B2%E7%89%B9%20A%E8%82%A1)、[#段永平拍下巴菲特午餐时带上了黄峥#](https://s.weibo.com/weibo?q=%23%E6%AE%B5%E6%B0%B8%E5%B9%B3%E6%8B%8D%E4%B8%8B%E5%B7%B4%E8%8F%B2%E7%89%B9%E5%8D%88%E9%A4%90%E6%97%B6%E5%B8%A6%E4%B8%8A%E4%BA%86%E9%BB%84%E5%B3%A5%23)：均是巴菲特去世后的余波，昨日已报讣告，这里只作索引。
- [深圳卫健委把性教育说明白了](https://s.weibo.com/weibo?q=%E6%B7%B1%E5%9C%B3%E5%8D%AB%E5%81%A5%E5%A7%94%E6%8A%8A%E6%80%A7%E6%95%99%E8%82%B2%E8%AF%B4%E6%98%8E%E7%99%BD%E4%BA%86)（新，realpos 47，num 100585）：社会教育类话题，本期未展开原文。
- [#谢娜全平台删除争议AI图#](https://s.weibo.com/weibo?q=%23%E8%B0%A2%E5%A8%9C%E5%85%A8%E5%B9%B3%E5%8F%B0%E5%88%A0%E9%99%A4%E4%BA%89%E8%AE%AEAI%E5%9B%BE%23)、[#谢娜另一组图已标明AI生成#](https://s.weibo.com/weibo?q=%23%E8%B0%A2%E5%A8%9C%E5%8F%A6%E4%B8%80%E7%BB%84%E5%9B%BE%E5%B7%B2%E6%A0%87%E6%98%8EAI%E7%94%9F%E6%88%90%23)：娱乐圈里的生成式图像争议，放在速览，不把未核的原图纠纷写成事实认定。

**娱乐与体育速览：** 张雪峰公司现状曝光；巩俐张艺谋被指忘了初心；吃席遇到的帅哥不是正缘；无痕；谁选郭士强当男篮主帅；王一博新歌被指尺度大；孙颖莎发球挑战失败；杨超越直播唱歌掉在线人数；郑渊洁为许飞发声；郭晶晶名牌冠夫姓；李靓蕾每月 21 万花哪了；伊能静带恩利体验沈阳洗浴；王曼昱发球回抛被罚；杉杉来了重看像恐怖片；苏醒自曝给许飞厉娜发微信；赵本山潘长江视频通话；吴世勋在香港一直笑的原因；网友担心杨毅被封杀；杨毅说咱们确实就这水平；阿森纳 2 比 2 曼城；王仕鹏谈中国男篮处于低谷期；北电老师对杨幂的评价；后会友期回门宴变动；刘涛杨紫私下聊养生等。

## 7. 油管科技访谈

对照 [docs/youtube-sources.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/youtube-sources.md) 的名单，于 07:38 抓取各频道 `/videos` 页，并在 07:38–07:39 打开候选节目页读取发布时间、时长和官方简介。筛选近约 7–10 天、时长约 15 分钟以上的访谈或对谈；已写过的视频不重复。Lex Fridman、a16z、Latent Space、Lenny's Podcast、No Priors 今日列表顶端仍是近日已报节目，更早的新条目已超出时间窗。All-In 列表最新一条是 11 月 26 日的扑克赛事特辑，不是科技对谈，故不展开。Acquired 最新长节目仍是 10 月的《宋飞正传》期，过旧。今天合格的新访谈不多，只写两条，另有一条与上面 HN 随笔同题，只作一行续报。

**[He Helped Build Grok. Now He’s Betting Against the Labs.](https://www.youtube.com/watch?v=78uR65ljtUU)**（Y Combinator / Lightcone；48 分 37 秒；发布 2026-12-02 09:45:54−08:00，合 2026-12-03 01:45:54 Asia/Shanghai）嘉宾 Igor Babuschkin 曾参与创办 xAI、参与 Grok，现在做 River AI。官方简介称，River 已融资超过 10 亿美元，近期年经常性收入超过 1 亿美元——这是节目出品方的说法，不是本期独立核对的财务数据。节目里 Jared 用一次提示和 46 美元 River 额度，让 Claude 微调开源模型去「发明」YC 公司，再让 Igor 分辨哪一份是真项目；简介写到，在这次测试里，微调后的模型写出的假项目比 Claude 稍更像真，运行成本大约是千分之一。Babuschkin 还谈到，创业公司为什么要训练自己的模型，以及智能体如何让很小的团队去与大公司竞争。

**[How Ramp builds with AI](https://www.youtube.com/watch?v=wFj0jbgSJmU)**（The Pragmatic Engineer；1 小时 35 分 16 秒；发布 2026-12-02 08:54:43−08:00，合 2026-12-03 00:54:43 Asia/Shanghai）嘉宾是 Ramp CTO Rahul Sengottuvelu 与应用人工智能负责人 Veeral Patel。官方简介介绍：公司为什么自建编程代理、托管式代理平台和模型路由器，并开始把其中一些工具对外出售；Inspect 用于新员工熟悉代码库和按需云开发环境，Laminar 支撑许多内部代理，Ramp Router 最初是为了在模型供应商出故障时维持功能。简介还写到，Inspect 开出的拉取请求可以由评审代理与写代码的代理互相辩论，部分前端修复会附带人工智能旁白的前后对比视频。11 月已写过 Ramp 另一期「100 倍员工」访谈，这是新一集，谈的是工程系统而不是同一场活动复述。

**续报：** Dwarkesh Patel 把上面那篇 [Mr. Amodei, tear down this wall](https://www.youtube.com/watch?v=f-D4266zN_U)（24 分 41 秒；发布 2026-12-03 03:25:15 Asia/Shanghai）读成了视频版，章节与随笔一致，不另写一遍。

## 8. 本月阅读与今日书摘

今天是星期四。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。具体安排见仓库 [docs/reading-plan-2026-11.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md) 与站点 [本月阅读](/reading/)。

## 9. 今日总结

星期四早晨仍是开盘前的窗口：黄金较昨早回升一截，中间价和 A 股用的是星期三已经公布的官方数字，沪深都小幅收红。天气是晴天，早晨 3.5℃，体感仍在 0℃ 以下；预报里周五夜间开始有小雨，周日夜间可能转小雪。国际新闻一边是基辅市中心和德国使馆遇袭、鲁比奥在布鲁塞尔谈战争外溢，一边是美国最高法院就突击步枪禁令开庭——后者直接抬升了 X 上的宪法与枪支话题。中朝国事访问进入官方总结和微博置顶；国内则是两办文件里「探索延长义务教育年限」的提法，以及沈晓明被查的通报。技术圈几乎被同一句话抓住：NSA 要国家安全系统立刻加快转向后量子密码。更值得记住的不是社交平台上「某某算法已经被攻破」的简化版，而是新闻稿里那句更干的要求——先把密码依赖清点清楚，再按 CNSA 2.0 往 ML-KEM、ML-DSA 迁。油管上，Igor Babuschkin 把「不要只租实验室的模型」说成创业公司的下一步；Ramp 那期则提醒，真正难的也许不是再接一个模型，而是让代理写完的改动还能被另一套代理认真驳回去。阅读上，12 月的《人件》分期文稿还没写进计划，不硬塞章节。

