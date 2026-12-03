# Decision Report

- generated_at: 2026-12-03T12:36:27.969932+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20324**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.72% / filled 20/20。**
- 全期間 MARKET基準: n=20324, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.72%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.72% | **+1.72%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.72% | **+1.72%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.03% | **+0.88%** |
| LIMIT_2PCT | 15/20 | 75.0% | +0.92% | **+0.69%** |
| LIMIT_3PCT | 12/20 | 60.0% | +1.14% | **+0.68%** |
| LIMIT_5PCT | 5/20 | 25.0% | +2.53% | **+0.63%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 3/4 | 75.0% | +3.75% | **+2.81%** |
| LIMIT_10PCT_LONG | 3/20 | 15.0% | +0.15% | **+0.02%** |
| LIMIT_5PCT_LONG | 10/20 | 50.0% | -0.03% | **-0.01%** |
| LIMIT_3PCT_LONG | 14/20 | 70.0% | -0.33% | **-0.23%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | -0.37% | **-0.28%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,283.38** / 初期 $100.00 (+2183.38%)
- 確定: 8027件 (Win 2302 / Loss 2582 / Flat 3143) / skip 8858件
- 成長率目線: 平均log +0.000390 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AGT/USDT:USDT `LIMIT_ATR_LONG` EXPIRED account +0.00% 残高後 $2,283.38

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.80** / 初期 $100.00 (+385.80%)
- 確定: 5455件 (Win 1453 / Loss 1166 / Flat 2836) / skip 8280件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0306 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: AGT/USDT:USDT `LIMIT_5PCT` SL_HIT account +0.07% 残高後 $485.80

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8486件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000178 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T12:36:15.815078+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -1.18% price=51869.9
- Funnel: target 1105 → liquid 150 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 66.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +36.71% | $40,234,725.37 |
| ALGO/USDT:USDT | +27.74% | $6,508,477.44 |
| STRK/USDT:USDT | +26.38% | $4,982,859.13 |
| SI/USDT:USDT | +18.95% | $1,552,251.33 |
| STONK/USDT:USDT | +13.82% | $1,268,366.98 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| AGT/USDT:USDT | below_1h_threshold | +2.48% | +3.66% |
| SOXS/USDT:USDT | below_1h_threshold | +2.16% | +3.34% |
| RIVER/USDT:USDT | below_1h_threshold | +1.39% | +2.57% |
| ALGO/USDT:USDT | below_1h_threshold | +1.25% | +2.43% |
| SQQQ/USDT:USDT | below_1h_threshold | +1.15% | +2.33% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
