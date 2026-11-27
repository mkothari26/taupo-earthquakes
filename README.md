# Earthquake activity beneath Taupō volcano, 2015–2026

Analysis of 17,565 earthquakes from the GeoNet catalogue beneath and around Taupō volcano, New Zealand, with a focus on the 2022–23 volcanic unrest.

## Question

How has earthquake activity beneath Taupō changed from 2015 to 2026, and how did the 2022–23 unrest differ from other periods?

## Main findings

- 11,311 shallow (under 20 km) crustal earthquakes, separated from 6,254 deep subduction earthquakes.
- Three main episodes: the 2017 Tūrangi tectonic swarm, mid-2019 activity, and the 2022–23 volcanic unrest.
- The unrest began in May 2022, reached depths of about 18 km, and peaked with the M5.7 earthquake of 30 November 2022.
- Under the lake centre, the Gutenberg–Richter b-value was lower during the unrest (0.96 ± 0.05) than afterwards (1.25 ± 0.13), and the earthquake rate fell by about 95%.

## Files

| File | What it is |
|---|---|
| `taupo_project.ipynb` | The full analysis: download, figures, b-values and bias tests |
| `figures/` | All figures produced by the notebook |
| `report.pdf` | Short write-up of the results |

## How to run

1. Install Python 3 and the libraries: `pip install obspy pandas matplotlib numpy`
2. Open `taupo_project.ipynb` in VS Code or Jupyter and run the cells in order.
3. The first data cell downloads the catalogue from GeoNet and saves `taupo_quakes.csv`.

## Methods

- Data: GeoNet FDSN web service via ObsPy; box 38.5–39.1°S, 175.6–176.3°E.
- Monthly earthquake rates and depth–time plots (fixed 5 km depths removed).
- b-values: magnitude of completeness by maximum curvature + 0.2; Aki–Utsu maximum-likelihood b-value; Shi & Bolt uncertainty.
- Bias tests: MLv-only magnitudes, and a lake-centre sub-region.

## Limitations

Change of magnitude type (M to MLv) in 2020–2022, 24% of shallow events at a fixed 5 km depth, network changes after November 2022, and a small post-unrest sample.

## Data credit

Earthquake data from the GeoNet project (www.geonet.org.nz), supported by Toka Tū Ake EQC, GNS Science and LINZ.
