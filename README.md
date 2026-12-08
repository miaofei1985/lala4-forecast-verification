# LALA4 Airport Temperature Forecast Verification — 2026

How good are airport weather forecasts, really? This repo publishes the
30-day verification numbers behind [lala4.com](https://lala4.com), an
airport weather platform covering 47 airports. Every figure here is a
straight count of forecast vs. official observation — no modelling on top,
no cherry-picking.

## The headline numbers

- **Period:** 2026-11-07 to 2026-12-06 (30 days)
- **Airports with 30-day stats:** 43 of 47
- **Total comparisons:** 31,404 hourly forecast-vs-METAR checks
- **Mean share of forecasts within ±1°C of the METAR observation:** 63.0%
  (median across airports: 63.4%)
- **Mean absolute error (MAE):** 0.95°C
- **25 of 43 airports** had an MAE under 1.0°C
- **12 airports** scored 70% or better within ±1°C; **5 airports** scored
  under 50%

## Best and worst

| Airport | Within ±1°C | MAE | n |
| --- | --- | --- | --- |
| EFHK Helsinki | 85.6% | 0.56°C | 857 |
| UUWW Moscow Vnukovo | 81.3% | 0.62°C | 1,204 |
| EGLC London City | 79.0% | 0.63°C | 862 |
| EGLL London Heathrow | 76.8% | 0.66°C | 846 |
| MPMG Panama City Albrook | 76.6% | 0.73°C | 428 |
| ... | | | |
| KAUS Austin | 47.3% | 1.29°C | 774 |
| ZUUU Chengdu Shuangliu | 47.0% | 1.23°C | 719 |
| KLGA New York LaGuardia | 46.1% | 1.46°C | 791 |
| KBKF Buckley AFB | 45.5% | 1.39°C | 715 |
| ZBAA Beijing Capital | 39.6% | 1.58°C | 825 |

The full per-airport table is in
[`forecast-verification-2026.csv`](forecast-verification-2026.csv) (same
data as JSON in
[`forecast-verification-2026.json`](forecast-verification-2026.json)).

## How the numbers were produced

LALA4 forecasts airport temperature as the median of a 10-model ensemble,
corrected against runway and recent-observation data where available. For
verification, each hourly forecast is compared against the official METAR
observation for the same hour at the same airport. Two metrics are reported
per airport:

- **MAE** — mean absolute error in °C.
- **% within ±1°C** — the share of hourly comparisons where the forecast
  landed within one degree of the observed temperature.

See the full methodology at
[https://lala4.com/en/methodology](https://lala4.com/en/methodology).

## What this dataset is — and isn't

- **Summary-level data only.** This repo contains one row per airport:
  sample count, MAE, and % within ±1°C. No per-hour raw forecast or
  observation records are published here.
- **Four airports have no 30-day stats in this release:** RJTT (Tokyo
  Haneda), RKPK (Busan Gimhae), ZHCC (Zhengzhou), ZSJN (Jinan). Their rows
  are present with empty values rather than dropped, so the gap is visible.
- **Sample sizes vary.** Most airports have 700–900 comparisons; UUWW
  (Moscow Vnukovo) has the most at 1,204, while a few (RPLL Manila, ZSQD
  Qingdao, ZHHH Wuhan, ZUCK Chongqing, OEJN Jeddah) have around 390–430,
  so their percentages carry wider uncertainty.
- **One bad month doesn't make a bad model — and one good month doesn't
  make a good one.** These are 30 winter days. Verification is re-run
  regularly and this repo will be updated with later periods.

## The honest caveat: Beijing (ZBAA)

ZBAA Beijing Capital is the worst performer in this release at 39.6%
within ±1°C (MAE 1.58°C). Two things explain most of it, and neither is
hidden:

1. **Late-November cold fronts** hit northern China hard during this
   period, and sharp frontal passages are exactly where temperature
   forecasts miss by the most.
2. **The runway temperature feed for Chinese airports has been paused
   since 2026-08-09.** LALA4's runway correction — which adjusts the
   ensemble median using runway-side sensor readings — is not running for
   ZBAA, so Beijing is verified on the uncorrected ensemble. Domestic
   Chinese airports in this release are scored against METAR only; no
   "live runway temperature" is claimed for them.

## Files

- `forecast-verification-2026.csv` — one row per airport (47 rows)
- `forecast-verification-2026.json` — same data plus period, method and
  totals metadata
- `README.md` — this file
- `LICENSE` — MIT

## Source

Live forecasts and per-airport pages: [https://lala4.com](https://lala4.com)

Methodology:
[https://lala4.com/en/methodology](https://lala4.com/en/methodology)

## License

MIT — see [LICENSE](LICENSE). Use the numbers, cite the source.
