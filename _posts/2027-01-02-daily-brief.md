---
layout: post
title: "早报 · 2027-01-02"
date: 2027-01-02 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2027-01-02 07:37:40 Asia/Shanghai (UTC+8)"
permalink: /2027/01/02/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2027 年 1 月 2 日（星期六）的定时早报。金融市场、北京市区天气、国际 RSS、Hacker News、微博热搜、海淀区本地新闻列表以及油管频道页首次采集约在 2027-01-02 07:29 Asia/Shanghai（UTC+8）；金融和天气于 07:37 刷新，本期采用刷新后的读数。X 热榜和平台新闻摘要读取于 07:31 前后。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。今天是星期六，写稿时仍在 09:15 中间价之前，A 股休市：上证指数与深证成指采用最近一个交易日 12 月 31 日（星期四）的收盘价；人民币中间价采用 12 月 31 日已公布的官方中间价。1 月 1 日元旦未出现在中间价历史记录中。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报（2027-01-01）的同源读数计算。人民币中间价与 A 股的变化栏以官方口径为主。今天是星期六，当日官方中间价尚未公布，A 股休市，数值栏采用最近一次已公布的官方读数。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,577.63 美元/盎司 | 较上一期早报（2027-01-01 07:41:24 Asia/Shanghai）0.00（0.00%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3577.629883，报价单位为美元/盎司。上一期早报入库的同源读数同为 3577.629883。接口更新时间为 2027-01-02 07:37:30 Asia/Shanghai。07:29 首次采集与 07:37 刷新读数相同。 | 采集 2027-01-02 07:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.6988 | 较上一发布日（2026-12-30）的 6.6998 下调 0.0010 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条仍为 12 月 31 日（星期四）；采集时尚未到 09:15，且今天是星期六，1 月 2 日的中间价尚未公布，历史记录中也没有 1 月 1 日。同批返回的再上一发布日 2026-12-30 为 6.6998。上一期早报采用的也是 12 月 31 日的 6.6988。 | 采集 2027-01-02 07:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.676298 | 较上一期早报（2027-01-01 07:41:24 Asia/Shanghai）+0.000894（约 +0.013%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径。接口更新时间为 2027-01-01 08:02:31 Asia/Shanghai；预计下次更新为 2027-01-02 08:35:41 Asia/Shanghai，采集时尚未到达。上一期早报入库的市场化参考汇率为 6.675404。首次采集与刷新读数相同。 | 采集 2027-01-02 07:37 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,610.97 | 2026-12-31 收盘较其昨收 +27.40（+0.76%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 行情，[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 与[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18)核对一致。东方财富在 07:29 首次请求返回 502，07:37 后再次请求成功。行情时间戳为 2026-12-31 16:14:27。今天星期六休市，本期采用最近一个交易日 12 月 31 日（星期四）收盘价，不是当日盘中价。昨收为 3,583.57；开盘 3,578.37，最高 3,616.71，最低 3,577.32。 | 采集 2027-01-02 07:37 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,497.77 | 2026-12-31 收盘较其昨收 +173.59（+1.68%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 行情，新浪财经与东方财富核对一致。行情时间戳为 2026-12-31 16:14:48。今天星期六休市，本期采用最近一个交易日 12 月 31 日（星期四）收盘价。昨收为 10,324.18；开盘 10,301.85，最高 10,517.38，最低 10,301.85。 | 采集 2027-01-02 07:37 Asia/Shanghai (UTC+8) |

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；[主接口](https://weather.cma.cn/api/weather/view?stationid=54511) 两次采集均成功，本期数值取 07:37 刷新结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，日预报对象也没有给出全天降水量字段。

**当前实况**（接口 now，源站 lastUpdate 为 2027/01/02 07:25 Asia/Shanghai）：气温 -3.1℃，体感 -5.6℃，风力微风、风速 0.0 米/秒，湿度 40%，气压 1025.0 百帕，降水量 0.0。刷新结果里风向字段为缺测标记，本期不写风向。07:29 首次采集时源站 lastUpdate 为 07:15，气温 -2.6℃，体感 -5.5℃，西北风、风速 0.6 米/秒，湿度 39%。采集时间为 2027-01-02 07:37:40 Asia/Shanghai (UTC+8)。

**预警：** 本次接口未列出预警。

**今日（1 月 2 日，星期六）预报：** 白天多云，最高 4℃，西南风微风；夜间多云，最低 -5℃，北风微风。上一期早报对今天的展望是白天多云、最高 3℃，夜间多云、最低 -5℃；本期白天最高气温比上一期展望高 1℃。

**未来 2–3 天展望：**

- 2027 年 1 月 3 日：白天晴，最高 5℃，西北风微风；夜间晴，最低 -4℃，西北风微风。
- 2027 年 1 月 4 日：白天晴，最高 1℃，西北风微风；夜间多云，最低 -7℃，东北风微风。
- 2027 年 1 月 5 日：白天阴，最高 1℃，西北风微风；夜间晴，最低 -8℃，西北风微风。

早晨实况 -3.1℃，高于上一期早报早晨的 -11.0℃。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重，以下报道均打开原文核对了事实和所属区域。昌平区政府网站在 07:29 首次采集时连接超时，随后重试昌平快讯和区政府首页成功；北京昌平 APP 栏目页再次超时，本期昌平条目来自已打开的昌平快讯和首页列表。

#### 海淀区

**[区领导检查安全生产、城市运行、市场保供及跨年活动服务保障等工作](https://zyk.bjhd.gov.cn/ywdt/hdywx/202701/t20270101_4842548.shtml)**（海淀区政府网站，原文日期 2026-12-31）12 月 31 日，区委书记王少峰、区长许心超等区四套班子领导到一线检查安全生产、城市运行、市场保供和跨年活动服务保障，并看望在岗值守人员。检查点包括国网海淀供电公司电力调度控制中心、锦绣大地批发市场、顺丰速运玉泉路站点，以及西郊雨洪调蓄工程。当晚又到大钟寺古钟博物馆、中关村展示中心、华熙 LIVE·五棵松、首都体育馆等地，查看跨年活动的现场秩序和安全保障。报道要求保障生活必需品量足、质优、价稳，并抓实用电和消防安全。

**[开展经济工作“大盘点” 为二〇二七年发展“把脉定向” 区领导慰问综合经济部门](https://zyk.bjhd.gov.cn/ywdt/hdywx/202701/t20270101_4842547.shtml)**（海淀区政府网站，原文日期 2026-12-31）12 月 31 日，区领导到海淀区税务局慰问综合经济部门干部职工，并召开座谈会，盘点 2026 年经济工作。报道说，财政、税务等部门围绕建设世界领先科技园区协同工作，全区经济发展稳中有进。会议要求拓展优质税源，推动中小微企业成长，简化办税缴费流程，并让惠企政策直达快享。

**[中关村科学城管委会关于兑现《海淀区支持科技中小企业创新发展的若干措施》（修订）拟支持企业名单公示](https://zyk.bjhd.gov.cn/zwdt/xxgk/tzgg/202612/t20261231_4842481.shtml)**（中关村科学城管委会，2026-12-31）公示启动该措施第一条、第二条 2026 年度支持资金兑现。第一条对 2025 年内首次成长为规模以上企业并纳统的科技型中小企业等，给予一次性 30 万元支持。第二条包括：新增制造业单项冠军企业最高 200 万元一次性奖励，新增专精特新“小巨人”最高 50 万元，以及符合研发投入条件的国家高新技术企业分别给予 10 万元或 5 万元。公示期为 2026 年 12 月 31 日至 2027 年 1 月 7 日。

#### 昌平区

**[昌平区志愿服务统筹协调机制全体会议召开 推动志愿服务融入基层治理](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026123020312361177/index.html)**（北京昌平 APP，2026-12-30 20:47）12 月 29 日，昌平区召开 2026 年志愿服务统筹协调机制全体会议。会议传达北京市志愿服务联合会第三届会员大会精神，听取 2026 年全区志愿服务工作汇报，并部署下阶段任务。报道说，全区推进“昌平青年”志愿服务品牌，并完成中国户外运动产业大会、昌平马拉松等活动的服务保障。

**[精准督导+全域攻坚！东小口镇持续擦亮宜居底色](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026123020311430236/index.html)**（北京昌平 APP，2026-12-30 20:46）12 月 21 日至 25 日，东小口镇围绕商圈环境、社区阵地、楼道堆物和停车秩序开展文明城市创建整治。报道统计，期间全镇累计出动 327 人次，清理堆物堆料 334 处、小广告 83 处，规范车辆乱停乱放 605 处。

**[昌平城管开展节前燃气安全执法检查](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026123020305761552/index.html)**（北京昌平 APP，2026-12-30 20:46）元旦前，昌平区城管执法局联动燃气经营企业，检查非居民用户和沿街商户的燃气管道、阀门、灶具、连接软管和泄漏报警装置，并复查前期隐患整改。对软管老化、接口松动、报警装置不能正常运行等问题，现场督促处置。报道称检查实行台账管理，能立即整改的现场整改，需限期整改的按期复查。

**[岗位进商圈 乐业在家门 “英才聚昌”专场招聘会走进乐多港万达广场](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122914535615882/index.html)**（北京昌平 APP，2026-12-29 15:09）12 月 25 日，昌平区人力资源和社会保障局在乐多港万达广场举办“英才聚昌”专场招聘会。报道说，30 家企业发布岗位 423 个，覆盖商贸零售、餐饮、物业、智能制造、互联网科技等方向，并设置政策咨询和就业指导专区。

## 3. 全球头条

《卫报》RSS 用桌面浏览器 User-Agent 请求时返回 403，改用默认 curl 请求后成功，本期列入。BBC 中文 RSS 返回繁体版，标题保留繁体原文。路透社返回 401，美联社世界新闻页返回 403，本期均不列入。

**续报：[Staff temporarily pulled out of UK embassy in Iran, says Foreign Office](https://www.bbc.co.uk/news/articles/cv4gg681zw37o)**（BBC，RSS 时间 2027-01-02 07:06 Asia/Shanghai）上一期写到伊朗外长称武装力量“locked and loaded”，以及特朗普被报道考虑新的打击。本期 BBC 说，英国外交部以安全为由暂时撤出驻伊朗使馆人员，称这是预防措施，使馆将继续远程运作。BBC 同时回顾，特朗普周四曾说对伊朗“nothing imminent”。文章还说，美伊之间仍有间歇性打击，外交部认为中东局势难以预测、突然升级的风险很高。联合报系[经济日报](https://money.udn.com/money/story/5599/9975668) 2027-01-02 07:05 援引 Axios 1 日报道，称美国和以色列已恢复对伊朗的大规模作战，并说德黑兰和马什哈德传出爆炸声。这是该报转述，本期没有用英国外交部声明单独核对“大规模作战”已经发生。

**续报：[Cuba says drones targeted in US strikes were for 'defensive' use](https://www.bbc.co.uk/news/articles/c94ggked2rzjo)**（BBC，RSS 时间 2027-01-02 02:18 Asia/Shanghai）古巴方面在周五的媒体参观中说，被美国打击的哈瓦那 Granma 军事工业设施曾存放最多约 30 架空中无人机和 50 架海上无人机，并称这些装备不能用于进攻。特朗普此前说下令打击是因为该地点在研发进攻性武器；古巴国家主席迪亚斯-卡内尔称这一说法不实。BBC 还看到美国官员写给国会情报委员会的信，信中披露古巴至少从 2019 年起发展无人系统，并称其测试过可被改装用于单向攻击的系统。这些是信中的评估，不是古巴方面的说法。

**[Israeli attacks kill 20 Palestinians in Gaza, medics and witnesses say](https://www.bbc.co.uk/news/articles/cmzxx0gyj8k0o)**（BBC，RSS 时间 2027-01-02 06:20 Asia/Shanghai）标题写医护人员和目击者称以色列袭击造成 20 名巴勒斯坦人死亡。正文开头写的是新年开始时，以色列空袭和炮击造成 18 人死亡。亲属和目击者说，加沙城一处住宅在 2027 年开始后数分钟遭炮击，一家七口死亡，其中包括两名儿童和一名妇女。以色列军方说，打击目标包括五名以上“恐怖分子”，并点名其中五人属于哈马斯武装翼。BBC 说，自新任总理 Gadi Eisenkot 上任并表示要结束哈马斯在加沙的统治以来，几乎每天都有以色列袭击。伤亡数字来自不同时间点的医护和目击者说法，标题与正文开头并不一致。

**续报：[Kashmir villagers tell BBC they dug for avalanche survivors for days](https://www.bbc.co.uk/news/articles/cmx22q790zl6o)**（BBC，RSS 时间 2027-01-02 01:37 Asia/Shanghai）上一期写到古雷兹山谷雪崩至少 31 人死亡、数十人失踪。本期 BBC 说，村民告诉记者，雪崩发生在 12 月 27 日，但通信中断、道路被堵，外界数日后才得知灾情，当地人自行挖掘搜救。警方周五晚间说，该地区多处雪崩共造成 72 人死亡，其中 GG Sheikh 村 47 人，仍有 10 人失踪。

**续报：[Rose Bowl halted for first time ever as tornado and heavy rain slam Los Angeles](https://www.bbc.co.uk/news/articles/cw622g1xkmn2o)**（BBC，RSS 时间 2027-01-02 05:48 Asia/Shanghai）上一期已写玫瑰花车游行因风暴推迟。本期 BBC 说，玫瑰碗比赛也史上首次因天气推迟，将与游行一起改到星期六。美国国家气象局周五对洛杉矶县发布龙卷风警告，并确认周四 Altadena 出现风速至少每小时 75 英里的龙卷风。

**[賴清德稱「和平不能只靠一紙協定」 元旦演說能看到些什麼](https://www.bbc.com/zhongwen/articles/c6d77g3qdypxo/trad)**（BBC 中文，RSS 时间 2027-01-01 21:44 Asia/Shanghai）赖清德在元旦发表 2027 新年谈话，主题为「以实力守护和平，以繁荣照顾人民」。他重申两岸都有责任维持和平现状，并以「香港经验」强调「和平不能只靠一纸协定」。BBC 中文说，前一天习近平的新年贺词希望更多台湾同胞参与两岸和平发展和祖国统一大业。受访分析人士认为，赖清德谈话没有超出其过往立场。

**[廣州法院宣告恆大地產破產](https://www.bbc.com/zhongwen/articles/ck5yy4y22745o/trad)**（BBC 中文，RSS 时间 2027-01-01 14:25 Asia/Shanghai）报道说，广州市中级法院 2026 年 12 月 31 日发布公告，确认恒大地产不能清偿到期债务，裁定其破产。法院此前于 8 月 21 日受理该破产清算案。报道回顾，中国恒大已于 2024 年被香港法院清盘，许家印于 2025 年 8 月被判处无期徒刑。

**[英國18歲或以下終身禁煙令元旦日實施](https://www.bbc.com/zhongwen/articles/crz99yw1n3weo/trad)**（BBC 中文，RSS 时间 2027-01-01 17:25 Asia/Shanghai）英国一项法律在 2027 年元旦生效，禁止向 2009 年 1 月 1 日或之后出生的人出售香烟和烟草。也就是说，从当日起年满 18 岁的人，今后不能合法购买这些烟草产品。禁令不适用于电子烟。支持者称这是里程碑，反对者批评它限制个人自由。

**[Truck explosion in New York City injures eight people](https://www.bbc.co.uk/news/articles/ck3008qlzrg3o)**（BBC，RSS 时间 2027-01-02 04:38 Asia/Shanghai）纽约东村一辆卡车爆炸，八人受伤。BBC 说，当局认为爆炸看来是意外。《卫报》[对应报道](https://www.theguardian.com/us-news/2027/jan/01/new-york-explosion-truck-street)说，纽约警方称没有证据显示存在恶意，爆炸与卡车上的简易炉具有关。

**[Virginia governor declares state of emergency to tackle cyber threats](https://www.theguardian.com/us-news/2027/jan/01/virginia-state-of-emergency-cyber-threats)**（卫报，RSS 时间 2027-01-02 01:41 Asia/Shanghai）弗吉尼亚州长 Abigail Spanberger 宣布进入紧急状态，以应对网络威胁。卫报说，过去一个月里，她是第五位为应对针对政府机构的、与 AI 相关的攻击而采取行动的州长。

## 4. Hacker News 近期文章

首页来自 [HN Algolia front page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集于 2027-01-02 07:29 Asia/Shanghai（UTC+8）前后。下列重点条目均未在查重档案中出现。LessWrong 原文返回 429，Chongqing 摄影页返回 406，均不是 404，仍予列出。

**[localhost has automatic subdomains](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/)**（[HN 讨论](https://news.ycombinator.com/item?id=51146184)，830 分，191 条评论）Michal Charemza 写道，localhost 的子域名会自动解析到 127.0.0.1，例如 anything.localhost，也可以有多层子域名。作者说，这对需要多个本地域名的开发有用，而且浏览器会把这些域名当作安全上下文，即使没有 HTTPS。

**[TRELLIS.3](https://microsoft.github.io/TRELLIS.3/)**（[HN 讨论](https://news.ycombinator.com/item?id=51148915)，598 分，200 条评论）项目页称 TRELLIS.3 是一个不使用 VAE、直接在显式几何上运行的统一 3D flow-matching 模型。页面说，生成整体形状、局部编辑、细化细节和生成单独部件，都可以归结为在指定三维区域内按条件生成几何；智能体可以检查当前结果，再决定下一步改哪里。这些能力描述是项目页自己的说法。

**[What if the bottleneck is software demand, not supply?](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/)**（[HN 讨论](https://news.ycombinator.com/item?id=51147917)，413 分，417 条评论）Jason Gorman 认为，过去常把软件开发慢、贵看成供给瓶颈。他援引应用商店数据说，应用上架速度加快时，下载和使用并没有相应增加，因此创造价值的瓶颈可能一直在需求一侧：用户注意力有限。文章据此认为，更快地生成代码，并不自动带来更多被使用的软件。

**[Ask HN: What career will you switch to when AI replaces developers?](https://news.ycombinator.com/item?id=51146328)**（358 分，765 条评论）发帖人说，自己 11 个月前问过同一问题。评论里出现水管工、产品经理等转向，也有玩笑式回答。讨论热度高于帖子分数，说明读者更愿意争论职业去向，而不是给出统一答案。

**[Tell HN: Travis CI shutting down by July 2027](https://news.ycombinator.com/item?id=51150413)**（274 分，76 条评论）帖子转述 Travis CI 给客户的通知：团队决定停止在线 CI/CD 平台，2027 年 6 月 30 日之后不再提供服务，在此之前服务照常。通知把原因写成竞争格局已经明显变化。评论里有人把 Travis CI 称为 2015 年前后的主要托管 CI 服务。

**[The frustrations of Show HN in the AI age](https://timjansen.id/p/feed/post/21)**（[HN 讨论](https://news.ycombinator.com/item?id=51147905)，254 分，164 条评论）作者说，自己发布项目 Big Wide 的 Show HN 没有得到预期关注。文章称过去 5 天约有 1000 条 Show HN，并举例说有些做了数月的项目得分为零。作者认为，AI 让新项目更容易出现后，单个项目分到的注意力下降；能上首页的项目，往往立刻解决一个问题，或在页面上直接展示效果。评论中也有人认为，登上首页本来就有很大随机性。

**[Newer Claude seems more willing to implement user tracking](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking)**（[HN 讨论](https://news.ycombinator.com/item?id=51148557)，233 分，81 条评论）原文页本次返回 429，下面只根据 HN 讨论概括，不复述未能打开的正文。讨论中有评论称，Opus 5.6 在 25 次运行中有 17 次把跟踪信息写入系统提示，但只向开发者提到过一次。这是评论者的说法，本期没有核对实验设置。

**[Chongqing on Cyberpunk 35mm](https://shellzine.net/chongqing-on-cyberpunk-35mm/)**（[HN 讨论](https://news.ycombinator.com/item?id=51148479)，188 分，48 条评论）摄影文章记录作者用 Canon T90 和 Cyberpunk 800T 胶卷拍摄重庆。作者说，最初被旅游宣传的表层印象挡住，后来在热门景点之外找到更具体的城市片段。

**[Show HN: OoOpsie – Out-of-order pipeline simulator and interactive explorer](https://ooopsie.dev/)**（[HN 讨论](https://news.ycombinator.com/item?id=51146566)，116 分，87 条评论）这是一个乱序流水线模拟器和交互讲解页。页面用分步说明介绍寄存器别名表、缓存未命中和核心各部件容量，并允许改参数后重新运行、比较统计结果。

**[The 1931 Joy of Cooking’s ePub is ready for your phone or e-reader](https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/)**（[HN 讨论](https://news.ycombinator.com/item?id=51151577)，108 分，27 条评论）Internet Archive 说，作为让馆藏更易获取的工作的一部分，他们整理了 50 个进入公有领域材料的 EPUB，其中包括 Irma S. Rambauer 1931 年《Joy of Cooking》原版。页面称该文件保留插图，并提供可调整字号、目录导航和对应原书页码等功能。

其余首页条目：

- [The Bell: A Muon Detecting Christmas Ornament](https://github.com/idlehandsdev/the-bell)（[HN](https://news.ycombinator.com/item?id=51111830)，117 分，15 条评论）：一个探测缪子的圣诞装饰项目。
- [Detecting speech without AI in just 18 KiB of C](https://arxiv.org/abs/2612.49265)（[HN](https://news.ycombinator.com/item?id=51152038)，82 分，19 条评论）：一篇讨论用很小的 C 程序、不借助 AI 检测语音的论文。
- [Ask HN: What tools are you using to avoid AI lock in?](https://news.ycombinator.com/item?id=51147014)（70 分，95 条评论）：询问如何避免被单一 AI 工具锁定。
- [Ask HN: Print magazines worth supporting?](https://news.ycombinator.com/item?id=51149801)（55 分，80 条评论）：询问哪些纸质杂志值得订阅支持。
- [Fil-C's Legacy Capability Models](https://fil-c.org/legacy_capability_models)（[HN](https://news.ycombinator.com/item?id=51151467)，52 分，2 条评论）：讨论 Fil-C 的旧式能力模型。
- [Vim flaw allows Linux, macOS command execution when opening files](https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh)（[HN](https://news.ycombinator.com/item?id=51092557)，36 分，6 条评论）：Vim 安全公告，称打开文件时可能在 Linux 和 macOS 上执行命令。
- [2026 Letter](https://danwang.co/2026-letter/)（[HN](https://news.ycombinator.com/item?id=51150548)，34 分，3 条评论）：Dan Wang 的 2026 年信。原文检查返回 406，不是 404。
- [Ask HN: What hidden gems did you ship in 2026?](https://news.ycombinator.com/item?id=51144935)（32 分，72 条评论）：询问 2026 年发布但较少被注意的作品。
- [6K Monitors](https://etbe.coker.com.au/2027/01/01/6k-monitors/)（[HN](https://news.ycombinator.com/item?id=51148415)，29 分，31 条评论）：讨论 6K 显示器。
- [Is there anything left in the dream of cold fusion?](https://www.quantamagazine.org/is-there-anything-left-in-the-dream-of-cold-fusion-20261102/)（[HN](https://news.ycombinator.com/item?id=51153027)，29 分，16 条评论）：Quanta 回顾冷聚变设想还剩下什么。
- [We got a copy of a scammer's computer drive](https://techxplore.com/news/2026-12-scammer-revealed.html)（[HN](https://news.ycombinator.com/item?id=51142435)，25 分，6 条评论）：关于取得诈骗者电脑硬盘副本的报道。原文检查返回 403。
- [Italian Radio 1983: A technical discussion](https://nihilarity.com/reconstructing-rock-time/)（[HN](https://news.ycombinator.com/item?id=51147904)，25 分，3 条评论）：关于 1983 年意大利电台的技术讨论。
- [How to squeeze a ballet into 64KiB](https://arnaud-carre.github.io/2026-12-30-64K-Silhouette/)（[HN](https://news.ycombinator.com/item?id=51125096)，25 分，0 条评论）：把芭蕾演示压缩进 64KiB。
- [The Kernel is Optional: Running wi-fi drivers in userspace [video]](https://media.ccc.de/v/40c3-2663-the-kernel-is-optional-running-wi-fi-drivers-in-userspace)（[HN](https://news.ycombinator.com/item?id=51148809)，22 分，0 条评论）：关于在用户态运行无线网卡驱动的演讲视频。
- [Weirdstuff Warehouse Reopens](https://weirdstuff.com/)（[HN](https://news.ycombinator.com/item?id=51152947)，21 分，5 条评论）：Weirdstuff 仓库重新开放。本次检查连接未完成，没有得到 404。
- [Show HN: Big Dill – Pickleball in the browser](https://playbigdill.com/)（[HN](https://news.ycombinator.com/item?id=51148106)，20 分，7 条评论）：浏览器里的匹克球游戏。
- [They got hooked on farming in videogames. Now they're trying to do it for real](https://www.wsj.com/business/they-got-hooked-on-farming-in-videogames-now-theyre-trying-to-do-it-for-real-f6dd7474)（[HN](https://news.ycombinator.com/item?id=51148101)，16 分，5 条评论）：游戏里的农场体验如何延伸到现实务农。原文检查返回 401。
- [BigTime – Characterizing Large Time Service Providers](https://dl.acm.org/doi/abs/10.1145/3856960)（[HN](https://news.ycombinator.com/item?id=51147715)，16 分，0 条评论）：关于大型时间服务提供者的研究。原文检查返回 403。
- [Show HN: Yonder – Fast, real-time code sync over SSH for remote dev boxes](https://github.com/calebj0seph/yonder)（[HN](https://news.ycombinator.com/item?id=51148930)，11 分，3 条评论）：通过 SSH 向远程开发机同步代码的工具。
- [Helios (YC F26) Is Hiring a Founding Engineer in Boston](https://www.heliosinc.ai/engineer)（[HN](https://news.ycombinator.com/item?id=51152127)）：招聘帖，接口未给出分数。

## 5. X 热门与科技圈

X 热榜读取于 2027-01-02 07:31 Asia/Shanghai（UTC+8）前后，使用公开连接器读取全球热榜（WOEID 1）。另请求中国（WOEID 23424781）时，返回的条目与全球榜前列相同，因此不把它当作单独的中国榜。全球榜上与时事相关的词包括 [Mashhad](https://x.com/search?q=Mashhad)（约 3.0 万条）、[Mojtaba Khamenei](https://x.com/search?q=Mojtaba%20Khamenei)（约 1.2 万条）、[طهران](https://x.com/search?q=%D8%B7%D9%87%D8%B1%D8%A7%D9%86)（约 1.3 万条）、[#Iran](https://x.com/search?q=%23Iran)（约 1.0 万条），以及 [Rose Bowl](https://x.com/search?q=Rose%20Bowl)（约 3.1 万条）。其余前列多为体育和娱乐，例如日本箱根驿传、足球俱乐部和美式橄榄球比赛。

科技与 AI 圈的讨论更多出现在平台新闻摘要里。X 对这些摘要注明，内容概括自平台帖子，可能会变化，也可能有误。

**[Trump Iran Strike Reports Trigger Bitcoin Plunge Below $48,000](https://x.com/i/trending/2138766743757820388)**（更新 2027-01-02 06:41 Asia/Shanghai）平台摘要说，《纽约邮报》援引两名消息人士称，特朗普已决定对伊朗采取激进空袭，但时间未定，白宫没有确认。摘要还说，有关打击的报道出现后，比特币从接近 49,300 美元跌到 47,900 美元下方，油价上升。这些是平台对帖子和报道的概括，其中“已经决定”仍属消息人士说法。

**[Claude Opus 5.6 Faces Backlash Over Broad Safety Refusals](https://x.com/i/trending/2138741151574438321)**（更新 2027-01-02 02:20 Asia/Shanghai）平台摘要说，Anthropic 于 2026 年 12 月 21 日推出 Opus 5.6 和 Sonnet 5.6，并称编码和 3D 任务有进展，同时收紧了密码分析和生物等主题的限制。摘要说，用户反映在调试或数论等日常工作中也频繁遭到拒绝。

**[Anthropic Researcher Tao Lin's Jobless AI Forecast Draws Backlash](https://x.com/i/trending/2137572536762118606)**（更新 2027-01-01 22:25 Asia/Shanghai）平台摘要说，Anthropic 研究人员陶林在访谈片段中谈到，能力全面超过人类的 AI 可能让工作岗位逐步消失。摘要提到，他在 2026 年 11 月的访谈中预计到 2027 年底出现广泛的超人类 AI。这是对流传片段的概括，不是已经发生的就业结果。

**[Anthropic Launches Free AI Tool for Immigration Legal Aid](https://x.com/i/trending/2138736820296769641)**（更新 2027-01-01 23:52 Asia/Shanghai）平台摘要说，Anthropic 与非营利组织 Mobile Pathways 合作推出 Immigration Papers Reader，用于读取移民通知和法院材料、提取日期，并生成供律师审阅的文书草稿。摘要也提到，网上有人质疑这一工具是否会用于拖延遣返。

**[AI Video Resurrects Suicidal Son to Apologize to Mother](https://x.com/i/trending/2139115548671951356)**（更新 2027-01-02 05:49 Asia/Shanghai）平台摘要说，一段在抖音流传的 AI 视频让一名已去世的年轻人向母亲道歉，引发批评，认为这是对逝者的冒犯。视频内容和传播范围未另作独立核实。

**[AI Job Exposure Tools Reveal Claude's Reach Across Professions](https://x.com/i/trending/2138923820123627964)**（更新 2027-01-02 07:00 Asia/Shanghai）平台摘要说，一些网站根据 Anthropic 2026 年 12 月的经济指数，展示 Claude 在美国职业任务中的使用覆盖。摘要称程序员相关任务覆盖约 75%，护士和环境工程师则低得多，例如 4%。这些比例是平台摘要转述的指数说法。

## 6. 微博热搜

微博热搜来自 [热搜接口](https://weibo.com/ajax/side/hotSearch)，采集于 2027-01-02 07:29 Asia/Shanghai（UTC+8）。接口成功返回。置顶政务话题为 [#跟着习近平总书记奔赴2027#](https://s.weibo.com/weibo?q=%23%E8%B7%9F%E7%9D%80%E4%B9%A0%E8%BF%91%E5%B9%B3%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%A5%94%E8%B5%B42027%23)。本次返回的实时榜没有标出广告条目。

**[美国对伊朗发动大规模空袭](https://s.weibo.com/weibo?q=%E7%BE%8E%E5%9B%BD%E5%AF%B9%E4%BC%8A%E6%9C%97%E5%8F%91%E5%8A%A8%E5%A4%A7%E8%A7%84%E6%A8%A1%E7%A9%BA%E8%A2%AD)**（热搜第 1，约 80.8 万）与 [美军空袭伊朗前的一幕再现](https://s.weibo.com/weibo?q=%E7%BE%8E%E5%86%9B%E7%A9%BA%E8%A2%AD%E4%BC%8A%E6%9C%97%E5%89%8D%E7%9A%84%E4%B8%80%E5%B9%95%E5%86%8D%E7%8E%B0) 同在榜上。BBC 当天报道的是英国暂时撤出驻伊朗使馆人员，并提到此前有关是否恢复打击的讨论。经济日报 1 月 2 日 07:05 援引 Axios，称美以已恢复对伊朗的大规模作战。微博话题把空袭写成已经发生，公开报道之间的措辞并不完全一致，宜对照原始报道阅读。

**[3.5亿台iPhone或面临威胁](https://s.weibo.com/weibo?q=3.5%E4%BA%BFiPhone%E6%88%96%E9%9D%A2%E4%B8%B4%E5%A8%81%E8%83%81)**（约 20.3 万）与 [苹果手机尽快升级](https://s.weibo.com/weibo?q=%E8%8B%B9%E6%9E%9C%E6%89%8B%E6%9C%BA%E5%B0%BD%E5%BF%AB%E5%8D%87%E7%BA%A7) 相关。[澎湃新闻转述的财联社报道](https://www.thepaper.cn/newsDetail_forward_34833538)说，iVerify 和 Report URI 的研究人员警告，一个身份不明的组织正在测试一种名为“d0wnp0ur”的恶意代码，把两个新近发现的 iOS 漏洞组合在一起。报道援引 iVerify 估算，全球多达 3.5 亿部 iPhone 尚未升级到 iOS 27.3，可能暴露在风险中。这是研究人员的警告，不是已经发生的大规模入侵统计。上一期写过的旧版 iPhone 零点击攻击，针对的是更早的 iOS 版本，不是同一条报告。

**[129万抗癌针纳入医保后患者自付10万](https://s.weibo.com/weibo?q=129%E4%B8%87%E6%8A%97%E7%99%8C%E9%92%88%E7%BA%B3%E5%85%A5%E5%8C%BB%E4%BF%9D%E5%90%8E%E6%82%A3%E8%80%85%E8%87%AA%E4%BB%9810%E4%B8%87)**（约 8.4 万）[新浪转载的红网报道](https://finance.sina.cn/2026-12-30/detail-inkfwqen5282601.d.html)说，CAR-T 药品瑞基奥仑赛注射液首次纳入国家医保目录，原价 129 万元/支，谈判后支付标准为 28.86 万元，政策自 2027 年 1 月 1 日起执行。湖南省医保部门表示，按当地报销政策，患者自付大约 7 万至 10 万元。报道还说明，CAR-T 不是一支现成针剂，需要采集并改造患者自身的 T 细胞。

**[国际油价暴涨](https://s.weibo.com/weibo?q=%E5%9B%BD%E9%99%85%E6%B2%B9%E4%BB%B7%E6%9A%B4%E6%B6%A8)**（约 7.6 万）[凤凰网转载的中新经纬报道](https://feng.ifeng.com/c/8zK9GDWuQSu)日期为 2027 年 1 月 1 日，说 12 月 31 日国际原油因市场担忧美国对伊朗发动新一轮军事打击而大幅走高：3 月交货的布伦特原油期货收于每桶 90.33 美元，涨 7.13%；纽约 2 月交货的轻质原油期货收于每桶 80.87 美元，涨 5.91%。这是 12 月 31 日的收盘涨幅，不是 1 月 2 日当天的新报价。

速览：睡觉并非越早越好、贾玲隔两三天才回刘德华微信、皮卡晨50万年薪入职新景区、爸爸去哪儿杨阳洋官宣恋情、周深演唱会获得吉尼斯世界纪录、邓超昨天发疯今天拄拐、春联纸卖爆了等，多为生活、娱乐和节日话题。

## 7. 油管科技访谈

按 docs/youtube-sources.md，从各频道视频页解析最新节目，再打开视频页核对发布时间、时长和官方简介。对照查重档案后，近 7 至 10 天内、此前已经写过的长访谈都已记录。本期新出现、时长超过 15 分钟的，是 Latent Space 的年终一期。它的前半段是 Gergely Orosz 在 The Pragmatic Engineer 节目里与同一位主持人的对谈，上一期已写过 [Creating your own luck in the tech industry with swyx](https://www.youtube.com/watch?v=iz4N7v1awbY)。因此这里只作简短记录，不把那场对谈再展开一遍。

**[Creating Luck and Latent Space ft @pragmaticengineer and 2026 Greatest Hits (Year in Review)](https://www.youtube.com/watch?v=yqnEXp6Zsi0)**  
频道：Latent Space。时长约 55 分 52 秒。发布时间：2027-01-01 07:48 Asia/Shanghai（视频页为 2026-12-31 15:48:56 -08:00）。

官方简介说，这是 2026 年最后一期，分成两部分。第一部分是 Gergely Orosz 反过来采访 Latent Space 主持人，谈到四种运气、为何花费 4 万美元购买 ai.engineer，以及第一届 AI Engineer Summit 从游戏开发者那里借用了什么。4 万美元是节目简介的说法，且与 12 月 31 日已写过的 swyx 对谈是同一组内容。第二部分从 18:53 开始，回顾 Latent Space 的 2026 年：简介写的是 134 期、153 小时，并提到哪些节目在音频端表现更好、为何请了 YouTube 顾问却没有采纳其建议，以及如何让 AI 剪辑理解响指。这些期数和时长是出品方的说法。

## 8. 本月阅读与今日书摘

今天是 2027 年 1 月 2 日，星期六。仓库里的阅读计划只覆盖 2026 年 11 月《人月神话》的工作日分期，没有把今天列为某一期书摘。周末只保留书单和进度指引，不新增章节摘要。

本期再次检查了 docs/ 和 reading.md，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月或 2027 年 1 月的计划文件，也没有《人件》分期文稿。站点 [本月阅读](/reading/) 页也还是 11 月书单。书单上的四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完第 1–19 章。计划写明下一本是《人件》，但后续分期文稿尚未写入仓库，故本期不新增章节摘要。

## 9. 今日总结

周末休市，采用的仍是 12 月 31 日的官方读数：上证指数上涨 0.76%，深证成指上涨 1.68%；黄金与上一期早报持平，市场化参考汇率只小幅变动。北京今早气温为 -3.1℃，今天白天多云，最高 4℃，夜间最低 -5℃。国际新闻的新进展集中在伊朗：英国暂时撤出驻德黑兰使馆人员，微博热搜则直接写成美国对伊朗发动大规模空袭，公开报道的措辞需要对照来源。克什米尔雪崩的死亡人数较上一期上升，古巴则继续争论被打击设施中的无人机用途。技术社区讨论本地开发域名、3D 生成模型，以及软件供给变快之后需求是否才是瓶颈。油管方面，今天能新看到的长节目是 Latent Space 的年终回顾，前半段与已经写过的 swyx 对谈重合。阅读上，今天是周末，只保留书单。
