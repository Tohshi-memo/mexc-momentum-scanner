# Decision Report

- generated_at: 2026-12-01T12:06:28.348842+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20137**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +2.18% / filled 20/20。**
- 全期間 MARKET基準: n=20137, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+2.18%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.18% | **+2.18%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.18% | **+2.18%** |
| LIMIT_1PCT | 15/20 | 75.0% | +0.94% | **+0.71%** |
| LIMIT_ATR | 8/20 | 40.0% | +1.52% | **+0.61%** |
| LIMIT_BB3S | 3/17 | 17.6% | +2.46% | **+0.43%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | +0.84% | **+0.21%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 3/3 | 100.0% | +2.92% | **+2.92%** |
| LIMIT_7PCT_LONG | 9/20 | 45.0% | +1.21% | **+0.55%** |
| LIMIT_8PCT_LONG | 7/20 | 35.0% | +1.20% | **+0.42%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +0.01% | **+0.01%** |
| MARKET_LONG | 20/20 | 100.0% | -0.11% | **-0.11%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,192.47** / 初期 $100.00 (+2092.47%)
- 確定: 7876件 (Win 2273 / Loss 2554 / Flat 3049) / skip 8822件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: VANA/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,192.47

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5343件 (Win 1424 / Loss 1160 / Flat 2759) / skip 8205件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EUL/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8297件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `見送り` (no_strategy_passed_causal_filters) / causal_score n/a / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-01T12:06:16.151128+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.06% price=61237.2
- Funnel: target 1099 → liquid 141 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 77.6 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +79.74% | $22,312,136.47 |
| CBRSSTOCK/USDT:USDT | +25.64% | $2,186,111.80 |
| BTW/USDT:USDT | +23.92% | $12,423,348.00 |
| VANA/USDT:USDT | +19.29% | $1,080,513.04 |
| JCT/USDT:USDT | +18.92% | $1,189,104.00 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MVLL/USDT:USDT | below_1h_threshold | +2.16% | +2.10% |
| NVDL/USDT:USDT | below_1h_threshold | +1.66% | +1.60% |
| SOXL/USDT:USDT | below_1h_threshold | +1.62% | +1.56% |
| IRENSTOCK/USDT:USDT | below_1h_threshold | +1.22% | +1.15% |
| CBRSSTOCK/USDT:USDT | below_1h_threshold | +1.17% | +1.10% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
