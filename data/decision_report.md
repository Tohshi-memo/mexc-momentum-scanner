# Decision Report

- generated_at: 2026-11-30T08:26:19.907360+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20008**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +0.82% / filled 20/20。**
- 全期間 MARKET基準: n=20008, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.82%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.82% | **+0.82%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_7PCT | 6/20 | 30.0% | +4.32% | **+1.30%** |
| LIMIT_8PCT | 4/20 | 20.0% | +5.00% | **+1.00%** |
| MARKET | 20/20 | 100.0% | +0.82% | **+0.82%** |
| LIMIT_5PCT | 8/20 | 40.0% | +1.78% | **+0.71%** |
| LIMIT_10PCT | 3/20 | 15.0% | +4.00% | **+0.60%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_2PCT_LONG | 19/20 | 95.0% | +1.25% | **+1.19%** |
| LIMIT_FIB1272_LONG | 9/20 | 45.0% | +2.62% | **+1.18%** |
| LIMIT_3PCT_LONG | 18/20 | 90.0% | +1.20% | **+1.08%** |
| LIMIT_4PCT_LONG | 16/20 | 80.0% | +1.25% | **+1.00%** |
| LIMIT_ATR_LONG | 10/20 | 50.0% | +1.72% | **+0.86%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,178.77** / 初期 $100.00 (+2078.77%)
- 確定: 7834件 (Win 2262 / Loss 2536 / Flat 3036) / skip 8735件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: FIGHT/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.50% 残高後 $2,178.77

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5341件 (Win 1424 / Loss 1160 / Flat 2757) / skip 8078件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.1555 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_2PCT_LONG` SL_HIT account -0.35% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8169件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000509 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T08:26:05.768784+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.45% price=59397.2
- Funnel: target 1096 → liquid 126 → pre 50 → checked 50 → surge 0 → strict 0
- Surge前reject: below_1h_threshold=50, below_relative_strength=0, invalid_ohlcv=0, errors=0

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| FIGHT/USDT:USDT | +192.65% | $8,867,761.85 |
| EVAA/USDT:USDT | +81.50% | $194,713,154.90 |
| EUL/USDT:USDT | +65.61% | $1,275,898.11 |
| NIUBI/USDT:USDT | +31.83% | $1,698,058.28 |
| BTW/USDT:USDT | +16.92% | $11,086,727.20 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| ELSA/USDT:USDT | below_1h_threshold | +1.24% | +1.69% |
| LISTA/USDT:USDT | below_1h_threshold | +0.47% | +0.93% |
| EUL/USDT:USDT | below_1h_threshold | +0.42% | +0.87% |
| ATOM/USDT:USDT | below_1h_threshold | +0.34% | +0.79% |
| SKHYSTOCK/USDT:USDT | below_1h_threshold | +0.21% | +0.67% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
