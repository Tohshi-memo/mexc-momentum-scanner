# Decision Report

- generated_at: 2026-12-08T02:56:44.250111+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20687**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20687, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.22%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.22% | **-0.22%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S | 5/19 | 26.3% | +4.64% | **+1.22%** |
| LIMIT_8PCT | 3/20 | 15.0% | +6.57% | **+0.99%** |
| LIMIT_9PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |
| LIMIT_7PCT | 3/20 | 15.0% | +4.54% | **+0.68%** |
| LIMIT_FIB1618 | 4/20 | 20.0% | +2.12% | **+0.42%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT_LONG | 8/20 | 40.0% | +2.98% | **+1.19%** |
| LIMIT_5PCT_LONG | 9/20 | 45.0% | +1.83% | **+0.82%** |
| LIMIT_6PCT_LONG | 9/20 | 45.0% | +1.83% | **+0.82%** |
| LIMIT_FIB1272_LONG | 8/20 | 40.0% | +1.76% | **+0.71%** |
| LIMIT_FIB1618_LONG | 2/20 | 10.0% | +3.59% | **+0.36%** |

## 2. $100 Live Portfolio

- 残高: **$122.49** / 初期 $100.00 (+22.49%)
- 確定トレード: 301件 (TP 111 / SL 180 / EXP 10)
- 最新: EVAA/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.49
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,461.71** / 初期 $100.00 (+2361.71%)
- 確定: 8202件 (Win 2343 / Loss 2622 / Flat 3237) / skip 9046件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_BB3S` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AZTEC/USDT:USDT `LIMIT_4PCT_LONG` TP_HIT account +1.00% 残高後 $2,461.71

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5692件 (Win 1510 / Loss 1194 / Flat 2988) / skip 8406件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score -0.0192 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ZETA/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8850件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000071 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-08T02:56:29.073862+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.06% price=46880.1
- Funnel: target 1111 → liquid 131 → pre 50 → checked 50 → surge 3 → strict 2
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 71.9 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| BB/USDT:USDT | +29.79% | $5,513,978.25 |
| ZETA/USDT:USDT | +28.70% | $23,574,451.50 |
| BTW/USDT:USDT | +17.72% | $13,016,084.85 |
| PIEVERSE/USDT:USDT | +10.38% | $9,425,906.91 |
| EVAA/USDT:USDT | +8.06% | $13,686,152.39 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| CKB/USDT:USDT | below_1h_threshold | +4.42% | +4.36% |
| EVAA/USDT:USDT | below_1h_threshold | +3.65% | +3.59% |
| SKYAI/USDT:USDT | below_1h_threshold | +3.47% | +3.41% |
| ALGO/USDT:USDT | below_1h_threshold | +3.33% | +3.26% |
| AVAAI/USDT:USDT | below_1h_threshold | +3.27% | +3.21% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
