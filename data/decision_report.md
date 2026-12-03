# Decision Report

- generated_at: 2026-12-03T13:41:28.300929+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20327**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.67% / filled 20/20。**
- 全期間 MARKET基準: n=20327, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.67%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.67% | **+1.67%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 18/20 | 90.0% | +1.98% | **+1.78%** |
| MARKET | 20/20 | 100.0% | +1.67% | **+1.67%** |
| LIMIT_2PCT | 16/20 | 80.0% | +2.05% | **+1.64%** |
| LIMIT_3PCT | 13/20 | 65.0% | +1.36% | **+0.88%** |
| LIMIT_5PCT | 6/20 | 30.0% | +1.30% | **+0.39%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/2 | 100.0% | +2.78% | **+2.78%** |
| LIMIT_5PCT_LONG | 11/20 | 55.0% | +0.78% | **+0.43%** |
| LIMIT_4PCT_LONG | 15/20 | 75.0% | +0.40% | **+0.30%** |
| LIMIT_ATR_LONG | 14/20 | 70.0% | +0.28% | **+0.20%** |
| LIMIT_10PCT_LONG | 3/20 | 15.0% | +0.15% | **+0.02%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,326.19** / 初期 $100.00 (+2226.19%)
- 確定: 8030件 (Win 2304 / Loss 2583 / Flat 3143) / skip 8858件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: SI/USDT:USDT `LIMIT_ATR_LONG` EXPIRED account -0.13% 残高後 $2,326.19

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.10** / 初期 $100.00 (+384.10%)
- 確定: 5458件 (Win 1453 / Loss 1167 / Flat 2838) / skip 8280件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0213 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: SI/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $484.10

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8488件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000208 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T13:41:12.961568+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.67% price=51759.9
- Funnel: target 1105 → liquid 156 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 78.6 >= 65=1, 4h RSI 65.2 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| STRK/USDT:USDT | +45.28% | $6,794,588.68 |
| ALGO/USDT:USDT | +30.87% | $8,321,396.24 |
| AGT/USDT:USDT | +26.10% | $3,347,705.72 |
| STONK/USDT:USDT | +19.59% | $1,266,415.88 |
| MARSCOIN/USDT:USDT | +14.95% | $3,150,864.33 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| NEAR/USDT:USDT | below_1h_threshold | +4.78% | +4.11% |
| MARSCOIN/USDT:USDT | below_1h_threshold | +4.15% | +3.48% |
| STONK/USDT:USDT | below_1h_threshold | +2.89% | +2.21% |
| ZKSYNC/USDT:USDT | below_1h_threshold | +2.68% | +2.00% |
| INJ/USDT:USDT | below_1h_threshold | +2.04% | +1.36% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
