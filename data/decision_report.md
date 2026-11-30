# Decision Report

- generated_at: 2026-11-30T06:51:32.954567+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20001**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.80% / filled 20/20。**
- 全期間 MARKET基準: n=20001, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.80%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.80% | **+0.80%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT | 6/20 | 30.0% | +3.40% | **+1.02%** |
| LIMIT_8PCT | 4/20 | 20.0% | +5.00% | **+1.00%** |
| MARKET | 20/20 | 100.0% | +0.80% | **+0.80%** |
| LIMIT_6PCT | 7/20 | 35.0% | +1.95% | **+0.68%** |
| LIMIT_5PCT | 8/20 | 40.0% | +1.48% | **+0.59%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/3 | 66.7% | +2.00% | **+1.33%** |
| LIMIT_2PCT_LONG | 17/20 | 85.0% | +1.21% | **+1.02%** |
| LIMIT_10PCT_LONG | 6/20 | 30.0% | +3.04% | **+0.91%** |
| LIMIT_3PCT_LONG | 16/20 | 80.0% | +1.10% | **+0.88%** |
| LIMIT_FIB1272_LONG | 7/20 | 35.0% | +2.26% | **+0.79%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,138.24** / 初期 $100.00 (+2038.24%)
- 確定: 7827件 (Win 2258 / Loss 2533 / Flat 3036) / skip 8735件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `LIMIT_2PCT_LONG` TP_HIT account +1.00% 残高後 $2,138.24

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5341件 (Win 1424 / Loss 1160 / Flat 2757) / skip 8071件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.1434 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8164件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000460 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T06:51:20.748096+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.05% price=60050.7
- Funnel: target 1096 → liquid 126 → pre 50 → checked 50 → surge 2 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 73.8 >= 65=1, 4h RSI 89.2 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| FIGHT/USDT:USDT | +191.18% | $7,912,455.78 |
| EVAA/USDT:USDT | +166.87% | $184,128,210.59 |
| NIUBI/USDT:USDT | +49.59% | $1,849,080.83 |
| BTW/USDT:USDT | +17.41% | $11,328,878.18 |
| IDOL/USDT:USDT | +13.49% | $1,155,949.41 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| USELESS/USDT:USDT | below_1h_threshold | +4.01% | +4.06% |
| PONS/USDT:USDT | below_1h_threshold | +2.13% | +2.18% |
| ELSA/USDT:USDT | below_1h_threshold | +2.04% | +2.09% |
| SOXL/USDT:USDT | below_1h_threshold | +1.80% | +1.85% |
| FARTCOIN/USDT:USDT | below_1h_threshold | +1.60% | +1.64% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
