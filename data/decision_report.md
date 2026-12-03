# Decision Report

- generated_at: 2026-12-03T22:56:17.499399+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20387**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20387, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.78%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.78% | **-1.78%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT | 11/20 | 55.0% | +2.42% | **+1.33%** |
| LIMIT_2PCT | 19/20 | 95.0% | +0.89% | **+0.85%** |
| LIMIT_ATR | 6/20 | 30.0% | +2.81% | **+0.84%** |
| LIMIT_9PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |
| LIMIT_8PCT | 4/20 | 20.0% | +3.93% | **+0.79%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT_LONG | 9/20 | 45.0% | +3.43% | **+1.55%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +1.72% | **+1.29%** |
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +2.08% | **+1.25%** |
| LIMIT_4PCT_LONG | 10/20 | 50.0% | +2.39% | **+1.19%** |
| MARKET_LONG | 20/20 | 100.0% | +0.62% | **+0.62%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,510.97** / 初期 $100.00 (+2410.97%)
- 確定: 8090件 (Win 2322 / Loss 2597 / Flat 3171) / skip 8858件
- 成長率目線: 平均log +0.000398 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ARB/USDT:USDT `LIMIT_ATR_LONG` SL_HIT account -0.50% 残高後 $2,510.97

## 4. Robust Adaptive DryRun ($100)

- 残高: **$486.12** / 初期 $100.00 (+386.12%)
- 確定: 5505件 (Win 1464 / Loss 1170 / Flat 2871) / skip 8293件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0746 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ARB/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $486.12

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8549件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000284 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T22:56:04.485182+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.20% price=53625.8
- Funnel: target 1108 → liquid 163 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 76.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +100.34% | $247,442,238.58 |
| SNXX/USDT:USDT | +15.49% | $60,696,921.66 |
| BLESS/USDT:USDT | +11.57% | $7,211,176.82 |
| ARIA/USDT:USDT | +8.62% | $1,042,802.52 |
| ZEC/USDT:USDT | +7.79% | $1,530,989,664.22 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SNDKSTOCK/USDT:USDT | below_1h_threshold | +3.91% | +4.11% |
| AGT/USDT:USDT | below_1h_threshold | +2.88% | +3.08% |
| KORU/USDT:USDT | below_1h_threshold | +2.35% | +2.55% |
| ZEC/USDT:USDT | below_1h_threshold | +2.20% | +2.40% |
| JUP/USDT:USDT | below_1h_threshold | +1.93% | +2.12% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
