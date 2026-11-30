# Decision Report

- generated_at: 2026-11-30T16:31:53.691484+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20067**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20067, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-2.16%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -2.16% | **-2.16%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 12/20 | 60.0% | +3.49% | **+2.10%** |
| LIMIT_9PCT | 5/20 | 25.0% | +8.00% | **+2.00%** |
| LIMIT_7PCT | 9/20 | 45.0% | +4.18% | **+1.88%** |
| LIMIT_10PCT | 3/20 | 15.0% | +8.00% | **+1.20%** |
| LIMIT_8PCT | 5/20 | 25.0% | +3.88% | **+0.97%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +3.75% | **+2.25%** |
| LIMIT_4PCT_LONG | 9/20 | 45.0% | +3.92% | **+1.77%** |
| LIMIT_2PCT_LONG | 13/20 | 65.0% | +2.26% | **+1.47%** |
| LIMIT_5PCT_LONG | 8/20 | 40.0% | +3.41% | **+1.37%** |
| LIMIT_ATR_LONG | 9/20 | 45.0% | +2.93% | **+1.32%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,200.99** / 初期 $100.00 (+2100.99%)
- 確定: 7862件 (Win 2270 / Loss 2548 / Flat 3044) / skip 8766件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: IDOL/USDT:USDT `LIMIT_4PCT_LONG` SL_HIT account -0.50% 残高後 $2,200.99

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5341件 (Win 1424 / Loss 1160 / Flat 2757) / skip 8137件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.1140 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8234件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000363 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T16:31:35.837943+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.01% price=58886.2
- Funnel: target 1096 → liquid 134 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 76.8 >= 65=1, 4h RSI 88.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +12.34% | $1,375,743.97 |
| EVAA/USDT:USDT | +8.33% | $229,889,067.53 |
| TRUMPOFFICIAL/USDT:USDT | +4.36% | $5,968,550.49 |
| WLFI/USDT:USDT | +3.09% | $13,602,132.96 |
| TAG/USDT:USDT | +2.93% | $1,197,012.52 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| TRUMPOFFICIAL/USDT:USDT | below_1h_threshold | +4.36% | +4.35% |
| WLFI/USDT:USDT | below_1h_threshold | +3.09% | +3.08% |
| TAG/USDT:USDT | below_1h_threshold | +2.92% | +2.90% |
| NIUBI/USDT:USDT | below_1h_threshold | +2.13% | +2.12% |
| FIGHT/USDT:USDT | below_1h_threshold | +2.12% | +2.11% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
