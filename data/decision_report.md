# Decision Report

- generated_at: 2026-11-29T09:56:14.108972+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19872**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.88% / filled 20/20。**
- 全期間 MARKET基準: n=19872, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.88%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.88% | **+0.88%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S | 5/19 | 26.3% | +4.09% | **+1.08%** |
| MARKET | 20/20 | 100.0% | +0.88% | **+0.88%** |
| LIMIT_ATR | 11/20 | 55.0% | +1.04% | **+0.57%** |
| LIMIT_5PCT | 7/20 | 35.0% | +0.24% | **+0.09%** |
| LIMIT_6PCT | 4/20 | 20.0% | +0.42% | **+0.08%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT_LONG | 18/20 | 90.0% | +1.10% | **+0.99%** |
| LIMIT_3PCT_LONG | 16/20 | 80.0% | +1.17% | **+0.93%** |
| LIMIT_6PCT_LONG | 9/20 | 45.0% | +1.99% | **+0.89%** |
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +1.45% | **+0.87%** |
| LIMIT_4PCT_LONG | 14/20 | 70.0% | +1.06% | **+0.74%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 294件 (TP 108 / SL 176 / EXP 10)
- 最新: AKE/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,003.55** / 初期 $100.00 (+1903.55%)
- 確定: 7698件 (Win 2220 / Loss 2483 / Flat 2995) / skip 8735件
- 成長率目線: 平均log +0.000389 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: TAG/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.50% 残高後 $2,003.55

## 4. Robust Adaptive DryRun ($100)

- 残高: **$460.30** / 初期 $100.00 (+360.30%)
- 確定: 5307件 (Win 1414 / Loss 1146 / Flat 2747) / skip 7976件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0284 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: TAG/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.35% 残高後 $460.30

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8033件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000226 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T09:56:00.879332+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.21% price=58575.0
- Funnel: target 1096 → liquid 106 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ICNT/USDT:USDT | +17.83% | $1,388,208.27 |
| TAG/USDT:USDT | +16.27% | $2,508,077.30 |
| ARIA/USDT:USDT | +7.43% | $1,683,723.57 |
| EVAA/USDT:USDT | +5.79% | $76,516,419.66 |
| NIGHT/USDT:USDT | +5.29% | $4,440,711.56 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| TAG/USDT:USDT | below_1h_threshold | +4.04% | +4.25% |
| VELVET/USDT:USDT | below_1h_threshold | +3.73% | +3.94% |
| INIT/USDT:USDT | below_1h_threshold | +3.15% | +3.36% |
| SOXS/USDT:USDT | below_1h_threshold | +1.42% | +1.63% |
| ARIA/USDT:USDT | below_1h_threshold | +0.46% | +0.67% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
