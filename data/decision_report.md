# Decision Report

- generated_at: 2026-11-29T18:11:34.694609+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19914**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19914, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.00%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.00% | **-1.00%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT | 18/20 | 90.0% | +2.34% | **+2.10%** |
| LIMIT_2PCT | 19/20 | 95.0% | +1.90% | **+1.80%** |
| LIMIT_7PCT | 9/20 | 45.0% | +4.00% | **+1.80%** |
| LIMIT_ATR | 16/20 | 80.0% | +2.23% | **+1.79%** |
| LIMIT_8PCT | 7/20 | 35.0% | +3.96% | **+1.39%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT_LONG | 14/20 | 70.0% | +4.63% | **+3.24%** |
| LIMIT_BB3S_LONG | 3/5 | 60.0% | +4.00% | **+2.40%** |
| LIMIT_4PCT_LONG | 16/20 | 80.0% | +2.75% | **+2.20%** |
| LIMIT_ATR_LONG | 16/20 | 80.0% | +2.70% | **+2.16%** |
| LIMIT_6PCT_LONG | 11/20 | 55.0% | +2.89% | **+1.59%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,079.82** / 初期 $100.00 (+1979.82%)
- 確定: 7740件 (Win 2234 / Loss 2500 / Flat 3006) / skip 8735件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `LIMIT_3PCT_LONG` TP_HIT account +1.00% 残高後 $2,079.82

## 4. Robust Adaptive DryRun ($100)

- 残高: **$465.05** / 初期 $100.00 (+365.05%)
- 確定: 5340件 (Win 1424 / Loss 1159 / Flat 2757) / skip 7985件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0513 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: NIUBI/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $465.05

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8076件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000230 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T18:11:17.444718+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.02% price=60029.9
- Funnel: target 1096 → liquid 111 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 95.9 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| FIGHT/USDT:USDT | +145.71% | $1,599,044.60 |
| EVAA/USDT:USDT | +10.91% | $123,813,565.71 |
| NIUBI/USDT:USDT | +10.24% | $1,656,285.43 |
| AKE/USDT:USDT | +6.24% | $4,112,371.92 |
| BULLA/USDT:USDT | +5.14% | $1,689,428.21 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| NIUBI/USDT:USDT | below_1h_threshold | +2.93% | +2.95% |
| AKE/USDT:USDT | below_1h_threshold | +2.36% | +2.38% |
| BEAT/USDT:USDT | below_1h_threshold | +1.42% | +1.44% |
| SNXX/USDT:USDT | below_1h_threshold | +1.00% | +1.02% |
| ELSA/USDT:USDT | below_1h_threshold | +0.97% | +0.98% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
