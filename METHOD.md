# 数据说明与复算

[返回研究](README.md)

## 运行

Python 3.9 及以上，无第三方依赖。在仓库根目录执行以下命令。第一条读取提交的 CSV。第二条额外从原版 RailPulse 离线页面重建两份站点结果。

```sh
python3 analyze.py
python3 analyze.py ../railpulse/index.html
```

使用 [RailPulse V7](https://github.com/stoneflyme/railpulse/tree/c67d18c71a3268c9607c51b40294b2a35baf54ce) 的本地 Git 快照 c67d18c，内地数据由原项目于 2026-12-30 从[列车视界](https://trainvisual.top/global_map)下载。可将该版本 index.html 放在上述位置，勿用 GitHub 展示源码的网页。未随本仓库再分发整份时刻表。在线站点可能已经更新。

## 评分数据

来自作者的《261229_分省高铁主动性排名_线路核对版.xlsx》五张工作表的文本导出，移除工作表排版及行索引。原始超链接未随文本导出，costs.csv 末列留空。原表为研究样本，不是全国项目普查。

- provinces.csv 为输入，样本数含 A、B、C。A 是原研究的国家干线类，B 是地方参与推动类，C 是地方主导类。原表以时速 200 公里及以上为门槛。没有完整的逐项目 A 类底表，257 是分省数量之和。西藏无符合条件记录，不排名。
- lines.csv 为 121 条 B+C 的目录匹配。按[中国动车组骨干](https://www.china-emu.cn/RailRoads/Mainlines/)及[区域](https://www.china-emu.cn/RailRoads/Area/)目录做第二维分类，与出资属性分开。安徽 8 条区域、3 条骨干、1 条待核。杭黄和昌景黄对应杭昌不同区段，合泗待核。目录相同不自动合并或改判出资属性。
- costs.csv 为 31 条 C 类金额，单位亿元。沿用历史名义金额，缺失时原表按有公布值项目的每公里投资中位数补估，程序读取已采用金额，逐省校验。暂未逐项核对所有概算边界、资本结构和工程期次。
- baseline.csv 与 scenarios.csv 保留原结果供回归校验。脚本比较综合、意愿、去投资、半权与零权五组分数，并检查数量与成本。速度和节点沿用分省汇总，无法从线路名称独立还原。节点是样本所列地级地区等的去重数，直辖市按区举例。安徽 15 个节点与全省通达城市总数口径不同。

## 公式

将各列除以各自最大值再乘 100，依次记为 P（B+C）、C（主导数）、M（主导项目金额）、V（B+C 中 350 级项目数）、H（所列节点）。原最大值依次为 12、5、1236.5、9、16。

- 意愿 W = (P+C)/2。落地规模 D = (M+V+H)/3。综合 = 0.4W + 0.6D。C 同时进入两列，主导项目因此获得额外权重。
- 骨干半权、零权仅从综合分扣去 20 × 骨干数 × 0.5 或 1 ÷ 12。双列和待核不扣。其他列保持原值，不能解读为完整剔除这些工程。
- 去投资、去速度、去参与数量分别去掉 M、V、P，剩余四项等权。占比版将 P 换成 (B+C)/样本数，仍按最大占比归一。约 749 亿版只改安徽 M 的分子，仍低于山东上限。
- 排名取严格高于该分数的地区数加一，相差不超过 1e-9 视为并列。CSV 保留四位小数，图表分项一位，正文两位。
- 这套模型对工程规模和高速度有明确偏好，不能直接比较单位财力努力、运营质量或因果效应。三条新线之外没有对全国 C 类逐条做同强度尽调。

## RailPulse 观察口径

stations.csv 选取 11 条具名线路，按 stops 展开站名组。斜线代表同组候选站，不能保证同站换乘。railpulse.csv 只查询列出的方向，同一 runs 记录先停出发站再停到达站，以终点到时减起点发时。重复站名只取最后一次；不筛具体径路。相同发到时刻仅算一组以减轻车次改号造成的重复，也可能合并同时刻的不同列车。最短示例并列时按车次字符串排序。结果不代表每日实际开行对数、余票、客流或新线节时。不要将筛选层的缺线解释为没有铁路。

## 外部证据索引

1. [安徽省投资集团铁路史画专题介绍（转载）](https://www.sohu.com/a/470890429_121106991) — 2004 年会商、2005 年出资人代表、协调机制。机构自述用于核对制度沿革。
2. [安徽省投资集团 2019 年第一期公司债券募集说明书](https://static.sse.com.cn/disclosure/bond/announcement/corporate/c/3685546622441824629801875.pdf#page=101) — 检索“自2009年起”，早期财政安排。
3. [安徽日报，2026-03-17，安徽铁路的跨越之路](https://szb.ahnews.com.cn/ahrb/content/202603/17/c1129334.html) — 2025 年末里程、“十四五”铁路出资和固定资产投资。
4. [国家铁路局，安徽三条高铁同日开通运营](https://source.nra.gov.cn/xwzx/xwxx/xwlb/202611/t20261127_352428.shtml) — 开通日期、新站和正线长度。
5. [人民网安徽频道，三条高铁同日开通](https://ah.people.com.cn/n2/2026/1127/c227131-41762969.html) — 线路交会、五县通车及合计里程。
6. [国务院国资委，三条高铁试运行](https://wap.sasac.gov.cn/n16582853/n16582893/c36101390/content.html)及[中国铁科院，重难点工程](https://www.rails.cn/html/news/2/2026/20261030_69547.html) — 里程门槛、桥隧及工程背景。
7. [安徽日报·中安在线，2026-11-28，三线齐通 发展提速](https://ah.anhuinews.com/szxw/202611/t20261128_9828497.html) — 三线总投资、省投资集团资本金占比、累计出资。
8. [安徽经济网，三线齐通 发展提速](https://www.ahjjw.com.cn/detail/572587.html)及[安徽高铁的大奇迹日](https://www.ahjjw.com.cn/detail/572792.html) — 淮阜参资城市与巢马代建。与 7 有同源报道，不作独立样本重复计算。
9. [安徽省投资集团 2026 年科技创新公司债券第一期募集说明书](https://static.sse.com.cn/disclosure/bond/announcement/company/c/new/2026-07-23/245601_20260723_SM7I.pdf#page=92) — 检索“巢马城际”，发行人投资 64.19 亿元，表中总投资 256.76 亿元，与开通报道概算有差异。
10. [安徽省投资集团 2026 年科技创新公司债券第二期募集说明书](https://static.sse.com.cn/disclosure/bond/announcement/company/c/new/2026-10-09/246169_20261009_ZYH8.pdf#page=87) — 检索“海螺集团国有股份”“时间差”，核对收益用途与过渡融资。

## 全省线路总览补充来源

[国家铁路局合泗段开通资料](https://www.nra.gov.cn/xwzx/tpsp/tpxx/202512/t20251230_350326.shtml)及[安徽省投资集团已完工项目清单](https://static.sse.com.cn/bond/bridge2/disclosure/announcement/c/202507/8f19c6_20250701_SO0C.pdf#page=98)。正文按建设项目整理，与按运营通道命名的 RailPulse 线路不一一对应。图中补入合肥西至泗县东、阜阳西至双堆集的 V7 补充轨迹。

## 贡献与许可

更正请附原始批复或公开披露链接、日期、线路别名、建设范围、金额性质、出资主体与变化原因。保留旧基线，新口径另列情景。原始研究文字与原创图表采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，署名 stoneflyme / anhui_survey。代码见 LICENSE。外部数据、引用和商标遵循各自来源条款。


## 重建图文报告

将 RailPulse V7 的 index.html 放到相邻目录，按下列步骤复算并生成 PDF、单页 HTML、文章 Markdown 和地图。首次发布的 PDF 和 HTML 也可直接从仓库下载。

```sh
python3 -m pip install reportlab pypdfium2 Pillow
export RAILPULSE=../railpulse/index.html
python3 analyze.py "$RAILPULSE"
python3 report.py
```

默认使用 macOS 华文黑体简体字形。其他平台可用 FONT_R 和 FONT_B 环境变量指定简体中文常规和粗体 TTF 字体。报告的正文与表格按本期数据编辑，更新样本后请复核文中的固定数值与版式。
