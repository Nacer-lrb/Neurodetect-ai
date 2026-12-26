# Chapter 01 — The Human Nervous System

**Learning objective:** Understand the organization and communication mechanisms of the nervous system and their relevance to epilepsy and EEG analysis.

## 1. Introduction to the nervous system

![Overview of the human nervous system](../assets/images/01_nervous_system/human_nervous_system.png)

*Figure 1. Overview of the human nervous system.*

<!-- Add original image source, author, and license here. -->

The nervous system is a complex biological communication and control system that coordinates the activities of the human body.

Imagine performing a simple action, such as picking up a glass of water. Your body must detect the position of the glass, process visual information, coordinate your muscles, and continuously adjust your movements.

All these operations involve the nervous system.

It is responsible for functions such as movement, sensation, memory, learning, emotions, consciousness, and the regulation of internal organs.

### 1.1. The three fundamental functions

The nervous system performs three fundamental functions.

| Function      | Description                             | Example               |
| ------------- | --------------------------------------- | --------------------- |
| Sensory input | Collecting information                  | Detecting temperature |
| Integration   | Processing and interpreting information | Recognizing danger    |
| Motor output  | Generating an appropriate response      | Moving your hand away |

We can represent this process as a simple information-processing system:

```plaintext
       External environment
                │
                ▼
         Sensory input
                │
                ▼
     Information processing
                │
                ▼
          Motor output
                │
                ▼
             Response
```

As computer scientists, we can recognize a familiar concept: **input, processing, and output**.

However, the nervous system is much more complex than a conventional computer. It is biological, adaptive, distributed, and capable of processing many signals simultaneously.

## 2. Organization of the nervous system

![Central and peripheral nervous systems](../assets/images/01_nervous_system/central_peripheral_nervous_system.png)

*Figure 2. Central and peripheral nervous systems.*

<!-- Add original image source, author, and license here. -->

The human nervous system is divided into two major anatomical components:

- Central Nervous System (CNS).
- Peripheral Nervous System (PNS).

```plaintext
Human Nervous System
│
├── Central Nervous System (CNS)
│   ├── Brain
│   └── Spinal Cord
│
└── Peripheral Nervous System (PNS)
    ├── Peripheral nerves
    └── Ganglia
```

### 2.1. Central Nervous System (CNS)

The central nervous system consists of the brain and spinal cord.

It receives information, processes it, coordinates responses, and regulates many biological functions.

#### A. The brain

The brain is a highly complex organ composed of interconnected networks of neurons and supporting cells.

It is involved in:

| Function                 | Example                                      |
| ------------------------ | -------------------------------------------- |
| Cognition                | Thinking and reasoning                       |
| Memory                   | Storing and retrieving information           |
| Motor control            | Moving your arms and legs                    |
| Sensory processing       | Interpreting visual and auditory information |
| Emotional regulation     | Experiencing and regulating emotions         |
| Consciousness            | Awareness of yourself and your environment   |
| Physiological regulation | Regulating breathing and body temperature    |

**Why is the brain important for NeuroDetect AI?**

Epileptic seizures originate from abnormal activity within brain networks. Therefore, the brain is the primary organ involved in our research.

#### B. The spinal cord

The spinal cord is a long structure of nervous tissue located inside the vertebral column.

It transmits information between the brain and the rest of the body. It also participates in reflex responses.

For example, when you touch a hot surface, spinal reflex circuits can initiate a withdrawal response before you consciously perceive the pain.

### 2.2. Peripheral Nervous System (PNS)

The peripheral nervous system includes nerves and ganglia located outside the brain and spinal cord.

Its primary role is to connect the central nervous system to the rest of the body.

Functionally, it includes sensory and motor pathways.

```plaintext
Peripheral Nervous System
│
├── Sensory division (Afferent)
│   └── Carries information toward the CNS
│
└── Motor division (Efferent)
    ├── Somatic nervous system
    └── Autonomic nervous system
```

#### Afferent and efferent pathways

These are two important scientific terms.

| Pathway  | Direction  | Function                      |
| -------- | ---------- | ----------------------------- |
| Afferent | Body → CNS | Transmits sensory information |
| Efferent | CNS → Body | Transmits motor commands      |

#### Somatic and autonomic nervous systems

| Somatic                      | Autonomic                             |
| ---------------------------- | ------------------------------------- |
| Controls skeletal muscles    | Regulates internal organs             |
| Includes voluntary movements | Mainly involuntary regulation         |
| Walking, writing, running    | Heart rate, digestion, pupil diameter |

## 3. The cellular foundations of the nervous system

The nervous system contains two major categories of cells: neurons and glial cells.

