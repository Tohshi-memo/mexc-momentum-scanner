# Decision Report

- generated_at: 2026-11-30T18:06:24.884669+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20084**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20084, expectancy=+0.01%
- 直近20件 MARKET基準: n=20, expectancy=-2.08%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -2.08% | **-2.08%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 7/20 | 35.0% | +3.78% | **+1.32%** |
| LIMIT_8PCT | 3/20 | 15.0% | +8.00% | **+1.20%** |
| LIMIT_7PCT | 4/20 | 20.0% | +5.40% | **+1.08%** |
| LIMIT_9PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |
| LIMIT_5PCT | 11/20 | 55.0% | +0.15% | **+0.08%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 5/6 | 83.3% | +4.17% | **+3.48%** |
| LIMIT_ATR_LONG | 14/20 | 70.0% | +4.41% | **+3.09%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +3.82% | **+2.68%** |
| LIMIT_1PCT_LONG | 17/20 | 85.0% | +2.94% | **+2.50%** |
| LIMIT_3PCT_LONG | 11/20 | 55.0% | +4.49% | **+2.47%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,200.99** / 初期 $100.00 (+2100.99%)
- 確定: 7862件 (Win 2270 / Loss 2548 / Flat 3044) / skip 8783件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: IDOL/USDT:USDT `LIMIT_4PCT_LONG` SL_HIT account -0.50% 残高後 $2,200.99

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5342件 (Win 1424 / Loss 1160 / Flat 2758) / skip 8153件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.2083 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8248件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000628 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T18:06:11.471292+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.49% price=58604.5
- Funnel: target 1096 → liquid 134 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +19.81% | $2,898,579.16 |
| BLESS/USDT:USDT | +14.62% | $7,007,684.78 |
| AKE/USDT:USDT | +13.50% | $4,314,106.54 |
| EVAA/USDT:USDT | +12.27% | $236,753,065.24 |
| TRUMPOFFICIAL/USDT:USDT | +7.70% | $8,409,812.72 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| BLESS/USDT:USDT | below_1h_threshold | +3.51% | +4.00% |
| MVLL/USDT:USDT | below_1h_threshold | +3.38% | +3.87% |
| KORU/USDT:USDT | below_1h_threshold | +2.51% | +3.00% |
| MUU/USDT:USDT | below_1h_threshold | +2.50% | +2.99% |
| SKHYNIXSTOCK/USDT:USDT | below_1h_threshold | +2.44% | +2.93% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
