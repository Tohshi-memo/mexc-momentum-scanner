# Decision Report

- generated_at: 2026-12-10T06:21:20.992194+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20833**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.77% / filled 20/20。**
- 全期間 MARKET基準: n=20833, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.77%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.77% | **+0.77%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 15/20 | 75.0% | +1.96% | **+1.47%** |
| LIMIT_ATR | 10/20 | 50.0% | +2.36% | **+1.18%** |
| LIMIT_1PCT | 18/20 | 90.0% | +1.02% | **+0.92%** |
| MARKET | 20/20 | 100.0% | +0.77% | **+0.77%** |
| LIMIT_3PCT | 11/20 | 55.0% | +0.34% | **+0.19%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT_LONG | 10/20 | 50.0% | +4.42% | **+2.21%** |
| LIMIT_FIB1272_LONG | 12/20 | 60.0% | +1.95% | **+1.17%** |
| LIMIT_4PCT_LONG | 14/20 | 70.0% | +1.21% | **+0.84%** |
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +1.21% | **+0.72%** |
| LIMIT_7PCT_LONG | 6/20 | 30.0% | +1.84% | **+0.55%** |

## 2. $100 Live Portfolio

- 残高: **$122.86** / 初期 $100.00 (+22.86%)
- 確定トレード: 307件 (TP 114 / SL 183 / EXP 10)
- 最新: MSTU/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.86
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,441.37** / 初期 $100.00 (+2341.37%)
- 確定: 8294件 (Win 2361 / Loss 2659 / Flat 3274) / skip 9100件
- 成長率目線: 平均log +0.000385 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_4PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EDEN/USDT:USDT `LIMIT_4PCT_LONG` SL_HIT account -0.50% 残高後 $2,441.37

## 4. Robust Adaptive DryRun ($100)

- 残高: **$538.08** / 初期 $100.00 (+438.08%)
- 確定: 5719件 (Win 1517 / Loss 1204 / Flat 2998) / skip 8525件
- 成長率目線: 平均log +0.000294 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EDEN/USDT:USDT `LIMIT_FIB1272` EXPIRED account +0.00% 残高後 $538.08

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8993件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000073 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-10T06:21:08.961182+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.23% price=48753.9
- Funnel: target 1111 → liquid 148 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BTW/USDT:USDT | +21.98% | $8,560,807.76 |
| EDEN/USDT:USDT | +15.71% | $16,647,341.61 |
| SKYAI/USDT:USDT | +7.10% | $1,331,647.70 |
| NMR/USDT:USDT | +5.48% | $1,184,871.67 |
| FARTCOIN/USDT:USDT | +5.40% | $4,765,356.54 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BTW/USDT:USDT | below_1h_threshold | +1.62% | +1.39% |
| SOXS/USDT:USDT | below_1h_threshold | +1.56% | +1.33% |
| XPL/USDT:USDT | below_1h_threshold | +1.18% | +0.95% |
| FARTCOIN/USDT:USDT | below_1h_threshold | +1.07% | +0.84% |
| APE/USDT:USDT | below_1h_threshold | +0.86% | +0.63% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
