# Decision Report

- generated_at: 2026-11-30T21:46:34.893992+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20093**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20093, expectancy=+0.01%
- 直近20件 MARKET基準: n=20, expectancy=-1.60%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -1.60% | **-1.60%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_4PCT | 13/20 | 65.0% | +0.66% | **+0.43%** |
| LIMIT_5PCT | 8/20 | 40.0% | +1.02% | **+0.41%** |
| LIMIT_6PCT | 4/20 | 20.0% | +2.02% | **+0.40%** |
| LIMIT_FIB1618 | 3/20 | 15.0% | +0.16% | **+0.02%** |
| LIMIT_FIB1272 | 10/20 | 50.0% | -0.10% | **-0.05%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_ATR_LONG | 13/20 | 65.0% | +4.31% | **+2.80%** |
| LIMIT_BB3S_LONG | 3/4 | 75.0% | +2.85% | **+2.14%** |
| LIMIT_2PCT_LONG | 12/20 | 60.0% | +3.07% | **+1.84%** |
| LIMIT_1PCT_LONG | 15/20 | 75.0% | +2.14% | **+1.60%** |
| LIMIT_3PCT_LONG | 10/20 | 50.0% | +3.16% | **+1.58%** |

## 2. $100 Live Portfolio

- 残高: **$122.37** / 初期 $100.00 (+22.37%)
- 確定トレード: 296件 (TP 109 / SL 177 / EXP 10)
- 最新: BLESS/USDT:USDT SL_HIT PnL -4.00% 残高後 $122.37
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,189.99** / 初期 $100.00 (+2089.99%)
- 確定: 7863件 (Win 2270 / Loss 2549 / Flat 3044) / skip 8791件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_ATR_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: EVAA/USDT:USDT `LIMIT_3PCT_LONG` SL_HIT account -0.50% 残高後 $2,189.99

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5342件 (Win 1424 / Loss 1160 / Flat 2758) / skip 8162件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.1668 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8254件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000520 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T21:46:20.300673+00:00 / 保存件数 288/288
- BTC: BULLISH 1h +1.02% price=58878.2
- Funnel: target 1096 → liquid 137 → pre 50 → checked 50 → surge 1 → strict 0
- Surge前reject: below_1h_threshold=48, below_relative_strength=1, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 84.5 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| RIVER/USDT:USDT | +29.16% | $5,131,950.54 |
| O/USDT:USDT | +21.07% | $1,191,438.48 |
| EVAA/USDT:USDT | +9.24% | $256,266,537.39 |
| AKE/USDT:USDT | +7.66% | $4,065,878.26 |
| TRUMPOFFICIAL/USDT:USDT | +6.97% | $8,460,026.64 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| O/USDT:USDT | below_relative_strength | +5.57% | +4.55% |
| ANTHROPIC/USDT:USDT | below_1h_threshold | +3.75% | +2.73% |
| AKE/USDT:USDT | below_1h_threshold | +2.31% | +1.30% |
| NVDL/USDT:USDT | below_1h_threshold | +2.17% | +1.15% |
| CBRSSTOCK/USDT:USDT | below_1h_threshold | +1.72% | +0.70% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
