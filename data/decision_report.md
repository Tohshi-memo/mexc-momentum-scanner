# Decision Report

- generated_at: 2026-12-04T09:46:31.421111+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20410**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +2.03% / filled 20/20。**
- 全期間 MARKET基準: n=20410, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+2.03%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.03% | **+2.03%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.03% | **+2.03%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.51% | **+1.28%** |
| LIMIT_2PCT | 15/20 | 75.0% | +1.25% | **+0.94%** |
| LIMIT_ATR | 8/20 | 40.0% | +1.22% | **+0.49%** |
| LIMIT_4PCT | 9/20 | 45.0% | +0.51% | **+0.23%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +6.62% | **+1.65%** |
| LIMIT_8PCT_LONG | 8/20 | 40.0% | +4.00% | **+1.60%** |
| LIMIT_7PCT_LONG | 9/20 | 45.0% | +3.04% | **+1.37%** |
| LIMIT_BB3S_LONG | 2/6 | 33.3% | +1.99% | **+0.66%** |
| LIMIT_6PCT_LONG | 10/20 | 50.0% | +1.32% | **+0.66%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 297件 (TP 109 / SL 178 / EXP 10)
- 最新: SOXL/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,491.73** / 初期 $100.00 (+2391.73%)
- 確定: 8113件 (Win 2324 / Loss 2600 / Flat 3189) / skip 8858件
- 成長率目線: 平均log +0.000396 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_5PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: BULLA/USDT:USDT `LIMIT_5PCT` SL_HIT account +0.12% 残高後 $2,491.73

## 4. Robust Adaptive DryRun ($100)

- 残高: **$486.18** / 初期 $100.00 (+386.18%)
- 確定: 5528件 (Win 1468 / Loss 1171 / Flat 2889) / skip 8293件
- 成長率目線: 平均log +0.000286 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0638 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BULLA/USDT:USDT `LIMIT_5PCT` SL_HIT account +0.07% 残高後 $486.18

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8570件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000240 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T09:46:16.236455+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -0.80% price=50752.7
- Funnel: target 1108 → liquid 162 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 66.5 >= 65=1, 4h RSI 68.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BULLA/USDT:USDT | +45.01% | $1,206,566.20 |
| BIGTIME/USDT:USDT | +31.19% | $2,603,910.44 |
| SOXS/USDT:USDT | +14.01% | $175,410,887.70 |
| BLESS/USDT:USDT | +8.46% | $6,588,738.13 |
| AGT/USDT:USDT | +8.20% | $2,975,559.25 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BTW/USDT:USDT | below_1h_threshold | +3.99% | +4.79% |
| GPROSTOCK/USDT:USDT | below_1h_threshold | +3.79% | +4.59% |
| FIGHT/USDT:USDT | below_1h_threshold | +3.58% | +4.37% |
| ZEC/USDT:USDT | below_1h_threshold | +2.26% | +3.06% |
| PONS/USDT:USDT | below_1h_threshold | +1.95% | +2.74% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
