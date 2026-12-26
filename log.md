# Build & reading log

Automated build entries are appended below by `build.py`. Narrative milestones are
hand-written.

---

## 2026-06-05 — Initial build (M1–M9)

Built module-by-module, testing each gate before wiring the next (per spec §8):

- **config.yaml** — 5 buckets, asymmetric weights (external/currency 0.25), 22 indicators
  with `direction` + anchors, derived formulas, trip-wires, bands.
- **fetch_market.py** — keyless Yahoo chart endpoint + stooq fallback, cached. *Gate passed:*
  Nifty/BankNifty/VIX/USDINR/Brent all pull. Smallcap `^CNXSC` is dead (1 pt) → switched the
  froth ratio to **Nifty Midcap `^NSMIDCP` / Nifty 50**.
- **normalize.py** — percentile + anchor + derived scoring, market transforms (12m move,
  Brent×INR, midcap ratio), directionality audit. *Gate passed:* audit clean; all four
  spec-named signs (rupee↑, reserves↓, FII out, SIP↓) read as more stress.
- **scoring.py / build.py** — buckets, breadth, breadth-adjusted composite, confidence margin,
  verdict (stance + trip-wires + bull-case defeaters), writes data.json.
- **backtest.py** — point-in-time 2005–2021. **2013 taper tantrum: external/currency peaks ~93,
  composite ~76 (acute) → PASS** (the make-or-break). COVID correctly not predicted (~22).
  GFC 2008 hits ~99 when the crisis erupted; NBFC 2018 hits ~64 (watch). 2017 froth elevated.
- **Calibration:** kept `floor 0.50` (sweep showed raising it only inflates benign months);
  set bands 50/58/65/75 to match real event levels; tuned USD/INR trip-wire 90→100 (spot ~96
  already past 90). Noted: currency stress is coincident, not 12m-leading.
- **index.html** — static reader; posture/action split, bucket bars, trip-wire checklist,
  defeaters, full indicator table with method/source badges. Data contract verified.
- **deploy.yml** — daily cron + manual + push; builds and deploys output/ to Pages.

First live reading (calm-macro mid-2026): composite **29.6 (NO CRISIS SIGNAL)**, raw 48.2,
breadth 0.23 — elevated valuation/external/froth buckets but discounted because the stress is
concentrated (midcap ratio 99.6, Brent-INR 98.5, USD/INR 12m 89.6) rather than broad. 0/7
trip-wires. The breadth discount is doing exactly its job.

---

### Automated build log

### 2026-06-05 06:21
- composite (posture) **29.6** +/-7.0 | raw 48.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=61.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=55.8
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-06-05 07:29
- composite (posture) **29.6** +/-7.0 | raw 48.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=61.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=55.8
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-06-14 18:06
- composite (posture) **29.2** +/-6.9 | raw 47.6 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=60.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.5
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-06-15 15:36
- composite (posture) **28.7** +/-6.9 | raw 46.8 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.6
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-06-15 15:42
- composite (posture) **28.7** +/-6.9 | raw 46.8 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.6
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90)


### 2026-07-15 07:19
- composite (posture) **26.6** +/-7.7 | raw 44.7 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=35.7
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (82)

### 2026-07-15 02:55
- composite (posture) **26.6** +/-7.7 | raw 44.7 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=35.7
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (82)

### 2026-07-15 12:11
- composite (posture) **26.5** +/-7.7 | raw 44.5 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=34.5
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (82)

### 2026-07-16 12:16
- composite (posture) **26.3** +/-10.1 | raw 44.2 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=33.5
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (79)

### 2026-07-17 12:04
- composite (posture) **26.4** +/-12.5 | raw 44.3 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=34.2
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (79)

### 2026-07-18 11:49
- composite (posture) **26.4** +/-14.9 | raw 44.4 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=34.2
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (79)

### 2026-07-19 11:51
- composite (posture) **26.4** +/-17.3 | raw 44.3 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=34.2
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (79)

### 2026-07-20 13:01
- composite (posture) **26.4** +/-19.7 | raw 44.3 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=33.7
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (80)

### 2026-07-21 12:20
- composite (posture) **26.3** +/-22.1 | raw 44.2 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=32.8
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (79)

### 2026-07-22 12:23
- composite (posture) **26.4** +/-22.7 | raw 44.4 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=34.5
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (80)

