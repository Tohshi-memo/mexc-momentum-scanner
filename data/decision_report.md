# Decision Report

- generated_at: 2026-12-07T05:51:38.361758+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20615**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.28% / filled 20/20。**
- 全期間 MARKET基準: n=20615, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.28%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.28% | **+1.28%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 19/20 | 95.0% | +3.04% | **+2.88%** |
| LIMIT_2PCT | 15/20 | 75.0% | +2.14% | **+1.61%** |
| LIMIT_4PCT | 11/20 | 55.0% | +2.55% | **+1.40%** |
| MARKET | 20/20 | 100.0% | +1.28% | **+1.28%** |
| LIMIT_3PCT | 12/20 | 60.0% | +1.26% | **+0.76%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT_LONG | 11/20 | 55.0% | +2.91% | **+1.60%** |
| LIMIT_FIB1272_LONG | 8/20 | 40.0% | +3.83% | **+1.53%** |
| LIMIT_9PCT_LONG | 7/20 | 35.0% | +4.31% | **+1.51%** |
| LIMIT_10PCT_LONG | 6/20 | 30.0% | +4.07% | **+1.22%** |
| LIMIT_7PCT_LONG | 12/20 | 60.0% | +1.73% | **+1.04%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,444.37** / 初期 $100.00 (+2344.37%)
- 確定: 8176件 (Win 2338 / Loss 2615 / Flat 3223) / skip 9000件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_8PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AVAAI/USDT:USDT `LIMIT_8PCT_LONG` SL_HIT account -0.50% 残高後 $2,444.37

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5690件 (Win 1510 / Loss 1194 / Flat 2986) / skip 8336件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0487 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: AVAAI/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.35% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8775件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000152 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-07T05:51:20.924438+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.34% price=47638.9
- Funnel: target 1101 → liquid 121 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 74.1 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| POWER/USDT:USDT | +32.80% | $12,272,396.52 |
| CKB/USDT:USDT | +22.85% | $3,011,376.63 |
| ICNT/USDT:USDT | +17.48% | $1,895,122.62 |
| JCT/USDT:USDT | +14.32% | $1,806,563.56 |
| MUBARAK/USDT:USDT | +11.81% | $3,943,584.68 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| POWER/USDT:USDT | below_1h_threshold | +3.62% | +3.28% |
| VVV/USDT:USDT | below_1h_threshold | +3.00% | +2.66% |
| AKE/USDT:USDT | below_1h_threshold | +2.02% | +1.68% |
| AVAAI/USDT:USDT | below_1h_threshold | +1.67% | +1.34% |
| MSTRSTOCK/USDT:USDT | below_1h_threshold | +1.66% | +1.32% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
