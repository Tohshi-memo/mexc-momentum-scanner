# Decision Report

- generated_at: 2026-12-08T19:56:25.742311+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20751**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.51% / filled 20/20。**
- 全期間 MARKET基準: n=20751, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.51%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.51% | **+1.51%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 19/20 | 95.0% | +2.01% | **+1.91%** |
| MARKET | 20/20 | 100.0% | +1.51% | **+1.51%** |
| LIMIT_2PCT | 15/20 | 75.0% | +0.75% | **+0.56%** |
| LIMIT_10PCT | 2/20 | 10.0% | +2.00% | **+0.20%** |
| LIMIT_9PCT | 2/20 | 10.0% | +2.00% | **+0.20%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_9PCT_LONG | 7/20 | 35.0% | +2.08% | **+0.73%** |
| LIMIT_10PCT_LONG | 4/20 | 20.0% | +2.22% | **+0.44%** |
| LIMIT_FIB1272_LONG | 8/20 | 40.0% | +0.59% | **+0.24%** |
| LIMIT_FIB1618_LONG | 2/20 | 10.0% | +1.67% | **+0.17%** |
| LIMIT_6PCT_LONG | 10/20 | 50.0% | +0.16% | **+0.08%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 302件 (TP 111 / SL 181 / EXP 10)
- 最新: ZHIPUSTOCK/USDT:USDT SL_HIT PnL -3.12% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,455.29** / 初期 $100.00 (+2355.29%)
- 確定: 8265件 (Win 2352 / Loss 2640 / Flat 3273) / skip 9047件
- 成長率目線: 平均log +0.000387 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ENA/USDT:USDT `LIMIT_3PCT_LONG` EXPIRED account +0.00% 残高後 $2,455.29

## 4. Robust Adaptive DryRun ($100)

- 残高: **$541.87** / 初期 $100.00 (+441.87%)
- 確定: 5716件 (Win 1517 / Loss 1202 / Flat 2997) / skip 8446件
- 成長率目線: 平均log +0.000296 / 幾何平均 +0.030% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0108 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ENA/USDT:USDT `LIMIT_2PCT_LONG` EXPIRED account +0.00% 残高後 $541.87

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8913件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000150 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T19:56:11.359675+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.03% price=47588.6
- Funnel: target 1107 → liquid 127 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 74.2 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| PORTAL/USDT:USDT | +27.02% | $2,483,022.51 |
| ENA/USDT:USDT | +22.50% | $19,411,754.60 |
| FF/USDT:USDT | +9.45% | $2,172,434.96 |
| MUBARAK/USDT:USDT | +9.00% | $1,608,967.00 |
| SNXX/USDT:USDT | +7.16% | $41,020,741.39 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| FF/USDT:USDT | below_1h_threshold | +3.85% | +3.88% |
| SNXX/USDT:USDT | below_1h_threshold | +3.15% | +3.18% |
| MSTRSTOCK/USDT:USDT | below_1h_threshold | +3.05% | +3.08% |
| SNDKSTOCK/USDT:USDT | below_1h_threshold | +1.50% | +1.53% |
| CRCLSTOCK/USDT:USDT | below_1h_threshold | +1.43% | +1.46% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
