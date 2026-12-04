# Decision Report

- generated_at: 2026-12-04T22:26:19.004748+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20460**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.40% / filled 20/20。**
- 全期間 MARKET基準: n=20460, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.40%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.40% | **+1.40%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.40% | **+1.40%** |
| LIMIT_3PCT | 16/20 | 80.0% | +1.46% | **+1.16%** |
| LIMIT_1PCT | 18/20 | 90.0% | +0.90% | **+0.81%** |
| LIMIT_2PCT | 16/20 | 80.0% | +0.90% | **+0.72%** |
| LIMIT_8PCT | 2/20 | 10.0% | +5.85% | **+0.59%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT_LONG | 9/20 | 45.0% | +2.67% | **+1.20%** |
| LIMIT_2PCT_LONG | 16/20 | 80.0% | +0.66% | **+0.53%** |
| LIMIT_9PCT_LONG | 3/20 | 15.0% | +3.40% | **+0.51%** |
| LIMIT_7PCT_LONG | 9/20 | 45.0% | +0.62% | **+0.28%** |
| LIMIT_FIB1272_LONG | 12/20 | 60.0% | +0.39% | **+0.24%** |

## 2. $100 Live Portfolio

- 残高: **$122.49** / 初期 $100.00 (+22.49%)
- 確定トレード: 298件 (TP 110 / SL 178 / EXP 10)
- 最新: RIVER/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.49
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,539.72** / 初期 $100.00 (+2439.72%)
- 確定: 8163件 (Win 2337 / Loss 2607 / Flat 3219) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: MEME/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.00% 残高後 $2,539.72

## 4. Robust Adaptive DryRun ($100)

- 残高: **$501.05** / 初期 $100.00 (+401.05%)
- 確定: 5578件 (Win 1480 / Loss 1172 / Flat 2926) / skip 8293件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0321 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: MEME/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.00% 残高後 $501.05

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8621件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000195 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T22:26:08.028646+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.09% price=48010.3
- Funnel: target 1110 → liquid 146 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BTW/USDT:USDT | +10.31% | $17,829,010.33 |
| BULLA/USDT:USDT | +7.01% | $7,108,173.18 |
| FRHCSTOCK/USDT:USDT | +6.33% | $1,233,063.22 |
| ANTHROPIC/USDT:USDT | +6.32% | $92,415,990.42 |
| LNGSTOCK/USDT:USDT | +4.03% | $1,128,066.75 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SOXS/USDT:USDT | below_1h_threshold | +0.75% | +0.84% |
| FRHCSTOCK/USDT:USDT | below_1h_threshold | +0.35% | +0.43% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +0.34% | +0.42% |
| TESLA/USDT:USDT | below_1h_threshold | +0.30% | +0.39% |
| LNGSTOCK/USDT:USDT | below_1h_threshold | +0.23% | +0.31% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
