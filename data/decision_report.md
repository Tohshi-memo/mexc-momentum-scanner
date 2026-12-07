# Decision Report

- generated_at: 2026-12-07T04:36:34.997510+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20613**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.28% / filled 20/20。**
- 全期間 MARKET基準: n=20613, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.28%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.28% | **+1.28%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 20/20 | 100.0% | +3.28% | **+3.28%** |
| LIMIT_2PCT | 15/20 | 75.0% | +2.14% | **+1.61%** |
| LIMIT_4PCT | 11/20 | 55.0% | +2.55% | **+1.40%** |
| MARKET | 20/20 | 100.0% | +1.28% | **+1.28%** |
| LIMIT_6PCT | 4/20 | 20.0% | +3.42% | **+0.68%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT_LONG | 11/20 | 55.0% | +2.55% | **+1.40%** |
| LIMIT_9PCT_LONG | 8/20 | 40.0% | +2.64% | **+1.05%** |
| LIMIT_FIB1272_LONG | 7/20 | 35.0% | +2.82% | **+0.99%** |
| LIMIT_7PCT_LONG | 12/20 | 60.0% | +1.49% | **+0.89%** |
| LIMIT_10PCT_LONG | 7/20 | 35.0% | +2.03% | **+0.71%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,456.66** / 初期 $100.00 (+2356.66%)
- 確定: 8175件 (Win 2338 / Loss 2614 / Flat 3223) / skip 8999件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_8PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AVAAI/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.50% 残高後 $2,456.66

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5690件 (Win 1510 / Loss 1194 / Flat 2986) / skip 8334件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0697 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: AVAAI/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.35% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8773件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000147 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-07T04:36:17.690953+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.39% price=47359.3
- Funnel: target 1101 → liquid 121 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 72.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| POWER/USDT:USDT | +26.93% | $12,182,131.45 |
| CKB/USDT:USDT | +19.70% | $3,237,897.84 |
| ICNT/USDT:USDT | +17.26% | $1,736,033.46 |
| JCT/USDT:USDT | +12.29% | $1,606,055.27 |
| MUBARAK/USDT:USDT | +10.62% | $3,641,406.23 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| JCT/USDT:USDT | below_1h_threshold | +1.59% | +1.20% |
| MUBARAK/USDT:USDT | below_1h_threshold | +1.58% | +1.18% |
| SOXS/USDT:USDT | below_1h_threshold | +1.43% | +1.04% |
| POWER/USDT:USDT | below_1h_threshold | +0.90% | +0.51% |
| XLM/USDT:USDT | below_1h_threshold | +0.82% | +0.43% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
