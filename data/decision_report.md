# Decision Report

- generated_at: 2026-12-08T13:26:36.192949+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20723**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20723, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.17%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.17% | **+0.17%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 19/20 | 95.0% | +0.43% | **+0.41%** |
| LIMIT_5PCT | 6/20 | 30.0% | +1.30% | **+0.39%** |
| LIMIT_ATR | 15/20 | 75.0% | +0.52% | **+0.39%** |
| LIMIT_FIB1272 | 7/20 | 35.0% | +0.95% | **+0.33%** |
| LIMIT_3PCT | 15/20 | 75.0% | +0.34% | **+0.26%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/2 | 100.0% | +2.30% | **+2.30%** |
| LIMIT_3PCT_LONG | 14/20 | 70.0% | +2.22% | **+1.55%** |
| LIMIT_2PCT_LONG | 16/20 | 80.0% | +1.00% | **+0.80%** |
| LIMIT_ATR_LONG | 14/20 | 70.0% | +0.76% | **+0.53%** |
| LIMIT_FIB1272_LONG | 9/20 | 45.0% | +0.87% | **+0.39%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 302件 (TP 111 / SL 181 / EXP 10)
- 最新: ZHIPUSTOCK/USDT:USDT SL_HIT PnL -3.12% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,473.35** / 初期 $100.00 (+2373.35%)
- 確定: 8237件 (Win 2347 / Loss 2629 / Flat 3261) / skip 9047件
- 成長率目線: 平均log +0.000389 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ZETA/USDT:USDT `LIMIT_3PCT_LONG` TP_HIT account +1.00% 残高後 $2,473.35

## 4. Robust Adaptive DryRun ($100)

- 残高: **$539.24** / 初期 $100.00 (+439.24%)
- 確定: 5693件 (Win 1511 / Loss 1194 / Flat 2988) / skip 8441件
- 成長率目線: 平均log +0.000296 / 幾何平均 +0.030% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0456 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZETA/USDT:USDT `LIMIT_2PCT_LONG` TP_HIT account +0.69% 残高後 $539.24

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8887件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000233 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T13:26:15.926997+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.24% price=47490.2
- Funnel: target 1107 → liquid 130 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 66.6 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EDEN/USDT:USDT | +72.35% | $2,734,233.24 |
| ZETA/USDT:USDT | +60.46% | $58,662,102.44 |
| RIVER/USDT:USDT | +40.56% | $7,427,530.76 |
| TAKE/USDT:USDT | +39.19% | $1,290,377.84 |
| PORTAL/USDT:USDT | +37.07% | $1,003,478.23 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| ENA/USDT:USDT | below_1h_threshold | +4.29% | +4.53% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +2.23% | +2.48% |
| EVAA/USDT:USDT | below_1h_threshold | +2.22% | +2.46% |
| FIGHT/USDT:USDT | below_1h_threshold | +1.67% | +1.91% |
| NMR/USDT:USDT | below_1h_threshold | +0.95% | +1.19% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
