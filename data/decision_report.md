# Decision Report

- generated_at: 2026-12-07T09:26:35.683694+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20620**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20620, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+0.20%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +0.20% | **+0.20%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT | 18/20 | 90.0% | +2.23% | **+2.01%** |
| LIMIT_4PCT | 13/20 | 65.0% | +3.08% | **+2.00%** |
| LIMIT_2PCT | 16/20 | 80.0% | +1.89% | **+1.51%** |
| LIMIT_3PCT | 14/20 | 70.0% | +1.80% | **+1.26%** |
| LIMIT_6PCT | 4/20 | 20.0% | +3.42% | **+0.68%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_8PCT_LONG | 10/20 | 50.0% | +2.40% | **+1.20%** |
| LIMIT_7PCT_LONG | 12/20 | 60.0% | +1.97% | **+1.18%** |
| LIMIT_ATR_LONG | 14/20 | 70.0% | +1.55% | **+1.08%** |
| LIMIT_9PCT_LONG | 5/20 | 25.0% | +4.22% | **+1.05%** |
| LIMIT_10PCT_LONG | 4/20 | 20.0% | +3.56% | **+0.71%** |

## 2. $100 Live Portfolio

- 残高: **$122.62** / 初期 $100.00 (+22.62%)
- 確定トレード: 300件 (TP 111 / SL 179 / EXP 10)
- 最新: EVAA/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.62
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,444.37** / 初期 $100.00 (+2344.37%)
- 確定: 8176件 (Win 2338 / Loss 2615 / Flat 3223) / skip 9005件
- 成長率目線: 平均log +0.000391 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_8PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: AVAAI/USDT:USDT `LIMIT_8PCT_LONG` SL_HIT account -0.50% 残高後 $2,444.37

## 4. Robust Adaptive DryRun ($100)

- 残高: **$535.56** / 初期 $100.00 (+435.56%)
- 確定: 5691件 (Win 1510 / Loss 1194 / Flat 2987) / skip 8340件
- 成長率目線: 平均log +0.000295 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_1PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.0383 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: POWER/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $535.56

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8783件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_7PCT` (selected_by_causal_log_growth) / causal_score +0.000156 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-07T09:26:18.638007+00:00 / 保存件数 288/288
- BTC: BULLISH 1h -0.25% price=48419.4
- Funnel: target 1107 → liquid 124 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=48, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 81.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| AZTEC/USDT:USDT | +68.68% | $1,225,374.43 |
| POWER/USDT:USDT | +33.90% | $13,309,914.84 |
| ZETA/USDT:USDT | +22.24% | $1,140,914.53 |
| ICNT/USDT:USDT | +19.64% | $2,481,644.22 |
| MUBARAK/USDT:USDT | +15.85% | $4,562,644.12 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| RIVER/USDT:USDT | below_1h_threshold | +2.24% | +2.49% |
| MSTRSTOCK/USDT:USDT | below_1h_threshold | +2.07% | +2.32% |
| CKB/USDT:USDT | below_1h_threshold | +1.99% | +2.24% |
| PIEVERSE/USDT:USDT | below_1h_threshold | +1.54% | +1.80% |
| CRCLSTOCK/USDT:USDT | below_1h_threshold | +1.29% | +1.54% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
