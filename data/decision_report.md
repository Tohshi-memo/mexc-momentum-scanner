# Decision Report

- generated_at: 2026-12-08T15:36:37.520429+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20735**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20735, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.01%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.01% | **+0.01%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 5/20 | 25.0% | +3.11% | **+0.78%** |
| LIMIT_5PCT | 7/20 | 35.0% | +1.96% | **+0.69%** |
| LIMIT_7PCT | 3/20 | 15.0% | +4.54% | **+0.68%** |
| LIMIT_3PCT | 14/20 | 70.0% | +0.86% | **+0.60%** |
| LIMIT_8PCT | 2/20 | 10.0% | +5.85% | **+0.59%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +1.83% | **+1.19%** |
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +1.98% | **+1.19%** |
| LIMIT_4PCT_LONG | 12/20 | 60.0% | +1.73% | **+1.04%** |
| LIMIT_2PCT_LONG | 16/20 | 80.0% | +1.10% | **+0.88%** |
| LIMIT_FIB1272_LONG | 10/20 | 50.0% | +1.35% | **+0.67%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 302件 (TP 111 / SL 181 / EXP 10)
- 最新: ZHIPUSTOCK/USDT:USDT SL_HIT PnL -3.12% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,470.58** / 初期 $100.00 (+2370.58%)
- 確定: 8249件 (Win 2349 / Loss 2633 / Flat 3267) / skip 9047件
- 成長率目線: 平均log +0.000389 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ENA/USDT:USDT `LIMIT_3PCT_LONG` SL_HIT account -0.50% 残高後 $2,470.58

## 4. Robust Adaptive DryRun ($100)

- 残高: **$541.08** / 初期 $100.00 (+441.08%)
- 確定: 5701件 (Win 1513 / Loss 1196 / Flat 2992) / skip 8445件
- 成長率目線: 平均log +0.000296 / 幾何平均 +0.030% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0374 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZETA/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $541.08

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8899件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000272 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T15:36:22.415157+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.08% price=46634.9
- Funnel: target 1107 → liquid 134 → pre 50 → checked 50 → surge 3 → strict 2
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 92.0 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EDEN/USDT:USDT | +85.49% | $4,067,521.18 |
| ZETA/USDT:USDT | +71.82% | $66,444,160.24 |
| RIVER/USDT:USDT | +38.44% | $11,639,179.28 |
| AGT/USDT:USDT | +35.93% | $1,020,514.46 |
| PORTAL/USDT:USDT | +34.47% | $1,135,004.07 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| RIVER/USDT:USDT | below_1h_threshold | +3.67% | +3.75% |
| PLTRSTOCK/USDT:USDT | below_1h_threshold | +3.47% | +3.54% |
| MSFTSTOCK/USDT:USDT | below_1h_threshold | +3.20% | +3.28% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +2.98% | +3.06% |
| PORTAL/USDT:USDT | below_1h_threshold | +2.37% | +2.45% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
