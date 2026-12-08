# Decision Report

- generated_at: 2026-12-08T16:48:23.843542+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20740**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20740, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.56%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.56% | **-0.56%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 6/20 | 30.0% | +2.91% | **+0.87%** |
| LIMIT_5PCT | 7/20 | 35.0% | +1.96% | **+0.69%** |
| LIMIT_7PCT | 3/20 | 15.0% | +4.54% | **+0.68%** |
| LIMIT_8PCT | 2/20 | 10.0% | +5.85% | **+0.59%** |
| LIMIT_3PCT | 15/20 | 75.0% | +0.42% | **+0.31%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +1.75% | **+1.32%** |
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +1.87% | **+1.12%** |
| LIMIT_FIB1272_LONG | 7/20 | 35.0% | +2.73% | **+0.95%** |
| LIMIT_5PCT_LONG | 10/20 | 50.0% | +1.30% | **+0.65%** |
| LIMIT_1PCT_LONG | 19/20 | 95.0% | +0.68% | **+0.65%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 302件 (TP 111 / SL 181 / EXP 10)
- 最新: ZHIPUSTOCK/USDT:USDT SL_HIT PnL -3.12% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,468.00** / 初期 $100.00 (+2368.00%)
- 確定: 8254件 (Win 2350 / Loss 2635 / Flat 3269) / skip 9047件
- 成長率目線: 平均log +0.000388 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ZETA/USDT:USDT `LIMIT_3PCT_LONG` SL_HIT account -0.50% 残高後 $2,468.00

## 4. Robust Adaptive DryRun ($100)

- 残高: **$542.93** / 初期 $100.00 (+442.93%)
- 確定: 5706件 (Win 1515 / Loss 1198 / Flat 2993) / skip 8445件
- 成長率目線: 平均log +0.000296 / 幾何平均 +0.030% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0665 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZETA/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $542.93

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8905件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000272 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T16:46:26.322819+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.19% price=46447.3
- Funnel: target 1107 → liquid 132 → pre 50 → checked 50 → surge 3 → strict 1
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 76.4 >= 65=1, 4h RSI 94.1 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| PORTAL/USDT:USDT | +9.26% | $1,204,455.47 |
| MOVR/USDT:USDT | +8.63% | $1,733,430.43 |
| EDEN/USDT:USDT | +7.95% | $5,058,932.04 |
| FF/USDT:USDT | +4.14% | $1,872,401.06 |
| INIT/USDT:USDT | +4.12% | $1,659,058.96 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| FF/USDT:USDT | below_1h_threshold | +4.25% | +4.06% |
| INIT/USDT:USDT | below_1h_threshold | +4.12% | +3.93% |
| BLESS/USDT:USDT | below_1h_threshold | +4.06% | +3.87% |
| APE/USDT:USDT | below_1h_threshold | +2.19% | +2.00% |
| BB/USDT:USDT | below_1h_threshold | +2.10% | +1.91% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
