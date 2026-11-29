# Decision Report

- generated_at: 2026-11-29T04:26:18.009656+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19868**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.28% / filled 20/20。**
- 全期間 MARKET基準: n=19868, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.28%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.28% | **+0.28%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S | 6/19 | 31.6% | +3.16% | **+1.00%** |
| MARKET | 20/20 | 100.0% | +0.28% | **+0.28%** |
| LIMIT_6PCT | 5/20 | 25.0% | +0.71% | **+0.18%** |
| LIMIT_FIB1618 | 2/20 | 10.0% | +0.53% | **+0.05%** |
| LIMIT_5PCT | 6/20 | 30.0% | +0.13% | **+0.04%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT_LONG | 8/20 | 40.0% | +2.50% | **+1.00%** |
| LIMIT_5PCT_LONG | 10/20 | 50.0% | +1.34% | **+0.67%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +0.77% | **+0.57%** |
| LIMIT_4PCT_LONG | 12/20 | 60.0% | +0.90% | **+0.54%** |
| LIMIT_7PCT_LONG | 7/20 | 35.0% | +1.52% | **+0.53%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 294件 (TP 108 / SL 176 / EXP 10)
- 最新: AKE/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,021.14** / 初期 $100.00 (+1921.14%)
- 確定: 7694件 (Win 2219 / Loss 2480 / Flat 2995) / skip 8735件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: TAG/USDT:USDT `LIMIT_7PCT_LONG` EXPIRED account +0.00% 残高後 $2,021.14

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.18** / 初期 $100.00 (+363.18%)
- 確定: 5303件 (Win 1413 / Loss 1143 / Flat 2747) / skip 7976件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0440 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: TAG/USDT:USDT `LIMIT_2PCT_LONG` EXPIRED account +0.52% 残高後 $463.18

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8027件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000274 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T04:26:08.866991+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.01% price=59271.2
- Funnel: target 1101 → liquid 102 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 66.2 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| NIGHT/USDT:USDT | +8.98% | $3,154,752.34 |
| ARIA/USDT:USDT | +7.88% | $1,001,946.95 |
| TAG/USDT:USDT | +7.76% | $3,459,903.98 |
| VELVET/USDT:USDT | +7.71% | $2,853,073.53 |
| CFG/USDT:USDT | +5.84% | $3,070,159.40 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| IDOL/USDT:USDT | below_1h_threshold | +2.19% | +2.18% |
| LISTA/USDT:USDT | below_1h_threshold | +1.94% | +1.93% |
| SNXX/USDT:USDT | below_1h_threshold | +1.55% | +1.54% |
| ARIA/USDT:USDT | below_1h_threshold | +0.93% | +0.92% |
| KORU/USDT:USDT | below_1h_threshold | +0.92% | +0.91% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
