# Decision Report

- generated_at: 2026-12-01T11:16:47.384935+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20132**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +3.33% / filled 20/20。**
- 全期間 MARKET基準: n=20132, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+3.33%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.33% | **+3.33%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.33% | **+3.33%** |
| LIMIT_1PCT | 16/20 | 80.0% | +2.75% | **+2.20%** |
| LIMIT_2PCT | 13/20 | 65.0% | +2.08% | **+1.35%** |
| LIMIT_ATR | 8/20 | 40.0% | +3.06% | **+1.22%** |
| LIMIT_3PCT | 11/20 | 55.0% | +1.75% | **+0.96%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT_LONG | 11/20 | 55.0% | +0.53% | **+0.29%** |
| LIMIT_6PCT_LONG | 12/20 | 60.0% | -0.12% | **-0.07%** |
| LIMIT_8PCT_LONG | 9/20 | 45.0% | -0.40% | **-0.18%** |
| LIMIT_FIB1618_LONG | 7/20 | 35.0% | -1.19% | **-0.42%** |
| LIMIT_1PCT_LONG | 19/20 | 95.0% | -0.78% | **-0.74%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,181.83** / 初期 $100.00 (+2081.83%)
- 確定: 7871件 (Win 2271 / Loss 2551 / Flat 3049) / skip 8822件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_BB3S` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: RIVER/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,181.83

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5343件 (Win 1424 / Loss 1160 / Flat 2759) / skip 8200件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EUL/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8292件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `見送り` (no_strategy_passed_causal_filters) / causal_score n/a / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-01T11:16:34.676756+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.00% price=61269.8
- Funnel: target 1099 → liquid 141 → pre 50 → checked 49 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=1
- Strict後reject: 4h RSI 75.2 >= 65=1, 4h RSI 87.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +85.64% | $21,386,765.76 |
| BTW/USDT:USDT | +25.01% | $12,254,627.45 |
| JCT/USDT:USDT | +20.53% | $1,128,357.54 |
| CBRSSTOCK/USDT:USDT | +20.12% | $1,620,943.63 |
| BERA/USDT:USDT | +16.13% | $1,075,625.05 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| NVDL/USDT:USDT | below_1h_threshold | +4.37% | +4.37% |
| SOXL/USDT:USDT | below_1h_threshold | +3.79% | +3.79% |
| MVLL/USDT:USDT | below_1h_threshold | +3.57% | +3.58% |
| MUU/USDT:USDT | below_1h_threshold | +3.27% | +3.27% |
| IRENSTOCK/USDT:USDT | below_1h_threshold | +2.63% | +2.63% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
