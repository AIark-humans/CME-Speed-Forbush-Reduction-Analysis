# Coronal Mass Ejection (CME) Speed and Forbush Decreases

**Summary:** I compared CME speeds with decreases in cosmic-ray intensity near Earth. The archived analysis reported a weak positive correlation.

## Problem

Do faster CMEs tend to correspond to larger Forbush decreases?

## What I did

I matched CME speeds from the Solar and Heliospheric Observatory (SOHO) Large Angle and Spectrometric Coronagraph (LASCO) catalogue with neutron monitor counts from Oulu, Finland. I estimated the normal count rate and compared it with the minimum count during each event window.

## Results

The archived output reports a correlation of r = 0.27 across 948 matched entries.

<p align="center">
  <img src="graphs/all_speed_vs_forbush.png" alt="CME speed versus Forbush decrease" width="640">
</p>

<p align="center">
  <img src="graphs/strong_speed_vs_forbush.png" alt="Subset of the CME analysis" width="640">
</p>

The current code uses different filters than the archived output, and multiple CMEs may share a neutron-count window. The archived correlation is exploratory, not evidence of causation.

[Archived output](https://github.com/AIark-humans/CME-Speed-Forbush-Reduction-Analysis/blob/main/output.txt) · [Analysis](https://github.com/AIark-humans/CME-Speed-Forbush-Reduction-Analysis/blob/main/main.py) · [Technical notes](TECHNICAL_NOTES.md)