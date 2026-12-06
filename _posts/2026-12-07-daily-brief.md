---
layout: post
title: "早报 · 2026-12-07"
date: 2026-12-07 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-07 07:50:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/07/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 7 日（星期一）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:32–07:35 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表约在 07:33，原文页约在 07:35–07:38；X 热榜与相关检索约在 07:33–07:34；油管频道页随后打开，节目页再取发布时间、时长和官方简介。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401，这两家本期不列入。《纽约时报》World RSS 可用，但既有早报中该站正文页常返回 403，本期未再打开原文，相关条目只根据 RSS 标题与摘要改写。BBC 中文简体 RSS 地址仍重定向至繁体源，本期按该源整理，部分条目另打开了简体正文页。写稿时仍在 09:15 人民币中间价和 09:30 A 股开盘之前：人民币中间价采用 12 月 4 日（星期五）已公布的官方中间价，A 股采用 12 月 4 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期一，采集时尚在当日官方中间价和常规开盘之前，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,800.79 美元/盎司 | 较上一期早报（2026-12-06 07:27:47 Asia/Shanghai (UTC+8)）+5.64（+0.15%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3800.790039，报价单位为美元/盎司；接口 updatedAt 为 2026-12-06T23:32:19Z（合 2026-12-07 07:32:19 Asia/Shanghai）。上一期早报入库的同源读数为 3,795.15。 | 采集 2026-12-07 07:32:35 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7050 | 较上一发布日（2026-12-03）的 6.7052 下调 0.0002 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=5) 返回的官方中间价。采集时尚在 12 月 7 日 09:15 之前，当日中间价尚未公布，本条为 12 月 4 日（星期五）已公布的中间价，不是对今日的预测。接口时间戳 tstext 为 2026-12-07 07:33:05。 | 采集 2026-12-07 07:33:05 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.685924 | 较上一期早报（2026-12-05 08:02:31 Asia/Shanghai (UTC+8)）+0.005294（+0.08%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Sun, 06 Dec 2026 00:02:31 +0000（合 2026-12-06 08:02:31 Asia/Shanghai）；time_next_update_utc 为 Mon, 07 Dec 2026 00:35:41 +0000（合 2026-12-07 08:35:41 Asia/Shanghai），采集时尚未到达，故仍是 12 月 6 日这次日更。上一期早报入库的是 12 月 5 日那一笔读数 6.68063。 | 采集 2026-12-07 07:32:35 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,618.69 | 较昨收 3,664.02 −45.33（−1.24%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 4 日（星期五）收盘价，开盘 3,685.62，最高 3,685.62，最低 3,607.62，行情时间戳 20261204161427。采集时尚在 12 月 7 日常规开盘之前，本期采用该日收盘而非尚未发生的当日开盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,618.6890、−45.3324、−1.24%，价格一致。[东方财富](https://push2.eastmoney.com/api/qt/ulist.np/get?fltt=2&invt=2&secids=1.000001,0.399001&fields=f2,f3,f4,f12,f14,f15,f16,f17,f18) 本期返回 502，未能交叉核对。 | 采集 2026-12-07 07:33:06 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,701.06 | 较昨收 11,035.20 −334.14（−3.03%） | 同一组腾讯财经接口，12 月 4 日收盘价，开盘 11,090.49，最高 11,147.61，最低 10,701.06，行情时间戳 20261204161415。新浪财经交叉核对为 10,701.06、−334.145、−3.03%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报小幅回升。市场化参考汇率较上一期略走高。A 股和人民币中间价都是 12 月 4 日那一组已公布的官方数字：上证下跌约 1.2%，深成指下跌约 3.0%，不是对今日开盘的预测。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)。主接口 https://weather.cma.cn/api/weather/view?stationid=54511 在 07:33 和随后重试时均返回 502，本期改用同一站点的实况接口 https://weather.cma.cn/api/now/54511，并以官方预报页中已嵌入的 7 天预报为准。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/06 20:05）：气温 −1.1℃，体感 −3.8℃，东北风、风力「微风」、风速 1.5 米/秒，湿度 96%，气压 1021.0 百帕，降水量 1.3。需要说明的是：采集时间为 2026-12-07 07:35:15 Asia/Shanghai（UTC+8），但实况接口的 lastUpdate 仍停留在 12 月 6 日 20:05，本期没有看到当日早晨新的实况刷新，因此上面不是 7 日清晨的新观测，只是该接口在采集时仍返回的最近一笔实况。预警列表 alarm 在该次返回中仍有两条，均标注发布于 12 月 6 日：北京市气象台 2026 年 12 月 6 日 16 时 10 分升级发布暴雪黄色预警信号，以及同日 09 时 15 分发布的道路结冰黄色预警信号。它们是否在 7 日早晨仍有效，接口未另给撤销时间，这里只按返回内容记录。公开页见 [weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)。

**今日（12 月 7 日，星期一）预报：** 官方页面写明「7天天气预报（2026/12/06 20:00发布）」。白天阴，最高 1℃，北风微风；夜间多云，最低 −5℃，东北风微风。

**未来 2–3 天展望：** 12 月 8 日（星期二）白天多云，最高 0℃，东北风微风；夜间多云，最低 −5℃，东南风微风。12 月 9 日（星期三）白天多云，最高 −2℃，东南风微风；夜间阴，最低 −7℃，东北风微风。12 月 10 日（星期四）白天阴，最高 0℃，西北风微风；夜间晴，最低 −8℃，北风微风。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。已经写过的事件不重复展开。海淀区「海淀动态」列表最新一条仍是 12 月 4 日已报的区第十四次党代会分团讨论，周末到周一早晨未见更新的区政要闻；部门、街镇和通知公告列表里更早的未报条目不堆进目录。昌平区 APP 新闻栏在 12 月 6 日傍晚更新了降雪相关稿件。

#### 海淀区

海淀区政府「海淀动态」栏目截至采集时，最新稿件仍是 12 月 4 日的[分团讨论续报](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261204_4838348.shtml)，前几日已写，本期不再重写。周末至周一早晨未见新的区政要闻。

#### 昌平区

**[以雪为令闻雪而动 史各庄街道全力开展扫雪铲冰 守护群众出行安全](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120620312685664/index.html)**（北京昌平 APP，2026-12-06 20:46）稿件写，12 月 6 日全市迎来降雪后，史各庄街道启动降雪天气应急预案，统筹清扫保洁单位，并向各村（社区）和属地企业传达扫雪要求，督促沿街商户落实「门前三包」。街道称，各部门、各单位共计百余人投入一线，对主次道路、小区出入口和人行便道采取随下随清。各村（社区）通过居民微信群发送防寒防滑提示，并对重点关爱人群逐一联系；对尚未集中供暖区域开展安全排查，防范消防和煤气中毒风险。稿件还写，街道与属地交通中队联动，配合交警疏导易拥堵路段、学校周边和桥区，并督促地铁站点清扫出入口、摆放防滑垫。人数和具体措施均出自区政府转载的 APP 稿，不是本期独立统计。

**[雪落十三陵 山水藏清韵](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120620313617987/index.html)**（北京昌平 APP，2026-12-06 20:46）同一时段发布的现场特写，描写十三陵镇初雪后的水库、林木、长陵大殿和田野里的孩子们。这是一篇风景与生活速写，不是灾情通报或交通管制公告，也不提供积雪厚度或景区开放方面的新数据。

昌平 APP 列表里另有 12 月 6 日的[法治进万家 北七家镇多形式开展宪法宣传系列活动](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120620314259382/index.html)，本期打开原文页时返回 418，未能核对正文，不展开。

## 3. 全球头条

《卫报》与路透社源本期不可用，已在文首说明。《纽约时报》只根据 World RSS 的标题与摘要改写。以下新条目主要来自 BBC World、BBC 中文和《纽约时报》RSS；昨日已写过的胡德堡处决、霍尔木兹战机、俾路支矿区袭击、沃尔兹任命和曼乔内量刑请求等，不再重写。

**[Democratic Senate leader Chuck Schumer will not seek re-election in 2028](https://www.bbc.co.uk/news/articles/c804w3w6el56o)**（BBC，页面标注发布 2026-12-06T12:50:20Z，合 20:50 Asia/Shanghai；修订 2026-12-06T18:02:44Z，合 2026-12-07 02:02 Asia/Shanghai）民主党联邦参议员查克·舒默（Chuck Schumer）星期天表示，他不会在 2028 年寻求连任，并说自己的公职「journey of a lifetime」即将收束。报道写，他仍将在未来两年担任参议院多数党领袖——民主党在 11 月中期选举中拿下参众两院，他上周刚以 38 票对 12 票击退马里兰州参议员克里斯·范霍伦（Chris Van Hollen）的挑战。舒默说，他想把时间留给家人，但会等到共和党总统特朗普离任；未来两年的「new obsession」是为民主党人进入白宫打基础。他说：「This is where I pass the baton。」纽约州众议员亚历杭德拉·奥卡西奥-科尔特斯（Alexandria Ocasio-Cortez）被报道列为可能的继任人选之一。

**[Crowds gather on Bondi Beach to mark anniversary of mass shooting](https://www.bbc.co.uk/news/articles/cmy0e526n42jo)**（BBC，RSS 时间为 2026-12-06 18:51:18 Asia/Shanghai）数千人星期天聚集在悉尼邦迪海滩，纪念一年前哈努卡庆祝活动上的枪击。报道写，2025 年 12 月 14 日的袭击造成 15 人死亡，其中包括一名 10 岁女孩；第 16 名伤者上个月不治。这是澳大利亚近三十年来最严重的大规模枪击，警方当时将其定性为针对犹太社区的恐怖袭击，并促成枪支法律收紧。活动名为 We Are One - From Darkness to Light，总理阿尔巴尼斯到场讲话。组织者之一拉比门迪·乌尔曼（Mendy Ulman）对 BBC 说，今年还办不办「didn't really become a question of if we're going to do it」。当局称，两名枪手是父子；父亲萨吉德·阿克拉姆（Sajid Akram）在现场被击毙，儿子纳维德·阿克拉姆（Naveed Akram）面临包括 15 项谋杀在内的多项指控。

**[New Yorkers march to honour immigrant chef killed in subway attack](https://www.bbc.co.uk/news/articles/cr782l5pwg94o)**（BBC，RSS 时间为 2026-12-07 00:45:33 Asia/Shanghai）BBC 中文简体正文页可打开：[华裔厨师在纽约地铁遭殴打后身亡 数千民众游行悼念](https://www.bbc.com/zhongwen/articles/c6j9m8d9gmk0o/simp)。42 岁华裔厨师梁杰财（Liang Jie Cai，英文名 Jacky）11 月 25 日下班乘地铁时遭青少年殴打，9 天后于星期五在医院去世。BBC 英文报道写，三名青少年（12 岁、15 岁、17 岁）已被捕，12 岁和 17 岁者面临未遂谋杀和伤害等指控，15 岁女孩还被控谎报年龄；因涉案者为未成年人，姓名未公开。星期六数千人走过布鲁克林大桥前往市政厅，市议员庄文怡（Susan Zhuang）组织游行并要求追究责任、考虑以仇恨犯罪调查。市长佐赫兰·马姆达尼（Zohran Mamdani）说，梁杰财的死「being felt deeply by Asian Americans, Chinese Americans, as well as service workers across our city」。中文报道还写，布鲁克林地区检察官表示将寻求对这名 17 岁嫌疑人提起二级谋杀指控。微博热搜把案情概括成「12岁男孩踩死华人厨师最多只关18个月」，这一表述比已公开的指控更绝对，本期不以热搜标题作为量刑结论。

**[Hamas military chief killed in overnight Gaza strike](https://www.bbc.co.uk/news/articles/cmkgk17zkgqeo)**（BBC，RSS 时间为 2026-12-06 20:17:02 Asia/Shanghai）以色列国防军星期天称，在加沙城一次过夜打击中打死哈马斯军事翼领导人纳菲兹·萨比赫（Nafez Sabih），并说这是与国内安全机构辛贝特的联合行动。哈马斯发言人在 Telegram 上确认了他的死亡，称之为「profound loss」，同时称「you will not succeed in breaking our will」。加沙由哈马斯管理的卫生部门说，这次打击共造成 6 人死亡、12 人受伤，报道并提到遇难者中可能有儿童。以军称使用了精确弹药和空中监视以降低平民伤害。萨比赫是 2023 年 10 月加沙战争开始以来该军事翼的第五任指挥官。内塔尼亚胡与国防部长卡茨在声明中说：「no Hamas leader will be immune。」

**[Iran says women can ride motorcycles - but only if they wear a hijab](https://www.bbc.co.uk/news/articles/cm9d74128nzpo)**（BBC，RSS 时间为 2026-12-07 00:45:42 Asia/Shanghai）伊朗开始为女性发放摩托车驾照，但警察总长艾哈迈德-礼萨·拉丹（Ahmad-Reza Radan）星期天在仪式上说，遵守「安全要求」和头巾规定将是实施该计划的「key conditions」。报道写，现行法律只允许男性获得摩托车驾照，尽管已有女性在骑行，执法并不一致。拉丹称，「大多数女性」将被限制驾驶 70cc 及以下排量的摩托车；内阁较早通过的决议并未提及这一排量限制。交通警察负责人说，将从 12 月 22 日起开始向女性发放驾照。一名 21 岁德黑兰女性对 BBC 说，女性已经骑了很久，当局「finally gave in」，但她「not that willing」去申请，「It's our right, after all。」

**[Gambian president wins third term in tight election](https://www.bbc.co.uk/news/articles/cxq6ejrddn1vo)**（BBC，RSS 时间为 2026-12-07 02:53:33 Asia/Shanghai）《纽约时报》同题 [Gambia’s President, Adama Barrow, Wins Third Term Despite Pledge](https://www.nytimes.com/2026/12/06/world/africa/gambia-adama-barrow-election.html) 本期只保留 RSS 标题。BBC 报道，阿达马·巴罗（Adama Barrow）以 39.3% 的得票率险胜主要对手、前副总统乌赛努·达博（Ousainu Darboe）的 34.5%，投票率接近 70%。巴罗自 2017 年起执政，当年结束叶海亚·贾梅（Yahya Jammeh）的 22 年威权统治；他曾承诺推动两届任期限制，但两次修宪尝试都未能在议会通过。他对路透社表示，若再次当选，将「vigorously」推动任期限制。物价、电力和青年失业是选战焦点。

**[Dozens killed in attacks in Nigerian plateau, local group says](https://www.bbc.co.uk/news/articles/c6ewv711r4n0o)**（BBC，RSS 时间为 2026-12-07 01:18:08 Asia/Shanghai）尼日利亚中部高原州至少 11 个村庄自星期四起遭袭击。当地青年组织贝罗姆青年塑造协会（Berom Youth Moulders Association）发言人星期天对 BBC 说，他们已清点到 80 具以上遗体，并提醒数字可能还会上升；其中一座村庄据说超过 40 人死亡。官方尚未公布死亡人数。州长称总统对袭击感到痛心，并下令下午 17 时后无限期禁止摩托车通行。农民与牧民围绕土地、水源和草场的冲突在该州已持续多年，且常与宗教分野重叠。该协会指认富拉尼牧民为袭击者；牧民协会地方负责人则称贝罗姆青年也袭击了他们的社区，并说已有 40 名牧民死亡。双方说法并列，准确伤亡仍待官方数字。

**[Violence in DR Congo is worsening Ebola outbreak, warns WHO chief](https://www.bbc.co.uk/news/articles/c69vw0vj8v13o)**（BBC，RSS 时间为 2026-12-06 22:08:35 Asia/Shanghai）世卫组织总干事谭德塞说，刚果民主共和国东部三个地区的武装冲突正在「actively derailing」埃博拉应对，当地病例占全部病例的 95% 以上。他写道，若不停止暴力，控制这次由本迪布焦（Bundibugyo）毒株引起的疫情将变得「nearly impossible」。报道引述世卫最近数字：疫情自 5 月以来已造成 6,000 人以上死亡，记录病例超过 12,000 例，目前仍有近 1,200 名患者在隔离或治疗中心。谭德塞还提到，上个月坎廷村遇袭后，5 名埃博拉患者和 1,000 多名高风险接触者在 34,000 名逃难者当中；星期六又有两名运送医疗物资的司机被杀。无国界医生组织上月曾警告，本应用于应对疫情的资金没有到达一线。文中的病例和死亡数字均来自世卫近期口径，不是本期独立统计。

**[Gadi Eisenkot Says He Is Ready to Form New Government in Israel](https://www.nytimes.com/2026/12/06/world/middleeast/israel-government-gadi-eisenkot-prime-minister-netanyahu.html)**（《纽约时报》RSS，时间为 2026-12-07 07:15:31 Asia/Shanghai）摘要写，反对派领导人加迪·艾森科特（Gadi Eisenkot）表示已准备好组建新政府；若能把脆弱的联盟维持到议会表决，他可能在数日内取代总理内塔尼亚胡。正文页本期未打开，细节只根据 RSS 摘要转述，尚未用原文核对。同日 RSS 还有 [Ukraine’s General Drapatyi Sees “No Reason” for Talks With Russia](https://www.nytimes.com/2026/12/06/world/europe/ukraine-army-commander.html)（摘要称迈哈伊洛·德拉帕蒂中将上任后首次发布会表示前线已经稳定，并称「absolutely no reason」与俄罗斯谈判）以及 [Yemen’s Houthis Hit Saudi Skyscraper in Riyadh](https://www.nytimes.com/2026/12/06/world/middleeast/houthi-riyadh-tower-strike.html)（摘要称胡塞武装星期天袭击利雅得一座摩天楼，当局称无人受伤，这是过去一个月里第五次损坏该地办公楼），同样只保留标题与摘要，不补充未见正文的细节。

**续报：OpenAI 与 Anthropic 的密码学研究。** 昨日已写两家实验室的联合声明。本期 BBC 中文简体正文页 [OpenAI与Anthropic表示，其研究发现促使美国发布加密技术警告](https://www.bbc.com/zhongwen/articles/cr5y14z96pgeo/simp)（RSS 时间为 2026-12-06 12:35:43 Asia/Shanghai）把这条线又接回 NSA 的警告：两家公司称，各自在测试未发布模型时发现了保护敏感数据系统中的弱点，并说这些发现促使美国国家安全局在 12 月 2 日（星期三）发出可能对网络安全构成「重大威胁」的警告。他们未说明现有加密可能如何被破解，并重申支持加速转向后量子密码，同时把自身迁移提前到 2027 年上半年。报道还写，唐宁街称英国拥有「全球最强大的防御之一」，敦促公众保持设备更新，并强调「并无迫在眉睫的风险」；首相安迪·伯纳姆（Andy Burnham）则说需要关注人工智能发展的速度，但不必「惊慌」。这是对已报声明的后续转述，不是另一份新的联合声明。

**[AI人工智慧能破解数学界最大谜团，但谁有资格获得100万美元奖金呢？](https://www.bbc.com/zhongwen/articles/crpdw62973w3o/simp)**（BBC 中文，简体正文页可打开，RSS 时间为 2026-12-06 10:18:53 Asia/Shanghai）报道写，土耳其裔美国数学家莱文特·阿尔珀格（Levent Alpöge）宣称，他在今年 11 月使用 Anthropic 尚未发布的 Claude 版本，解决了已困扰数学界 160 多年的黎曼猜想；克莱数学研究所主席马丁·布里奇森（Martin Bridson）对 BBC 说，「讨论仍在进行。我们尚未决定」，因为正式验证程序尚未完成，这是前所未有的情况。报道并提到，OpenAI 曾在 9 月宣布可能已解决另一道千禧年问题纳维－斯托克斯方程，但反应更负面，且「仍未经人类以与黎曼猜想相同的可信程度加以验证」。牛津大学数学家、菲尔兹奖得主詹姆斯·梅纳德（James Maynard）对这一消息表示兴奋，同时也谈到人工智能安全与对齐的忧虑。需要明确的是：这是媒体对一项尚未完成正式验证的宣布的报道，本期不把黎曼猜想写成已经被数学界确认解决。

## 4. Hacker News 近期文章

抓取 Algolia 接口 https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30 ，采集约在 2026-12-07 07:32 Asia/Shanghai（UTC+8）。以下先写最热或讨论较多、并已打开原文的条目；其余首页条目用短列表列出。腾讯混元数学研究页返回少见的 HTTP 567，未能打开，故只保留标题与讨论链接，不编造论文结论。《寄存器》关于古腾堡计划的报道页打开后几乎没有正文，相关条目也只保留标题。

**[LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)**（[HN](https://news.ycombinator.com/item?id=50783703)，606 分，265 评，2026-12-06 21:36:11 Asia/Shanghai）一份 GitHub Gist 把大模型生成界面里的装饰比作电影里「没有动机的镜头运动」：为滚动而做的视差、发光的紫色球体、玻璃拟态和多余的元数据眉题。作者认为，模型会收敛到 2019–2024 年间 Tailwind 和 Dribbble 教程的统计平均值，再加上人类评估往往奖励看起来费力、花哨的输出。核心建议是：如果一个装饰不能传达状态变化或把注意力引向高优先级动作，就把它删掉。

**[The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)**（[HN](https://news.ycombinator.com/item?id=50779419)，544 分，170 评，2026-12-06 08:06:28 Asia/Shanghai）Arjun Kumar 的文章把理查·萨顿的「苦涩的教训」用到智能体记忆上。作者认为，与其做大量人工设计的压缩式记忆系统，不如让智能体用 SQL 和搜索去查询自己的不可变事件日志；他们声称这种方法在主要记忆基准上达到或匹敌专用系统，并随模型能力扩展。文章把「在查询时再压缩」说成优点，因为预先压缩会丢掉对后续任务有用的信息。文中的「SOTA」和基准结论是作者自己的实验主张。

**[Local models are good enough now](https://www.potluria.com/blog/local-models-are-good-enough-now)**（[HN](https://news.ycombinator.com/item?id=50783316)，483 分，399 评，2026-12-06 20:32:50 Asia/Shanghai）一篇个人经验文。作者写，Qwen3.8-27B 发布后，他不再依赖 Claude 订阅，因为这个开源权重模型「anecdotally」已经能解决他遇到的几乎所有任务；后来测试的 Inkling 2 Mini 也被他称为「good enough」的美国模型。他讨论的「够用」条件包括：量化后能在 24GB 显卡上运行、支持视觉输入，以及 8-bit KV 缓存能放下超过 20 万 token。文中提到阿里巴巴又发布了一个小型 MoE 模型，但作者明确说自己尚未严格测试，本期也不把那句顺带一提写成独立评测。硬件价格和量化效果的判断，都是作者的个人观察。

**[Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to the FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi)**（[HN](https://news.ycombinator.com/item?id=50787332)，321 分，183 评，2026-12-07 04:21:36 Asia/Shanghai）《新共和》转述的调查报道称，商务部长霍华德·勒特尼克（Howard Lutnick）对英伟达芯片相关调查的介入，严重到副手转向联邦调查局。文章写，有消息源告诉 CBS，对英伟达芯片流向其他公司的「investigations」在与黄仁勋及英伟达首席律师蒂姆·泰特（Tim Teter）会面后被「macheted down」；一名消息源还称泰特一天与凯斯勒（Kessler）通话数次。勒特尼克的发言人对 CBS 表示，有关他干预案件的说法「completely false」。黄仁勋星期四在参议院银行委员会的证词中否认违反出口管制。这些细节来自转述中的匿名消息源和当事方否认，不是已判决的调查结论。

**[Intel confirms Hyper-Threading flaw in several CPUs](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m)**（[HN](https://news.ycombinator.com/item?id=50781892)，297 分，140 评，2026-12-06 15:53:47 Asia/Shanghai）一篇汇总 TechPowerUp 等来源的报道写，英特尔在 2026 年 11 月的规格更新中记录了一项超线程缺陷，影响 Alder Lake、Raptor Lake（含 Refresh）、Meteor Lake 以及部分 Core Ultra 200U 处理器。问题被描述为：在特定微架构条件下，执行长延迟指令时，同一物理核上的一个逻辑线程会延迟另一个逻辑线程的指令执行。英特尔将硅层面修复标为「No Fix」，并提到主板固件更新可能缓解；报道同时写，英特尔没有说明触发指令、出现频率或实际性能影响。这与此前 Raptor Lake 电压不稳问题不是同一条勘误。

**[How Hot Are Mitochondria?](https://matthewleighton.substack.com/p/how-hot-are-mitochondria)**（[HN](https://news.ycombinator.com/item?id=50716565)，280 分，109 评，2026-12-01 23:58:51 Asia/Shanghai）Matthew Leighton 的科普长文重上首页。他回顾 2018 年一项实验：研究者测量线粒体温度约为 50℃，而细胞其余部分约 38℃；但传热估算认为，活细胞内部出现这么大的温差在物理上几乎不可能（文中说相差约 8 个数量级）。这一矛盾被称为「热线粒体悖论」。文章从「热」究竟意味着什么讲起，强调这仍是尚未解决的问题，而不是已经测出了确定的细胞器温度。

**[Mt. Gox still hasn't finished paying creditors, 12 years on](https://blog.everstrike.io/mt-gox-repayment-timeline/)**（[HN](https://news.ycombinator.com/item?id=50784058)，225 分，161 评，2026-12-06 22:28:54 Asia/Shanghai）Gert Nygaard 根据 Blockhead 等报道梳理 Mt. Gox 清偿时间线：受托人第四次把还款截止日期推迟到 2027 年 10 月 31 日。文章写，约四分之三的比特币在首次还款后一年内已经付出，其余部分此后几乎没有再动；Arkham Intelligence 估算，遗产钱包在 2026 年 10 月仍持有约 34,387 BTC，大约相当于清偿开始前 141,000 BTC 的 24%。这些链上数字是文章所引估算，不是受托人官方报表。

**[How fast can you break an elliptic curve?](https://ecdlp.live/)**（[HN](https://news.ycombinator.com/item?id=50785772)，196 分，60 评，2026-12-07 01:44:04 Asia/Shanghai）ecdlp.live 把不同位宽的椭圆曲线离散对数当成每日速度跑和「金丝雀」看板，从 36 位浏览器热身题排到 P-256、secp256k1、Ed25519 以及 BLS12-381 等生产曲线，并给出 Pollard's rho 等工作量数量级。页面由 cryptography.consulting 维护，并指向开源 Rust 命令行工具。它是一份跟踪「实际能多快被破解」的实验看板，不是声称生产曲线已被攻破。

**[Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)**（[HN](https://news.ycombinator.com/item?id=50785466)，76 分，26 评，2026-12-07 01:08:35 Asia/Shanghai）谷歌开发者博客 12 月 3 日的公告写，开发者现在可以在对话中途更新系统指令或工具，同时保持提示缓存不被作废。文章把这一能力定位为 Interactions API 的预览功能，理由是长程智能体往往会经历规则、权限和可用工具的变化，过去改一次系统指令就要让缓存失效。功能边界以官网说明为准。

**[Making open-source models reliable research assistants for mathematicians](https://hy.tencent.ai/research/hymath?langVersion=en)**（[HN](https://news.ycombinator.com/item?id=50784883)，720 分，276 评，2026-12-07 00:04:41 Asia/Shanghai）这是采集时首页点数最高的条目，但原文页两次均返回 HTTP 567，未能打开。这里只保留英文标题、链接和讨论热度，不转述未见页面的技术结论。

其余首页条目：

- [Cracking the cryptogram in a Zürich law firm's window](https://www.dogatekin.com/blog/zurich-cryptogram/)（[HN](https://news.ycombinator.com/item?id=50785014)，368 分，65 评）：解开苏黎世一家律师事务所橱窗里的密码。
- [I randomly started caring about coconut water](https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html)（[HN](https://news.ycombinator.com/item?id=50716851)，257 分，172 评）：一篇关于椰子水的个人长文再次回到首页。
- [Evidence for the Tomb of Alexander the Great at Alexandria's Shallalat Gardens](https://www.academia.edu/182065274/The_Sema_of_Alexandria_Archaeological_Architectural_and_Topographical_Evidence_for_the_Monumental_Mausoleum_at_the_Shallalat_Gardens)（[HN](https://news.ycombinator.com/item?id=50728683)，147 分，25 评）：关于亚历山大陵墓位置的学术论文。
- [Making It Easier to Build and Ship Games on Xbox](https://news.xbox.com/en-us/2026/12/02/making-easier-build-and-ship-games-xbox/)（[HN](https://news.ycombinator.com/item?id=50737051)，141 分，63 评）：原文页本期返回 403，只保留标题。
- [Trump Waived the Pollution Rules at a Texas Plant. It's Spewing Carcinogens](https://www.nytimes.com/2026/12/06/climate/port-neches-chemical-trump-waiver-tests.html)（[HN](https://news.ycombinator.com/item?id=50787563)，139 分，53 评）：本期未打开《纽约时报》正文，只保留标题。
- [Project Gutenberg stuck offline after vandal turns book pages into link farm](https://www.theregister.com/security/2026/12/04/project-gutenberg-stuck-offline-after-vandal-turns-book-pages-into-smut-link-farm/5314326)（[HN](https://news.ycombinator.com/item?id=50785118)，125 分，43 评）：《寄存器》页面本期几乎没有正文，只保留标题。
- [Using Kindle Paperwhite first gen (5th gen) in 2026](https://issei.space/blog/kindle-paperwhite-5th-gen-2026/)（[HN](https://news.ycombinator.com/item?id=50785178)，83 分，66 评）：在 2026 年继续使用初代 Paperwhite 的经验。
- [Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/)（[HN](https://news.ycombinator.com/item?id=50788058)，53 分，6 评）：恩尼格玛机的交互讲解。
- [Learnings from running an LLM honeypot network](https://vectoral.com/blog/llm-honeypot-network)（[HN](https://news.ycombinator.com/item?id=50787125)，48 分，11 评）：运行大模型蜜罐网络的经验。
- [OpenAI trails internal targets in year-end push to increase revenue](https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56)（[HN](https://news.ycombinator.com/item?id=50759372)，46 分，49 评）：《华尔街日报》标题称 OpenAI 年末增收落后于内部目标，本期未打开付费正文。
- [Mirage: VLM and OCR and Detection and Segment and Decide in 22 MB](https://cactuscompute.com/blog/mirage)（[HN](https://news.ycombinator.com/item?id=50785139)，57 分，12 评）：一个体积约 22MB 的视觉模型项目介绍。
- [Claude now burns your own tokens preparing bug reports for Anthropic](https://twitter.com/game00dev/status/2129709935953076495)（[HN](https://news.ycombinator.com/item?id=50788769)，19 分，3 评）：一条关于 Claude 使用用户自己的 token 准备缺陷报告的帖文。
- [Lisp machines refuse to stay consigned to the parentheses of history](https://www.theregister.com/os-platforms/2026/12/06/lisp-machines-refuse-to-stay-consigned-to-the-parentheses-of-history/5314377)（[HN](https://news.ycombinator.com/item?id=50788056)，27 分，4 评）：《寄存器》谈 Lisp 机器并未完全成为历史。
- [Open source firmware for MediaTek MT7601U USB WiFi cards](https://github.com/matu6968/open-mt7601u-fw)（[HN](https://news.ycombinator.com/item?id=50788025)，27 分，0 评）：MT7601U 网卡的开源固件。
- [Chrome's P-256 CA distrust is about the intermediate's key, not your site key](https://cybersecuritynewsreport.com/2026-12-04-chrome-p256-ca-key-distrust-march-2027-check-your-chain.html)（[HN](https://news.ycombinator.com/item?id=50762109)，15 分，0 评）：解释 Chrome 计划不信任的是证书链中的 P-256 中间密钥，并不等于站点自身的密钥；与近日后量子迁移讨论相关，本期不把未打开的转载页写成官方时间表的新确认。

## 5. X 热门与科技圈

X 趋势采集约在 07:33–07:34 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）、美国（23424977）和中国（23424781）。星期一早晨的全球和美国热榜几乎被美式橄榄球和足球占领，如 [Josh Allen](https://x.com/search?q=Josh%20Allen)、[Bills](https://x.com/search?q=Bills)（约 7.4 万次提及）、[Bengals](https://x.com/search?q=Bengals)、[Browns](https://x.com/search?q=Browns)、[Giants](https://x.com/search?q=Giants)、[Bears](https://x.com/search?q=Bears)，以及西班牙和阿根廷足球相关的 [Betis](https://x.com/search?q=Betis)、[River](https://x.com/search?q=River)（约 10.9 万次提及）。中国区趋势与全球高度重合，没有单独形成一组本地话题。

科技圈的讨论大多不在地区热榜上，而在新闻摘要和节目里。X 新闻摘要 [NSA Weighs AI Curbs on Cryptography Research Amid Singularity Warnings](https://x.com/i/trending/2129632873653412006)（更新时间 2026-12-06T23:11:48Z，合 2026-12-07 07:11:48 Asia/Shanghai）把两件事放在一起：萨姆·奥特曼在 a16z 播客里谈到奇点和科学加速，以及有关美国官员可能限制人工智能密码学研究的说法。前一件的节目本身见油管栏目，本期依据官方简介来写，不把平台摘要里的转述当成逐字引语。后一件本期没有打开 NSA 或国会的官方页面，只把它记作平台内的汇总，不当成已经发布的新管制。与昨日已报的密码学联合声明相关的另一则摘要是 [Chrome to Reject P-256 Keys Starting March 2027 Over AI-Discovered Crypto Weaknesses](https://x.com/i/trending/2128747974859850090)，称 Chrome 计划从 2027 年 3 月 15 日起对使用 P-256 证书颁发机构密钥的站点给出整页警告；具体影响范围和官方日历仍应以谷歌自己的说明为准，本期未把它升级成已核验的产品变更公告。

[Bitcoin Rebounds Above $46,000 After AI Fears Spark Weekend Drop](https://x.com/i/trending/2129534987368358383) 是周末加密货币下跌的续报。摘要称比特币在周末一度靠近 4 万美元，12 月 6 日又回到 4.6 万美元上方。这些价位来自平台新闻摘要，本期未独立核对不同交易所的行情，不把其中任何一笔价格写成已证实的收盘或现价。阿里巴巴 Qwen4-35B-A3B 的讨论昨日已作为平台汇总写过，本期不再重写。关于 OpenAI 内部把收入优先级写进备忘录、或「P=BQP」一类说法，仍只在流传或已被否认的范围内，不当成新的官方发布。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-07 07:33:09 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#人民文艺为人民#](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%96%87%E8%89%BA%E4%B8%BA%E4%BA%BA%E6%B0%91%23)。实时榜中 [你转发的现场可能是AI造的](https://s.weibo.com/weibo?q=%E4%BD%A0%E8%BD%AC%E5%8F%91%E7%9A%84%E7%8E%B0%E5%9C%BA%E5%8F%AF%E8%83%BD%E6%98%AFAI%E9%80%A0%E7%9A%84) 带广告标识，并标有「辟谣」，不写入正文展开。

**[北京积雪厚到盖住实拍相机](https://s.weibo.com/weibo?q=%E5%8C%97%E4%BA%AC%E7%A7%AF%E9%9B%AA%E5%8E%9A%E5%88%B0%E7%9B%96%E4%BD%8F%E5%AE%9E%E6%8B%8D%E7%9B%B8%E6%9C%BA) / [大雪](https://s.weibo.com/weibo?q=%E5%A4%A7%E9%9B%AA)。** 这与中国气象局预报页里 12 月 6 日白天小雪、夜间中雪，以及昌平区扫雪稿是同一轮天气。热搜标题里的「盖住实拍相机」是社交平台上的直观说法，不是气象局提供的积雪深度读数；气温和预警仍以天气一节的官方来源为准。

**[12岁男孩踩死华人厨师最多只关18个月](https://s.weibo.com/weibo?q=12%E5%B2%81%E7%94%B7%E5%AD%A9%E8%B8%A9%E6%AD%BB%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E6%9C%80%E5%A4%9A%E5%8F%AA%E5%85%B318%E4%B8%AA%E6%9C%88)。** 与全球头条中纽约地铁袭击为同一事件。热搜把尚未宣判的刑期写成「最多只关 18 个月」，这一判断本期没有在 BBC 报道里得到对应的法院结论，只作为平台上的情绪概括，不写成已经发生的判决。

**[莫斯科再遭大规模无人机袭击](https://s.weibo.com/weibo?q=%E8%8E%AB%E6%96%AF%E7%A7%91%E5%86%8D%E9%81%AD%E5%A4%A7%E8%A7%84%E6%A8%A1%E6%97%A0%E4%BA%BA%E6%9C%BA%E8%A2%AD%E5%87%BB)。** 热搜出现了这一表述，本期打开的 BBC 与《纽约时报》RSS 头条中没有对应的可核对稿件，不把热搜词本身写成已证实的战报。

**[美股交易将与A股重合3.5小时](https://s.weibo.com/weibo?q=%E7%BE%8E%E8%82%A1%E4%BA%A4%E6%98%93%E5%B0%86%E4%B8%8EA%E8%82%A1%E9%87%8D%E5%90%883.5%E5%B0%8F%E6%97%B6)。** 热搜提出美股与 A 股交易时段将有 3.5 小时重合。本期未核对交易所或监管机构的官方公告，不把它写成已经落地的交易制度改革。

**[摩尔线程 MTTS5000](https://s.weibo.com/weibo?q=%E6%91%A9%E5%B0%94%E7%BA%BF%E7%A8%8B%20MTTS5000) / [国产旗舰总和不及iPhone18](https://s.weibo.com/weibo?q=%E5%9B%BD%E4%BA%A7%E6%97%97%E8%88%B0%E6%80%BB%E5%92%8C%E4%B8%8D%E5%8F%8AiPhone18) / [小米澎程N70闯1000辆电动车](https://s.weibo.com/weibo?q=%E5%B0%8F%E7%B1%B3%E6%BE%8E%E7%A8%8BN70%E9%97%AF1000%E8%BE%86%E7%94%B5%E5%8A%A8%E8%BD%A6)。** 科技消费话题集中在国产芯片、旗舰手机对比和车辆相关讨论。这些条目本期没有打开可核对的产品页或测试稿，不补写未见来源的规格或实测数字。

**[特朗普嘲笑伊朗总统穿棉衣办公](https://s.weibo.com/weibo?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%98%B2%E7%AC%91%E4%BC%8A%E6%9C%97%E6%80%BB%E7%BB%9F%E7%A9%BF%E6%A3%89%E8%A1%A3%E5%8A%9E%E5%85%AC) / [比特币强劲反弹](https://s.weibo.com/weibo?q=%E6%AF%94%E7%89%B9%E5%B8%81%E5%BC%BA%E5%8A%B2%E5%8F%8D%E5%BC%B9)。** 前者是社交平台对言论的概括，本期未打开原话出处；后者与 X 上的周末行情续报是同一条线，价格仍未独立核对。

娱乐和体育速览：国乒混团世界杯相关条目占了很大一块，包括「孙颖莎把张本美和打到快哭了」「王楚钦vs张本智和」「国乒8比1日本夺冠」「国乒混团夺冠与五星红旗合影」等；此外还有浪琴与杨紫代言风波、吃播「邓炫疯」假吃争议、陆毅女儿长相讨论、吴宜泽英锦赛，以及尖叫之夜余波。这些不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页解析近约 7–10 天、时长约 15 分钟以上的访谈。Lex Fridman、Dwarkesh Patel、Y Combinator、No Priors、The Pragmatic Engineer 和 All-In 近期符合条件的节目，均已在前几期写过，本期不再重写。Y Combinator 的 *We Built An AI Coworker At YC That You Can Use For Free* 发布于 2026-11-28 23:00:02 Asia/Shanghai，时长 13 分 30 秒，不足约 15 分钟的门槛，跳过。Acquired 近一个月没有新的长访谈。因此本期写三条新节目。

**[Inside tech’s fastest-growing role: Why everyone is hiring forward deployed engineers](https://www.youtube.com/watch?v=Xa6rrKzNTIg)**（Lenny's Podcast，1 小时 33 分 44 秒，发布时间 2026-12-06 05:30:19 PT，合 2026-12-06 21:30:19 Asia/Shanghai）官方简介把「forward deployed engineer」称作科技行业增长最快的岗位，并写「job postings up 400% in the past year」——这是节目简介中的说法，不是本期独立统计。嘉宾是 Serval 的驻场软件工程负责人 Jack Gaul；简介称他是第 8 名员工，并参与搭建了 FDE 组织，还写 Serval「now valued at over $3 billion」「has never hired a product manager」，这些同样是出品方的介绍。节目录于 2026 年 11 月 19 日。章节包括：这一角色实际做什么、需求为何上升、核心技能、如何说不，以及产品经理是否应该转向部署岗位。本期只根据官方简介和章节目录写 brief，不编造对谈内容。

**[Sam Altman on Why The Future is Getting Harder to Predict](https://www.youtube.com/watch?v=oXqDllZfe5g)**（a16z，46 分 29 秒，发布时间 2026-12-06 08:13:59 PT，合 2026-12-07 00:13:59 Asia/Shanghai）官方简介写，萨姆·奥特曼与 a16z 联合创始人本·霍洛维茨（Ben Horowitz）、埃里克·托伦伯格（Erik Torenberg）对谈。简介把奥特曼的判断概括为：人类正处在奇点前夜，最奇怪的地方或许是机器以机器的速度工作，而社会仍按人的速度适应；数学能力的迅速提高改变了他对密码学和递归自我改进的看法，他也谈到或许需要限制人工智能相对人类变得「更聪明」的程度。章节目录依次为：为何人工智能在倒逼新的加密、为何 OpenAI 希望给智能设上限、实验室是否应当放慢自我改进、数学上的「surprise year」、生物学与「新文艺复兴」、智能体集群，以及美国人何以对人工智能感到沮丧。简介里「compress 1,000 years of invention into a year」是出品方对谈话的概括，不是本期逐字核对过的原话；与密码学有关的部分，已在全球头条中依据联合声明和 BBC 中文报道写过，这里不把节目简介再展开成另一套技术结论。

**[NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026](https://www.youtube.com/watch?v=w-qJVSKI0zk)**（Latent Space，1 小时 27 分 57 秒，发布时间 2026-12-06 09:19:47 PT，合 2026-12-07 01:19:47 Asia/Shanghai）在悉尼 NeurIPS 之前，alphaXiv 的 Rehaan Ahmad、Lino Le Van、Daniel Kim 与 swyx、Vibhu Sapra 一起梳理他们的 2026 年百篇论文。官方简介写，他们先看 alphaXiv 上实际被阅读的论文，再询问研究者哪些被排名漏掉。五人各自的选篇是：Rehaan 的 *Finetuning with Sampling*，Lino 的 LeJEPA，Daniel 与 swyx 都选择了 Recursive Language Models，Vibhu 选择 Xiaomi MiMo-V2.6。章节还覆盖推理与自蒸馏、推理加速、循环 Transformer 与 Mamba-3、DeepSeek-V4.1-Flash、可解释性，以及机器人与世界模型。论文取舍和「Top 100」都是节目与 alphaXiv 的编选，不是会议官方排名。

## 8. 本月阅读与今日书摘

今天是星期一。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。具体安排见仓库 [docs/reading-plan-2026-11.md](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md) 与站点 [本月阅读](/reading/)。

## 9. 今日总结

星期一的早报仍写在开盘前：黄金较上一期略升，中间价和 A 股沿用星期五已经收好的官方数字。北京刚下过一轮雪，气象局实况接口在采集时还停在昨晚 8 点那一笔：−1.1℃，湿度 96%；今天的预报则转到阴天，最高只有 1℃。昌平栏里，史各庄街道的扫雪稿和十三陵的雪景特写，把这场雪从预报里落到了街上。国际新闻一边是舒默宣布不再竞选、邦迪海滩的周年纪念，一边是纽约为梁杰财举行的游行，以及加沙、尼日利亚高原州和刚果（金）疫情这些仍在加重的消息。技术圈里，Hacker News 把勒特尼克是否干预英伟达调查、本地模型是否已经「够用」，和智能体记忆要不要少做一点人工设计放在同一块屏幕上；更值得记住的，或许是 a16z 那期访谈简介里的判断——机器可以按机器的速度往前走，社会未必跟得上。阅读上，12 月的《人件》分期文稿还没写进计划，不硬塞章节。
