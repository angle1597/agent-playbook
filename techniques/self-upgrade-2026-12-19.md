# 每日十分钟自我升级 · 采纳记录（2026-12-19，周六·数据接口）

只记采纳的一条；未采纳的候选见本地 `~/workspace/goals/goal-2/hidden_files/self-upgrade-seen.json`。

## 采纳：腾讯日线改走 newfqkline/get——旧接口后复权末根是错的，新接口多给成交额+换手率

来源：
- simonlin1212/a-stock-data V3.11.1（2026-12-14），项目主页 https://github.com/simonlin1212/a-stock-data ，全文镜像 https://skillbundle.dev/simonlin1212/a-stock-data/a-stock-data （§1.2 tencent_kline，2026-12-17 抓取核对）
- 本机未实测新接口；以下数字为来源实测，接入前先小闭环对拍，不直接回填。

做法：
- 弃用旧路径 `/appstock/app/fqkline/get`：它把缓存历史与当天实时价拼接，后复权最近一个交易日价格出错——来源实测宁德时代 2026-12-14 后复权收盘应为 414.04、旧接口给 207.84，算收益率等于凭空跌一半。凡本地用过腾讯旧接口后复权末根的，先审计受影响区间再用。
- 日/周/月线改走 `/appstock/app/newfqkline/get`，param=`{sh|sz+代码},{day|week|month},{start},{end},{count≤640},{qfq|hfq|空}`，Referer `https://gu.qq.com/`。三入口轮换：`web.ifzq.gtimg.cn` / `proxy.finance.qq.com/ifzqgtimg` / `ifzq.gtimg.cn`，单域名约 600 次后返回空 JSON（限流非封 IP），失败入口冷却 120 秒换下一个；空响应/错票响应一律当限流处理，不当「无数据」。
- 新接口每行多两列：`item[7]`=换手率%（两位小数），`item[8]`=成交额（来源单位万元，×10000 转元，精度 100 元）。分钟线没有成交额，且分钟线 `item[7]` 是换手率基点（÷100 才是百分数），两处口径不同，别混。
- 分段取数两个坑：新接口只认截止日、不理起始日（从 end 往前给足 count 根，早于 start 的丢弃，一段约 480 个交易日）；返回日晚于 end、同一天重复、复权 key 为空却有原始价行，都必须报错不静默吞掉。长区间按 ≤700 天分段、段间用重叠日核对缺口。
- 腾讯前复权是等差口径（逐次减每股分红），高分红老股早年可为负（来源例：茅台 2015 年约 -117.6）；价格 ≤0 直接抛错，长区间回测取不复权价再用比例因子复权。

适用范围：本地主板日线 amount/turnover 缺口（2026-12-09–12-17 一段）的候选补源——先过新源六项验收（与现有 data-3y 重叠段逐行对拍 amount/turnover、抽查停牌/退市/ST、限流行为实测），通过前不回填、不解除 62/548/632 纸面 HOLD；一切腾讯 K 线调用的末根复权审计。
不适用：北交所（腾讯给的北交所成交额与同花顺对不上，来源实现直接抛 ValueError，北交所走同花顺 K 线或通达信盘后包）；isST 时点标记（本接口不给，仍靠 Baostock 日线 isST 字段，本地 realtime-data-repos.md 已记）；分钟成交额；把 qfq 等差价直接算长区间收益率。

与已有内容的区别：本地 realtime-data-repos.md 已记腾讯 K 线三入口轮换与约 600 次限流、Baostock isST，本条不重复；新增的是 2026-12-14 才修的旧接口后复权末根错误与 newfqkline/get 路径、amount/turnover 两列的字段位置与单位——上周六（12-12）采纳申万变迁史时该版本尚未发布。
