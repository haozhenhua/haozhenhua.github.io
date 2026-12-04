---
layout: post
title: "早报 · 2026-12-05"
date: 2026-12-05 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-05 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/05/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 5 日（星期六）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:32 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:32，原文页约在 07:35；X 热榜与相关检索约在 07:34–07:36；油管频道页约在 07:32，节目页约在 07:35。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401；美联社经由 RSSHub 的源返回 403（Cloudflare 验证页），这三家本期不列入。《纽约时报》World RSS 可用，但正文页返回 403，相关条目只根据 RSS 标题与摘要改写。BBC 中文简体 RSS 地址重定向至繁体源，本期按该源整理，部分条目另打开了简体正文页。今天是星期六，证券市场休市，写稿时不存在当日开盘或收盘；人民币中间价采用 12 月 4 日（星期五）已公布的官方中间价，A 股采用 12 月 4 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期六，证券市场休市，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,795.15 美元/盎司 | 较上一期早报（2026-12-04 07:36:44 Asia/Shanghai (UTC+8)）+68.23（+1.83%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3795.149902，报价单位为美元/盎司；接口 updatedAt 为 2026-12-04T23:32:15Z（合 2026-12-05 07:32:15 Asia/Shanghai）。涨跌按上一期早报入库的同源读数 3,726.92 计算。 | 采集 2026-12-05 07:32:18 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7050 | 较上一发布日（2026-12-03）的 6.7052 下调 0.0002 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。今天是星期六，证券市场休市，本条为 12 月 4 日（星期五）已公布的中间价，不是对周末或下周一的预测。接口时间戳 tstext 为 2026-12-05 07:32:19。 | 采集 2026-12-05 07:32:19 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.673478 | 较上一期早报（2026-12-03 08:02:31 Asia/Shanghai (UTC+8)）−0.001506（−0.02%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Fri, 04 Dec 2026 00:02:32 +0000（合 2026-12-04 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Sat, 05 Dec 2026 00:35:42 +0000（合 2026-12-05 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 12 月 4 日这次日更。上一期早报入库的是 12 月 3 日那一笔读数 6.674984。 | 采集 2026-12-05 07:32:19 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,618.69 | 较昨收 3,664.02 −45.33（−1.24%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 4 日（星期五）收盘价，开盘 3,685.62，最高 3,685.62，最低 3,607.62，行情时间戳 20261204161427。今天是星期六，证券市场休市，本期采用该日收盘而非开盘或尚未发生的下周一开盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,618.6890、−45.3324、−1.24%，价格一致。[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 本期返回 502，未能交叉核对。 | 采集 2026-12-05 07:32:18 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,701.06 | 较昨收 11,035.20 −334.14（−3.03%） | 同一组腾讯财经接口，12 月 4 日收盘价，开盘 11,090.49，最高 11,147.61，最低 10,701.06，行情时间戳 20261204161415。新浪财经交叉核对为 10,701.06、−334.145、−3.03%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报继续回升；市场化参考汇率略走低。A 股和人民币中间价都是 12 月 4 日那一组已公布的官方数字。上证下跌约 1.2%，深成指下跌约 3.0%，是周五已经完成的收盘，不是对周末的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；接口 https://weather.cma.cn/api/weather/view?stationid=54511 于 2026-12-05 07:32:19 Asia/Shanghai（UTC+8）返回成功，lastUpdate 为 2026/12/05 07:20。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。该接口本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有降水量字段，不编造雨量。预警列表 alarm 本期为空。

**当前实况**（接口 now，源站更新 2026/12/05 07:20）：气温 4.3℃，体感 3.1℃，天气相关字段为西北风、风力「微风」、风速 0.7 米/秒，湿度 99%，气压 1010.0 百帕，降水量 0.7。

**今日（12 月 5 日，星期六）预报：** 白天小雨，最高 6.0℃，北风微风；夜间阴，最低 1.0℃，东风微风。

**未来 2–3 天展望：** 12 月 6 日（星期日）白天小雪，最高 3.0℃，东风微风；夜间小雪，最低 −2.0℃，东北风微风。12 月 7 日（星期一）白天阴，最高 3.0℃，北风微风；夜间晴，最低 −2.0℃，东北风微风。12 月 8 日（星期二）白天多云，最高 2.0℃，东北风微风；夜间多云，最低 −4.0℃，东北风微风。

### 海淀区与昌平区本地新闻

写稿前已对照 `docs/brief-memory/seen.json` 和近日早报做查重。已经写过的事件不重复展开；海淀区第十四次党代会开幕昨日已报，今日只写分团讨论这一条续报。昌平区「全民参保，昌平区医保局在行动」原文页本期返回 418，未能打开，不编造正文。部门、街镇列表里更早的未报条目不堆进目录。

#### 海淀区

**续报：[凝聚共担使命共谱新篇 强大合力奋力开创海淀现代化建设新局面 王少峰许心超王明哲宋斌参加分团讨论](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261204_4838348.shtml)**（海淀时报，2026-12-04 09:20）昨日已写区第十四次党代会开幕。这篇是会议期间的分团讨论：区委书记王少峰、区长许心超等与代表一起讨论区委报告和区纪委工作报告。王少峰谈到未来五年要抓住主要矛盾，正视南北区域发展不均衡、协同联动不足，并提到推进小片平房区综合治理、补齐民生短板；在创新方面，稿件写到要服务国家战略科技力量建设，深入实施「人工智能+」行动，开放全域场景，同时健全服务企业机制、办强科技学校。许心超强调一手抓经济发展、一手抓基层治理，并用好「三圈投资」科创金融体系和「五方六力」机制，促进科技成果在海淀落地转化。这是党代会进程中的讨论续报，不是对开幕本身的重写。

#### 昌平区

**[从北京“智造”到全球首个，驻昌企业个性化肿瘤新抗原疫苗即将启动临床Ⅲ期](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120321293930944/index.html)**（北京昌平 APP，2026-12-03）报道称，扎根昌平的北京新合睿恩生物医疗科技有限公司宣布，其依托 AI 技术研发的 mRNA 个性化肿瘤新抗原疫苗 XH001 注射液已完成必要的前期临床探索，即将启动临床Ⅲ期。稿件写这「将是全球首个在胰腺癌适应症上迈入临床Ⅲ期的个性化肿瘤新抗原疫苗产品」，并称早期队列在无复发生存期方面的表现优于同类历史对照——这些都是区政府转载稿件中的企业与研究口径，不是本期独立复核的试验结论。文章还提到，「一人一药」的制备和身份链追溯，将是多中心Ⅲ期能否按窗口交付的关键。

**[45天！昌平这个社区完成业主大会全部议程](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120310234311057/index.html)**（北京昌平 APP，2026-12-03）霍营街道龙锦苑东四区是拆迁安置经济适用房小区，房源 1,512 套，含公租房和临街底商，近半数业主不在此居住。稿件称，社区在党建引领下用 45 天完成《管理规约》《业主大会议事规则》和业委会委员选举三项表决，实际投票 951 票、占总票权 70.34%，参与表决专有部分面积占比 73.05%，达到规定要求。同一事件在 APP 新闻栏还有一篇 [霍营街道：社区搭台聚合力 业主自治开新局](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120408295514680/index.html)，内容基本相同，本期只记这一条，不重复摘要。

**[区安委会2026年第二次全体会议召开](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120321304876873/index.html)**（北京昌平 APP，2026-12-03）12 月 3 日召开，区长刘晓东出席。会议把岁末年初视为事故易发期，部署火灾防治、违规住人、建筑施工、燃气、交通和城市生命线等排查，并提到要做好扫雪铲冰方案，对供热设施做全覆盖巡检，确保安全过冬。这是区安委会的工作部署，不是突发事件报道。

**[北京市“宪法宣传周”系列活动在我区举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120315164634589/index.html)**（北京昌平 APP，2026-12-03）12 月 2 日，北京市司法局主办、昌平区司法局和沙河镇承办的「宪法赶大集」在沙河大集举行，设有答题送菜、律师公益咨询和资料发放等环节。这与 12 月 2 日已报过的城管进社区普法不是同一场活动，故作为新的区级活动写入。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。以下条目来自 BBC World、BBC 中文和《纽约时报》World RSS（后者只根据标题与摘要改写）。

**[Trump defends Jensen Huang day after Nvidia CEO's grilling in Congress](https://www.bbc.co.uk/news/articles/cm4gn0k3yl1do)**（BBC，RSS 时间为 2026-12-05 05:13:36 Asia/Shanghai）续报昨日黄仁勋在美国参议院银行业委员会的公开质询。报道称，特朗普在前往亚利桑那州一家芯片工厂的路上为黄仁勋辩护，说看完听证后「saw "nothing criminal, certainly"」，并称「I'd hate to see what would happen to Nvidia without him」；他把芯片称作「the most powerful weapon in the world」，还说「We have to protect our brilliant people because we don't have too many of them」，并希望「the hearings end so he can get back to work」。同一篇写到，英伟达股票星期五早盘一度下跌约 7%，收盘跌约 8%。相关市场走势见下一篇。

**[Nvidia shares tumble and US markets slide on ongoing AI concerns](https://www.bbc.co.uk/news/articles/cqgm340l8x41o)**（BBC，RSS 时间为 2026-12-05 05:14:42 Asia/Shanghai）报道称，纳斯达克综合指数星期五收跌 2.4%，标普 500 收跌约 1.5%；英伟达早盘一度下跌近 9%，收盘跌近 8%。AMD 收跌 8%，英特尔跌逾 7%，CoreWeave 跌逾 12%，Nebius 跌约 11.5%。报道列举的压力包括黄仁勋的国会质询，以及《华尔街日报》关于 OpenAI 未达到内部营收目标的报道、Semafor 关于英伟达可能推迟周五到期的 10-Q 季报的报道——这两则都注明 BBC 本身尚未确认。这些是对美国周五已完成交易的转述，不是对周末或 A 股的预测。

**[Ex-Trump adviser John Bolton jailed for mishandling classified material](https://www.bbc.co.uk/news/articles/cwvg2ryy4np3o)**（BBC，RSS 时间为 2026-12-05 06:26:29 Asia/Shanghai）特朗普首任期国家安全事务助理、后来转为批评者的约翰·博尔顿（John Bolton），因非法留存机密信息被判监禁六个月，另加此前已约定的 225 万美元罚金。他今年 6 月已认罪。检方曾请求五年刑期。马里兰州联邦法官西奥多·庄（Theodore Chuang）说，博尔顿「absolutely should have known better」，并表示「We cannot have two sets of rules, one for high-ranking officials... in Washington, DC, and one for everyone else」。博尔顿在庭上称对自己的行为有「deep regret」，并就其过去批评希拉里·克林顿私人邮箱、以及近期批评政府官员误用 Signal 群组等表态说：「I wince at hearing these words, and I am truly sorry for the hypocrisy they embody。」

**[Five killed in explosion at Russian nuclear centre, officials say](https://www.bbc.co.uk/news/articles/c8zx9325q13eo)**（BBC，RSS 时间为 2026-12-05 02:19:52 Asia/Shanghai）《纽约时报》同题 [Blast at a Top Russian Nuclear Weapons Center Kills 5, Officials Say](https://www.nytimes.com/2026/12/04/world/europe/russia-sarov-nuclear.html) 正文页本期 403，只保留标题。BBC 报道称，俄罗斯萨罗夫（Sarov）核研究中心星期四傍晚发生爆炸，当地官员称五人死亡，并坚称「没有需要担心的理由」。该中心属于俄罗斯联邦核中心全俄实验物理研究所（VNIIEF），隶属国家原子能公司。官方先称计划检修造成「serious consequences」，后称是非核生产区域的「powder charge」自行引爆，辐射水平正常，且「not related to a drone attack」。萨罗夫是封闭城市，细节目前只能以官方声明为准。

**[Russia's claims of Burnham-Macron call 'a new low', say UK and France](https://www.bbc.co.uk/news/articles/ck987p066nllo)**（BBC，RSS 时间为 2026-12-05 02:34:47 Asia/Shanghai）《纽约时报》[Kremlin Seizes on Implausible ‘Transcript’ to Block Europe From Ukraine Talks](https://www.nytimes.com/2026/12/04/world/europe/russia-macron-burnham-disinformation.html) 正文页 403，只根据 RSS 摘要对照。英法发表联合声明，斥责克里姆林宫宣称截获英国首相安迪·伯纳姆（Andy Burnham）与法国总统马克龙通话、并据此传唤两国大使，是「a new low for the Kremlin」和「crude attempt at disinformation」。那份流传的「通话记录」称双方想把乌克兰战争拖到 2029 年；英国驻俄大使奈杰尔·凯西当面对记者说：「Yes, of course it's a fake。」克里姆林宫则称对其真实性「没有怀疑」。英法把这看作干扰停火谈判的拖延手法；这里只并列双方说法，不作技术鉴定。

**[She spent millions on her ex-husband and his family - then they brutally killed her](https://www.bbc.co.uk/news/articles/cw987pe0mj3go)**（BBC，RSS 时间为 2026-12-05 03:02:19 Asia/Shanghai）与 BBC 中文 [香港蔡天凤「烹尸命案」：前夫家三名被告谋杀罪成，判囚终生](https://www.bbc.com/zhongwen/articles/crd61xx27y1wo/simp)（RSS 时间为 2026-12-04 12:24:57 Asia/Shanghai）为同一案件。香港法院星期五裁定蔡天凤（Abby Choi）的前夫、前公公和前大伯谋杀罪成。蔡天凤 2023 年 2 月遇害，案件曾引起广泛关注。代任法官布赖恩·基思（Brian Keith）在英文报道中说：「This wasn't just a murder, it was butchery。」中文报道并提到，控辩双方对遇害过程在庭上出现过互相矛盾的版本。本期不转述更具体的案情细节。

**[黄之锋就「勾结外国势力危害国家安全」十年刑期提上诉](https://www.bbc.com/zhongwen/articles/cmgj3wzwwj6vo/simp)**（BBC 中文，RSS 时间为 2026-12-04 14:53:37 Asia/Shanghai）报道写到，黄之锋上月因「勾结外国势力危害国家安全」罪被判囚 10 年，现已就刑期提出上诉。简体正文页可打开，但摘要与 RSS 一致，本期不补充未在报道中核对的上诉理由。

**[Cuba condemns plane dropping leaflets for 'violation' of its airspace](https://www.bbc.co.uk/news/articles/cm894q94xy08o)**（BBC，RSS 时间为 2026-12-05 04:54:46 Asia/Shanghai）《纽约时报》[Small Plane Drops Leaflets Calling for Overthrow of Cuba’s Government in Havana, Stoking Tensions](https://www.nytimes.com/2026/12/04/world/americas/cuba-government-overthrow-leaflets-havana.html) 正文页 403。BBC 报道称，一架小型飞机星期五飞越哈瓦那国会大厦一带，投下传单和小型包裹。古巴总统迪亚斯-卡内尔称之为对其领空的「flagrant violation」和「a clear counterrevolutionary provocation」。美国国务院否认美方参与；飞机由谁驾驶，报道写明尚不清楚。传单内容据网上图片包括要求自由选举和言论自由的「独立宣言」。报道并提醒，这让人想起 1996 年「救援兄弟会」飞机被古巴击落的旧事，但两者是否有组织联系，原文并未断言。

**[Surprise 6,000 fall in US jobs in November ahead of Fed rate decision](https://www.bbc.co.uk/news/articles/c5y4jgzp8n3mo)**（BBC，RSS 时间为 2026-12-04 22:59:42 Asia/Shanghai）美国 11 月非农就业人数减少 6,000，而彭博与路透访查的经济学家预期为增加 90,000；失业率从 10 月的 4.1% 降至 4.0%。劳工统计局还把 9 月和 10 月合计下修了 78,000 个就业岗位。医疗和制造业增岗，运输仓储与零售贸易减岗。报道写到，市场普遍预期美联储将在下周加息，但这组数据让部分分析人士认为画面更复杂。就业与失业率同向改善并不常见，原文把它称作「complicated picture」，这里只转述，不自行预测议息结果。

**[Wall Street to launch all-night share trading](https://www.bbc.co.uk/news/articles/c94gnlype6g8o)**（BBC，RSS 时间为 2026-12-04 21:26:00 Asia/Shanghai）报道称，纳斯达克、NYSE Arca、Cboe EDGX、MEMX 和 24X 五家交易所将于本周日 21:00 ET（合周一 10:00 Asia/Shanghai）起，提供每周五日、每日 23 小时的交易，夜间留一小时做维护；核心交易时段仍是 09:30–16:00 ET，开盘敲钟不变。纽约证券交易所总裁林恩·马丁（Lynn Martin）对 BBC 表示，延长时段是为了满足国际需求、增加流动性和降低整体波动。纳斯达克北美市场高级副总裁查克·麦克（Chuck Mack）说：「Global investor behaviour is changing。」报道也提醒，盘后流动性更薄，做出仓促决定的风险更高。这与微博热搜里的「纳斯达克 23 小时交易」是同一安排。

**[King Charles Urged Tech Giants to Put A.I. in ‘Service to Humanity.’ That May Have to Wait.](https://www.nytimes.com/2026/12/04/world/europe/king-charles-ai-regulation-ditchley.html)**（《纽约时报》World RSS，2026-12-05 01:18:53 Asia/Shanghai；正文页 403，只根据标题与摘要改写）RSS 写到，国王查尔斯在苏格兰主持一场人工智能领袖峰会后形成的十项原则，避开了要求对该行业施加严厉新监管的表述。细节以原文为准。

**[Eisenkot Says He Hopes to Have New Israel Government in Place in the Next Week](https://www.nytimes.com/2026/12/04/world/middleeast/eisenkot-israel-government-coalition-talks-paused-sabbath.html)**（《纽约时报》World RSS，2026-12-05 01:47:34 Asia/Shanghai；正文页 403，只根据标题与摘要改写）续报近日艾森科特组阁。RSS 称，这位寻求取代内塔尼亚胡的前总参谋长表示，希望在接下来一周内组成新政府，并在安抚选民的同时争取一个超正统派政党的支持；会谈因安息日暂停。具体进展以原文为准。

其他可作背景、但不展开的条目包括：黑海航运受袭影响乌俄粮食出口（[Attacks on Black Sea Shipping Choke Ukraine and Russia Food Exports](https://www.nytimes.com/2026/12/04/world/europe/russia-ukraine-grain-black-sea.html)，正文页 403）、UBS 称全球亿万富豪人数升至 3,302、合计财富近 20 万亿美元（[Number of billionaires hits record high, banking giant says](https://www.bbc.co.uk/news/articles/cm742wxl49p1o)），以及以色列称在叙利亚南部打死武装人员、尼泊尔今夏洪水官方死亡人数升至 5,000 以上等。已写过的中朝访问、加沙洪灾、莫迪扩议会法案、机器人情感关系草案和委内瑞拉冈萨雷斯回国，本期不重写。

## 4. Hacker News 近期文章

首页于 2026-12-05 07:32:18 Asia/Shanghai 抓取 [Algolia 前端接口](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，共 30 条。以下先写讨论最多或分数最高的若干篇，其余用短列表。Bruce Schneier 一篇原文页返回 403，只保留标题、链接与讨论热度，并标明这是流传中的说法。

**[Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html)**（[HN](https://news.ycombinator.com/item?id=50762585)，688 分，493 评，发布 2026-12-05 00:00:11 Asia/Shanghai）作者把美国国家安全局近日关于「某些现用密码系统受到影响」的声明，与椭圆曲线密码（ECC）联系起来，并推测这未必是全新发现，而可能是 2015 年以来就有的、对 256 位曲线昂贵但可行的攻击被大语言模型复现，因而无法再保密。文中举例，P-256 和 Curve25519 长期是 Chrome、Firefox、WireGuard、Signal 和 WhatsApp 等的默认选择；若这一假说成立，五眼联盟理论上有能力对已捕获的流量做针对性解密。这是作者的推测，不是已获证实的官方说明。文中也强调，此事与本周早些时候针对格密码后量子方案的「银河级」量子攻击讨论不是同一件事，且据作者说不影响 RSA。它和昨日已报的 NSA 后量子转向建议属于同一信息环境，但提供了新的技术假说，故展开来写。

**[PSA: Online Forms Can Collect Your Data Before You Hit Submit](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/)**（[HN](https://news.ycombinator.com/item?id=50759957)，621 分，244 评，发布 2026-12-04 20:37:52 Asia/Shanghai）Melurna 的研究称，过去两个月发现 8 家美国银行或信用社在用户尚未提交开户申请时，就把正在填写的数据以哈希形式发给 X（analytics.twitter.com）或 Reddit（alb.reddit.com），字段包括姓名、邮箱，以及社会保障号、驾照、护照或军人证件号等。作者指出，如果广告平台已经掌握同一邮箱，哈希并不能阻止匹配。这是研究报告的发现，不是监管机构已经公布的处罚决定。

**[Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)**（[HN](https://news.ycombinator.com/item?id=50756729)，501 分，274 评，发布 2026-12-04 13:16:56 Asia/Shanghai）Chrome 安全团队宣布，自 2027 年 3 月 15 日起，浏览器计划停止默认信任使用 ECDSA P-256（secp256r1）的证书颁发机构密钥；证书链中仍挂在这类 CA 下的网站，需要换发由非 P-256 CA（文中建议最好符合 CNSA 1.0）签发的新证书，否则将看到整页警示。博文还强烈建议网站把服务器自身密钥迁离 P-256，并采用混合 ML-KEM 密钥协商（X25519MLKEM768），同时提到完整的后量子认证还要靠 Merkle Tree Certificates。这是浏览器厂商的迁移时间表，可与昨日 Cloudflare、NSA 的后量子讨论对读。

**[Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/)**（[HN](https://news.ycombinator.com/item?id=50757517)，444 分，329 评，发布 2026-12-04 15:24:44 Asia/Shanghai）爱尔兰学者詹姆斯·奥沙利文（James O’Sullivan）从沃德·坎宁安的「技术债」出发，借用乔纳森·齐特兰（Jonathan Zittrain）的「intellectual debt」：先获得有效结果，却把「为什么有效」推迟理解。文章把生成式人工智能看成这种债务的加速器——系统可以给出看似有用的答案，但机制仍不透明，理解和问责被向后推。这是一篇评论，不是新的评测报告。

**[Avoiding embarrassment is getting expensive](https://tornikeo.com/avoiding-embarrassment/)**（[HN](https://news.ycombinator.com/item?id=50757548)，427 分，247 评，发布 2026-12-04 15:29:18 Asia/Shanghai）作者呼应一则关于「智力并不能约束世上大多数问题」的讨论，认为许多精英白领职业的吸引力之一，是不必销售、不必拿自己的资本冒险、也不必在公开场合出丑。文章的判断是：相比被人工智能挤掉工作，怕尴尬已经变得太昂贵。这是一篇个人评论，不是劳动力市场统计。

**[CleanYourTV: Remove Ads and Bloat from Android TV and Google TV](https://cleanyour.tv)**（[HN](https://news.ycombinator.com/item?id=50762368)，347 分，137 评，发布 2026-12-04 23:44:29 Asia/Shanghai）一个通过无线网络给 Android TV / Google TV 减广告和预装软件的工具，页面称无需 root、可逆，并换成接近 Apple TV 风格的主屏幕。功能声称来自项目自己的介绍，本期未做实机验证。

**[How I almost found the eMudhra d=4 Private Key](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html)**（[HN](https://news.ycombinator.com/item?id=50758376)，339 分，67 评，发布 2026-12-04 17:15:31 Asia/Shanghai）安全研究者汉诺·伯克（Hanno Böck）回顾：证书颁发机构 eMudhra 的多张签发证书私钥被发现极不安全，其中一把 ECDSA 私钥竟然就是整数 4。这在 WebPKI 里属于罕见的「私钥被完全掌握」事件。他的 badkeys 工具本可以检查「过小的椭圆曲线私钥」，却在 2025 年 11 月的功能请求之后没有及时加上，因而错过发现。文章是事后复盘，不是新的漏洞利用教程。

**[An OS with no threads: The Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/)**（[HN](https://news.ycombinator.com/item?id=50758542)，279 分，142 评，发布 2026-12-04 17:34:13 Asia/Shanghai）作者在用 Rust 从零写实验操作系统 DbgOS，这一篇把并发模型做成纯粹的 Actor：每个 Actor 有自己的邮箱，只能发消息，不共享可变状态。文章从键盘、窗口管理到网卡举了消息链条的例子，强调这样更容易单独推理和测试。这是设计随笔，不是一个已交付的桌面系统发布。

**[Claude still falls for old jailbreak exploits](https://spectrum.ieee.org/anthropic-ipo-security)**（[HN](https://news.ycombinator.com/item?id=50764475)，251 分，128 评，发布 2026-12-05 02:03:19 Asia/Shanghai；页面标题为 *Is Anyone at Anthropic Listening?*）《IEEE Spectrum》上一篇安全评论。作者称，Anthropic 的上市是历史上规模最大的 IPO 之一，估值被写成 1.5 万亿美元——这是作者的表述。他与卡内基梅隆 SEI CERT 合作披露过多种越狱方法，其中两种对 Claude 有效，官方曾标记为「已解决」；但在 IPO 前几天，他用名为 Inception 的旧提示词仍能再次得手。文章批评公司安全响应，并写到直接联系用户安全团队后没有得到他期待的答复。这是一篇点名批评，不是监管裁定。

**其余首页条目：**

- [Into which trinitarian heresy hath ye fallen?](https://blesswrong.com)（[HN](https://news.ycombinator.com/item?id=50764235)，298 分，206 评）一个关于三位一体异端谱系的趣味测验页，不是技术论文。
- [Got PQC?](https://www.gotpqc.com)（[HN](https://news.ycombinator.com/item?id=50759568)，289 分，155 评）HAProxy 提供的域名检测页，用来查看对方是否协商后量子密钥交换。
- [HN Jobs Trends](https://hnjobs.mathieularose.com/)（[HN](https://news.ycombinator.com/item?id=50762554)，279 分，160 评）谁在招、招什么的可视化，页面显示数据更新于 2026 年 12 月 4 日。
- [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon)（[HN](https://news.ycombinator.com/item?id=50762625)，203 分，97 评）自称可作 Pandoc 3.13 的 Rust 替代，仓库给出 99.93% 测试通过率和 15.3 至 49.7 倍速度等自测数字。
- [Rare books destroyed in truck crash, upending Oakland man's future](https://oaklandside.org/2026/11/25/pratum-rare-books-big-rig-crash-wuum/)（[HN](https://news.ycombinator.com/item?id=50764364)，179 分，53 评）货车事故损毁珍本，打乱一名奥克兰书商的计划。
- [I just heard from a reliable source that ECC P-256 was broken](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)（[HN](https://news.ycombinator.com/item?id=50767100)，167 分，60 评）原文页本期 403。标题本身是「听可靠来源说 P-256 已被攻破」，属于流传中的说法，须与上面那篇 ECC 推测对读，不能当成已证实的数学突破。
- [I pen plotted secp256k1 (Bitcoin's elliptic curve)](https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve)（[HN](https://news.ycombinator.com/item?id=50763308)，167 分，42 评）把比特币使用的曲线画成笔绘。
- [Wax: A User-Friendly Syntax for WebAssembly](https://tarides.com/blog/2026-11-26-wax/)（[HN](https://news.ycombinator.com/item?id=50761885)，160 分，41 评）为 WebAssembly 提供更友好语法的介绍。
- [Icewind Dale](https://www.filfre.net/2026/12/icewind-dale/)（[HN](https://news.ycombinator.com/item?id=50763626)，158 分，106 评）游戏史专栏谈《冰风谷》。
- [Our next chapter: Thunderbird Technologies Corporation](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/)（[HN](https://news.ycombinator.com/item?id=50764602)，139 分，81 评）Thunderbird 宣布公司化安排。
- [The spectrum between coding and vibe coding](https://dmitryfrank.com/articles/ai_for_coding_in_2026)（[HN](https://news.ycombinator.com/item?id=50763084)，125 分，79 评）讨论从手写代码到「凭感觉让模型写」的光谱。
- [Darling: Steam, WebKit and the Road to Mac OS 9](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/)（[HN](https://news.ycombinator.com/item?id=50764816)，106 分，18 评）Darling 兼容层进展。
- [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)（[HN](https://news.ycombinator.com/item?id=50765700)，104 分，43 评）Anthropic 首席科学家贾里德·卡普兰回应 OpenAI 用预训练损失来「给前沿定速」的提议，并公开了自家损失曲线；他认为损失有用，但作为限制指标有明显缺陷。
- [Open Source Volumetric Capture](https://ritmps.github.io/chumps/)（[HN](https://news.ycombinator.com/item?id=50764457)，98 分，0 评）开源体积捕捉项目页。
- [C64 3D first person game written in assembly by an LLM](https://github.com/needlestack/lest-c64)（[HN](https://news.ycombinator.com/item?id=50765708)，88 分，30 评）声称由大模型写成的 Commodore 64 汇编三维游戏。
- [Acute Effects of Fasting on Cognitive Performance: A Systematic Review](https://psycnet.apa.org/fulltext/2026-76741-001.html)（[HN](https://news.ycombinator.com/item?id=50763966)，59 分，38 评）禁食对认知表现急性影响的系统综述。
- [How to find and upgrade SSH and PGP keys using P-256, ED25519, and Curve25519](https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys)（[HN](https://news.ycombinator.com/item?id=50767789)，28 分，9 评）在后量子讨论升温时，如何查找并升级仍在使用的 256 位曲线密钥。
- [Minimax M4 Benchmarks on Artificial Analysis](https://artificialanalysis.ai/models/minimax-m4)（[HN](https://news.ycombinator.com/item?id=50766453)，24 分，7 评）续报昨日 MiniMax-M4 发布，这是 Artificial Analysis 上的评测页，不另展开。
- [Hafenbaron – an economic simulation in the style of 'Ports of Call'](https://amiga-news.de/en/news/AN-2026-12-00023-EN.html)（[HN](https://news.ycombinator.com/item?id=50765576)，23 分，2 评）仿《Ports of Call》的经济模拟。
- [Post-Quantum GitHub SSH](https://bauer.codes/post/2026/12/post-quantum-github-ssh/)（[HN](https://news.ycombinator.com/item?id=50767154)，16 分，7 评）给 GitHub SSH 配后量子方案的实践记录。
- [Show HN: AI tools that run in browser via WebGPU with no uploads](https://offlaneai.com/)（[HN](https://news.ycombinator.com/item?id=50766754)，14 分，7 评）声称在浏览器里用 WebGPU 本地运行、不上传数据的人工智能工具。

## 5. X 热门与科技圈

X 趋势于 07:34 前后分别请求全球（WOEID 1）、美国（23424977）和中国（23424781）。中国这条接口返回的条目再次与全球热榜高度重合，不能当成中国内地自己的话题榜来用。全球和美国榜上共同出现的，包括 [Happy Hanukkah](https://x.com/search?q=Happy%20Hanukkah)、[John Bolton](https://x.com/search?q=John%20Bolton) / [Bolton](https://x.com/search?q=Bolton)（全球约 4.9 万帖，美国约 6.9 万帖）、[Bitcoin](https://x.com/search?q=Bitcoin)（约 24 万帖）和 [$BTC](https://x.com/search?q=%24BTC)，以及 TADC、体育和节日词。美国榜上另外可见 [Cuba](https://x.com/search?q=Cuba)（约 9.8 万帖）、[TSMC](https://x.com/search?q=TSMC)（约 1.3 万帖）和 [Teamily AI 700K](https://x.com/search?q=Teamily%20AI%20700K) 等。比特币词条昨日已上榜，今日继续出现，属于同一轮讨论的延续，只补充新进展，不重写跌势本身。

博尔顿获刑是今天美国政治讨论里最清晰的一条新新闻，与第三节 BBC 报道一致。检索到的帖子多在转述「六个月监禁」和「把日记式记录发给家人」这些已经见报的事实，也有人把它和以往高官同类案件的量刑做对比；情绪性的定性（「叛国」「政治地震」等）只是在流传，不以那些措辞下判断。

比特币讨论则仍和后量子密码、P-256 传言缠在一起。有帖把近两日的跌势归因于 Anthropic 的格密码论文、NSA 加快升级的建议，以及「P-256 已被经典方法攻破」的传言；也有帖提醒：已确认的技术信息相对克制，更吓人的说法往往只标「消息人士」。还有讨论强调，比特币使用的是 secp256k1，与许多网站证书所用的 P-256 不是同一条曲线，不能直接划等号。这些都是平台上的解释和争论，具体价位各帖并不一致，本期未用独立行情接口核对，不当成已核实的盘中或收盘价。更稳妥的读法是：同一组密码学消息，在 HN 和 Chrome 迁移时间表那边是工程问题，在加密货币讨论里则被放大成对资产安全假设的冲击。

美国科技股星期五的下跌，在 X 上同时出现「OpenAI 未达内部营收目标」「英伟达可能推迟 10-Q」和黄仁勋听证余波等解释。这些与 BBC 已报道的市场消息重合；其中未获 BBC 确认的报社爆料，这里也不当成事实。X 新闻摘要还汇总了特朗普为黄仁勋辩护、议员托马斯·马西（Thomas Massie）在街头采访里淡化芯片管制、以及乔恩·斯图尔特（Jon Stewart）用讽刺段子谈论人工智能供应链过于依赖英伟达和台积电等讨论。马西关于「限制无效，因为中国自己也在学数学、做开放模型」的说法，是一段在流传的采访剪辑，细节以原视频和正式报道为准。

古巴撒传单、纳斯达克延长交易时段，以及美国 11 月非农减少 6,000 人，也出现在检索里，与第三节已写新闻是同一组事件，不另起一条。

## 6. 微博热搜

接口 [weibo.com/ajax/side/hotSearch](https://weibo.com/ajax/side/hotSearch) 于 2026-12-05 07:32:18 Asia/Shanghai 返回成功。置顶政务为 [#总书记高度重视全面依法治国工作#](https://s.weibo.com/weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E9%AB%98%E5%BA%A6%E9%87%8D%E8%A7%86%E5%85%A8%E9%9D%A2%E4%BE%9D%E6%B3%95%E6%B2%BB%E5%9B%BD%E5%B7%A5%E4%BD%9C%23)。[#央视鸿蒙星光盛典#](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E9%B8%BF%E8%92%99%E6%98%9F%E5%85%89%E7%9B%9B%E5%85%B8%23) 带广告标记，不写入正文要点。[#探访海南热带雨林国家公园#](https://s.weibo.com/weibo?q=%23%E6%8E%A2%E8%AE%BF%E6%B5%B7%E5%8D%97%E7%83%AD%E5%B8%A6%E9%9B%A8%E6%9E%97%E5%9B%BD%E5%AE%B6%E5%85%AC%E5%9B%AD%23) 位置靠前，更像主题宣传，不展开。

**科技、国际与社会：** [#特斯拉FSD付费租赁体验#](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E4%BB%98%E8%B4%B9%E7%A7%9F%E8%B5%81%E4%BD%93%E9%AA%8C%23)、[#特斯拉FSD入华鲶鱼效应#](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E5%85%A5%E5%8D%8E%E9%B2%B6%E9%B1%BC%E6%95%88%E5%BA%94%23) 和 [#特斯拉FSD测试首撞#](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E6%B5%8B%E8%AF%95%E9%A6%96%E6%92%9E%23) 是同一产品落地讨论的不同侧面。热搜标题本身不是事故鉴定，是否发生碰撞、责任如何划分，须以权威报道为准，这里只记录话题在榜。[#纳斯达克23小时交易#](https://s.weibo.com/weibo?q=%23%E7%BA%B3%E6%96%AF%E8%BE%BE%E5%85%8B23%E5%B0%8F%E6%97%B6%E4%BA%A4%E6%98%93%23) 与 [#A股美股交易时段重叠#](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E7%BE%8E%E8%82%A1%E4%BA%A4%E6%98%93%E6%97%B6%E6%AE%B5%E9%87%8D%E5%8F%A0%23) 对应第三节已写的华尔街延长交易安排；热搜不能替代交易所公告。[#非农 美联储#](https://s.weibo.com/weibo?q=%23%E9%9D%9E%E5%86%9C%20%E7%BE%8E%E8%81%94%E5%82%A8%23) 则是 11 月非农数据的中文讨论，数字仍以 BBC 转述的劳工统计局口径为准。[#小林制药毒保健品已致数百人死亡#](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E6%9E%97%E5%88%B6%E8%8D%AF%E6%AF%92%E4%BF%9D%E5%81%A5%E5%93%81%E5%B7%B2%E8%87%B4%E6%95%B0%E7%99%BE%E4%BA%BA%E6%AD%BB%E4%BA%A1%23) 标题来自热搜本身，本期未打开日本或国内权威新闻稿核对伤亡数字，不当成已核实事实。[#中国乘客遭美联航强行要求换座#](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%B9%98%E5%AE%A2%E9%81%AD%E7%BE%8E%E8%81%94%E8%88%AA%E5%BC%BA%E8%A1%8C%E8%A6%81%E6%B1%82%E6%8D%A2%E5%BA%A7%23)、[#歼35A当着全场记者的镜头隐身消失#](https://s.weibo.com/weibo?q=%23%E6%AD%BC35A%E5%BD%93%E7%9D%80%E5%85%A8%E5%9C%BA%E8%AE%B0%E8%80%85%E7%9A%84%E9%95%9C%E5%A4%B4%E9%9A%90%E8%BA%AB%E6%B6%88%E5%A4%B1%23) 同样只记在榜，不把未核的视频或截图写成结论。[#河南这轮雨雪到底有多大#](https://s.weibo.com/weibo?q=%23%E6%B2%B3%E5%8D%97%E8%BF%99%E8%BD%AE%E9%9B%A8%E9%9B%AA%E5%88%B0%E5%BA%95%E6%9C%89%E5%A4%9A%E5%A4%A7%23) 和 [#周末了但降温#](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%9C%AB%E4%BA%86%E4%BD%86%E9%99%8D%E6%B8%A9%23) 是天气话题；北京的温度仍以第二节中国气象局预报为准。[#骑手凌晨引诱家猫靠近后将其摔死#](https://s.weibo.com/weibo?q=%23%E9%AA%91%E6%89%8B%E5%87%8C%E6%99%A8%E5%BC%95%E8%AF%B1%E5%AE%B6%E7%8C%AB%E9%9D%A0%E8%BF%91%E5%90%8E%E5%B0%86%E5%85%B6%E6%91%94%E6%AD%BB%23) 和 [#妻子转卖亡夫4盒止痛药获刑6个月#](https://s.weibo.com/weibo?q=%23%E5%A6%BB%E5%AD%90%E8%BD%AC%E5%8D%96%E4%BA%A1%E5%A4%AB4%E7%9B%92%E6%AD%A2%E7%97%9B%E8%8D%AF%E8%8E%B7%E5%88%916%E4%B8%AA%E6%9C%88%23) 是社会案件在榜，这里只记录话题，不转述未核细节。[#为什么码农的结局都是开嘀嘀#](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E7%A0%81%E5%86%9C%E7%9A%84%E7%BB%93%E5%B1%80%E9%83%BD%E6%98%AF%E5%BC%80%E5%98%BF%E5%98%BF%23) 是职业焦虑的调侃，不必当成就业统计。

**续报：** [#黄仁勋听证会荒诞提问#](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E5%90%AC%E8%AF%81%E4%BC%9A%E8%8D%92%E8%AF%9E%E6%8F%90%E9%97%AE%23)、[#黄仁勋听证会揭了国会山的老底#](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E5%90%AC%E8%AF%81%E4%BC%9A%E6%8F%AD%E4%BA%86%E5%9B%BD%E4%BC%9A%E5%B1%B1%E7%9A%84%E8%80%81%E5%BA%95%23)、[#美议员称中国自己也能造芯片#](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%AE%AE%E5%91%98%E7%A7%B0%E4%B8%AD%E5%9B%BD%E8%87%AA%E5%B7%B1%E4%B9%9F%E8%83%BD%E9%80%A0%E8%8A%AF%E7%89%87%23) 和 [#美议员称黄仁勋事件是某些人的借口#](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%AE%AE%E5%91%98%E7%A7%B0%E9%BB%84%E4%BB%81%E5%8B%8B%E4%BA%8B%E4%BB%B6%E6%98%AF%E6%9F%90%E4%BA%9B%E4%BA%BA%E7%9A%84%E5%80%9F%E5%8F%A3%23) 都是黄仁勋听证的余波，主体质询昨日已写，今日新进展见特朗普公开辩护和美股收跌，不在热搜栏重复展开听证会本身。

**娱乐与体育速览：** 唐嫣新剧一个月房贷还八万；肖战喜欢孙燕姿整整 21 年；婚姻里的钱该谁说了算；网友找芒果 TV 退会员费；面包树设计师怕麻雀咬不动提前开口；Lisa 圣诞造型；田曦薇；杨洋陈都灵以后咋剧宣；尖叫之夜获奖名单预测；张佳宁高龄产妇与营业照旁的婴儿车；麦琳瘦下来、在杭州租公寓；杨博文澄清数学 43 分；GTA6 含有大量暴力不良内容；VOGUE 编辑回应；业内认可杨紫咖位；云之羽丞磊还在给张凌赫当配角；李一桐澳门机场被挤倒；张萌文吉儿不止吵了一次架；张馨予何捷甘肃从早吃到晚；鬼鬼意外自己拍戏 0 邀约；混团世界杯四强出炉等。

## 7. 油管科技访谈

对照 [docs/youtube-sources.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/youtube-sources.md) 的名单，于 07:32 抓取各频道 `/videos` 页，并在 07:35 打开候选节目页读取发布时间、时长和官方简介。筛选近约 7–10 天、时长约 15 分钟以上的访谈或对谈；已写过的视频不重复。Lex Fridman、Dwarkesh Patel、Lenny's Podcast、No Priors、The Pragmatic Engineer 今日列表顶端仍是近日已报节目。All-In 近七日可见的最新长视频是扑克赛事特辑，不是科技对谈，故不展开。Acquired 仍无新的长访谈。今天合格的新访谈有五条。节目标题以视频页为准，与频道列表上的推荐标题如有出入，以视频页为准。简介里的估值、融资金额和业绩数字，都标明是节目或出品方的说法。

**[How Covenant Plans to Mass-Produce Long-Range Missiles](https://www.youtube.com/watch?v=vbLFDuAKZE0)**（a16z；43 分 24 秒；发布 2026-12-04 07:30:02−08:00，合 2026-12-04 23:30:02 Asia/Shanghai）频道列表上的推荐标题是 *Why Cheaper Missiles Could Help Prevent the Next War*。Covenant 总裁兼首席增长官 Abby Denburg 对话 a16z 的 Elena Burger 与 Will Bitsky。官方简介把话题放在「现代战争需要以千计的导弹，但许多现有系统是按几十枚来设计的」，并介绍公司名为 Anthem 的远程精确打击系统，强调从第一天就按大规模生产来设计。章节包括无人机填不上的能力缺口、14 天内在摩洛哥完成的试射、供应链的先有鸡还是先有蛋，以及 a16z American Dynamism 宣布参与 Covenant 的 C 轮。文中不转述他们在节目里的具体断言，只根据官方简介和章节目录作 brief；C 轮投资是出品方在简介中的宣布。

**[Inside The Startup Connecting Bluetooth To Space](https://www.youtube.com/watch?v=O2NZbIlHUB4)**（Y Combinator，节目系列 Built to a Billion；22 分 20 秒；发布 2026-12-04 07:00:29−08:00，合 2026-12-04 23:00:29 Asia/Shanghai）Hubble Network（YC W22）联合创始人 Alex Haro 与 Ben Wild 讲述如何让约 25 美分的蓝牙芯片与数百公里外的卫星通信，并称其功耗比 LTE 低约 90%、硬件成本约十分之一。简介写他们用无人机和探空气球做验证，发射了第一批卫星，并完成「货架蓝牙芯片与在轨卫星的首次连接」。简介还称公司已成为「a $1.6 billion company」，从 1,000 万美元营收走到这一步——这些是节目或出品方的说法，不是本期独立估值。应用场景被写成集装箱、油罐和小型野生动物追踪器等。

**[Inside Artificial Analysis v5: How the AI Leaderboard Got Rebuilt](https://www.youtube.com/watch?v=fJ9ikum0zaA)**（Latent Space；2 小时 3 分 43 秒；发布 2026-12-04 10:58:54−08:00，合 2026-12-05 02:58:54 Asia/Shanghai）频道列表上的推荐标题是 *How Do You Benchmark AGI?*。Artificial Analysis 联合创始人 Micah Hill-Smith 与 George Cameron 介绍其 Intelligence Index v5：编码、科学、知识工作和一般能力四个等权部分，并且有 60% 的权重给带私有测试集或留出答案的评测。对谈还涉及推理、缓存和多轮调用如何改变「完成一项任务的账单」，同一模型在不同 harness 下分数为何会不同，以及 AA-Briefcase 如何给投资委员会材料打分。简介提到录制之后，该机构还发布了开源路由与网关 Tokedex。这期与首页上 MiniMax-M4 的评测页是同一家机构，但节目本身谈的是排行榜方法论，不是某一模型的新闻复述。

**[Inside Ode with Anthropic's $1.5B AI Services Bet | Eddie Siegel & Hugh Wimberly](https://www.youtube.com/watch?v=KpqDOP3YoTo)**（Latent Space；1 小时 15 分 7 秒；发布 2026-12-04 09:34:33−08:00，合 2026-12-05 01:34:33 Asia/Shanghai）嘉宾是 Ode 首席技术官兼联合创始人 Eddie Siegel 和资深工程师 Hugh Wimberly。官方简介称，Anthropic、Blackstone 和 Hellman & Friedman 等投资人投入 15 亿美元，押注用人工智能做成大规模服务业务——这是节目或出品方的说法。简介回溯团队前身 Fractional AI 的两年半默默做事，直到一位客户在董事会上提到他们、私募股权开始打电话。简介还写到 Ode 正以「大约六倍」的年增速扩张，按成效而非工时收费，并且「不打算自建平台，因为模型本身就是平台」。这些增速和案例数字均来自节目简介，本期未做财务核对。

**[Why Bots are Hot](https://www.youtube.com/watch?v=wyM8cSv85hk)**（Latent Space；1 小时 2 分 38 秒；发布 2026-12-03 20:28:32−08:00，合 2026-12-04 12:28:32 Asia/Shanghai）频道列表上的推荐标题是 *Why AI Agents Are Turning Into Bots — Lauren Tan & Matt Palmer*。Lauren Tan 与 Matt Palmer 从 AI Engineer CODE 谈到 Grok Bot 如何从「一台始终在线、拥有自己计算机的代理」，变成可以在 Slack、应用和会议里共事的队友。官方简介列举的话题包括：一个月里 11,000 个拉取请求实际交付了什么、机器人如何加入会议并跟进工作、技能为何应先复述任务再执行，以及两个机器人如何分担同一个拉取请求。11,000 这个数字是节目简介中的说法。本文只根据官方简介和章节目录作 brief，不转述他们在节目中的具体判断，也不把简介写成对某一产品的评测。

## 8. 本月阅读与今日书摘

今天是星期六。按 [本月阅读计划](/reading/)，周末或没有安排章节的日子，只保留书单和进度指引，不要硬塞新的摘要。

仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。具体安排见仓库 [docs/reading-plan-2026-11.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md) 与站点 [本月阅读](/reading/)。

## 9. 今日总结

星期六的信息环境并不清闲：A 股和人民币中间价沿用星期五已经收好的官方数字，上证下跌约 1.2%，深成指下跌约 3%，黄金则较上一期早报再升约 1.8%。美国那边，同一日交织着非农不及预期、纳斯达克收跌、英伟达续跌，以及华尔街准备从周日晚上开始几乎全天交易。黄仁勋听证会的余波还在，但今天真正新的是特朗普公开护人和博尔顿被判入狱；萨罗夫核设施爆炸、一份被英法称为伪造的「通话记录」，以及香港蔡天凤案的判决，则让国际新闻显得更沉。技术圈几乎整晚都在谈同一件事的不同截面：P-256 和后量子迁移。Chrome 给出了 2027 年 3 月的证书截止日期，HN 上则有人猜测这是旧攻击被模型复现后的公开化——仍是假说，不是已证实的突破。油管上，Artificial Analysis 重建排行榜的那期，把「分数」从模型能力延伸到完成一项任务的真实账单，或许比再追一条产品发布更值得记住。阅读上，今天是周末，12 月的《人件》分期文稿还没写进计划，不硬塞章节。