### 2026-07-23 12:20
- composite (posture) **26.6** +/-22.7 | raw 44.6 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=35.0
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (81)

### 2026-07-24 12:15
- composite (posture) **26.7** +/-22.6 | raw 44.8 | breadth 0.19 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=36.4
- trip-wires: 0/7 | live 21/22
- highest stress: Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90), USD/INR 12-month % move (80)

### 2026-07-25 11:59
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-07-26 11:58
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-07-27 13:35
- composite (posture) **28.6** +/-21.9 | raw 46.7 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=49.6
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-07-28 12:50
- composite (posture) **28.6** +/-21.9 | raw 46.6 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=49.4
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-07-29 12:57
- composite (posture) **28.4** +/-21.9 | raw 46.3 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=47.8
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (97), Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-07-30 12:26
- composite (posture) **28.4** +/-21.9 | raw 46.3 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.1
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (97), Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-07-31 12:51
- composite (posture) **28.4** +/-21.9 | raw 46.3 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-01 11:58
- composite (posture) **28.4** +/-21.9 | raw 46.3 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-02 11:57
- composite (posture) **28.4** +/-21.9 | raw 46.3 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-03 13:35
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.1
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-04 12:55
- composite (posture) **28.3** +/-21.8 | raw 46.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.5
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-05 12:49
- composite (posture) **27.2** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.5
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-06 12:53
- composite (posture) **27.3** +/-21.8 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=49.0
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-07 11:40
- composite (posture) **27.3** +/-21.8 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.6
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-08 11:22
- composite (posture) **27.3** +/-21.8 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.5
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-09 11:23
- composite (posture) **27.3** +/-21.9 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.5
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-10 11:42
- composite (posture) **27.3** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-11 11:39
- composite (posture) **28.4** +/-21.9 | raw 46.3 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-12 11:42
- composite (posture) **27.3** +/-21.9 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-13 11:41
- composite (posture) **28.4** +/-21.9 | raw 46.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-14 11:39
- composite (posture) **28.4** +/-21.9 | raw 46.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-15 11:13
- composite (posture) **28.4** +/-21.9 | raw 46.3 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-16 11:14
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-17 11:19
- composite (posture) **27.3** +/-21.8 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-18 11:19
- composite (posture) **27.3** +/-21.9 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-19 11:19
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-20 11:20
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-21 11:19
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-22 11:15
- composite (posture) **27.3** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-23 11:15
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-24 11:21
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-25 11:21
- composite (posture) **27.3** +/-21.8 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-26 11:23
- composite (posture) **27.2** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-27 20:52
- composite (posture) **27.3** +/-21.9 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-28 21:18
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-29 15:24
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-30 15:08
- composite (posture) **27.2** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-08-31 17:47
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-01 15:21
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-02 14:53
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-03 14:50
- composite (posture) **27.2** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-04 14:41
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.1
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-05 13:38
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.1
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-06 13:53
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.1
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-07 16:14
- composite (posture) **27.2** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-08 14:50
- composite (posture) **27.3** +/-21.8 | raw 46.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-09 14:58
- composite (posture) **27.3** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-10 14:43
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-11 14:47
- composite (posture) **27.4** +/-21.9 | raw 46.4 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-12 13:49
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-13 14:46
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-14 16:44
- composite (posture) **27.4** +/-21.9 | raw 46.4 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-15 15:23
- composite (posture) **28.7** +/-21.9 | raw 46.8 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=50.9
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-16 15:16
- composite (posture) **28.7** +/-21.9 | raw 46.7 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=50.4
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-17 15:24
- composite (posture) **28.5** +/-21.9 | raw 46.5 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-18 14:44
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-19 14:06
- composite (posture) **28.5** +/-21.9 | raw 46.4 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-20 14:25
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-21 16:44
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-22 15:20
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-23 15:15
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-24 15:40
- composite (posture) **28.6** +/-21.9 | raw 46.6 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=49.6
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-25 15:42
- composite (posture) **27.4** +/-21.9 | raw 46.4 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.6
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-26 14:49
- composite (posture) **27.4** +/-21.9 | raw 46.4 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.6
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-27 15:29
- composite (posture) **27.4** +/-21.9 | raw 46.4 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.6
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-28 18:20
- composite (posture) **28.8** +/-21.9 | raw 46.9 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.4
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-29 16:43
- composite (posture) **28.7** +/-21.9 | raw 46.8 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=50.8
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-09-30 16:37
- composite (posture) **27.6** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.2
- trip-wires: 0/7 | live 22/22
- highest stress: Midcap / largecap index ratio (100), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-01 17:15
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.9
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-02 16:27
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.8
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-03 15:01
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.8
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-04 15:36
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.8
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-06 17:00
- composite (posture) **28.8** +/-21.9 | raw 47.0 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.2
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-07 17:37
- composite (posture) **28.9** +/-21.9 | raw 47.1 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.7
- trip-wires: 1/7 | live 22/22
- highest stress: Midcap / largecap index ratio (99), Brent crude, INR-adjusted (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-08 17:40
- composite (posture) **29.1** +/-21.9 | raw 47.5 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.3
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-09 17:16
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.6
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-10 16:04
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.6
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-11 16:29
- composite (posture) **29.0** +/-21.9 | raw 47.2 | breadth 0.23 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=59.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.6
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (98), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-12 20:04
- composite (posture) **27.9** +/-21.9 | raw 47.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.4
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-13 17:53
- composite (posture) **27.7** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-14 15:40
- composite (posture) **27.8** +/-21.9 | raw 47.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.1
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (99), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-15 15:27
- composite (posture) **27.6** +/-21.9 | raw 46.7 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (96), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-16 15:06
- composite (posture) **27.6** +/-21.9 | raw 46.6 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=58.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.1
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-17 14:00
- composite (posture) **27.5** +/-21.9 | raw 46.5 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.1
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-18 14:13
- composite (posture) **27.4** +/-21.9 | raw 46.4 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.1
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-19 17:17
- composite (posture) **27.6** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.1
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-20 15:31
- composite (posture) **27.6** +/-21.9 | raw 46.7 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.1
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (97), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-21 15:47
- composite (posture) **27.6** +/-21.9 | raw 46.7 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=56.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-22 15:45
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.5
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-23 15:36
- composite (posture) **27.9** +/-21.9 | raw 47.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-24 14:11
- composite (posture) **27.9** +/-21.9 | raw 47.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-25 14:42
- composite (posture) **27.9** +/-21.9 | raw 47.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-26 17:05
- composite (posture) **28.0** +/-21.9 | raw 47.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.9
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-27 16:08
- composite (posture) **27.9** +/-21.9 | raw 47.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=55.7
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-28 16:56
- composite (posture) **27.8** +/-21.9 | raw 47.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=55.4
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-29 17:15
- composite (posture) **27.7** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.2
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-30 16:55
- composite (posture) **27.6** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.4
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-10-31 15:55
- composite (posture) **27.6** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.4
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-01 16:58
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.5
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-02 20:36
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=57.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.0
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (99), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-03 18:11
- composite (posture) **27.6** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=56.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.1
- trip-wires: 1/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (98), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-04 18:22
- composite (posture) **27.5** +/-21.9 | raw 46.6 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=56.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.4
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (97), Midcap / largecap index ratio (95), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-05 18:27
- composite (posture) **27.5** +/-21.9 | raw 46.6 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=56.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (98), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-06 17:46
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=55.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (98), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-07 16:42
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=55.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (98), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-08 16:53
- composite (posture) **27.9** +/-21.9 | raw 47.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=55.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=59.0
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (98), Midcap / largecap index ratio (93), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-09 21:15
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=55.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=57.2
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (97), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-10 18:24
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=55.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=57.2
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-11 18:17
- composite (posture) **27.7** +/-21.9 | raw 46.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=55.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=57.5
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (97), Midcap / largecap index ratio (94), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-12 18:39
- composite (posture) **27.6** +/-21.9 | raw 46.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=55.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=55.6
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (97), Midcap / largecap index ratio (93), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-13 18:19
- composite (posture) **27.5** +/-21.9 | raw 46.5 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=56.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (97), Midcap / largecap index ratio (93), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-14 16:48
- composite (posture) **27.5** +/-21.9 | raw 46.5 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=56.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (97), Midcap / largecap index ratio (93), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-15 17:31
- composite (posture) **27.5** +/-21.9 | raw 46.5 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=56.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (97), Midcap / largecap index ratio (93), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-16 20:46
- composite (posture) **27.3** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=54.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=53.2
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (96), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-17 19:30
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=54.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.9
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (96), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-18 19:12
- composite (posture) **27.1** +/-21.8 | raw 45.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.8
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-19 19:17
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.1
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-20 18:56
- composite (posture) **27.3** +/-21.9 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-21 17:50
- composite (posture) **27.3** +/-21.9 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-22 18:10
- composite (posture) **27.3** +/-21.9 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-23 22:23
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=57.1
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-24 20:57
- composite (posture) **27.4** +/-21.9 | raw 46.3 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=57.1
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-25 20:20
- composite (posture) **27.2** +/-21.9 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=56.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Earnings yield - 10Y G-sec (pp) (90), Midcap / largecap index ratio (89)

### 2026-11-26 19:56
- composite (posture) **27.1** +/-21.8 | raw 45.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.9
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90), Midcap / largecap index ratio (89)

