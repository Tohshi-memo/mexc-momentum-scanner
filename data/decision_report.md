# Decision Report

- generated_at: 2026-12-08T14:06:22.096846+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20731**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20731, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.03%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.03% | **-1.03%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_FIB1272 | 6/20 | 30.0% | +2.67% | **+0.80%** |
| LIMIT_5PCT | 9/20 | 45.0% | +1.74% | **+0.78%** |
| LIMIT_6PCT | 5/20 | 25.0% | +3.11% | **+0.78%** |
| LIMIT_7PCT | 3/20 | 15.0% | +4.54% | **+0.68%** |
| LIMIT_8PCT | 2/20 | 10.0% | +5.85% | **+0.59%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +3.25% | **+1.95%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +2.01% | **+1.51%** |
| LIMIT_5PCT_LONG | 10/20 | 50.0% | +2.84% | **+1.42%** |
| LIMIT_4PCT_LONG | 10/20 | 50.0% | +2.56% | **+1.28%** |
| LIMIT_ATR_LONG | 12/20 | 60.0% | +1.75% | **+1.05%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 302件 (TP 111 / SL 181 / EXP 10)
- 最新: ZHIPUSTOCK/USDT:USDT SL_HIT PnL -3.12% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,483.18** / 初期 $100.00 (+2383.18%)
- 確定: 8245件 (Win 2348 / Loss 2630 / Flat 3267) / skip 9047件
- 成長率目線: 平均log +0.000390 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EDEN/USDT:USDT `LIMIT_3PCT_LONG` EXPIRED account +0.00% 残高後 $2,483.18

## 4. Robust Adaptive DryRun ($100)

- 残高: **$544.89** / 初期 $100.00 (+444.89%)
- 確定: 5699件 (Win 1513 / Loss 1194 / Flat 2992) / skip 8443件
- 成長率目線: 平均log +0.000297 / 幾何平均 +0.030% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0886 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EDEN/USDT:USDT `LIMIT_2PCT_LONG` EXPIRED account +0.00% 残高後 $544.89

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8894件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000321 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T14:06:10.123710+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.11% price=47662.8
- Funnel: target 1107 → liquid 131 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ZETA/USDT:USDT | +100.71% | $61,685,336.83 |
| EDEN/USDT:USDT | +91.35% | $3,274,025.44 |
| TAKE/USDT:USDT | +37.02% | $1,166,732.51 |
| PORTAL/USDT:USDT | +36.65% | $1,015,113.07 |
| RIVER/USDT:USDT | +35.92% | $8,947,115.71 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| NMR/USDT:USDT | below_1h_threshold | +2.39% | +2.28% |
| AKE/USDT:USDT | below_1h_threshold | +1.17% | +1.06% |
| KAITO/USDT:USDT | below_1h_threshold | +0.64% | +0.53% |
| ENA/USDT:USDT | below_1h_threshold | +0.52% | +0.41% |
| AAVE/USDT:USDT | below_1h_threshold | +0.52% | +0.41% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
