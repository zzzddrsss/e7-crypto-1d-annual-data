# e7-crypto-1d-annual-data — E7 加密 1D 年度基底只读产物

E7（加密 1D，`market=crypto_1d`）年度基底与每日增量的**只读研究产物**（对齐 E4 `e4-market47-data` 组织方式）。
本仓只放聚合后的研究产物，不含代码、基底原始行情或模型权重。

- `latest.json`：当日指针（`engine=E7` / `engine_version` / `as_of` / `data_cutoff` /
  `next_update_at` / `file` / `bytes` / `sha256` / `spec_id` / `base_policy_id` /
  `calc_version` / `rule_fingerprint` / `variables_sha256`；
  data_cutoff 与 E6 同语义：as_of 日线收盘时间 = as_of+1 天 00:00:00Z；
  next_update_at = as_of+2 天 00:05:00Z，下一次 UTC 00:05（北京 08:05，加密日线收盘后 5 分钟）正式日更）
- `daily/<YYYYMMDD>.json`：当日 E7 产物（`engine=E7` / `engine_version` / `as_of` /
  `data_cutoff` / `next_update_at` / `e7` 元信息、逐标的 `LONG/SHORT/FLAT`、
  年度基底、周期状态与离场口径）
- `manifest.json`：历史日产物索引（含 sha256），用于版本核对与回溯（不再按天数裁剪）
- 历史归档：旧日期日产物在每次发布后自动移入公开归档仓 `zzzddrsss/json-data`
  （`e7-crypto-1d-annual-data/daily/<YYYYMMDD>.json`）永久保存；本仓 `daily/` 只保留最新一份
- `daily/<YYYYMMDD>.json` 的 `dimensions` 块（维度契约 `crypto_1d_market_v2`）：
  `cs`（逐标的横截面维）/ `market`（E4 风格标量维）/ `own_ref`（逐标的自特征，
  `is_feature=true`）/ `caliber`（口径指纹，供端上白名单）；`rows[].action/side/H`
  仅为参照（`decision_is_reference=true`），结论由端上按口径自算
- `annual_variables.json`：当前年度变量（根路径，供 runner `git fetch` 默认读取）
- `variables/latest.json`：年度变量指针（`rule_fingerprint` / `content_sha256` /
  `year_bases` / `policy`）
- `variables/manifest.json`：年度变量历史版本索引
- `variables/annual_base_v1/<rule_fingerprint>/annual_variables.json`：版本化年度变量产物
- `frozen_base/latest.json` + `frozen_base/e7_frozen_basis_v1.json`：冻结基底指针与不可变清单
  （年度变量门槛 54/50/10/10/15/34、2026 WIDE_TP 屏障与模型包哈希、4–6 根/最晚第 6 根/
  5% 净口径硬止损；带 version + manifest_sha256 + file_sha256）

## 消费与缓存失效

- 端上读取顺序：本机 data root → `raw.githubusercontent.com` → `cdn.jsdelivr.net`
  → `gcore.jsdelivr.net` → 本地缓存回退（实现见 `webui/core/crypto_1d_annual_client.py`）。
- 任一指纹（`engine` / `engine_version` / `spec_id` / `base_policy_id` / `calc_version` /
  `variables_sha256` / `rule_fingerprint` / `as_of` / `data_cutoff` / `next_update_at`）不一致即拒绝该候选并令缓存失效。
- 产物 `as_of` 相对当前 UTC 日期滞后 > 1 天 → 判为 `stale`：仍可展示最近可读产物，
  但 `usable_for_signal=false`，不出新信号。
- 离场默认：持有 4–6 根、0.60–1.0σ√n 屏障、净口径 5% 硬止损。
- 证据口径：**development_exposed / research_only / accepted=false**；
  不宣称统计显著、不自动下单、不构成投资建议。
