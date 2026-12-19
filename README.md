[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001502-blue)](https://doi.org/10.82901/nemar.nm001502)

# Disapproval from romantic partners, friends and parents: source of criticism regulates prefrontal cortex activity

In short: fNIRS prefrontal responses to criticism from romantic partners, friends and parents in young adults (Neoh et al. 2020).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1371%2Fjournal.pone.0229316-blue)](https://doi.org/10.1371/journal.pone.0229316)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

The prevalence of criticism in everyday social situations and empirically demonstrated association with psychopathology highlight the importance of understanding neural mechanisms underlying the perception and response of individuals towards criticism. However, neuroimaging studies have been [...]


## Citation and contact

Esposito, Gianluca, Michelle, Neoh. "Disapproval from romantic partners, friends and parents: source of criticism regulates prefrontal cortex activity". https://doi.org/10.21979/N9/JHHBXB. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source

- Repository: dataverse (dataverse:10.21979/n9/jhhbxb)
- Dataset DOI: https://doi.org/10.21979/n9/jhhbxb
- URL: https://doi.org/10.21979/N9/JHHBXB
- Creators (repository metadata): Esposito, Gianluca; Michelle, Neoh
- Publication year: 2019
- Licence stated by the source: CC-BY-NC-4.0 (https://creativecommons.org/licenses/by-nc/4.0/legalcode)
- Associated paper: doi:10.1371/journal.pone.0229316 (Disapproval from romantic partners, friends and parents: Source of criticism regulates prefrontal cortex activity) [paper link (confirmed, repo;reverse;title)]


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-NC-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was approved by the Psychology Programme Ethics Committee at the Nanyang Technological University.


## At a glance

- 50 participant(s); 50 SNIRF recording(s) (1 per participant, no session sub-level); 40 `NIRSCWAMPLITUDE` channels per recording (20 source-detector pairs at 760 and 850 nm); task(s): criticism; device (sidecar): NIRx Medizintechnik GmbH NIRSport 8x8; sampling 7.8125 Hz (conversion is preserving BIDS structure; details in Conversion below).

## Contents of this copy

- Recordings converted: 50 of 50 selected (nirx files in the release); subjects: 50; total duration: 7.659 h.
- fNIRS recording files found by the census, by format: {'nirx': 50}. Only the nirx files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 149, 'exp': 6, 'r': 1, '': 1, 'csv': 1}. They stay available from the source repository.
- NIRx probeInfo.mat files (anatomical optode locations per the depositor), the preprocessed data zip, the NIRStim stimulus files (.exp) and the R analysis script are not converted; they stay available from the source.
- Tasks (BIDS task labels): criticism.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files: 40 `NIRSCWAMPLITUDE` channels per recording (20 source-detector pairs x 2 wavelengths; 2,000 channel entries across 50 recordings). `channels.tsv` units are `n/a` unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 50 converted subjects. Columns age, sex, stimulus_order come from the source participants.tsv or the recording file headers (50 subjects).
- age, sex and stimulus_order come from the release file '3Crit Questionnaire.csv'. sex codes as given by the source: 1 = male, 2 = female. stimulus_order: 1 = romantic partner-friend-parents, 2 = friend-parents-romantic partner, 3 = parents-romantic partner-friend (depositor README).
- The depositor README states that participant 04 was excluded from their analysis due to poor signal quality; its recording is included here.

## Conversion

- NIRx exports (.hdr + .wl1/.wl2) were written to SNIRF 1.1: channels are the S-D-Mask pairs in S-D-Key order, time = sample index / SamplingRate, events from the header marker table (or .evt file); durations are n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: NIRx export: events from hdr; positions taken from probeInfo.mat (see Optode positions).

## Optode positions

- The recording files now carry 3D optode positions (SNIRF probe/sourcePos3D and detectorPos3D, millimetres) and optodes.tsv lists the same coordinates.
- Source: the NIRStar `*_probeInfo.mat` files of the release (NTU DR-NTU Dataverse doi:10.21979/N9/JHHBXB, one *_probeInfo.mat per participant archive; fields probeInfo.probes.coords_s3 and coords_d3; the files do not name the head model). All 59 probeInfo files of the release hold the same optode coordinates (8 sources, 7 detectors), so one layout is used for every recording.
- These are template positions of the cap layout on a standard head model written by the acquisition software. They were not digitised per participant. The probeInfo files carry no unit field; the values are centimetres (the convention of this NIRx format, as read by MNE-Python's NIRx reader, and the only reading under which the distances match the nominal values of the NIRStar headers) and are written here in millimetres. coordsystem.json says Other because the files do not state the exact template variant or coordinate frame.
- Source-detector distances computed from these positions: 25.6-46.8 mm for the regular channels (the NIRStar headers give nominal 30 mm).
- The 2D layout coordinates of probeInfo (coords_s2/coords_d2, unitless drawing coordinates) are not converted.

## Events

- 750 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type is the raw NIRx trigger code (1-12 once each, 13 three times per run); the release does not document the codes beyond the three relationship conditions.
- Condition labels present in `*_events.tsv`: 1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12; 13.

## Derivatives and excluded directories

- `derivatives/neuralreport/`: automated NeuralReport signal quality and feasibility report (`README.md`, `dataset_description.json`, `report.html`, `summary.json`).
- No `sourcedata/` or `code/` directories are included in this repository.

## Paper and verification

- Paper: Michelle Jin Yee Neoh (first author) (2020). Disapproval from romantic partners, friends and parents: Source of criticism regulates prefrontal cortex activity. PLoS ONE. https://doi.org/10.1371/journal.pone.0229316
- Association with this dataset: confirmed (data statement: PLOS ONE version names the DR-NTU dataset / deposit source dataverse 10.21979/N9/JHHBXB; N: 50 recruited, 49 analysed / deposit 50 sub-* folders; device: NIRSport, 8 sources, 7 detectors, 20 channels, 7.81 Hz, 760/850 nm / deposit NIRx NIRSport 8x8, 8 sources, 7 detectors, 20 pairs, 7.8125 Hz, 760/850 nm; task: reading criticism vignettes / deposit TaskName criticism; authors: Neoh M.J.-Y. et al. 2020 / deposit Name '(Neoh et al. 2020)').
- Verified against the associated PLoS ONE paper (no `code/` directory is included in this deposit).
- Agrees (11): device.make (NIRx); device.model (NIRSport); device.wavelengths_nm (760, 850); device.sampling_rate_hz (7.81); placement.n_sources (8); placement.n_detectors (7); placement.n_channels (20); participants.age_mean (21.65); participants.age_sd (1.49); participants.age_range (18, 25); participants.age_unit (years).
- Filled in from the paper (2): NIRSPlacementScheme = montage based on the 10-20 system, over prefrontal cortex, inferior frontal gyrus, middle frontal gyrus (see README) in *_nirs.json (50 files) (doi:10.1101/2020.02.05.935460, Method > fNIRS recording > caption, paragraph 32; rule: descriptive); EthicsApprovals = The study was approved by the Psychology Programme Ethics Committee at the Nanyang Technological University in dataset_description.json (doi:10.1371/journal.pone.0229316, page 9, paragraph 11).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (4): placement.holder (NIRS cap); placement.sd_distance_mm (<=30); placement.regions (prefrontal cortex, inferior frontal gyrus, middle frontal gyrus, superior fronta [...]); participants.population (adults).
- Disagrees (1): participants.n: deposit 50, paper 49. The data were kept; see Known issues.
- Ethics (paper): "The study was approved by the Psychology Programme Ethics Committee at the Nanyang Technological University" (doi:10.1371/journal.pone.0229316, page 9, paragraph 11); consent: "Informed consent was obtained from all participants before the experiment was conducted.".

## Known issues

- Paper/report check, participants.n: the paper states 49 (doi:10.1371/journal.pone.0229316, page 9 ; page 15, paragraph 11); the deposited data show 50 (match note: 50 recruited, 49 analysed (one excluded for poor signal quality)). The data were kept as released (raw data are the reference).
## SNIRF container notes
- All 50 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (1 x .csv) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.
