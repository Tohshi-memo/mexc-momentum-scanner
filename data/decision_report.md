# Decision Report

- generated_at: 2026-11-29T15:06:20.670858+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19888**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19888, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.73%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.73% | **-0.73%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_ATR | 9/20 | 45.0% | +1.60% | **+0.72%** |
| LIMIT_FIB1272 | 3/20 | 15.0% | +3.58% | **+0.54%** |
| LIMIT_5PCT | 7/20 | 35.0% | +1.25% | **+0.44%** |
| LIMIT_6PCT | 3/20 | 15.0% | +1.96% | **+0.29%** |
| LIMIT_BB3S | 3/19 | 15.8% | -0.00% | **-0.00%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 13/20 | 65.0% | +2.66% | **+1.73%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +2.25% | **+1.57%** |
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +1.73% | **+1.56%** |
| LIMIT_7PCT_LONG | 5/20 | 25.0% | +2.55% | **+0.64%** |
| MARKET_LONG | 20/20 | 100.0% | +0.60% | **+0.60%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,077.34** / 初期 $100.00 (+1977.34%)
- 確定: 7714件 (Win 2227 / Loss 2487 / Flat 3000) / skip 8735件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: PIEVERSE/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account -0.05% 残高後 $2,077.34

## 4. Robust Adaptive DryRun ($100)

- 残高: **$472.52** / 初期 $100.00 (+372.52%)
- 確定: 5323件 (Win 1421 / Loss 1150 / Flat 2752) / skip 7976件
- 成長率目線: 平均log +0.000292 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0736 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: PIEVERSE/USDT:USDT `LIMIT_1PCT_LONG` EXPIRED account -0.05% 残高後 $472.52

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8050件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000374 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T15:06:08.793334+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.03% price=59886.9
- Funnel: target 1096 → liquid 109 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 69.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +117.93% | $101,738,291.21 |
| NIUBI/USDT:USDT | +48.90% | $1,156,282.53 |
| TAG/USDT:USDT | +34.09% | $2,920,313.87 |
| ICNT/USDT:USDT | +13.48% | $1,762,843.85 |
| KORU/USDT:USDT | +10.52% | $2,028,834.09 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| ARIA/USDT:USDT | below_1h_threshold | +3.63% | +3.66% |
| TAG/USDT:USDT | below_1h_threshold | +1.13% | +1.16% |
| VELVET/USDT:USDT | below_1h_threshold | +1.06% | +1.09% |
| PENGU/USDT:USDT | below_1h_threshold | +0.72% | +0.75% |
| NIUBI/USDT:USDT | below_1h_threshold | +0.54% | +0.57% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
