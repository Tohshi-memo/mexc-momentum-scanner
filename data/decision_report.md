# Decision Report

- generated_at: 2026-12-04T10:01:18.827316+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20412**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.80% / filled 20/20。**
- 全期間 MARKET基準: n=20412, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.80%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.80% | **+1.80%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.80% | **+1.80%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.18% | **+1.01%** |
| LIMIT_2PCT | 15/20 | 75.0% | +0.81% | **+0.61%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | +0.87% | **+0.22%** |
| LIMIT_4PCT | 10/20 | 50.0% | +0.40% | **+0.20%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +6.62% | **+1.65%** |
| LIMIT_8PCT_LONG | 8/20 | 40.0% | +4.00% | **+1.60%** |
| LIMIT_7PCT_LONG | 9/20 | 45.0% | +3.04% | **+1.37%** |
| LIMIT_6PCT_LONG | 10/20 | 50.0% | +1.32% | **+0.66%** |
| LIMIT_BB3S_LONG | 2/7 | 28.6% | +1.99% | **+0.57%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 297件 (TP 109 / SL 178 / EXP 10)
- 最新: SOXL/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,482.22** / 初期 $100.00 (+2382.22%)
- 確定: 8115件 (Win 2325 / Loss 2601 / Flat 3189) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_5PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: BULLA/USDT:USDT `LIMIT_5PCT` SL_HIT account -0.50% 残高後 $2,482.22

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.82** / 初期 $100.00 (+384.82%)
- 確定: 5530件 (Win 1469 / Loss 1172 / Flat 2889) / skip 8293件
- 成長率目線: 平均log +0.000285 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0654 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BULLA/USDT:USDT `LIMIT_5PCT` SL_HIT account -0.35% 残高後 $484.82

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8573件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000180 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T10:01:07.468459+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.01% price=50482.1
- Funnel: target 1108 → liquid 155 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BULLA/USDT:USDT | +73.00% | $1,588,642.67 |
| BIGTIME/USDT:USDT | +27.42% | $2,747,541.22 |
| SOXS/USDT:USDT | +13.78% | $166,505,510.61 |
| GPROSTOCK/USDT:USDT | +9.29% | $3,175,312.71 |
| AGT/USDT:USDT | +8.05% | $2,778,637.49 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BULLA/USDT:USDT | below_1h_threshold | +4.98% | +4.97% |
| ARIA/USDT:USDT | below_1h_threshold | +0.67% | +0.65% |
| SOXS/USDT:USDT | below_1h_threshold | +0.54% | +0.52% |
| GOOGLSTOCK/USDT:USDT | below_1h_threshold | +0.46% | +0.44% |
| STABLE/USDT:USDT | below_1h_threshold | +0.35% | +0.34% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
