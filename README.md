[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001149-blue)](https://doi.org/10.82901/nemar.nm001149)

# Shared Components Interfere With Fraction Magnitude Verification

This raw EEG dataset contains one continuous BrainVision recording for each of 24 participants who judged whether two fractions had the same value. Together the recordings span 15.963828 hours at 500 Hz.

## Source

Brian Rivera, *Shared Components Interfere With Fraction Magnitude Verification*, Harvard Dataverse, version 1.0. [Dataset record](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/DPDVR9) · [DOI 10.7910/DVN/DPDVR9](https://doi.org/10.7910/DVN/DPDVR9). The release carries the CC0-1.0 dedication reproduced in LICENSE.

Rivera and Soylu (2021) describe the experiment in [Incongruity in fraction verification elicits N270 and P300 ERP effects](https://doi.org/10.1016/j.neuropsychologia.2021.108015), *Neuropsychologia* 161, 108015.

## Scope

The study recruited 25 undergraduates and excluded one because of an EEG system problem. All 24 EEGLAB `.set` and `.fdt` pairs in the release were converted to BrainVision format with float32 samples. This copy omits the original EEGLAB files, the MATLAB analysis script `HD_FMV_AnalysisScript.m` and the operating system file `.DS_Store`. The original files remain available from Harvard Dataverse.

## Task and events

`task-fractionverification` identifies the fraction magnitude verification task. Participants saw a probe fraction followed by a target and pressed a button to indicate a match or mismatch in numerical value.

The 24 marker files contain 59,397 entries, including recording boundaries and equipment comments. The event tables use the BrainVision marker type and description together as `trial_type`, hence the `Comment/` prefix. The `value` column gives the number after `S` in the original trigger. Boundaries and equipment comments have `n/a` in this column. The Dataverse release omits the external ERPLAB bin descriptor file used by the analysis script. The event dictionary retains the stimulus codes without assigning undocumented conditions.

## Acquisition and conversion

The researchers used a Brain Products actiCHamp system with 32 electrodes in the 10–20 layout. Cz served as the online reference, leaving 31 recorded EEG channels. BrainVision Recorder sampled at 500 Hz with a 0.5–70 Hz acquisition passband. The 256 Hz resampling and 0.1–30 Hz filtering described in the paper were analysis steps. These files retain the acquisition sampling rate. Each recording has a header (`.vhdr`), marker file (`.vmrk`) and sample file (`.eeg`).

## Recording files and quality report

Each participant’s `_scans.tsv` points to one de-identified `.vhdr` header. Open that header to load the matching `.eeg` samples and `.vmrk` markers. The 24 headers and 24 sample files use Git annex. The 24 marker files and the single [NeuralReport](derivatives/neuralreport/report.html) are stored directly in Git.

Earlier revisions reference 24 superseded headers and two older copies of the report in annex storage. These are previous versions of files for the same 24 recordings. Use the headers listed in the current scan tables and the linked report together.

## Ethics and consent

Rivera and Soylu (2021, section 2.1) report the following.

> The research was approved by the Institutional Review Board of The University of Alabama (IRB # 15-OR-314-R2).

> Written informed consent was obtained from the participants of the study.

## Authorship

`dataset_description.json` lists Brian Rivera and Firat Soylu (matching `.nemar/metadata.json`). The upstream Harvard Dataverse deposit lists Brian Rivera as the sole creator.
