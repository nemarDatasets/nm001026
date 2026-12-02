[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001026-blue)](https://doi.org/10.82901/nemar.nm001026)

# Viewing videos of different Social Relationship interactions: fNIRS and Social Relationship Data

BIDS-formatted FNIRS dataset prepared for open release on NEMAR under **CC-BY-NC-4.0**.


## Citation and contact

Esposito, Gianluca. "Viewing videos of different Social Relationship interactions: fNIRS and Social Relationship Data". https://researchdata.ntu.edu.sg/citation?persistentId=doi:10.21979/N9/TSVWRR. This deposit is a signal-identical BIDS conversion of that release.

## Source & Attribution

- **Source URL:** https://researchdata.ntu.edu.sg/citation?persistentId=doi:10.21979/N9/TSVWRR
- **Source DOI:** 10.21979/n9/tsvwrr
- **License:** CC-BY-NC-4.0

## Ethics Approval

> The study was approved by the ethics committee and informed consent was obtained from all participants prior to the study. Ethics Statement The studies involving human participants were reviewed and approved by the Nanyang Technological University, Psychology Program, Ethics Committee. (europepmc:PMC7108494 (doi:10.3389/fpsyg.2020.00490))
## SNIRF container notes
- All 69 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Optode positions
- The recording files now carry 3D optode positions (SNIRF probe/sourcePos3D and detectorPos3D, millimetres) and optodes.tsv lists the same coordinates.
- Source: the NIRStar `*_probeInfo.mat` files of the release (NTU DR-NTU Dataverse doi:10.21979/N9/TSVWRR, one *_probeInfo.mat per participant archive; fields probeInfo.probes.coords_s3 and coords_d3; the files do not name the head model). All 70 probeInfo files of the release hold the same optode coordinates (8 sources, 7 detectors), so one layout is used for every recording.
- These are template positions of the cap layout on a standard head model written by the acquisition software. They were not digitised per participant. The probeInfo files carry no unit field; the values are centimetres (the convention of this NIRx format, as read by MNE-Python's NIRx reader, and the only reading under which the distances match the nominal values of the NIRStar headers) and are written here in millimetres. coordsystem.json says Other because the files do not state the exact template variant or coordinate frame.
- Source-detector distances computed from these positions: 25.6-46.8 mm for the regular channels (the NIRStar headers give nominal 30 mm).
- The 2D layout coordinates of probeInfo (coords_s2/coords_d2, unitless drawing coordinates) are not converted.

## Structure of this copy (revised 2026-11-28)
- One subject per participant archive of the source release: `sub-<NN>` is the archive `3Love_<N>.zip` (participants.tsv, column source_id).
- An earlier revision of this copy filed all recordings under a single subject `sub-2016` (the year in the NIRx file names was read as a subject number). Files were renamed; signal files are unchanged.
- Each recording was matched to its source archive by content (number of samples and per-channel means of the first 1000 samples of the NIRx .wl1/.wl2 files).
- Removed `sub-2016_task-nirs_run-677_nirs.snirf`: the source archive 3Love_65.zip stores the same NIRx recording twice (top level and a sub-folder); it is kept once.
- The SNIRF files were not rewritten when the subjects were relabelled: the `SubjectID` tag inside each SNIRF file still holds the old label and should be ignored.
- Missing samples in the source NIRx files are kept as NaN.

## Overview

- Study (DR-NTU description; Azhari et al. 2020, doi:10.3389/fpsyg.2020.00490): adults watched three 60-s mute video clips of a male-female pair eating, exercising or baking together. Before each clip they were told whether the pair were friends, siblings or romantic partners; the clip order was the same for everyone and only the relationship labels changed. A 30-s fixation cross preceded the first clip and separated the clips. Prefrontal activity was recorded with a NIRSport (NIRx; 8 sources, 7 detectors, 20 channels; 760 and 850 nm; 7.81 Hz).
- Cohort (aggregate, paper): 69 adults, 44 women and 25 men, mean age about 21 years.
- Source release: DR-NTU (Data) doi:10.21979/N9/TSVWRR, version 3.1 (2020-05-18), CC BY-NC 4.0. It lists 69 public recording archives (3Love_<N>.zip), three restricted stimulus videos (3Love_Stimuli 1-3.mp4) and 6 other public files (2 tables, 2 documents, 1 image, 1 text file).
- What was converted: the NIRx recordings of the 69 public archives, one BIDS subject per archive (sub-<NN> = 3Love_<N>.zip; participants.tsv column source_id), task videoviewing: 69 SNIRF files with 40 channels each (20 channels x 2 wavelengths, raw CW amplitude; 7.8125 Hz in 66 files, 15.625 Hz in 3) and template optode positions (see Optode positions).
- What was excluded: the three restricted stimulus videos are not in this copy and are not redistributed; the other public files of the release are not converted and stay at the source.

## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-NC-4.0. Where the source record states no licence, reuse only under the source record's terms until the authors confirm a licence (not yet confirmed for this deposit).
- Ethics approvals recorded in dataset_description.json: The study was approved by the ethics committee and informed consent was obtained from all participants prior to the study. Ethics Statement The studies involving human participants were reviewed and approved by the Nanyang Technological University, Psychology Program, Ethics Committee. (europepmc:PMC7108494 (doi:10.3389/fpsyg.2020.00490)).

## At a glance

- 69 participant(s); 69 SNIRF recording(s); task(s): videoviewing; device (sidecar): NIRx Medizintechnik GmbH NIRSport 8x8; sampling 7.8125 Hz (conversion is signal-identical; details in Conversion below).
