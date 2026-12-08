# Decision Report

- generated_at: 2026-12-08T00:11:18.647509+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20672**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.71% / filled 20/20。**
- 全期間 MARKET基準: n=20672, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.71%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.71% | **+1.71%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.71% | **+1.71%** |
| LIMIT_1PCT | 17/20 | 85.0% | +1.25% | **+1.06%** |
| LIMIT_FIB1272 | 4/20 | 20.0% | +1.85% | **+0.37%** |
| LIMIT_6PCT | 3/20 | 15.0% | +1.89% | **+0.28%** |
| LIMIT_5PCT | 5/20 | 25.0% | +0.95% | **+0.24%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_10PCT_LONG | 2/20 | 10.0% | +5.11% | **+0.51%** |
| LIMIT_FIB1618_LONG | 2/20 | 10.0% | +0.58% | **+0.06%** |
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +0.08% | **+0.02%** |
| LIMIT_7PCT_LONG | 9/20 | 45.0% | -0.13% | **-0.06%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | -0.25% | **-0.19%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,444.01** / 初期 $100.00 (+2344.01%)
- 確定: 8188件 (Win 2340 / Loss 2619 / Flat 3229) / skip 9045件
- 成長率目線: 平均log +0.000390 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `LIMIT_ATR_LONG` EXPIRED account +0.00% 残高後 $2,444.01

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5691件 (Win 1510 / Loss 1194 / Flat 2987) / skip 8392件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0473 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: POWER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8831件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000231 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T00:11:06.704383+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.19% price=47491.8
- Funnel: target 1111 → liquid 133 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 71.5 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BB/USDT:USDT | +31.35% | $3,318,255.53 |
| BTW/USDT:USDT | +14.88% | $12,963,465.05 |
| OPENAI/USDT:USDT | +6.98% | $3,687,241.78 |
| PIEVERSE/USDT:USDT | +6.37% | $9,178,887.36 |
| FIGHT/USDT:USDT | +6.26% | $2,797,201.01 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| ZETA/USDT:USDT | below_1h_threshold | +3.39% | +3.20% |
| SQQQ/USDT:USDT | below_1h_threshold | +1.22% | +1.03% |
| UVXY/USDT:USDT | below_1h_threshold | +1.22% | +1.03% |
| BTW/USDT:USDT | below_1h_threshold | +0.85% | +0.66% |
| XPL/USDT:USDT | below_1h_threshold | +0.80% | +0.61% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
