# SRE2M

Code, simulator and raw numbers for the paper

> A. Boukrara and S. Alamri, "Smart Reconstruction of Electromagnetic Maps for 6G Networks: A Propagation Model-Based Approach (SRE2M)," submitted, 2026.

SRE2M rebuilds a map of received signal strength (RSRP) from a few terminal reports. It fits a log-distance trend to the
reports (the propagation law) and applies ordinary kriging to the residuals.

## Download

Everything is in **`SRE2M.zip`**. Download and extract it: you get one folder, `SRE2M/`, with the code, the reference maps,
the figures and the raw numbers behind every table. Its own `README.md` explains how to run and reproduce the results.

```bash
unzip SRE2M.zip && cd SRE2M
pip install -r requirements.txt
python sre2m2.py refs/smooth.npy --out runs2/quick --rates 1 --masks 2 --scenario smooth --set small --workers 2
python recompute_metrics.py runs2/quick
```

## What is inside

* an open RSRP-map simulator (3GPP TR 38.901 urban macro, 4 km x 4 km, three 3-sector sites);
* SRE2M, its variants and ablations, and the baselines (ordinary kriging, IDW, KNN, random forest);
* scripts that produce every table and figure of Section IV of the paper (`run_all2.sh`, `make_report2.py`);
* per-run numbers (`results/raw`) and a check against PyKrige (kriging agrees to 3e-9 dB).

The maps are simulated, not field measurements.

## Main result (baseline scenario, 20 sampling masks, RMSE in dB)

| Sampling | SRE2M | Ordinary kriging | RMSE reduction |
|---|---|---|---|
| 0.25% | 8.14±0.29 | 9.67±1.04 | +15.8% |
| 0.5% | 7.57±0.24 | 8.19±0.43 | +7.6% |
| 1% | 6.99±0.12 | 7.34±0.16 | +4.8% |
| 5% | 4.86±0.09 | 4.89±0.09 | +0.6% |
| 10% | 3.80±0.07 | 3.78±0.07 | -0.5% |

Code license: MIT (see `LICENSE` inside the zip).
