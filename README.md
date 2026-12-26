[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001370-blue)](https://doi.org/10.82901/nemar.nm001370)

# Invalid and Valid Deductive Processes

## Overview
This dataset contains EEG recordings from a deductive reasoning experiment (valid and invalid deductions) across 20 participants (40 BrainVision recordings).

## Task, Stimuli, and Events
Participants performed a deductive reasoning task evaluating valid and invalid deductive arguments. Stimulus presentation and condition/response markers are recorded in each recording's `*_events.tsv` and BrainVision `.vmrk` marker files.

## Recording Setup
- **Format:** BrainVision (`.vhdr`, `.vmrk`, `.eeg`)
- **Channels:** 64 EEG channels
- **Sampling Rate:** 200 Hz
- **Amplifier:** 64-channel amplifier (Neuronic System, Cuba), as reported in the associated publication (PMC10247637)

## File Layout
Data are organized in BIDS format under `sub-<label>/eeg/` with `_eeg.vhdr`, `_eeg.vmrk`, `_eeg.eeg`, `_eeg.json`, `_channels.tsv`, and `_events.tsv` per recording, plus `dataset_description.json`, `participants.tsv`, `README.md`, and `CHANGES`.

## Authors Note
Listed authors: Victor Rodriguez, Carmen Requena, Francisco Salto. While the upstream source registry metadata lists a single primary creator, the second and third authors are credited from the associated study/publication.

## Subject Count Note
This BIDS release contains 20 subject folders (`sub-097` through `sub-116`, 2 EEG recordings each: `task-invalid` and `task-valid`, 40 BrainVision EEG recordings total), one per participant label in the upstream Mendeley Data archive (10.17632/gm49mm6whw.1), which holds 40 files (`Invalid_097.mat` to `Invalid_116.mat` and `Valid_097.mat` to `Valid_116.mat`). The archive description says the data come "from 19 healthy young controls". The associated publication (PMC10247637, Methods) reports "19 young right-handed subjects (10 males and 9 females)" and states: "One anomalous register was excluded from the final analysis." Neither source says which of the 20 labels accounts for the difference between 20 labels and 19 participants.

## Ethics

From Rodriguez, Requena, & Salto (2023), *Brain Informatics* (`doi:10.1186/s40708-023-00194-8`, `PMC10247637`, Methods): "All participants signed an informed consent form before their participation in this study, following the guidelines of the Declaration of Helsinki. The project was approved by the University of León and received the approval of the Ethics Committee (the code of ethics for research is 0-181, dated 11-06-2019)."

## Complete File Inventory
- Root files: `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README.md`
- Per-subject: `sub-*/sub-*_scans.tsv` and `sub-*/eeg/` (`_eeg.{vhdr,vmrk,eeg}`, `_eeg.json`, `_channels.tsv`, `_events.tsv`, `_events.json`), one set per recording, for example `sub-097/eeg/sub-097_task-invalid_events.json` and `sub-097/eeg/sub-097_task-valid_events.json`
- Derivatives: `derivatives/neuralreport/` (`README.md`, `dataset_description.json`, `report.html`, `summary.json`)
