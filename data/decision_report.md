# Decision Report

- generated_at: 2026-12-04T02:51:34.322754+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20395**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20395, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.21%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.21% | **-0.21%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 18/20 | 90.0% | +1.72% | **+1.55%** |
| LIMIT_5PCT | 7/20 | 35.0% | +3.34% | **+1.17%** |
| LIMIT_ATR | 9/20 | 45.0% | +1.30% | **+0.59%** |
| LIMIT_3PCT | 14/20 | 70.0% | +0.62% | **+0.43%** |
| LIMIT_7PCT | 3/20 | 15.0% | +2.45% | **+0.37%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/3 | 66.7% | +1.99% | **+1.33%** |
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +1.64% | **+1.07%** |
| LIMIT_5PCT_LONG | 10/20 | 50.0% | +1.74% | **+0.87%** |
| LIMIT_6PCT_LONG | 8/20 | 40.0% | +1.22% | **+0.49%** |
| LIMIT_4PCT_LONG | 11/20 | 55.0% | +0.75% | **+0.41%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 297件 (TP 109 / SL 178 / EXP 10)
- 最新: SOXL/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,494.63** / 初期 $100.00 (+2394.63%)
- 確定: 8098件 (Win 2323 / Loss 2599 / Flat 3176) / skip 8858件
- 成長率目線: 平均log +0.000397 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `MARKET_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_7PCT` SL_HIT account +0.35% 残高後 $2,494.63

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.16** / 初期 $100.00 (+385.16%)
- 確定: 5513件 (Win 1465 / Loss 1171 / Flat 2877) / skip 8293件
- 成長率目線: 平均log +0.000286 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0663 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_6PCT` SL_HIT account +0.15% 残高後 $485.16

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8557件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000256 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T02:51:17.608822+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -1.00% price=51995.9
- Funnel: target 1108 → liquid 162 → pre 50 → checked 50 → surge 2 → strict 2
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +111.02% | $254,090,368.07 |
| BLESS/USDT:USDT | +11.31% | $7,058,704.77 |
| GPROSTOCK/USDT:USDT | +8.53% | $3,159,842.40 |
| ARIA/USDT:USDT | +7.55% | $1,058,641.49 |
| SOXS/USDT:USDT | +6.42% | $151,425,450.56 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| FIGHT/USDT:USDT | below_1h_threshold | +3.92% | +4.92% |
| LEAD/USDT:USDT | below_1h_threshold | +0.93% | +1.94% |
| AGT/USDT:USDT | below_1h_threshold | +0.64% | +1.64% |
| ALUMINUM/USDT:USDT | below_1h_threshold | +0.25% | +1.25% |
| EWY/USDT:USDT | below_1h_threshold | +0.25% | +1.25% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
