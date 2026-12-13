# RF Network Analyzer — demo report

A drive-test log (TEMS / Nemo / Actix export, CSV or XLSX) goes in. A diagnosis comes out:
every sample graded against your own thresholds, grouped per cell, and each problem written
as **evidence → root cause → action**, the way a drive-test report should read.

This repo holds the output of the tool on a sample log, so you can judge the report before
buying anything:

- `demo-report.pdf` — the full report generated from `sample_data.csv` (2,100 samples, 6 cells)
- `sample_data.csv` — the exact log the report was generated from

## What the report contains

- Network KPIs: RSRP / SINR / RSRQ, throughput (DL/UL), PRB utilisation, CQI, RRC and ERAB
  setup success, drop rate, handover success
- RSRP distribution across the drive
- 17 case types: coverage, overshoot, interference, uplink, congestion, throughput, RRC/ERAB,
  drop rate, handover, neighbour, PCI, RSRQ, CQI/MIMO — each with the evidence that triggered it,
  the likely root cause, and the action to take

## Using the tool

```
python rf_analyzer.py --input sample_data.csv --out report
```

Python 3.9+, pandas and openpyxl. Runs offline. One-click launchers for Windows, macOS and Linux
are included, thresholds are editable in `thresholds.json`, and the README in the download is
bilingual (Arabic and English).

## The tool

RF Network Analyzer 1.1 — $19, single-user licence, instant download:

https://payhip.com/b/Rh3fd

Free sample (this report plus the log): https://payhip.com/b/GOa8g

Built by H&A Press.
