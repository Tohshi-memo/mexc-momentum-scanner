# Decision Report

- generated_at: 2026-11-29T13:51:23.811240+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19882**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19882, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.76%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.76% | **-0.76%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_ATR | 9/20 | 45.0% | +0.66% | **+0.30%** |
| LIMIT_FIB1272 | 5/20 | 25.0% | +0.93% | **+0.23%** |
| LIMIT_5PCT | 7/20 | 35.0% | +0.24% | **+0.09%** |
| LIMIT_FIB1618 | 2/20 | 10.0% | +0.53% | **+0.05%** |
| LIMIT_BB3S | 4/19 | 21.1% | +0.11% | **+0.02%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +2.28% | **+1.60%** |
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +2.32% | **+1.39%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +1.53% | **+1.38%** |
| LIMIT_4PCT_LONG | 10/20 | 50.0% | +1.52% | **+0.76%** |
| MARKET_LONG | 20/20 | 100.0% | +0.20% | **+0.20%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,047.07** / 初期 $100.00 (+1947.07%)
- 確定: 7708件 (Win 2224 / Loss 2484 / Flat 3000) / skip 8735件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account +0.00% 残高後 $2,047.07

## 4. Robust Adaptive DryRun ($100)

- 残高: **$467.92** / 初期 $100.00 (+367.92%)
- 確定: 5317件 (Win 1418 / Loss 1147 / Flat 2752) / skip 7976件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0601 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account +0.00% 残高後 $467.92

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8043件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000348 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T13:51:10.171712+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.94% price=59492.9
- Funnel: target 1096 → liquid 111 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +71.57% | $85,883,122.18 |
| NIUBI/USDT:USDT | +38.32% | $1,080,057.92 |
| TAG/USDT:USDT | +29.63% | $2,622,639.37 |
| ICNT/USDT:USDT | +12.75% | $1,746,680.46 |
| KORU/USDT:USDT | +9.60% | $1,859,293.52 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BLESS/USDT:USDT | below_1h_threshold | +4.24% | +3.29% |
| LIT/USDT:USDT | below_1h_threshold | +4.01% | +3.06% |
| PONS/USDT:USDT | below_1h_threshold | +2.13% | +1.18% |
| JUP/USDT:USDT | below_1h_threshold | +2.12% | +1.18% |
| PEPE/USDT:USDT | below_1h_threshold | +2.04% | +1.09% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
