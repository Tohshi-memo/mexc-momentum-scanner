# Decision Report

- generated_at: 2026-12-03T03:11:30.403896+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20282**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.02% / filled 20/20。**
- 全期間 MARKET基準: n=20282, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.02%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.02% | **+1.02%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.02% | **+1.02%** |
| LIMIT_6PCT | 7/20 | 35.0% | +2.76% | **+0.97%** |
| LIMIT_7PCT | 4/20 | 20.0% | +4.10% | **+0.82%** |
| LIMIT_2PCT | 17/20 | 85.0% | +0.96% | **+0.81%** |
| LIMIT_5PCT | 7/20 | 35.0% | +1.96% | **+0.69%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/3 | 66.7% | +2.59% | **+1.73%** |
| LIMIT_4PCT_LONG | 14/20 | 70.0% | +0.83% | **+0.58%** |
| LIMIT_3PCT_LONG | 14/20 | 70.0% | +0.62% | **+0.44%** |
| LIMIT_FIB1272_LONG | 8/20 | 40.0% | +0.97% | **+0.39%** |
| LIMIT_ATR_LONG | 14/20 | 70.0% | +0.55% | **+0.38%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,185.90** / 初期 $100.00 (+2085.90%)
- 確定: 7985件 (Win 2294 / Loss 2577 / Flat 3114) / skip 8858件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `LIMIT_BB3S` EXPIRED account +0.00% 残高後 $2,185.90

## 4. Robust Adaptive DryRun ($100)

- 残高: **$479.53** / 初期 $100.00 (+379.53%)
- 確定: 5413件 (Win 1446 / Loss 1164 / Flat 2803) / skip 8280件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0490 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_6PCT` TP_HIT account +0.69% 残高後 $479.53

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8444件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000250 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T03:11:19.283431+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.20% price=59407.8
- Funnel: target 1103 → liquid 138 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 70.3 >= 65=1, 4h RSI 73.0 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +58.66% | $20,575,897.27 |
| MARSCOIN/USDT:USDT | +28.51% | $2,371,376.15 |
| FIGHT/USDT:USDT | +21.35% | $19,652,413.78 |
| SI/USDT:USDT | +18.08% | $1,560,970.73 |
| 1000RATS/USDT:USDT | +16.98% | $1,055,819.52 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| KORU/USDT:USDT | below_1h_threshold | +1.30% | +1.11% |
| USELESS/USDT:USDT | below_1h_threshold | +1.21% | +1.01% |
| PONS/USDT:USDT | below_1h_threshold | +1.07% | +0.88% |
| SI/USDT:USDT | below_1h_threshold | +0.95% | +0.76% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +0.65% | +0.46% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
