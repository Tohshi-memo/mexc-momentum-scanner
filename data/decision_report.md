# Decision Report

- generated_at: 2026-12-03T16:36:52.059551+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20344**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20344, expectancy=+0.02%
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
| LIMIT_7PCT | 2/20 | 10.0% | -0.60% | **-0.06%** |
| LIMIT_FIB1272 | 10/20 | 50.0% | -0.18% | **-0.09%** |
| LIMIT_6PCT | 2/20 | 10.0% | -1.06% | **-0.11%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +3.49% | **+2.27%** |
| LIMIT_ATR_LONG | 13/20 | 65.0% | +3.35% | **+2.18%** |
| LIMIT_1PCT_LONG | 17/20 | 85.0% | +2.54% | **+2.16%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +2.89% | **+2.02%** |
| LIMIT_4PCT_LONG | 10/20 | 50.0% | +3.75% | **+1.88%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,429.12** / 初期 $100.00 (+2329.12%)
- 確定: 8047件 (Win 2311 / Loss 2584 / Flat 3152) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_ATR_LONG` EXPIRED account +0.00% 残高後 $2,429.12

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.80** / 初期 $100.00 (+385.80%)
- 確定: 5474件 (Win 1458 / Loss 1167 / Flat 2849) / skip 8281件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BTW/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $485.80

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8511件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000332 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T16:36:29.081788+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -0.62% price=54307.3
- Funnel: target 1108 → liquid 159 → pre 50 → checked 50 → surge 2 → strict 2
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +8.35% | $214,814,985.78 |
| SNXX/USDT:USDT | +3.75% | $56,071,623.16 |
| BLESS/USDT:USDT | +2.69% | $7,545,709.33 |
| AGT/USDT:USDT | +2.68% | $2,896,585.11 |
| ZEC/USDT:USDT | +2.62% | $1,285,460,716.83 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| CBRSSTOCK/USDT:USDT | below_1h_threshold | +4.18% | +4.80% |
| CRWVSTOCK/USDT:USDT | below_1h_threshold | +4.09% | +4.71% |
| MUU/USDT:USDT | below_1h_threshold | +3.99% | +4.61% |
| ZHIPUSTOCK/USDT:USDT | below_1h_threshold | +3.28% | +3.90% |
| NBISSTOCK/USDT:USDT | below_1h_threshold | +2.96% | +3.58% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
