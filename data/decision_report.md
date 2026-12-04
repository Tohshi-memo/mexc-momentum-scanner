# Decision Report

- generated_at: 2026-12-04T03:26:23.748454+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20396**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.39% / filled 20/20。**
- 全期間 MARKET基準: n=20396, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.39%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.39% | **+0.39%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 18/20 | 90.0% | +2.39% | **+2.15%** |
| LIMIT_5PCT | 6/20 | 30.0% | +2.57% | **+0.77%** |
| LIMIT_3PCT | 13/20 | 65.0% | +0.98% | **+0.63%** |
| LIMIT_1PCT | 19/20 | 95.0% | +0.46% | **+0.43%** |
| MARKET | 20/20 | 100.0% | +0.39% | **+0.39%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/3 | 66.7% | +1.99% | **+1.33%** |
| LIMIT_6PCT_LONG | 9/20 | 45.0% | +1.97% | **+0.89%** |
| LIMIT_9PCT_LONG | 4/20 | 20.0% | +3.27% | **+0.65%** |
| LIMIT_8PCT_LONG | 6/20 | 30.0% | +2.00% | **+0.60%** |
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +0.72% | **+0.47%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 297件 (TP 109 / SL 178 / EXP 10)
- 最新: SOXL/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,494.63** / 初期 $100.00 (+2394.63%)
- 確定: 8099件 (Win 2323 / Loss 2599 / Flat 3177) / skip 8858件
- 成長率目線: 平均log +0.000397 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_7PCT` EXPIRED account +0.00% 残高後 $2,494.63

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.16** / 初期 $100.00 (+385.16%)
- 確定: 5514件 (Win 1465 / Loss 1171 / Flat 2878) / skip 8293件
- 成長率目線: 平均log +0.000286 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0663 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $485.16

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8558件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000255 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T03:26:10.070712+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.97% price=52494.5
- Funnel: target 1108 → liquid 161 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=1, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +29.37% | $256,958,112.38 |
| BLESS/USDT:USDT | +11.44% | $7,064,758.79 |
| SOXS/USDT:USDT | +8.70% | $160,189,574.97 |
| GPROSTOCK/USDT:USDT | +8.34% | $3,158,887.88 |
| SQQQ/USDT:USDT | +4.91% | $2,787,042.89 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SQQQ/USDT:USDT | below_relative_strength | +5.08% | +4.10% |
| UVXY/USDT:USDT | below_1h_threshold | +4.65% | +3.68% |
| FIGHT/USDT:USDT | below_1h_threshold | +1.54% | +0.57% |
| IRYS/USDT:USDT | below_1h_threshold | +0.99% | +0.01% |
| FILECOIN/USDT:USDT | below_1h_threshold | +0.89% | -0.09% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
