# Decision Report

- generated_at: 2026-11-30T00:26:39.866632+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19958**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19958, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.33%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.33% | **-1.33%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT | 8/20 | 40.0% | +2.00% | **+0.80%** |
| LIMIT_9PCT | 8/20 | 40.0% | +2.00% | **+0.80%** |
| LIMIT_3PCT | 19/20 | 95.0% | +0.59% | **+0.56%** |
| LIMIT_7PCT | 8/20 | 40.0% | +0.70% | **+0.28%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | +0.80% | **+0.20%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 19/20 | 95.0% | +1.88% | **+1.79%** |
| LIMIT_2PCT_LONG | 16/20 | 80.0% | +1.93% | **+1.55%** |
| LIMIT_4PCT_LONG | 12/20 | 60.0% | +2.56% | **+1.53%** |
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +1.91% | **+1.24%** |
| LIMIT_ATR_LONG | 9/20 | 45.0% | +0.87% | **+0.39%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,055.07** / 初期 $100.00 (+1955.07%)
- 確定: 7784件 (Win 2242 / Loss 2513 / Flat 3029) / skip 8735件
- 成長率目線: 平均log +0.000388 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_4PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `LIMIT_7PCT` SL_HIT account -0.50% 残高後 $2,055.07

## 4. Robust Adaptive DryRun ($100)

- 残高: **$465.05** / 初期 $100.00 (+365.05%)
- 確定: 5340件 (Win 1424 / Loss 1159 / Flat 2757) / skip 8029件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0854 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: NIUBI/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $465.05

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8118件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000289 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T00:26:19.839566+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.20% price=59866.6
- Funnel: target 1096 → liquid 118 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 97.3 >= 65=1, 4h RSI 84.2 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| FIGHT/USDT:USDT | +225.07% | $5,112,009.57 |
| EVAA/USDT:USDT | +86.28% | $161,317,866.43 |
| NIUBI/USDT:USDT | +16.39% | $1,840,383.43 |
| IDOL/USDT:USDT | +11.82% | $1,060,158.07 |
| PONS/USDT:USDT | +10.44% | $1,933,256.39 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MUU/USDT:USDT | below_1h_threshold | +2.40% | +2.60% |
| SNXX/USDT:USDT | below_1h_threshold | +2.17% | +2.36% |
| MSTRSTOCK/USDT:USDT | below_1h_threshold | +1.52% | +1.71% |
| IDOL/USDT:USDT | below_1h_threshold | +1.37% | +1.56% |
| NBISSTOCK/USDT:USDT | below_1h_threshold | +1.14% | +1.34% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
