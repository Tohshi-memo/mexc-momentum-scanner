# Decision Report

- generated_at: 2026-12-03T03:01:18.148586+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20281**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.02% / filled 20/20。**
- 全期間 MARKET基準: n=20281, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.02%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.02% | **+1.02%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT | 5/20 | 25.0% | +4.88% | **+1.22%** |
| MARKET | 20/20 | 100.0% | +1.02% | **+1.02%** |
| LIMIT_2PCT | 17/20 | 85.0% | +0.84% | **+0.71%** |
| LIMIT_1PCT | 17/20 | 85.0% | +0.48% | **+0.41%** |
| LIMIT_6PCT | 7/20 | 35.0% | +1.05% | **+0.37%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_9PCT_LONG | 4/20 | 20.0% | +2.82% | **+0.56%** |
| LIMIT_10PCT_LONG | 2/20 | 10.0% | +5.11% | **+0.51%** |
| LIMIT_8PCT_LONG | 8/20 | 40.0% | +1.00% | **+0.40%** |
| LIMIT_BB3S_LONG | 3/4 | 75.0% | +0.39% | **+0.30%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +0.31% | **+0.28%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,185.90** / 初期 $100.00 (+2085.90%)
- 確定: 7984件 (Win 2294 / Loss 2577 / Flat 3113) / skip 8858件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: RIVER/USDT:USDT `LIMIT_7PCT` EXPIRED account +0.00% 残高後 $2,185.90

## 4. Robust Adaptive DryRun ($100)

- 残高: **$476.26** / 初期 $100.00 (+376.26%)
- 確定: 5412件 (Win 1445 / Loss 1164 / Flat 2803) / skip 8280件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0470 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: RIVER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $476.26

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8442件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000250 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T03:01:07.964774+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.02% price=59276.8
- Funnel: target 1103 → liquid 137 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 68.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +50.93% | $19,904,511.99 |
| MARSCOIN/USDT:USDT | +29.40% | $2,362,991.08 |
| 1000RATS/USDT:USDT | +17.16% | $1,037,835.02 |
| SI/USDT:USDT | +17.03% | $1,557,443.41 |
| FIGHT/USDT:USDT | +15.80% | $19,383,661.10 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| KORU/USDT:USDT | below_1h_threshold | +1.30% | +1.33% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +0.73% | +0.75% |
| SAMSUNGSTOCK/USDT:USDT | below_1h_threshold | +0.59% | +0.61% |
| MEME/USDT:USDT | below_1h_threshold | +0.57% | +0.60% |
| SNXX/USDT:USDT | below_1h_threshold | +0.56% | +0.58% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
