# Decision Report

- generated_at: 2026-12-02T09:46:32.256892+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20223**

## 1. 今日の判断

- 結論: **MARKET SHORTは実行候補。直近EV +1.35% / filled 20/20。**
- 全期間 MARKET基準: n=20223, expectancy=+0.02%
- 直近20件 MARKET基準: n=20, expectancy=+1.35%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.35% | **+1.35%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | +1.35% | **+1.35%** |
| LIMIT_6PCT | 3/20 | 15.0% | +1.89% | **+0.28%** |
| LIMIT_5PCT | 9/20 | 45.0% | +0.40% | **+0.18%** |
| LIMIT_BB3S | 2/16 | 12.5% | +1.22% | **+0.15%** |
| LIMIT_FIB1272 | 6/20 | 30.0% | +0.26% | **+0.08%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 3/3 | 100.0% | +2.50% | **+2.50%** |
| LIMIT_9PCT_LONG | 4/20 | 20.0% | +2.82% | **+0.56%** |
| LIMIT_1PCT_LONG | 17/20 | 85.0% | +0.44% | **+0.38%** |
| LIMIT_2PCT_LONG | 15/20 | 75.0% | +0.43% | **+0.33%** |
| MARKET_LONG | 20/20 | 100.0% | +0.21% | **+0.21%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,152.88** / 初期 $100.00 (+2052.88%)
- 確定: 7926件 (Win 2279 / Loss 2565 / Flat 3082) / skip 8858件
- 成長率目線: 平均log +0.000387 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `MARKET` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: BLESS/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $2,152.88

## 4. Robust Adaptive DryRun ($100)

- 残高: **$465.38** / 初期 $100.00 (+365.38%)
- 確定: 5355件 (Win 1430 / Loss 1160 / Flat 2765) / skip 8279件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_5PCT` (selected_by_robust_growth_score) / robust_score +0.0306 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: BLESS/USDT:USDT `LIMIT_5PCT` EXPIRED account +0.00% 残高後 $465.38

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8381件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `MARKET` (selected_by_causal_log_growth) / causal_score +0.000453 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-12-02T09:46:15.891474+00:00 / 保存件数 288/288
- BTC: BEARISH 1h -0.66% price=59671.2
- Funnel: target 1099 → liquid 146 → pre 50 → checked 50 → surge 1 → strict 1
- Surge前reject: below_1h_threshold=49, below_relative_strength=0, invalid_ohlcv=0, errors=0
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| CLAUDIA/USDT:USDT | +111.73% | $3,162,821.64 |
| FIGHT/USDT:USDT | +91.06% | $26,328,735.79 |
| SI/USDT:USDT | +42.21% | $1,224,558.19 |
| EVAA/USDT:USDT | +19.66% | $139,246,579.41 |
| RARE/USDT:USDT | +17.48% | $1,396,472.66 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| VANA/USDT:USDT | below_1h_threshold | +3.99% | +4.64% |
| MONAD/USDT:USDT | below_1h_threshold | +2.23% | +2.89% |
| BTW/USDT:USDT | below_1h_threshold | +0.91% | +1.56% |
| ALUMINUM/USDT:USDT | below_1h_threshold | +0.69% | +1.35% |
| QTUM/USDT:USDT | below_1h_threshold | +0.61% | +1.27% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
