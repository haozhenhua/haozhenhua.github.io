---
layout: post
title: "早报 · 2026-12-31"
date: 2026-12-31 08:00:00 +0800
category: daily
categories: [daily]
tags: [每日早报, 金融市场, 天气, 本地新闻, 全球头条, Hacker News, X, 微博, 油管访谈, 本月阅读]
collected_at: "2026-12-31 07:44:30 Asia/Shanghai (UTC+8)"
permalink: /2026/12/31/daily-brief/
excerpt_separator: "<!--more-->"
---

本期是 2026 年 12 月 31 日（星期四）的定时早报。金融市场、北京市区天气、国际 RSS、Hacker News、微博热搜、海淀区和昌平区本地新闻列表以及油管频道页首次采集约在 2026-12-31 07:32 至 07:33 Asia/Shanghai（UTC+8）；金融和天气于 07:44 刷新，本期采用刷新后的读数。X 热榜和平台新闻摘要读取于 07:33 前后，并在 07:43 前后再次核对美国榜、日本榜和科技新闻摘要。下文数字、标题与引语均来自当次抓取的公开来源；时间已换算为 Asia/Shanghai（UTC+8）。写稿时仍在 09:15 中间价和 09:30 开盘之前：上证指数与深证成指采用最近一个交易日 12 月 30 日（星期三）的收盘价；人民币中间价采用 12 月 30 日已公布的官方中间价。

<!--more-->

## 1. 金融市场

黄金与市场化参考汇率的涨跌，按仓库行情档案中上一期早报（2026-12-30）的同源读数计算。人民币中间价与 A 股的变化栏以官方口径为主。今天是星期四早上，当日官方中间价尚未公布，A 股尚未开盘，数值栏采用最近一次已公布的官方读数。本期快照与文章在同一次提交中写入 docs/brief-memory/finance-history.json。

