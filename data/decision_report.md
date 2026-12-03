# Decision Report

- generated_at: 2026-12-03T14:36:50.500609+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20331**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.53% / filled 20/20。**
- 全期間 MARKET基準: n=20331, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.53%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.53% | **+0.53%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 16/20 | 80.0% | +0.81% | **+0.65%** |
| MARKET | 20/20 | 100.0% | +0.53% | **+0.53%** |
| LIMIT_5PCT | 6/20 | 30.0% | +1.30% | **+0.39%** |
| LIMIT_1PCT | 17/20 | 85.0% | +0.40% | **+0.34%** |
| LIMIT_FIB1272 | 6/20 | 30.0% | +0.91% | **+0.27%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_4PCT_LONG | 13/20 | 65.0% | +1.04% | **+0.67%** |
| LIMIT_1PCT_LONG | 17/20 | 85.0% | +0.40% | **+0.34%** |
| LIMIT_3PCT_LONG | 14/20 | 70.0% | +0.43% | **+0.30%** |
| LIMIT_ATR_LONG | 13/20 | 65.0% | +0.41% | **+0.27%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +0.27% | **+0.21%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,331.89** / 初期 $100.00 (+2231.89%)
- 確定: 8034件 (Win 2305 / Loss 2584 / Flat 3145) / skip 8858件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: NEAR/USDT:USDT `LIMIT_4PCT_LONG` EXPIRED account +0.00% 残高後 $2,331.89

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.44** / 初期 $100.00 (+384.44%)
- 確定: 5462件 (Win 1454 / Loss 1167 / Flat 2841) / skip 8280件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0191 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: NEAR/USDT:USDT `LIMIT_5PCT` SL_HIT account +0.07% 残高後 $484.44

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8496件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000170 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T14:36:29.869522+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +1.81% price=53415.2
- Funnel: target 1108 → liquid 156 → pre 50 → checked 50 → surge 5 → strict 4
- Surge前reject: below_1h_threshold=43, below_relative_strength=2, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 79.9 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| STRK/USDT:USDT | +49.36% | $9,380,954.11 |
| ALGO/USDT:USDT | +30.26% | $9,674,098.36 |
| STONK/USDT:USDT | +28.28% | $1,287,501.34 |
| RIVER/USDT:USDT | +24.43% | $44,438,068.99 |
| AGT/USDT:USDT | +21.23% | $3,540,050.49 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| ARB/USDT:USDT | below_relative_strength | +6.60% | +4.79% |
| NEAR/USDT:USDT | below_relative_strength | +5.97% | +4.16% |
| INJ/USDT:USDT | below_1h_threshold | +4.97% | +3.15% |
| ALGO/USDT:USDT | below_1h_threshold | +4.89% | +3.08% |
| SNXX/USDT:USDT | below_1h_threshold | +4.71% | +2.90% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
