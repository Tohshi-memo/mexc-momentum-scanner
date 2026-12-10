# Decision Report

- generated_at: 2026-12-10T05:56:23.941747+00:00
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

- 更新: 2026-12-10T05:56:11.990695+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.37% price=48613.7
- Funnel: target 1111 → liquid 149 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 80.6 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BTW/USDT:USDT | +20.57% | $8,551,996.26 |
| EDEN/USDT:USDT | +20.03% | $17,097,221.42 |
| SKYAI/USDT:USDT | +11.15% | $1,343,441.55 |
| NMR/USDT:USDT | +5.63% | $1,201,825.46 |
| PORTAL/USDT:USDT | +5.32% | $2,394,080.38 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| PORTAL/USDT:USDT | below_1h_threshold | +3.68% | +4.05% |
| BTW/USDT:USDT | below_1h_threshold | +3.05% | +3.42% |
| NMR/USDT:USDT | below_1h_threshold | +2.25% | +2.62% |
| APE/USDT:USDT | below_1h_threshold | +1.97% | +2.34% |
| NIL/USDT:USDT | below_1h_threshold | +1.67% | +2.04% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
