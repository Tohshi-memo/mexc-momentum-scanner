# Decision Report

- generated_at: 2026-12-03T22:31:40.678718+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20386**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20386, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.36%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.36% | **-1.36%** |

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
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +1.70% | **+1.28%** |
| LIMIT_5PCT_LONG | 9/20 | 45.0% | +2.37% | **+1.07%** |
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +1.46% | **+0.88%** |
| LIMIT_4PCT_LONG | 10/20 | 50.0% | +1.54% | **+0.77%** |
| LIMIT_10PCT_LONG | 3/20 | 15.0% | +4.00% | **+0.60%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,523.58** / 初期 $100.00 (+2423.58%)
- 確定: 8089件 (Win 2322 / Loss 2596 / Flat 3171) / skip 8858件
- 成長率目線: 平均log +0.000399 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ZEC/USDT:USDT `LIMIT_ATR_LONG` EXPIRED account +0.74% 残高後 $2,523.58

## 4. Robust Adaptive DryRun ($100)

- 残高: **$486.12** / 初期 $100.00 (+386.12%)
- 確定: 5504件 (Win 1464 / Loss 1170 / Flat 2870) / skip 8293件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0746 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZEC/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $486.12

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8549件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000288 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T22:31:23.829392+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +1.02% price=54279.8
- Funnel: target 1108 → liquid 162 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=1, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 76.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +113.45% | $244,464,485.94 |
| SNXX/USDT:USDT | +15.61% | $60,527,459.80 |
| BLESS/USDT:USDT | +12.45% | $7,055,173.94 |
| ZEC/USDT:USDT | +9.49% | $1,491,972,668.46 |
| ARIA/USDT:USDT | +9.39% | $1,038,674.16 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| STONK/USDT:USDT | below_relative_strength | +5.19% | +4.17% |
| SNDKSTOCK/USDT:USDT | below_1h_threshold | +3.91% | +2.89% |
| ZEC/USDT:USDT | below_1h_threshold | +3.73% | +2.71% |
| JUP/USDT:USDT | below_1h_threshold | +2.83% | +1.81% |
| AGT/USDT:USDT | below_1h_threshold | +2.77% | +1.75% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
