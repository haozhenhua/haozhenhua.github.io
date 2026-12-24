---
layout: post
title: "早报 · 2026-12-25"
date: 2026-12-25 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-25 07:37:25 Asia/Shanghai (UTC+8)"
permalink: /2026/12/25/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 25 日（星期五，圣诞节）的定时早报。金融市场和北京市区天气首次采集约在 07:29 Asia/Shanghai（UTC+8），写稿前约 07:37 又刷新了一次，金融与天气数值以 07:37 这次刷新为准；国际 RSS、Hacker News、微博热搜约在 07:29，微博热搜和 Hacker News 首页在 07:37 又刷新了一次，微博条目以 07:37 这次为准；海淀区、昌平区本地新闻列表约在 07:30–07:32；油管频道页约在 07:31，视频页约在 07:32；X 热榜和平台新闻摘要约在 07:32。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。BBC 中文 RSS 仍返回繁体版，本期 BBC 中文条目标题按繁体原文保留。《卫报》RSS 和正文页用 curl 请求时返回 403，改用其他抓取方式读取后成功；《纽约时报》正文页返回 403，相关条目只根据 RSS 标题与摘要改写。路透社 RSS 返回验证页（状态码 401），美联社世界新闻页返回 403，这两家本期不列入。A 股读数以腾讯财经为准，并与新浪财经核对，价格和涨跌幅一致。微博接口本次按要求带上请求头后返回成功；微博话题背景用媒体报道的网页搜索结果核对。今天是星期五，写稿时尚在 09:15 中间价公布和 09:30 A 股开盘之前：上证指数与深证成指采用最近一个交易日 12 月 24 日（星期四）的收盘价；人民币中间价采用 12 月 24 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏以官方口径为主。今天是星期五，写稿时当日官方中间价尚未公布、A 股尚未开盘，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,636.99 美元/盎司 | 较上一期早报（2026-12-24 07:39:22 Asia/Shanghai (UTC+8)）+12.50（+0.34%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3636.98999，报价单位为美元/盎司；上一期早报入库的同源读数为 3,624.48999。接口 updatedAt 为 2026-12-24T23:37:11Z（合 2026-12-25 07:37:11 Asia/Shanghai）。07:29 首次采集时同为 3,636.99。 | 采集 2026-12-25 07:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7040 | 较上一发布日（2026-12-23）的 6.7081 下调 0.0041 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 24 日（星期四）已公布的中间价；采集时尚未到 12 月 25 日 09:15 的公布时间。同批返回的上一发布日为 12 月 23 日的 6.7081，再上一发布日 12 月 22 日为 6.7060。上一期早报采用的是 12 月 23 日的 6.7081。 | 采集 2026-12-25 07:37 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.711443 | 较上一期早报（2026-12-24 07:39:22 Asia/Shanghai (UTC+8)）−0.000961（−0.014%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Thu, 24 Dec 2026 00:02:31 +0000（合 2026-12-24 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Fri, 25 Dec 2026 00:35:41 +0000（合 2026-12-25 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 24 日这次日更。上一期早报入库的市场化参考汇率为 6.712404，其接口更新时间为 2026-12-23 08:02:31 Asia/Shanghai。 | 采集 2026-12-25 07:37 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,583.72 | 较昨收 3,578.63 +5.09（+0.14%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 24 日（星期四）收盘价，开盘 3,578.35，最高 3,586.27，最低 3,568.09，行情时间戳 20261224161427。采集时尚未开盘，本期采用最近一个交易日（12 月 24 日）的收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001) 交叉核对为 3,583.7241、+5.0973、+0.14%，一致。 | 采集 2026-12-25 07:37 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,478.06 | 较昨收 10,437.29 +40.77（+0.39%） | 同一组腾讯财经接口，12 月 24 日收盘价，开盘 10,480.32，最高 10,556.88，最低 10,439.16，行情时间戳 20261224161403。新浪财经交叉核对为 10,478.06、+40.771、+0.39%，一致。 | 采集时间同上 |

黄金较上一期早报上涨约 0.34%，连续两期回升；本栏只记录读数，不对涨跌原因作判断。市场化参考汇率较上一期早报低 0.000961，几乎持平，人民币对美元的市场化参考价略有走强。官方中间价为 12 月 24 日的 6.7040，较上一发布日 12 月 23 日下调 0.0041；两者口径和日期不同，不宜直接比较。A 股 12 月 24 日收盘小幅反弹：上证上涨约 0.14%，深成指上涨约 0.39%，扭转了前两个交易日的下跌。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 带桌面浏览器 User-Agent 请求，两次采集均成功，本期数值取 07:37 这次结果。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/25 07:25）：气温 −4.1℃，体感 −10.8℃，西北风、4 级、风速 6.1 米/秒，湿度 29%，气压 1032.0 百帕，降水量 0.0。采集时间为 2026-12-25 07:37 Asia/Shanghai（UTC+8）。07:29 首次采集时（源站 lastUpdate 为 2026/12/25 07:15）气温 −4.0℃，体感 −8.5℃，西北风、微风、风速 2.8 米/秒，湿度 30%。

**预警：** 接口预警列表有两条，均为北京市气象台 2026 年 12 月 24 日 16 时 10 分发布的蓝色预警信号：大风蓝色预警和寒潮蓝色预警。

**今日（12 月 25 日，星期五）预报：** 白天晴，最高 −4℃，北风 3~4 级；夜间晴，最低 −10℃，西北风微风。

**未来 2–3 天展望：**

- 12 月 26 日：白天晴，最高 −2℃，西南风微风；夜间多云，最低 −10℃，西南风微风。
- 12 月 27 日：白天多云，最高 2℃，西风微风；夜间晴，最低 −8℃，北风微风。
- 12 月 28 日：白天晴，最高 2℃，南风微风；夜间晴，最低 −8℃，西风微风。

早晨实况 −4.1℃，比昨天同一时段的 −1.3℃ 低约 3℃，体感已到 −10℃ 左右，风力也从昨天早晨的微风增大到 4 级。今天白天晴、最高 −4℃；之后几天白天最高气温逐步回到 2℃ 左右，但 12 月 25 日、26 日夜间最低仍为 −10℃。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。截至本期约 07:31 的核对，海淀区要闻、会议信息、通知公告等列表没有出现 12 月 24 日或 25 日的新稿，最新的区级报道仍是 12 月 23 日已在上一期写过的两篇；首页上的同题稿件只是上述两篇的另一入口。媒体报道栏目有一篇 12 月 18 日的北京日报转载稿，此前没有写过，本期补记。市级「北京发布」类稿件和定向选调拟录用公示不属于海淀本地新闻或属于公告，本期不列入。昌平区各列表出现了 12 月 23 日和 24 日的多篇此前未写过的稿件；社区民俗、书画展和「通办榜样」类稿件内容较薄或偏宣传，不列入。

#### 海淀区

