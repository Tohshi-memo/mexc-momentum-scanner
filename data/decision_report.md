# Decision Report

- generated_at: 2026-12-03T09:41:31.936082+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20311**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20311, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.21%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.21% | **-0.21%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT | 6/20 | 30.0% | +6.39% | **+1.92%** |
| LIMIT_8PCT | 4/20 | 20.0% | +6.93% | **+1.39%** |
| LIMIT_9PCT | 3/20 | 15.0% | +6.86% | **+1.03%** |
| LIMIT_10PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |
| LIMIT_6PCT | 6/20 | 30.0% | +2.09% | **+0.63%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +3.17% | **+1.90%** |
| LIMIT_4PCT_LONG | 12/20 | 60.0% | +3.05% | **+1.83%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +2.35% | **+1.65%** |
| LIMIT_ATR_LONG | 12/20 | 60.0% | +2.29% | **+1.37%** |
| LIMIT_BB3S_LONG | 3/6 | 50.0% | +2.60% | **+1.30%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,306.39** / 初期 $100.00 (+2206.39%)
- 確定: 8014件 (Win 2302 / Loss 2580 / Flat 3132) / skip 8858件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: RIVER/USDT:USDT `LIMIT_7PCT` EXPIRED account +0.00% 残高後 $2,306.39

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.73** / 初期 $100.00 (+384.73%)
- 確定: 5442件 (Win 1451 / Loss 1166 / Flat 2825) / skip 8280件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0646 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: RIVER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $484.73

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8475件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000326 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T09:41:17.549579+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -2.75% price=54344.4
- Funnel: target 1103 → liquid 148 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 72.0 >= 65=1, 4h RSI 72.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +33.32% | $36,003,989.71 |
| AGT/USDT:USDT | +29.80% | $2,313,456.16 |
| FIGHT/USDT:USDT | +17.58% | $17,519,611.15 |
| MARSCOIN/USDT:USDT | +15.53% | $2,862,334.71 |
| BTW/USDT:USDT | +15.07% | $9,910,600.38 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| FIGHT/USDT:USDT | below_1h_threshold | +3.23% | +5.98% |
| SQQQ/USDT:USDT | below_1h_threshold | +1.30% | +4.04% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +1.12% | +3.87% |
| SILVER/USDT:USDT | below_1h_threshold | +0.51% | +3.25% |
| XAU/USDT:USDT | below_1h_threshold | +0.50% | +3.24% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
