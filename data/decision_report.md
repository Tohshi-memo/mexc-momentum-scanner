# Decision Report

- generated_at: 2026-12-04T00:31:25.041361+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20392**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20392, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=-1.37%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.37% | **-1.37%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_5PCT | 9/20 | 45.0% | +2.26% | **+1.02%** |
| LIMIT_2PCT | 19/20 | 95.0% | +0.90% | **+0.85%** |
| LIMIT_9PCT | 3/20 | 15.0% | +4.18% | **+0.63%** |
| LIMIT_ATR | 9/20 | 45.0% | +1.30% | **+0.59%** |
| LIMIT_10PCT | 2/20 | 10.0% | +2.28% | **+0.23%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_3PCT_LONG | 11/20 | 55.0% | +2.63% | **+1.45%** |
| LIMIT_5PCT_LONG | 8/20 | 40.0% | +2.97% | **+1.19%** |
| LIMIT_2PCT_LONG | 13/20 | 65.0% | +1.37% | **+0.89%** |
| LIMIT_4PCT_LONG | 9/20 | 45.0% | +1.76% | **+0.79%** |
| MARKET_LONG | 20/20 | 100.0% | +0.58% | **+0.58%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,485.92** / 初期 $100.00 (+2385.92%)
- 確定: 8095件 (Win 2322 / Loss 2599 / Flat 3174) / skip 8858件
- 成長率目線: 平均log +0.000397 / 幾何平均 +0.040% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: GPROSTOCK/USDT:USDT `LIMIT_7PCT` SL_HIT account -0.50% 残高後 $2,485.92

## 4. Robust Adaptive DryRun ($100)

- 残高: **$484.42** / 初期 $100.00 (+384.42%)
- 確定: 5510件 (Win 1464 / Loss 1171 / Flat 2875) / skip 8293件
- 成長率目線: 平均log +0.000286 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0645 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: GPROSTOCK/USDT:USDT `LIMIT_6PCT` SL_HIT account -0.35% 残高後 $484.42

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8551件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_5PCT` (selected_by_causal_log_growth) / causal_score +0.000253 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-04T00:31:11.401470+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +0.78% price=53247.7
- Funnel: target 1108 → liquid 162 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 76.4 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +99.98% | $248,062,657.79 |
| GPROSTOCK/USDT:USDT | +23.52% | $2,424,667.26 |
| SNXX/USDT:USDT | +14.54% | $60,867,072.86 |
| BLESS/USDT:USDT | +10.81% | $7,239,590.68 |
| AGT/USDT:USDT | +8.53% | $3,151,314.43 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| AGT/USDT:USDT | below_1h_threshold | +1.89% | +1.11% |
| ANTHROPIC/USDT:USDT | below_1h_threshold | +1.64% | +0.85% |
| OPENAI/USDT:USDT | below_1h_threshold | +1.36% | +0.58% |
| JUP/USDT:USDT | below_1h_threshold | +1.35% | +0.56% |
| PONS/USDT:USDT | below_1h_threshold | +1.28% | +0.50% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