**[北京日报：中关村综保区产业空间二期预计明年投用](https://zyk.bjhd.gov.cn/ywdt/mtbd/202612/t20261218_4840974.shtml)**（北京日报，2026-12-18 11:17，海淀区政府网站「媒体报道」栏目转载）北京日报记者从海淀区两会上获悉，中关村综合保税区产业空间二期将于年底前完成现场施工，预计 2027 年上半年投用，届时综保区内将再增加 28.8 万平方米产业空间。报道称，北京中关村综合保税区是全国首个以研发创新为特色的综合保税区，一期 17 万平方米产业空间已投入使用，重点围绕医药健康、集成电路、具身智能三大产业赛道布局，目前已注册科创企业近 60 家；二期建设 6 个楼栋，包括 2 栋专业中试研发楼和 4 栋研发实验室，并采用「研发标准间」模式。报道还提到，综保区政务服务站已揭牌启用，12 月 11 日有面向跨境协同创新的医疗器械 CRDMO 项目签约。这篇稿件发布于 12 月 18 日，此前各期没有写过。

#### 昌平区

**[2027年回天地区再安排96项重点项目，计划投资69亿元](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122314453399093/index.html)**（北京昌平 APP，2026-12-23）据昌平区两会新闻发布会，2027 年回天地区将接续实施第三轮回天行动计划，初步安排重点项目 96 项、计划投资 69 亿元，项目继续向群众最关心的领域集中。报道称，五年来第二、三轮回天行动计划接续实施，152 个项目建成投用；教育方面将推动生命科学园三期九年一贯制学校投用，新增学位 2000 余个，并加快奥北中学、文华路中学等建设。回天地区还将完善「回天有约」基层协商议事体系，推广应用「回天大脑」3.0。

**[区委常委会召开议军会，传达学习习近平总书记近期重要讲话精神，研究昌平区创建新一届全国双拥模范城实施方案等事项](https://www.bjchp.gov.cn/cpqzf/ywdt26/1022455/2026122408502124037/index.html)**（北京昌平 APP，2026-12-23）12 月 22 日，昌平区委常委会召开议军会，传达学习习近平总书记在中共中央政治局第二十七次集体学习时的重要讲话精神，听取昌平区国防动员工作情况汇报，研究昌平区创建新一届全国双拥模范城实施方案等事项，区委书记甘靖中主持会议。会议指出，明年中国人民解放军将迎来建军百年，抓好党管武装和国防动员工作责任更加重大。

**[昌平区首个鲜食玉米类全国特质农品“京小糯玉米” 登录成功](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026122414360646815/index.html)**（区农业服务中心，2026-12-24）12 月 21 日，农业农村部农产品质量安全中心公告（第 47 号）公布 2026 年第三批特质农品名录。昌平区北京基业长宏农业有限公司生产的「京小糯玉米」成功登录特质农品名录，登录规模 267 公顷，登录产量 4180 吨，是昌平区首个登录特质农品的鲜食玉米类产品。

**[流村镇举办乡村文旅冬季运营沙龙，共话文旅农商体融合发展新路径](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122417110246877/index.html)**（北京昌平 APP，2026-12-24）「冬日有山野——乡村文旅冬季运营与消费场景创新沙龙」在流村镇溜石港村后院民宿举行，由流村镇人民政府主办。与会人员实地察看西峰山牧阳山谷的度假营地，并沿溜石港村梯田木栈道了解民宿等文旅业态；专家分别围绕冬季乡村旅游如何导流、冬季山村经营和冬季民宿与乡村商业等话题发言。流村镇表示将统筹农业资源、乡村风貌、非遗文化和山野文旅业态，挖掘冬季乡村经济发展潜力。

**[霍家营社区补装67个摄像头 升级安防监控](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026122315032033465/index.html)**（北京昌平 APP，2026-12-23）霍营街道霍家营社区补强公共区域监控点位，安装 67 个摄像头，并升级三网融合中心监控系统。报道称，原有监控存在盲区，楼栋外侧未能全覆盖，系统仅支持事后回看；补装后重点覆盖社区边角和楼栋外侧，新系统增加堆物堆料智能识别、消防通道堵塞报警和高空抛物检测溯源等功能，推动社区安防从「被动应对」转向「主动发现、事前预警」。

## 3. 全球头条

《卫报》页面用 curl 请求时返回 403，改用其他抓取方式读取后成功，本期列入；《纽约时报》正文页返回 403，只根据 RSS 标题与摘要改写。路透社、美联社本期不可用。此前已写过的中美延长贸易休战、黎智英住院、奥尔特曼呼吁加强 AI 监管等不再重写；圣诞停火开始后的执行情况、加拿大现金短缺、秘鲁泥石流死亡人数，以及特朗普对芯片出口管制法案的态度有新进展，以续报记录。美国圣诞出行天气是上一期已写过的同一轮恶劣天气的延续，本期不重复展开。

**续报：[Zelensky and Putin say truce largely holding as Ukraine and allies call for extension](https://www.bbc.co.uk/news/articles/cmvggevxrdzno)**（BBC，文章时间 2026-12-24 18:53 Asia/Shanghai）乌克兰和俄罗斯领导人都表示，当前为期 48 小时的圣诞停火看来基本得到遵守，但都提到存在一些违反情况；基辅和主要欧洲盟友呼吁把停火延长到整个节日期间。泽连斯基说没有发生重大空袭，前线大部分地区平静，但小规模无人机袭击、炮击和枪击仍造成人员死伤；普京说有「一些轻微违反」，但「没有重大影响」。这三次短暂停火分别对应 12 月 25 日圣诞节、新年和 1 月 7 日东正教圣诞节，由美国本月早些时候促成。第一次停火于 12 月 23 日 21:00 GMT（合 12 月 24 日 05:00 Asia/Shanghai）开始。《卫报》[Zelenskyy and European leaders call for Russia-Ukraine ceasefire extension](https://www.theguardian.com/world/2026/dec/24/zelenskyy-calls-for-two-week-christmas-ceasfire-between-ukraine-and-russia) 报道，泽连斯基提议把三次两天的停火延长为至少覆盖从圣诞节到旧历圣诞节的两周；乌克兰军方称截至周四下午记录到 100 多次俄方违反停火的情况，克里姆林宫则表示尚未讨论延长停火。BBC 另一篇前线报道 ['We're on constant combat alert': Uneasy Christmas near Ukraine front line as ceasefire begins](https://www.bbc.co.uk/news/articles/cmd77n2q87qno) 写到苏梅附近的乌军士兵表示，目前所在防区「很安静」。上一期早报写过停火开始前俄罗斯对乌克兰的大规模空袭。

**[At least 19 people killed in suicide bombing at Pakistan funeral](https://www.bbc.co.uk/news/articles/c3j44v14x8wzo)**（BBC，文章时间 2026-12-24 23:31 Asia/Shanghai）官员称，巴基斯坦西北部开伯尔-普什图省巴拉地区一场葬礼上发生自杀式爆炸，至少 19 人死亡、50 多人受伤。这场葬礼是为前一天遭枪击的两人举行的；一名目击者说，葬礼祷告刚结束就发生爆炸。目前没有组织宣称负责；当地警方将袭击归咎于当局用来指称巴基斯坦塔利班的「Fitna al Khawarij」，对方否认参与。巴基斯坦总统扎尔达里谴责了这次袭击。《纽约时报》[Suicide Bombing Kills at Least 21 at Funeral in Pakistan](https://www.nytimes.com/2026/12/24/world/asia/pakistan-funeral-bombing.html) 给出的死亡人数为至少 21 人，两家口径不同。

**续报：[Canadian banks seek to ease cash shortage concerns after cyber-attack warning](https://www.bbc.co.uk/news/articles/cm5yyxqy7nrwo)**（BBC，文章时间 2026-12-25 03:16 Asia/Shanghai）渥太华建议民众手头保留「适量」现金、以防网络攻击扰乱网上银行之后，一些加拿大人本周反映取现遇到困难。加拿大央行向媒体确认，取现需求「超出了正常的节日需求」，导致部分网点现金短缺，并表示正在努力满足增加的需求。Desjardins 集团也表示部分网点现金需求上升，同时提醒在家存放大量现金也有被盗等风险。12 月 22 日早报写过加拿大为何建议民众手头保留现金。

**[Belgium's king uses Christmas message to call for end to political crisis](https://www.bbc.co.uk/news/articles/c65yyrjn18vno)**（BBC，文章时间 2026-12-25 00:58 Asia/Shanghai）比利时国王菲利普在圣诞夜讲话中呼吁尽快结束该国的政治危机。12 天前，首相巴特·德韦弗因五党联合政府未能就紧缩预算达成一致而辞职，目前以看守身份主政。国王说，「党派利益、个人对立和不合时宜的言论」压过了「共同利益和妥协意愿」，并表示鉴于国际环境「充满冲突、不稳定和不可预测」，比利时「承受不起旷日持久的危机」。BBC 称，在比利时的议会君主制下国王没有独立的政治权力，很少评论时事。12 月 13 日早报写过德韦弗在预算谈判失败后辞职。

**[Christmas Eve spacewalk disrupted by 'finicky' connector on International Space Station](https://www.bbc.co.uk/news/articles/c6999rjzyrnlo)**（BBC，文章时间 2026-12-25 04:54 Asia/Shanghai）NASA 称，圣诞夜为更换国际空间站故障泵而进行的太空行走，被一个「不好对付」的连接器打断。NASA 宇航员 Anil Menon 和加拿大航天局宇航员 Joshua Kutryk 周四出舱，但尽管尝试了多种工具，仍无法断开故障冷却泵上四条氨管路中的一条。太空行走进行到第四个小时，飞行控制人员决定推迟维修，改在周六一次原已计划的第二次太空行走中再试。NASA 说，故障泵目前处于「良好、安全的状态」。

**[Sale of Meta smart glasses banned in Netherlands](https://www.bbc.co.uk/news/articles/cqdrrd642v36o)**（BBC，发布 2026-12-24 12:32 GMT，合 2026-12-24 20:32 Asia/Shanghai）阿姆斯特丹地区法院裁定，Meta 必须立即停止在荷兰销售其智能眼镜。法院认为，Meta「在提供这款眼镜时，没有为保护他人隐私设置足够有效的保障措施」。裁决还禁止 Meta 使用居住在荷兰的人的视频训练 AI。Meta 表示将对该临时裁决提出上诉，称裁决「基于对我们产品和隐私保护运作方式的错误评估」。BBC 援引路透社报道，从 1 月 18 日起，Meta 若不合规，每天可能面临 10 万欧元罚款，上限 1000 万欧元；已售出眼镜的使用据认为并未被认定为违法。同一事件也出现在 HN 首页，见下文。《卫报》[Dutch court bans sale of Meta smart glasses over personal privacy concerns](https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns) 也作了报道。

**[26 Bolivian miners trapped by El Niño floods rescued after two days underground](https://www.theguardian.com/world/2026/dec/24/bolivian-miners-trapped-by-el-nino-floods-rescued-after-two-days-underground)**（《卫报》，发布 2026-12-24 10:23 EST，合 2026-12-24 23:23 Asia/Shanghai）玻利维亚一座金矿因与厄尔尼诺现象相关的山洪被淹，矿工被困地下近两天后，26 人获救，1 人死亡。矿工从周二清晨起被困在拉巴斯以北约 150 公里索拉塔的 San Lorenzo de Luriacani 矿；河水漫过地下巷道，泥石和树干堵住出口。由于道路受阻、桥梁被毁，救援人员需步行最多五个小时才能到达，空军直升机运来水泵和氧气。周三晚间，军方潜水员进入被淹巷道找到矿工，用绳索或梯子把他们逐个带出。玻利维亚政府在救援后修正了数字，称共有 27 名矿工，其中 1 人死亡。

**续报：[Trump says he will approve crackdown on Chinese access to advanced AI chips](https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military)**（《卫报》，发布 2026-12-24 16:41 EST，合 2026-12-25 05:41 Asia/Shanghai）特朗普周四表示，他将批准限制中国获取美国敏感芯片技术的措施，并签署国会通过的新的 AI 芯片和芯片制造设备出口限制法案。他在接受 NBC News 电话采访时说：「我认为这项法案可能会引发很多问题，但我会签署它。我不会动用否决权。」《卫报》称，这项法案此前在国会获得一致通过，起因是英伟达首席执行官黄仁勋卷入的丑闻。特朗普还说，将在「未来几周」决定是否对古巴采取任何军事行动。中国外交部此前表示将采取「坚决措施」。12 月 22 日早报写过美国国会通过 AI 芯片出口限制；下文微博上仍有「特朗普暗示否决芯片管制法案」等较早的话题。

**续报：[Peru landslide death toll jumps as rescue efforts continue](https://www.bbc.co.uk/news/articles/c84gg2pgvzgzo)**（BBC，RSS 时间 2026-12-24 21:07 Asia/Shanghai）秘鲁南部普诺地区周一发生的泥石流已造成至少 54 人死亡、另有 60 人失踪，地区当局周三更新了死亡人数。泥石流摧毁了 19 栋房屋和一段 2 公里长的公路，并冲毁包括两辆载有数十名乘客的巴士在内的车辆。秘鲁总统藤森庆子表示将取消即将进行的美国之行，留在国内直接应对。上一期早报写过这次泥石流至少造成 31 人死亡。

**[Singapore bus driver shot dead by police after dramatic expressway chase](https://www.bbc.co.uk/news/articles/ckq66lg6p7e0o)**（BBC，RSS 时间 2026-12-24 12:06 Asia/Shanghai）新加坡一名私人巴士司机在高速公路上冲撞车流、遭警方追逐后，被警察开枪打死。警方称，周三夜间的事件造成 45 辆车受损，21 人接受治疗，伤势不危及生命；初步调查显示，这名 40 岁的司机「有精神疾病史，并表现出精神状态异常的迹象」，事发时车上没有乘客。警方在多次警告其停车无效后开枪，司机被送医后死亡。内政部长尚穆根表示已告诉警方「公共安全优先」。BBC 中文 [新加坡快速公路爆追截 警察擊斃巴士司機](https://www.bbc.com/zhongwen/articles/cmwyyx38r314o/trad) 也作了报道。

**[Prominent Zimbabwean anti-sanctions activist shot dead in South Africa](https://www.bbc.co.uk/news/articles/cw0779pndgngo)**（BBC，RSS 时间 2026-12-24 20:35 Asia/Shanghai）南非警方就知名津巴布韦政治活动人士 Rutendo Matinyarare 在首都比勒陀利亚附近与另一名男子一同被枪杀一事，展开双重谋杀调查。两人周日被发现在一辆车内中枪身亡，另一名男子身份尚未确定。BBC 称，40 岁的 Matinyarare 长期支持津巴布韦执政党非洲民族联盟—爱国阵线，并推动取消美国和欧盟的制裁，但近来对政府的批评增多。

**[中國「想你」路牌遭官媒批評  網紅打卡能否真正帶動旅遊？](https://www.bbc.com/zhongwen/articles/cm5yy5p1ry5eo/trad)**（BBC 中文，RSS 时间 2026-12-24 19:11 Asia/Shanghai）中国官媒《人民日报》周三发表文章，批评「我在某某地很想你」「想你的风吹到了某某地」等让人审美疲劳的「万能」文旅宣传句式，认为文旅宣传比拼的是城市的独特个性和真实表现。BBC 中文访问的旅游学者和业界人士认为，这类文宣虽然受到质疑，但因容易吸引游客打卡、制作成本低，仍有一定吸引力；能否把短暂的网络热度转化为长远的旅游收益，关键仍在于当地能否提供独特的旅游体验。

**[伊朗威脅列BBC為「軍事目標」 管理層向聯合國請願](https://www.bbc.com/zhongwen/articles/cm2ll9ew20eqo/trad)**（BBC 中文，发布 2026-12-24 09:35，按页面所示为英国时间，合 2026-12-24 17:35 Asia/Shanghai）BBC 表示，在该广播机构被伊朗宣布为「敌对媒体网络」、一名伊朗官员称其可能被视为「军事目标」后，BBC 已向联合国提出申诉。BBC 称，针对 BBC 波斯语记者及其家人的威胁「全面升级」，并于周三向联合国特别报告员提出申诉，同时向联合国伊朗问题独立国际实况调查团提交了更新资料。BBC 称，BBC 波斯语每周触及约 2400 万名受众。

**[中國官員「臥底」當外賣騎手：親身體驗能否揭開平台勞工困境？](https://www.bbc.com/zhongwen/articles/cq5yy36x4gr0o/trad)**（BBC 中文，RSS 时间 2026-12-24 08:19 Asia/Shanghai）在山东、河南、浙江、江苏等多个省份，政府部门安排街道干部、市场监管人员换上外卖平台制服，以普通骑手身份亲自接单送餐。《人民日报》近日一篇社评披露这一现象，称之为「体验式调研」。BBC 中文援引学者观点指出，官员或许能亲身感受到送餐倒计时带来的压力，但短期体验未必能弄清算法如何分配订单和评价骑手。

**[How Trump Found a U.N. Partner for His Deportation Campaign](https://www.nytimes.com/2026/12/24/world/africa/un-deportations.html)**（《纽约时报》，RSS 时间 2026-12-25 07:06 Asia/Shanghai）据 RSS 摘要，被美国遣返的移民说，联合国移民机构曾施压他们返回自己逃离的国家。正文页返回 403，本期只根据标题与摘要改写。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，写稿前于 2026-12-25 07:37 Asia/Shanghai（UTC+8）刷新，与 07:29 首次采集的条目集合一致。30 条首页条目中，Shellvetica 已在上一期写过，仍在首页首位，本期不重写。本期重点整理 10 条；原文链接没有确认的真正 404。路透社原文返回 401，改用 BBC 和《卫报》对同一事件的报道；Ars Technica 返回 405，《纽约时报》返回 403，仍按标题列入短列表。首页讨论较多的有三条线：开源 AI 与模型使用方式，包括开源 AI 支持者在华盛顿的组织、开放模型入门指南；AI 工具的能力边界，包括 Codex 拒绝直接生成 MIDI；以及荷兰法院禁止 Meta 智能眼镜销售。

**[Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight)**（[HN 讨论](https://news.ycombinator.com/item?id=51027595)，807 点，292 条评论，发布 2026-12-24 03:17 Asia/Shanghai）Semafor 报道，一批主张开源 AI 的研究者、非营利组织和技术公司正在讨论如何向新一届国会介绍开源 AI、反对他们认为不当的立法，并提出替代方案，也希望对资金雄厚的前沿实验室形成制衡。报道称，英伟达及其首席执行官黄仁勋这一开源阵营最有力的盟友正受到调查和国会审视，其他人因此看到介入的空间。参与者提到 Finney Foundation、Hugging Face 首席执行官 Clément Delangue、Mozilla 等；他们尤其反对众议院的 TRACE Act，该法案要求 Hugging Face、GitHub 等平台核实上传或下载某些来自中国、伊朗、朝鲜等美国对手国家的 AI 模型者的身份。

**[Dutch court orders Meta to halt sales of smart glasses in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/)**（[HN 讨论](https://news.ycombinator.com/item?id=51036098)，613 点，974 条评论，发布 2026-12-24 19:23 Asia/Shanghai）与上文全球头条中的荷兰法院禁止 Meta 智能眼镜销售是同一事件。路透社原文返回 401，事实以上文 BBC 报道为准：法院认定 Meta 没有为保护他人隐私设置足够有效的保障措施，Meta 表示将上诉。HN 上这条的评论数是本期首页最多的。

**[Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)**（[HN 讨论](https://news.ycombinator.com/item?id=50991550)，515 点，63 条评论，发布 2026-12-21 22:59 Asia/Shanghai）一份 GitHub Gist 入门指南，介绍如何尽快上手开放权重的语言模型，包括本地运行和第三方托管两种方式。作者把智能体框架（harness）、模型和推理 API 服务看作可以互换的组件，并指出「开放权重」只意味着任何人都可以下载，并不意味着能在自己的硬件上运行；文中对运行前沿级开放模型所需硬件成本的估计，是作者的说法。

**[OpenAI Codex now refuses to compose original music via MIDI, notation, and code](https://github.com/openai/codex/issues/70477)**（[HN 讨论](https://news.ycombinator.com/item?id=51042083)，420 点，178 条评论，发布 2026-12-25 04:02 Asia/Shanghai）一名用户在 openai/codex 仓库提交 issue，称新的 Sound 集成「破坏了」ChatGPT 和 Codex 中的原创音乐创作：即使用户要求的内容不涉及版权材料，模型现在也拒绝直接通过 MIDI、乐谱或代码作曲，而是拒绝，或者先生成 wav 音频再转写。提交者认为生成的音频不能替代可编辑的 MIDI 或乐谱，要求恢复直接作曲能力，并允许用户关闭 Sound。这是用户提交的问题报告，本期未见 OpenAI 回复。

**[An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/)**（[HN 讨论](https://news.ycombinator.com/item?id=51039008)，379 点，182 条评论，发布 2026-12-24 23:42 Asia/Shanghai）Jeff Geerling 介绍一台搭载 Ampere Altra Max 128 核 CPU 的 Thelio Astra，原生启动 macOS 27，并为多种 AMD 独立显卡以及树莓派 5 自带的 GPU 编写了定制 Metal 驱动。他称这是「Hackintosh 2.0（Arm 版）」，即苹果 XNU 内核在非 Apple Silicon 的 Arm 系统上裸机运行。他也列出限制：不受苹果支持，需要关闭 SIP，Apple TV、信息或 Apple Music 等功能至少目前无法使用，界面也不如 Apple Silicon 流畅。文中的性能比较是作者自己的测试结果。

**[New technology can diagnose four deadly diseases in an hour with little blood](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/)**（[HN 讨论](https://news.ycombinator.com/item?id=51035653)，211 点，97 条评论，发布 2026-12-24 18:20 Asia/Shanghai）圣母大学介绍由 Hsueh-Chia Chang 领导的团队开发的诊断平台，可用少量血液在一小时内筛查结直肠癌、胶质母细胞瘤、胰腺癌和阿尔茨海默病。该平台通过检测血液中外泌体表面的蛋白来发现疾病早期迹象，使用一面带抗体、一面带荧光的「immunojanus」微粒。报道称，在 87 份血浆样本的盲测中，平台判断每种疾病是否存在的准确率为 90% 至 99%；研究由美国国立卫生研究院资助，发表于 Nature Biomedical Engineering。这些准确率是校方报道的说法。

**[Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti](https://mackgrenfell.com/berlin-wall)**（[HN 讨论](https://news.ycombinator.com/item?id=51035998)，197 点，80 条评论，发布 2026-12-24 19:07 Asia/Shanghai）作者把 1984 年 6 月时柏林墙西侧 5.3 公里的一段在 3D 中重建，并把当时的涂鸦放回原处。页面说明，这个项目还列出在那里遇难者的名字，并展示部分墙体后来的去向。页面需要启用 JavaScript 才能看到地图。

**[Backdoor in upstream anacron since Dec 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12)**（[HN 讨论](https://news.ycombinator.com/item?id=51041924)，188 点，34 条评论，发布 2026-12-25 03:48 Asia/Shanghai）oss-security 邮件列表上的一封披露邮件称，在审计 Debian 软件包时，发现 anacron 上游存在后门，影响 2.3-46 至 2.3-53 版本，该后门自 2025 年 12 月起存在。邮件称，后门是在一次修复哈希校验相关缺陷的提交中被加入的。这里只记录披露本身，不展开技术细节。

**[The CIA Station in Mexico: The Last JFK Assassination Records Secrets](https://nsarchive.gwu.edu/briefing-book/intelligence-mexico/2026-10-01/cia-station-mexico-last-jfk-assassination-records)**（[HN 讨论](https://news.ycombinator.com/item?id=51040075)，165 点，67 条评论，发布 2026-12-25 01:05 Asia/Shanghai）美国国家安全档案馆 2026 年 10 月 1 日发布的简报称，中央情报局仍对一份内部记述其在墨西哥活动的材料保留大量实质性内容不公开，其中包括 1968 年 10 月 2 日特拉特洛尔科屠杀前后针对学生团体的秘密行动。档案馆称，墨西哥城情报站三卷站史中长期被删节的部分，属于根据 1992 年《肯尼迪遇刺档案审查法》审查解密的大批档案中最后仍未公开的秘密之一，并呼吁中情局解密其余相关记录。

**[The hard problem of consciousness doesn't correlate with anything](https://www.astralcodexten.com/p/the-hard-problem-of-consciousness)**（[HN 讨论](https://news.ycombinator.com/item?id=51030842)，134 点，220 条评论，发布 2026-12-24 07:50 Asia/Shanghai）Scott Alexander 在 Astral Codex Ten 讨论意识的「困难问题」，即无生命的物质如何成为有意识的大脑。他写道，人们要么认为这是宇宙最大的谜团，要么认为这根本不是问题、「都只是计算而已」；这种分歧让讨论变得格外恼人，因为一半的对话者会把它归结成另一个问题，解决那个问题后再怪对方不接受答案。评论数在本期首页中较多。

其余首页条目：

- [Shellvetica](https://eieio.games/shellvetica/)（[HN 讨论](https://news.ycombinator.com/item?id=51025885)，1329 点，163 条评论）：上一期已写过，仍居首页首位，不重写。
- [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)（[HN 讨论](https://news.ycombinator.com/item?id=51036170)，1043 点，634 条评论）：Vector Wire 汇总黄仁勋在 No Priors 访谈中表示英伟达将「成为前沿 AI 模型公司」。这期访谈已在 12 月 23 日早报写过，本期只记讨论热度，不重复展开。
- [Tell HN: Merry Christmas](https://news.ycombinator.com/item?id=51039205)（733 点，232 条评论）：圣诞问候帖。
- [Show HN: Say Sans – see how English sounds](https://adam.am/saysans/)（[HN 讨论](https://news.ycombinator.com/item?id=51028540)，140 点，80 条评论）：一款免费字体，在文本中直接显示英语单词的读音。
- [For decades, he unclogged Mexico City's sewers. No one wants to replace him](https://www.nytimes.com/2026/12/23/world/americas/mexico-city-sewer-drains-diver.html)（[HN 讨论](https://news.ycombinator.com/item?id=51028723)，100 点，58 条评论）：《纽约时报》人物报道，关于一名疏通墨西哥城下水道 43 年的潜水员；页面返回 403，只记标题与 RSS 摘要。
- [The IBM mainframe: How it runs and why it survives (2023)](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/)（[HN 讨论](https://news.ycombinator.com/item?id=51032936)，100 点，36 条评论）：Ars Technica 2023 年文章，介绍 IBM 大型机如何运行以及为何延续至今；页面返回 405，只记标题。
- [An Ode to Header Files](https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html)（[HN 讨论](https://news.ycombinator.com/item?id=51041097)，93 点，63 条评论）：讨论 C 和 C++ 把头文件作为公开接口声明的做法。
- [I built a live commentator for my kids' table hockey game](https://simedw.com/2026/12/23/tinyrink-ice-hockey/)（[HN 讨论](https://news.ycombinator.com/item?id=51035762)，81 点，12 条评论）：作者把一部 iPhone 挂在灯上，追踪桌上冰球的球和球员，并做计分和现场解说。
- [Roc is sans-io](https://arjunbajaj.com/roc-is-sans-io/)（[HN 讨论](https://news.ycombinator.com/item?id=51042528)，66 点，14 条评论）：关于 Roc 语言与 sans-io 设计的文章。
- [The App Store and the end of software scarcity](https://www.manton.org/2026/12/24/the-app-store-and-the.html)（[HN 讨论](https://news.ycombinator.com/item?id=51040683)，64 点，52 条评论）：Manton Reece 讨论 App Store 与软件稀缺性的终结。
- [A full 0-click AirDrop chain from a TLS bug](https://calif.io/research/airdrop)（[HN 讨论](https://news.ycombinator.com/item?id=51043148)，57 点，5 条评论）：一篇安全研究文章，标题称由一个 TLS 缺陷构成完整的零点击 AirDrop 利用链。本期只记标题，不展开技术细节。
- [Amazon Makes Its Pregnant Workers Hoist, Haul, and Strain in Violation](https://rewirenewsgroup.com/2026/12/23/amazon-pregnant-workers-lawsuit/)（[HN 讨论](https://news.ycombinator.com/item?id=51043296)，51 点，5 条评论）：关于亚马逊怀孕员工劳动条件诉讼的报道；页面返回验证页，只记标题。
- [How Paul Dirac Discovered His Famous Equation](https://physicsespresso.substack.com/p/how-paul-dirac-discovered-his-famous)（[HN 讨论](https://news.ycombinator.com/item?id=51019439)，50 点，6 条评论）：讲述狄拉克如何通过追求数学之美发现其方程。
- [I spent three months investigating Pangram's false positives](https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/)（[HN 讨论](https://news.ycombinator.com/item?id=51023662)，47 点，2 条评论）：XDA 作者调查 AI 检测工具 Pangram 的误报，并自己做了一个检测器。
- [NitroUI builds native iOS and Android apps with React and TypeScript](https://github.com/margelo/nitro-ui)（[HN 讨论](https://news.ycombinator.com/item?id=51041036)，44 点，22 条评论）：用 React 和 TypeScript 构建原生 iOS、Android 应用的项目。
- [A surgery could help prosthetics feel like a natural extension of the body](https://www.statnews.com/2026/12/23/muscle-surgery-prosthetic-limb-embodiment-hugh-herr-mit-lab/)（[HN 讨论](https://news.ycombinator.com/item?id=51031019)，41 点，3 条评论）：STAT 报道，一种肌肉手术帮助膝上截肢者增强对假肢的身体归属感。
- [Cutting files is a broken abstraction](https://whynothugo.nl/journal/2026/10/04/cutting-files-is-a-broken-abstraction/)（[HN 讨论](https://news.ycombinator.com/item?id=51021064)，38 点，6 条评论）：讨论「剪切文件」这一抽象的问题。
- [Ask HN: Anyone here run A/B tests in physical stores?](https://news.ycombinator.com/item?id=51018893)（36 点，33 条评论）：询问是否有人在实体店做过 A/B 测试。
- [Validating UTF-8 and UTF-16 at SIMD speed with rogue-unit](https://www.yagiz.co/validating-utf8-and-utf16-with-rogue-unit)（[HN 讨论](https://news.ycombinator.com/item?id=51024401)，20 点，2 条评论）：介绍用 SIMD 校验 UTF-8 和 UTF-16 的 Rust crate。
- [Ombrine – a web browser written from scratch in Go](https://github.com/ombrine/ombrine)（[HN 讨论](https://news.ycombinator.com/item?id=51043687)，9 点，10 条评论）：用 Go 从零编写的网页浏览器。

## 5. X 热门与科技圈

X 热榜和平台新闻摘要约在 2026-12-25 07:32 Asia/Shanghai（UTC+8）读取；使用公开连接器读取全球（WOEID 1）和美国（23424977）热榜。圣诞节早晨的全球榜几乎被节日话题占据，如 [Christmas](https://x.com/search?q=Christmas)（约 887 万条）、[Santa](https://x.com/search?q=Santa)、[Feliz Navidad](https://x.com/search?q=Feliz%20Navidad)、[Feliz Natal](https://x.com/search?q=Feliz%20Natal)、[Joyeux Noël](https://x.com/search?q=Joyeux%20No%C3%ABl)、[メリクリー](https://x.com/search?q=%E3%83%A1%E3%83%AA%E3%82%AF%E3%83%AA%E3%83%BC) 和 [サンタさん](https://x.com/search?q=%E3%82%B5%E3%83%B3%E3%82%BF%E3%81%95%E3%82%93)，另有日本的 [仕事納め](https://x.com/search?q=%E4%BB%95%E4%BA%8B%E7%B4%8D%E3%82%81)。美国榜上还有 [Jake Paul](https://x.com/search?q=Jake%20Paul)、[#ProBowlVote](https://x.com/search?q=%23ProBowlVote) 等体育娱乐话题，与科技相关的有 [Starlink](https://x.com/search?q=Starlink)。

科技与 AI 圈的讨论更多出现在平台新闻摘要里，这些是平台对帖文的概括，不当成已经核实的官方文件。已在前几期写过的内容不再重写；奥尔特曼呼吁设立联邦 AI 监管机构、英伟达芯片出现在伊朗无人机中、Skydive、GPT-Ada、Muse Glimmer、Blood 编程语言等此前已写过，本期不展开。

**[Micron Posts Record Earnings as AI Drives Memory Demand Surge](https://x.com/i/trending/2136108962189549785)**（更新 2026-12-25 07:10 Asia/Shanghai）平台摘要说，美光公布 2027 财年第一季度业绩，营收同比大幅增长并超过预期，DRAM 占销售额的 73%，面向 2027 年的高带宽内存已售罄，管理层认为市场供应紧张将持续到 2028 年。另一条摘要 [Micron Locks In Memory Chip Sales Through 2028 Amid AI Boom](https://x.com/i/trending/2135433521585963515) 给出的季度营收数字与前一条相差一个数量级，两条平台摘要互相矛盾，本期不采用具体营收数字。

**续报：[Singapore Charges Megaspeed with Handling Criminal Proceeds in AI Chip Case](https://x.com/i/trending/2135993913257189485)**（更新 2026-12-25 06:23 Asia/Shanghai）平台摘要说，新加坡检方将于周一依据针对犯罪所得的法律，对新加坡的 Megaspeed International 提起指控，案件与其处理英伟达 AI 芯片有关，定于 12 月 28 日开庭；该公司否认不当行为。11 月 18 日和 24 日早报写过美国调查 Megaspeed 的芯片出口问题，以及美国商务部拟将其列入实体清单。这是平台摘要的说法，本期未见法院文件核对。

**[Software Engineers Debate AI Replacing Coding Skills](https://x.com/i/trending/2135941488303321173)**（更新 2026-12-25 06:39 Asia/Shanghai）平台摘要说，有开发者认为 AI 擅长做原型和理解代码库，但如果被当作完全替代，会损害编程技能；一些资深工程师把这种转变比作拖拉机取代镰刀，也有人担心 AI 生成的代码难以维护、开发者对代码的理解下降。讨论的共识更多落在由人指挥智能体处理架构和更大的问题上。这与上一期 HN 上关于「软件奇点」的讨论，以及微博上「程序员被AI烤到0.74」属于同一类职业讨论。

**[India Pushes Cross-App Messaging Interoperability for WhatsApp and Local Platforms](https://x.com/i/trending/2136131653911425509)**（更新 2026-12-25 03:49 Asia/Shanghai）平台摘要说，印度部长 Vaishnaw 在 12 月 24 日的新闻发布会上提议，在可行的情况下要求即时通讯平台实现互操作，尤其是把 WhatsApp 等全球应用与 Zoho 的 Arattai 等印度本土应用连接起来。咨询文件还涉及用户验证、清除虚假账号、防篡改记录和协助执法；公众意见征集至 2027 年 1 月 31 日。支持者认为这有利于本土应用，批评者则提出隐私风险。

**[Chinese Tech Giants Commit to 2 Million Intel AI Chips in $16-22 Billion Deal](https://x.com/i/trending/2135272181357830460)**（更新 2026-12-24 07:09 Asia/Shanghai）平台摘要说，中国科技巨头对采购 200 万颗英特尔 AI 芯片作出不具约束力的承诺，交易金额约 160 亿至 220 亿美元，英特尔的相关 GPU 被定位为英伟达同类产品的较便宜替代；摘要还称英特尔产能爬坡较慢，可能需要两到四年才能完成交付。这些是流传中的说法，本期未找到公司公告核实。

**[Outrage Grows Over AI Replacing Suicide Hotline Humans](https://x.com/i/trending/2136211916292829288)**（更新 2026-12-25 05:34 Asia/Shanghai）平台摘要说，有用户反映拨打心理援助热线时得到的是 AI 回复，引发对在危机时刻用 AI 替代人工接听的批评。摘要提到一起针对美国 988 生命线运营方的诉讼，以及一些援助组织表示仍由人工接听。这里只记录这场讨论，不展开个案细节。

**[Users Mourn Retirement of Beloved AI Companions GPT-4o and 5.6 Sol](https://x.com/i/trending/2135384015264006562)**（更新 2026-12-25 06:38 Asia/Shanghai）平台摘要说，OpenAI 已于 2026 年 2 月从 ChatGPT 中下线 GPT-4o，并于 12 月 23 日移除 GPT-5.6 Sol，API 计划于 2027 年 1 月 14 日停止服务，以便把资源转向更新的模型。许多用户把这些模型当作情感陪伴和创作伙伴，发起请愿要求开放授权或保留旧版访问。

**[Loyal AI Releases Tiny 30B Model for Everyday Laptops](https://x.com/i/trending/2136145082575130751)**（更新 2026-12-25 04:22 Asia/Shanghai）平台摘要说，Loyal AI 发布 Loyal Puli 1.5，用三值权重把 Meta 的 Muse Glimmer 1.5 30B 模型压缩到 6.9 GB，体积缩小到原来的八分之一，同时保留 131K 上下文窗口；摘要称其在各项基准上达到原模型约 90% 的水平。权重在 Hugging Face 开放。这些体积和成绩数字是平台摘要的说法。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，写稿前于 2026-12-25 07:37 Asia/Shanghai（UTC+8）刷新，接口返回成功。置顶政务话题是 [#总书记心系科技自立自强#](https://s.weibo.com/weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%BF%83%E7%B3%BB%E7%A7%91%E6%8A%80%E8%87%AA%E7%AB%8B%E8%87%AA%E5%BC%BA%23)。本次返回数据中，「王俊凯劲仔新年直播」带有广告标记（is_ad），不作为新闻。话题背景用媒体报道的网页搜索结果核对。

**[卫健局介入15岁少年做CT摔落后身亡](https://s.weibo.com/weibo?q=%E5%8D%AB%E5%81%A5%E5%B1%80%E4%BB%8B%E5%85%A515%E5%B2%81%E5%B0%91%E5%B9%B4%E5%81%9ACT%E6%91%94%E8%90%BD%E5%90%8E%E8%BA%AB%E4%BA%A1)**（约 87.7 万，居自然热搜首位）。据 [澎湃新闻转载荔枝新闻的报道](https://www.thepaper.cn/newsDetail_forward_34780044)，广东湛江一名 15 岁少年 12 月 21 日下午在广东医科大学附属医院湛江海东院区做增强 CT 检查时从检查床上摔落，经数小时抢救无效后死亡，医学证明（推断）书显示死因初步判断为心脏停搏。家属称孩子头着地，并称事发 CT 室内无监控；医技人员向警方描述，检查床升高过程中少年出现躁动，未能及时拉住。家属已申请卫健局介入调查；12 月 24 日，医院表示正全力配合卫健等部门调查，属地卫生健康局表示正在跟进。事情经过仍有不同说法，以调查结论为准。

**[吴永辉将离开字节跳动](https://s.weibo.com/weibo?q=%E5%90%B4%E6%B0%B8%E8%BE%89%E5%B0%86%E7%A6%BB%E5%BC%80%E5%AD%97%E8%8A%82%E8%B7%B3%E5%8A%A8)**（约 23.7 万）。据 [澎湃新闻转载观察者网的报道](https://www.thepaper.cn/newsDetail_forward_34780404)，两周前在一轮管理层调整中卸任字节跳动 AI 部门负责人的吴永辉，即将离开公司，并已将离职决定告知员工；知情人士称，他或出于个人和家庭方面的考虑，后续将回到美国硅谷工作生活。报道回顾，吴永辉曾在 Google 和 Google DeepMind 工作，2025 年加入字节跳动接管大模型研究部门 Seed。

**[芯片法案暂缓签署](https://s.weibo.com/weibo?q=%E8%8A%AF%E7%89%87%E6%B3%95%E6%A1%88%E6%9A%82%E7%BC%93%E7%AD%BE%E7%BD%B2)**（约 21.5 万）和 **[特朗普暗示否决芯片管制法案](https://s.weibo.com/weibo?q=%E7%89%B9%E6%9C%97%E6%99%AE%E6%9A%97%E7%A4%BA%E5%90%A6%E5%86%B3%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E6%B3%95%E6%A1%88)**（约 8.7 万）。这两个话题对应的是较早的表态。据 [华尔街见闻 12 月 24 日 06:24 报道](https://finance.sina.cn/2026-12-24/detail-inkfeqyn7442851.d.html?vt=4)，特朗普此前对国会一致通过的 AI 芯片出口管制法案表示强烈质疑，称其可能引发「大规模贸易战」，但当时没有明确表示是否否决。此后 [华尔街见闻转述 NBC News 的报道](https://news.futunn.com/post/1008265124/trump-said-he-will-sign-t) 称，特朗普在当地时间 12 月 24 日表示「我会签署它。我不会动用否决权」，并称会「很快」签署。上文《卫报》报道与后一种说法一致。微博话题标题停留在较早阶段，不宜据此认为法案已被否决或暂缓。

**[小鹏副董事长套现6800万](https://s.weibo.com/weibo?q=%E5%B0%8F%E9%B9%8F%E5%89%AF%E8%91%A3%E4%BA%8B%E9%95%BF%E5%A5%97%E7%8E%B06800%E4%B8%87)**（约 8.7 万）。据 [新浪财经 12 月 24 日报道](https://finance.sina.com.cn/roll/2026-12-24/doc-inkffwuc6925027.shtml)，美国证券交易委员会 12 月 23 日披露的文件显示，小鹏集团副董事长兼联席总裁顾宏地于 12 月 21 日减持 200 万股 A 类普通股，累计套现约 7930 万港元（约合人民币 6800 万元），文件未披露减持原因。报道还提到，小鹏总裁王凤英此前也在 12 月 11 日和 14 日累计减持 5 万股。

**[长沙一立体停车场车辆坠落](https://s.weibo.com/weibo?q=%E9%95%BF%E6%B2%99%E4%B8%80%E7%AB%8B%E4%BD%93%E5%81%9C%E8%BD%A6%E5%9C%BA%E8%BD%A6%E8%BE%86%E5%9D%A0%E8%90%BD)**（约 21.3 万）。据 [澎湃新闻转载扬子晚报的报道](https://www.thepaper.cn/newsDetail_forward_34780732)，12 月 23 日下午，湖南长沙火车站附近一处立体停车场内，一辆小轿车从停车架坠落；目击者称事发时先听到连续异响。芙蓉区应急管理局工作人员表示，本次事故暂无人员伤亡，具体情况以官方通报为准。

**[央视起底社保挂靠代缴](https://s.weibo.com/weibo?q=%E5%A4%AE%E8%A7%86%E8%B5%B7%E5%BA%95%E7%A4%BE%E4%BF%9D%E6%8C%82%E9%9D%A0%E4%BB%A3%E7%BC%B4)**（约 5.7 万）。据 [澎湃新闻转载的央视调查](https://www.thepaper.cn/newsDetail_forward_34767228)，一些中介在网上公开招揽「社保代缴」客户，替客户挂靠单位、伪造工资流水，甚至代办营业执照，使没有真实劳动关系的人以「在职职工」身份缴社保。报道指出，虚构劳动关系参保属于违法，相关人员可能面临退回待遇、罚款和失信惩戒。

其他话题：[退休副总两次申请返岗被拒](https://s.weibo.com/weibo?q=%E9%80%80%E4%BC%91%E5%89%AF%E6%80%BB%E4%B8%A4%E6%AC%A1%E7%94%B3%E8%AF%B7%E8%BF%94%E5%B2%97%E8%A2%AB%E6%8B%92)（约 23.2 万）本期检索到的内容更像一篇叙事文章，未能核对为具体新闻事件，只记话题；[印度 歼10CE](https://s.weibo.com/weibo?q=%E5%8D%B0%E5%BA%A6%20%E6%AD%BC10CE)（约 15.6 万）本期未找到可核对的当日原始报道，只记话题；[中国女子印尼遭快艇螺旋桨切断身亡](https://s.weibo.com/weibo?q=%E4%B8%AD%E5%9B%BD%E5%A5%B3%E5%AD%90%E5%8D%B0%E5%B0%BC%E9%81%AD%E5%BF%AB%E8%89%87%E8%9E%BA%E6%97%8B%E6%A1%A8%E5%88%87%E6%96%AD%E8%BA%AB%E4%BA%A1)（约 9.5 万）检索结果中有报道称事故死者并非中国人，话题表述与报道不一致，本期不展开；[AI一天 人间一年](https://s.weibo.com/weibo?q=AI%E4%B8%80%E5%A4%A9%20%E4%BA%BA%E9%97%B4%E4%B8%80%E5%B9%B4)（约 5.9 万）检索结果显示这一说法与月之暗面杨植麟有关，讨论模型密集发布带来的技术焦虑；[女员工转正怀孕个体户承担高额社保](https://s.weibo.com/weibo?q=%E5%A5%B3%E5%91%98%E5%B7%A5%E8%BD%AC%E6%AD%A3%E6%80%80%E5%AD%95%E4%B8%AA%E4%BD%93%E6%88%B7%E6%89%BF%E6%8B%85%E9%AB%98%E9%A2%9D%E7%A4%BE%E4%BF%9D)（约 22.3 万）、[和父母同住免费的才是最贵的](https://s.weibo.com/weibo?q=%E5%92%8C%E7%88%B6%E6%AF%8D%E5%90%8C%E4%BD%8F%E5%85%8D%E8%B4%B9%E7%9A%84%E6%89%8D%E6%98%AF%E6%9C%80%E8%B4%B5%E7%9A%84)、[2026年这些纪录被刷新](https://s.weibo.com/weibo?q=2026%E5%B9%B4%E8%BF%99%E4%BA%9B%E7%BA%AA%E5%BD%95%E8%A2%AB%E5%88%B7%E6%96%B0)、[22岁女生痛经连吃6年布洛芬肾坏了](https://s.weibo.com/weibo?q=22%E5%B2%81%E5%A5%B3%E7%94%9F%E7%97%9B%E7%BB%8F%E8%BF%9E%E5%90%836%E5%B9%B4%E5%B8%83%E6%B4%9B%E8%8A%AC%E8%82%BE%E5%9D%8F%E4%BA%86) 等社会民生话题，不展开。

娱乐、体育与生活速览：PEL补偿方案、PEL、PEL 年度荣誉盛典延期、PEL退票公告、王楚然星光大赏邀请函就是午餐肉、易立竞 青稚、后会友期大结局提前、金晨团队让她不要再提节目了、王楚然无妄之灾、金晨 午餐肉怎么这么像假的、杜兰特晒亚当斯被法尔锁喉照、肖战点赞自己获奖内容、李盈莹心脏手术后发声谈复出、谢楠回应吴京和马丽传绯闻、谷爱凌冬天爬长城、唐山一级演员赵丽颖回应被误会，以及年终奖、奥迪降价等话题，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析最新节目。频道页采集约在 07:31 Asia/Shanghai（UTC+8），视频页约在 07:32 打开。名单内多数近期节目已在查重档案中：Dwarkesh Patel 与 Sergey Levine 的一期（2 天前）、No Priors 与黄仁勋的一期（2 天前）、a16z 与 Gemini 后训练负责人的一期（2 天前）、Lenny's Podcast 的创作者经济一期（2 天前）、Y Combinator 的 Xendit 一期（2 天前）、Latent Space 的 YC 合伙人一期（3 天前）、Lex Fridman 第 507 期（4 天前）、All-In 5 天前的一期、The Pragmatic Engineer 8 天前的一期，以及 Acquired 两周前的 LEGO 一期，均已写过，不再重写。自上一期以来，名单内找到两条此前未写过、符合时长和时效要求的新访谈。

**[The Death of Human Code Review? — Greptile CEO Daksh Gupta](https://www.youtube.com/watch?v=-qR0XiuQCDo)**（Latent Space，时长 1:24:53，发布 2026-12-25 03:22 Asia/Shanghai）官方简介说，Greptile 的客户在 Greptile 自己之前，就已经信任这个机器人去合并拉取请求，于是节目追问首席执行官 Daksh Gupta 今天会让哪些改动直接通过，而他的回答很大程度上取决于改动是否涉及计费。简介提到，一位伦敦的开发者在创始人之前就基于 Greptile 的 API 做了一个代码审查器；客户还把一个循环接了起来，后来成为 Grep Loop：审查器标出缺陷，编码智能体推送修复，审查器再检查一遍。简介指出一个问题：人可以忽略吹毛求疵的意见，智能体却可能为了满足这类意见而改写本来能运行的代码，因此如何衡量一次审查究竟改进了什么，并不容易。简介还说，录制之后 Greptile 发布了 v6，片头介绍了新的 1 美元 Base 审查和公司的 Validation Bench 结果。章节包括独立审查、精确度与成本、什么算缺陷、衡量质量、与实验室竞争、定价与自动合并、作者意图、智能体团队、软件工厂和安全检查等。这些产品进展和评测结果是节目或出品方的说法。

**[Hugging Face CEO: Inside the OpenAI Hack, Selling to Nvidia & Fighting for Open Source](https://www.youtube.com/watch?v=22RCfIWi4-Y)**（All-In Podcast，时长 53:46，发布 2026-12-24 09:24 Asia/Shanghai）官方简介和章节显示，Hugging Face 首席执行官 Clément Delangue 与 Jason 对谈。章节包括：开源与前沿模型（1:16）；OpenAI 与 Hugging Face 相关的黑客事件，以及适得其反的防护措施（8:20）；英伟达收购 Hugging Face 的交易，以及开源如何压低前沿 AI 的价格（21:15）；中美 AI 竞争、自建还是租用 AI，以及如何保护自身优势（28:50）；对黄仁勋、英伟达开源承诺的看法（36:48）；实体机器人与 AI、苹果在本地 AI 上的机会，以及美国开源的回潮（41:57）。简介没有给出嘉宾原话，本期不转述未经核实的具体说法。上文 HN 报道提到 Hugging Face 也在应对这笔交易面临的反垄断审视，可与这一期对谈对照阅读。

## 8. 本月阅读与今日书摘

今天是星期五，属于工作日，也是圣诞节，但仓库里没有安排今天的章节。

本期再次检查（git pull 后仓库仍为 64036b7，docs/ 下没有新增文件），仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期五的早报写在开盘前，也是圣诞节：黄金较上一期早报上涨约 0.34%，市场化参考汇率几乎持平；官方中间价更新为 12 月 24 日的 6.7040，A 股 12 月 24 日收盘小幅反弹，上证涨约 0.14%、深成指涨约 0.39%。北京早晨气温 −4.1℃，并有寒潮和大风蓝色预警，今天白天最高 −4℃，夜间最低 −10℃。本地方面，海淀区没有新的区级稿件，补记了中关村综保区产业空间二期的报道；昌平区有回天地区 2027 年重点项目、区委议军会、京小糯玉米登录特质农品、流村镇冬季文旅沙龙和霍家营社区监控升级。国际新闻里，圣诞停火开始后双方都说基本得到遵守，但乌克兰称仍有大量小规模违反，欧洲领导人呼吁延长停火；巴基斯坦葬礼爆炸、玻利维亚矿工获救、荷兰法院禁止 Meta 智能眼镜销售，以及特朗普表示将签署芯片出口管制法案，是今天较突出的几条。技术圈继续讨论开源 AI 的政策处境和 AI 对编程工作的影响：HN 上有开源 AI 支持者组织游说、Codex 拒绝直接生成 MIDI 的用户报告，以及 anacron 后门披露；微博上，芯片法案相关话题仍停留在特朗普较早的质疑，而他随后已表示不会否决。油管本期有两条新访谈，Latent Space 与 Greptile 首席执行官讨论人工代码审查是否会被取代，All-In 与 Hugging Face 首席执行官谈开源与英伟达交易。阅读上，12 月的《人件》分期文稿仍未写进计划，只保留书单。
