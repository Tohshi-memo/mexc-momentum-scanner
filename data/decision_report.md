# Decision Report

- generated_at: 2026-12-03T15:21:46.040199+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20335**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20335, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.07%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.07% | **-0.07%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 16/20 | 80.0% | +0.27% | **+0.22%** |
| LIMIT_4PCT | 13/20 | 65.0% | +0.31% | **+0.20%** |
| LIMIT_1PCT | 18/20 | 90.0% | +0.21% | **+0.19%** |
| LIMIT_5PCT | 6/20 | 30.0% | +0.13% | **+0.04%** |
| LIMIT_FIB1272 | 7/20 | 35.0% | +0.05% | **+0.02%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_ATR_LONG | 13/20 | 65.0% | +1.12% | **+0.73%** |
| LIMIT_1PCT_LONG | 16/20 | 80.0% | +0.72% | **+0.57%** |
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +0.78% | **+0.51%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +0.72% | **+0.50%** |
| LIMIT_4PCT_LONG | 11/20 | 55.0% | +0.86% | **+0.48%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,359.81** / 初期 $100.00 (+2259.81%)
- 確定: 8038件 (Win 2307 / Loss 2584 / Flat 3147) / skip 8858件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ZHIPUSTOCK/USDT:USDT `LIMIT_4PCT_LONG` EXPIRED account +0.20% 残高後 $2,359.81

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.78** / 初期 $100.00 (+384.78%)
- 確定: 5466件 (Win 1455 / Loss 1167 / Flat 2844) / skip 8280件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0081 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZHIPUSTOCK/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $484.78

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8507件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000208 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T15:21:30.310043+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +1.68% price=53678.0
- Funnel: target 1108 → liquid 156 → pre 50 → checked 50 → surge 3 → strict 0
- Surge前reject: below_1h_threshold=44, below_relative_strength=3, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 67.8 >= 65=1, 4h RSI 65.1 >= 65=1, 4h RSI 66.2 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| STRK/USDT:USDT | +48.49% | $10,608,797.57 |
| ALGO/USDT:USDT | +32.96% | $10,697,345.33 |
| STONK/USDT:USDT | +29.03% | $1,294,495.06 |
| SI/USDT:USDT | +24.64% | $1,579,931.74 |
| SNXX/USDT:USDT | +24.28% | $54,449,138.87 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SNDKSTOCK/USDT:USDT | below_relative_strength | +6.45% | +4.77% |
| SOXL/USDT:USDT | below_relative_strength | +5.62% | +3.94% |
| MRVLSTOCK/USDT:USDT | below_relative_strength | +5.02% | +3.35% |
| ALGO/USDT:USDT | below_1h_threshold | +4.22% | +2.54% |
| AMDSTOCK/USDT:USDT | below_1h_threshold | +3.67% | +1.99% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
