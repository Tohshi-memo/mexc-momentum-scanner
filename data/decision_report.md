# Decision Report

- generated_at: 2026-11-29T15:46:34.321027+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19897**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19897, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.14%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.14% | **+0.14%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_ATR | 11/20 | 55.0% | +1.02% | **+0.56%** |
| LIMIT_BB3S | 2/18 | 11.1% | +5.01% | **+0.56%** |
| LIMIT_5PCT | 7/20 | 35.0% | +1.55% | **+0.54%** |
| LIMIT_FIB1272 | 3/20 | 15.0% | +3.31% | **+0.50%** |
| LIMIT_3PCT | 14/20 | 70.0% | +0.52% | **+0.36%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 15/20 | 75.0% | +2.09% | **+1.57%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +1.46% | **+1.10%** |
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +4.22% | **+1.05%** |
| LIMIT_7PCT_LONG | 6/20 | 30.0% | +2.49% | **+0.75%** |
| LIMIT_FIB1618_LONG | 4/20 | 20.0% | +3.29% | **+0.66%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,090.90** / 初期 $100.00 (+1990.90%)
- 確定: 7723件 (Win 2230 / Loss 2491 / Flat 3002) / skip 8735件
- 成長率目線: 平均log +0.000394 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_3PCT_LONG` TP_HIT account +1.00% 残高後 $2,090.90

## 4. Robust Adaptive DryRun ($100)

- 残高: **$473.28** / 初期 $100.00 (+373.28%)
- 確定: 5332件 (Win 1424 / Loss 1154 / Flat 2754) / skip 7976件
- 成長率目線: 平均log +0.000292 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0133 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_2PCT_LONG` EXPIRED account +0.52% 残高後 $473.28

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8060件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000292 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T15:46:17.161729+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.11% price=59968.5
- Funnel: target 1096 → liquid 110 → pre 50 → checked 50 → surge 4 → strict 0
- Surge前reject: below_1h_threshold=46, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 70.4 >= 65=1, 4h RSI 65.8 >= 65=1, 4h RSI 66.2 >= 65=1, 4h RSI 65.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +127.00% | $113,162,891.93 |
| NIUBI/USDT:USDT | +45.50% | $1,177,305.12 |
| ICNT/USDT:USDT | +32.70% | $1,882,899.16 |
| TAG/USDT:USDT | +29.82% | $3,041,704.43 |
| ARIA/USDT:USDT | +11.55% | $2,074,115.06 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| LIT/USDT:USDT | below_1h_threshold | +1.70% | +1.60% |
| BTW/USDT:USDT | below_1h_threshold | +1.47% | +1.36% |
| APT/USDT:USDT | below_1h_threshold | +1.41% | +1.30% |
| ZEC/USDT:USDT | below_1h_threshold | +1.18% | +1.08% |
| PENGU/USDT:USDT | below_1h_threshold | +1.00% | +0.89% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
