# Decision Report

- generated_at: 2026-12-07T12:36:34.465148+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20632**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.74% / filled 20/20。**
- 全期間 MARKET基準: n=20632, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.74%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.74% | **+1.74%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.74% | **+1.74%** |
| LIMIT_1PCT | 16/20 | 80.0% | +1.63% | **+1.30%** |
| LIMIT_3PCT | 12/20 | 60.0% | +2.02% | **+1.21%** |
| LIMIT_2PCT | 14/20 | 70.0% | +1.31% | **+0.91%** |
| LIMIT_4PCT | 10/20 | 50.0% | +0.80% | **+0.40%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 3/5 | 60.0% | +1.88% | **+1.13%** |
| LIMIT_ATR_LONG | 14/20 | 70.0% | +0.80% | **+0.56%** |
| LIMIT_FIB1618_LONG | 5/20 | 25.0% | +0.95% | **+0.24%** |
| LIMIT_7PCT_LONG | 10/20 | 50.0% | +0.46% | **+0.23%** |
| LIMIT_9PCT_LONG | 2/20 | 10.0% | +1.10% | **+0.11%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,444.37** / 初期 $100.00 (+2344.37%)
- 確定: 8177件 (Win 2338 / Loss 2615 / Flat 3224) / skip 9016件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_8PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: PIEVERSE/USDT:USDT `LIMIT_8PCT_LONG` EXPIRED account +0.00% 残高後 $2,444.37

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5691件 (Win 1510 / Loss 1194 / Flat 2987) / skip 8352件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0038 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: POWER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8792件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000164 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-07T12:36:16.874597+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -0.94% price=47121.2
- Funnel: target 1107 → liquid 127 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 82.9 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| AZTEC/USDT:USDT | +44.16% | $1,793,915.43 |
| ZETA/USDT:USDT | +43.37% | $1,846,522.89 |
| PIEVERSE/USDT:USDT | +41.59% | $5,552,705.92 |
| SKYAI/USDT:USDT | +30.02% | $1,209,777.56 |
| POWER/USDT:USDT | +22.42% | $15,395,850.65 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| PIEVERSE/USDT:USDT | below_1h_threshold | +2.01% | +2.96% |
| SAPIEN/USDT:USDT | below_1h_threshold | +1.24% | +2.18% |
| PEPE/USDT:USDT | below_1h_threshold | +0.81% | +1.75% |
| CRV/USDT:USDT | below_1h_threshold | +0.77% | +1.71% |
| GOOGLSTOCK/USDT:USDT | below_1h_threshold | +0.65% | +1.59% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
