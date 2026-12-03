# Decision Report

- generated_at: 2026-12-03T14:11:37.669398+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20330**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.13% / filled 20/20。**
- 全期間 MARKET基準: n=20330, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.13%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.13% | **+1.13%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 16/20 | 80.0% | +1.43% | **+1.14%** |
| MARKET | 20/20 | 100.0% | +1.13% | **+1.13%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.10% | **+0.94%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | +1.40% | **+0.35%** |
| LIMIT_5PCT | 5/20 | 25.0% | +1.37% | **+0.34%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_4PCT_LONG | 14/20 | 70.0% | +0.68% | **+0.47%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +0.15% | **+0.14%** |
| LIMIT_3PCT_LONG | 15/20 | 75.0% | +0.14% | **+0.10%** |
| LIMIT_ATR_LONG | 14/20 | 70.0% | +0.09% | **+0.07%** |
| LIMIT_2PCT_LONG | 16/20 | 80.0% | +0.01% | **+0.01%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,331.89** / 初期 $100.00 (+2231.89%)
- 確定: 8033件 (Win 2305 / Loss 2584 / Flat 3144) / skip 8858件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_4PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: SI/USDT:USDT `LIMIT_ATR_LONG` EXPIRED account +0.00% 残高後 $2,331.89

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.10** / 初期 $100.00 (+384.10%)
- 確定: 5461件 (Win 1453 / Loss 1167 / Flat 2841) / skip 8280件
- 成長率目線: 平均log +0.000289 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0165 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: SI/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $484.10

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8492件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000151 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T14:11:21.514542+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +1.67% price=53340.3
- Funnel: target 1105 → liquid 153 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=47, below_relative_strength=2, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| STRK/USDT:USDT | +43.48% | $8,573,705.83 |
| AGT/USDT:USDT | +31.06% | $3,433,603.36 |
| STONK/USDT:USDT | +27.02% | $1,273,250.98 |
| ALGO/USDT:USDT | +26.84% | $9,127,930.89 |
| MARSCOIN/USDT:USDT | +19.23% | $3,213,799.68 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| TRUMPOFFICIAL/USDT:USDT | below_relative_strength | +5.57% | +3.90% |
| STRK/USDT:USDT | below_relative_strength | +5.08% | +3.41% |
| SNXX/USDT:USDT | below_1h_threshold | +4.71% | +3.04% |
| ARB/USDT:USDT | below_1h_threshold | +4.52% | +2.85% |
| AGT/USDT:USDT | below_1h_threshold | +3.82% | +2.15% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
