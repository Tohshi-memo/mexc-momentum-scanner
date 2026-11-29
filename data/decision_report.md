# Decision Report

- generated_at: 2026-11-29T03:16:20.618688+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19866**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.88% / filled 20/20。**
- 全期間 MARKET基準: n=19866, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.88%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.88% | **+0.88%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S | 6/18 | 33.3% | +3.16% | **+1.05%** |
| MARKET | 20/20 | 100.0% | +0.88% | **+0.88%** |
| LIMIT_1PCT | 19/20 | 95.0% | +0.88% | **+0.84%** |
| LIMIT_ATR | 12/20 | 60.0% | +0.76% | **+0.45%** |
| LIMIT_6PCT | 5/20 | 25.0% | +0.71% | **+0.18%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT_LONG | 9/20 | 45.0% | +3.11% | **+1.40%** |
| LIMIT_7PCT_LONG | 8/20 | 40.0% | +2.33% | **+0.93%** |
| LIMIT_5PCT_LONG | 11/20 | 55.0% | +0.86% | **+0.47%** |
| LIMIT_9PCT_LONG | 2/20 | 10.0% | +4.55% | **+0.45%** |
| LIMIT_8PCT_LONG | 7/20 | 35.0% | +1.14% | **+0.40%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 294件 (TP 108 / SL 176 / EXP 10)
- 最新: AKE/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,031.30** / 初期 $100.00 (+1931.30%)
- 確定: 7692件 (Win 2219 / Loss 2479 / Flat 2994) / skip 8735件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: CFG/USDT:USDT `LIMIT_3PCT_LONG` SL_HIT account -0.50% 残高後 $2,031.30

## 4. Robust Adaptive DryRun ($100)

- 残高: **$462.39** / 初期 $100.00 (+362.39%)
- 確定: 5301件 (Win 1412 / Loss 1142 / Flat 2747) / skip 7976件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0596 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: CFG/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.35% 残高後 $462.39

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8025件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000271 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T03:16:06.942457+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.13% price=59400.0
- Funnel: target 1101 → liquid 101 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| NIGHT/USDT:USDT | +9.31% | $2,942,673.52 |
| VELVET/USDT:USDT | +7.89% | $2,954,075.28 |
| CFG/USDT:USDT | +5.28% | $2,703,023.26 |
| KORU/USDT:USDT | +4.24% | $1,584,906.83 |
| LISTA/USDT:USDT | +3.81% | $4,187,690.97 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| TIA/USDT:USDT | below_1h_threshold | +2.21% | +2.08% |
| OP/USDT:USDT | below_1h_threshold | +2.12% | +1.99% |
| KORU/USDT:USDT | below_1h_threshold | +1.56% | +1.43% |
| TRUMPOFFICIAL/USDT:USDT | below_1h_threshold | +1.32% | +1.19% |
| ONDO/USDT:USDT | below_1h_threshold | +1.11% | +0.98% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
