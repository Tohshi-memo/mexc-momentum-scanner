# Decision Report

- generated_at: 2026-12-04T23:34:56.891593+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20462**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.99% / filled 20/20。**
- 全期間 MARKET基準: n=20462, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.99%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.99% | **+1.99%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.99% | **+1.99%** |
| LIMIT_3PCT | 14/20 | 70.0% | +1.16% | **+0.81%** |
| LIMIT_8PCT | 2/20 | 10.0% | +5.85% | **+0.59%** |
| LIMIT_1PCT | 16/20 | 80.0% | +0.70% | **+0.56%** |
| LIMIT_2PCT | 14/20 | 70.0% | +0.60% | **+0.42%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT_LONG | 10/20 | 50.0% | +1.21% | **+0.61%** |
| LIMIT_10PCT_LONG | 2/20 | 10.0% | +2.38% | **+0.24%** |
| LIMIT_9PCT_LONG | 3/20 | 15.0% | +1.20% | **+0.18%** |
| LIMIT_1PCT_LONG | 19/20 | 95.0% | +0.13% | **+0.12%** |
| LIMIT_2PCT_LONG | 16/20 | 80.0% | +0.04% | **+0.03%** |

## 2. $100 Live Portfolio

- 残高: **$122.49** / 初期 $100.00 (+22.49%)
- 確定トレード: 298件 (TP 110 / SL 178 / EXP 10)
- 最新: RIVER/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.49
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,544.39** / 初期 $100.00 (+2444.39%)
- 確定: 8165件 (Win 2338 / Loss 2607 / Flat 3220) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: VVV/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.18% 残高後 $2,544.39

## 4. Robust Adaptive DryRun ($100)

- 残高: **$501.63** / 初期 $100.00 (+401.63%)
- 確定: 5580件 (Win 1481 / Loss 1172 / Flat 2927) / skip 8293件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0665 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: VVV/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.11% 残高後 $501.63

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8624件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000326 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T23:34:39.921485+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -2.02% price=45059.9
- Funnel: target 1110 → liquid 159 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BTW/USDT:USDT | +14.16% | $19,146,847.44 |
| BULLA/USDT:USDT | +9.85% | $7,342,604.93 |
| ANTHROPIC/USDT:USDT | +6.33% | $93,827,406.51 |
| FRHCSTOCK/USDT:USDT | +6.06% | $1,237,657.33 |
| LNGSTOCK/USDT:USDT | +4.14% | $1,302,620.14 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| VVV/USDT:USDT | below_1h_threshold | +3.12% | +5.14% |
| LNGSTOCK/USDT:USDT | below_1h_threshold | +2.91% | +4.93% |
| SOXS/USDT:USDT | below_1h_threshold | +2.43% | +4.45% |
| SQQQ/USDT:USDT | below_1h_threshold | +1.09% | +3.12% |
| UVXY/USDT:USDT | below_1h_threshold | +0.76% | +2.78% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
