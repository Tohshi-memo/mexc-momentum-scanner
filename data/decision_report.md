# Decision Report

- generated_at: 2026-12-03T16:51:32.466733+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20345**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20345, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.84%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.84% | **-1.84%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_4PCT | 16/20 | 80.0% | +0.28% | **+0.23%** |
| LIMIT_5PCT | 7/20 | 35.0% | +0.24% | **+0.09%** |
| LIMIT_6PCT | 3/20 | 15.0% | -0.08% | **-0.01%** |
| LIMIT_7PCT | 2/20 | 10.0% | -0.60% | **-0.06%** |
| LIMIT_FIB1272 | 11/20 | 55.0% | -0.21% | **-0.12%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 16/20 | 80.0% | +2.38% | **+1.90%** |
| LIMIT_ATR_LONG | 12/20 | 60.0% | +3.15% | **+1.89%** |
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +3.11% | **+1.87%** |
| LIMIT_2PCT_LONG | 13/20 | 65.0% | +2.64% | **+1.71%** |
| LIMIT_4PCT_LONG | 9/20 | 45.0% | +3.28% | **+1.48%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,429.12** / 初期 $100.00 (+2329.12%)
- 確定: 8048件 (Win 2311 / Loss 2584 / Flat 3153) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_3PCT_LONG` EXPIRED account +0.00% 残高後 $2,429.12

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.80** / 初期 $100.00 (+385.80%)
- 確定: 5474件 (Win 1458 / Loss 1167 / Flat 2849) / skip 8282件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BTW/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $485.80

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8512件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000298 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T16:51:18.126152+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -0.75% price=54236.6
- Funnel: target 1108 → liquid 159 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 65.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +8.08% | $216,958,062.27 |
| SNXX/USDT:USDT | +4.30% | $57,070,910.99 |
| NBISSTOCK/USDT:USDT | +3.09% | $16,456,469.19 |
| SOXL/USDT:USDT | +2.92% | $1,384,142,737.43 |
| CRWVSTOCK/USDT:USDT | +2.92% | $2,335,905.01 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| CBRSSTOCK/USDT:USDT | below_1h_threshold | +4.18% | +4.93% |
| CRWVSTOCK/USDT:USDT | below_1h_threshold | +4.09% | +4.84% |
| MUU/USDT:USDT | below_1h_threshold | +3.99% | +4.74% |
| IRENSTOCK/USDT:USDT | below_1h_threshold | +3.90% | +4.64% |
| ZHIPUSTOCK/USDT:USDT | below_1h_threshold | +3.28% | +4.03% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
