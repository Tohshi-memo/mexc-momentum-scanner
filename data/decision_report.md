# Decision Report

- generated_at: 2026-12-03T08:06:38.721329+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20299**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20299, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.28%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.28% | **-0.28%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 6/20 | 30.0% | +5.07% | **+1.52%** |
| LIMIT_7PCT | 5/20 | 25.0% | +6.07% | **+1.52%** |
| LIMIT_FIB1272 | 10/20 | 50.0% | +2.24% | **+1.12%** |
| LIMIT_5PCT | 9/20 | 45.0% | +2.05% | **+0.92%** |
| LIMIT_4PCT | 13/20 | 65.0% | +1.29% | **+0.84%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_ATR_LONG | 14/20 | 70.0% | +3.30% | **+2.31%** |
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +3.14% | **+1.88%** |
| LIMIT_4PCT_LONG | 13/20 | 65.0% | +2.46% | **+1.60%** |
| LIMIT_3PCT_LONG | 14/20 | 70.0% | +1.94% | **+1.36%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +1.60% | **+1.12%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,253.05** / 初期 $100.00 (+2153.05%)
- 確定: 8002件 (Win 2299 / Loss 2580 / Flat 3123) / skip 8858件
- 成長率目線: 平均log +0.000389 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: STRK/USDT:USDT `LIMIT_7PCT` SL_HIT account +0.55% 残高後 $2,253.05

## 4. Robust Adaptive DryRun ($100)

- 残高: **$488.14** / 初期 $100.00 (+388.14%)
- 確定: 5430件 (Win 1451 / Loss 1164 / Flat 2815) / skip 8280件
- 成長率目線: 平均log +0.000292 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0824 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: STRK/USDT:USDT `LIMIT_6PCT` SL_HIT account +0.27% 残高後 $488.14

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8463件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000287 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T08:06:19.570807+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.11% price=56207.5
- Funnel: target 1103 → liquid 147 → pre 50 → checked 50 → surge 2 → strict 2
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +41.60% | $33,877,589.14 |
| AGT/USDT:USDT | +30.04% | $2,048,597.15 |
| FIGHT/USDT:USDT | +22.26% | $17,646,625.41 |
| STONK/USDT:USDT | +18.94% | $1,269,160.87 |
| MARSCOIN/USDT:USDT | +15.95% | $2,759,005.04 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SI/USDT:USDT | below_1h_threshold | +4.72% | +4.61% |
| BTW/USDT:USDT | below_1h_threshold | +3.10% | +2.99% |
| STONK/USDT:USDT | below_1h_threshold | +2.20% | +2.09% |
| 1000RATS/USDT:USDT | below_1h_threshold | +1.81% | +1.71% |
| ALGO/USDT:USDT | below_1h_threshold | +1.80% | +1.69% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
