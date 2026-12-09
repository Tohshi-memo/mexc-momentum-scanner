# Decision Report

- generated_at: 2026-12-09T21:56:28.054271+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20814**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.43% / filled 20/20。**
- 全期間 MARKET基準: n=20814, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.43%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.43% | **+0.43%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 15/20 | 75.0% | +1.26% | **+0.94%** |
| LIMIT_1PCT | 17/20 | 85.0% | +0.55% | **+0.47%** |
| MARKET | 20/20 | 100.0% | +0.43% | **+0.43%** |
| LIMIT_ATR | 14/20 | 70.0% | +0.52% | **+0.37%** |
| LIMIT_3PCT | 12/20 | 60.0% | +0.57% | **+0.34%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_9PCT_LONG | 3/20 | 15.0% | +1.10% | **+0.16%** |
| LIMIT_7PCT_LONG | 7/20 | 35.0% | +0.22% | **+0.08%** |
| MARKET_LONG | 20/20 | 100.0% | +0.03% | **+0.03%** |
| LIMIT_8PCT_LONG | 6/20 | 30.0% | +0.00% | **+0.00%** |
| LIMIT_6PCT_LONG | 8/20 | 40.0% | -0.04% | **-0.02%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 306件 (TP 113 / SL 183 / EXP 10)
- 最新: SOXL/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,453.64** / 初期 $100.00 (+2353.64%)
- 確定: 8292件 (Win 2361 / Loss 2658 / Flat 3273) / skip 9083件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: MSTU/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,453.64

## 4. Robust Adaptive DryRun ($100)

- 残高: **$538.08** / 初期 $100.00 (+438.08%)
- 確定: 5719件 (Win 1517 / Loss 1204 / Flat 2998) / skip 8506件
- 成長率目線: 平均log +0.000294 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EDEN/USDT:USDT `LIMIT_FIB1272` EXPIRED account +0.00% 残高後 $538.08

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8980件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000106 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-09T21:56:13.747083+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.43% price=49910.3
- Funnel: target 1110 → liquid 148 → pre 50 → checked 50 → surge 2 → strict 2
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ALLO/USDT:USDT | +13.12% | $6,886,944.33 |
| POWER/USDT:USDT | +12.37% | $5,096,712.46 |
| SKYAI/USDT:USDT | +9.10% | $1,056,452.64 |
| KAT/USDT:USDT | +8.14% | $1,174,704.44 |
| CBRSSTOCK/USDT:USDT | +6.36% | $1,348,610.84 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| PORTAL/USDT:USDT | below_1h_threshold | +4.74% | +5.18% |
| SOXL/USDT:USDT | below_1h_threshold | +4.45% | +4.88% |
| KORU/USDT:USDT | below_1h_threshold | +3.49% | +3.93% |
| IRENSTOCK/USDT:USDT | below_1h_threshold | +3.32% | +3.75% |
| CSOPSKHYNIX2L/USDT:USDT | below_1h_threshold | +2.93% | +3.37% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
