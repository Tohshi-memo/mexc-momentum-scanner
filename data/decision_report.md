# Decision Report

- generated_at: 2026-12-05T03:51:40.407206+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20478**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.96% / filled 20/20。**
- 全期間 MARKET基準: n=20478, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.96%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.96% | **+0.96%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_FIB1272 | 7/20 | 35.0% | +4.12% | **+1.44%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.37% | **+1.16%** |
| MARKET | 20/20 | 100.0% | +0.96% | **+0.96%** |
| LIMIT_2PCT | 16/20 | 80.0% | +0.90% | **+0.72%** |
| LIMIT_3PCT | 14/20 | 70.0% | +0.95% | **+0.67%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 4/4 | 100.0% | +3.08% | **+3.08%** |
| LIMIT_10PCT_LONG | 2/20 | 10.0% | +2.38% | **+0.24%** |
| LIMIT_7PCT_LONG | 10/20 | 50.0% | +0.35% | **+0.17%** |
| LIMIT_9PCT_LONG | 2/20 | 10.0% | +1.26% | **+0.13%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +0.03% | **+0.03%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 299件 (TP 110 / SL 179 / EXP 10)
- 最新: UAI/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,469.00** / 初期 $100.00 (+2369.00%)
- 確定: 8171件 (Win 2338 / Loss 2613 / Flat 3220) / skip 8868件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_8PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: O/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,469.00

## 4. Robust Adaptive DryRun ($100)

- 残高: **$501.63** / 初期 $100.00 (+401.63%)
- 確定: 5590件 (Win 1481 / Loss 1172 / Flat 2937) / skip 8299件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_FIB1272` (selected_by_robust_growth_score) / robust_score -0.0415 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BTW/USDT:USDT `LIMIT_9PCT_LONG` EXPIRED account +0.00% 残高後 $501.63

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8639件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000205 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-05T03:51:26.109078+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.58% price=44255.0
- Funnel: target 1110 → liquid 161 → pre 50 → checked 50 → surge 3 → strict 2
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: funding_rate 50%, open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%, daily_direction 50%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| UAI/USDT:USDT | +22.65% | $1,235,271.44 |
| BTW/USDT:USDT | +21.56% | $20,118,467.89 |
| O/USDT:USDT | +19.04% | $1,909,721.93 |
| BULLA/USDT:USDT | +12.66% | $8,282,775.67 |
| STRK/USDT:USDT | +7.96% | $14,590,719.23 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SOXL/USDT:USDT | below_1h_threshold | +4.48% | +3.90% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +3.60% | +3.02% |
| CKB/USDT:USDT | below_1h_threshold | +3.58% | +3.00% |
| MUU/USDT:USDT | below_1h_threshold | +3.20% | +2.62% |
| SNXX/USDT:USDT | below_1h_threshold | +3.01% | +2.43% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
