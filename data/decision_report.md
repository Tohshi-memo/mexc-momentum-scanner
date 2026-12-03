# Decision Report

- generated_at: 2026-12-03T06:41:39.577755+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20292**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20292, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.20%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.20% | **+0.20%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 6/20 | 30.0% | +3.92% | **+1.18%** |
| LIMIT_2PCT | 20/20 | 100.0% | +1.12% | **+1.12%** |
| LIMIT_5PCT | 8/20 | 40.0% | +2.71% | **+1.09%** |
| LIMIT_FIB1272 | 6/20 | 30.0% | +3.24% | **+0.97%** |
| LIMIT_4PCT | 13/20 | 65.0% | +1.23% | **+0.80%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT_LONG | 11/20 | 55.0% | +2.70% | **+1.48%** |
| LIMIT_ATR_LONG | 12/20 | 60.0% | +2.19% | **+1.31%** |
| LIMIT_FIB1272_LONG | 7/20 | 35.0% | +1.79% | **+0.63%** |
| LIMIT_4PCT_LONG | 12/20 | 60.0% | +1.00% | **+0.60%** |
| LIMIT_6PCT_LONG | 9/20 | 45.0% | +1.04% | **+0.47%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,185.74** / 初期 $100.00 (+2085.74%)
- 確定: 7995件 (Win 2295 / Loss 2579 / Flat 3121) / skip 8858件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_6PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AGT/USDT:USDT `LIMIT_4PCT_LONG` TP_HIT account +1.00% 残高後 $2,185.74

## 4. Robust Adaptive DryRun ($100)

- 残高: **$482.82** / 初期 $100.00 (+382.82%)
- 確定: 5423件 (Win 1447 / Loss 1164 / Flat 2812) / skip 8280件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0550 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: AGT/USDT:USDT `LIMIT_5PCT` TP_HIT account +0.69% 残高後 $482.82

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8453件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000253 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T06:41:22.404712+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +1.06% price=57396.6
- Funnel: target 1103 → liquid 149 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=47, below_relative_strength=1, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 68.4 >= 65=1, 4h RSI 68.5 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| STONK/USDT:USDT | +29.01% | $1,195,607.24 |
| RIVER/USDT:USDT | +27.20% | $31,196,789.70 |
| FIGHT/USDT:USDT | +21.66% | $19,016,009.52 |
| MARSCOIN/USDT:USDT | +17.95% | $2,679,978.83 |
| BILL/USDT:USDT | +15.82% | $1,301,974.80 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BILL/USDT:USDT | below_relative_strength | +5.69% | +4.63% |
| STONK/USDT:USDT | below_1h_threshold | +3.52% | +2.46% |
| TRUMPOFFICIAL/USDT:USDT | below_1h_threshold | +2.85% | +1.79% |
| USELESS/USDT:USDT | below_1h_threshold | +2.22% | +1.16% |
| MARSCOIN/USDT:USDT | below_1h_threshold | +1.77% | +0.72% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
