# Decision Report

- generated_at: 2026-11-29T16:06:24.765891+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19900**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.74% / filled 20/20。**
- 全期間 MARKET基準: n=19900, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.74%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.74% | **+0.74%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT | 7/20 | 35.0% | +2.56% | **+0.90%** |
| LIMIT_7PCT | 4/20 | 20.0% | +3.70% | **+0.74%** |
| MARKET | 20/20 | 100.0% | +0.74% | **+0.74%** |
| LIMIT_3PCT | 13/20 | 65.0% | +1.09% | **+0.71%** |
| LIMIT_BB3S | 4/18 | 22.2% | +3.03% | **+0.67%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 16/20 | 80.0% | +1.76% | **+1.41%** |
| LIMIT_7PCT_LONG | 7/20 | 35.0% | +3.27% | **+1.15%** |
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +4.22% | **+1.05%** |
| LIMIT_8PCT_LONG | 7/20 | 35.0% | +2.29% | **+0.80%** |
| LIMIT_5PCT_LONG | 10/20 | 50.0% | +1.58% | **+0.79%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,101.25** / 初期 $100.00 (+2001.25%)
- 確定: 7726件 (Win 2231 / Loss 2492 / Flat 3003) / skip 8735件
- 成長率目線: 平均log +0.000394 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_3PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_3PCT_LONG` TP_HIT account +1.00% 残高後 $2,101.25

## 4. Robust Adaptive DryRun ($100)

- 残高: **$469.97** / 初期 $100.00 (+369.97%)
- 確定: 5335件 (Win 1424 / Loss 1156 / Flat 2755) / skip 7976件
- 成長率目線: 平均log +0.000290 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0253 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EVAA/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $469.97

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8062件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000274 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T16:06:08.085150+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h +0.10% price=60016.9
- Funnel: target 1096 → liquid 110 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ELSA/USDT:USDT | +2.59% | $1,687,502.11 |
| PIEVERSE/USDT:USDT | +2.51% | $3,061,864.06 |
| EVAA/USDT:USDT | +1.87% | $116,158,603.79 |
| INIT/USDT:USDT | +1.78% | $1,341,577.25 |
| AKE/USDT:USDT | +1.11% | $4,289,597.24 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| PIEVERSE/USDT:USDT | below_1h_threshold | +2.51% | +2.41% |
| ELSA/USDT:USDT | below_1h_threshold | +2.48% | +2.38% |
| EVAA/USDT:USDT | below_1h_threshold | +2.24% | +2.15% |
| INIT/USDT:USDT | below_1h_threshold | +1.79% | +1.69% |
| AKE/USDT:USDT | below_1h_threshold | +1.23% | +1.13% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
