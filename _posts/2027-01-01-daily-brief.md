---
layout: post
title: "早报 · 2027-01-01"
date: 2027-01-01 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2027-01-01 07:41:24 Asia/Shanghai (UTC+8)"
permalink: /2027/01/01/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2027 年 1 月 1 日（星期五，元旦）的定时早报。金融市场、北京市区天气、国际 RSS、Hacker News、微博热搜、海淀区和昌平区本地新闻列表以及油管频道页首次采集约在 2027-01-01 07:36 Asia/Shanghai（UTC+8）；金融和天气于 07:41 刷新，本期采用刷新后的读数。X 热榜和平台新闻摘要读取于 07:37 至 07:41 前后。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。今天是元旦假期，写稿时仍在 09:15 中间价之前，A 股休市：上证指数与深证成指采用最近一个交易日 12 月 31 日（星期四）的收盘价；人民币中间价采用 12 月 31 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报（2026-12-31）的同源读数计算。人民币中间价与 A 股的变化栏以官方口径为主。今天是元旦假期，当日官方中间价尚未公布，A 股休市，数值栏采用最近一次已公布的官方读数。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,577.63 美元/盎司 | 较上一期早报（2026-12-31 07:44:30 Asia/Shanghai）+55.41（约 +1.57%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3577.629883，报价单位为美元/盎司。上一期早报入库的同源读数为 3522.219971。接口更新时间为 2027-01-01 07:40:58 Asia/Shanghai。07:36 首次采集与 07:41 刷新读数相同。 | 采集 2027-01-01 07:41 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.6988 | 较上一发布日（2026-12-30）的 6.6998 下调 0.0010 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 31 日（星期四），即上一发布日的官方中间价；采集时尚未到 09:15，且今天是元旦，1 月 1 日的中间价尚未公布。同批返回的再上一发布日 2026-12-30 为 6.6998。上一期早报采用的是 12 月 30 日的 6.6998。 | 采集 2027-01-01 07:41 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.675404 | 较上一期早报（2026-12-31 07:44:30 Asia/Shanghai）−0.006792（约 −0.102%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径。接口更新时间为 2026-12-31 08:02:31 Asia/Shanghai；预计下次更新为 2027-01-01 08:35:41 Asia/Shanghai，采集时尚未到达。上一期早报入库的市场化参考汇率为 6.682196。首次采集与刷新读数相同。 | 采集 2027-01-01 07:41 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,610.97 | 2026-12-31 收盘较其昨收 +27.40（+0.76%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 行情，[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 与东方财富核对一致。行情时间戳为 2026-12-31 16:14:27。今天元旦休市，本期采用最近一个交易日 12 月 31 日（星期四）收盘价，不是当日盘中价。昨收为 3,583.57；开盘 3,578.37，最高 3,616.71，最低 3,577.32。 | 采集 2027-01-01 07:41 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,497.77 | 2026-12-31 收盘较其昨收 +173.59（+1.68%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 行情，新浪财经与东方财富核对一致。行情时间戳为 2026-12-31 16:14:48。今天元旦休市，本期采用最近一个交易日 12 月 31 日（星期四）收盘价。昨收为 10,324.18；开盘 10,301.85，最高 10,517.38，最低 10,301.85。 | 采集 2027-01-01 07:41 Asia/Shanghai (UTC+8) |

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；[主接口](https://weather.cma.cn/api/weather/view?stationid=54511) 两次采集均成功，本期数值取 07:41 刷新结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，日预报对象也没有给出全天降水量字段。

**当前实况**（接口 now，源站 lastUpdate 为 2027/01/01 07:30 Asia/Shanghai）：气温 -11.0℃，体感 -14.4℃，风力微风、风速 0.2 米/秒，湿度 35%，气压 1027.0 百帕，降水量 0.0。刷新结果里风向字段为缺测标记，本期不写风向。07:36 首次采集时湿度为 36%，风向为东南风、风速 1.1 米/秒，气温同为 -11.0℃。采集时间为 2027-01-01 07:41:24 Asia/Shanghai (UTC+8)。

**预警：** 接口列出一条预警：北京市森防办 2026 年 12 月 30 日 16 时 36 分发布森林火险蓝色预警。上一期早报还列出的寒潮蓝色预警和大风蓝色预警，本次接口未再列出。

**今日（1 月 1 日，星期五，元旦）预报：** 白天晴，最高 0℃，西南风微风；夜间多云，最低 -8℃，西北风微风。

**未来 2–3 天展望：**

- 2027 年 1 月 2 日：白天多云，最高 3℃，西南风微风；夜间多云，最低 -5℃，西北风微风。
- 2027 年 1 月 3 日：白天多云，最高 4℃，西北风微风；夜间晴，最低 -5℃，西北风微风。
- 2027 年 1 月 4 日：白天多云，最高 2℃，西北风微风；夜间多云，最低 -7℃，北风微风。

早晨实况 -11.0℃，明显低于上一期早报早晨的 -2.2℃。上一期对今天白天的预报是晴、最高 0℃，夜间多云、最低 -8℃，与本期今日预报一致。之后两天白天最高气温回升到 3℃ 和 4℃。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重，以下报道均打开原文核对了事实和所属区域。海淀区「全区领导干部会议召开」与 2026 年 11 月 17 日已记录的同名标题不是同一次会议：本期原文写的是 12 月 30 日下午的会议，部署元旦假期保障，因此作为新的本地事件收录。区委理论学习中心组会议与以往同类学习会标题相近，本期不重复展开。

#### 海淀区

**[全区领导干部会议召开](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261231_4842415.shtml)**（海淀时报，海淀区政府网站，2026-12-31 09:19）12 月 30 日下午，全区领导干部会议召开，贯彻落实市委月度工作点评会精神，研究部署元旦假期安全稳定、服务保障、保供稳价、促消费等工作，并开展月度警示教育。区委书记王少峰要求各街镇、部门和单位守土尽责，确保城市运行稳定、活动安全举办、群众平安过节。会议还要求做好困难群众救助、节日诉求办理，抓实消防安全冬春季整治，并加强值班值守和廉洁过节。

**[区委常委会召开会议 传达学习贯彻习近平总书记重要讲话精神 研究《海淀区『十五五』时期民政事业发展规划》等事项](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261231_4842413.shtml)**（海淀时报，2026-12-31 09:18）12 月 30 日，区委常委会召开会议，传达学习习近平总书记在中国文联十二大、中国作协十一大开幕式上的重要讲话精神，以及出席二十国集团领导人第二十一次峰会期间的重要讲话精神，并研究贯彻落实措施。会议还研究了《海淀区「十五五」时期民政事业发展规划》《海淀区「十五五」时期「健康海淀」建设规划》《海淀区「十五五」时期全域数治转型发展规划》《海淀区「十五五」时期文化和旅游发展规划》和消防安全冬春季整治行动工作方案等事项。区委书记王少峰主持会议。

**[2026年中关村科学城人工智能企业算力补贴申报指南](https://zyk.bjhd.gov.cn/zwdt/zcwj/202612/t20261231_4842416.shtml)**（中关村科学城管委会，2026-12-31）指南面向人工智能企业算力补贴申报，重点支持世界模型、科学智能模型和 AI 原生技术等方向，单家主体最高 2000 万元资金扶持，补贴金额最高不超过购买或租用算力合同金额的 50%。申报时间为 2027 年 1 月 1 日至 1 月 20 日，通过北京市人民政府门户网站「政策兑现」栏目在线申报。可计入的算力合同时间段为 2025 年 9 月 1 日至 2026 年 8 月 31 日。

**[2026年中关村科学城关键核心技术“揭榜挂帅”专项（第二批）申报指南](https://zyk.bjhd.gov.cn/zwdt/zcwj/202612/t20261231_4842441.shtml)**（中关村科学城管委会，2026-12-31）第二批榜单覆盖人工智能、医药健康、商业航天、量子科技和集成电路等方向，包括先进材料跨领域 AI 自主实验平台、消化道肿瘤新药研发平台、低轨卫星通信星载相控阵，以及基于三维近存的大模型高速推理芯片等题目。支持对象为在中关村科学城合法经营的国高新、村高新企业及新型研发机构等创新主体，可联合高校院所申报。

#### 昌平区

**[新一届区领导班子赴生命科学园三期调研](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026123023283943355/index.html)**（北京昌平 APP，2026-12-31 00:44）12 月 30 日上午，区委书记甘靖中，区长刘晓东等新一届区四套班子领导围绕「全力建设『四区』，加快跨越发展」，赴中关村生命科学园三期开展主题调研。报道回顾，该地块前身是史各庄街道「北四村」，腾退后规划为生命科学园三期核心区；过去五年，生命谷、科兴全球研发中心等园区在这里建设。报道称这是新一届区四套班子领导首次集中调研。

**[昌平织密元旦交通保障网 护航群众平安迎新](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026123020310382157/index.html)**（北京昌平 APP，2026-12-30 20:46）元旦假期临近，昌平区主要高速通道、商圈和景区周边车流上升。昌平交通管理支队提前启动高等级上勤方案，围绕京藏高速、京礼高速等进出京通道，乐多港万达、超极合生汇等商圈，以及居庸关、十三陵等重点区域增派警力疏导。支队还针对冬季夜间路面易结冰，加强对桥梁、匝道和山区路段的巡查，并通过路面电子屏和导航平台发布路况。

**[中央公益金项目为果农增产增收“打底” 昌平千亩果园改造](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026123020305355049/index.html)**（北京昌平 APP，2026-12-30 20:46）兴寿镇桃林村千亩果园基础设施改造项目正在实施，资金来自中央专项彩票公益金。果园由 500 余亩老果园和 700 余亩新果园组成，惠及本村农户 230 余户。改造针对道路坑洼、灌溉和打药需回村拉水等问题。报道说，围栏施工整体完成 90% 以上，给水管线管沟开挖完成 80%，已浇筑 1000 余平方米混凝土路面。

**[北京市昌平区交通局关于地面公交站点更名征求意见的公告](https://www.bjchp.gov.cn/cpqzf/315734/tzgg27/2026123109444092920/index.html)**（昌平区交通局，2026-12-30）为规范地面公交站点名称、提高站名指向性，区交通局拟对 184 个方向站点的名称进行调整，处理「同站不同名、同名不同站」等问题。征求意见时间为 2026 年 12 月 30 日至 2027 年 1 月 5 日。征求意见期间，相关站点仍按现用名称运营。

**[朝阳有托、夕阳有护：回龙观街道织密“一老一小”幸福网](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026123119560254374/index.html)**（北京昌平 APP，2026-12-31）报道介绍回龙观街道把托育和养老服务向社区下沉。街道依托社区空间推进融泽家园一区西区、融泽家园二区北区、金域国际社区三个社区亲子小屋建设；今年 3 月，回龙观托育服务中心建成投用并进入试运营，设置普惠托位 80 个。报道还写到养老驿站助餐和认知症照护等安排。

## 3. 全球头条

《卫报》RSS 用 curl 请求时返回 403，改用其他抓取方式读取订阅源后成功，本期列入。BBC 中文 RSS 返回繁体版，标题保留繁体原文。《纽约时报》正文页返回 403，相关条目根据订阅源摘要改写。路透社返回 401，美联社世界新闻页返回 403，本期均不列入。

**[Trump raises US auto tariffs on Canada in trade war escalation](https://www.bbc.co.uk/news/articles/cxr556j571y1o)**（BBC，发布 2027-01-01 07:26 Asia/Shanghai）特朗普签署公告，把美国对加拿大汽车的关税从 25% 提高到 35%，一周后生效；加拿大核心汽车零部件也将面临 35% 的关税。加拿大总理卡尼在 X 上称这些关税「完全没有道理」，并直接违反美墨加协定下的美国义务。BBC 说，双方此前都表示贸易协议似乎接近达成，但仍有关键问题未解决。《纽约时报》RSS 摘要 [Canadian Auto Industry, Battered by Trump Tariffs, Prepares for New Ones](https://www.nytimes.com/2026/12/31/world/canada/canada-auto-us-tariffs.html) 说，即便在新措施落地前，关税威胁已经在影响生意。

**[Trump signs legislation to ban Chinese cars from US market](https://www.bbc.co.uk/news/articles/cr622xg3x9z9o)**（BBC，发布 2026-12-31 15:20 Asia/Shanghai）白宫说，特朗普签署法律，禁止中国汽车在美国销售至少到 2042 年。法案名为 Connected Vehicle Security Act，禁止进口、制造和销售中国机动车及相关技术，并允许商务部无限期延长禁令。同一天，特朗普还签署公告，自 1 月 1 日起对精炼铜及铜合金进口征收 15% 关税，一年后提高到 30%。中国外交部发言人毛宁表示，美方泛化国家安全概念，将经贸问题政治化、武器化，中方坚决反对。《卫报》同题报道：[Trump signs bill banning Chinese car sales in US until at least 2042](https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill)。BBC 中文：[特朗普簽署法律禁止中國電動車進口美國15年](https://www.bbc.com/zhongwen/articles/cx4gg2dnn8e2o/trad)。

**[Trump says US working to get stranded Americans out of Cuba](https://www.bbc.co.uk/news/articles/c6d99l5721g3o)**（BBC，发布 2027-01-01 05:46 Asia/Shanghai）这是美国本周对古巴发动打击之后的后续。特朗普对 NBC 说，政府正在努力让滞留古巴的美国人离开。他还说，自己听取过以色列情报，称古巴无人机可能针对他在佛罗里达的马阿拉歌庄园；以色列前总理内塔尼亚胡否认知道这一威胁，也否认曾与特朗普谈及此事。BBC 援引 CBS、CNN 等报道说，美国情报评估认为古巴武器并不能打到美国。古巴此前否认美方关于威胁的说法。《卫报》同题：[Trump says US working to get stranded Americans out of Cuba](https://www.theguardian.com/us-news/2026/dec/31/trump-cuba-americans-stranded)，并提到美国攻击后商业航班受到干扰。

**[At least 31 dead and dozens missing after avalanche buries Kashmir village](https://www.bbc.co.uk/news/articles/cwlyy8dexke3o)**（BBC，发布 2027-01-01 01:53 Asia/Shanghai）官员说，印度实际控制的克什米尔古雷兹山谷 GG Sheikh 村遭大规模雪崩掩埋，至少 31 人死亡、25 人失踪。搜救在周四晚间进行，大雪和低能见度妨碍救援，一名儿童被救出。首席部长奥马尔·阿卜杜拉说，死亡人数可能达到约 60 人。总理莫迪表示哀悼，并宣布向遇难者家属提供经济援助。

**[Iran warns it is 'locked and loaded', as Trump reportedly weighs major US strikes](https://www.bbc.co.uk/news/articles/c6zjjnpp0nmko)**（BBC，发布 2026-12-31 20:33 Asia/Shanghai）伊朗外长阿拉格齐说，伊朗武装力量已准备好应对任何新的侵略。此前《纽约时报》和 Axios 报道，特朗普周三与高级顾问开会，讨论是否恢复对伊朗的大规模作战行动；报道说他尚未作出最终决定。BBC 说，相关报道公布后油价上涨超过 5%，周四上午布伦特原油升至每桶 89.46 美元。《纽约时报》：[Iran ‘Ready for War,’ Foreign Minister Says, as Trump Considers Renewed Strikes](https://www.nytimes.com/2026/12/31/world/middleeast/iran-war-reaction-trump-us-strikes.html)。

**续报：[Russia and Ukraine exchange more prisoners as new year ceasefire holds despite claims of violations](https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo)**（BBC，更新 2027-01-01 04:15 Asia/Shanghai）新年停火大体仍在维持，但双方都指责对方违约。乌克兰军方周四晚间说，停火生效以来已有 3 人死亡、11 人受伤；哈尔科夫市长说，一次无人机袭击造成一名 16 岁男孩死亡。周四又有 700 名战俘获释，报道称这完成了迄今最大规模的交换。这次停火持续到 1 月 1 日晚间；下一次 48 小时停火定在 1 月 6 日至 7 日的东正教圣诞节。

**[Tour bus crashes in Turkey, killing 23 and injuring 25](https://www.bbc.co.uk/news/articles/cxg55q0zp831o)**（BBC，发布 2026-12-31 19:08 Asia/Shanghai）土耳其东部一辆前往格鲁吉亚的旅游巴士在结冰的山路上偏离道路，坠入约 50 米深的坡下，至少 23 人死亡、25 人受伤。车上有 45 名乘客和 3 名工作人员。埃尔祖鲁姆省长说，车辆没有按路况适当驾驶，路面有黑冰。

**[Al Jazeera cameraman killed in drone strike on hotel in Sudan](https://www.bbc.co.uk/news/articles/cw0kkx3gdgz4o)**（BBC，发布 2026-12-31 18:52 Asia/Shanghai）半岛电视台说，摄像记者 Al-Tayeb Hassan 在苏丹加达里夫的 Al-Rabwa 酒店遭无人机袭击身亡。半岛电视台援引苏丹军方消息说，袭击酒店的无人机属于快速支援部队；该组织尚未回应。半岛电视台说，Hassan 是该台 1996 年开播以来第 25 名在履职中遇难的记者。

**续报：[California's Rose Parade postponed for first time ever over relentless storm](https://www.bbc.co.uk/news/articles/cm2kkvd35dldo)**（BBC，发布 2027-01-01 02:59 Asia/Shanghai）上一期写到加州冬季风暴使新年游行面临不确定性。本期 BBC 说，帕萨迪纳的玫瑰花车游行因恶劣天气推迟，这是其 137 年历史上第一次因天气推迟。组织方告诉 BBC，游行将改到稍后日期。风暴已造成疏散、水上救援、一处海滩栈桥坍塌，并迫使其他大型新年庆祝活动取消。

**[習近平新年賀詞  冀台灣同胞參與「兩岸和平發展」學者：對台論述轉趨「懷柔」](https://www.bbc.com/zhongwen/articles/c63rr81q0qqqo/trad)**（BBC 中文，发布 2026-12-31 23:58 Asia/Shanghai）习近平 12 月 31 日发表 2027 年新年贺词。BBC 中文说，贺词对台论述不再称「统一大势不可阻挡」，而是希望台湾同胞一同参与「两岸和平发展和祖国统一大业」；与往年相比，贺词没有提及「一国两制」。有学者向 BBC 中文分析，对台表述较往年缓和。贺词还提到国内生产总值达 148 万亿元，这是贺词中的官方表述。

**[Panama’s Ricardo Martinelli Sentenced to Prison in Odebrecht Scandal](https://www.nytimes.com/2026/12/31/world/americas/panama-ex-president-ricardo-martinelli-convicted.html)**（纽约时报，RSS 时间 2027-01-01 07:28 Asia/Shanghai）订阅源摘要说，2009 年至 2014 年担任巴拿马总统的里卡多·马蒂内利，在奥德布雷希特腐败丑闻相关案件中被判刑入狱。正文页本次未能打开，细节以摘要为限。

**[Netanyahu Refuses to Leave Israeli Prime Minister’s Home, Forcing Eisenkot to Stay at a Hotel](https://www.nytimes.com/2026/12/31/world/middleeast/netanyahu-prime-minister-apartment-eisenkot.html)**（纽约时报，RSS 时间 2027-01-01 02:14 Asia/Shanghai）订阅源摘要说，内塔尼亚胡拒绝搬出他担任总理期间居住的官邸，继任者加迪·艾森科特只能住在酒店。正文页本次未能打开。

**[Tens of thousands of minority Arabs flee Niger ahead of mass expulsion order](https://www.theguardian.com/world/2026/dec/31/minority-arabs-flee-niger-ahead-of-expulsion-order)**（卫报，RSS 时间 2026-12-31 13:00 Asia/Shanghai）订阅源摘要说，数万名阿拉伯游牧民在 12 月 31 日驱逐期限前逃离尼日尔。权利团体称，执政军政府这项「非法」命令可能使马哈米德游牧民成为无国籍者。

## 4. Hacker News 近期文章

首页来自 [HN Algolia 首页接口](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集于 2027-01-01 07:36 Asia/Shanghai（UTC+8）。已对照查重档案，首页上的 Simulation of Gravitation 此前写过，本期不重复。原文链接检查中，Yahoo 财经和 Science 返回 403，按规则仍可列出，不视为页面不存在。

**[ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)**（[HN 讨论](https://news.ycombinator.com/item?id=51133672)，1244 分，446 条评论）Mooth 的 Clark Holton 在 12 月 31 日发文称，在 macOS 上测试的 ChatGPT Desktop 26.1218.102019 中，即使关闭账户里的模型训练权限，并在本地配置中关闭分析，只发送一句「hi」、不要求读取文件，应用仍会把未提交的本地代码变更和未被 .gitignore 排除的文件，以明文打包发往 OpenAI 的分析接口。作者说单次最多上传 1 MiB 的工作区差异。这是作者根据逆向和流量拦截作出的结论，本期没有独立复现。

**[Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)**（[HN 讨论](https://news.ycombinator.com/item?id=51134890)，561 分，522 条评论）这个 GitHub 仓库公布从 macOS Claude Desktop 缓存中取出的原始文件，称第三方反欺诈服务 Sift Science 通过 `s-cdn.anthropic.com` 的 CNAME 加载，并收到明文的私人对话标题、账户 UUID 和设备指纹。仓库说明，Anthropic 的公开分包商名单把 Sift 列为欺诈与滥用检测用途；这些信标里没有消息正文。这是仓库作者的说明，不是 Anthropic 的回应。

**[Grok 5](https://spacexsi.com/news/grok-5)**（[HN 讨论](https://news.ycombinator.com/item?id=51138528)，509 分，363 条评论）官方新闻页日期为 2026 年 12 月 31 日，标题为 Introducing Grok 5，宣布以 beta 形式推出面向编程、工程和知识工作的新模型。页面列出多项基准，并称在 SpaceX 和 Tesla 的工程基准上，Grok 5 超过当时公开可用的模型。这些分数和比较是发布方自己的说法。

**[River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base)**（[HN 讨论](https://news.ycombinator.com/item?id=51136885)，432 分，96 条评论）River AI 在 12 月 31 日发布 River-1-Base，称其为 2.66 万亿参数的开放权重基础模型，每个 token 激活 528 亿参数，原生上下文 100 万 token。发布方说，模型由 4 人团队在约 60 天内于 NVIDIA GB300 GPU 上训练，并称其表现超过使用 2 到 10 倍预训练算力的模型。这些效率和对比是出品方的说法。

**[US enacts first law banning prediction market contracts tied to war, terrorism](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51133483)，392 分，252 条评论）Yahoo 原文此次返回 403，摘要依据 HN 标题和讨论。标题说，美国制定了第一部禁止与战争、恐怖主义相关的预测市场合约的法律。讨论里有人把这类合约视为赌博，也有人认为限制与此前古巴打击前后的预测市场交易有关；这些是评论观点。BBC 12 月 22 日曾报道国会通过禁止就死亡、战争等事件下注的法案，当时仍待总统签署。

**[Performance Prompts](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51131787)，291 分，51 条评论）Brendan Gregg 在 12 月 29 日写道，性能工程进入以 AI 提示、技能和智能体为中心的阶段，这是他经历的第三阶段，此前是性能数学和性能工具。文中给出他在生产中使用的优化提示：先收集应用最近一小时的 CPU 剖析，列出可优化点、预期加速和代价，并排除别人正在处理的项目。

**[Chromium, The open-source web browser Google Chrome is built from, is in F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/)**（[HN 讨论](https://news.ycombinator.com/item?id=51129807)，258 分，80 条评论）F-Droid 提供一个非官方的 Android Chromium 构建，页面写明它不是 Google 或 Chromium 项目制作、认可或支持的版本。构建用 microG 替换 Google Play 服务，并移除部分 Google 组件；页面同时说明，它默认仍会连接 Google 服务，例如组件更新和默认搜索。

**[Niri 26.12 Released](https://lwn.net/Articles/1117144/)**（[HN 讨论](https://news.ycombinator.com/item?id=51133629)，166 分，77 条评论）LWN 在 12 月 31 日报道，可滚动平铺的 Wayland 合成器 niri 发布 26.12。较明显的变化包括新的快捷键功能、远程访问功能，以及针对超宽显示器的改进。

**[Nimony 6.0.0 – The final evolution of Nim](https://nimony.org/version_6_0_0.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51135159)，136 分，38 条评论）Nimony 在 12 月 29 日发布 6.0.0，称这是第一个稳定版本，并说明 6 这个版本号的来由。项目表示，用 6.0.0 能编译的代码，在 6 系列后续版本中仍应能编译。

其余首页条目：

- [Tell HN: Happy New Year](https://news.ycombinator.com/item?id=51130763)：新年问候帖。676 分，239 条评论。
- [Opus 5.6 refuses to engage in jokes about Anthropic or Dario](https://twitter.com/thdxr/status/2138493207973376212)（[HN](https://news.ycombinator.com/item?id=51138850)）：帖文称 Opus 5.6 拒绝参与关于 Anthropic 或 Dario 的玩笑。239 分，102 条评论。
- ["Good Enough" Local Inference on Mac](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/)（[HN](https://news.ycombinator.com/item?id=51132881)）：讨论在 Mac 上做够用的本地推理。原文返回 403。236 分，144 条评论。
- [9,502 programming languages in one self-reproducing loop](https://ghuntley.com/quine/)（[HN](https://news.ycombinator.com/item?id=51132740)）：一个跨越 9502 种编程语言的自复制循环。153 分，100 条评论。
- [Researcher Used an iPhone Camera and AI to Reconstruct Sound from a Vinyl Record](https://petapixel.com/2026/12/28/researcher-used-an-iphone-camera-and-ai-to-reconstruct-sound-from-a-vinyl-record/)（[HN](https://news.ycombinator.com/item?id=51103500)）：研究者用 iPhone 相机和 AI 从黑胶唱片重建声音。126 分，91 条评论。
- [End-to-End Encryption Is Not the End of the Story: Signal, WhatsApp [video]](https://media.ccc.de/v/40c3-2718-end-to-end-encryption-is-not-the-end-of-the-story-security-and-privacy-issues-in-signal-whatsapp-co)（[HN](https://news.ycombinator.com/item?id=51088569)）：关于 Signal、WhatsApp 等端到端加密之后仍存在的安全与隐私问题的演讲视频。118 分，29 条评论。
- [Anchorsort: Simple Stable In-Place O(n log n) Sorting](https://orlp.net/blog/anchorsort/)（[HN](https://news.ycombinator.com/item?id=51137522)）：一种简单、稳定、原地的 O(n log n) 排序。79 分，13 条评论。
- [Honest errors or fraud? AI audits of scientific papers raise host of questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions)（[HN](https://news.ycombinator.com/item?id=51139415)）：AI 审查科学论文时，如何区分诚实错误与造假。原文返回 403。60 分，27 条评论。
- [Tattle HN: Opus 5.5 is aggressivly checking licenses](https://news.ycombinator.com/item?id=51139671)：讨论 Opus 5.5 是否在积极检查许可证。57 分，26 条评论。
- [Explosions, Fires, and Toxic Ethylene Oxide Release at Dow Louisiana [pdf] (2023)](https://www.csb.gov/assets/1/20/dow_investigation_report-final_(002).pdf)（[HN](https://news.ycombinator.com/item?id=51138194)）：美国化学品安全委员会关于陶氏路易斯安那州工厂爆炸、火灾和环氧乙烷泄漏的调查报告。43 分，9 条评论。
- [Ask HN: Good Alternatives to Claude?](https://news.ycombinator.com/item?id=51139409)：询问 Claude 的替代选择。30 分，13 条评论。
- [Open Problems in History](https://historyproblems.com/about)（[HN](https://news.ycombinator.com/item?id=51139625)）：整理历史学中的开放问题。30 分，8 条评论。
- [Mating calls of black drum fish might be the source of Tampa’s thumping bass](https://www.atlasobscura.com/articles/could-fish-sex-be-keeping-florida-residents-up-at-night)（[HN](https://news.ycombinator.com/item?id=51105134)）：坦帕夜间的低沉声响可能来自黑鼓鱼的求偶叫声。27 分，7 条评论。
- [Fil-C Forks](https://fil-c.org/forks)（[HN](https://news.ycombinator.com/item?id=51139180)）：Fil-C 的分支说明。24 分，0 条评论。
- [No One Knows What's Coming](https://journal.stuffwithstuff.com/2026/12/31/no-one-knows-whats-coming/)（[HN](https://news.ycombinator.com/item?id=51138678)）：一篇关于无人能预知接下来会发生什么的文章。18 分，3 条评论。
- [Open Source is Not Nough: Doug Moen on Curv and STEPS](https://alexalejandre.com/interviews/doug-moen/)（[HN](https://news.ycombinator.com/item?id=51134572)）：Doug Moen 谈 Curv 与 STEPS，标题原文拼作 Nough。16 分，1 条评论。
- [Cyclone vs. the file cache: Benchmarking a memory-mapped page cache](https://modpagespeed.com/blog/cyclone-cache-vs-file-cache-benchmark/)（[HN](https://news.ycombinator.com/item?id=51099077)）：比较内存映射页缓存与文件缓存。12 分，1 条评论。
- [Satoshi's miner, the PS3, and a 17-year-old memory leak](https://bitslog.com/2026/12/30/satoshis-miner-the-ps3-and-a-17-year-old-memory-leak/)（[HN](https://news.ycombinator.com/item?id=51139488)）：关于早期比特币挖矿、PS3 和一个存在 17 年的内存泄漏。8 分，0 条评论。
- [Claude Shannon: Scientific Aspects of Juggling (1993) [pdf]](https://www.jonglage.net/theorie/notation/siteswap-avancee/refs/Claude%20Shannon%20-%20Scientific%20Aspects%20of%20Juggling.pdf)（[HN](https://news.ycombinator.com/item?id=51139410)）：香农 1993 年关于杂耍科学的文章。8 分，0 条评论。
- [Eliminating Dead Code: Strategies and Risks](https://www.sei.cmu.edu/blog/eliminating-dead-code-strategies-and-risks/)（[HN](https://news.ycombinator.com/item?id=51102844)）：清除死代码的策略与风险。6 分，0 条评论。

## 5. X 热门与科技圈

X 热榜读取于 2027-01-01 07:37 Asia/Shanghai（UTC+8）前后，使用公开连接器读取全球（WOEID 1）、美国（23424977）和日本（23424856）热榜。全球榜前列几乎都是新年问候：[Happy New Year](https://x.com/search?q=Happy%20New%20Year)（约 495 万条）、[謹賀新年](https://x.com/search?q=%E8%AC%B9%E8%B3%80%E6%96%B0%E5%B9%B4)（约 34 万条）、[新年早々](https://x.com/search?q=%E6%96%B0%E5%B9%B4%E6%97%A9%E3%80%85)、[Feliz Año Nuevo](https://x.com/search?q=Feliz%20A%C3%B1o%20Nuevo)、[初日の出](https://x.com/search?q=%E5%88%9D%E6%97%A5%E3%81%AE%E5%87%BA)。科技相关的热词是 [Grok 5](https://x.com/search?q=Grok%205)（全球约 3.5 万条），美国榜上也有同一话题。日本榜同样以新年和促销话题为主，并出现 [齋藤飛鳥](https://x.com/search?q=%E9%BD%8B%E8%97%A4%E9%A3%9B%E9%B3%A5)。

科技与 AI 圈的讨论更多出现在平台新闻摘要里。X 对这些摘要注明，内容概括自平台帖子，可能会变化，也可能有误。

**[Grok 5 Enters Beta with Top Scores on Engineering Benchmarks](https://x.com/i/trending/2137772752492781849)**（更新 2027-01-01 07:01 Asia/Shanghai）平台摘要说，Grok 5 进入 beta，并在工程类基准上取得较高分数。摘要称其在 Artificial Analysis Intelligence Index 上得到 60 分，高于摘要所写的 Grok 4.7 的 34 分，并在 TeslaBench 上得到 85.3%。这些分数是平台摘要转述的发布方或榜单说法，与上文 HN 所链官方页面属于同一发布。

**[The Economist Warns of Plausible 'AI Chernobyl' Risk](https://x.com/i/trending/2138692221855781032)**（更新 2027-01-01 04:45 Asia/Shanghai）平台摘要说，《经济学人》2027 年 1 月 2 日一期提醒，AI 进展快于社会防护，可能出现由 AI 驱动的关键基础设施网络攻击，或失控系统造成的事故。这与上一期已写的「AI 岗位流失可能引发抗议」不是同一篇讨论，但同属对 AI 风险的媒体评论。

**[China Releases Draft AI Law Balancing Safety and Growth](https://x.com/i/trending/2138705487696920835)**（更新 2027-01-01 05:36 Asia/Shanghai）续报。12 月 29 日已写过中国提交首部综合性国家人工智能法草案。平台摘要说，全国人大常委会于 2026 年 12 月 31 日发布该草案，公开征求意见至 2027 年 1 月 29 日，并对「关键 AI」系统提出安全团队、测试和人工监督等要求。摘要细节未另用立法机关原文核对。

**[Kalshi Market Prices 63% Chance of AGI Announcement by 2028](https://x.com/i/trending/2138722931819917355)**（更新 2027-01-01 03:52 Asia/Shanghai）平台摘要说，Kalshi 上交易者给出的、某公司在 2028 年前宣布 AGI 的概率为 63%。这是预测市场价格，不是对技术进展的测定。

**[Žižek Quote on AI and Human Desire Fuels Debate](https://x.com/i/trending/2138605328673751155)**（更新 2027-01-01 06:43 Asia/Shanghai）平台摘要说，一条归于哲学家齐泽克的说法在流传：AI 若能彻底满足欲望，可能消解人们想要某物的动力。摘要同时提到经济学家 Alex Imas 用「欲望总量不变」的谬误来反驳。引语归属未另作独立核实。

## 6. 微博热搜

微博热搜来自 [热搜接口](https://weibo.com/ajax/side/hotSearch)，采集于 2027-01-01 07:36 Asia/Shanghai（UTC+8）。接口成功返回。置顶政务话题为 [#2027新年贺词全文#](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E5%85%A8%E6%96%87%23)。本次返回的实时榜没有标出广告条目。榜单以新年贺词、跨年晚会和娱乐话题为主。

**[2027新年贺词](https://s.weibo.com/weibo?q=2027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D)**（热搜第 1，约 81.4 万）与置顶的贺词全文、以及 [新年贺词的暖心话](https://s.weibo.com/weibo?q=%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E7%9A%84%E6%9A%96%E5%BF%83%E8%AF%9D) 同属一组。BBC 中文对贺词的报道见全球头条，提到对台表述较往年缓和。微博侧本期主要是话题热度，未打开微博正文。

**[国防部回应南天门计划](https://s.weibo.com/weibo?q=%E5%9B%BD%E9%98%B2%E9%83%A8%E5%9B%9E%E5%BA%94%E5%8D%97%E5%A4%A9%E9%97%A8%E8%AE%A1%E5%88%92)**（约 35.9 万）[新浪财经转载的环球网报道](https://finance.sina.com.cn/roll/2026-12-31/doc-inkfzuqw8792436.shtml)说，12 月 31 日国防部例行记者会上，有记者问到航展上源自科幻 IP「南天门计划」的「金乌」「寒光」两款科幻战机，以及「不是做不到，是什么时候想做」的说法。发言人张晓刚回答：科幻是对未来的畅想，也是对国家科技发展的信心和期许；中华民族历来有丰富的想象力，更有无穷的创造力。

**[旧版iPhone零点击攻击](https://s.weibo.com/weibo?q=%E6%97%A7%E7%89%88iPhone%E9%9B%B6%E7%82%B9%E5%87%BB%E6%94%BB)**（约 21.8 万）[IT之家](https://www.ithome.com/1/050/149.htm) 12 月 31 日援引安全公司 ReconX 的报告说，超过 2000 个网站被发现藏有针对旧版 iPhone 的攻击代码，或用于加载这些代码的脚本。报道说，相关代码出自 DarkSword 和 Coruna 两套工具，分别针对 iOS 18.4 至 18.7.2，以及 iOS 13 至 17.2.1；苹果已修复相关漏洞，并称保持系统更新的 iPhone 不受威胁。

**[美联储明年1月加息概率大增](https://s.weibo.com/weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E6%98%8E%E5%B9%B41%E6%9C%88%E5%8A%A0%E6%81%AF%E6%A6%82%E7%8E%87%E5%A4%A7%E5%A2%9E)**（约 21.7 万）[凤凰网转载的观察者网报道](https://news.ifeng.com/c/8zE6QJ8NxIk) 日期为 2026 年 12 月 28 日，援引芝商所「美联储观察」称，截至北京时间 12 月 28 日早间，市场预计美联储在明年 1 月加息 25 个基点的概率为 85%，维持不变的概率为 15%。这是当时的市场定价，不是已经发生的议息结果。话题在元旦登上热搜，但所依据的公开报道是数日前的数据。

**[地平线单月28.2万颗超英伟达](https://s.weibo.com/weibo?q=%E5%9C%B0%E5%B9%B3%E7%BA%BF%E5%8D%95%E6%9C%8828.2%E4%B8%87%E9%A2%97%E8%B6%85%E8%8B%B1%E4%BC%9F%E8%BE%BE)**（约 20.8 万）[世界新闻网](https://www.worldjournal.com/wj/story/121347/9972226) 援引 NE 时代 11 月新能源域控芯片榜单说，地平线高阶智驾域控芯片单月装机量 28 万 2002 颗，市占率 29.65%，首次超过英伟达；英伟达同期装机量 17 万 9048 颗，市占率 18.8%。这些是行业榜单数字。

**[腾讯混元合作论文因数据污染撤稿](https://s.weibo.com/weibo?q=%E8%85%BE%E8%AE%AF%E6%B7%B7%E5%85%83%E5%90%88%E4%BD%9C%E8%AE%BA%E6%96%87%E5%9B%A0%E6%95%B0%E6%8D%AE%E6%B1%A1%E6%9F%93%E6%92%A4%E7%A8%BF)**（约 18.8 万）[新浪科技转载的第一财经报道](https://finance.sina.com.cn/tech/roll/2026-12-31/doc-inkfyxmq1028471.shtml)说，有用户质疑论文 Stream3D-VLM 的 Stream3D-Bench 可能存在测试集污染。第一作者后来回复称，Forward 子集被错误地包含在用于发布的 4B 检查点训练数据中，并决定撤回这篇 ECCV 论文。记者在 GitHub 上看到，论文是浙江大学、腾讯混元等团队的合作成果。报道同时提到，网上把检查相关论文调侃为腾讯「陆军」向「海军」开炮，这一说法来自内部会议对业务分工的比喻。

速览：跨年演唱会各卫视收视率、邓超回应舞台疯了、肖战让镜头、湖南卫视杀疯了、斋藤飞鸟结婚、阿信 假唱、元旦、新年快乐、2027 壁纸等，多为晚会、娱乐和节日话题。

## 7. 油管科技访谈

按 docs/youtube-sources.md，从各频道视频页解析最新节目，再打开视频页核对发布时间、时长和官方简介。对照查重档案后，近 7 至 10 天内、此前已经写过的长访谈都已记录，包括 Latent Space 的医疗智能体访谈、All-In 的年度回顾、Pragmatic Engineer 与 swyx 的对谈、Y Combinator 的台北创业者节目等。本期新出现、且符合时长和访谈条件的，是 Lex Fridman 在采集前不久发布的第 508 期。因此今天只写这一条，不把已经写过的节目再列一遍。

**[AI Breaking Cryptography, Encryption, Security, Hacking, Spying & Privacy | Lex Fridman Podcast #508](https://www.youtube.com/watch?v=NljjYWP_4g0)**  
频道：Lex Fridman。时长约 2 小时 39 分 40 秒。发布时间：2027-01-01 07:18 Asia/Shanghai（视频页为 2026-12-31 15:18 -08:00）。

官方简介说，嘉宾是密码学家和安全专家 Bruce Schneier，著有 *A Hacker's Mind* 和 *Applied Cryptography*，三十多年来研究系统如何被攻破、以及如何让系统更安全。章节目录包括：AI 与网络安全、NSA 与凭证窃取、AI 能否破解密码学、对 2027 年加密的预测、NSA 的权力与秘密黑客工具、斯诺登、大规模监控与隐私、近期大范围系统中断、AI 生存风险、安全表演、密码、比特币与加密货币、对社会系统和政治系统的操纵、硬件和软件后门，以及什么使人类特别。简介没有给出嘉宾原话，本期不转述未经核对的谈话内容。

## 8. 本月阅读与今日书摘

今天是 2027 年 1 月 1 日，星期五，也是元旦。仓库里的阅读计划只覆盖 2026 年 11 月《人月神话》的工作日分期，没有把 2027 年 1 月 1 日列为某一期书摘。

本期再次检查了 docs/ 和 reading.md，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月或 2027 年 1 月的计划文件，也没有《人件》分期文稿。站点 [本月阅读](/reading/) 页也还是 11 月书单。书单上的四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完第 1–19 章。计划写明下一本是《人件》，但后续分期文稿尚未写入仓库，故本期不新增章节摘要，只保留书单与进度指引。

## 9. 今日总结

元旦休市，采用的是 12 月 31 日的官方读数：上证指数上涨 0.76%，深证成指上涨 1.68%；黄金较上一期早报上升约 1.57%。北京今早气温为 -11.0℃，今天白天晴，最高 0℃，夜间最低 -8℃。国际媒体的新年头条落在贸易和安全上：美国提高对加拿大汽车的关税，并签署限制中国汽车进入美国市场的法律；古巴滞留美国人、克什米尔雪崩和伊朗局势也在同一天被跟进。技术社区讨论得最多的是桌面助手在关闭训练和分析开关后仍上传本地代码，以及开放权重模型和 Grok 5 beta。微博热搜被新年贺词和跨年晚会占据，科技话题则包括国防部对「南天门计划」的回应、旧版 iPhone 的网页攻击，以及论文数据污染后的撤稿。今天能新写入的长访谈只有 Lex Fridman 与 Bruce Schneier 的一期，官方章节把 AI、密码学、监控和后门放在同一场对谈里。阅读上，后续分期文稿仍未写入计划，只保留书单。
