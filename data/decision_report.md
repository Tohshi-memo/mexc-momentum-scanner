# Decision Report

- generated_at: 2026-12-02T03:36:32.278616+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20194**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +2.15% / filled 20/20。**
- 全期間 MARKET基準: n=20194, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+2.15%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +2.15% | **+2.15%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT | 15/20 | 75.0% | +2.90% | **+2.18%** |
| MARKET | 20/20 | 100.0% | +2.15% | **+2.15%** |
| LIMIT_ATR | 9/20 | 45.0% | +4.09% | **+1.84%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.44% | **+1.22%** |
| LIMIT_5PCT | 7/20 | 35.0% | +2.97% | **+1.04%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT_LONG | 11/20 | 55.0% | +0.46% | **+0.26%** |
| LIMIT_4PCT_LONG | 16/20 | 80.0% | +0.31% | **+0.25%** |
| LIMIT_8PCT_LONG | 9/20 | 45.0% | +0.44% | **+0.20%** |
| LIMIT_FIB1272_LONG | 8/20 | 40.0% | +0.48% | **+0.19%** |
| LIMIT_3PCT_LONG | 16/20 | 80.0% | +0.18% | **+0.14%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,137.72** / 初期 $100.00 (+2037.72%)
- 確定: 7897件 (Win 2276 / Loss 2565 / Flat 3056) / skip 8858件
- 成長率目線: 平均log +0.000388 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AGT/USDT:USDT `LIMIT_BB3S` EXPIRED account +0.00% 残高後 $2,137.72

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5344件 (Win 1424 / Loss 1160 / Flat 2760) / skip 8261件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0627 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8357件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000308 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-02T03:36:17.727126+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.39% price=59531.6
- Funnel: target 1099 → liquid 138 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 75.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| CLAUDIA/USDT:USDT | +101.79% | $2,380,261.35 |
| FIGHT/USDT:USDT | +87.32% | $22,942,681.45 |
| BULLA/USDT:USDT | +27.93% | $1,129,726.07 |
| H/USDT:USDT | +14.26% | $1,192,122.51 |
| EUL/USDT:USDT | +11.59% | $12,401,063.48 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| CLAUDIA/USDT:USDT | below_1h_threshold | +4.85% | +5.24% |
| BLESS/USDT:USDT | below_1h_threshold | +4.25% | +4.64% |
| AGT/USDT:USDT | below_1h_threshold | +2.87% | +3.26% |
| BULLA/USDT:USDT | below_1h_threshold | +2.45% | +2.85% |
| SOXS/USDT:USDT | below_1h_threshold | +2.36% | +2.75% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
