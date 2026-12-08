# Decision Report

- generated_at: 2026-12-08T00:51:38.871077+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20677**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.11% / filled 20/20。**
- 全期間 MARKET基準: n=20677, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.11%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.11% | **+1.11%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.11% | **+1.11%** |
| LIMIT_BB3S | 8/18 | 44.4% | +2.50% | **+1.11%** |
| LIMIT_FIB1272 | 3/20 | 15.0% | +4.80% | **+0.72%** |
| LIMIT_8PCT | 2/20 | 10.0% | +5.85% | **+0.59%** |
| LIMIT_1PCT | 17/20 | 85.0% | +0.54% | **+0.46%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +1.14% | **+0.68%** |
| LIMIT_7PCT_LONG | 8/20 | 40.0% | +0.35% | **+0.14%** |
| LIMIT_FIB1618_LONG | 2/20 | 10.0% | +0.58% | **+0.06%** |
| LIMIT_FIB1272_LONG | 7/20 | 35.0% | +0.04% | **+0.01%** |
| LIMIT_9PCT_LONG | 3/20 | 15.0% | -0.60% | **-0.09%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,437.52** / 初期 $100.00 (+2337.52%)
- 確定: 8193件 (Win 2341 / Loss 2620 / Flat 3232) / skip 9045件
- 成長率目線: 平均log +0.000390 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: BB/USDT:USDT `LIMIT_4PCT_LONG` SL_HIT account -0.50% 残高後 $2,437.52

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5691件 (Win 1510 / Loss 1194 / Flat 2987) / skip 8397件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: POWER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8837件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000182 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T00:51:18.889457+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -1.03% price=46913.0
- Funnel: target 1111 → liquid 133 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 76.1 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BB/USDT:USDT | +40.83% | $4,594,634.10 |
| BTW/USDT:USDT | +15.74% | $13,130,952.62 |
| PIEVERSE/USDT:USDT | +7.99% | $9,296,720.34 |
| OPENAI/USDT:USDT | +6.16% | $3,731,267.65 |
| PONS/USDT:USDT | +5.53% | $1,057,141.76 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BTW/USDT:USDT | below_1h_threshold | +1.56% | +2.59% |
| SQQQ/USDT:USDT | below_1h_threshold | +1.22% | +2.25% |
| UVXY/USDT:USDT | below_1h_threshold | +1.22% | +2.25% |
| RIVER/USDT:USDT | below_1h_threshold | +1.19% | +2.22% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +0.93% | +1.96% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
