[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001379-blue)](https://doi.org/10.82901/nemar.nm001379)

# How do humans process audiovisual cues for task-switching whilst walking? An EEG/ERP study. EEG Data, gait measure matrices, & NASA-TLX scores

## What this dataset is

Mobile EEG and synchronized kinematic/force-plate time-series BIDS dataset (`DatasetType: "raw"`) from 22 healthy adults performing an audiovisual cued task-switching paradigm while standing, walking, and walking with treadmill perturbations (`task-gsprep`). `Name` preserves the published Zenodo dataset title verbatim; **recording scope of this NEMAR BIDS deposit**: this package contains all 22 continuous EEGLAB time-series recordings converted to IEEE float32 BrainVision format (`.vhdr`/`.vmrk`/`.eeg`, `27.43 h` total measured from recording headers), whereas the separate MATLAB gait summary tables (`44` `.mat` files) and NASA-TLX questionnaire workbook (`1` `.xlsx` file) from the upstream Zenodo release are not included here.

## Source and upstream citation

- Upstream dataset title: `How do humans process audiovisual cues for task-switching whilst walking? An EEG/ERP study. EEG Data, gait measure matrices, & NASA-TLX scores`
- Pinned source release: Reiser, Julian Elias (2025). Zenodo, record `14506179` (published `2025-01-08`), https://doi.org/10.5281/zenodo.14506179 (`https://zenodo.org/records/14506179`).
- Registered licence: `CC-BY-4.0` (Creative Commons Attribution 4.0 International; covers the converted BIDS recordings and `derivatives/neuralreport/`).
- Associated publication: Reiser, J. E., et al. (2025). How do humans process audiovisual cues for task-switching whilst walking? An EEG/ERP study. *Psychophysiology*. https://doi.org/10.1111/psyp.70122

## Participants, hardware, channels, and conversion

- Participants: 22 (`sub-02` to `sub-27`, matching the 22 healthy adults reported in `10.1111/psyp.70122` and all 22 `gs_vpXX_prep.set` files in the pinned upstream Zenodo release). `participants.tsv` lists subject labels only.
- Acquisition hardware and channels: Recorded at `500 Hz` (24-bit) using a 64-electrode ActiCap Snap cap and two connected mobile **Brain Products LiveAmp 64** amplifiers in a GRAIL dual-belt treadmill virtual-reality laboratory. Each recording contains 83 channels:
  - `64` scalp `EEG` channels (`Fp1`-`PO8`, in `uV`), and
  - `19` synchronized auxiliary `MISC` channels (`x_dir`, `y_dir`, `z_dir` LiveAmp accelerometer axes; `12` bilateral heel/toe motion-capture position tracks `RightToe/RightHeel/LeftToe/LeftHeel.PosX/Y/Z`; and `4` treadmill force-plate center-of-pressure tracks `FP1/FP2.CopX/Z`).
- Upstream state vs. conversion: As documented by the upstream record, `gs_vpXX_prep.set` holds the continuous unepoched, unfiltered raw recordings after start/end trigger cleanup (`GS00`) prior to ERP/spectral preprocessing. Each EEGLAB `.set` file was rewritten to IEEE float32 BrainVision (`.vhdr`/`.vmrk`/`.eeg`) via MNE-Python and `pybv` (maximum relative float32 difference `6.0e-08`), preserving all `171,660` event markers.

## What was omitted

Of the 67 files in Zenodo record `14506179`, the 22 native EEGLAB `.set` containers, 44 subject-level MATLAB gait summary matrices (`gs_vpXX_stepmatl.mat`, `gs_vpXX_stepmatr.mat`), and 1 workload spreadsheet (`gs_nasatlx.xlsx`) are omitted and remain available at https://zenodo.org/records/14506179.

## Ethics

`EthicsApprovals` quotes *Psychophysiology* (`10.1111/psyp.70122`, Section 2.1) verbatim:
"The study was approved by the local ethics committee of the Leibniz Research Centre for Working Environment and Human Factors and was conducted in accordance with the Declaration of Helsinki."
