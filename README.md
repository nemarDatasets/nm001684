[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001684-blue)](https://doi.org/10.82901/nemar.nm001684)

# A Multimodal Physiological Dataset for Hand Gesture Classification for Prosthetic Control

Raw (unfiltered as deposited) 125 Hz BrainVision BIDS conversion of 1,365 forearm-gesture recordings from 40 participants: 840 simultaneous 13-channel EEG + 3-channel surface EMG motor-execution recordings and 525 13-channel EEG motor-imagery recordings (OpenBCI Cyton + Daisy), from Figshare record 10.6084/m9.figshare.34421721.v2 (CC-BY-4.0).

## Source

- Upstream: A Multimodal Physiological Dataset for Hand Gesture Classification for Prosthetic Control, Omar Faruk, Md. Abu Sayed, K M Talha Nahiyan, Muhammad Abdul Kadir, Md. Sharjis Ibne Wadud, Md. Ibrahim Al Imran; Figshare version 2, https://doi.org/10.6084/m9.figshare.34421721.v2, published 2026-10-15, licence CC-BY-4.0 (read from the DataCite record).
- Related code repository named by the record: https://github.com/faruk-bmpt/EMG_EEG_BioZ_Dataset

## Scope: converted vs not converted

- Converted: all 840 motor-execution CSV recordings (40 participants x 7 gestures x 3 sets, 5,625 samples = 45 s at 125 Hz each) and all 525 motor-imagery CSV recordings (25 of those participants x 7 gestures x 3 sets). Total 1,365 recordings, 17.06 h by header (5,625 samples / 125 Hz each).
- Not converted: the bioimpedance measurements (3,780 native `.spec` files, a frequency-domain impedance sweep, not a time series), the upstream processed signals (`.npz`; band-pass filtered, 1-40 Hz EEG, 10-45 Hz EMG), annotation manifests, documentation and integrity catalogs. They remain in the upstream record. One participant record excluded upstream for data quality is not included.
- The deposited raw recordings are the ones converted. The upstream protocol states that no signal values were modified in the raw files; the amplitude unit is not documented upstream, so channel units are `n/a`.

## Participants

40 participants (`sub-01`..`sub-40`, the upstream canonical participant numbers), equal to the 40 retained participants in the upstream record. Motor-imagery recordings are stored under the same participant label, linked through the upstream's own subject crosswalk (not by numeric suffix). Age and sex come from the upstream participant table.

## Tasks and labels

Task labels are the gesture names used upstream, prefixed by the protocol: `execution<Gesture>` (EEG+EMG, 13 EEG + 3 EMG channels) and `imagery<Gesture>` (EEG only, 13 EEG channels); gestures: HandOpenClose, ThumbFingerMovement, IndexFingerMovement, MiddleFingerMovement, RingFingerMovement, LittleFingerMovement, PenHolding. `acq-setA/B/C` is the upstream recording set (each gesture was recorded in three sets). Each recording is one continuous 45 s segment with one recording-level gesture label; upstream provides no event or repetition markers, so each `events.tsv` holds one row spanning the recording.

## Acquisition

OpenBCI Cyton + Daisy, 16 channels, nominal 125 Hz. Channels EMG_ch-01..03 are surface EMG on the right forearm; EEG_ch-01..13 are EEG over sensorimotor scalp. Reference, filters and line frequency are not documented in the record (`n/a`). In 6 of the 1,365 source recordings the timestamp column spacing deviates from the nominal 8 ms (mean spacing differs); upstream documents timestamp irregularities rather than correcting them, and the 125 Hz nominal rate is kept.

## Ethics

> The research proposal entitled “Multi-model signal-based hand gesture classification using DL for prosthetic hand control” was reviewed and approved by the Ethical Review Committee of the Faculty of Biological Sciences, University of Dhaka, Bangladesh (Ref. No. 323/Biol. Scs.), on 12 October 2025.

Source: the Figshare record description above.

## Derivatives

`derivatives/neuralreport/` holds an automated QC report generated during conversion.