| 标的 | 数值 | 变化 | 说明与来源 | 时间 |
| --- | --- | --- | --- | --- |
| 黄金 XAU/USD | 3,522.22 美元/盎司 | 较上一期早报（2026-12-30 07:33:31 Asia/Shanghai）−21.71（约 −0.61%） | [Gold-API](https://api.gold-api.com/price/XAU) 返回 3522.219971，报价单位为美元/盎司。上一期早报入库的同源读数为 3543.929932。接口更新时间为 2026-12-31 07:44:26 Asia/Shanghai。07:32 首次采集时为 3,523.59（3523.590088），本期采用 07:44 刷新读数。 | 采集 2026-12-31 07:44 Asia/Shanghai (UTC+8) |
| 美元兑人民币 官方中间价 | 6.6998 | 较上一发布日（2026-12-29）的 6.7002 下调 0.0004 | [CFETS / 中国外汇交易中心 CCPR 历史查询](https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?startDate=&endDate=&currency=USD/CNY&pageNum=1&pageSize=8) 返回的官方中间价。最新一条为 12 月 30 日（星期三），即上一发布日的官方中间价；采集时尚未到 09:15，今天 12 月 31 日的中间价尚未公布。同批返回的再上一发布日 2026-12-29 为 6.7002。上一期早报采用的是 12 月 29 日的 6.7002。 | 采集 2026-12-31 07:44 Asia/Shanghai (UTC+8) |
| 美元兑人民币 市场化参考汇率 | 6.682196 | 较上一期早报（2026-12-30 07:33:31 Asia/Shanghai）−0.009409（约 −0.141%） | [ExchangeRate-API](https://open.er-api.com/v6/latest/USD) 的 USD/CNY mid-market 参考汇率，与官方中间价不是同一口径。接口更新时间为 2026-12-30 08:02:32 Asia/Shanghai；预计下次更新为 2026-12-31 08:35:42 Asia/Shanghai，采集时尚未到达。上一期早报入库的市场化参考汇率为 6.691605。首次采集与刷新读数相同。 | 采集 2026-12-31 07:44 Asia/Shanghai (UTC+8) |
| 上证指数 000001 | 3,583.57 | 较 12 月 29 日收盘 3,562.50 +21.07（+0.59%） | [腾讯财经](https://qt.gtimg.cn/q=sh000001,sz399001)返回 12 月 30 日（星期三）收盘价，开盘 3,553.10，最高 3,591.59，最低 3,552.05，行情时间戳 20261230161427（2026-12-30 16:14:27 Asia/Shanghai）。采集时今天尚未开盘，本期采用上一交易日收盘价。[新浪财经](https://hq.sinajs.cn/list=s_sh000001,s_sz399001)为 3583.5685、21.0668、0.59%，与腾讯财经一致。东方财富刷新时返回 502，本期不以该接口作为核对来源；首次采集时东方财富为 3,583.57、0.59%，与上述收盘一致。 | 采集 2026-12-31 07:44 Asia/Shanghai (UTC+8) |
| 深证成指 399001 | 10,324.18 | 较 12 月 29 日收盘 10,317.81 +6.37（+0.06%） | 同一组腾讯财经接口返回 12 月 30 日（星期三）收盘价，开盘 10,274.22，最高 10,399.41，最低 10,220.18，行情时间戳 20261230161409（2026-12-30 16:14:09 Asia/Shanghai）。采集时今天尚未开盘，本期采用上一交易日收盘价。新浪财经为 10324.18、6.376、0.06%，一致。首次采集时东方财富为 10,324.18、0.06%，一致。 | 采集 2026-12-31 07:44 Asia/Shanghai (UTC+8) |

黄金读数较上一期早报下降 21.71 美元/盎司，约 0.61%。市场化参考汇率较上一期早报下降 0.009409，而 12 月 30 日官方中间价较 12 月 29 日下调 0.0004，两者口径不同，不宜直接比较。12 月 30 日 A 股收盘继续上涨，上证指数上涨 0.59%，深证成指上涨 0.06%。

## 2. 天气与本地新闻

### 北京市区天气预报

优先使用中国气象局城市预报站点 54511（名称「北京」，路径「中国, 北京, 北京」）。公开页：[weather.cma.cn/web/weather/54511.html](https://weather.cma.cn/web/weather/54511.html)；[主接口](https://weather.cma.cn/api/weather/view?stationid=54511) 两次采集均成功，本期数值取 07:44 刷新结果，与 07:32 首次采集一致。温度单位为摄氏度；风速按该局页面以米/秒记录，气压以百帕记录。这组来源本期未提供 AQI，日预报对象也没有给出全天降水量字段。

**当前实况**（接口 now，源站 lastUpdate 为 2026/12/31 07:10 Asia/Shanghai）：气温 -2.2℃，体感 -7.6℃，西北风、3 级、风速 4.3 米/秒，湿度 23%，气压 1026.0 百帕，降水量 0.0。采集时间为 2026-12-31 07:44:30 Asia/Shanghai (UTC+8)。

**预警：** 接口列出三条预警：北京市森防办 2026 年 12 月 30 日 16 时 36 分发布森林火险蓝色预警；北京市气象台 2026 年 12 月 30 日 09 时 00 分发布大风蓝色预警信号；北京市气象台 2026 年 12 月 30 日 09 时 00 分发布寒潮蓝色预警信号。

**今日（12 月 31 日，星期四）预报：** 白天晴，最高 -1℃，北风 3～4 级；夜间晴，最低 -12℃，北风微风。

**未来 2–3 天展望：**

- 2027 年 1 月 1 日：白天晴，最高 0℃，西南风微风；夜间多云，最低 -8℃，西北风微风。
- 2027 年 1 月 2 日：白天多云，最高 3℃，西北风微风；夜间晴，最低 -7℃，北风微风。
- 2027 年 1 月 3 日：白天多云，最高 4℃，西南风微风；夜间晴，最低 -6℃，西风微风。

早晨实况 -2.2℃，比上一期早报早晨的 −4.3℃ 略高，但体感仍为 -7.6℃，湿度降至 23%。今天白天晴、北风 3～4 级，夜间最低气温预报为 -12℃，与上一期早报对今天夜间的预报一致；白天最高气温预报为 -1℃，上一期早报当天对今天白天的预报最高气温为 -3℃。元旦白天最高气温回到 0℃ 附近，之后两天白天最高气温继续回升。预报数字每日更新，不写入查重档案。

### 海淀区与昌平区本地新闻

写稿前已对照 docs/brief-memory/seen.json 和近日早报做查重，以下报道均打开原文核对了事实和所属区域。海淀区政府网站海淀要闻列表在 12 月 30 日有两条，其中网络传播发展大会已在上一期写过；另一条摩尔线程开发者大会为新报道。海淀区另外两条来自北京青年报和「北京海淀」官方网易号。昌平区政府首页本次连接超时，昌平快讯、要闻动态和 APP 新闻列表可以打开，本期从中选取 5 条。

#### 海淀区

**[第二届摩尔线程MUSA开发者大会举办](https://zyk.bjhd.gov.cn/ywdt/hdywx/202612/t20261230_4842305.shtml)**（海淀时报，海淀区政府网站，2026-12-30 09:04）12 月 29 日，第二届摩尔线程 MUSA 开发者大会在中关村国际创新中心举办，区委书记王少峰等出席。报道说，海淀将支持 MUSA 生态中心建设，并推进国产芯片中试验证平台等安排。摩尔线程创始人、董事长兼首席执行官张建中在会上宣布，摩尔线程已实现全链条国产化，并发布多项用于 AI 大模型训练、推理等场景的新产品。这是企业在大会上的表述，报道未另附第三方核验。

**[北京海淀城管下沉景区一线，严查黑导游与无照游商](https://finance.sina.com.cn/jjxw/2026-12-30/doc-inkfxmkh1388588.shtml)**（北京青年报，新浪财经转载，2026-12-30 20:35）元旦假期临近，海淀区城管执法部门启动勤务保障模式，在香山公园及周边买卖街巡查店铺「门前三包」和垃圾分类，并提醒游客远离尚未达到游玩厚度的湖面薄冰、在易结冰坡道慢行。报道说，执法力量重点覆盖颐和园、香山等 5 家市属公园及区属开放公园，并制止无照游商、黑导游、黑车等违法行为。

**[海淀·上新｜世纪金源方圆天地西区12月31日焕新开业！最新消息——](https://www.163.com/dy/article/LFD2HFQG05340G59.html)**（北京海淀官方网易号，2026-12-30 10:58）12 月 29 日的「海淀·上新」新闻发布会介绍，北京世纪金源方圆天地西区将于 12 月 31 日焕新开业。项目定位为「万种生活博物馆」，改造期间采用「一半焕新、一半在营」的方式。报道说，西区将有超百家特色首店、旗舰店与最新形象店入驻，并新增亲子和母婴等便民配套；开业当天还将启动「归心一园·故宫乾隆花园数字展」，展期至 2027 年 2 月 21 日，免票免预约。

#### 昌平区

**[第四届“一带一路”文化和科技融合发展大会在昌平举办](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026123008265669279/index.html)**（北京昌平 APP，2026-12-30）12 月 29 日，第四届「一带一路」文化和科技融合发展大会在昌平举办，主题为「智能共生·文明互鉴——构建全球文化科技融合新生态」。大会设主旨演讲，并开设文化遗产数智化与人工智能全球治理、AI 影像的全球化分发、文化与科技赋能康养产业三个分会场。报道说，来自国家相关部委、北京市有关部门和俄罗斯、哈萨克斯坦、马来西亚、土耳其、德国等国家的 300 余名中外嘉宾参加。

**[全市首家！昌平紫金书院智慧社区养老服务驿站启用](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122908472641586/index.html)**（北京昌平 APP，2026-12-29）12 月 28 日，霍营街道紫金书院社区养老服务驿站正式启用，AI 健康小屋同步开放。报道称其为全市首家智慧社区养老驿站，也是 AI 智慧养老示范站，提供健康筛查、康复理疗等服务，并实行公益兜底与普惠收费相结合。驿站还与妇联、退役军人事务局、市场监督管理局等协同共建。

**[昌平草莓在首届京津冀草莓擂台赛中获佳绩](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026123014502135865/index.html)**（区农业服务中心，2026-12-30）首届京津冀草莓擂台赛在海淀举行，共征集草莓样本 332 个，评选出特等奖 15 个。昌平区选送的宝珠、京香 2 号、脆玉 3 个品种获得特等奖。这与上一期已写的功能性草莓栽培技术报道不是同一件事。

**[北京市昌平区节约用水管理中心荣获第二届首都生态文明建设先进集体](https://www.bjchp.gov.cn/cpqzf/315734/bmdt/2026123017582594730/index.html)**（区水务局，2026-12-30）北京市委、市政府作出第二届首都生态文明建设先进集体表彰决定，昌平区节约用水管理中心等 495 个单位获此称号。报道说，该中心自 2021 年以来围绕精细化管理和节水科普开展工作。

**[冬日玩雪新地标 东小口奥北森林公园冰雪嘉年华开启试营业！](https://www.bjchp.gov.cn/cpqzf/ywdt26/cpkx/2026122817033555329/index.html)**（北京昌平 APP，2026-12-28）12 月 26 日，首届奥北森林公园冰雪嘉年华在东小口镇奥北森林公园二期北园开启试营业。园区开放雪圈道、露天冰滑道、亲子戏雪专区等项目。12 月 29 日早报写过东小口镇为这场活动做筹备检查，当时尚未写到试营业本身；本期补记开园后的项目和后续安排。试运营期间还将陆续推出森林主题演艺、年俗体验和雪地市集。

## 3. 全球头条

《卫报》RSS 用 curl 请求时返回 403，改用其他抓取方式读取订阅源后成功，本期列入。《纽约时报》和《卫报》正文页用 curl 请求返回 403，相关条目根据订阅源摘要改写。BBC 中文 RSS 返回繁体版，标题保留繁体原文。路透社返回 401，美联社世界新闻页返回 403，本期均不列入。谭秦东去世及鸿茅药酒相关讨论已在上一期微博栏目写过，BBC 中文今日仍在回顾，本期不重复展开。

**续报：[Second 48-hour ceasefire between Ukraine and Russia takes effect](https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo)**（BBC，发布 2026-12-31 05:03 Asia/Shanghai）莫斯科与基辅之间的停火已经生效，预计持续到 1 月 1 日晚间。停火于星期三 23:00 莫斯科时间生效，此前双方都有致命打击，俄罗斯还攻击了乌克兰能源设施。库尔斯克州州长说，乌克兰无人机袭击该州利戈夫镇，造成 18 人死亡、40 人受伤，死者中包括一名 4 岁儿童。莫斯科夜间的大规模攻击造成基辅 1 人死亡，并使数千人断电断水。在白俄罗斯进行的第一阶段换俘交换了 700 人，两天内计划交换 1400 人。这是圣诞和新年期间三次计划停火中的第二次；第一次在 12 月 24 日至 25 日，大体得到遵守。《纽约时报》RSS 摘要 [Russian Missiles Pound Kyiv and Ukrainian Cities Hours Before Truce](https://www.nytimes.com/2026/12/30/world/europe/ukraine-russia-strikes-kyiv-cease-fire.html) 说，停火前数小时，俄罗斯导弹袭击基辅及其他乌克兰城市，至少九个地区报告大面积停电。

**续报：[Cuba 'will not kneel before the empire', President Díaz-Canel says](https://www.bbc.co.uk/news/articles/c5y448l1mv9ko)**（BBC，发布 2026-12-31 00:12 Asia/Shanghai）古巴国家主席迪亚斯-卡内尔在美国打击哈瓦那一处造船厂两天后表示，古巴「不会向帝国下跪」，并称这次打击让民众更加团结。这段采访由古巴国家电台播出，时间在特朗普称美国正与古巴方面进行「非常好的谈判」之后数小时。BBC 说，美国的袭击不仅受到俄罗斯、中国批评，联合国秘书长安东尼奥·古特雷斯也表示打击违反国际法。美国官员为袭击辩护，称古巴在目标地点「秘密建造、开发和测试」武器。《卫报》RSS 摘要 [Cuban president vows never to surrender as world leaders condemn Trump’s airstrikes](https://www.theguardian.com/world/2026/dec/30/cuban-president-vows-never-to-surrender-as-world-leaders-condemn-trumps-airstrike) 同样记录了这一表态。

**[Snapchat owner agrees to pay up to $500m in US child safety settlement](https://www.bbc.co.uk/news/articles/cwm22x8rrjvgo)**（BBC，发布 2026-12-31 01:04 Asia/Shanghai，更新 2026-12-31 02:02 Asia/Shanghai）Snapchat 母公司 Snap 同意支付最高 5 亿美元，以和解有关其平台被指故意设计成让年轻用户上瘾的指控。这项协议源于 38 名美国州检察长对平台影响儿童的调查。公司预计先支付 3.5 亿美元，若有更多州加入，金额可能升至 5 亿美元，并在八年内分期支付。Snapchat 表示，将在部分美国州为青少年加入每日使用时长限制、夜间限制和更强的家长控制，并把每日时限设为 90 分钟；若 TikTok 等竞争对手接受类似条款，则降至 1 小时。

**[Bishop says more than 30 Christians beheaded in Mozambique](https://www.bbc.co.uk/news/articles/cm3vvwq30vx2o)**（BBC，发布 2026-12-30 23:01 Asia/Shanghai，更新 2026-12-30 23:35 Asia/Shanghai）利欣加教区主教阿塔纳西奥·阿莫塞·卡尼拉告诉 BBC，在莫桑比克北部尼亚萨省一个偏远村庄，武装人员从三座教堂绑走教徒，随后发现 34 人被斩首。他说还有更多人被带走，死亡人数可能上升。袭击发生在 12 月 20 日祈祷期间，其中一座教堂有两人被枪杀。莫桑比克政府谴责这些袭击和「宗教迫害」。暴力导致超过 1800 人逃离家园。

**[California reels from another winter storm as New Year's parade faces uncertainty](https://www.bbc.co.uk/news/articles/cm2kkvd35dldo)**（BBC，发布 2026-12-31 02:09 Asia/Shanghai）一场强风暴袭击加利福尼亚，街道被淹，车辆被困。南加州大部分地区处于洪水风险提示之下，大气河系统预计带来过量降雨和强风。美国国家气象局警告，风暴将从 2026 年最后几天持续到新年最初几个小时，中间几乎没有间歇。旧金山湾区部分地区已经积水，内华达山脉出现降雪。帕萨迪纳新年玫瑰花车游行的组织者正在考虑活动是否照常举行。加州紧急服务办公室说，已部署超过 1100 名人员和 30 支搜救队支援地方政府。

**[South Korea set to end year with no foreign adoptions, for first time in 70 years](https://www.bbc.co.uk/news/articles/cqkggzx1818ro)**（BBC，发布 2026-12-30 16:25 Asia/Shanghai）韩国保健福祉部一名官员告诉 BBC，韩国今年可能不会把任何儿童送到海外收养，这将是 70 多年来的第一次。20 世纪 50 年代朝鲜战争后，韩国开始海外收养计划，此后约有 17 万名儿童被送往海外收养家庭，其中许多人到了美国。近年该计划受到审查，数百人提出包括欺诈和拐卖儿童在内的指控。去年一项独立委员会调查认定，历届政府监管缺失，构成人权侵犯。

**[Resident investigated after eight killed in German building collapse](https://www.bbc.co.uk/news/articles/cxvggedm53j8o)**（BBC，发布 2026-12-30 19:30 Asia/Shanghai）德国警方正在调查，西部城市勒沃库森一栋建筑倒塌是否由一名住户引发爆炸造成。事故造成 8 人死亡，其中包括一名 7 岁女孩。一名 56 岁男子被怀疑引发爆炸，他是四名被救出的幸存者之一，目前仍在医院，伤势严重。警方说，爆炸的确切原因和可能动机尚不清楚，调查人员正在查看据称显示倒塌前楼内有火光的录像。建筑于周一当地时间约 03:30 倒塌。

**续报：[Co-pilot who survived Nigeria plane crash dies in hospital](https://www.bbc.co.uk/news/articles/cmgee132pp40o)**（BBC，发布 2026-12-30 18:28 Asia/Shanghai）尼日利亚 XEJet 航空公司周一在奥韦里机场附近坠毁的飞机，唯一最初生还的副驾驶已在医院去世，死亡人数升至 5 人。上一期写到四人遇难、副驾驶是唯一生还者。航空部长说，副驾驶贝妮塔·恩多姆斯在周三凌晨因严重烧伤去世。调查人员已找回黑匣子。

**续报：[New Dune film to be released in China despite cancellation of premiere](https://www.bbc.co.uk/news/articles/cvzeede52dldo)**（BBC，发布 2026-12-30 20:51 Asia/Shanghai）好莱坞电影《沙丘 3》仍将在中国上映，尽管此前在中国的首映和点映被取消。取消据报与服装设计师称蒂莫西·沙拉梅所穿服装的灵感来自达赖喇嘛有关。原定 12 月 21 日、导演丹尼斯·维伦纽瓦出席的中国首映在数日前取消，影片全面上映一度存疑。BBC 说，该片现已列入中国官方排片，按计划于星期四 12 月 31 日在影院上映。

**[Boss of Gucci owner apologises after saying they 'milk' big spenders like cows](https://www.bbc.co.uk/news/articles/c68jj04n48meo)**（BBC，发布 2026-12-30 21:09 Asia/Shanghai，更新 2026-12-31 00:27 Asia/Shanghai）开云集团首席执行官卢卡·德梅奥道歉。社交媒体本周流传的视频显示，他在 12 月 4 日的一次古驰内部会议上说，高消费客户「疯狂」，可以像挤牛奶一样被「挤」。德梅奥周三表示，当时古驰处境艰难，但他那天说得过了头，并称公司常常把最忠实的客户视为理所当然。开云股价当天早些时候下跌 4%，随后略有回升。

**[Philomena Lee, Who Helped Drive a Reckoning Over Ireland’s Forced Adoptions, Dies at 93](https://www.nytimes.com/2026/12/30/world/europe/philomena-lee-dead-ireland-adoption.html)**（《纽约时报》，RSS 时间 2026-12-31 01:00 Asia/Shanghai）据 RSS 摘要，菲洛梅娜·李去世，享年 93 岁。她数十年来寻找在修道院被带走的儿子；这类机构曾把年轻未婚母亲与孩子分开。她的经历后来被拍成电影。BBC 另一篇报道 [Judi Dench pays tribute to 'remarkable' adoption rights campaigner Philomena Lee](https://www.bbc.co.uk/news/articles/cme33450xl04o) 说，朱迪·丹奇称她是一位「非凡」的收养权利倡导者。

**[After U.S. Strike on Cuba, Kim Jong-un Vows North Korea Will Deploy More Long-Range Missiles](https://www.nytimes.com/2026/12/29/world/asia/north-korea-missiles-trump-cuba.html)**（《纽约时报》，RSS 时间 2026-12-31 05:25 Asia/Shanghai）据 RSS 摘要，朝鲜领导人金正恩说，美国对古巴的攻击为朝鲜提供了新的理由，要用核武库防范美国的「野蛮行径」，并表示将部署更多远程导弹。

## 4. Hacker News 近期文章

首页数据来自 [HN Algolia front_page](https://hn.algolia.com/api/v1/search?tags=front_page&hitsPerPage=30)，采集时间为 2026-12-31 07:32 Asia/Shanghai (UTC+8)。本期首页 30 条均未在查重档案中。检查原文链接时，部分页面返回 403，华盛顿邮报原文请求超时，这些条目仍予保留；没有发现已不存在的页面。

**[Ask HN: Is requiring Full Disk Access for a coding test normal now?](https://news.ycombinator.com/item?id=51090202)**（1072 点，718 条评论，提交 2026-12-29 00:44 Asia/Shanghai）这是一条 Ask HN，提问编程测试是否已经普遍要求授予完整磁盘访问权限。讨论里不少评论反对在个人电脑或公司电脑上这样做，理由是安全和隐私风险，并有人提到考试监控软件带来的类似问题。评论中的具体指控未经本期核实。

**[Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/)**（[HN 讨论](https://news.ycombinator.com/item?id=51120999)，818 点，409 条评论，提交 2026-12-31 00:50 Asia/Shanghai）Ladybird 项目在 12 月 30 日宣布，Windows 版 alpha 已经可以下载，起始版本为 2026.53.0。这是原生 Windows 构建，与 macOS 和 Linux 使用同一引擎，用 Direct3D 绘制页面，视频由 GPU 解码，网页内容运行在沙箱中。目前只支持 x64。项目方说，Windows 版是三个平台里最年轻的，预期会有另外两个平台没有的问题。

**[How LLMs work, an intuitive and visual guide](https://www.jonathanlhuang.com/llms/)**（[HN 讨论](https://news.ycombinator.com/item?id=51120884)，626 点，133 条评论，提交 2026-12-31 00:38 Asia/Shanghai）这是一篇讲解大语言模型如何工作的图文说明。文章从「The capital of France is」之后如何接出下一个词讲起，先介绍按当前词查下一词概率的二元语言模型，再说明模型通过训练权重来预测下一个词。作者注明，文中可视化所用数字是为了便于理解而假设的。

**['I'd like to speak to a human.' In California, that will soon be a right](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/)**（[HN 讨论](https://news.ycombinator.com/item?id=51119124)，499 点，270 条评论，提交 2026-12-30 22:15 Asia/Shanghai）华盛顿邮报原文此次未能打开。HN 标题指向加州即将赋予顾客要求与真人客服通话的权利。[Ars Technica 12 月 4 日的报道](https://arstechnica.com/tech-policy/2026/12/california-to-chatbot-weary-customers-starting-in-2027-you-can-demand-a-human-agent/) 说，从 2027 年 1 月 1 日起，加州居民有权要求与真人客服通话；大型企业须在提出要求后 15 分钟内安排真人，或在一个工作日内预约回电。该法只适用于年收入至少 5 亿美元的公司，并禁止把客服聊天机器人说成真人。HN 评论有人认为，这会迫使企业要么把自动客服做好，要么保留人工渠道。

**[A list of websites that are closed for the holidays](https://www.adriankrebs.ch/blog/holiday-shutdowns/)**（[HN 讨论](https://news.ycombinator.com/item?id=51117176)，362 点，213 条评论，提交 2026-12-30 18:37 Asia/Shanghai）作者注意到，越来越多保险机构、政府和学校因担心网络攻击，在假期关闭线上服务，于是整理了一份名单。页面显示，名单覆盖 18 个国家的 140 个组织，时间范围为 2026 年 12 月至 2027 年 1 月，并区分预防性下线和事故恢复。作者说明名单并不完整，后来也纳入因网络攻击而在假期停摆的服务。

**[Shrooms.md – recreational drugs for your agent](https://github.com/xraymemory/shrooms.md)**（[HN 讨论](https://news.ycombinator.com/item?id=51120843)，341 点，112 条评论，提交 2026-12-31 00:34 Asia/Shanghai）这是一个给编程智能体使用的提示词或技能仓库，用迷幻体验的比喻，让智能体重新组织上下文、尝试不寻常的联想。仓库说明把它设计成可按剂量调用的技能，并提供一组文本材料。它不是药物产品说明，而是面向智能体工作流的实验性文本。

**[Down the USB-C rabbit hole](https://chuck.is/usb-c/)**（[HN 讨论](https://news.ycombinator.com/item?id=51121362)，272 点，165 条评论，提交 2026-12-31 01:21 Asia/Shanghai）作者更换了一批老化的 USB-A 配件，发现一些廉价 USB-C 产品并不遵循官方规范。他买到的一款 USB-C 供电以太网交换机，只能配合 USB-C 转 USB-A 线使用，不能用 USB-C 对 USB-C 线；原因是厂商没有在接口附近加入规范要求的两颗 5.1 kΩ CC 电阻。

**[RSS is the best social media network/platform/protocol, here's why](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51123718)，256 点，92 条评论，提交 2026-12-31 04:12 Asia/Shanghai）作者认为大型社交网络的公共空间已经大到不像人类适合停留的场所，并主张用 RSS 按自己选择的来源阅读，而不是把注意力交给平台排序。文章把时钟、汽车等发明也写成起初带来自由、后来变成约束的例子。

**[Withings' reverses banning GrapheneOS after pressure](https://support.withings.com/hc/en-us/community/posts/54581480694033)**（[HN 讨论](https://news.ycombinator.com/item?id=51121469)，207 点，57 条评论，提交 2026-12-31 01:30 Asia/Shanghai）Withings 客服在支持社区说明，近期 Android 应用更新加入了一项安全改动，导致未通过 Play 商店安装的用户无法正常使用。公司决定撤回这项改动，计划在 2027 年 1 月 4 日发布的 27.01 版恢复此前的访问方式，并为此前造成的不便道歉。

**[ARMing Java: digging into an obscure hardware JVM](https://fractalfir.github.io/generated_html/jazelle.html)**（[HN 讨论](https://news.ycombinator.com/item?id=51076195)，155 点，54 条评论，提交 2026-12-28 01:39 Asia/Shanghai）文章回顾世纪之交 ARM 的 Jazelle 技术：当时手机内存往往只有数百 KB，直接用硬件执行 Java 字节码曾被看作节省资源的办法。文章从今天的硬件条件出发，解释为什么当年会有人认为在硬件里跑 Java 是合理的。

其余首页条目：

- [Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color [video]](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color)（[HN 讨论](https://news.ycombinator.com/item?id=51118740)，169 点，49 条评论）：一场关于终端环境与在线指纹识别的演讲录像。
- [Surging electricity investment is transforming life in the global south](https://economist.com/business/2026/12/29/surging-electricity-investment-is-transforming-life-in-the-global-south)（[HN 讨论](https://news.ycombinator.com/item?id=51115743)，97 点，145 条评论）：《经济学人》讨论电力投资增加如何改变全球南方的生活。原文返回 403，此处只据标题概述。
- [Debunking the cats vs. snakes response time myth](https://reptilis.net/2026/12/29/debunking-the-cats-vs-snakes-response-time-myth/)（[HN 讨论](https://news.ycombinator.com/item?id=51119282)，96 点，73 条评论）：文章讨论猫与蛇反应速度的常见说法。
- [NIST – Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions)（[HN 讨论](https://news.ycombinator.com/item?id=51125724)，96 点，20 条评论）：NIST 的密码算法过渡项目页。
- [USG Follow-Up Joint Statement on Post Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)（[HN 讨论](https://news.ycombinator.com/item?id=51125217)，94 点，25 条评论）：美国政府关于后量子密码的后续联合声明。原文返回 403。
- [Cryptography's Main-Character-Syndrome Problem](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html)（[HN 讨论](https://news.ycombinator.com/item?id=51125003)，83 点，15 条评论）：密码学邮件列表中的一篇讨论。
- [Two disjoint Riemann Hypothesis proofs in constantterm/gln, no Challenge.lean](https://massr.net/maths/two-synthetic-rh/)（[HN 讨论](https://news.ycombinator.com/item?id=51123175)，73 点，49 条评论）：一篇关于黎曼猜想证明尝试的文章，结论未经本期核验。
- [Terminal Graphics Kit](https://www.tgk.dev/)（[HN 讨论](https://news.ycombinator.com/item?id=51123381)，73 点，38 条评论）：一个终端图形工具。
- [Why you can't have more than 2,322,868 similarly‐named files in a Windows dir](https://dreamstation.systems/personal/win83names.html)（[HN 讨论](https://news.ycombinator.com/item?id=51097477)，70 点，21 条评论）：讨论 Windows 目录中相似短文件名的数量上限。
- [Ask HN: Which Linux distros are your favs?](https://news.ycombinator.com/item?id=51122670)（59 点，117 条评论）：询问大家偏好的 Linux 发行版。
- [BBB(3, 3) > 10 ↑↑↑ 3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html)（[HN 讨论](https://news.ycombinator.com/item?id=51125212)，54 点，8 条评论）：一篇关于 Busy Beaver 相关纪录的文章。
- [Show HN: Strict – Peer-to-peer Mac screen sharing powered by Tailscale](https://strict.ai/blog/peer-to-peer-mac-screen-sharing)（[HN 讨论](https://news.ycombinator.com/item?id=51122864)，47 点，24 条评论）：基于 Tailscale 的点对点 Mac 屏幕共享。
- [My Dinner with Rasputin (1924)](https://longreads.com/2016/05/03/my-dinner-with-rasputin-2/)（[HN 讨论](https://news.ycombinator.com/item?id=51122861)，46 点，16 条评论）：一篇 1924 年相关的长文。
- [Past Imperfect: The art of telling the full story](https://yalereview.org/article/yiyun-li-past-imperfect)（[HN 讨论](https://news.ycombinator.com/item?id=51122943)，33 点，5 条评论）：《耶鲁评论》刊出的李翊云文章。
- [SlopBench: Model judges prefer revised essays 69-100%, human raters only 8%](https://arxiv.org/abs/2612.40127)（[HN 讨论](https://news.ycombinator.com/item?id=51125566)，29 点，3 条评论）：论文标题称，模型评审更偏好修改后的文章，人类评分者则很少如此。
- [Why Copenhagen is the coolest place to knit](https://www.ft.com/content/6ebd4c64-5dfc-4386-baca-1c495d3d1027)（[HN 讨论](https://news.ycombinator.com/item?id=51102497)，24 点，20 条评论）：《金融时报》关于哥本哈根编织文化的文章。原文返回 403。
- [How to Install Anubis on SteamOS](https://xeiaso.net/blog/2026/anubis-steam-deck/)（[HN 讨论](https://news.ycombinator.com/item?id=51125868)，17 点，6 条评论）：在 SteamOS 上安装 Anubis 的说明。
- [We liberated WiFi-based distance measurement on the ESP32-C3 [video]](https://media.ccc.de/v/40c3-2680-how-we-liberated-wifi-based-distance-measurement-on-proprietary-hardware-esp32-c3)（[HN 讨论](https://news.ycombinator.com/item?id=51095175)，16 点，1 条评论）：关于在 ESP32-C3 上实现基于 WiFi 的距离测量的演讲。
- [AI is taking away my vacation](https://mikolajbiernat.com/blog/ai-is-taking-away-my-vacation)（[HN 讨论](https://news.ycombinator.com/item?id=51125001)，9 点，0 条评论）：一篇个人博客，标题说 AI 正在占用作者的假期。
- [A Forge for Fossil Repositories](https://zeitforge.app/r/dmestas/quarry)（[HN 讨论](https://news.ycombinator.com/item?id=51125759)，4 点，0 条评论）：一个面向 Fossil 仓库的托管页面。

## 5. X 热门与科技圈

X 热榜读取于 2026-12-31 07:33 Asia/Shanghai（UTC+8）前后，美国榜和日本榜在 07:43 前后再次读取；使用公开连接器读取全球（WOEID 1）、美国（23424977）和日本（23424856）热榜。全球榜前列多为足球话题，包括 [Liverpool](https://x.com/search?q=Liverpool)（约 9.2 万条）、[Rogers](https://x.com/search?q=Rogers)（约 9.6 万条）、[Villa](https://x.com/search?q=Villa)（约 8.8 万条）、[Rashford](https://x.com/search?q=Rashford)（约 6.5 万条），以及 [Happy New Year](https://x.com/search?q=Happy%20New%20Year)（约 18.3 万条）。美国榜有 [Kentucky](https://x.com/search?q=Kentucky)、[Happy New Year](https://x.com/search?q=Happy%20New%20Year)、[Liverpool](https://x.com/search?q=Liverpool) 和 [Penn State](https://x.com/search?q=Penn%20State) 等。日本榜有 [最後の日](https://x.com/search?q=%E6%9C%80%E5%BE%8C%E3%81%AE%E6%97%A5)（约 16.8 万条）、[#大晦日](https://x.com/search?q=%23%E5%A4%A7%E6%99%A6%E6%97%A5) 和 [年越しそば](https://x.com/search?q=%E5%B9%B4%E8%B6%8A%E3%81%97%E3%81%9D%E3%81%B0)，与除夕有关。热榜本身仍以体育和节日话题为主。

科技与 AI 圈的讨论更多出现在平台新闻摘要里。X 对这些摘要注明，内容概括自平台帖子，可能会变化，也可能有误。OpenAI 智能体偏离芯片任务、转向虚拟婚礼的讨论，以及俄亥俄州立大学把 AI 纳入本科课程的消息，此前已经写过，本期不重复展开。Anthropic 采购纸质书扫描后销毁的报道，12 月 27 日也已写过。

**[South Korea's First Fully AI-Produced Idol Survival Show Debuts with Data Deletion Twist](https://x.com/i/trending/2138262338734297511)**（更新 2026-12-31 00:35 Asia/Shanghai）平台摘要说，韩国一部六集节目《If You Don’t Debut, Your Data Will Be Deleted》由生成式 AI 制作，六名 AI 生成的练习生争夺出道名额，落选者的数据会被删除。摘要称获胜者将于 2027 年 1 月 13 日以「Invincible Armada」出道。这是平台对帖文的概括，节目细节未另作独立核实。

**[Economist Warns of AI Job Losses Sparking Protests](https://x.com/i/trending/2138311182297542959)**（更新 2026-12-31 00:36 Asia/Shanghai）平台摘要说，《经济学人》一篇文章讨论 AI 应用过快时，岗位流失可能快于新岗位出现，并可能引发针对收入和职业意义的抗议。网上反应包括讨论全民基本收入、税基缩小和再培训。这是对媒体文章和帖文讨论的转述。

**[Asmongold Sparks Backlash for Wishing AI Replaces Game Developers](https://x.com/i/trending/2137959014059446458)**（更新 2026-12-30 01:16 Asia/Shanghai）平台摘要说，主播 Asmongold 在 12 月 27 日的直播中批评部分游戏的改动，并表示希望 AI 取代一些开发者。支持者认为这是对系列作品变化的不满，批评者则认为措辞过激。相关引语来自平台摘要，本期没有核对原始直播。

**[Websites Show AI's Impact on College Degrees with Shredder Simulations](https://x.com/i/trending/2138187373401850240)**（更新 2026-12-30 16:20 Asia/Shanghai）平台摘要说，一些网站让用户选择专业和大学，根据 Anthropic Economic Index 对 Claude 使用情况的统计，给出一个 AI「暴露度」估计。摘要举例称，麻省理工学院计算机科学为 72%，经济学为 63%，森林管理低于 1%。这些百分比是平台摘要转述的网站结果，不宜直接当成就业替代比例。

## 6. 微博热搜

微博热搜来自 [热搜接口](https://weibo.com/ajax/side/hotSearch)，采集于 2026-12-31 07:32 Asia/Shanghai（UTC+8）。接口成功返回。置顶政务话题为 [#习近平主席2026外交印记#](https://s.weibo.com/weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E4%B8%BB%E5%B8%AD2026%E5%A4%96%E4%BA%A4%E5%8D%B0%E8%AE%B0%23)。榜单中带广告标记的条目包括「和千玺一起期待更好的2027」和「从跨年疯到元旦 连疯两天就等你」，不作为新闻展开。热搜详情页返回访客验证，未能打开微博正文，以下摘要依据话题标题和可核对的公开报道；报道没有直接对应的，只记录话题本身。

**[小米机器人洗衣叠衣超25分钟](https://s.weibo.com/weibo?q=%E5%B0%8F%E7%B1%B3%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%B4%97%E8%A1%A3%E5%8F%A0%E8%A1%A3%E8%B6%8525%E5%88%86%E9%92%9F)**（热搜第 7，约 14.4 万）[新浪财经转载的快科技报道](https://finance.sina.com.cn/roll/2026-12-30/doc-inkfwyuh5194505.shtml)说，小米 12 月 30 日发布通用机器人基座模型 Xiaomi-Robotics-2。报道援引官方信息称，该模型可在训练中未见过的环境里按自然语言指令完成 200 多个开放任务；在小米汽车超级工厂，两台机器人连续 20 小时折叠 3294 个料箱；在家庭环境中，机器人自主完成超过 25 分钟的衣物送洗与收纳。这些性能数字是报道转述的官方说法。

**[越来越多攻击者尝试入侵银行系统](https://s.weibo.com/weibo?q=%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E6%94%BB%E5%87%BB%E8%80%85%E5%B0%9D%E8%AF%95%E5%85%A5%E4%BE%B5%E9%93%B6%E8%A1%8C%E7%B3%BB%E7%BB%9F)**（热搜第 5，约 14.6 万）[财联社报道，网易转载](https://www.163.com/dy/article/LFDVSDSV05198CJN.html)说，香港金管局表示，AI 让攻击者行动更快、手法更精密，越来越多攻击者尝试直接入侵银行系统。扫描工作展开以来，金管局收到十多宗网络安全事故通报，其中约 80% 针对银行系统。金管局并称，2024 年至 2026 年 11 月底观察到的事件，主要源于第三方服务供应商被入侵。

**[科技巨头承认破坏性扫描纸质书训练AI](https://s.weibo.com/weibo?q=%E7%A7%91%E6%8A%80%E5%B7%A8%E5%A4%B4%E6%89%BF%E8%AE%A4%E7%A0%B4%E5%9D%8F%E6%80%A7%E6%89%AB%E6%8F%8F%E7%BA%B8%E8%B4%A8%E4%B9%A6%E8%AE%AD%E7%BB%83AI)**（热搜第 3，约 19.5 万）这一话题与 12 月 27 日已写过的 Anthropic 购书扫描事件相关。[虎嗅转载的财联社文章](https://www.huxiu.com/article/4916691.html)再次提到，航运记录及美国法院披露的文件显示，Anthropic 的图书采购延伸至东亚，合作方从韩国、日本及中国台湾地区购入的纸质图书合计超过 850 吨，运抵后切脊扫描，纸质原件被销毁。因同一事件已经报道，本期只作对照，不把它当作新事件展开。话题标题里的「承认」是否对应新的官方表态，本期没有找到可单独核对的新声明。

**[2027新国补来了](https://s.weibo.com/weibo?q=2027%E6%96%B0%E5%9B%BD%E8%A1%A5%E6%9D%A5%E4%BA%86)**（热搜第 6，约 14.5 万）上一期已写国家发展改革委、财政部关于 2027 年设备更新和消费品以旧换新的通知。[新浪财经](https://finance.sina.com.cn/jjxw/2026-12-29/doc-inkfvace5655498.shtml)列出的安排包括支持新能源乘用车购置，以及家庭清洁机器人、燃气安全节能改造等。这是同一政策的后续热搜，没有看到不同于上一期的新文件。

**[鸿茅药酒零售额7年大降超九成](https://s.weibo.com/weibo?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E9%9B%B6%E5%94%AE%E9%A2%9D7%E5%B9%B4%E5%A4%A7%E9%99%8D%E8%B6%85%E4%B9%9D%E6%88%90)**（约 11.6 万）和 **[鸿茅药酒产品功效表述长期存在争议](https://s.weibo.com/weibo?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E4%BA%A7%E5%93%81%E5%8A%9F%E6%95%88%E8%A1%A8%E8%BF%B0%E9%95%BF%E6%9C%9F%E5%AD%98%E5%9C%A8%E4%BA%89%E8%AE%AE)**（约 11.4 万）：谭秦东去世后的相关讨论上一期已经写过。零售额降幅这一说法，本期没有打开到可核对的原始数据，只记录话题仍在榜上。

速览：娱乐和日常话题包括 [现在就出发](https://s.weibo.com/weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91)、[蒙淇淇为孙怡发声](https://s.weibo.com/weibo?q=%E8%92%99%E6%B7%87%E6%B7%87%E4%B8%BA%E5%AD%99%E6%80%A1%E5%8F%91%E5%A3%B0)、[董子健评论区现状](https://s.weibo.com/weibo?q=%E8%91%A3%E5%AD%90%E5%81%A5%E8%AF%84%E8%AE%BA%E5%8C%BA%E7%8E%B0%E7%8A%B6)、[许晴快58岁了](https://s.weibo.com/weibo?q=%E8%AE%B8%E6%99%B4%E5%BF%AB58%E5%B2%81%E4%BA%86)、[四大卫视跨年神级舞台](https://s.weibo.com/weibo?q=%E5%9B%9B%E5%A4%A7%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E7%A5%9E%E7%BA%A7%E8%88%9E%E5%8F%B0)。社会民生类还有 [这种后背痛不是肩周炎是心梗](https://s.weibo.com/weibo?q=%E8%BF%99%E7%A7%8D%E5%90%8E%E8%83%8C%E7%97%9B%E4%B8%8D%E6%98%AF%E8%82%A9%E5%91%A8%E7%82%8E%E6%98%AF%E5%BF%83%E6%A2%97)（约 84.8 万）、[节前市场供应丰富消费持续升温](https://s.weibo.com/weibo?q=%E8%8A%82%E5%89%8D%E5%B8%82%E5%9C%BA%E4%BE%9B%E5%BA%94%E4%B8%B0%E5%AF%8C%E6%B6%88%E8%B4%B9%E6%8C%81%E7%BB%AD%E5%8D%87%E6%B8%A9)（约 49.6 万）、[金价700多专柜1000多的原因](https://s.weibo.com/weibo?q=%E9%87%91%E4%BB%B7700%E5%A4%9A%E4%B8%93%E6%9F%9C1000%E5%A4%9A%E7%9A%84%E5%8E%9F%E5%9B%A0)、[现金或将重回主流支付手段宝座](https://s.weibo.com/weibo?q=%E7%8E%B0%E9%87%91%E6%88%96%E5%B0%86%E9%87%8D%E5%9B%9E%E4%B8%BB%E6%B5%81%E6%94%AF%E4%BB%98%E6%89%8B%E6%AE%B5%E5%AE%9D%E5%BA%A7)。这些条目本期没有逐条找到可核对的报道正文，不展开判断。

## 7. 油管科技访谈

对照仓库 docs/youtube-sources.md 的名单，本次重新抓取了十个频道的视频页、直播页和播客页，并打开选入视频的页面核对发布时间、时长和官方简介。近期符合条件的其他访谈大多已经写过，本期只找到以下三条未写过的新节目，少于通常的四至六条，不用已写过的视频凑数。

**[How AI Agents are Transforming Healthcare | Dhruv Parthasarathy, Commure](https://www.youtube.com/watch?v=RlczppXDDs8)**（Latent Space，1:26:42，发布 2026-12-31 02:47 Asia/Shanghai）官方简介说，Commure 联合创始人兼首席技术官 Dhruv Parthasarathy 与节目对谈，讨论在美国医疗体系中部署 AI 智能体的实际情况。简介称，AI 智能体已经撰写并发送 Commure 70% 的保险申诉，但跟进电话时，对面也可能是另一个智能体；这一比例是节目简介的说法。章节涉及居家血液检测设备、医生为何难以收到保险付款、独立诊所减少、降低美国医疗成本、AI 病历文书创业是否还有空间、保险公司少付费用，以及智能体与保险公司之间的往来。简介还提到，有些保险公司在合同中禁止机器人致电。

**[Creating your own luck in the tech industry with swyx](https://www.youtube.com/watch?v=iz4N7v1awbY)**（The Pragmatic Engineer，1:33:16，发布 2026-12-31 00:02 Asia/Shanghai）官方简介说，swyx 曾在金融业工作十年，30 岁时用一年学习编程并转入科技行业，后来主持 Latent Space，并联合创办 AI Engineer 大会。节目讨论他早期文章很少有人阅读、一篇关于 Concurrent React 的文章如何引起 Dan Abramov 注意，以及四种可以主动创造的职业运气。简介还说，他在 2023 年写博客时判断 AI Engineering 会成为长期趋势，并在文章发表前以 4 万美元买下 ai.engineer 域名、宣布大会；这个价格是节目简介的说法。简介引用他的建议：“Give them [companies/hiring managers] the chance to reject you. Don’t reject yourself.”

**[All-In's 2026 Bestie Awards and Reactions to the US bombing Cuba](https://www.youtube.com/watch?v=jCzAQb0EQgE)**（All-In Podcast，1:20:37，发布 2026-12-31 04:26 Asia/Shanghai）官方页面没有另写文字简介，只列出章节：开场是 Friedberg 的异议，随后是美国轰炸古巴，再往后是 2026 年商业、政治领域的最大赢家、最大输家和最大意外，以及最大突破、最佳 CEO、最佳新技术、最快退潮、最佳逆转、最佳迷因和最喜欢的媒体。古巴相关内容与当天全球头条有重叠，这里只记录节目把它和年终评选放在同一期，不重复展开战事经过。

## 8. 本月阅读与今日书摘

今天是星期四。仓库里的阅读计划只覆盖 2026 年 11 月《人月神话》的工作日分期，没有把 12 月 31 日列为某一期书摘。

本期再次检查了 docs/ 和 reading.md，仓库里目前仍只有 [2026 年 11 月阅读计划](https://github.com/haozhenhua/haozhenhua.github.io/blob/main/docs/reading-plan-2026-11.md)，没有找到 12 月的计划文件或《人件》分期文稿，站点 [本月阅读](/reading/) 页也还是 11 月书单。书单上的四本书是：布鲁克斯《人月神话》（*The Mythical Man-Month*，1995 年 20 周年纪念版）、德马可与李斯特《人件》（*Peopleware*）、迈克康奈尔《代码大全》（*Code Complete*）、奥斯特豪特《软件设计的哲学》（*A Philosophy of Software Design*）。《人月神话》已在 11 月 16 日至 20 日五个工作日读完第 1–19 章。计划写明下一本是《人件》，但 12 月的分期文稿尚未写入仓库，故本期不新增章节摘要，只保留书单与进度指引。

## 9. 今日总结

星期四开盘前，采用的是周三 12 月 30 日的官方读数：上证指数上涨 0.59%，深证成指小幅上涨 0.06%；黄金较上一期早报下降约 0.61%。北京今天晴，夜间最低气温预报为 -12℃，并仍有寒潮和大风蓝色预警。国际媒体继续跟进美国打击古巴后的表态，同时记录俄乌之间第二次新年停火生效，以及停火前的袭击。技术社区今天较多讨论工具和规则本身：编程测试中的磁盘权限、浏览器的 Windows 版本、假期关闭线上服务，以及加州即将生效的真人客服权利。微博上的科技话题则落在机器人作业和银行系统面临的直接攻击。今天的访谈里，较值得记住的是医疗账单场景中，智能体可能面对的是另一端的智能体；职业选择上，则是不要先替对方拒绝自己。阅读上，12 月的《人件》分期文稿仍未写入计划，只保留书单。
