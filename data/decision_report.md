# Decision Report

- generated_at: 2026-12-04T09:31:36.550347+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20408**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +2.81% / filled 20/20。**
- 全期間 MARKET基準: n=20408, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+2.81%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.81% | **+2.81%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.81% | **+2.81%** |
| LIMIT_1PCT | 17/20 | 85.0% | +2.48% | **+2.11%** |
| LIMIT_2PCT | 15/20 | 75.0% | +2.28% | **+1.71%** |
| LIMIT_ATR | 7/20 | 35.0% | +1.70% | **+0.59%** |
| LIMIT_4PCT | 7/20 | 35.0% | +0.65% | **+0.23%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +6.62% | **+1.65%** |
| LIMIT_8PCT_LONG | 9/20 | 45.0% | +3.55% | **+1.60%** |
| LIMIT_7PCT_LONG | 10/20 | 50.0% | +2.63% | **+1.32%** |
| LIMIT_BB3S_LONG | 2/4 | 50.0% | +1.99% | **+1.00%** |
| LIMIT_6PCT_LONG | 11/20 | 55.0% | +1.01% | **+0.56%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 297件 (TP 109 / SL 178 / EXP 10)
- 最新: SOXL/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,488.77** / 初期 $100.00 (+2388.77%)
- 確定: 8111件 (Win 2323 / Loss 2600 / Flat 3188) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: BULLA/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.00% 残高後 $2,488.77

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.50** / 初期 $100.00 (+385.50%)
- 確定: 5526件 (Win 1466 / Loss 1171 / Flat 2889) / skip 8293件
- 成長率目線: 平均log +0.000286 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0524 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BULLA/USDT:USDT `LIMIT_5PCT` SL_HIT account +0.07% 残高後 $485.50

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8568件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000219 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T09:31:18.541608+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.41% price=50951.4
- Funnel: target 1108 → liquid 160 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 70.1 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BIGTIME/USDT:USDT | +33.48% | $2,538,706.63 |
| BULLA/USDT:USDT | +32.99% | $1,040,613.31 |
| SOXS/USDT:USDT | +12.77% | $174,606,200.10 |
| AGT/USDT:USDT | +12.19% | $2,961,149.83 |
| BLESS/USDT:USDT | +9.47% | $6,552,048.37 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BTW/USDT:USDT | below_1h_threshold | +4.45% | +4.86% |
| GPROSTOCK/USDT:USDT | below_1h_threshold | +3.79% | +4.20% |
| AGT/USDT:USDT | below_1h_threshold | +2.94% | +3.35% |
| PONS/USDT:USDT | below_1h_threshold | +2.04% | +2.45% |
| ASTER/USDT:USDT | below_1h_threshold | +1.93% | +2.34% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