### 3.1. Neurons

![Anatomical structure of a neuron](../assets/images/01_nervous_system/neuron_anatomy.png)

*Figure 3. Anatomical structure of a neuron.*

<!-- Add original image source, author, and license here. -->

A neuron is a specialized cell capable of receiving, processing, and transmitting information through electrical and chemical signals.

A typical neuron contains several important structures.

| Component      | Function                                              |
| -------------- | ----------------------------------------------------- |
| Dendrites      | Receive incoming signals                              |
| Soma           | Contains the nucleus and integrates signals           |
| Axon           | Conducts electrical impulses                          |
| Myelin sheath  | Increases signal conduction speed in myelinated axons |
| Axon terminals | Communicate with other cells                          |
| Synapse        | Junction through which cells communicate              |

A simplified representation of information flow is:

```plaintext
Dendrites
    │
    ▼
   Soma
    │
    ▼
   Axon
    │
    ▼
Axon terminals
    │
    ▼
  Synapse
    │
    ▼
Another cell
```

The human brain contains approximately 86 billion neurons. These neurons form interconnected networks that enable complex biological functions.

### 3.2. Glial cells

![Major types of glial cells](../assets/images/01_nervous_system/glial_cells.png)

*Figure 4. Major types of glial cells.*

<!-- Add original image source, author, and license here. -->

Glial cells are essential components of the nervous system. They support and regulate neuronal functions.

| Cell type        | Main function                                                           |
| ---------------- | ----------------------------------------------------------------------- |
| Astrocytes       | Regulate the neuronal environment                                       |
| Oligodendrocytes | Produce myelin in the CNS                                               |
| Schwann cells    | Produce myelin in the PNS                                               |
| Microglia        | Participate in immune defense                                           |
| Ependymal cells  | Line brain ventricles and participate in cerebrospinal fluid physiology |

Glial cells are also relevant to epilepsy because they participate in regulating neurotransmitters, extracellular ion concentrations, and neuronal excitability.

We will study these mechanisms in greater detail in Chapter 03.

## 4. Electrical communication in the nervous system

This is where neuroscience begins to connect directly with our artificial intelligence project.

Neurons communicate using two major forms of signaling.

| Signal     | Description                                                        |
| ---------- | ------------------------------------------------------------------ |
| Electrical | Changes in electrical potential across the cell membrane           |
| Chemical   | Communication through chemical substances called neurotransmitters |

Neurons maintain an electrical potential difference between the inside and outside of their membranes.

This potential difference is influenced by charged particles called **ions**.

| Ion       | Chemical notation |
| --------- | ----------------- |
| Sodium    | Na⁺               |
| Potassium | K⁺                |
| Calcium   | Ca²⁺              |
| Chloride  | Cl⁻               |

The movement of these ions across neuronal membranes contributes to electrical signaling.

Two fundamental concepts will be studied later:

**Resting membrane potential:** the electrical potential difference across the membrane when a neuron is in its resting state, often approximately −70 mV.

**Action potential:** a rapid, temporary change in membrane potential that allows a neuron to transmit an electrical impulse along its axon.

These electrical mechanisms are part of the biological foundation of brain activity.

![Typical neuronal action potential](../assets/images/01_nervous_system/action_potential.png)

*Figure 5. Typical neuronal action potential.*

<!-- Add original image source, author, and license here. -->

## 5. From individual neurons to brain networks

A single neuron can receive signals from many other neurons.

Together, interconnected neurons form biological neural networks.

```plaintext
Neuron A ──────┐
               │
Neuron B ──────┼────► Neuron D ────► Neuron E
               │
Neuron C ──────┘
```

Neuronal networks continuously regulate their activity through excitation and inhibition.

| Mechanism  | Effect                                          |
| ---------- | ----------------------------------------------- |
| Excitation | Increases the likelihood of neuronal activation |
| Inhibition | Decreases the likelihood of neuronal activation |

Healthy brain function depends on complex regulatory mechanisms that maintain appropriate neuronal activity.

Disruptions in these mechanisms can contribute to epileptic seizures. However, epilepsy cannot be explained solely by an imbalance between excitation and inhibition; its underlying mechanisms are more complex and vary between patients.

## 6. Introduction to epileptic seizures

An epileptic seizure is a transient occurrence of signs or symptoms caused by abnormal excessive or synchronous neuronal activity in the brain.

Let us examine the important terms in this definition.

| Term        | Meaning                                 |
| ----------- | --------------------------------------- |
| Transient   | Temporary                               |
| Abnormal    | Different from physiological activity   |
| Excessive   | Unusually intense neuronal activity     |
| Synchronous | Neurons exhibiting coordinated activity |
| Neuronal    | Related to neurons                      |

