# Decision Report

- generated_at: 2026-12-01T12:16:38.837509+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20139**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.99% / filled 20/20。**
- 全期間 MARKET基準: n=20139, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.99%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.99% | **+0.99%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.99% | **+0.99%** |
| LIMIT_BB3S | 3/15 | 20.0% | +2.46% | **+0.49%** |
| LIMIT_ATR | 10/20 | 50.0% | +0.98% | **+0.49%** |
| LIMIT_6PCT | 3/20 | 15.0% | +1.89% | **+0.28%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | +0.84% | **+0.21%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 5/5 | 100.0% | +4.19% | **+4.19%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +1.01% | **+0.91%** |
| MARKET_LONG | 20/20 | 100.0% | +0.69% | **+0.69%** |
| LIMIT_7PCT_LONG | 7/20 | 35.0% | +1.85% | **+0.65%** |
| LIMIT_8PCT_LONG | 5/20 | 25.0% | +1.65% | **+0.41%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,170.60** / 初期 $100.00 (+2070.60%)
- 確定: 7878件 (Win 2273 / Loss 2556 / Flat 3049) / skip 8822件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: VANA/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,170.60

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5343件 (Win 1424 / Loss 1160 / Flat 2759) / skip 8207件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EUL/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8299件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET_LONG` (selected_by_causal_log_growth) / causal_score +0.000067 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-01T12:16:21.434320+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.14% price=61286.1
- Funnel: target 1099 → liquid 141 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 79.0 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +67.34% | $22,665,335.20 |
| CBRSSTOCK/USDT:USDT | +24.51% | $2,245,939.45 |
| BTW/USDT:USDT | +24.15% | $12,510,192.95 |
| VANA/USDT:USDT | +22.41% | $1,132,279.96 |
| USELESS/USDT:USDT | +18.61% | $2,518,856.50 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MVLL/USDT:USDT | below_1h_threshold | +2.16% | +2.02% |
| NVDL/USDT:USDT | below_1h_threshold | +1.66% | +1.52% |
| SOXL/USDT:USDT | below_1h_threshold | +1.62% | +1.48% |
| HYPE/USDT:USDT | below_1h_threshold | +1.35% | +1.20% |
| WLFI/USDT:USDT | below_1h_threshold | +1.34% | +1.19% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