### 2026-11-27 19:45
- composite (posture) **27.2** +/-21.8 | raw 46.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.9
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-28 18:37
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.8
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-29 18:58
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.8
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-11-30 23:52
- composite (posture) **27.1** +/-21.8 | raw 45.8 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.9
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-02 08:24
- composite (posture) **27.2** +/-21.8 | raw 46.0 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.9 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=54.1
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (96), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-03 13:03
- composite (posture) **27.0** +/-21.8 | raw 45.7 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-04 19:32
- composite (posture) **26.9** +/-21.8 | raw 45.6 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.3 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.0
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-05 19:01
- composite (posture) **27.0** +/-21.8 | raw 45.6 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.0
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-06 18:59
- composite (posture) **27.0** +/-21.8 | raw 45.6 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.0
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-08 00:15
- composite (posture) **26.9** +/-21.8 | raw 45.5 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.9
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-08 22:10
- composite (posture) **26.7** +/-21.8 | raw 45.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=50.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-10 01:13
- composite (posture) **26.7** +/-21.8 | raw 45.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=50.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-11 04:02
- composite (posture) **26.9** +/-21.8 | raw 45.5 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=53.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=52.1
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-12 03:54
- composite (posture) **26.7** +/-21.8 | raw 45.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.5
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (92), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-13 02:30
- composite (posture) **26.7** +/-21.8 | raw 45.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.5
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (92), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-14 02:17
- composite (posture) **26.7** +/-21.8 | raw 45.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.5
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (92), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-15 08:11
- composite (posture) **26.6** +/-21.8 | raw 44.9 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=51.7 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=50.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (93), Earnings yield - 10Y G-sec (pp) (90), Midcap / largecap index ratio (89)

