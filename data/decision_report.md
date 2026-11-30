# Decision Report

- generated_at: 2026-11-30T05:01:21.016580+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19992**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19992, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.40%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.40% | **-0.40%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT | 6/20 | 30.0% | +5.28% | **+1.59%** |
| LIMIT_7PCT | 9/20 | 45.0% | +1.87% | **+0.84%** |
| LIMIT_BB3S | 4/16 | 25.0% | +2.51% | **+0.63%** |
| LIMIT_6PCT | 9/20 | 45.0% | +1.26% | **+0.57%** |
| LIMIT_9PCT | 3/20 | 15.0% | +2.86% | **+0.43%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 19/20 | 95.0% | +1.85% | **+1.76%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +1.90% | **+1.42%** |
| LIMIT_7PCT_LONG | 7/20 | 35.0% | +3.27% | **+1.15%** |
| LIMIT_10PCT_LONG | 3/20 | 15.0% | +4.00% | **+0.60%** |
| LIMIT_6PCT_LONG | 7/20 | 35.0% | +1.68% | **+0.59%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,178.91** / 初期 $100.00 (+2078.91%)
- 確定: 7818件 (Win 2256 / Loss 2526 / Flat 3036) / skip 8735件
- 成長率目線: 平均log +0.000394 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: NIUBI/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.50% 残高後 $2,178.91

## 4. Robust Adaptive DryRun ($100)

- 残高: **$465.05** / 初期 $100.00 (+365.05%)
- 確定: 5340件 (Win 1424 / Loss 1159 / Flat 2757) / skip 8063件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.1511 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: NIUBI/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $465.05

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8150件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000553 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T05:01:06.888099+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.09% price=60359.9
- Funnel: target 1096 → liquid 125 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| FIGHT/USDT:USDT | +213.39% | $6,602,701.83 |
| EVAA/USDT:USDT | +141.94% | $176,158,855.86 |
| NIUBI/USDT:USDT | +62.02% | $1,849,278.68 |
| BTW/USDT:USDT | +16.89% | $10,966,199.52 |
| PONS/USDT:USDT | +9.33% | $2,078,375.12 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SKHYNIXSTOCK/USDT:USDT | below_1h_threshold | +0.63% | +0.54% |
| TESLA/USDT:USDT | below_1h_threshold | +0.48% | +0.40% |
| ANTHROPIC/USDT:USDT | below_1h_threshold | +0.42% | +0.33% |
| SKHYSTOCK/USDT:USDT | below_1h_threshold | +0.38% | +0.30% |
| ZEC/USDT:USDT | below_1h_threshold | +0.38% | +0.29% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
