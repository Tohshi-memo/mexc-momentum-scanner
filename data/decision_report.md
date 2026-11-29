# Decision Report

- generated_at: 2026-11-29T09:51:26.079709+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19871**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.48% / filled 20/20。**
- 全期間 MARKET基準: n=19871, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.48%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.48% | **+1.48%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.48% | **+1.48%** |
| LIMIT_BB3S | 4/19 | 21.1% | +6.11% | **+1.29%** |
| LIMIT_ATR | 10/20 | 50.0% | +1.25% | **+0.62%** |
| LIMIT_1PCT | 17/20 | 85.0% | +0.69% | **+0.58%** |
| LIMIT_6PCT | 4/20 | 20.0% | +0.42% | **+0.08%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT_LONG | 10/20 | 50.0% | +1.58% | **+0.79%** |
| LIMIT_2PCT_LONG | 18/20 | 90.0% | +0.53% | **+0.48%** |
| LIMIT_FIB1618_LONG | 6/20 | 30.0% | +1.54% | **+0.46%** |
| LIMIT_7PCT_LONG | 9/20 | 45.0% | +0.94% | **+0.42%** |
| LIMIT_3PCT_LONG | 16/20 | 80.0% | +0.42% | **+0.33%** |

## 2. $100 Live Portfolio

- 残高: **$122.25** / 初期 $100.00 (+22.25%)
- 確定トレード: 294件 (TP 108 / SL 176 / EXP 10)
- 最新: AKE/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.25
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,013.62** / 初期 $100.00 (+1913.62%)
- 確定: 7697件 (Win 2220 / Loss 2482 / Flat 2995) / skip 8735件
- 成長率目線: 平均log +0.000390 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account +0.63% 残高後 $2,013.62

## 4. Robust Adaptive DryRun ($100)

- 残高: **$461.92** / 初期 $100.00 (+361.92%)
- 確定: 5306件 (Win 1414 / Loss 1145 / Flat 2747) / skip 7976件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0463 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account +0.43% 残高後 $461.92

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8033件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000219 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T09:51:14.095859+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.25% price=58552.7
- Funnel: target 1096 → liquid 106 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ICNT/USDT:USDT | +18.90% | $1,381,668.84 |
| TAG/USDT:USDT | +14.20% | $2,496,246.74 |
| ARIA/USDT:USDT | +8.26% | $1,677,143.35 |
| EVAA/USDT:USDT | +6.73% | $76,271,495.94 |
| NIGHT/USDT:USDT | +5.21% | $4,411,779.26 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| VELVET/USDT:USDT | below_1h_threshold | +4.40% | +4.65% |
| INIT/USDT:USDT | below_1h_threshold | +3.03% | +3.28% |
| TAG/USDT:USDT | below_1h_threshold | +2.12% | +2.37% |
| SOXS/USDT:USDT | below_1h_threshold | +1.42% | +1.67% |
| ARIA/USDT:USDT | below_1h_threshold | +1.20% | +1.45% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
