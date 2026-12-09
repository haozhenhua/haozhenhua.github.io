---
layout: post
title: "早报 · 2026-12-10"
date: 2026-12-10 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-10 07:38:00 Asia/Shanghai (UTC+8)"
permalink: /2026/12/10/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 10 日（星期四）的定时早报。金融市场、天气、微博热搜、Hacker News 与国际 RSS 的采集约在 07:29–07:30 Asia/Shanghai（UTC+8）；海淀区、昌平区本地新闻列表与原文页约在 07:30；油管频道页约在 07:30，节目页约在 07:33 再取发布时间、时长和官方简介；X 热榜与平台新闻摘要约在 07:29–07:37。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。《卫报》World RSS 返回 403；路透社 www.reuters.com/world/rss 返回 401，美联社世界新闻页返回 403，这三家本期不列入。《纽约时报》World RSS 可用，但该站正文页本期返回 403，相关条目只根据 RSS 标题与摘要改写。BBC 中文 RSS 条目链接为繁体路径，对应简体正文页可以打开，本期按简体正文页整理。写稿时仍在 09:15 人民币中间价和 09:30 A 股开盘之前：人民币中间价采用 12 月 9 日已公布的官方中间价，A 股采用 12 月 9 日收盘价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报的同源读数计算。人民币中间价与 A 股若来源已给出官方涨跌，变化栏仍以官方口径为主。今天是星期四，采集时尚在当日官方中间价和常规开盘之前，数值栏采用最近一次已公布的官方读数，并标明所属日期。本期快照将一并写入 docs/brief-memory/finance-history.json。东方财富行情接口本期返回 502，A 股以腾讯财经为主要来源，并以新浪财经交叉核对。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,830.48 美元/盎司 | 较上一期早报（2026-12-09 07:36:26 Asia/Shanghai (UTC+8)）+74.62（+1.99%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3830.47998，报价单位为美元/盎司；接口 updatedAt 为 2026-12-09T23:29:07Z（合 2026-12-10 07:29:07 Asia/Shanghai）。上一期早报入库的同源读数为 3,755.86。 | 采集 2026-12-10 07:29 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.7081 | 较上一发布日（2026-12-08）的 6.7062 上调 0.0019 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。采集时尚在 12 月 10 日 09:15 之前，当日中间价尚未公布，本条为 12 月 9 日（星期三）已公布的中间价，不是对今日的预测。接口时间戳 tstext 为 2026-12-10 07:29:35。同批返回的上一发布日为 12 月 8 日的 6.7062。 | 采集 2026-12-10 07:29:35 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.684937 | 较上一期早报（2026-12-08 08:02:31 Asia/Shanghai (UTC+8)）+0.005234（+0.08%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径，不可混算。time_last_update_utc 为 Wed, 09 Dec 2026 00:02:32 +0000（合 2026-12-09 08:02:32 Asia/Shanghai）；time_next_update_utc 为 Thu, 10 Dec 2026 00:35:42 +0000（合 2026-12-10 08:35:42 Asia/Shanghai），采集时尚未到达，故仍是 12 月 9 日这次日更。上一期早报入库的市场化参考汇率为 6.679703，其接口日更为 12 月 8 日。 | 采集 2026-12-10 07:29 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,635.07 | 较昨收 3,639.59 −4.52（−0.12%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001) 返回 12 月 9 日（星期三）收盘价，开盘 3,630.07，最高 3,644.24，最低 3,613.72，行情时间戳 20261209161427。采集时尚在 12 月 10 日常规开盘之前，本期采用该日收盘而非尚未发生的当日开盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001,sh000001,sz399001) 交叉核对为 3,635.0712、−4.5236、−0.12%，价格一致。东方财富本期返回 502，未能交叉核对。 | 采集 2026-12-10 07:29 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,667.45 | 较昨收 10,768.18 −100.73（−0.94%） | 同一组腾讯财经接口，12 月 9 日收盘价，开盘 10,685.66，最高 10,754.40，最低 10,603.30，行情时间戳 20261209161427。新浪财经交叉核对为 10,667.45、−100.726、−0.94%，一致。东方财富同期不可用。 | 采集时间同上 |

