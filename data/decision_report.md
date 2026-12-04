# Decision Report

- generated_at: 2026-12-04T16:16:36.165045+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20434**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.80% / filled 20/20。**
- 全期間 MARKET基準: n=20434, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.80%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.80% | **+0.80%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 17/20 | 85.0% | +1.43% | **+1.22%** |
| LIMIT_3PCT | 15/20 | 75.0% | +1.42% | **+1.07%** |
| LIMIT_1PCT | 19/20 | 95.0% | +0.85% | **+0.81%** |
| LIMIT_4PCT | 12/20 | 60.0% | +1.33% | **+0.80%** |
| MARKET | 20/20 | 100.0% | +0.80% | **+0.80%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 19/20 | 95.0% | +0.92% | **+0.87%** |
| LIMIT_FIB1272_LONG | 14/20 | 70.0% | +1.24% | **+0.87%** |
| LIMIT_7PCT_LONG | 9/20 | 45.0% | +1.30% | **+0.58%** |
| LIMIT_2PCT_LONG | 16/20 | 80.0% | +0.55% | **+0.44%** |
| LIMIT_ATR_LONG | 12/20 | 60.0% | +0.42% | **+0.25%** |

## 2. $100 Live Portfolio

- 残高: **$122.49** / 初期 $100.00 (+22.49%)
- 確定トレード: 298件 (TP 110 / SL 178 / EXP 10)
- 最新: RIVER/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.49
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,551.93** / 初期 $100.00 (+2451.93%)
- 確定: 8137件 (Win 2334 / Loss 2603 / Flat 3200) / skip 8858件
- 成長率目線: 平均log +0.000398 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_9PCT_LONG` TP_HIT account +1.00% 残高後 $2,551.93

## 4. Robust Adaptive DryRun ($100)

- 残高: **$495.98** / 初期 $100.00 (+395.98%)
- 確定: 5552件 (Win 1475 / Loss 1172 / Flat 2905) / skip 8293件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0976 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_9PCT_LONG` TP_HIT account +0.69% 残高後 $495.98

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8595件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000263 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T16:16:18.676840+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.51% price=51390.3
- Funnel: target 1110 → liquid 153 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| SNXX/USDT:USDT | +4.54% | $73,544,569.91 |
| MUU/USDT:USDT | +2.54% | $26,404,585.21 |
| SNDKSTOCK/USDT:USDT | +2.40% | $182,315,092.25 |
| MEME/USDT:USDT | +2.40% | $1,170,117.98 |
| SOXL/USDT:USDT | +2.10% | $1,804,313,451.20 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| ANTHROPIC/USDT:USDT | below_1h_threshold | +3.14% | +2.63% |
| MRNASTOCK/USDT:USDT | below_1h_threshold | +3.03% | +2.52% |
| MEME/USDT:USDT | below_1h_threshold | +2.37% | +1.86% |
| PONS/USDT:USDT | below_1h_threshold | +1.54% | +1.03% |
| IDOL/USDT:USDT | below_1h_threshold | +1.47% | +0.95% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
