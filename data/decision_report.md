# Decision Report

- generated_at: 2026-11-29T14:31:30.419077+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **19885**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=19885, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.40%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.40% | **-0.40%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_ATR | 10/20 | 50.0% | +1.85% | **+0.92%** |
| LIMIT_5PCT | 7/20 | 35.0% | +1.25% | **+0.44%** |
| LIMIT_BB3S | 4/19 | 21.1% | +2.00% | **+0.42%** |
| LIMIT_FIB1272 | 3/20 | 15.0% | +2.03% | **+0.30%** |
| LIMIT_6PCT | 3/20 | 15.0% | +1.96% | **+0.29%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 18/20 | 90.0% | +1.53% | **+1.38%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +1.92% | **+1.34%** |
| LIMIT_3PCT_LONG | 12/20 | 60.0% | +1.80% | **+1.08%** |
| MARKET_LONG | 20/20 | 100.0% | +0.60% | **+0.60%** |
| LIMIT_9PCT_LONG | 2/20 | 10.0% | +4.55% | **+0.45%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,072.95** / 初期 $100.00 (+1972.95%)
- 確定: 7711件 (Win 2226 / Loss 2485 / Flat 3000) / skip 8735件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: ELSA/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.50% 残高後 $2,072.95

## 4. Robust Adaptive DryRun ($100)

- 残高: **$471.94** / 初期 $100.00 (+371.94%)
- 確定: 5320件 (Win 1420 / Loss 1148 / Flat 2752) / skip 7976件
- 成長率目線: 平均log +0.000292 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0489 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: ELSA/USDT:USDT `LIMIT_1PCT_LONG` SL_HIT account -0.35% 残高後 $471.94

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8047件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000407 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-29T14:31:17.127304+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.04% price=59631.2
- Funnel: target 1096 → liquid 109 → pre 50 → checked 50 → surge 3 → strict 1
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 67.7 >= 65=1, 4h RSI 68.7 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +101.33% | $94,317,722.51 |
| NIUBI/USDT:USDT | +51.29% | $1,137,601.01 |
| TAG/USDT:USDT | +32.43% | $2,832,002.29 |
| ICNT/USDT:USDT | +13.56% | $1,751,578.88 |
| KORU/USDT:USDT | +9.50% | $1,914,254.28 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| LISTA/USDT:USDT | below_1h_threshold | +3.48% | +3.51% |
| VELVET/USDT:USDT | below_1h_threshold | +3.23% | +3.27% |
| SNXX/USDT:USDT | below_1h_threshold | +2.94% | +2.98% |
| KORU/USDT:USDT | below_1h_threshold | +2.78% | +2.82% |
| CRCLSTOCK/USDT:USDT | below_1h_threshold | +1.69% | +1.73% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
