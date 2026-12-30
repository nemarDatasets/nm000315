[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000315-blue)](https://doi.org/10.82901/nemar.nm000315)

Shin2022
========

Closed-loop 1D left/right motor imagery EEG dataset (live recordings).

Dataset Overview
----------------
  Code: Shin2022
  Paradigm: imagery
  DOI: 10.3389/fnhum.2022.951591
  Subjects: 10
  Sessions per subject: 1
  Events: right_hand=1, left_hand=2
  Trial interval: [0, 3.0] s
  Runs per session: 11
  File format: BCI2000

Acquisition
-----------
  Sampling rate: 250.0 Hz
  Number of channels: 16
  Channel types: eeg=16
  Channel names: nine of 16 identified. The source headers carry no labels, but they
    store the Laplacian filter: channel 7 minus 3, 6, 8, 11 and channel 9 minus
    5, 8, 10, 13. The article gives it as C3 (F3, T7, Cz, P3) and C4 (F4, T8, Cz,
    P4). EEG1, EEG2, EEG4, EEG12, EEG14, EEG15 and EEG16 remain unidentified.
  Montage: standard_1005
  Hardware: g.tec g.Nautilus RESEARCH (16 channel)
  Software: BCI2000
  Reference: unknown
  Sensor type: dry
  Line frequency: 60.0 Hz
  Online filters: broadband (online 0.5-30 Hz filter disabled at source)
  Cap manufacturer: g.tec medical engineering GmbH
  Cap model: g.SAHARA dry electrode system
  Electrode type: wire

Participants
------------
  Number of subjects: 10
  Health status: healthy
  Species: human

Experimental Protocol
---------------------
  Paradigm: imagery
  Number of classes: 2
  Class labels: right_hand, left_hand
  Trial duration: 6.0 s
  Study design: Closed-loop 1D left/right (LR) center-out SMR cursor control. Left- vs right-hand motor imagery moves a cursor toward a left or right target under continuous visual feedback. 24 trials per run (12 left / 12 right), 11 runs per subject sweeping online control parameters (BW, CV, NT); one recording day per subject.
  Feedback type: visual
  Stimulus type: visual cursor
  Stimulus modalities: visual
  Primary modality: visual
  Synchronicity: synchronous
  Mode: online
  Instructions: Imagine left- or right-hand movement to drive the cursor toward the cued left or right target.

HED Event Annotations
---------------------
  Schema: HED 8.4.0 | Browse: https://www.hedtags.org/hed-schema-browser

  right_hand
    ├─ Sensory-event, Experimental-stimulus, Visual-presentation
    └─ Agent-action
       └─ Imagine
          ├─ Move
          └─ Right, Hand

  left_hand
    ├─ Sensory-event, Experimental-stimulus, Visual-presentation
    └─ Agent-action
       └─ Imagine
          ├─ Move
          └─ Left, Hand

Paradigm-Specific Parameters
----------------------------
  Detected paradigm: motor_imagery
  Imagery tasks: right_hand, left_hand

Data Structure
--------------
  Trials: 2640
  Trials per class: right_hand=12, left_hand=12
  Trials context: 10 subjects x 11 runs x 24 trials (12 left / 12 right)

Preprocessing
-------------
  Data state: continuous

Signal Processing
-----------------
  Feature extraction: autoregressive_spectrum, alpha_band_power
  Frequency bands: alpha=[8.0, 12.0] Hz
  Spatial filters: s, m, a, l, l,  , s, u, r, f, a, c, e,  , L, a, p, l, a, c, i, a, n,  , a, r, o, u, n, d,  , C, 3,  , a, n, d,  , C, 4

Cross-Validation
----------------
  Evaluation type: within_subject

BCI Application
---------------
  Applications: cursor_control
  Environment: laboratory
  Online feedback: True

Tags
----
  Pathology: Healthy
  Modality: Motor
  Type: Research

Documentation
-------------
  DOI: 10.3389/fnhum.2022.951591
  Associated paper DOI: 10.3389/fnhum.2022.951591
  License: CC BY 4.0
  Investigators: Hyonyoung Shin, Daniel Suma, Bin He
  Senior author: Bin He
  Institution: Carnegie Mellon University
  Department: Department of Biomedical Engineering
  Country: US
  Repository: Figshare
  Data URL: https://doi.org/10.6084/m9.figshare.20383716
  Publication year: 2022
  Keywords: motor imagery, EEG, sensorimotor rhythm, brain-computer interface, closed-loop, cursor control, dry electrodes

References
----------
H. Shin, D. Suma and B. He, "Closed-loop motor imagery EEG simulation for brain-computer interfaces," Frontiers in Human Neuroscience, vol. 16, 951591, 2022. DOI: 10.3389/fnhum.2022.951591

H. Shin, D. Suma and B. He, "Data from: Closed-loop motor imagery EEG simulation for brain-computer interfaces," figshare, 2022. DOI: 10.6084/m9.figshare.20383716
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Hochenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

---
Generated by MOABB 1.8.0dev0 (Mother of All BCI Benchmarks)
https://github.com/NeuroTechX/moabb

Ethics
------
Ethics approval: the data analysed in this deposit were collected under the
ethics approval obtained by the original investigators and reported in the
primary publication cited above (see References/Documentation sections of
this README). Participants gave informed consent in the source study. No
new human-subject data were collected during this BIDS re-release; this
NEMAR record only reformats the published source data into BIDS via MOABB.
Please consult the primary publication for the exact IRB/ethics committee
reference.

## Ethics

Reviewed and approved by the Institutional Review Board of Carnegie Mellon University. All participants provided written informed consent to participate in the study (Shin, Suma & He 2022, Front. Hum. Neurosci. 16:951591, DOI 10.3389/fnhum.2022.951591).

Verbatim from the source:

> The studies involving human participants were reviewed and approved by the Institutional Review Board of Carnegie Mellon University. The patients/participants provided their written informed consent to participate in this study.

Source: cached paper .paper-audit/Shin2022/paper-10_3389_fnhum_2022_951591.txt (Shin, Suma & He 2022, Front. Hum. Neurosci. 16:951591, DOI 10.3389/fnhum.2022.951591).

## Version 1.1.0 (2026-12-19)

Rebuilt BIDS recordings in lossless IEEE-754 float32 BrainVision (`.vhdr`/`.vmrk`/`.eeg`) format using MOABB develop (`ffc83b78`): Rebuilds all 110 EEG recordings losslessly as IEEE-754 float32 BrainVision without 1-second EDF/BDF record padding using the current MOABB exporter (raw float32 rel_l2=2.88e-8), stored via git-annex on nemar-s3. Existing `sourcedata/` files and `participants.tsv` entries are preserved; prior v1.0.0 `*_scans.tsv` tables are archived under `sourcedata/scans-1.0.0/`.
