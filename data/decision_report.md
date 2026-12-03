# Decision Report

- generated_at: 2026-12-03T17:32:08.547263+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20350**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20350, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-3.01%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -3.01% | **-3.01%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT | 2/20 | 10.0% | +5.40% | **+0.54%** |
| LIMIT_FIB1272 | 12/20 | 60.0% | +0.73% | **+0.44%** |
| LIMIT_4PCT | 17/20 | 85.0% | +0.27% | **+0.23%** |
| LIMIT_5PCT | 9/20 | 45.0% | +0.40% | **+0.18%** |
| LIMIT_6PCT | 5/20 | 25.0% | +0.71% | **+0.18%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 11/20 | 55.0% | +5.94% | **+3.27%** |
| LIMIT_4PCT_LONG | 8/20 | 40.0% | +5.69% | **+2.28%** |
| LIMIT_ATR_LONG | 10/20 | 50.0% | +4.14% | **+2.07%** |
| LIMIT_1PCT_LONG | 16/20 | 80.0% | +2.34% | **+1.87%** |
| LIMIT_2PCT_LONG | 12/20 | 60.0% | +2.30% | **+1.38%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,482.18** / 初期 $100.00 (+2382.18%)
- 確定: 8053件 (Win 2314 / Loss 2585 / Flat 3154) / skip 8858件
- 成長率目線: 平均log +0.000399 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: STRK/USDT:USDT `LIMIT_3PCT_LONG` TP_HIT account +1.00% 残高後 $2,482.18

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.80** / 初期 $100.00 (+385.80%)
- 確定: 5475件 (Win 1458 / Loss 1167 / Flat 2850) / skip 8286件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: SNDKSTOCK/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $485.80

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8519件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000191 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T17:31:48.199855+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -1.03% price=53480.0
- Funnel: target 1108 → liquid 155 → pre 50 → checked 50 → surge 4 → strict 3
- Surge前reject: below_1h_threshold=46, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 82.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +29.38% | $214,105,410.66 |
| STRK/USDT:USDT | +9.90% | $15,031,840.51 |
| BULLA/USDT:USDT | +8.40% | $1,048,340.28 |
| FIGHT/USDT:USDT | +7.33% | $14,027,970.77 |
| SNXX/USDT:USDT | +3.79% | $55,817,278.92 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SNXX/USDT:USDT | below_1h_threshold | +3.16% | +4.20% |
| NBISSTOCK/USDT:USDT | below_1h_threshold | +3.15% | +4.18% |
| CRWVSTOCK/USDT:USDT | below_1h_threshold | +3.15% | +4.18% |
| AGT/USDT:USDT | below_1h_threshold | +2.18% | +3.21% |
| MUU/USDT:USDT | below_1h_threshold | +1.89% | +2.92% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