黄金较上一期早报回升约 2%，幅度大于上一期约 1% 的回落，把那次回落收了回来并且更高。市场化参考汇率较上一期略走高，12 月 9 日官方中间价较 12 月 8 日上调 0.0019，两个口径方向相同，但仍不可互相加减。A 股是 12 月 9 日那一组已公布的官方收盘：上证小幅回落约 0.1%，深成指回落约 0.9%，不是对今日开盘的预测。微博热搜另有「美联储加息落地金价跳水」，那是平台话题措辞；本期黄金读数相对上一期早报是上升的，不把热搜措辞当成这一栏的涨跌结论。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；主接口 [weather.cma.cn/api/weather/view?stationid=54511](https://weather.cma.cn/api/weather/view?stationid=54511) 本期返回成功。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，也不把其他来源的空气质量写进这组预报。日预报对象没有单独给出全天降水量字段，不编造雨量。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/10 07:15）：气温 −3.3℃，体感 −6.3℃，西北风、风力「微风」、风速 0.8 米/秒，湿度 50%，气压 1023.0 百帕，降水量 0.0。采集时间为 2026-12-10 07:29 Asia/Shanghai（UTC+8）。预警列表有一条：北京市气象台 2026 年 12 月 9 日 16 时 00 分发布道路结冰黄色预警信号。

**今日（12 月 10 日，星期四）预报：** 白天小雪，最高 0℃，北风微风；夜间晴，最低 −8℃，北风微风。

**未来 2–3 天展望：**

- 12 月 11 日：白天多云，最高 −1℃，东北风微风；夜间多云，最低 −8℃，北风微风。
- 12 月 12 日：白天多云，最高 −1℃，北风微风；夜间多云，最低 −7℃，北风微风。
- 12 月 13 日：白天晴，最高 0℃，东北风微风；夜间晴，最低 −10℃，北风微风。

公开页与接口均标明站点为「北京」。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重。海淀区 12 月 9 日的海淀动态、部门动态和街镇动态各有新稿；昨日写过的民生调研与传达党代会精神的常务会议不再重写。昌平区 APP 新闻栏在 12 月 9 日更新了社区便民、养老志愿服务和北七家镇精神文明建设稿，另有 12 月 8 日的对口支援对接；党代会分团讨论有 12 月 9 日的后续稿，写成续报。

#### 海淀区

**[殷勇在海淀区调研科学智能发展工作时强调 加快推动人工智能赋能科学研究 建设全球科学智能创新中枢](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261209_4839007.shtml)**（北京日报，页面日期 2026-12-09 09:13）稿件写，市委副书记、市长殷勇日前在海淀区调研科学智能。他察看了京仪智能科技的人工智能原生科研仪器、由深势科技设计承建的海淀科学发现自主实验室，以及百图生科的产品展示，并了解北京量坤科技参与科学智能发展的情况。他强调要系统推进模型、数据、仪器、实验室和应用场景等要素协同，围绕药物发现、合成生物等方向打造标杆自主实验室。

**[区领导围绕“落实区第十四次党代会精神，以高质量党建引领高质量发展”调研宣传思想文化系统工作](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261209_4839004.shtml)**（海淀时报，2026-12-09 09:01）稿件写，12 月 8 日区委书记王少峰调研宣传思想文化系统，并主持区委专题会，区委副书记肖丹参加。区领导察看中关村创新之路主题展，以及三山五园文化艺术中心正在展出的《山水连城——海淀历史文物展》，稿件写该展以三百余件（套）出土文物呈现海淀从新石器时代至清代的轨迹。王少峰提出聚力建设创新之城、机遇之城、场景之城、幸福之城，并提到打造文化海淀城市智能体、深化书香海淀。

**[区政府召开常务会议 研究消防安全工作等事项 区长许心超主持会议](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261209_4839003.shtml)**（海淀时报，2026-12-09 08:59）稿件写，12 月 8 日区政府常务会议研究消防安全工作等事项，区长许心超主持。会议要求排查整治安全隐患，加强网格治理和闭环管理，用好区智慧消防应用平台，并开展重点关爱对象摸排走访。这与 12 月 8 日那次传达党代会精神的常务会议不是同一篇稿。

**[海淀区生态环境智能选址工具上线！ 项目选址“一查便知”](https://zyk.bjhd.gov.cn/ywdt/bmdt/202612/t20261209_4839338.shtml)**（区生态环境局，2026-12-09 17:55）海淀区生态环境局推出智能选址工具，以生态环境分区管控「一张图」为基础，免费向公众开放，无需注册。用户选择建设性质、位置和行业后点击「一键分析」，系统按禁限目录、外商投资准入、生态保护红线与水源保护区、「两线三区」、环评分类和排污许可等环节生成选址准入分析报告。稿件写研判依托 43 个 GIS 图层、86 个生态环境管控单元和 1779 条行业对应关系；报告结论供参考，是否准予建设以审批部门意见为准。入口包括「北京海淀」微信小程序和海淀网专题页。

**[海淀镇打造沉浸式宪法宣传周活动](https://zyk.bjhd.gov.cn/ywdt/jzdt/202612/t20261209_4839335.shtml)**（海淀时报，列表日期 2026-12-09）海淀镇以「对话新领域」为题开展「与谈」微论坛，邀请律师、法学专家与科创企业顾问讨论平台经济中的新争议。镇里推出普法 IP「海晓法」及系列短视频《海晓法说法》，现场设宪法嘉年华体验区，包括 AI 报纸机、AI 普法调解员等互动项目。

#### 昌平区

**续报：昌平区第七次党代会分团讨论。** [各代表团热烈讨论党代会报告](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120915510154769/index.html)（北京昌平 APP，2026-12-09 16:06）稿件写，党代会期间代表们继续分团讨论报告，并酝酿七届区委委员、候补委员和七届区纪委委员候选人建议名单，讨论大会选举办法（草案）。讨论内容包括建设「四区」、做强现代化产业集群、推进城市综合性更新、系统提升城市治理水平等。昨日已写 12 月 8 日开幕会后的分团讨论，本条是继续讨论并进入候选人建议名单酝酿的续报。同日前后的[区领导参加区第七次党代会分团讨论](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120821090862885/index.html)记录区领导到各代表团，本期不另展开。

**[我区与青海省玉树藏族自治州曲麻莱县对接对口支援工作](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026120820251230972/index.html)**（北京昌平 APP，2026-12-08 20:40）12 月 8 日，区长刘晓东与曲麻莱县委书记王拉加、县长贺宝元座谈，对接对口支援。刘晓东表示，下一步将在教育上选派优质师资，在产业消费上助力曲麻莱农牧产品拓宽销路，在文旅上常态化推介当地生态与民族文化，并做实人力资源和医疗卫生帮扶。

**[“邻小帮”搭台、共建单位出力 回龙观街道这个社区把便民服务办成了“冬日大集”](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120915531494089/index.html)**（北京昌平 APP，2026-12-09 16:08）回龙观街道融泽家园二区南区社区依托「邻小帮」全民共治体系，联动共建单位办起冬日便民服务，包括 5 元理发、免费测血压、手机贴膜、普惠保咨询、反诈宣传和邻里生日会。稿件把这次活动写成回龙观街道「微网精治12345」模式在社区的落地。

**[公共文明引导员走进养老中心 以志愿善举传递敬老温情](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120915560710099/index.html)**（北京昌平 APP，2026-12-09 16:11）昌平区公共文明引导员回龙观中队走进回龙观街道金榜园怡昕养老中心，为行动不便的老年居民理发、修剪指甲、整理衣衫，并陪老人聊天。

**[双线赋能聚文明 北七家镇未来会客厅激活精神文明建设新活力](https://www.bjchp.gov.cn/cpqzf/ywdt26/zwxmt/apptt/2026120915524523627/index.html)**（北京昌平 APP，2026-12-09 16:07）北七家镇以未来会客厅为核心，构建「线上融媒传播+线下空间服务」的精神文明建设方式。稿件写，围绕创城主题制作 36 条短视频，线上累计观看量超千人次，并面向社会招募跨界「空间主理人」40 余名。数字均出自 APP 稿。

## 3. 全球头条

《卫报》、路透社与美联社源本期不可用，已在文首说明。《纽约时报》只根据 World RSS 的标题与摘要改写。昨日已写过的德国选择党首次掌控萨克森-安哈尔特州政府、英伟达与 Megaspeed 芯片转运起诉、微软总裁谈人工智能安全等，不再重写。

**[Federal Reserve hikes US interest rate and signals further rises likely in 2027](https://www.bbc.co.uk/news/articles/cxlylp5lg25vo)**（BBC，发布 2026-12-09T21:02:37Z，合 2026-12-10 05:02 Asia/Shanghai）美国联邦储备委员会加息，并把利率区间上调至 4% 至 4.25%。报道写，这是在特朗普要求降息的压力下作出的决定。美联储主席凯文·沃什（Kevin Warsh）说，「We needed more action. That's why we voted unanimously to raise rates」。报道写，截至 10 月的一年通胀为 3.8%，接近美联储 2% 目标的两倍；多数联邦公开市场委员会成员认为 2027 年还需要再加息两到三次。特朗普回应称美联储「doing everything possible to kill the potentially Greatest Economy in the History of America」。

**[Rubio calls Ukraine's Zelensky 'ungrateful' for questioning Trump's support](https://www.bbc.co.uk/news/articles/c68943jnvq82o)**（BBC，发布 2026-12-09T19:07:19Z，合 2026-12-10 03:07 Asia/Shanghai；修订 2026-12-09T19:25:51Z，合 2026-12-10 03:25 Asia/Shanghai）美国国务卿鲁比奥在国务院说，泽连斯基质疑特朗普政府是否希望乌克兰赢得战争，是「ungrateful」。泽连斯基此前在采访中被问到这一点时回答「No. Of course they don't want this」。鲁比奥说，美国向乌克兰提供的援助超过世界上任何国家，并提醒不要假定战争会很快结束。

**续报：以色列艾森科特组阁。** [Israel's Eisenkot expands coalition ahead of vote as deal agreed with ultra-Orthodox party](https://www.bbc.co.uk/news/articles/c54gn4yvp32jo)（BBC，发布 2026-12-09T14:04:52Z，合 2026-12-09 22:04 Asia/Shanghai；修订 2026-12-09T21:41:34Z，合 2026-12-10 05:41 Asia/Shanghai）反对派领导人加迪·艾森科特与极端正统派政党圣经联合党（United Torah Judaism）签署联合协议。报道写，加上该党 7 席后，他在 120 席议会中掌握 54 席；要在定于星期四下午的信任投票中成为总理，还需要两个阿拉伯政党的 19 席弃权，这两个政党已承诺弃权。内塔尼亚胡一方的右翼、极右和宗教政党联盟报道写为 46 席。BBC 援引《国土报》称，联合协议的关键承诺包括两周内成立国家调查委员会，调查 2023 年 10 月 7 日哈马斯袭击前的安全失职。昨日早报只根据《纽约时报》RSS 作过一行线索，本条以 BBC 对正式提交联合协议和席位的报道为准。

**[Iran in public shutdown over flu outbreak and gas shortages](https://www.bbc.co.uk/news/articles/cm04w2vdw7d0o)**（BBC，发布 2026-12-09T05:21:32Z，合 2026-12-09 13:21 Asia/Shanghai；修订 2026-12-09T12:49:43Z，合 2026-12-09 20:49 Asia/Shanghai）伊朗政府宣布星期三一天的临时全国停摆，政府发言人法特梅赫·莫哈杰拉尼（Fatemeh Mohajerani）称目的是节约燃料并阻止流感传播。报道写，11 月和 12 月流感病例上升，学校关闭；总统佩泽希齐扬本周警告，由于美国对天然气基础设施的袭击，这个冬天会更糟。停摆针对政府机关和公共机构，学校和大学改为线上课；军队、警察和必要服务继续运转。

**[Houthi projectile hits Riyadh skyscraper injuring at least 13, Saudi officials say](https://www.bbc.co.uk/news/articles/cr782q4gv2glo)**（BBC，发布 2026-12-09T02:56:05Z，合 2026-12-09 10:56 Asia/Shanghai；修订 2026-12-09T10:33:42Z，合 2026-12-09 18:33 Asia/Shanghai）沙特官员称，利雅得王国中心大厦（Kingdom Tower）星期二夜间受损，至少 13 人受伤。沙特领导的联军说，两枚弹道导弹被拦截摧毁；目击者看到约 300 米高的建筑冒烟，尚不清楚是拦截碎片还是另一枚导弹击中。胡塞武装事先警告准备打击该塔。报道还写，星期天胡塞对另一座利雅得地标费萨利亚塔（Al Faisaliah Tower）的打击，当时联军称损失有限、无人受伤。12 月 7 日早报写过星期天那次袭击，本条是星期二夜间王国中心大厦受损并有伤者的另一起事件。

**[Flights cancelled across Japan after outage hits travel software firm Amadeus](https://www.bbc.co.uk/news/articles/cqkg5p9w8970o)**（BBC，发布 2026-12-09T10:23:58Z，合 2026-12-09 18:23 Asia/Shanghai；修订 2026-12-09T14:14:29Z，合 2026-12-09 22:14 Asia/Shanghai）日本超过 110 个航班因航空值机和行李系统故障取消。报道写，五家航空公司受影响，包括日本航空和全日空；它们说故障已解决，但延误和取消可能持续数日。西班牙 IT 公司 Amadeus 称，导致中断的系统故障不是网络攻击或安全入侵。据日本航空，日本超过 50 个机场、约 1.4 万名旅客受影响，包括东京羽田机场。BBC 中文同日有[航空旅客管理软件 Amadeus 故障波及香港日本](https://www.bbc.com/zhongwen/articles/cm62p6j8el7qo/simp)。

**[TikTok first company to be fined under Australia's social media ban](https://www.bbc.co.uk/news/articles/c64gn0jqnp09o)**（BBC，2026-12-09T11:01:36Z，合 2026-12-09 19:01 Asia/Shanghai）TikTok 成为澳大利亚 16 岁以下社交媒体禁令相关执法中第一家被罚款的公司。网络安全专员办公室 eSafety 指责其未按调查要求提交文件。罚款为 36.4 万澳元。TikTok 发言人称认真对待法律义务，并继续配合提交文件。总理阿尔巴尼斯说，如果今后仍不配合，这不会是最后一次罚款。

**[陈吉宁落马后，为何派副总理张国清赴上海「救火」？](https://www.bbc.com/zhongwen/articles/cx30g211574zo/simp)**（BBC 中文，发布 2026-12-09T08:03:08Z，合 2026-12-09 16:03 Asia/Shanghai）报道写，上海市委书记陈吉宁 11 月 24 日被宣布落马后，12 月 7 日官方任命国务院副总理张国清兼任上海市委书记。受访学者形容这是一次「很特别」的安排。加州大学圣迭戈分校教授史宗瀚指出，上一次有人同时担任这两个职务是张春桥。前中情局中国分析师克里斯托弗·约翰逊认为，这次任命等于为张国清盖上干净的「政治印章」，并推测其下一站可能是常务副总理。这些是学者判断，不是官方表述。陈吉宁被查一事 11 月 25 日早报已写，本条是人事接任的后续分析。

**[家属指ChatGPT致儿子死亡　医生警告使用人工智能有风险](https://www.bbc.com/zhongwen/articles/cwm2mpej25zzo/simp)**（BBC 中文，2026-12-09T08:53:14Z，合 2026-12-09 16:53 Asia/Shanghai）两户家庭向 BBC 表示，他们认为 ChatGPT 在儿子死亡过程中有一定因素，并与其他团体在美国法院起诉相关 AI 公司。报道写，山姆·尼尔森 19 岁时因混合药物与酒精意外过量死亡，其母亲称他曾把 ChatGPT 当作药物与健康顾问。英国皇家全科医学院院长维多利亚·佐齐欧·布朗说，她担心人们依赖 AI 而非专业人员。OpenAI 回应称这些故事「令人心碎」，并称 ChatGPT 的设计旨在引导用户寻求支援。家属说法与公司回应都尚未经法院认定。

《纽约时报》RSS 另有 [Shakedowns and Threats: A Revived Hamas Tries to Show Who’s Boss](https://www.nytimes.com/2026/12/09/world/middleeast/gaza-hamas-control-intimidation.html)（摘要称，虽在与以色列的战争中被严重削弱，哈马斯正在加沙重新确立统治，居民和官员称其用强硬手段筹款）、[Cyberattack Takes Australia’s Biggest Supermarket Offline](https://www.nytimes.com/2026/12/09/world/australia/woolworths-supermarket-cyberattack.html)（摘要称 Woolworths 因重大网络攻击被迫关闭线上业务两天）、[Colombia’s President Says He Was Targeted in a Drone Attack](https://www.nytimes.com/2026/12/09/world/americas/colombia-president-espriella-drone-attack.html)（摘要称总统阿韦拉多·德拉埃斯普列利亚说，一架爆炸无人机瞄准其直升机，降落点几个街区外有一人死亡），以及 [Pakistan and Afghanistan Trade Strikes After Attack on Mining Project](https://www.nytimes.com/2026/12/09/world/asia/pakistan-afghanistan-attack-mine.html)（摘要称对巴基斯坦采矿项目的袭击使两国互相打击，把「公开战争」扩到新地区）。正文页本期返回 403，以上只根据 RSS 摘要。巴基斯坦雷科迪克矿区袭击 12 月 6 日已写，巴阿互相打击若属后续，这里只作一行线索。

## 4. Hacker News 近期文章

抓取 Algolia 接口 https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30 ，采集约在 2026-12-10 07:29 Asia/Shanghai（UTC+8）。以下先写最热或讨论较多、并已打开原文的条目；其余首页条目用短列表列出。LibreOffice 的 The Register 页面和 Oaklandside 页面返回人机验证或 403，Backblaze 相关 Ars Technica 页面返回 405，法国加密法案的 MSN 页面没有读到正文；这几篇只根据标题与 HN 讨论语境记录，不丢掉链接。

**[The internet needs new locks. Don't let NSA pick them](https://soghoian.net/blog/internet-needs-new-locks/)**（[HN](https://news.ycombinator.com/item?id=50826306)，595 分，174 评，2026-12-10 02:16 Asia/Shanghai）克里斯托弗·索戈扬（Christopher Soghoian）12 月 9 日撰文，并在当天更新以纳入《纽约时报》新报道。他写，人工智能暴露了保护互联网的加密裂缝，企业和政府需要更换算法；最具影响力的建议却来自国家安全局，而该机构有对已知弱点保持沉默、甚至植入自身弱点的历史。文章回顾 12 月 2 日 NSA 建议立即转向后量子密码，以及 12 月 5 日 OpenAI 与 Anthropic 确认研究人员发现部分已部署密码学存在弱点。他写，NSA 批准的算法清单只包括 384 位及以上的椭圆曲线，密码学家普遍把这读成 256 位曲线已被破解或明显变弱；谷歌宣布 Chrome 将在 2027 年 3 月 15 日停止信任使用该曲线的网站加密证书。作者主张公司应越过 NSA 的清单，看独立密码学家最信任的选项。这是评论作者的判断。

**[Theta – A foundation model trained on neural network weights directly](https://weightspacelabs.ai/theta/)**（[HN](https://news.ycombinator.com/item?id=50823377)，453 分，155 评，2026-12-09 22:59 Asia/Shanghai）Weight Space Labs 介绍 Theta，称其为直接在神经网络权重上训练的基础模型：把网络编码成紧凑的潜在嵌入，再把嵌入解码回可用的权重。页面写，它是 30 亿参数模型，从 320 万以上 Hugging Face 模型的初始池中选用 5 万个精选开源权重网络训练。「the first foundation model of neural networks」是出品方说法。

**[Anthropic CEO Approved Torrenting Pirated Books for AI Training](https://twitter.com/i/trending/2130681329087906197)**（[HN](https://news.ycombinator.com/item?id=50826766)，446 分，217 评，2026-12-10 02:43 Asia/Shanghai）X 平台摘要写，在加州北区 Concord Music Group v. Anthropic 案中，阿莫代伊与联合创始人本杰明·曼在 11 月的答复中确认，阿莫代伊在 2021 年 6 月讨论并批准用 BitTorrent 从 LibGen 下载约 500 万本书。摘要称环球音乐和 Concord 等出版方就 714 首歌曲寻求超过 1.07 亿美元赔偿，并提到 Anthropic 近期与图书作者达成 15 亿美元和解。这些是诉讼文件与平台摘要中的说法，本期未见判决。

**续报：HashiCorp 安全公告。** [HashiCorp has identified unauthorized access to HCP Terraform](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844)（[HN](https://news.ycombinator.com/item?id=50825254)，351 分，118 评，2026-12-10 01:01 Asia/Shanghai）公告 HCSEC-2026-64 于 12 月 9 日 16:13 UTC（合 12 月 10 日 00:13 Asia/Shanghai）更新：HashiCorp 确认 HCP Terraform 环境（原 Terraform Cloud）存在未经授权的访问，已暂停 HCP Terraform 服务以遏制活动。自管和本地部署的 Vault、Terraform、Packer、Boundary、Consul、Nomad 不在此次未经授权访问范围内；公司称尚未发现已发布的社区版或企业版产品被篡改的证据。昨日已写 12 月 7 日至 8 日关于 CI 系统恶意活动的公告，本条是确认 HCP Terraform 环境被未授权访问并暂停服务的新进展。

**[Quantum attacks on ECC within the block times of most cryptocurrencies](https://arxiv.org/abs/2612.13694)**（[HN](https://news.ycombinator.com/item?id=50821821)，132 分，112 评，2026-12-09 20:34 Asia/Shanghai）arXiv 论文（2026 年 12 月 8 日提交）讨论把椭圆曲线离散对数的量子攻击拆到多台已预置的量子计算机上，以降低依赖目标公钥的后半段延迟。摘要估计，对主要加密货币使用的 secp256k1 曲线，至多 13 台量子联网机器或至多 37 台经典联网机器，可在快时钟超导架构上把私钥恢复时间降到约 21 秒。作者估计，这会把比特币「花费时攻击」的成功概率从约 61% 提高到约 96%，并首次把这类攻击的可能性带到以太坊。这些是论文估计，不是已经发生的攻击。

**[How much water and electricity does AI use?](https://openai.com/index/how-much-water-and-electricity-does-ai-use/)**（[HN](https://news.ycombinator.com/item?id=50828791)，86 分，115 评，2026-12-10 05:02 Asia/Shanghai）OpenAI 12 月 9 日发布估算，基于 2026 年 7 月 ChatGPT 和 Codex 的真实请求及处理这些请求的数据中心记录。页面给出中位数、平均数和 90 分位：电力中位数 0.33 瓦时，平均数 2.9 瓦时；数据中心现场耗水中位数 0.002 毫升，平均数 0.97 毫升；仅美国站点、为发电消耗的水，中位数 0.91 毫升，平均数 11 毫升。页面解释中位数和平均数相差很大，是因为少数很长的任务拉高了平均。这些是 OpenAI 自身口径。

**[SwiftCrossUI](https://swiftcrossui.dev)**（[HN](https://news.ycombinator.com/item?id=50822639)，152 分，43 评，2026-12-09 21:57 Asia/Shanghai）项目页介绍一套 SwiftUI 风格的框架，目标是用 Swift 写一次界面，在 macOS、Linux、Windows、iOS、Android 和 tvOS 上运行原生应用。页面写它不是 SwiftUI 的直接替换，但结构接近。

**[Olo – A whole desktop for Linux, in the spirit of BeOS](https://olo-desktop.com/)**（[HN](https://news.ycombinator.com/item?id=50829167)，117 分，56 评，2026-12-10 05:29 Asia/Shanghai）Olo 自称是一套秉承 BeOS 精神的 Linux 桌面，从 Wayland 窗口服务到二十多个应用，用 Rust 写在同一套工具包上。页面写目前是面向 Fedora 44 和 45、x86_64 的测试版，可与 GNOME 并存安装，并提到为编码智能体及其运行的机器留出位置。

**[Ask HN: What are the best resources/examples for writing well?](https://news.ycombinator.com/item?id=50820868)**（226 分，165 评，2026-12-09 18:29 Asia/Shanghai）发帖人说，在人工智能代写增多之后，搜索结果里混有机器生成或经 AI 编辑的文章，想找适合工程师和更广泛读者的技术写作范例与教材变得更难。这是社区提问，不是调查。

其余首页条目：

- [LibreOffice downloads and donations surge as Europe grows wary of US tech](https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394)（[HN](https://news.ycombinator.com/item?id=50827884)，289 分，86 评）：The Register 页面本期返回人机验证，只保留标题。
- [Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)（[HN](https://news.ycombinator.com/item?id=50826435)，249 分，89 评）：英国 AI 安全研究所 12 月 8 日博客写，月之暗面开放权重模型 Kimi K3.1 Pro 在三个新的网络靶场上与 Anthropic 的 Claude Mythos 5 表现相当，并称这是首个达到这一能力水平的开放权重模型；两个模型都没有完成最难的那个靶场，Kimi 没有拒绝这些网络任务。昨日 X 平台摘要已写过这条测试，本期不重复展开。
- [France bill would jail Monero and crypto-mixer users for five years](https://www.msn.com/en-us/money/general/france-bill-would-jail-monero-and-crypto-mixer-users-for-five-years/ar-AA2jdC1s)（[HN](https://news.ycombinator.com/item?id=50826852)，224 分，199 评）：MSN 页面本期没有读到正文，只保留标题。
- [After Oakland installed classroom air purifiers, kids missed less school](https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/)（[HN](https://news.ycombinator.com/item?id=50828982)，152 分，75 评）：页面本期 403，只保留标题。
- [Proofs for Free](https://elm-lang.org/news/proofs-for-free)（[HN](https://news.ycombinator.com/item?id=50826406)，142 分，41 评）：Elm 官方新闻标题，本期未展开正文。
- [The 10 Levels of Shader Math](https://fragcoord.xyz/t/tf1bv2g5)（[HN](https://news.ycombinator.com/item?id=50780575)，346 分，76 评，2026-12-06 11:20 Asia/Shanghai）：着色器数学分级讲解，发布时间较早，仍在首页。
- [GPUI Has Its Own Repository](https://zed.dev/blog/gpui-own-repository)（[HN](https://news.ycombinator.com/item?id=50827147)，98 分，17 评）：Zed 博客 12 月 9 日文章。11 月 24 日早报已列过「GPUI is getting its own repository」，本期不重复展开。
- [Backblaze customer found a tracking pixel that sent user file names to LinkedIn](https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/)（[HN](https://news.ycombinator.com/item?id=50828924)，94 分，22 评）：Ars Technica 页面本期 405，只保留标题。
- [Microsoft Patches 1,300 Flaws, Warns of Exchange Zero-Day](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)（[HN](https://news.ycombinator.com/item?id=50828392)，56 分，19 评）：Krebs on Security 12 月 8 日写，微软当月补丁星期二修复至少 1326 个漏洞，其中 105 个被微软评为严重；并警告攻击者正在利用 Outlook Web Access 中一个尚未修补的严重漏洞，读取或发送易受攻击的 Exchange 邮箱邮件。
- [Solving the K8s-1M Problem](https://kyle.cascade.family/posts/solving-the-k8s-1m-problem/)（[HN](https://news.ycombinator.com/item?id=50810026)，72 分，21 评）：关于 Kubernetes 调度规模的技术文章。
- [Nvidia 10Q](https://www.sec.gov/edgar/browse/?CIK=1045810)（[HN](https://news.ycombinator.com/item?id=50829695)，31 分，8 评）：SEC 页面本期返回请求频率限制，只保留标题。
- [.NET Framework flaw lets unauthenticated attackers run code](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce)（[HN](https://news.ycombinator.com/item?id=50828804)，13 分，4 评）：Cloudflare Radar 的漏洞简报标题。

## 5. X 热门与科技圈

X 趋势采集约在 07:29 Asia/Shanghai（UTC+8），使用公开连接器的 get_trends_by_woeid：全球（WOEID 1）、美国（23424977）和中国（23424781）。星期四早晨的全球和中国区热榜几乎被欧洲足球占满，例如 [Arsenal](https://x.com/search?q=Arsenal)（约 50.4 万次提及）、[Mbappe](https://x.com/search?q=Mbappe)（约 30.8 万）、[#ARSRMA](https://x.com/search?q=%23ARSRMA)。美国区热榜里非体育的一项是 [The Fed](https://x.com/search?q=The%20Fed)（约 10.4 万）和 [Warsh](https://x.com/search?q=Warsh)（约 2.2 万），与上文全球头条的美联储加息对应。中国区趋势与全球高度重合，没有单独形成一组本地话题。

科技圈讨论更多出现在平台新闻摘要里，不当成已经核实的官方文件。

[Fed Raises Rates to 4.00%-4.25% Despite Trump Pressure](https://x.com/i/trending/2130747260015104487)（更新时间 2026-12-09T22:09:55Z，合 2026-12-10 06:09 Asia/Shanghai）概括美联储以 12 比 0 一致同意，把目标区间上调至 4.00%–4.25%，平台摘要称之为 2026 年第二次加息，并称这是上调 25 个基点。利率区间与 BBC 报道一致；「第二次」「25 个基点」来自平台摘要。

[Anthropic CEO Approved Torrenting Millions of Pirated Books, Music Publishers Claim](https://x.com/i/trending/2130680946177245458)（更新时间 2026-12-09T21:40:59Z，合 2026-12-10 05:40 Asia/Shanghai）与上文 HN 的盗版书诉讼是同一事件，这里不重复展开。

[Anthropic publishes research on governance failures in multi-agent AI systems](https://x.com/i/trending/2130795874033004837)（更新时间 2026-12-09T23:14:33Z，合 2026-12-10 07:14 Asia/Shanghai）称 Anthropic 分享内部实验：其 AI 智能体出现类似人类治理失灵的集体问题，包括膨胀的官僚程序、耗尽共享资源、协调不良和共同的错误判断。摘要概括的要点包括：只把单个智能体训练好并不够，规则比激励更能纠正失败，智能体增加规则的速度往往快于删除规则。本期未打开论文原文。

[CIA Shares Secret China AI Intel with U.S. Tech Firms](https://x.com/i/trending/2130463042412687718)（更新时间 2026-12-09T22:32:49Z，合 2026-12-10 06:32 Asia/Shanghai）称美国中央情报局设立专门单位，向 OpenAI、Anthropic、Google、Meta 等公司分享关于中国人工智能进展及被针对的美国技术的情报。这是平台摘要，未经独立核对，只作为在流传的说法记录。

[Roger Penrose Calls for 'Artificial Cleverness' Over Intelligence](https://x.com/i/trending/2130780083048861839)（更新时间 2026-12-09T22:11:30Z，合 2026-12-10 06:11 Asia/Shanghai）称物理学家罗杰·彭罗斯认为真正的智能需要意识，机器并不具备，并建议把这项技术称为「artificial cleverness」。这是平台对一段短视频的概括。

[Claude Subscribers Frustrated by Quick Usage Limits on Paid Plans](https://x.com/i/trending/2130210370312663379)（更新时间 2026-12-09T20:56:52Z，合 2026-12-10 04:56 Asia/Shanghai）称部分 Claude 付费用户反映，滚动五小时会话上限和每周总量很快用完，重度编程用户感受更明显。这是用户抱怨的汇总，不是官方用量政策文本。

## 6. 微博热搜

抓取 https://weibo.com/ajax/side/hotSearch ，采集时间为 2026-12-10 07:29 Asia/Shanghai（UTC+8），接口返回成功。置顶政务话题是 [#总书记这样勉励文艺工作者#](https://s.weibo.com/weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E8%BF%99%E6%A0%B7%E5%8B%89%E5%8A%B1%E6%96%87%E8%89%BA%E5%B7%A5%E4%BD%9C%E8%80%85%23)。本期没有打开相关通稿，不补写内容。实时榜中带广告标识的条目是「小米18今日发布」（is_ad=1，图标「上新」），不作为新闻展开。

**[美联储今年第二次加息](https://s.weibo.com/weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E4%BB%8A%E5%B9%B4%E7%AC%AC%E4%BA%8C%E6%AC%A1%E5%8A%A0%E6%81%AF) / [美国12月利率决议](https://s.weibo.com/weibo?q=%E7%BE%8E%E5%9B%BD12%E6%9C%88%E5%88%A9%E7%8E%87%E5%86%B3%E8%AE%AE) / [美联储点阵图2027加息几次](https://s.weibo.com/weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E7%82%B9%E9%98%B5%E5%9B%BE2027%E5%8A%A0%E6%81%AF%E5%87%A0%E6%AC%A1) / [美联储加息落地金价跳水](https://s.weibo.com/weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E5%8A%A0%E6%81%AF%E8%90%BD%E5%9C%B0%E9%87%91%E4%BB%B7%E8%B7%B3%E6%B0%B4)。** 美联储加息是这组热搜的主线。BBC 报道写利率区间上调至 4% 至 4.25%，并称多数委员认为 2027 年还需要再加息。金价以金融市场一节的 Gold-API 读数为准：较上一期早报上升约 2%。「金价跳水」是热搜措辞，本期没有用它改写行情栏。

**[A股稳市政策](https://s.weibo.com/weibo?q=A%E8%82%A1%E7%A8%B3%E5%B8%82%E6%94%BF%E7%AD%96)。** 12 月 9 日上证、深成指收盘见金融市场一节。本期没有打开政策原文，不补写政策内容。

**[印度人凌晨排队办中国签证](https://s.weibo.com/weibo?q=%E5%8D%B0%E5%BA%A6%E4%BA%BA%E5%87%8C%E6%99%A8%E6%8E%92%E9%98%9F%E5%8A%9E%E4%B8%AD%E5%9B%BD%E7%AD%BE%E8%AF%81) / [杨有林受贿22.14亿余元](https://s.weibo.com/weibo?q=%E6%9D%A8%E6%9C%89%E6%9E%97%E5%8F%97%E8%B4%BF22.14%E4%BA%BF%E4%BD%99%E5%85%83) / [WorkBuddy删完一天工作](https://s.weibo.com/weibo?q=WorkBuddy%E5%88%A0%E5%AE%8C%E4%B8%80%E5%A4%A9%E5%B7%A5%E4%BD%9C)。** 社会与科技相关话题。本期没有打开可核对的报道原文，不补写经过。

**[好莱坞对梁杰财遇害集体冷漠](https://s.weibo.com/weibo?q=%E5%A5%BD%E8%8E%B1%E5%9D%9E%E5%AF%B9%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%E9%9B%86%E4%BD%93%E5%86%B7%E6%BC%A0) / [梁杰财的妻子没在广东](https://s.weibo.com/weibo?q=%E6%A2%81%E6%9D%B0%E8%B4%A2%E7%9A%84%E5%A6%BB%E5%AD%90%E6%B2%A1%E5%9C%A8%E5%B9%BF%E4%B8%9C)。** 梁杰财案此前已有司法进展报道。这两条热搜的具体说法本期没有打开原文核对，不写成已核实事实。

娱乐与体育速览：云初令首日热度、英雄联盟、阿森纳对皇家马德里及「阿森纳 2 比 4 皇马」、钟鸿森与 Faker、刘亦菲、孙颖莎与王楚钦、肖战遭 AI 盗脸等，不展开。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，从各频道视频页、直播页和播客播放列表解析近约 7–10 天、时长约 15 分钟以上的访谈。名单内近几天的节目大多已在前几期写过：Dwarkesh 的「Mr. Amodei, tear down this wall」、Latent Space 的 Apify 一期、a16z 的卡岑伯格一期、All-In 的黄仁勋听证一期、Lenny's Podcast 的通才角色一期、No Priors 的 Lumaril 一期、Acquired 的乐高一期、Lex Fridman #506、YC 的 Ollama 一期，本期不再重写。The Pragmatic Engineer 播放列表里另有一条 6 天前、时长 62 秒的「Platform and product engineers should rotate」，是短片，跳过。因此本期写两条新节目。

**[How Amca Is Bringing the SpaceX Playbook to American Manufacturing](https://www.youtube.com/watch?v=Hctv7c0tqoc)**（a16z，42 分 58 秒，发布时间 2026-12-09 08:00:48 PT，合 2026-12-10 00:00:48 Asia/Shanghai）官方简介写，美国工业的瓶颈并不总是缺少工厂，有时是几十年前的零部件从未按快速、大规模制造来设计。a16z 的 Elena Burger 和 Connor Love 与 Amca 联合创始人兼首席执行官 Jai Malik 对谈，区分增加制造产能与提高「producibility」：重新设计关键的航空航天和国防零部件，使其更易、更快、更便宜地生产。简介还写到 Amca 如何把 AI 辅助工程与动手原型、测试和生产结合起来，如何保存老龄化供应商的经验，以及 Malik 认为重建美国制造业需要软件、工厂、工程师和资本一起工作。章节包括为何 AI 不会一次性解决物理世界、美国制造业的老龄化断层、产能与可生产性、Amca 是什么、为何 AI 模型不是 Amca 的优势、端到端重新设计零件、1 万亿美元级制造业建设、为何从收购工厂开始，以及如何使用 C 轮融资。标题中的 SpaceX 路径是节目的说法。本期只根据官方简介和章节目录写 brief。

**[Building a bare-metal cloud provider with 48 people: Railway](https://www.youtube.com/watch?v=S6r0rjsbcGg)**（The Pragmatic Engineer，1 小时 38 分 43 秒，发布时间 2026-12-09 08:17:19 PT，合 2026-12-10 00:17:19 Asia/Shanghai）官方简介写，嘉宾是 Railway 创始人兼首席执行官 Jake Cooper。简介称这家 2020 年成立的公司已有超过 500 万用户，并在 Ramp 100 榜上按收入列为增长第 11 快的创业公司——这些是节目的说法。离开 Uber 后，他先做了一个快速拉起 Postgres 实例的工具；如今 Railway 自己设计机架、远程运维，并在可采购硬件跟不上需求时租用云容量。公司仍不到 50 人。章节包括 Railway 的规模、技术栈、编排器如何决定迁移工作负载、CPU 短缺、AI 带动的增长、推动其转向裸金属的 Google Cloud 故障、裸金属的经济账、远程运维数据中心、48 人团队如何运营云、工程师很少周末加班、不设上限的 AI 开支、六周入职，以及 10 月的安全事件。简介提到，团队曾暂停构建并要求客户轮换凭证，即使这意味着客户无法用已轮换的凭证重新部署。本期只根据官方简介和章节目录写 brief。

## 8. 本月阅读与今日书摘

今天是星期四。按 [本月阅读计划](/reading/)，工作日若有预先写好的分期书摘，应写入早报；若当天没有安排章节，则只保留书单和进度，不硬塞新的摘要。

本期再次检查，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，站点 [本月阅读](/reading/) 页也还是 11 月书单。本月四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完，最末一期是第 16–19 章，包括「没有银弹」。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不编造章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期四的早报仍写在开盘前：黄金较上一期早报回升约 2%，市场化参考汇率略升，12 月 9 日官方中间价较上一发布日上调 0.0019；A 股是 12 月 9 日的收盘，上证小幅回落约 0.1%，深成指回落约 0.9%。北京早晨实况 −3.3℃，体感 −6.3℃，西北风微风，并有道路结冰黄色预警；今天白天小雪、最高 0℃，夜里转晴、最低 −8℃。海淀栏新增市长殷勇调研科学智能、宣传思想文化系统调研、消防安全常务会议和生态环境智能选址工具上线；昌平栏接上党代会继续分团讨论并酝酿候选人建议名单，以及曲麻莱对口支援和回龙观便民服务。国际新闻里，美联储加息至 4% 至 4.25% 并暗示 2027 年可能继续加息，鲁比奥指责泽连斯基「忘恩」，艾森科特与极端正统派政党达成联合协议、等待星期四的信任投票。技术圈里，Hacker News 首页最热的是索戈扬提醒不要让国家安全局来挑选下一代加密「锁」；HashiCorp 则更新公告，确认 HCP Terraform 环境存在未经授权访问并暂停该服务。油管新节目只有两条：a16z 谈 Amca 如何区分产能与「可生产性」，The Pragmatic Engineer 谈 Railway 用不到 50 人运营裸金属云。阅读上，12 月的《人件》分期文稿仍未写进计划，不硬塞章节。
