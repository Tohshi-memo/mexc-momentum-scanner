# Decision Report

- generated_at: 2026-12-10T04:51:30.307587+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20829**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.17% / filled 20/20。**
- 全期間 MARKET基準: n=20829, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.17%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.17% | **+1.17%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 15/20 | 75.0% | +2.63% | **+1.98%** |
| LIMIT_ATR | 11/20 | 55.0% | +2.88% | **+1.59%** |
| LIMIT_1PCT | 19/20 | 95.0% | +1.48% | **+1.41%** |
| MARKET | 20/20 | 100.0% | +1.17% | **+1.17%** |
| LIMIT_3PCT | 12/20 | 60.0% | +1.03% | **+0.62%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT_LONG | 11/20 | 55.0% | +2.52% | **+1.38%** |
| LIMIT_4PCT_LONG | 15/20 | 75.0% | +1.10% | **+0.82%** |
| LIMIT_FIB1272_LONG | 12/20 | 60.0% | +1.30% | **+0.78%** |
| LIMIT_5PCT_LONG | 13/20 | 65.0% | +0.99% | **+0.64%** |
| LIMIT_9PCT_LONG | 2/20 | 10.0% | +1.10% | **+0.11%** |

## 2. $100 Live Portfolio

- 残高: **$122.86** / 初期 $100.00 (+22.86%)
- 確定トレード: 307件 (TP 114 / SL 183 / EXP 10)
- 最新: MSTU/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.86
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,453.64** / 初期 $100.00 (+2353.64%)
- 確定: 8293件 (Win 2361 / Loss 2658 / Flat 3274) / skip 9097件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_4PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: KAT/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $2,453.64

## 4. Robust Adaptive DryRun ($100)

- 残高: **$538.08** / 初期 $100.00 (+438.08%)
- 確定: 5719件 (Win 1517 / Loss 1204 / Flat 2998) / skip 8521件
- 成長率目線: 平均log +0.000294 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EDEN/USDT:USDT `LIMIT_FIB1272` EXPIRED account +0.00% 残高後 $538.08

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8992件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000059 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-10T04:51:19.419037+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.15% price=48946.3
- Funnel: target 1111 → liquid 149 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 80.5 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EDEN/USDT:USDT | +18.04% | $16,623,005.80 |
| BTW/USDT:USDT | +17.02% | $8,288,434.14 |
| SKYAI/USDT:USDT | +10.42% | $1,318,073.70 |
| VVV/USDT:USDT | +5.64% | $2,644,212.49 |
| FET/USDT:USDT | +5.45% | $4,983,219.43 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| POWER/USDT:USDT | below_1h_threshold | +2.70% | +2.55% |
| NIL/USDT:USDT | below_1h_threshold | +2.12% | +1.97% |
| ARB/USDT:USDT | below_1h_threshold | +2.02% | +1.88% |
| WIF/USDT:USDT | below_1h_threshold | +1.98% | +1.83% |
| FARTCOIN/USDT:USDT | below_1h_threshold | +1.68% | +1.53% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
