[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001249-blue)](https://doi.org/10.82901/nemar.nm001249)

# Identifying Feigned Cognitive Impairment with the P300 Using a Computer-Based Symptom Validity Test (EEG Dataset)

## What this dataset is

Raw BIDS EEG dataset converted from Mendeley Data release v1 (`10.17632/7b3y5d4t55.1`). It contains **36 independent participants** and **36 continuous EEG recordings** (`task-mwl`, Modified Word List P300 symptom validity task), totaling **8.44 hours** (30366.74 s measured from file headers; 9638 event markers preserved).

## Experiment identification and participant independence

The accompanying paper (Shelley-Tremblay, Eyer, & Hill, 2019, *Brain Sciences* 9(5):109, `https://doi.org/10.3390/brainsci9050109`, `PMC6562842`) reports two experiments: Experiment 1 (between-subjects, N = 36: 18 Control/Good Effort vs. 18 Simulators on the 270-stimulus Modified Word List [MWL] task) and Experiment 2 (within-subjects, n = 18 enrolled / 15 analyzed on the 50-trial Revised Modified Word List [RMWL] task).

This Mendeley Data v1 archive (`10.17632/7b3y5d4t55.1`, published 2017-08-29) **represents Experiment 1 (between-subjects, 36 distinct participants)**, established by four independent lines of evidence:
1. **Upstream registry description:** Mendeley states *"Data Represents 18 Good Effort and 18 Simulators doing an ERP analogue of the Word Memory Test of Paul Green, Subjects Marked 'GE' are Good Effort, and those marked 'SIM' simulated feigning for secondary gain. e.g., malingering."*
2. **Upstream file inventory:** The release provides 18 Good Effort files (`1.set/.fdt`–`18.set/.fdt`, tagged `GE` in Mendeley file descriptions) and 18 Simulator files (`SIM_01.set/.fdt`–`SIM_18.set/.fdt`).
3. **Disjoint internal source folders:** Source EEGLAB headers show separate cohort directories (`Good Effort Participants` vs. `Simulator Participants`).
4. **Protocol stimulus counts:** Event streams contain ~270 stimulus triggers per recording (typically 30 Base Word, 210 Foil, 30 Match), matching Experiment 1's 270-stimulus MWL paradigm rather than Experiment 2's 50-trial RMWL task.

Accordingly, all 36 recordings are organized under **36 separate BIDS participant IDs** (`sub-ge01`–`sub-ge18` for Good Effort; `sub-sim01`–`sub-sim18` for Simulators), aligned 1:1 with `participants.tsv`.

## Label provenance and event codes

- **`sub-ge01`–`sub-ge18` (`group=good_effort`)**: Control / Good Effort arm from `1.set`–`18.set`.
- **`sub-sim01`–`sub-sim18` (`group=simulator`)**: Simulated Malingering arm from `SIM_01.set`–`SIM_18.set`.
- **`task-mwl`**: Modified Word List (MWL) P300 forced-choice recognition task from Experiment 1 (both arms performed the same MWL task under different effort instructions).
- **Event `value` codes**: Per the Mendeley record description, `1` = `BASE WORD` (`BIN Code 1`), `2` = `FOIL (Distractor)` (`BIN Code 2`), `3` = `MATCH` (`BIN Code 3`). Note: six Good Effort recordings (`sub-ge06`–`sub-ge11`, from `6.set`–`11.set`) contain numeric trigger codes `1`–`5` (with majority `3` and `5` events rather than `2` and `3`), and `sub-sim03` and `sub-sim05` (`SIM_03.set`, `SIM_05.set`) each include a single `4` event converted from source trigger `7`; undocumented codes are preserved verbatim without reinterpretation.

## Recording, channels, and conversion

- **Acquisition hardware (paper Section 2.3):** Neuroscan NuAmps amplifier, 500.0 Hz sampling rate, DC–300 Hz passband, 60 Hz firmware notch filter. Each recording contains 40 channels: 36 EEG channels (`10-20` scalp sites including `A1`, `A2`) and 4 EOG channels (`HEOR`, `HEOL`, `VEOU`, `VEOL`), typed as 36 `EEG` + 4 `EOG` in `*_channels.tsv` and `*_eeg.json`.
- **Format conversion:** Source EEGLAB `.set`/`.fdt` files (raw continuous data imported from Neuroscan `.cnt` in EEGLAB 14.1.0 with no offline filtering, ICA, or epoching) were rewritten as IEEE `float32` BrainVision (`.vhdr`/`.vmrk`/`.eeg`) using MNE-Python and `pybv`, preserving signal values to float32 precision and all 9638 event markers.
- **Quality control summary:** `derivatives/neuralreport/` provides an automated NeuralReport QC summary (`README.md`, `dataset_description.json`, `summary.json`, `report.html`).

## What was left out

All 72 files in the Mendeley Data v1 release (`36` `.set` and `36` `.fdt` files) correspond 1:1 to the 36 BIDS recordings converted here. The original EEGLAB `.set`/`.fdt` containers are omitted from this BIDS tree and are available at `https://doi.org/10.17632/7b3y5d4t55.1`.

## Source, citation, licence, and ethics

- **Upstream dataset:** John Shelley-Tremblay & Joshua Eyer (2017), *Identifying Feigned Cognitive Impairment with the P300 Using a Computer-Based Symptom Validity Test*, Mendeley Data, V1, `https://doi.org/10.17632/7b3y5d4t55.1` (`https://data.mendeley.com/datasets/7b3y5d4t55/1`), licensed under **CC-BY-4.0** (matching root `LICENSE` and `dataset_description.json`).
- **Associated publication:** Shelley-Tremblay, J. F., Eyer, J. C., & Hill, B. D. (2019), "A Laboratory Word Memory Test Analogue Differentiates Intentional Feigning from True Responding Using the P300 Event-Related Potential", *Brain Sciences* 9(5):109, `https://doi.org/10.3390/brainsci9050109` (`PMC6562842`).
- **Ethics approval (verbatim from Section 2.2 of the accompanying paper; University of South Alabama / two public southeastern US universities):** "All participants provided informed consent, and all study procedures and materials were reviewed and approved by the Institutional Review Board."
