# Decision Report

- generated_at: 2026-12-04T17:11:58.383626+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20436**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.40% / filled 20/20。**
- 全期間 MARKET基準: n=20436, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.40%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.40% | **+1.40%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.40% | **+1.40%** |
| LIMIT_2PCT | 16/20 | 80.0% | +1.65% | **+1.32%** |
| LIMIT_3PCT | 14/20 | 70.0% | +1.59% | **+1.11%** |
| LIMIT_1PCT | 18/20 | 90.0% | +1.12% | **+1.01%** |
| LIMIT_4PCT | 11/20 | 55.0% | +1.45% | **+0.80%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_FIB1272_LONG | 15/20 | 75.0% | +0.89% | **+0.67%** |
| LIMIT_7PCT_LONG | 10/20 | 50.0% | +1.06% | **+0.53%** |
| LIMIT_9PCT_LONG | 8/20 | 40.0% | +0.69% | **+0.27%** |
| LIMIT_FIB1618_LONG | 3/20 | 15.0% | +0.90% | **+0.14%** |
| LIMIT_10PCT_LONG | 4/20 | 20.0% | +0.56% | **+0.11%** |

## 2. $100 Live Portfolio

- 残高: **$122.49** / 初期 $100.00 (+22.49%)
- 確定トレード: 298件 (TP 110 / SL 178 / EXP 10)
- 最新: RIVER/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.49
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,555.44** / 初期 $100.00 (+2455.44%)
- 確定: 8139件 (Win 2335 / Loss 2603 / Flat 3201) / skip 8858件
- 成長率目線: 平均log +0.000398 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: BLESS/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.14% 残高後 $2,555.44

## 4. Robust Adaptive DryRun ($100)

- 残高: **$496.40** / 初期 $100.00 (+396.40%)
- 確定: 5554件 (Win 1476 / Loss 1172 / Flat 2906) / skip 8293件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.1065 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BLESS/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.08% 残高後 $496.40

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8604件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000282 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T17:11:34.323979+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.06% price=50642.9
- Funnel: target 1110 → liquid 147 → pre 50 → checked 50 → surge 5 → strict 5
- Surge前reject: below_1h_threshold=45, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| FRHCSTOCK/USDT:USDT | +8.35% | $1,107,036.86 |
| MEME/USDT:USDT | +7.50% | $1,270,930.69 |
| SOXL/USDT:USDT | +6.96% | $1,721,684,750.42 |
| SNXX/USDT:USDT | +5.97% | $73,599,925.67 |
| BTW/USDT:USDT | +5.77% | $11,011,455.17 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MVLL/USDT:USDT | below_1h_threshold | +4.32% | +4.38% |
| AAOISTOCK/USDT:USDT | below_1h_threshold | +4.03% | +4.10% |
| IRENSTOCK/USDT:USDT | below_1h_threshold | +4.01% | +4.07% |
| SNDKSTOCK/USDT:USDT | below_1h_threshold | +3.29% | +3.35% |
| CSOPSKHYNIX2L/USDT:USDT | below_1h_threshold | +3.24% | +3.31% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
