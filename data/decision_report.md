# Decision Report

- generated_at: 2026-11-30T02:41:36.982220+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19981**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19981, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.00%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.00% | **-1.00%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT | 7/20 | 35.0% | +5.67% | **+1.99%** |
| LIMIT_7PCT | 9/20 | 45.0% | +3.02% | **+1.36%** |
| LIMIT_6PCT | 10/20 | 50.0% | +1.93% | **+0.97%** |
| LIMIT_FIB1272 | 6/20 | 30.0% | +2.89% | **+0.87%** |
| LIMIT_9PCT | 3/20 | 15.0% | +2.86% | **+0.43%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 20/20 | 100.0% | +2.92% | **+2.92%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +2.70% | **+2.02%** |
| LIMIT_6PCT_LONG | 6/20 | 30.0% | +4.62% | **+1.39%** |
| LIMIT_7PCT_LONG | 6/20 | 30.0% | +4.49% | **+1.35%** |
| LIMIT_8PCT_LONG | 5/20 | 25.0% | +4.80% | **+1.20%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,173.66** / 初期 $100.00 (+2073.66%)
- 確定: 7807件 (Win 2252 / Loss 2520 / Flat 3035) / skip 8735件
- 成長率目線: 平均log +0.000394 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: NIUBI/USDT:USDT `LIMIT_1PCT_LONG` TP_HIT account +1.00% 残高後 $2,173.66

## 4. Robust Adaptive DryRun ($100)

- 残高: **$465.05** / 初期 $100.00 (+365.05%)
- 確定: 5340件 (Win 1424 / Loss 1159 / Flat 2757) / skip 8052件
- 成長率目線: 平均log +0.000288 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.1999 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: NIUBI/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $465.05

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8143件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000481 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T02:41:18.828884+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.83% price=60400.1
- Funnel: target 1096 → liquid 125 → pre 50 → checked 50 → surge 4 → strict 1
- Surge前reject: below_1h_threshold=46, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 86.6 >= 65=1, 4h RSI 97.6 >= 65=1, 4h RSI 87.1 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| FIGHT/USDT:USDT | +246.83% | $5,905,873.43 |
| EVAA/USDT:USDT | +128.02% | $174,662,026.77 |
| NIUBI/USDT:USDT | +74.86% | $1,930,048.21 |
| BTW/USDT:USDT | +18.84% | $10,815,474.80 |
| IDOL/USDT:USDT | +14.19% | $1,122,975.34 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BTW/USDT:USDT | below_1h_threshold | +4.43% | +3.60% |
| SOXS/USDT:USDT | below_1h_threshold | +2.98% | +2.15% |
| USELESS/USDT:USDT | below_1h_threshold | +2.32% | +1.49% |
| LISTA/USDT:USDT | below_1h_threshold | +2.11% | +1.28% |
| HYPE/USDT:USDT | below_1h_threshold | +1.97% | +1.14% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
