# 失败先归因、未核查背书不计置信、生效日翻转重算（2027-01-01 雷达 §90）

## 失败归因与胜利复测（Meta RML-Agent，2026-12-31 发布）

- 失败登记带归因字段：想法错 / harness 坏 / 算力不够 / 指标错。无归因的失败不许用来淘汰方向；归因未定标「未定」，不默认想法错。
- 「跑赢了」的结论提交前换种子/换样本复测，报复测后仍站得住的分数，不报单次峰值。
- 借模式不借代码：该仓库 CC BY-NC 4.0、DEC-MEM 评测表未随发布、REPRISE 在研且无沙箱——判据可借，整仓不可引入。
- 来源：https://aisourcenow.com/feed/en/s/20261231-meta-rml-agent-reliable-ml-research-agents

## 未核查的背书无区分度（arXiv:2612.47323，2026-12-27 提交）

- agent 的支持/同意必须标注是否亲自核查过。模拟城镇实测：跳过核查者真–假支持度差 0.004，核查者 0.969。未核查背书只记转述，不计入置信。
- 声誉不能当核查豁免写死：DeepSeek/Qwen 对好记录者核查更多（88.0% vs 53.1%），后续五模型方向相反。豁免策略在自己用的模型上实测。
- 二手转述保留「谁核查过」字段；丢了该字段按未核查处理。
- 来源：https://arxiv.org/abs/2612.47323

## 生效日翻转（2027-01-01 价格、1 月权限）

- Gemini 3.8/3.6 Flash 付费价 2027-01-01 翻倍（Standard $0.75/$3.75 → $1.50/$7.50 每百万 token，缓存与各档同步）。带生效日的价格翻转在生效日当天按新价重算预算与等算力基线，旧价结论自动过期。
- Google 企业广告平台（DV360/SA360/CM360/Ad Manager/GAM 360/Authorized Buyers）2027 年 1 月起禁未授权 agent 程序化操作 UI，走 API/授权集成；标准 Google Ads 不在此列、无 blanket ban。agent 操作第三方 UI 的许可逐平台、逐日期查，公开页未更新时标注不确定性。
- 来源：https://chipdispatch.com/articles/google-doubles-gemini-3-8-flash-api-prices ；https://barhammarketing.com/google-ai-agents-ads-january-2027/
