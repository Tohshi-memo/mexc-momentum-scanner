# Decision Report

- generated_at: 2026-12-08T01:36:30.651054+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20682**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.33% / filled 20/20。**
- 全期間 MARKET基準: n=20682, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.33%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.33% | **+1.33%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 18/20 | 90.0% | +1.68% | **+1.51%** |
| MARKET | 20/20 | 100.0% | +1.33% | **+1.33%** |
| LIMIT_BB3S | 6/18 | 33.3% | +3.20% | **+1.07%** |
| LIMIT_8PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |
| LIMIT_9PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT_LONG | 9/20 | 45.0% | +1.20% | **+0.54%** |
| LIMIT_6PCT_LONG | 11/20 | 55.0% | +0.49% | **+0.27%** |
| LIMIT_5PCT_LONG | 11/20 | 55.0% | +0.15% | **+0.08%** |
| LIMIT_FIB1618_LONG | 3/20 | 15.0% | +0.11% | **+0.02%** |
| LIMIT_FIB1272_LONG | 9/20 | 45.0% | +0.03% | **+0.01%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,449.59** / 初期 $100.00 (+2349.59%)
- 確定: 8197件 (Win 2342 / Loss 2621 / Flat 3234) / skip 9046件
- 成長率目線: 平均log +0.000390 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AVAAI/USDT:USDT `LIMIT_4PCT_LONG` EXPIRED account +0.00% 残高後 $2,449.59

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5692件 (Win 1510 / Loss 1194 / Flat 2988) / skip 8401件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score -0.0024 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZETA/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8844件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000202 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T01:36:14.271883+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.35% price=46776.1
- Funnel: target 1110 → liquid 132 → pre 50 → checked 50 → surge 3 → strict 2
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 69.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BB/USDT:USDT | +33.37% | $5,158,169.49 |
| ZETA/USDT:USDT | +21.14% | $21,674,156.23 |
| BTW/USDT:USDT | +16.81% | $13,019,211.06 |
| PIEVERSE/USDT:USDT | +9.81% | $9,300,626.21 |
| PONS/USDT:USDT | +4.77% | $1,077,514.26 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| KORU/USDT:USDT | below_1h_threshold | +3.62% | +3.97% |
| MUU/USDT:USDT | below_1h_threshold | +3.45% | +3.80% |
| SKHYNIXSTOCK/USDT:USDT | below_1h_threshold | +1.95% | +2.30% |
| MVLL/USDT:USDT | below_1h_threshold | +1.76% | +2.11% |
| SKHYSTOCK/USDT:USDT | below_1h_threshold | +1.64% | +1.99% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