During an epileptic seizure, abnormal activity within brain networks may interfere with normal neurological functions.

Depending on the brain regions involved, a person may experience involuntary movements, unusual sensations, altered awareness, behavioral changes, or loss of consciousness.

Not every epileptic seizure causes convulsions.

We will investigate the biological mechanisms and clinical manifestations of seizures in Chapters 09, 10, and 11.

## 7. From neuroscience to EEG

Electroencephalography (EEG) is a technique used to record variations in electrical potential associated with brain activity.

Scalp EEG primarily reflects the combined postsynaptic activity of populations of cortical neurons rather than individual neuronal action potentials.

![Origin of scalp EEG signals](../assets/images/01_nervous_system/eeg_signal_generation.png)

*Figure 6. Origin of scalp EEG signals.*

<!-- Add original image source, author, and license here. -->

Electrodes placed on the scalp measure small electrical potential differences, typically expressed in microvolts (µV).

The recorded signals can then be amplified, digitized, stored, and analyzed computationally.

![Scalp electrodes and multichannel EEG recording](../assets/images/01_nervous_system/eeg_recording.png)

*Figure 7. Scalp electrodes and multichannel EEG recording.*

<!-- Add original image source, author, and license here. -->

### 7.1. The complete NeuroDetect AI connection

```plaintext
BIOLOGY
│
├── Nervous system
├── Brain
├── Neurons
├── Ion movements
└── Neuronal network activity
         │
         ▼
MEDICAL INSTRUMENTATION
│
├── EEG electrodes
├── Electrical measurements
└── Signal digitization
         │
         ▼
MATHEMATICS
│
├── Digital signals
├── Signal processing
├── Frequency analysis
└── Feature extraction
         │
         ▼
ARTIFICIAL INTELLIGENCE
│
├── Machine Learning
├── Deep Learning
└── Classification
         │
         ▼
NEURODETECT AI
│
└── Automatic seizure detection
```

This is the complete scientific chain underlying our project.

Our AI model will not directly observe individual neurons. It will analyze numerical measurements that indirectly reflect collective neuronal activity.

## 8. Biological versus artificial neural networks

Since we are studying artificial intelligence, it is useful to introduce this distinction.

| Biological neural network       | Artificial neural network        |
| ------------------------------- | -------------------------------- |
| Biological neurons              | Mathematical computational units |
| Synapses                        | Numerical weights                |
| Electrical and chemical signals | Numerical values                 |
| Neuronal activation             | Activation functions             |
| Synaptic plasticity             | Parameter optimization           |
| Biological learning             | Algorithmic training             |

Artificial neural networks are loosely inspired by biological nervous systems, but they are not accurate reproductions of the human brain.

## 9. Key scientific vocabulary

Add these terms progressively to your `glossary.md` file.

| Term                      | Abbreviation | Definition                                             |
| ------------------------- | ------------ | ------------------------------------------------------ |
| Central Nervous System    | CNS          | Brain and spinal cord                                  |
| Peripheral Nervous System | PNS          | Nervous structures outside the CNS                     |
| Neuron                    | —            | Specialized signaling cell                             |
| Glial cell                | —            | Cell that supports and regulates nervous tissue        |
| Synapse                   | —            | Communication junction between cells                   |
| Neurotransmitter          | —            | Chemical messenger involved in neuronal communication  |
| Membrane potential        | —            | Electrical potential difference across a cell membrane |
| Action potential          | AP           | Rapid change in membrane potential                     |
| Excitation                | —            | Increased likelihood of neuronal activation            |
| Inhibition                | —            | Reduced likelihood of neuronal activation              |
| Electroencephalography    | EEG          | Recording of brain-related electrical activity         |
| Epileptic seizure         | —            | Transient event caused by abnormal neuronal activity   |

## 10. Scientific references

Use these resources to support your study.

| Resource                                                                                                                    | Research topic                          |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| [OpenStax — Anatomy and Physiology 2e](https://openstax.org/details/books/anatomy-and-physiology-2e) | Nervous system anatomy and physiology   |
| [Neuroscience — NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK10799/)                        | Neurons and electrical signaling        |
| [National Institute of Neurological Disorders and Stroke](https://www.ninds.nih.gov/)                | Neuroscience and neurological disorders |
| [International League Against Epilepsy](https://www.ilae.org/)                                       | Epilepsy and seizure definitions        |
| [World Health Organization — Epilepsy](https://www.who.int/news-room/fact-sheets/detail/epilepsy)    | Medical overview of epilepsy            |

These references are starting points for further study, not a completed literature review.

