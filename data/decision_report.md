# Decision Report

- generated_at: 2026-12-03T17:21:41.686831+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20348**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20348, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-2.41%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -2.41% | **-2.41%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_4PCT | 16/20 | 80.0% | +0.53% | **+0.43%** |
| LIMIT_5PCT | 7/20 | 35.0% | +0.95% | **+0.33%** |
| LIMIT_6PCT | 3/20 | 15.0% | +1.89% | **+0.28%** |
| LIMIT_FIB1272 | 11/20 | 55.0% | +0.07% | **+0.04%** |
| LIMIT_BB3S | 9/20 | 45.0% | -0.84% | **-0.38%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 16/20 | 80.0% | +2.91% | **+2.32%** |
| LIMIT_3PCT_LONG | 10/20 | 50.0% | +4.53% | **+2.27%** |
| LIMIT_2PCT_LONG | 12/20 | 60.0% | +3.14% | **+1.88%** |
| LIMIT_ATR_LONG | 10/20 | 50.0% | +2.94% | **+1.47%** |
| LIMIT_4PCT_LONG | 7/20 | 35.0% | +3.64% | **+1.28%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,433.27** / 初期 $100.00 (+2333.27%)
- 確定: 8051件 (Win 2312 / Loss 2585 / Flat 3154) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_3PCT_LONG` EXPIRED account +0.00% 残高後 $2,433.27

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.80** / 初期 $100.00 (+385.80%)
- 確定: 5475件 (Win 1458 / Loss 1167 / Flat 2850) / skip 8284件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0102 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: SNDKSTOCK/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $485.80

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8516件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000273 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T17:21:22.271350+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.24% price=53906.5
- Funnel: target 1108 → liquid 155 → pre 50 → checked 50 → surge 3 → strict 2
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 80.1 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +27.07% | $211,540,193.67 |
| FIGHT/USDT:USDT | +5.13% | $13,959,245.95 |
| SNXX/USDT:USDT | +3.55% | $55,297,654.18 |
| NBISSTOCK/USDT:USDT | +2.79% | $16,399,645.87 |
| CRWVSTOCK/USDT:USDT | +2.72% | $2,229,780.35 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BULLA/USDT:USDT | below_1h_threshold | +3.63% | +3.87% |
| SNXX/USDT:USDT | below_1h_threshold | +3.16% | +3.41% |
| NBISSTOCK/USDT:USDT | below_1h_threshold | +3.15% | +3.39% |
| CRWVSTOCK/USDT:USDT | below_1h_threshold | +3.15% | +3.39% |
| MUU/USDT:USDT | below_1h_threshold | +1.89% | +2.13% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
