# Decision Report

- generated_at: 2026-12-04T04:06:22.051875+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20398**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.43% / filled 20/20。**
- 全期間 MARKET基準: n=20398, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.43%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.43% | **+1.43%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 16/20 | 80.0% | +2.93% | **+2.34%** |
| MARKET | 20/20 | 100.0% | +1.43% | **+1.43%** |
| LIMIT_1PCT | 17/20 | 85.0% | +0.98% | **+0.83%** |
| LIMIT_3PCT | 11/20 | 55.0% | +1.33% | **+0.73%** |
| LIMIT_5PCT | 4/20 | 20.0% | +1.61% | **+0.32%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/3 | 66.7% | +1.99% | **+1.33%** |
| LIMIT_6PCT_LONG | 11/20 | 55.0% | +1.54% | **+0.84%** |
| LIMIT_9PCT_LONG | 4/20 | 20.0% | +3.27% | **+0.65%** |
| LIMIT_8PCT_LONG | 7/20 | 35.0% | +1.71% | **+0.60%** |
| LIMIT_7PCT_LONG | 8/20 | 40.0% | +0.92% | **+0.37%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 297件 (TP 109 / SL 178 / EXP 10)
- 最新: SOXL/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,488.77** / 初期 $100.00 (+2388.77%)
- 確定: 8101件 (Win 2323 / Loss 2600 / Flat 3178) / skip 8858件
- 成長率目線: 平均log +0.000397 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ZHIPUSTOCK/USDT:USDT `LIMIT_7PCT` EXPIRED account +0.00% 残高後 $2,488.77

## 4. Robust Adaptive DryRun ($100)

- 残高: **$485.16** / 初期 $100.00 (+385.16%)
- 確定: 5516件 (Win 1465 / Loss 1171 / Flat 2880) / skip 8293件
- 成長率目線: 平均log +0.000286 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0659 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZHIPUSTOCK/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $485.16

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8558件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000255 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T04:06:07.814936+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.17% price=51936.7
- Funnel: target 1108 → liquid 160 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +30.89% | $260,772,861.53 |
| BLESS/USDT:USDT | +10.96% | $7,036,333.11 |
| SOXS/USDT:USDT | +9.84% | $164,541,460.85 |
| GPROSTOCK/USDT:USDT | +7.02% | $3,158,494.50 |
| ARIA/USDT:USDT | +5.42% | $1,035,525.94 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SOXS/USDT:USDT | below_1h_threshold | +1.52% | +1.69% |
| CKB/USDT:USDT | below_1h_threshold | +1.18% | +1.34% |
| SQQQ/USDT:USDT | below_1h_threshold | +0.73% | +0.90% |
| MUBARAK/USDT:USDT | below_1h_threshold | +0.48% | +0.65% |
| ZEC/USDT:USDT | below_1h_threshold | +0.44% | +0.61% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
