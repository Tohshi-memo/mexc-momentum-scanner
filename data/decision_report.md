# Decision Report

- generated_at: 2026-12-06T15:06:31.593208+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20566**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20566, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.15%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.15% | **-0.15%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_FIB1272 | 5/20 | 25.0% | +1.74% | **+0.43%** |
| LIMIT_5PCT | 4/20 | 20.0% | +0.95% | **+0.19%** |
| LIMIT_4PCT | 13/20 | 65.0% | +0.00% | **+0.00%** |
| MARKET | 20/20 | 100.0% | -0.15% | **-0.15%** |
| LIMIT_2PCT | 16/20 | 80.0% | -0.22% | **-0.18%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_FIB1272_LONG | 9/20 | 45.0% | +4.01% | **+1.80%** |
| LIMIT_4PCT_LONG | 9/20 | 45.0% | +1.33% | **+0.60%** |
| LIMIT_BB3S_LONG | 2/2 | 100.0% | +0.47% | **+0.47%** |
| LIMIT_ATR_LONG | 8/20 | 40.0% | +1.10% | **+0.44%** |
| LIMIT_1PCT_LONG | 17/20 | 85.0% | +0.49% | **+0.42%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,469.00** / 初期 $100.00 (+2369.00%)
- 確定: 8174件 (Win 2338 / Loss 2613 / Flat 3223) / skip 8953件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: POWER/USDT:USDT `LIMIT_3PCT_LONG` EXPIRED account +0.00% 残高後 $2,469.00

## 4. Robust Adaptive DryRun ($100)

- 残高: **$525.12** / 初期 $100.00 (+425.12%)
- 確定: 5660件 (Win 1499 / Loss 1183 / Flat 2978) / skip 8317件
- 成長率目線: 平均log +0.000293 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0977 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: POWER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $525.12

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8727件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000314 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-06T15:06:21.299591+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.04% price=45950.5
- Funnel: target 1101 → liquid 111 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| POWER/USDT:USDT | +93.57% | $2,621,044.30 |
| AVAAI/USDT:USDT | +70.92% | $1,372,788.76 |
| XEC/USDT:USDT | +37.48% | $1,706,648.23 |
| STRK/USDT:USDT | +37.12% | $84,063,668.54 |
| UAI/USDT:USDT | +33.64% | $7,233,813.58 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| MUBARAK/USDT:USDT | below_1h_threshold | +1.48% | +1.53% |
| POWER/USDT:USDT | below_1h_threshold | +1.07% | +1.11% |
| BLESS/USDT:USDT | below_1h_threshold | +1.05% | +1.09% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +0.96% | +1.01% |
| CRCLSTOCK/USDT:USDT | below_1h_threshold | +0.85% | +0.90% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
