# Decision Report

- generated_at: 2026-12-06T09:51:36.331635+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20556**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20556, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.15%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.15% | **-0.15%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT | 16/20 | 80.0% | +0.52% | **+0.42%** |
| LIMIT_FIB1272 | 3/20 | 15.0% | +2.47% | **+0.37%** |
| LIMIT_ATR | 8/20 | 40.0% | +0.67% | **+0.27%** |
| LIMIT_2PCT | 17/20 | 85.0% | +0.26% | **+0.22%** |
| LIMIT_5PCT | 3/20 | 15.0% | +0.95% | **+0.14%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_FIB1272_LONG | 5/20 | 25.0% | +3.17% | **+0.79%** |
| MARKET_LONG | 20/20 | 100.0% | +0.75% | **+0.75%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +0.83% | **+0.58%** |
| LIMIT_5PCT_LONG | 8/20 | 40.0% | +0.82% | **+0.33%** |
| LIMIT_3PCT_LONG | 10/20 | 50.0% | +0.64% | **+0.32%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,469.00** / 初期 $100.00 (+2369.00%)
- 確定: 8173件 (Win 2338 / Loss 2613 / Flat 3222) / skip 8944件
- 成長率目線: 平均log +0.000392 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: STRK/USDT:USDT `LIMIT_2PCT_LONG` EXPIRED account +0.00% 残高後 $2,469.00

## 4. Robust Adaptive DryRun ($100)

- 残高: **$524.32** / 初期 $100.00 (+424.32%)
- 確定: 5650件 (Win 1498 / Loss 1183 / Flat 2969) / skip 8317件
- 成長率目線: 平均log +0.000293 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.1042 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: CKB/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $524.32

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8718件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000400 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-06T09:51:19.511001+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.92% price=44350.2
- Funnel: target 1101 → liquid 118 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=1, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| POWER/USDT:USDT | +57.72% | $1,615,091.42 |
| STRK/USDT:USDT | +34.91% | $65,546,542.04 |
| UAI/USDT:USDT | +26.49% | $14,765,581.56 |
| ZKSYNC/USDT:USDT | +20.61% | $1,592,684.85 |
| PONS/USDT:USDT | +18.14% | $1,148,797.21 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| CKB/USDT:USDT | below_relative_strength | +5.88% | +4.95% |
| APT/USDT:USDT | below_1h_threshold | +3.34% | +2.42% |
| ZKSYNC/USDT:USDT | below_1h_threshold | +2.92% | +2.00% |
| INJ/USDT:USDT | below_1h_threshold | +2.51% | +1.59% |
| ARB/USDT:USDT | below_1h_threshold | +2.16% | +1.24% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
