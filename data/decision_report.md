# Decision Report

- generated_at: 2026-11-30T17:51:41.905912+00:00
- source: `data/experiments.json` + archive=True
- closed shadow trades: **20081**

## 1. 今日の判断

- 結論: **実行可能なMARKET SHORTは安全条件未達。LIMIT/LONGはシャドウで測り、実行側対応まではlive portfolioへ流さない。**
- 全期間 MARKET基準: n=20081, expectancy=+0.01%
- 直近20件 MARKET基準: n=20, expectancy=-2.08%
- live採用条件: `MARKET`のみ / EV >= +0.20% / filled >= 10

### 実行可能ランキング (現executorで正確に測れるもの)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| MARKET | 20/20 | 100.0% | -2.08% | **-2.08%** |

### シャドウ上位 SHORT (まだ実行に直結しない候補を含む)

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_6PCT | 10/20 | 50.0% | +4.43% | **+2.22%** |
| LIMIT_7PCT | 6/20 | 30.0% | +6.27% | **+1.88%** |
| LIMIT_8PCT | 3/20 | 15.0% | +8.00% | **+1.20%** |
| LIMIT_9PCT | 2/20 | 10.0% | +8.00% | **+0.80%** |
| LIMIT_5PCT | 11/20 | 55.0% | +1.43% | **+0.79%** |

### シャドウ上位 LONG

| strategy | filled/total | fill率 | avg PnL | 実質EV |
|---|---:|---:|---:|---:|
| LIMIT_BB3S_LONG | 4/5 | 80.0% | +4.08% | **+3.26%** |
| LIMIT_2PCT_LONG | 14/20 | 70.0% | +4.09% | **+2.86%** |
| LIMIT_ATR_LONG | 13/20 | 65.0% | +4.14% | **+2.69%** |
| LIMIT_1PCT_LONG | 17/20 | 85.0% | +3.11% | **+2.64%** |
| LIMIT_3PCT_LONG | 11/20 | 55.0% | +4.49% | **+2.47%** |

## 2. $100 Live Portfolio

- 残高: **$122.50** / 初期 $100.00 (+22.50%)
- 確定トレード: 295件 (TP 109 / SL 176 / EXP 10)
- 最新: ICNT/USDT:USDT TP_HIT PnL +8.00% 残高後 $122.50
- 最新戦略メタ: tier=S, direction=short, entry=MARKET

## 3. Safe Adaptive DryRun ($100)

- 残高: **$2,200.99** / 初期 $100.00 (+2100.99%)
- 確定: 7862件 (Win 2270 / Loss 2548 / Flat 3044) / skip 8780件
- 成長率目線: 平均log +0.000393 / 幾何平均 +0.039% per trade / maxDD +9.04%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_recent_avg_log_return) / risk 0.50% / daily stop 2.0% / DD stop 10.0%
- 最新: IDOL/USDT:USDT `LIMIT_4PCT_LONG` SL_HIT account -0.50% 残高後 $2,200.99

## 4. Robust Adaptive DryRun ($100)

- 残高: **$463.43** / 初期 $100.00 (+363.43%)
- 確定: 5342件 (Win 1424 / Loss 1160 / Flat 2758) / skip 8150件
- 成長率目線: 平均log +0.000287 / 幾何平均 +0.029% per trade / maxDD +4.29%
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_robust_growth_score) / robust_score +0.1718 / risk 0.35% / cost 0.15% / daily stop 1.5% / DD stop 8.0%
- 最新: FIGHT/USDT:USDT `LIMIT_6PCT` EXPIRED account +0.00% 残高後 $463.43

## 5. Causal Adaptive DryRun ($100)

- 残高: **$117.61** / 初期 $100.00 (+17.61%)
- 確定: 3310件 (Win 959 / Loss 1303 / Flat 1048) / pending 0件 / skip 8247件
- 検証方式: 検出時点より前にクローズ済みの結果だけで選択し、active中に戦略を固定
- 次の候補: `LIMIT_2PCT_LONG` (selected_by_causal_log_growth) / causal_score +0.000561 / risk 0.175% / cost 0.15% / batch最大 2件 / open risk上限 1.05% / DD stop 8.0%
- 最新: MARSCOIN/USDT:USDT `MARKET` EXPIRED account +0.03% 残高後 $117.61

## 6. Latest Market Context

- 更新: 2026-11-30T17:51:24.580245+00:00 / 保存件数 288/288
- BTC: STAGNANT 1h -0.09% price=58870.0
- Funnel: target 1096 → liquid 134 → pre 50 → checked 50 → surge 3 → strict 1
- Surge前reject: below_1h_threshold=47, below_relative_strength=0, invalid_ohlcv=0, errors=0
- Strict後reject: 4h RSI 91.6 >= 65=1, 4h RSI 89.0 >= 65=1
- データ欠損注意: open_interest_usd 0%, oi_change_pct 0%, long_short_ratio 0%

### 24h上昇上位

| symbol | 24h | volume |
|---|---:|---:|
| EVAA/USDT:USDT | +12.82% | $239,794,507.17 |
| RIVER/USDT:USDT | +12.23% | $2,779,477.34 |
| BLESS/USDT:USDT | +9.58% | $7,025,967.57 |
| FIGHT/USDT:USDT | +9.31% | $19,337,342.55 |
| TAG/USDT:USDT | +8.95% | $1,089,769.74 |

### Near Miss

| symbol | reason | 1h | RS |
|---|---|---:|---:|
| TAG/USDT:USDT | below_1h_threshold | +4.68% | +4.77% |
| O/USDT:USDT | below_1h_threshold | +4.46% | +4.56% |
| RE/USDT:USDT | below_1h_threshold | +3.88% | +3.97% |
| BLUR/USDT:USDT | below_1h_threshold | +3.60% | +3.69% |
| TRUMPOFFICIAL/USDT:USDT | below_1h_threshold | +2.65% | +2.74% |

## 7. 次に見るべき不足

- LIMIT戦略は期待値が高く出やすいので、実行するならpending注文/約定待ち/未約定失効をlive側で実装してから昇格。
- near miss銘柄の1h/4h後リターンを保存すると、閾値を5%固定にするべきか判断しやすい。
- funding/OI/long_short_ratioの欠損率が高い場合、取れない銘柄群を別扱いにする。
