# Chapter 05 — Epilepsy and Seizure Mechanisms

## Learning objectives

- Distinguish epilepsy from an epileptic seizure.
- Identify major etiological categories and risk factors.
- Explain seizure initiation, synchronization and propagation.
- Distinguish epileptogenesis from ictogenesis.
- Understand the implications for EEG-based seizure detection.

**Prerequisites:** [Chapter 02 — Brain Anatomy](02_brain_anatomy.md) and [Chapter 04 — Neuronal Electrical Activity](04_neuronal_electrical_activity.md).

## 1. Epilepsy versus epileptic seizures

An epileptic seizure is a transient event resulting from abnormal excessive or synchronous neuronal activity. Epilepsy is a disease of the brain characterized by an enduring predisposition to epileptic seizures.

According to the 2014 ILAE practical clinical definition, epilepsy can be diagnosed in any of the following circumstances:

- At least two unprovoked (or reflex) seizures occurring more than 24 hours apart.
- One unprovoked (or reflex) seizure and a probability of further seizures of at least 60% over the following 10 years.
- Diagnosis of an epilepsy syndrome.

| Concept | Meaning |
|---|---|
| Epileptic seizure | A transient event |
| Epilepsy | A disease associated with an enduring seizure predisposition |
| Acute symptomatic seizure | A seizure occurring in close temporal association with an acute systemic or brain insult |
| Unprovoked seizure | A seizure without an identified immediate acute provoking insult |

A single acute symptomatic seizure does not by itself establish epilepsy. Conversely, a person with epilepsy may have long periods without seizures.

## 2. Causes and risk factors

The ILAE recognizes six broad etiological categories. More than one category may apply to the same patient.

| Etiology | Example |
|---|---|
| Structural | Stroke, cortical malformation or traumatic brain injury |
| Genetic | Pathogenic variants affecting neuronal function |
| Infectious | Neurocysticercosis or consequences of encephalitis |
| Metabolic | Certain inherited metabolic disorders |
| Immune | Autoimmune encephalitis |
| Unknown | No established cause after available evaluation |

A risk factor increases the probability of a condition but does not necessarily cause it. Previous brain injury and family history may increase epilepsy risk. Sleep deprivation or missed antiseizure medication may precipitate seizures in susceptible individuals without being the underlying cause of epilepsy.

## 3. Neuronal hyperexcitability

Hyperexcitability refers to an increased tendency of neurons or networks to generate electrical activity in response to inputs.

Building on [Chapter 04](04_neuronal_electrical_activity.md), altered ion channel function, impaired inhibitory signaling, increased excitatory drive and disturbed extracellular ion regulation can contribute to hyperexcitability.

![Neuronal hyperexcitability](../assets/images/05_epilepsy_and_seizure_mechanisms/neuronal_hyperexcitability.png)

*Figure 1. Comparison of normal neuronal excitability and neuronal hyperexcitability.*
Hyperexcitability is not sufficient on its own to establish a seizure. Network connectivity, timing and regulatory mechanisms also influence whether abnormal activity becomes self-sustaining.

## 4. Abnormal neuronal synchronization

Synchronization describes coordinated activity among neuronal populations. Physiological synchronization occurs during normal brain rhythms and sleep.

During some seizures, abnormal coordination allows electrical activity to recruit additional neuronal populations and produce prominent extracellular fields. However, seizure onset may also involve low-amplitude fast activity, and synchronization can change throughout a seizure.

Consequently, neither increased EEG amplitude nor increased synchronization alone is a reliable universal seizure marker.

## 5. Seizure initiation, propagation and termination

A seizure is a dynamic network event rather than a static electrical abnormality.

| Stage | Biological interpretation |
|---|---|
| Initiation | A network transitions into seizure activity |
| Evolution | Electrical activity changes in frequency, morphology or spatial organization |
| Propagation | Additional neuronal populations may become involved |
| Termination | Network mechanisms bring seizure activity to an end |
| Recovery | Brain activity returns toward its previous state, sometimes with transient abnormalities |

