# Chapter 06 — Seizure Classification and Diagnosis

## Learning objectives

- Distinguish the major classes of epileptic seizures.
- Recognize common clinical manifestations without assuming that every seizure causes convulsions.
- Understand the role of clinical assessment, EEG and neuroimaging in diagnosis.
- Distinguish clinical seizure classification from binary EEG seizure detection.

**Prerequisite:** [Chapter 05 — Epilepsy and Seizure Mechanisms](05_epilepsy_and_seizure_mechanisms.md).

## 1. Seizure classification

Seizure classification describes the type of event, rather than its underlying cause. The International League Against Epilepsy (ILAE) updated its seizure classification in 2025. It recognizes four main classes.

![Major classes of epileptic seizures](../assets/images/06_seizure_classification_and_diagnosis/seizure_classification.png)

*Figure 1. Major classes of epileptic seizures according to the ILAE 2025 classification.*

| Class | Description |
|---|---|
| Focal | Originates within networks limited to one hemisphere |
| Generalized | Originates within and rapidly engages bilaterally distributed networks |
| Unknown whether focal or generalized | Available evidence is insufficient to distinguish focal from generalized seizures |
| Unclassified | The event is considered epileptic, but available information does not permit classification |

The classification of a seizure is distinct from the classification of epilepsy itself. A patient may experience more than one seizure type.

## 2. Focal seizures

Focal seizures may produce motor, sensory, cognitive, emotional or autonomic manifestations. Consciousness may be preserved or impaired. The clinical manifestations depend on the networks involved, as discussed in [Chapter 02](02_brain_anatomy.md).

A focal seizure may evolve into a bilateral tonic-clonic seizure. The bilateral convulsive phase alone does not establish whether the seizure began focally or was generalized.

![Focal and generalized seizure networks](../assets/images/06_seizure_classification_and_diagnosis/focal_vs_generalized_seizures.png)

*Figure 2. Schematic comparison of focal and generalized seizure network involvement.*

## 3. Generalized seizures and clinical manifestations

| Seizure type or manifestation | Typical clinical characteristics |
|---|---|
| Absence | Brief interruption of activity or responsiveness, often with rapid recovery |
| Tonic-clonic | Tonic stiffening followed by rhythmic clonic jerking |
| Myoclonic | Brief, sudden muscle jerks |
| Tonic | Sustained increase in muscle tone |
| Clonic | Repeated rhythmic muscle jerks |
| Atonic | Sudden reduction or loss of muscle tone |

These manifestations are not sufficient by themselves to determine the seizure class. Some motor manifestations also occur in focal seizures, and not every epileptic seizure has visible motor signs.

## 4. Clinical diagnosis

Epilepsy diagnosis is a clinical process that integrates the patient's history, event descriptions, examination and appropriate investigations. An isolated abnormal EEG finding does not automatically establish epilepsy.

| Investigation | Main contribution |
|---|---|
| Clinical history and witness accounts | Event duration, manifestations, circumstances and recovery |
| Neurological examination | Identification of relevant neurological findings |
| Routine EEG | Detection of epileptiform abnormalities and support for classification |
| Video-EEG monitoring | Correlation of recorded behavior with electrical brain activity |
| Brain MRI | Identification of possible structural causes |
| Laboratory tests or ECG when indicated | Investigation of metabolic or cardiac explanations and other mimics |

A normal routine EEG does not exclude epilepsy. Conversely, epileptiform abnormalities may occur without a recorded clinical seizure. Diagnosis requires interpretation in the clinical context.

## 5. Video-EEG and seizure monitoring

![Video EEG monitoring](../assets/images/06_seizure_classification_and_diagnosis/video_eeg_monitoring.png)

*Figure 3. Video-EEG monitoring combines synchronized behavioral observations and electrical recordings.*

Video-EEG helps clinicians correlate observable manifestations with EEG changes. Prolonged monitoring can increase the opportunity to capture habitual events and support differentiation from non-epileptic events, including functional seizures and syncope.

Scalp EEG has limitations: some focal seizures, particularly those involving small or deep sources, may not produce a clear scalp EEG correlate. Movement and muscle artifacts may also obscure the recording.

## 6. Relevance to NeuroDetect AI

Clinical seizure classification and computational seizure detection are different tasks.

| Task | Output |
|---|---|
| Binary seizure detection | Seizure or non-seizure |
| Seizure type classification | A specific seizure class or type |
| Seizure prediction | Estimated risk of a future seizure |
| Clinical diagnosis | Clinical determination of epilepsy or another condition |

NeuroDetect AI focuses on the first task. For a labeled EEG segment X, the target is:

$$y \in \{0,1\}$$

where 0 denotes a non-seizure segment and 1 denotes a seizure segment according to the dataset annotation and the chosen window-labeling rules.

The planned CHB-MIT dataset provides seizure interval annotations. These annotations should not be treated as comprehensive seizure-type labels. Non-seizure segments may contain interictal abnormalities, artifacts or other non-ictal activity.

Different seizure manifestations and EEG patterns can contribute to variability between patients. Patient-independent evaluation is therefore essential. A successful detector does not establish an epilepsy diagnosis or necessarily identify the seizure type.

## 7. Key scientific vocabulary

| Term | Definition |
|---|---|
| Semiology | Observable signs and reported symptoms of an event |
| Focal seizure | Seizure originating within networks limited to one hemisphere |
| Generalized seizure | Seizure rapidly engaging bilaterally distributed networks from onset |
| Tonic | Sustained increase in muscle tone |
| Clonic | Repeated rhythmic muscle jerking |
| Myoclonic | Brief, sudden muscle jerk |
| Atonic | Sudden loss or reduction of muscle tone |
| Video-EEG | Synchronized video and EEG recording |


## 8. Scientific references

- International League Against Epilepsy (ILAE). Updated classification of epileptic seizures: Position paper of the ILAE. *Epilepsia*, 2025.
- Fisher, R. S., et al. (2014). ILAE official report: A practical clinical definition of epilepsy. *Epilepsia*, 55(4), 475–482.
- NICE. *Epilepsies in children, young people and adults*. Guideline NG217, section on diagnosis and assessment.
- [PhysioNet — CHB-MIT Scalp EEG Database](https://physionet.org/content/chbmit/1.0.0/).

