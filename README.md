# NOvA Detector Michel Electron Filter

A data processing pipeline designed to isolate and analyze Michel electron energy distributions from the NOvA near and far neutrino detectors.

## Project Overview
This project acts as a data filter to analyze particle interactions. It processes raw spatial and energy data from the NOvA detectors by dividing the detector faces into a 5x5 spatial grid. By mapping energy distributions across this grid, the script successfully isolates Michel electrons, validating their theoretical maximum cutoff energy.

## Key Features & Physics Logic
* **Spatial Grid Division:** Segments detector faces into a 5x5 geometric grid to evaluate local energy distribution.
* **Dual Detector Support:** Processes data outputs from both the NOvA Near Detector (ND) and Far Detector (FD).
* **Michel Electron Isolation:** Filters for the unique energy signature of Michel electrons (theoretically capped at 52.8 MeV).
* **Cutoff Validation:** Demonstrates a sharp, mathematically precise decline in detected energy immediately following the 53 MeV threshold.

## Tech Stack
* **Language:** C++ / Root 
* **Libraries:** libHist, libGpad, libPhysics, libTree, libMinuit

## Data Insights
Because Michel electrons result from muon decay at rest, their maximum physical energy is bounded at **52.8 MeV**. This filter successfully reproduces this physical law from raw detector noise, showing a sharp drop-off in events starting at **53 MeV**.
