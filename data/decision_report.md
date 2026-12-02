# Decision Report

- generated_at: 2026-12-02T02:56:39.334534+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20192**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +3.35% / filled 20/20。**
- 全期間 MARKET基準: n=20192, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+3.35%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.35% | **+3.35%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.35% | **+3.35%** |
| LIMIT_2PCT | 14/20 | 70.0% | +3.25% | **+2.28%** |
| LIMIT_1PCT | 16/20 | 80.0% | +2.53% | **+2.02%** |
| LIMIT_ATR | 8/20 | 40.0% | +3.60% | **+1.44%** |
| LIMIT_3PCT | 10/20 | 50.0% | +1.72% | **+0.86%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT_LONG | 11/20 | 55.0% | +0.36% | **+0.20%** |
| LIMIT_10PCT_LONG | 3/20 | 15.0% | +0.15% | **+0.02%** |
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +0.08% | **+0.02%** |
| LIMIT_FIB1272_LONG | 7/20 | 35.0% | -0.59% | **-0.21%** |
| LIMIT_6PCT_LONG | 12/20 | 60.0% | -0.91% | **-0.54%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,137.72** / 初期 $100.00 (+2037.72%)
- 確定: 7895件 (Win 2276 / Loss 2565 / Flat 3054) / skip 8858件
- 成長率目線: 平均log +0.000388 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_BB3S` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: CLAUDIA/USDT:USDT `LIMIT_BB3S` EXPIRED account +0.00% 残高後 $2,137.72

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5344件 (Win 1424 / Loss 1160 / Flat 2760) / skip 8259件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0460 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8353件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000302 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-02T02:56:24.500108+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.02% price=59665.8
- Funnel: target 1099 → liquid 138 → pre 50 → checked 50 → surge 3 → strict 1
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 65.4 >= 65=1, 4h RSI 68.9 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| CLAUDIA/USDT:USDT | +97.27% | $2,319,321.14 |
| FIGHT/USDT:USDT | +81.11% | $22,926,954.65 |
| BULLA/USDT:USDT | +25.62% | $1,115,301.48 |
| H/USDT:USDT | +15.53% | $1,203,296.06 |
| EUL/USDT:USDT | +12.56% | $12,345,664.42 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SOXS/USDT:USDT | below_1h_threshold | +3.09% | +3.12% |
| QTUM/USDT:USDT | below_1h_threshold | +2.13% | +2.16% |
| BULLA/USDT:USDT | below_1h_threshold | +1.34% | +1.36% |
| ATOM/USDT:USDT | below_1h_threshold | +1.11% | +1.13% |
| SQQQ/USDT:USDT | below_1h_threshold | +0.74% | +0.76% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
