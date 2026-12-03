# Decision Report

- generated_at: 2026-12-03T11:16:40.636762+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20316**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20316, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.12%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.12% | **+0.12%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_10PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |
| LIMIT_7PCT | 3/20 | 15.0% | +4.78% | **+0.72%** |
| LIMIT_3PCT | 15/20 | 75.0% | +0.86% | **+0.65%** |
| LIMIT_9PCT | 2/20 | 10.0% | +6.29% | **+0.63%** |
| LIMIT_8PCT | 2/20 | 10.0% | +5.85% | **+0.59%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 4/7 | 57.1% | +3.81% | **+2.18%** |
| LIMIT_4PCT_LONG | 12/20 | 60.0% | +2.50% | **+1.50%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +1.61% | **+1.12%** |
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +1.35% | **+0.81%** |
| LIMIT_5PCT_LONG | 9/20 | 45.0% | +1.65% | **+0.74%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,306.39** / 初期 $100.00 (+2206.39%)
- 確定: 8019件 (Win 2302 / Loss 2580 / Flat 3137) / skip 8858件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: RIVER/USDT:USDT `LIMIT_7PCT` EXPIRED account +0.00% 残高後 $2,306.39

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.46** / 初期 $100.00 (+385.46%)
- 確定: 5447件 (Win 1452 / Loss 1166 / Flat 2829) / skip 8280件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0697 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: RIVER/USDT:USDT `LIMIT_6PCT` SL_HIT account +0.15% 残高後 $485.46

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8480件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000250 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T11:16:21.739304+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.20% price=53002.4
- Funnel: target 1105 → liquid 149 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +43.12% | $38,009,411.80 |
| AGT/USDT:USDT | +22.76% | $2,720,488.65 |
| STRK/USDT:USDT | +22.68% | $3,843,514.85 |
| ALGO/USDT:USDT | +16.86% | $4,682,904.84 |
| SI/USDT:USDT | +15.86% | $1,522,908.65 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| STRK/USDT:USDT | below_1h_threshold | +4.91% | +4.71% |
| MUU/USDT:USDT | below_1h_threshold | +3.87% | +3.67% |
| SNXX/USDT:USDT | below_1h_threshold | +3.81% | +3.61% |
| STONK/USDT:USDT | below_1h_threshold | +3.70% | +3.50% |
| MARSCOIN/USDT:USDT | below_1h_threshold | +2.66% | +2.46% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
