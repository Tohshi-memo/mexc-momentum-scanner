# Decision Report

- generated_at: 2026-12-01T08:16:29.932563+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20126**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +3.08% / filled 20/20。**
- 全期間 MARKET基準: n=20126, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+3.08%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.08% | **+3.08%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +3.08% | **+3.08%** |
| LIMIT_1PCT | 17/20 | 85.0% | +2.51% | **+2.14%** |
| LIMIT_2PCT | 15/20 | 75.0% | +2.19% | **+1.64%** |
| LIMIT_BB3S | 6/17 | 35.3% | +2.81% | **+0.99%** |
| LIMIT_7PCT | 2/20 | 10.0% | +5.40% | **+0.54%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 2/2 | 100.0% | +2.00% | **+2.00%** |
| LIMIT_6PCT_LONG | 12/20 | 60.0% | +1.47% | **+0.88%** |
| LIMIT_7PCT_LONG | 11/20 | 55.0% | +0.41% | **+0.23%** |
| LIMIT_8PCT_LONG | 10/20 | 50.0% | +0.44% | **+0.22%** |
| LIMIT_5PCT_LONG | 12/20 | 60.0% | -0.37% | **-0.22%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,203.81** / 初期 $100.00 (+2103.81%)
- 確定: 7867件 (Win 2271 / Loss 2549 / Flat 3047) / skip 8820件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_8PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EUL/USDT:USDT `LIMIT_8PCT_LONG` EXPIRED account +0.00% 残高後 $2,203.81

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5343件 (Win 1424 / Loss 1160 / Flat 2759) / skip 8194件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0380 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EUL/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8286件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000245 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-01T08:16:16.037120+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.10% price=60607.1
- Funnel: target 1096 → liquid 137 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 71.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +98.82% | $17,696,761.33 |
| BTW/USDT:USDT | +22.93% | $10,801,860.11 |
| EUL/USDT:USDT | +20.08% | $11,060,732.94 |
| TRUMPOFFICIAL/USDT:USDT | +13.08% | $6,830,570.76 |
| LAB/USDT:USDT | +12.69% | $1,041,107.47 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| O/USDT:USDT | below_1h_threshold | +2.65% | +2.75% |
| MVLL/USDT:USDT | below_1h_threshold | +1.25% | +1.36% |
| ZHIPUSTOCK/USDT:USDT | below_1h_threshold | +1.15% | +1.26% |
| NVDL/USDT:USDT | below_1h_threshold | +1.14% | +1.24% |
| KORU/USDT:USDT | below_1h_threshold | +0.69% | +0.80% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