### 2026-12-16 04:54
- composite (posture) **26.6** +/-21.8 | raw 45.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=51.8 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.2
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (92), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-16 20:07
- composite (posture) **26.7** +/-21.8 | raw 45.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=52.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=51.1
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (93), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-17 17:01
- composite (posture) **26.2** +/-21.7 | raw 44.4 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=49.5 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=50.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-18 16:34
- composite (posture) **26.1** +/-21.7 | raw 44.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=49.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-19 15:39
- composite (posture) **26.1** +/-21.7 | raw 44.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=49.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-20 15:55
- composite (posture) **26.1** +/-21.7 | raw 44.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=49.4 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.7
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-21 20:00
- composite (posture) **26.1** +/-21.7 | raw 44.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=49.6 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.8
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Earnings yield - 10Y G-sec (pp) (90), Midcap / largecap index ratio (89)

### 2026-12-22 17:48
- composite (posture) **26.1** +/-21.7 | raw 44.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=50.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (95), Earnings yield - 10Y G-sec (pp) (90), Midcap / largecap index ratio (89)

### 2026-12-23 17:41
- composite (posture) **26.1** +/-21.7 | raw 44.2 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=50.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=48.2
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-24 17:30
- composite (posture) **26.0** +/-21.7 | raw 44.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=50.0 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=47.4
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (91), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-25 17:28
- composite (posture) **26.1** +/-21.7 | raw 44.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=50.2 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=47.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (94), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)

### 2026-12-26 16:44
- composite (posture) **26.0** +/-21.7 | raw 44.1 | breadth 0.18 | NO CRISIS SIGNAL
- buckets: valuation=56.7 / external_currency=50.1 / macro_stress=15.6 / domestic_flows=47.8 / sentiment_froth=47.3
- trip-wires: 0/7 | live 22/22
- highest stress: Brent crude, INR-adjusted (93), Midcap / largecap index ratio (90), Earnings yield - 10Y G-sec (pp) (90)
