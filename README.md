# Invalid and Valid Deductive Processes

## Overview
This dataset contains EEG recordings from a deductive reasoning experiment (valid and invalid deductions) across 20 participants (40 BrainVision recordings).

## Task, Stimuli, and Events
Participants performed a deductive reasoning task evaluating valid and invalid deductive arguments. Stimulus presentation and condition/response markers are recorded in each recording's `*_events.tsv` and BrainVision `.vmrk` marker files.

## Recording Setup
- **Format:** BrainVision (`.vhdr`, `.vmrk`, `.eeg`)
- **Channels:** 64 EEG channels
- **Sampling Rate:** 200 Hz
- **Amplifier:** BrainVision EEG amplifier

## File Layout
Data are organized in BIDS format under `sub-<label>/eeg/` with `_eeg.vhdr`, `_eeg.vmrk`, `_eeg.eeg`, `_eeg.json`, `_channels.tsv`, and `_events.tsv` per recording, plus `dataset_description.json`, `participants.tsv`, `README.md`, and `CHANGES`.

## Authors Note
Listed authors: Victor Rodriguez, Carmen Requena, Francisco Salto. While the upstream source registry metadata lists a single primary creator, the second and third authors are credited from the associated study/publication.

## Subject Count Note
This BIDS release contains 20 subject folders (`sub-097` through `sub-116`, 1 EEG recording each), matching all 20 subject recordings in the upstream OSF archive; the associated publication reports 19 participants after study-level exclusion.
