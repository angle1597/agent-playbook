# 2026-12-11 量化研究总汇（摘要，全文在 angle1597/ashare-data research/）

日期：2026-12-11。主线：无主线。目标：十天涨 50% 的股票。

## 结论（一句话）

- R3 已作废（重建 1.230x，全线失败）；W4（涨停次日 3–4% 低开买入、次日收盘卖出）是唯一过线候选，六年中位 3.80x、九年 7.92x，纸上跟踪、不买入。
- 十天涨 50% 的“幸运”不是可复制信号：涨停链算术必然 + 极端波动尾部 + 周度聚类，事前最强信号命中率 1.3%–2.6%、按它买期望仍为负。
- 辩论攻防结论：均值负是入场错（周五买）+ 离场错（10 日固定持有）+ 池子错（筛波动不是筛方向）叠加，不是目标做不到的证明；下一测是换入场日、加 t+3 不涨停离场、池内 t+1 涨停分组。
- 今日盘面（2026-12-11 午盘）：三大指数全跌、超 3800 只下跌，无机会；强制票证通电子盘中触及跌停、回撤 11.3% 已触发离场。

## 数字

- R3 重建（v2 宇宙 1500×3446，30 种子，0.5% 成本）：trailing 3% 中位 1.230x、p10 0.803；fixed 5d 1.534x、p10 0.982——全失败，旧 2.363x 作废。
- W4：六年中位 3.7996x、p10 2.8857；九年中位 7.9152x、p10 6.0482；每笔均值 +1.55%、中位 +0.68%；约 25 笔/年；1% 成本下 2024–26 段失败。
- 幸运溯源：1,661 笔 10 日 +50% 事件，平均 4.7 个涨停日、≥3 连板占 70.4%、中位第 9 天才摸到；前 40 日涨停 ≥11 个命中 1.355%、均值净 −4.81%；涨停 ≥6 且 20 日收益 ≥0% 命中 1.224%、均值净 −3.85%；12 格前置信号均值净全负。
- 题材/公告只能事后解释，不能当入场条件；唯一窄口是公告日可识别的控股权变更、业绩预增，均未测。
- 每 10 分钟自动找一个 alternative 策略跑回测的定时任务已建（ten-minute-alternative-backtest），选题只围绕十天涨 50%。

## 已推文件（ashare-data research/，28 份）

lucky-origin-1/2/4、debate-pro-1/2、debate-con-1/2、market-today-20261211、continuous-work-loop、topic-focus-10d50、topic-limitup-nextclose5d、topic-firstboard-pullback、rebuild-r3-fixed、redteam-fix-rerun、daily-pick-2026-12-11-forced/preliminary、ten-year-backtest、expert-strategy-pick、why-50pct、target-10d-50pct、volume-attention、active-dig；research/18w/：31_continuous_loop.py、backtest-queue.jsonl、31_lucky_origin2.py/.prereg/.json/.log。

## 未推（本地无文件，不编）

- lucky-origin-3（涨停链机制团）、debate-verdict（裁判总结）、topic-dig-continuous：子代理未交付，本地不存在。
