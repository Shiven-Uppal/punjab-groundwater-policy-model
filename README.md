# Punjab Groundwater Policy Model — Supplementary Materials

Supporting materials for *Strategic Groundwater Extraction and Electricity Saving Incentives in Moga, Punjab: A publicly calibrated dynamic game of crop choice, pumping, and policy feasibility*.

## Included materials

- `data/`: public-source inputs and clean supplementary district tables;
- `figures/`: the figures used in the manuscript, including the four-district comparison (Figure 8);
- `src/`: the transparent finite-horizon dynamic-game implementation and the Figure 8 reproduction script;
- `SOURCES.md`: primary-source links and a concise account of how each Moga input is used.

## Scope and interpretation

This repository deliberately **does not include the paper PDF**. It is a reproducibility companion, not a substitute for the manuscript.

The model is a district-level, publicly calibrated structural exercise. Reward rates are tested model thresholds under stated assumptions, not recommended government payments or causal estimates. Hoshiarpur is included in the cross-district water-accounting tables but is not used to estimate a precise reward rate, because public aggregate data do not credibly recover its observed crop mix.

## Reproducing Figure 8

```bash
python3 src/make_figure8.py
```

The script writes `figure_8_four_districts.png` in its working directory. The values used for that figure are available in `data/cross_district_summary.csv`.

## Data provenance

The data are transcribed or derived from publicly available sources:

- Central Ground Water Board, *National Compilation on Dynamic Ground Water Resources of India, 2023*;
- Ministry of Agriculture and Farmers Welfare, Area–Production–Yield data for 2022–23;
- Agricultural Census 2015–16 district holding-size tables.

See `SOURCES.md` for source links and model-use notes. Values labelled as residual, reference, or sensitivity parameters are not direct farm-meter observations.

## Repository structure

| Path | Contents |
|---|---|
| `data/cross_district_summary.csv` | Inputs and analytical comparison for Moga, Ludhiana, Bathinda, and Hoshiarpur |
| `data/transition_burden.csv` | The fixed-area, two-crop transition calculation reported in Table 12 |
| `data/moga_*` | Moga public data and calibration inputs |
| `figures/` | Manuscript figures; Figure 4 reuses the Figure 1 overdraft graphic |
| `src/` | Model and figure-generation code |

