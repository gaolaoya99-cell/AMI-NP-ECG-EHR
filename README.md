# AMI–NP | ECG–EHR prediction in acute myocardial infarction

**A Lightweight and Interpretable ECG–EHR Model for Natriuretic Peptide Burden Prediction to Support Early Risk Stratification in Acute Myocardial Infarction**

[Read the public supplement (PDF, S1–S16)](supplement/AMI-NP-Supplement.pdf)

This repository accompanies manuscript version R6.2. The supplement uses independent reference numbering. The analyses use structured ECG measurements and electronic health records to estimate natriuretic peptide burden in patients with acute myocardial infarction.

## Reading guide

- **S1–S5** describe cohort selection, endpoints, model configuration, concentration references and sensitivity analyses.
- **S6–S10** cover pending-result timing, calibration, label budgets and domain shift.
- **S11–S14** examine clinical associations, cardiac function, review capacity and presenting symptoms.
- **S15–S16** detail paired comparisons and the tradeoffs between ECG representations.

The primary external analysis concerns historical maximum NT-proBNP. A separate simplified model was evaluated at time points before results became available.

## Experiment settings and aggregate results

| File | Contents |
|---|---|
| [Experiment settings](config/experiment-settings.json) | Model, calibration and benchmark configurations |
| [Review capacity](results/review-budget-328.csv) | Paired differences for 328 reviews among 656 patients, including the exploratory ECG13 comparison |
| [Duration and calibration checks](results/ecg-durations-and-recalibration.json) | Summary measurements and recalibration diagnostics |
| [Archived BNP ranks](results/bnp-shap-ranks.csv) and [method](results/bnp-shap-method.md) | Exploratory target selection |
| [Checksums](SHA256SUMS.txt) | SHA-256 values for the files in this snapshot |

## Privacy and data access

The public supplement omits individual case profiles and measurements from Sections S3 and S15.4. The tables report group statistics. The repository provides aggregate results and configuration settings only.

Access to [MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/), [MIMIC-IV-ECG v1.0](https://physionet.org/content/mimic-iv-ecg/1.0/), and [MIMIC-IV-ED v2.2](https://physionet.org/content/mimic-iv-ed/2.2/) is governed by PhysioNet. The external symptom analysis used emergency department encounters and triage chief complaints from MIMIC-IV-ED. Access to internal hospital records is subject to institutional and ethics requirements. This repository contains no patient-level datasets, raw ECG files, trained weights or executable training and inference code.

## File integrity

To verify a downloaded snapshot, run `sha256sum -c SHA256SUMS.txt` from the repository root using the original file bytes.
