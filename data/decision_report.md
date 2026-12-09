# Decision Report

- generated_at: 2026-12-09T20:31:24.966372+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20810**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20810, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.09%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.09% | **-1.09%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT | 4/20 | 20.0% | +0.95% | **+0.19%** |
| LIMIT_6PCT | 2/20 | 10.0% | +1.89% | **+0.19%** |
| LIMIT_4PCT | 14/20 | 70.0% | +0.00% | **+0.00%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | -0.49% | **-0.12%** |
| LIMIT_BB3S | 10/17 | 58.8% | -0.32% | **-0.19%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET_LONG | 20/20 | 100.0% | +1.20% | **+1.20%** |
| LIMIT_1PCT_LONG | 16/20 | 80.0% | +1.20% | **+0.96%** |
| LIMIT_7PCT_LONG | 5/20 | 25.0% | +0.74% | **+0.18%** |
| LIMIT_9PCT_LONG | 2/20 | 10.0% | +1.10% | **+0.11%** |
| LIMIT_5PCT_LONG | 6/20 | 30.0% | +0.28% | **+0.08%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 306件 (TP 113 / SL 183 / EXP 10)
- 最新: SOXL/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,453.64** / 初期 $100.00 (+2353.64%)
- 確定: 8292件 (Win 2361 / Loss 2658 / Flat 3273) / skip 9079件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_5PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: MSTU/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,453.64

## 4. Robust Adaptive DryRun ($100)

- 残高: **$538.08** / 初期 $100.00 (+438.08%)
- 確定: 5719件 (Win 1517 / Loss 1204 / Flat 2998) / skip 8502件
- 成長率目線: 平均log +0.000294 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0059 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EDEN/USDT:USDT `LIMIT_FIB1272` EXPIRED account +0.00% 残高後 $538.08

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8976件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000114 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-09T20:31:14.495951+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.34% price=49733.9
- Funnel: target 1110 → liquid 143 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 91.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ALLO/USDT:USDT | +22.24% | $5,937,409.73 |
| POWER/USDT:USDT | +15.28% | $4,916,471.85 |
| SOXS/USDT:USDT | +8.40% | $61,923,896.52 |
| BTW/USDT:USDT | +7.24% | $8,204,882.20 |
| UVXY/USDT:USDT | +5.54% | $25,925,501.88 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| UVXY/USDT:USDT | below_1h_threshold | +2.22% | +2.56% |
| POWER/USDT:USDT | below_1h_threshold | +2.18% | +2.51% |
| SOXS/USDT:USDT | below_1h_threshold | +1.31% | +1.65% |
| SQQQ/USDT:USDT | below_1h_threshold | +0.99% | +1.33% |
| SPCXSTOCK/USDT:USDT | below_1h_threshold | +0.76% | +1.10% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
