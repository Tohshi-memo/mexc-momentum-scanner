# Decision Report

- generated_at: 2026-12-03T06:46:32.542564+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20293**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20293, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.20%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.20% | **+0.20%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 7/20 | 35.0% | +4.51% | **+1.58%** |
| LIMIT_FIB1272 | 7/20 | 35.0% | +3.92% | **+1.37%** |
| LIMIT_7PCT | 4/20 | 20.0% | +5.40% | **+1.08%** |
| LIMIT_2PCT | 20/20 | 100.0% | +1.02% | **+1.02%** |
| LIMIT_5PCT | 9/20 | 45.0% | +1.97% | **+0.89%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT_LONG | 12/20 | 60.0% | +3.14% | **+1.88%** |
| LIMIT_ATR_LONG | 13/20 | 65.0% | +2.64% | **+1.71%** |
| LIMIT_4PCT_LONG | 13/20 | 65.0% | +1.54% | **+1.00%** |
| LIMIT_3PCT_LONG | 14/20 | 70.0% | +1.09% | **+0.76%** |
| LIMIT_FIB1272_LONG | 7/20 | 35.0% | +1.79% | **+0.63%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,207.59** / 初期 $100.00 (+2107.59%)
- 確定: 7996件 (Win 2296 / Loss 2579 / Flat 3121) / skip 8858件
- 成長率目線: 平均log +0.000387 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_7PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AGT/USDT:USDT `LIMIT_4PCT_LONG` TP_HIT account +1.00% 残高後 $2,207.59

## 4. Robust Adaptive DryRun ($100)

- 残高: **$486.14** / 初期 $100.00 (+386.14%)
- 確定: 5424件 (Win 1448 / Loss 1164 / Flat 2812) / skip 8280件
- 成長率目線: 平均log +0.000292 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_6PCT` (selected_by_robust_growth_score) / robust_score +0.0717 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: AGT/USDT:USDT `LIMIT_6PCT` TP_HIT account +0.69% 残高後 $486.14

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8454件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000257 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-03T06:46:15.403705+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.81% price=57256.3
- Funnel: target 1103 → liquid 150 → pre 50 → checked 50 → surge 3 → strict 1
- Surge前reject: below_1h_threshold=46, below_relative_strength=1, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 71.5 >= 65=1, 4h RSI 68.6 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| STONK/USDT:USDT | +31.30% | $1,217,581.99 |
| RIVER/USDT:USDT | +28.71% | $31,359,480.39 |
| AGT/USDT:USDT | +25.49% | $1,848,437.53 |
| FIGHT/USDT:USDT | +21.50% | $19,064,686.05 |
| BILL/USDT:USDT | +17.18% | $1,304,778.59 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| STONK/USDT:USDT | below_relative_strength | +5.35% | +4.54% |
| USELESS/USDT:USDT | below_1h_threshold | +3.59% | +2.78% |
| XPT/USDT:USDT | below_1h_threshold | +1.94% | +1.13% |
| SILVER/USDT:USDT | below_1h_threshold | +1.70% | +0.89% |
| XPD/USDT:USDT | below_1h_threshold | +1.50% | +0.69% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
