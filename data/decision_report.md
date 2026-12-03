# Decision Report

- generated_at: 2026-12-03T01:21:38.211839+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20276**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.88% / filled 20/20。**
- 全期間 MARKET基準: n=20276, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.88%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.88% | **+0.88%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT | 4/20 | 20.0% | +5.40% | **+1.08%** |
| MARKET | 20/20 | 100.0% | +0.88% | **+0.88%** |
| LIMIT_2PCT | 16/20 | 80.0% | +0.73% | **+0.58%** |
| LIMIT_ATR | 11/20 | 55.0% | +0.56% | **+0.31%** |
| LIMIT_1PCT | 16/20 | 80.0% | +0.29% | **+0.23%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 19/20 | 95.0% | +0.91% | **+0.87%** |
| LIMIT_9PCT_LONG | 3/20 | 15.0% | +3.40% | **+0.51%** |
| LIMIT_8PCT_LONG | 7/20 | 35.0% | +1.14% | **+0.40%** |
| LIMIT_FIB1272_LONG | 9/20 | 45.0% | +0.68% | **+0.30%** |
| LIMIT_7PCT_LONG | 7/20 | 35.0% | +0.22% | **+0.08%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,183.30** / 初期 $100.00 (+2083.30%)
- 確定: 7979件 (Win 2293 / Loss 2577 / Flat 3109) / skip 8858件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `LIMIT_FIB1272_LONG` EXPIRED account -0.20% 残高後 $2,183.30

## 4. Robust Adaptive DryRun ($100)

- 残高: **$474.81** / 初期 $100.00 (+374.81%)
- 確定: 5408件 (Win 1443 / Loss 1164 / Flat 2801) / skip 8279件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0400 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $474.81

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8434件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000235 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T01:21:25.913419+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.06% price=59270.0
- Funnel: target 1103 → liquid 137 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 67.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +37.78% | $12,359,865.25 |
| MARSCOIN/USDT:USDT | +29.68% | $2,288,217.21 |
| SI/USDT:USDT | +19.74% | $1,524,712.15 |
| FIGHT/USDT:USDT | +11.36% | $20,836,934.35 |
| BTW/USDT:USDT | +7.94% | $9,430,072.68 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| KORU/USDT:USDT | below_1h_threshold | +3.67% | +3.61% |
| CSOPSKHYNIX2L/USDT:USDT | below_1h_threshold | +3.56% | +3.50% |
| MVLL/USDT:USDT | below_1h_threshold | +2.75% | +2.69% |
| SNXX/USDT:USDT | below_1h_threshold | +2.09% | +2.03% |
| SKHYSTOCK/USDT:USDT | below_1h_threshold | +1.66% | +1.60% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
