# Decision Report

- generated_at: 2026-12-08T21:51:33.373310+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20752**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.51% / filled 20/20。**
- 全期間 MARKET基準: n=20752, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.51%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.51% | **+1.51%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 18/20 | 90.0% | +1.68% | **+1.51%** |
| MARKET | 20/20 | 100.0% | +1.51% | **+1.51%** |
| LIMIT_2PCT | 15/20 | 75.0% | +0.75% | **+0.56%** |
| LIMIT_10PCT | 2/20 | 10.0% | +2.00% | **+0.20%** |
| LIMIT_9PCT | 2/20 | 10.0% | +2.00% | **+0.20%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_9PCT_LONG | 6/20 | 30.0% | +2.25% | **+0.67%** |
| LIMIT_10PCT_LONG | 3/20 | 15.0% | +2.22% | **+0.33%** |
| LIMIT_6PCT_LONG | 10/20 | 50.0% | +0.35% | **+0.17%** |
| LIMIT_FIB1618_LONG | 2/20 | 10.0% | +1.67% | **+0.17%** |
| LIMIT_FIB1272_LONG | 9/20 | 45.0% | +0.08% | **+0.04%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 302件 (TP 111 / SL 181 / EXP 10)
- 最新: ZHIPUSTOCK/USDT:USDT SL_HIT PnL -3.12% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,443.01** / 初期 $100.00 (+2343.01%)
- 確定: 8266件 (Win 2352 / Loss 2641 / Flat 3273) / skip 9047件
- 成長率目線: 平均log +0.000387 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: NMR/USDT:USDT `LIMIT_3PCT_LONG` SL_HIT account -0.50% 残高後 $2,443.01

## 4. Robust Adaptive DryRun ($100)

- 残高: **$539.97** / 初期 $100.00 (+439.97%)
- 確定: 5717件 (Win 1517 / Loss 1203 / Flat 2997) / skip 8446件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.030% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0082 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: NMR/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $539.97

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8915件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000149 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T21:51:20.164076+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.05% price=47460.9
- Funnel: target 1107 → liquid 130 → pre 50 → checked 50 → surge 2 → strict 2
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ICNT/USDT:USDT | +26.99% | $1,008,582.93 |
| PORTAL/USDT:USDT | +26.17% | $2,511,947.79 |
| ENA/USDT:USDT | +22.89% | $23,707,329.95 |
| EDEN/USDT:USDT | +8.10% | $7,350,868.35 |
| FF/USDT:USDT | +7.83% | $2,220,111.38 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| EDEN/USDT:USDT | below_1h_threshold | +4.76% | +4.81% |
| MRNASTOCK/USDT:USDT | below_1h_threshold | +2.23% | +2.28% |
| AVGOSTOCK/USDT:USDT | below_1h_threshold | +1.13% | +1.18% |
| ENA/USDT:USDT | below_1h_threshold | +1.09% | +1.14% |
| ZEC/USDT:USDT | below_1h_threshold | +0.99% | +1.04% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
