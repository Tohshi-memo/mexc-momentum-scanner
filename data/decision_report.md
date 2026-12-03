# Decision Report

- generated_at: 2026-12-03T11:56:39.250112+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20321**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +2.38% / filled 20/20。**
- 全期間 MARKET基準: n=20321, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+2.38%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.38% | **+2.38%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.38% | **+2.38%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.69% | **+1.43%** |
| LIMIT_2PCT | 15/20 | 75.0% | +1.52% | **+1.14%** |
| LIMIT_3PCT | 12/20 | 60.0% | +1.73% | **+1.04%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | +2.03% | **+0.51%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 3/5 | 60.0% | +3.75% | **+2.25%** |
| LIMIT_10PCT_LONG | 4/20 | 20.0% | +0.67% | **+0.13%** |
| LIMIT_2PCT_LONG | 17/20 | 85.0% | -0.09% | **-0.08%** |
| LIMIT_4PCT_LONG | 14/20 | 70.0% | -0.14% | **-0.10%** |
| LIMIT_5PCT_LONG | 11/20 | 55.0% | -0.39% | **-0.21%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,283.38** / 初期 $100.00 (+2183.38%)
- 確定: 8024件 (Win 2302 / Loss 2582 / Flat 3140) / skip 8858件
- 成長率目線: 平均log +0.000390 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ALGO/USDT:USDT `LIMIT_7PCT` EXPIRED account +0.00% 残高後 $2,283.38

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.46** / 初期 $100.00 (+385.46%)
- 確定: 5452件 (Win 1452 / Loss 1166 / Flat 2834) / skip 8280件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0717 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ALGO/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $485.46

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8483件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000250 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T11:56:23.514948+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -0.54% price=52612.3
- Funnel: target 1105 → liquid 149 → pre 50 → checked 50 → surge 3 → strict 1
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 69.5 >= 65=1, 4h RSI 87.5 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +35.38% | $39,283,981.96 |
| STRK/USDT:USDT | +26.57% | $4,698,561.38 |
| ALGO/USDT:USDT | +25.81% | $5,475,419.39 |
| STONK/USDT:USDT | +18.02% | $1,281,172.36 |
| BTW/USDT:USDT | +10.24% | $10,161,128.92 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MUU/USDT:USDT | below_1h_threshold | +3.87% | +4.41% |
| SNXX/USDT:USDT | below_1h_threshold | +3.81% | +4.34% |
| XPL/USDT:USDT | below_1h_threshold | +2.38% | +2.91% |
| MVLL/USDT:USDT | below_1h_threshold | +2.17% | +2.71% |
| MUSTOCK/USDT:USDT | below_1h_threshold | +1.90% | +2.44% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
