
# Chapter 07 — EEG and Artificial Intelligence in Epilepsy

## Learning objectives

- Explain the clinical role and limitations of EEG in epilepsy.
- Distinguish seizure detection, prediction and epilepsy diagnosis.
- Understand how machine learning and deep learning can support EEG analysis.
- Identify the requirements of a reliable seizure detection experiment.

**Prerequisites:** [Chapter 04 — Neuronal Electrical Activity](04_neuronal_electrical_activity.md), [Chapter 05 — Epilepsy and Seizure Mechanisms](05_epilepsy_and_seizure_mechanisms.md), and [Chapter 06 — Seizure Classification and Diagnosis](06_seizure_classification_and_diagnosis.md).

## 1. Clinical role of EEG

EEG provides a non-invasive measurement of brain-related electrical activity. Its biological origin was introduced in Chapter 04; this chapter focuses on its clinical and computational interpretation.

In epilepsy, EEG can support diagnosis, seizure classification, monitoring and treatment assessment. Clinicians interpret EEG together with the patient's history, clinical manifestations and other investigations.

| Observation | Clinical significance |
|---|---|
| Interictal epileptiform discharges | May support an epilepsy diagnosis but do not necessarily indicate an ongoing seizure |
| Ictal EEG activity | May provide evidence of an ongoing electrographic seizure |
| No epileptiform abnormalities | Does not exclude epilepsy |
| Artifacts | May obscure or resemble pathological activity |

A routine EEG samples a limited recording period. Prolonged monitoring may increase the opportunity to capture relevant events. Some seizures have no clearly identifiable scalp EEG correlate.

## 2. Why automate EEG analysis?

Long multichannel recordings can require substantial expert review. Automatic analysis can help identify intervals that deserve closer inspection, but it does not replace clinical interpretation.

![Clinical EEG recording](../assets/images/01_nervous_system/eeg_recording.png)

*Figure 1. Scalp EEG acquisition, reused from Chapter 01.*

An automated detector must distinguish seizure-related activity from physiological rhythms, interictal abnormalities and artifacts. Non-seizure EEG is therefore not necessarily normal EEG.

## 3. Detection, prediction and diagnosis

| Task | Objective | NeuroDetect AI scope |
|---|---|---|
| Seizure detection | Identify an ongoing seizure or locate seizure intervals retrospectively | Yes |
| Seizure prediction | Anticipate a future seizure before its onset | No |
| Epilepsy diagnosis | Determine whether a patient has epilepsy using clinical evidence | No |
| Seizure classification | Identify the seizure type | Not part of the initial binary task |

![Seizure detection and prediction timeline](../assets/images/07_eeg_and_ai_in_epilepsy/seizure_detection_vs_prediction.png)

*Figure 2. Conceptual distinction between prediction before seizure onset and detection during seizure activity.*

NeuroDetect AI initially focuses on retrospective binary classification of annotated scalp EEG segments. A real-time alerting system would additionally require causal processing, latency evaluation and prospective validation.

## 4. Automatic seizure detection pipeline

A supervised learning system learns from EEG examples associated with reference annotations.

```text
Annotated EEG recordings
          ↓
Patient-disjoint data partitioning
          ↓
Preprocessing and segmentation
          ↓
Feature extraction (ML) or signal representation (DL)
          ↓
Model training and validation
          ↓
Independent test evaluation
          ↓
Experimental seizure detection
```

![Machine learning and deep learning EEG classification pipeline](../assets/images/07_eeg_and_ai_in_epilepsy/eeg_ai_pipeline.png)

*Figure 3. Conceptual EEG classification workflow comparing feature-based machine learning and deep learning.*

### 4.1. Classical machine learning

Classical approaches can use explicitly calculated descriptors of EEG segments, such as statistical measures, spectral power and signal complexity. Candidate classifiers include logistic regression, random forest and support vector machines.

### 4.2. Deep learning

Deep learning can learn representations from multichannel EEG windows or transformed signals. Candidate architectures include one-dimensional convolutional neural networks (CNNs), recurrent models such as LSTMs, and hybrid architectures.

Neither approach is assumed to be superior. Model selection must depend on validation evidence under comparable experimental conditions.

## 5. Experimental formulation

Let an EEG segment be represented by:

$$X \in \mathbb{R}^{C \times T}$$

where $C$ is the number of channels and $T$ is the number of samples per channel.

The reference label is:

$$y \in \{0,1\}$$

where 0 denotes a non-seizure segment and 1 denotes a seizure segment, according to predefined annotation and boundary rules.

A classifier produces a seizure score $s=f_\theta(X)$. A threshold selected using validation data converts that score into a binary decision. A score should not be interpreted as a calibrated probability unless calibration has been assessed.

The planned dataset is CHB-MIT. Actual channel configurations, recording durations and annotations must be inspected before defining the final input representation.

## 6. Scientific evaluation and limitations

| Challenge | Experimental response |
|---|---|
| Patient variability | Use patient-disjoint training, validation and test sets |
| Class imbalance | Report sensitivity, precision and other imbalance-aware metrics |
| Data leakage | Keep overlapping windows and recordings from the same patient within one partition |
| False alarms | Evaluate event-level false alarms per hour of monitored non-seizure time |
| Missed seizures | Evaluate event-level seizure sensitivity |
| Detection delay | Measure latency for matched events under a defined detection protocol |
| Limited generalization | Report dataset limitations and patient-level variability |

High window-level accuracy alone is insufficient. A detector can achieve high accuracy by predicting the majority non-seizure class while missing clinically relevant events.

The test set must remain untouched during model and threshold selection. The same patient splits and comparable evaluation conditions should be used for ML and DL.

## 7. Relevance to NeuroDetect AI

The research question is whether deep learning improves seizure detection compared with classical machine learning under the same patient-independent evaluation protocol.

The intended output is a research prototype that highlights suspected seizure intervals in EEG recordings. Its predictions are not autonomous diagnoses or treatment recommendations. Clinical deployment would require additional validation and appropriate regulatory and clinical oversight.

The next phase will cover EEG acquisition, electrode placement, montages, brain rhythms, ictal patterns and artifacts. Signal processing and model implementation will follow in later phases.

## 8. Key scientific vocabulary

| Term | Definition |
|---|---|
| Seizure detection | Identification of seizure activity during or after its occurrence |
| Seizure prediction | Estimation of future seizure occurrence before onset |
| Reference annotation | Recorded expert or dataset label used for evaluation |
| Patient-independent evaluation | Evaluation on patients excluded from model development |
| False alarm | Detected event not matched to a reference seizure under the evaluation rules |
| Detection delay | Time difference between reference onset and matched detection |
| Data leakage | Unintended transfer of information from evaluation data into model development |


## 9. Scientific references

- [International League Against Epilepsy (ILAE)](https://www.ilae.org/).
- [PhysioNet — CHB-MIT Scalp EEG Database](https://physionet.org/content/chbmit/1.0.0/).
- Shoeb, A. H. (2009). *Application of Machine Learning to Epileptic Seizure Onset Detection and Treatment*. PhD thesis, Massachusetts Institute of Technology.
- Tzallas, A. T., Tsipouras, M. G., & Fotiadis, D. I. (2009). Epileptic seizure detection in EEGs using time-frequency analysis. *IEEE Transactions on Information Technology in Biomedicine*, 13(5), 703–710.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*. MIT Press.
