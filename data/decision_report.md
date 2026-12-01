# Decision Report

- generated_at: 2026-12-01T12:01:13.918473+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20136**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +2.78% / filled 20/20。**
- 全期間 MARKET基準: n=20136, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+2.78%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.78% | **+2.78%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.78% | **+2.78%** |
| LIMIT_1PCT | 15/20 | 75.0% | +1.74% | **+1.31%** |
| LIMIT_ATR | 8/20 | 40.0% | +3.02% | **+1.21%** |
| LIMIT_3PCT | 10/20 | 50.0% | +1.13% | **+0.56%** |
| LIMIT_2PCT | 12/20 | 60.0% | +0.84% | **+0.51%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT_LONG | 10/20 | 50.0% | +0.98% | **+0.49%** |
| LIMIT_8PCT_LONG | 8/20 | 40.0% | +1.05% | **+0.42%** |
| LIMIT_BB3S_LONG | 2/2 | 100.0% | +0.38% | **+0.38%** |
| LIMIT_FIB1618_LONG | 6/20 | 30.0% | -1.48% | **-0.44%** |
| MARKET_LONG | 20/20 | 100.0% | -0.51% | **-0.51%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,203.48** / 初期 $100.00 (+2103.48%)
- 確定: 7875件 (Win 2273 / Loss 2553 / Flat 3049) / skip 8822件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: RIVER/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,203.48

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5343件 (Win 1424 / Loss 1160 / Flat 2759) / skip 8204件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EUL/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8296件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `見送り` (no_strategy_passed_causal_filters) / causal_score n/a / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-01T12:01:04.406586+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.04% price=61224.2
- Funnel: target 1099 → liquid 141 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +80.15% | $22,203,194.78 |
| BTW/USDT:USDT | +24.50% | $12,378,561.45 |
| CBRSSTOCK/USDT:USDT | +23.08% | $2,137,830.63 |
| JCT/USDT:USDT | +19.97% | $1,175,195.34 |
| USELESS/USDT:USDT | +19.35% | $2,453,866.05 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MVLL/USDT:USDT | below_1h_threshold | +2.16% | +2.12% |
| NVDL/USDT:USDT | below_1h_threshold | +1.66% | +1.62% |
| SOXL/USDT:USDT | below_1h_threshold | +1.62% | +1.58% |
| IRENSTOCK/USDT:USDT | below_1h_threshold | +1.22% | +1.17% |
| CBRSSTOCK/USDT:USDT | below_1h_threshold | +1.17% | +1.12% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
