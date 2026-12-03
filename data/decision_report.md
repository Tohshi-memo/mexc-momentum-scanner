# Decision Report

- generated_at: 2026-12-03T03:21:17.310138+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20284**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.42% / filled 20/20。**
- 全期間 MARKET基準: n=20284, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.42%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.42% | **+0.42%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 7/20 | 35.0% | +2.76% | **+0.97%** |
| LIMIT_7PCT | 4/20 | 20.0% | +4.10% | **+0.82%** |
| LIMIT_5PCT | 8/20 | 40.0% | +1.83% | **+0.73%** |
| LIMIT_ATR | 14/20 | 70.0% | +0.68% | **+0.47%** |
| MARKET | 20/20 | 100.0% | +0.42% | **+0.42%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/3 | 66.7% | +2.59% | **+1.73%** |
| LIMIT_4PCT_LONG | 13/20 | 65.0% | +1.20% | **+0.78%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +0.81% | **+0.73%** |
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +0.98% | **+0.64%** |
| LIMIT_ATR_LONG | 13/20 | 65.0% | +0.79% | **+0.52%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,185.90** / 初期 $100.00 (+2085.90%)
- 確定: 7987件 (Win 2294 / Loss 2577 / Flat 3116) / skip 8858件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: RIVER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $2,185.90

## 4. Robust Adaptive DryRun ($100)

- 残高: **$479.53** / 初期 $100.00 (+379.53%)
- 確定: 5415件 (Win 1446 / Loss 1164 / Flat 2805) / skip 8280件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0561 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: RIVER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $479.53

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8446件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000214 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T03:21:07.751984+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.11% price=59358.2
- Funnel: target 1103 → liquid 138 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 74.3 >= 65=1, 4h RSI 70.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +67.16% | $21,157,651.83 |
| MARSCOIN/USDT:USDT | +30.32% | $2,384,651.17 |
| FIGHT/USDT:USDT | +22.21% | $19,908,801.01 |
| SI/USDT:USDT | +19.88% | $1,569,841.95 |
| 1000RATS/USDT:USDT | +19.51% | $1,085,574.29 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| 1000RATS/USDT:USDT | below_1h_threshold | +2.61% | +2.50% |
| SI/USDT:USDT | below_1h_threshold | +2.43% | +2.32% |
| USELESS/USDT:USDT | below_1h_threshold | +1.74% | +1.63% |
| KORU/USDT:USDT | below_1h_threshold | +1.30% | +1.19% |
| PONS/USDT:USDT | below_1h_threshold | +1.24% | +1.12% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
