# Decision Report

- generated_at: 2026-12-04T01:01:28.817763+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20393**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20393, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.77%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.77% | **-0.77%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 19/20 | 95.0% | +1.53% | **+1.45%** |
| LIMIT_5PCT | 8/20 | 40.0% | +3.05% | **+1.22%** |
| LIMIT_ATR | 9/20 | 45.0% | +1.30% | **+0.59%** |
| LIMIT_8PCT | 3/20 | 15.0% | +2.75% | **+0.41%** |
| LIMIT_3PCT | 15/20 | 75.0% | +0.51% | **+0.39%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/3 | 66.7% | +1.99% | **+1.33%** |
| LIMIT_5PCT_LONG | 9/20 | 45.0% | +2.20% | **+0.99%** |
| LIMIT_3PCT_LONG | 11/20 | 55.0% | +1.54% | **+0.85%** |
| LIMIT_4PCT_LONG | 10/20 | 50.0% | +1.19% | **+0.59%** |
| LIMIT_6PCT_LONG | 7/20 | 35.0% | +1.59% | **+0.56%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,485.92** / 初期 $100.00 (+2385.92%)
- 確定: 8096件 (Win 2322 / Loss 2599 / Flat 3175) / skip 8858件
- 成長率目線: 平均log +0.000397 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: GPROSTOCK/USDT:USDT `LIMIT_7PCT` EXPIRED account +0.00% 残高後 $2,485.92

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.42** / 初期 $100.00 (+384.42%)
- 確定: 5511件 (Win 1464 / Loss 1171 / Flat 2876) / skip 8293件
- 成長率目線: 平均log +0.000286 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0645 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: GPROSTOCK/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $484.42

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8552件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000252 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T01:01:13.984655+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.07% price=52888.6
- Funnel: target 1108 → liquid 159 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 72.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +102.31% | $246,496,885.69 |
| SNXX/USDT:USDT | +16.52% | $60,539,998.39 |
| GPROSTOCK/USDT:USDT | +13.47% | $3,148,924.08 |
| BLESS/USDT:USDT | +11.24% | $6,939,695.70 |
| AGT/USDT:USDT | +9.02% | $3,156,492.60 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| CSOPSKHYNIX2L/USDT:USDT | below_1h_threshold | +3.61% | +3.54% |
| ZHIPUSTOCK/USDT:USDT | below_1h_threshold | +2.31% | +2.24% |
| SKHYNIXSTOCK/USDT:USDT | below_1h_threshold | +2.00% | +1.93% |
| MUU/USDT:USDT | below_1h_threshold | +1.98% | +1.91% |
| SKHYSTOCK/USDT:USDT | below_1h_threshold | +1.62% | +1.55% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
