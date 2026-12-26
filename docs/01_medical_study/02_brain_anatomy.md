# Chapter 02 — Brain Anatomy

## Learning objectives

Understand the major brain structures, cortical organization, seizure localization, and the relationship between brain anatomy and multichannel EEG analysis.

## 1. What is the brain?

![Major brain structures](../assets/images/02_brain_anatomy/brain_anatomy.png)

*Figure 1. Major anatomical structures of the human brain.*

The brain is the principal organ of the central nervous system. It processes information, coordinates bodily functions, generates behavior and supports consciousness. It contains approximately 86 billion neurons and numerous glial cells. It accounts for approximately 2% of adult body weight and around 20% of resting energy consumption.

| Structure | Main function | Project relevance |
|---|---|---|
| Cerebrum | Cognition, sensation and voluntary movement | Very high |
| Cerebellum | Balance and movement coordination | Indirect |
| Brainstem | Vital functions and arousal | Clinical relevance |
| Thalamus | Information transmission and regulation | High |
| Hypothalamus | Hormonal and physiological regulation | Indirect |
| Hippocampus | Memory formation | High |

```text
Brain
├── Cerebrum
│   ├── Cerebral cortex
│   ├── White matter
│   └── Subcortical structures
├── Diencephalon
│   ├── Thalamus
│   └── Hypothalamus
├── Cerebellum
└── Brainstem
    ├── Midbrain
    ├── Pons
    └── Medulla oblongata
```

## 2. Cerebral hemispheres

![Cerebral hemispheres](../assets/images/02_brain_anatomy/cerebral_hemispheres.png)

*Figure 2. Cerebral hemispheres and their connections.*

The cerebrum has left and right hemispheres connected by pathways including the corpus callosum. Language is often left-dominant, while spatial processing often involves right hemisphere networks. Both hemispheres participate in complex cognition.

Many motor and sensory pathways have contralateral organization. The left motor cortex predominantly controls the right side of the body, and vice versa. A focal seizure involving the left motor cortex may produce right-sided involuntary movements.

## 3. Cerebral lobes

![Cerebral lobes](../assets/images/02_brain_anatomy/cerebral_lobes.png)

*Figure 3. Major cerebral lobes.*

| Region | Main functions | Possible seizure manifestations |
|---|---|---|
| Frontal | Movement, planning, attention and behavior | Involuntary movements or speech changes |
| Parietal | Sensation and spatial perception | Tingling or altered bodily sensations |
| Temporal | Memory, hearing, emotion and language | Déjà vu, fear or altered awareness |
| Occipital | Visual processing | Flashes or visual disturbances |
| Insula | Internal bodily sensation and integration | Unusual visceral sensations |

The insula lies deep within the lateral sulcus. Seizures can propagate between regions, so symptoms alone do not reliably establish their origin.

## 4. Cerebral cortex

![Cerebral cortex](../assets/images/02_brain_anatomy/cerebral_cortex.png)

*Figure 4. Cortical organization.*

The cerebral cortex is the outer layer of the cerebrum. Scalp EEG primarily reflects collective postsynaptic activity of cortical neuronal populations.

A gyrus is a raised cortical fold; a sulcus is a groove; a fissure is a particularly deep groove. Folding increases cortical surface area.

| Gray matter | White matter |
|---|---|
| Rich in cell bodies, dendrites and synapses | Rich in myelinated axons |
| Information processing | Communication between regions |
| Cortex and deep structures | Predominantly beneath the cerebral cortex |

Most cerebral cortex is neocortex, which has six layers: molecular, external granular, external pyramidal, internal granular, internal pyramidal and multiform. The spatial organization of pyramidal neurons allows collective postsynaptic electrical fields to combine and contribute to scalp EEG.

## 5. Limbic system

![Limbic system](../assets/images/02_brain_anatomy/limbic_system.png)

*Figure 5. Limbic structures, including the hippocampus and amygdala.*

The limbic system includes interconnected structures associated with memory, emotion and motivation.

### Hippocampus

