# Coronal Mass Ejection (CME) Speed and Forbush Decreases

Do faster CMEs tend to coincide with larger temporary drops in cosmic-ray intensity near Earth? These drops are called Forbush decreases.

## What I did

I matched CME speeds from the Solar and Heliospheric Observatory (SOHO) Large Angle and Spectrometric Coronagraph (LASCO) catalogue with neutron monitor counts from Oulu, Finland. I estimated the normal count rate and compared it with the minimum count during each event window.

## Results

The archived output shows a weak positive correlation (*r* = 0.27) across 948 matched entries.

<p align="center">
  <img src="graphs/all_speed_vs_forbush.png" alt="CME speed versus Forbush decrease" width="640">
</p>

<p align="center">
  <img src="graphs/strong_speed_vs_forbush.png" alt="Subset of the CME analysis" width="640">
</p>

The current code excludes reductions below 1% and above 99.9%. The archived output includes reductions below 1%, and several CMEs can share a neutron-count window. These limits affect how the correlation can be interpreted.

[Archived output](output.txt) · [Analysis](main.py) · [Technical notes](TECHNICAL_NOTES.md)