![Seizure propagation](../assets/images/05_epilepsy_and_seizure_mechanisms/seizure_propagation.png)

*Figure 2. Propagation of epileptic activity through interconnected neuronal networks.*
Not all seizures spread widely. Inhibitory networks can restrict recruitment, and termination may involve several interacting mechanisms, including changes in synaptic transmission and intrinsic neuronal excitability.

Clinical manifestations depend on the networks involved, as introduced in [Chapter 02](02_brain_anatomy.md).

## 6. Epileptogenesis versus ictogenesis

| Process | Definition | Timescale |
|---|---|---|
| Epileptogenesis | Development of an enduring predisposition to epileptic seizures | Variable, potentially months or years |
| Ictogenesis | Processes leading to the generation of an individual seizure | Around the transition into seizure activity |

For example, a brain injury may initiate long-term changes in neuronal networks that increase seizure susceptibility. This is distinct from the immediate mechanisms responsible for an individual seizure.

NeuroDetect AI targets the detection of seizure activity, not the prediction of epilepsy development or future seizures.

## 7. Relationship with EEG

As explained in [Chapter 03](03_neurons_and_glial_cells.md), scalp EEG indirectly reflects collective neuronal electrical activity.

During a seizure, observable EEG changes may include:

- Evolution of rhythmic activity and frequency.
- Changes in amplitude and waveform morphology.
- Changes in the spatial distribution of activity across channels.



![Non-seizure and ictal EEG](../assets/images/05_epilepsy_and_seizure_mechanisms/normal_vs_ictal_eeg.png)

*Figure 3. Comparison of non-seizure and ictal EEG activity.*
These changes are not universal. Some seizures have no clear scalp EEG correlate, and non-seizure recordings may contain epileptiform abnormalities or artifacts. Non-seizure therefore does not mean normal.

Detailed EEG patterns, acquisition and artifacts will be studied in Phase 02.

## 8. Relevance to NeuroDetect AI

The project aims to distinguish annotated seizure and non-seizure EEG segments, rather than diagnose epilepsy or identify its underlying cause.

For an EEG segment represented by a matrix of channels and time samples, the target label is:

$$y \in \{0,1\}$$

| Label | Meaning |
|---|---|
| 0 | Non-seizure segment under the defined annotation policy |
| 1 | Seizure segment under the defined annotation policy |

Windows overlapping seizure boundaries require an explicit labeling policy, to be defined during preprocessing.

Seizure patterns vary between patients and within the same patient. Patient-independent evaluation is therefore essential to assess generalization. Event-level sensitivity, false alarms per hour and detection delay will complement segment-level classification metrics.

## 9. Scientific vocabulary

| Term | Definition |
|---|---|
| Etiology | Underlying cause of a disease |
| Acute symptomatic seizure | Seizure associated with an acute systemic or brain insult |
| Ictogenesis | Generation of an individual seizure |
| Epileptogenesis | Development of an enduring seizure predisposition |
| Recruitment | Involvement of additional neuronal populations in ongoing activity |
| Ictal | Relating to the seizure period |


## 10. Scientific references

- Fisher, R. S., et al. (2014). ILAE official report: A practical clinical definition of epilepsy. *Epilepsia*, 55(4), 475–482. DOI: 10.1111/epi.12550.
- Scheffer, I. E., et al. (2017). ILAE classification of the epilepsies: Position paper of the ILAE Commission for Classification and Terminology. *Epilepsia*, 58(4), 512–521. DOI: 10.1111/epi.13709.
- Beghi, E., et al. (2010). Recommendation for a definition of acute symptomatic seizure. *Epilepsia*, 51(4), 671–675. DOI: 10.1111/j.1528-1167.2009.02285.x.
- Jiruska, P., et al. (2013). Synchronization and desynchronization in epilepsy: controversies and hypotheses. *The Journal of Physiology*, 591(4), 787–797.
- Kandel, E. R., et al. (2021). *Principles of Neural Science*. 6th ed.