Located in the medial temporal lobe, it participates in memory formation, learning and spatial navigation. It is frequently involved in mesial temporal lobe epilepsy. Hippocampal sclerosis involves neuronal loss and gliosis. Not every patient with epilepsy has hippocampal damage.

### Amygdala

The amygdala participates in emotional processing and fear responses. Seizures involving networks that include it may produce sudden fear or unusual emotional experiences.

## 6. Thalamus

![Thalamus](../assets/images/02_brain_anatomy/thalamus.png)

*Figure 6. Anatomical location of the thalamus.*

The thalamus participates in sensory processing, attention, consciousness and sleep regulation. Reciprocal thalamocortical pathways contribute to brain rhythms. Abnormal thalamocortical activity is relevant to certain generalized epilepsies. Typical absence seizures commonly exhibit generalized spike-and-wave EEG activity around 3 Hz.

## 7. Brain anatomy and seizures

Focal seizures originate within networks limited to one hemisphere. Generalized seizures originate within and rapidly engage bilaterally distributed networks. This does not imply simultaneous activation of every neuron.

| Factor | Potential influence |
|---|---|
| Region involved | Clinical manifestations |
| Networks involved | EEG patterns |
| Source depth | Scalp EEG detectability |
| Propagation | Spatial and temporal evolution |
| Cortical orientation | Measured electrical field |

## 8. EEG electrode placement

![EEG electrode positions](../assets/images/02_brain_anatomy/eeg_brain_regions.png)

*Figure 7. International 10–20 electrode placement system.*

| Symbol | Region |
|---|---|
| Fp | Frontopolar |
| F | Frontal |
| C | Central |
| T | Temporal |
| P | Parietal |
| O | Occipital |
| z | Midline |

Odd numbers generally indicate left-side electrodes; even numbers indicate right-side electrodes. CHB-MIT includes bipolar channels such as FP1-F7, F7-T7, T7-P7 and C3-P3. A bipolar channel measures a potential difference:

$$V_{F7-T7}(t)=V_{F7}(t)-V_{T7}(t)$$

Electrical fields propagate through tissue, cerebrospinal fluid, skull and scalp. An electrode does not exclusively measure activity directly beneath it.

## 9. Connection to NeuroDetect AI

EEG has temporal and spatial dimensions. For an illustrative 23-channel recording sampled at 256 Hz, a 10-second window contains 2,560 samples per channel:

$$X\in\mathbb{R}^{23\times2560}$$

This is 58,880 numerical measurements. Actual channel configurations must be inspected before defining model inputs.

| Model | Potential application |
|---|---|
| Random Forest | Classification using extracted features |
| SVM | Classification using signal descriptors |
| CNN 1D | Learning local temporal patterns across channels |
| LSTM | Learning temporal dependencies |
| CNN-LSTM | Combining local patterns and temporal dependencies |

## 10. Scientific vocabulary

| Term | Definition |
|---|---|
| Cerebrum | Largest major division of the brain |
| Cortex | Outer layer of the cerebrum |
| Hemisphere | One of the two major cerebral halves |
| Corpus callosum | Major fiber bundle connecting hemispheres |
| Gyrus | Raised cortical fold |
| Sulcus | Groove between cortical folds |
| Hippocampus | Structure involved in memory |
| Amygdala | Structure involved in emotional processing |
| Thalamus | Structure involved in information relay and regulation |
| Contralateral | Opposite side |
| Ipsilateral | Same side |
| Seizure propagation | Spread of seizure activity through networks |

## 11. Scientific references

These are starting resources, not a completed literature review.

- [OpenStax — Anatomy and Physiology 2e](https://openstax.org/details/books/anatomy-and-physiology-2e)
- [NCBI Bookshelf — Neuroscience](https://www.ncbi.nlm.nih.gov/books/NBK10799/)
- [NINDS](https://www.ninds.nih.gov/)
- [ILAE](https://www.ilae.org/)
- [PhysioNet — CHB-MIT](https://physionet.org/content/chbmit/1.0.0/)
