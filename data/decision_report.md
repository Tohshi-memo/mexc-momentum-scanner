# Decision Report

- generated_at: 2026-12-09T16:51:24.463384+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20802**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20802, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-0.96%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -0.96% | **-0.96%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 3/20 | 15.0% | +1.89% | **+0.28%** |
| LIMIT_5PCT | 5/20 | 25.0% | +0.95% | **+0.24%** |
| LIMIT_4PCT | 14/20 | 70.0% | +0.00% | **+0.00%** |
| LIMIT_FIB1272 | 6/20 | 30.0% | -0.68% | **-0.20%** |
| LIMIT_ATR | 16/20 | 80.0% | -0.39% | **-0.31%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_1PCT_LONG | 15/20 | 75.0% | +1.46% | **+1.10%** |
| LIMIT_2PCT_LONG | 10/20 | 50.0% | +1.48% | **+0.74%** |
| MARKET_LONG | 20/20 | 100.0% | +0.74% | **+0.74%** |
| LIMIT_4PCT_LONG | 8/20 | 40.0% | +0.56% | **+0.22%** |
| LIMIT_3PCT_LONG | 8/20 | 40.0% | +0.36% | **+0.15%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 305件 (TP 112 / SL 183 / EXP 10)
- 最新: MUSTOCK/USDT:USDT SL_HIT PnL -2.28% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,453.64** / 初期 $100.00 (+2353.64%)
- 確定: 8292件 (Win 2361 / Loss 2658 / Flat 3273) / skip 9071件
- 成長率目線: 平均log +0.000386 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_5PCT` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: MSTU/USDT:USDT `MARKET` SL_HIT account -0.50% 残高後 $2,453.64

## 4. Robust Adaptive DryRun ($100)

- 残高: **$538.08** / 初期 $100.00 (+438.08%)
- 確定: 5719件 (Win 1517 / Loss 1204 / Flat 2998) / skip 8494件
- 成長率目線: 平均log +0.000294 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0091 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: EDEN/USDT:USDT `LIMIT_FIB1272` EXPIRED account +0.00% 残高後 $538.08

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8969件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_9PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000111 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-09T16:51:13.917024+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.64% price=50874.6
- Funnel: target 1110 → liquid 137 → pre 50 → checked 50 → surge 2 → strict 1
- Surge前reject: below_1h_threshold=47, below_relative_strength=1, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 89.8 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| ALLO/USDT:USDT | +10.59% | $1,475,825.16 |
| BTW/USDT:USDT | +7.34% | $8,857,051.34 |
| POWER/USDT:USDT | +5.34% | $4,666,578.39 |
| KAT/USDT:USDT | +2.35% | $1,126,392.95 |
| FIGHT/USDT:USDT | +2.24% | $5,017,663.15 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| POWER/USDT:USDT | below_relative_strength | +5.02% | +4.39% |
| CBRSSTOCK/USDT:USDT | below_1h_threshold | +3.91% | +3.27% |
| MUU/USDT:USDT | below_1h_threshold | +3.85% | +3.21% |
| KAT/USDT:USDT | below_1h_threshold | +2.48% | +1.84% |
| AMDSTOCK/USDT:USDT | below_1h_threshold | +2.36% | +1.72% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
