# Decision Report

- generated_at: 2026-12-01T09:56:19.522583+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20128**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +4.22% / filled 20/20。**
- 全期間 MARKET基準: n=20128, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+4.22%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +4.22% | **+4.22%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +4.22% | **+4.22%** |
| LIMIT_1PCT | 16/20 | 80.0% | +3.67% | **+2.94%** |
| LIMIT_2PCT | 13/20 | 65.0% | +2.98% | **+1.94%** |
| LIMIT_BB3S | 6/18 | 33.3% | +2.81% | **+0.94%** |
| LIMIT_ATR | 6/20 | 30.0% | +2.73% | **+0.82%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT_LONG | 14/20 | 70.0% | +1.04% | **+0.73%** |
| LIMIT_7PCT_LONG | 13/20 | 65.0% | +0.98% | **+0.64%** |
| LIMIT_8PCT_LONG | 11/20 | 55.0% | +0.40% | **+0.22%** |
| LIMIT_FIB1618_LONG | 7/20 | 35.0% | -1.19% | **-0.42%** |
| LIMIT_5PCT_LONG | 14/20 | 70.0% | -0.68% | **-0.47%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,203.81** / 初期 $100.00 (+2103.81%)
- 確定: 7868件 (Win 2271 / Loss 2549 / Flat 3048) / skip 8821件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_8PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EUL/USDT:USDT `LIMIT_BB3S` EXPIRED account +0.00% 残高後 $2,203.81

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5343件 (Win 1424 / Loss 1160 / Flat 2759) / skip 8196件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `見送り` (no_strategy_passed_robust_filters) / robust_score n/a / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EUL/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8287件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `見送り` (no_strategy_passed_causal_filters) / causal_score n/a / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-01T09:56:08.111609+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.22% price=61010.1
- Funnel: target 1096 → liquid 139 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 66.5 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +56.74% | $19,985,623.96 |
| BTW/USDT:USDT | +13.94% | $12,327,491.41 |
| TRUMPOFFICIAL/USDT:USDT | +13.51% | $6,829,714.01 |
| PUMPFUN/USDT:USDT | +12.75% | $5,031,694.38 |
| LAB/USDT:USDT | +12.63% | $1,072,070.21 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| SYRUP/USDT:USDT | below_1h_threshold | +3.63% | +3.41% |
| NEAR/USDT:USDT | below_1h_threshold | +1.45% | +1.23% |
| TRUMPOFFICIAL/USDT:USDT | below_1h_threshold | +1.43% | +1.21% |
| PUMPFUN/USDT:USDT | below_1h_threshold | +1.27% | +1.05% |
| TIA/USDT:USDT | below_1h_threshold | +1.16% | +0.94% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
