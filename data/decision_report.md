# Decision Report

- generated_at: 2026-12-09T08:31:30.288813+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20773**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.99% / filled 20/20。**
- 全期間 MARKET基準: n=20773, expectancy=+0.02%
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
| LIMIT_FIB1272 | 9/20 | 45.0% | +1.83% | **+0.82%** |
| LIMIT_1PCT | 17/20 | 85.0% | +0.67% | **+0.57%** |
| LIMIT_2PCT | 14/20 | 70.0% | +0.78% | **+0.55%** |
| LIMIT_6PCT | 3/20 | 15.0% | +1.89% | **+0.28%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +1.10% | **+0.66%** |
| LIMIT_FIB1618_LONG | 2/20 | 10.0% | +5.66% | **+0.57%** |
| LIMIT_10PCT_LONG | 2/20 | 10.0% | +5.11% | **+0.51%** |
| LIMIT_9PCT_LONG | 3/20 | 15.0% | +3.40% | **+0.51%** |
| LIMIT_6PCT_LONG | 10/20 | 50.0% | +0.99% | **+0.49%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 302件 (TP 111 / SL 181 / EXP 10)
- 最新: ZHIPUSTOCK/USDT:USDT SL_HIT PnL -3.12% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,454.92** / 初期 $100.00 (+2354.92%)
- 確定: 8271件 (Win 2354 / Loss 2644 / Flat 3273) / skip 9063件
- 成長率目線: 平均log +0.000387 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,454.92

## 4. Robust Adaptive DryRun ($100)

- 残高: **$538.08** / 初期 $100.00 (+438.08%)
- 確定: 5718件 (Win 1517 / Loss 1204 / Flat 2997) / skip 8466件
- 成長率目線: 平均log +0.000294 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0317 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $538.08

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8932件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000226 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-09T08:31:12.530691+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.35% price=48079.6
- Funnel: target 1107 → liquid 133 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 96.1 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| PORTAL/USDT:USDT | +37.22% | $3,963,600.55 |
| ICNT/USDT:USDT | +35.35% | $1,968,300.79 |
| FF/USDT:USDT | +31.19% | $2,390,967.90 |
| EDEN/USDT:USDT | +28.53% | $11,333,830.72 |
| FIGHT/USDT:USDT | +20.89% | $3,453,293.03 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MSTU/USDT:USDT | below_1h_threshold | +4.63% | +4.98% |
| AGT/USDT:USDT | below_1h_threshold | +3.12% | +3.48% |
| ONDO/USDT:USDT | below_1h_threshold | +3.04% | +3.39% |
| MSTRSTOCK/USDT:USDT | below_1h_threshold | +2.22% | +2.57% |
| CRCLSTOCK/USDT:USDT | below_1h_threshold | +1.49% | +1.85% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
