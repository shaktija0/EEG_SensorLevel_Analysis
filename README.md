# EEG Sensor-Level Analysis

MATLAB pipeline for sensor-level EEG analysis, from raw data preprocessing through spectral power analysis to group-level statistics. Built on **EEGLAB** and **FieldTrip**.

## Pipeline Overview

The pipeline runs in three sequential stages, each in its own folder:

| Stage | Folder | What it does |
|---|---|---|
| 1. Preprocessing | `Preprocessing/` | Loads a raw BIDS EEGLAB STUDY, downsamples, removes line noise, rejects bad channels (ASR), re-references, runs ICA (with automatic best-repetition selection), removes mastoid channels, and epochs the data. Produces QC plots and per-subject logs. |
| 2. Sensor-Level Analysis | `SensorLevelAnalysis/` | Loads the preprocessed STUDY and computes spectral power and peak frequency per subject (multitaper spectral estimation), then generates group visualization plots. |
| 3. Statistics | `Statistics/` | FieldTrip-based, FDR-corrected paired t-test statistics: within-session condition contrasts and between-session double-difference (interaction) contrasts, across standard frequency bands (delta, theta, alpha, theta-alpha, beta, gamma). |

Each stage (except Statistics scripts, which are standalone) has:
- `main_pipeline.m` — entry point, run this to execute the stage
- `define_params.m` — parses and validates `params.json`, sets up EEGLAB/FieldTrip paths
- `params.json` — all configurable parameters for that stage
- `custom_functions/` — helper functions used by the pipeline

## Requirements

- MATLAB (developed/tested with a recent release — R2021a or later recommended)
- [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) (with `clean_rawdata`, `ICLabel`, and `cleanline` plugins)
- [FieldTrip](https://www.fieldtriptoolbox.org/)
- Parallel Computing Toolbox (used for repeated ICA runs; the pipeline falls back to serial execution if unavailable)
- Raw EEG data organized in **BIDS** format

## Setup

1. Clone this repository.
2. Install EEGLAB and FieldTrip if you don't already have them.
3. In `Preprocessing/params.json` and `SensorLevelAnalysis/params.json`, set:
   - `"EEGLabPath"` — path to your EEGLAB installation
   - `"FieldtripPath"` — path to your FieldTrip installation
   - `"RawDataPath"` — path to your raw BIDS dataset
   - `"PreprocessedDataPath"` — where preprocessed output should be saved
4. In the `Statistics/*.m` scripts, edit the configuration block at the top of each file (`ftpath`, `datapath`, `outpath`, condition/session labels).
5. Adjust any other analysis parameters in the `params.json` files as needed (filter cutoffs, epoch length, frequency bands, ICA repetitions, etc. — see comments/defaults in `define_params.m`).

## Running the Pipeline

Run each stage in order from within its folder in MATLAB:

```matlab
% 1. Preprocessing
cd Preprocessing
main_pipeline

% 2. Sensor-level analysis
cd ../SensorLevelAnalysis
main_pipeline

% 3. Statistics (run the relevant script directly)
cd ../Statistics
ConditionDifference_Single_ses_FDR_pairedTtest   % within-session contrast
Contrast_ses1_ses2_FDR_pairedTtest               % between-session interaction contrast
```

Each stage expects the output of the previous one to exist (e.g., Sensor-Level Analysis requires the preprocessed STUDY file created by Preprocessing).

## Output

- **Preprocessing**: cleaned/epoched `.set` files, an updated STUDY file, QC figures (bad channels, ICs, bad time segments, epochs), and log files under `reports/`.
- **Sensor-Level Analysis**: per-subject power and peak-frequency `.mat` files, plus group-level power plots.
- **Statistics**: FDR-corrected paired t-test results per frequency band, saved to the configured output path.

## Notes

- Raw and preprocessed EEG data are **not included** in this repository.
- Paths in `params.json` and the Statistics scripts are placeholders (`<path_to_...>`) and must be updated for your local environment before running.
- Random seeds are fixed (`rng('default')`) for reproducibility of ICA and epoching steps.


