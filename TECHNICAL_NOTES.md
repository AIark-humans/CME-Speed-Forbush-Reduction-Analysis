# Coronal Mass Ejection (CME) Speed and Forbush Decreases

This project explores whether the speed of a coronal mass ejection (CME) is related to the size of the temporary decrease in cosmic-ray intensity observed near Earth, known as a Forbush decrease. I compared CME speeds with changes in neutron monitor counts.

The repository includes the source data, analysis scripts, saved figures, and console output.

## Archived exploratory results

The saved [console output](output.txt) reports a correlation coefficient of **r = 0.27** across **948 matched entries**, indicating a weak positive association between CME speed (km/s) and the reduction in neutron monitor counts (%). This association alone does not establish causation.

<p align="center">
  <a href="graphs/all_speed_vs_forbush.png"><img src="graphs/all_speed_vs_forbush.png" alt="Scatter plot of CME speed versus Forbush decrease, with a fitted line" width="640"></a>
  <br>
  <em>CME speed versus the percentage reduction in neutron monitor counts.</em>
</p>

The saved figures and log reflect the selections used when they were generated; the checked-in `main.py` currently filters reductions below 1% or above 99.9%. The saved log includes reductions below 1%, so its correlation should not be read as the result of the current filter.

The included event windows and current filter cover a different sample from the archived log. Multiple CMEs on the same calendar date can share a neutron-count window, so matched entries are not necessarily independent events.

## Methodology

The workflow pairs CME data from the National Aeronautics and Space Administration (NASA) Solar and Heliospheric Observatory (SOHO) Large Angle and Spectrometric Coronagraph (LASCO) catalogue with neutron counts from the Oulu station in Finland.

- `cleaner.py` filters the CME catalogue and extracts neutron-count windows from two days before each event through five days after it.
- `forbush.py` uses the first 48 entries in each event window to estimate the normal count rate, then finds the minimum in the remaining entries.
- The percentage reduction is calculated as `(normal rate - minimum rate) / normal rate × 100`.
- `main.py` matches the event dates to CME speeds, applies its reduction filter, fits a line, and calculates the correlation coefficient and count-based error estimates.

Only a portion of the event-window comma-separated values (CSV) files is included. The raw source files and the cleaning script are available for generating the remaining windows.

## Repository structure

| File or folder | Purpose |
| --- | --- |
| [data/RawCMEData.txt](data/RawCMEData.txt) | Source CME catalogue data |
| [data/CleanedCMEData.csv](data/CleanedCMEData.csv) | Filtered CME records |
| [data/](data/) | Annual neutron-count files and CME source data |
| [data/CMEdata/](data/CMEdata/) | Included neutron-count windows for individual CME dates |
| [scripts/cleaner.py](scripts/cleaner.py) | Filters CME records and generates event-window CSVs |
| [scripts/forbush.py](scripts/forbush.py) | Normal-rate, minimum-rate, reduction, and error calculations |
| [scripts/neutron_analysis.py](scripts/neutron_analysis.py) / [scripts/graphs.py](scripts/graphs.py) | Additional analysis and plotting scripts |
| [main.py](main.py) | Event matching, regression, correlation, and plotting |
| [graphs/](graphs/) | Saved comparison figures |
| [output.txt](output.txt) | Saved console output |
