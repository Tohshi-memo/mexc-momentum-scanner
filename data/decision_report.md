# Decision Report

- generated_at: 2026-12-01T11:31:35.107375+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20134**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +3.38% / filled 20/20。**
- 全期間 MARKET基準: n=20134, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+3.38%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.38% | **+3.38%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.38% | **+3.38%** |
| LIMIT_1PCT | 15/20 | 75.0% | +2.47% | **+1.85%** |
| LIMIT_ATR | 8/20 | 40.0% | +3.02% | **+1.21%** |
| LIMIT_2PCT | 12/20 | 60.0% | +1.67% | **+1.00%** |
| LIMIT_3PCT | 9/20 | 45.0% | +1.36% | **+0.61%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT_LONG | 11/20 | 55.0% | +0.53% | **+0.29%** |
| LIMIT_8PCT_LONG | 9/20 | 45.0% | +0.49% | **+0.22%** |
| LIMIT_9PCT_LONG | 2/20 | 10.0% | +2.00% | **+0.20%** |
| LIMIT_FIB1618_LONG | 7/20 | 35.0% | -1.19% | **-0.42%** |
| LIMIT_6PCT_LONG | 12/20 | 60.0% | -0.96% | **-0.58%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,192.63** / 初期 $100.00 (+2092.63%)
- 確定: 7873件 (Win 2272 / Loss 2552 / Flat 3049) / skip 8822件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: CBRSSTOCK/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,192.63

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5343件 (Win 1424 / Loss 1160 / Flat 2759) / skip 8202件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EUL/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8294件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `見送り` (no_strategy_passed_causal_filters) / causal_score n/a / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-01T11:31:17.794802+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.04% price=61295.0
- Funnel: target 1099 → liquid 142 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 89.2 >= 65=1, 4h RSI 70.5 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +73.95% | $21,850,264.12 |
| BTW/USDT:USDT | +26.12% | $12,440,010.29 |
| CBRSSTOCK/USDT:USDT | +24.59% | $1,796,308.24 |
| JCT/USDT:USDT | +20.60% | $1,147,910.24 |
| TRUMPOFFICIAL/USDT:USDT | +15.26% | $7,086,680.86 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| NVDL/USDT:USDT | below_1h_threshold | +4.37% | +4.33% |
| SOXL/USDT:USDT | below_1h_threshold | +3.79% | +3.75% |
| MVLL/USDT:USDT | below_1h_threshold | +3.57% | +3.54% |
| MUU/USDT:USDT | below_1h_threshold | +3.27% | +3.23% |
| IRENSTOCK/USDT:USDT | below_1h_threshold | +2.63% | +2.59% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
