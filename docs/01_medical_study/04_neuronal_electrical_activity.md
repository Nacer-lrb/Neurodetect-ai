# Chapter 04 — Neuronal Electrical Activity

## Learning objectives

- Explain how ion gradients and membrane permeability establish the resting membrane potential.
- Describe action potentials and synaptic transmission.
- Understand excitation, inhibition and collective electrical activity.
- Connect cellular electrical mechanisms to epilepsy and scalp EEG.

**Prerequisite:** [Chapter 03 — Neurons and Glial Cells](03_neurons_and_glial_cells.md). Neuronal anatomy and glial cell classification are not repeated here.

## 1. Resting membrane potential

The membrane potential is the voltage inside a cell relative to the extracellular environment:

$$V_m = V_{inside} - V_{outside}$$

A typical resting neuronal membrane potential is approximately −70 mV, although it varies across neurons and physiological conditions. The negative sign means that the interior is electrically negative relative to the exterior. Resting does not mean electrically inactive: ion movements and active transport continue.

![Resting membrane potential](../assets/images/04_neuronal_electrical_activity/resting_membrane_potential.png)

*Figure 1. Resting membrane potential of a neuron.*
### 1.1. Ion gradients

The neuronal membrane separates fluids with different ion concentrations. The following values are illustrative, not universal.

| Ion | Inside (mM) | Outside (mM) | Main electrical relevance |
|---|---:|---:|---|
| Potassium (K⁺) | 140 | 4 | Major determinant of resting voltage |
| Sodium (Na⁺) | 12 | 145 | Major contributor to rapid depolarization |
| Chloride (Cl⁻) | 10 | 120 | Important in inhibitory signaling |
| Free calcium (Ca²⁺) | 0.0001 | 1.2 | Synaptic release and cellular signaling |

A chemical gradient favors movement from higher to lower concentration. An electrical gradient attracts ions toward opposite charges. Together they form the **electrochemical gradient**.

For potassium, the concentration gradient favors outward movement, whereas a negative intracellular voltage attracts potassium inward. At the potassium equilibrium potential, these forces balance and net potassium current is zero.

### 1.2. Ion channels and selective permeability

The lipid membrane restricts ion movement. Ion channels provide selective pathways across it.

| Channel type | Function |
|---|---|
| Leak channels | Provide baseline permeability, including potassium permeability at rest |
| Voltage-gated channels | Change opening probability with membrane voltage |
| Ligand-gated channels | Respond to chemical messengers |

At rest, many neurons are more permeable to potassium than sodium. Potassium tends to leave the cell, contributing to a negative intracellular voltage. Smaller sodium and other ionic currents also influence the resting potential.

The Nernst equation describes the equilibrium potential of an individual ion; the Goldman–Hodgkin–Katz equation relates membrane voltage to multiple ion concentrations and permeabilities under its assumptions. Detailed derivations are outside the scope of this project.

### 1.3. Sodium-potassium pump

The Na⁺/K⁺-ATPase uses energy from ATP to transport three sodium ions out of the cell and two potassium ions into it per cycle.

```text
Inside the neuron       Outside the neuron
       3 Na+  ------------------>
       2 K+   <------------------
              ATP-dependent pump
```

The pump maintains the concentration gradients over time and contributes directly to a small outward positive current. It is not the primary mechanism of rapid action potential repolarization.

![Sodium-potassium pump](../assets/images/04_neuronal_electrical_activity/sodium_potassium_pump.png)

*Figure 2. ATP-dependent transport of three Na⁺ ions out of the cell and two K⁺ ions into the cell.*
## 2. Action potential

An action potential is a regenerative change in membrane voltage. In a typical neuron, sufficient depolarization at the axon initial segment activates voltage-gated sodium channels.

![Typical neuronal action potential](../assets/images/01_nervous_system/action_potential.png)

*Figure 1. Typical neuronal action potential (reused from Chapter 01).*

| Phase | Main mechanism |
|---|---|
| Resting state | Baseline ionic permeability maintains resting voltage |
| Depolarization | Sodium entry through voltage-gated channels makes the voltage more positive |
| Repolarization | Sodium channel inactivation and increased potassium conductance restore a negative voltage |
| Afterhyperpolarization | Persistent potassium conductance may temporarily make the voltage more negative than at rest |
| Recovery | Channel states and conductances return toward resting conditions |

Threshold is not a universal fixed voltage. It depends on channel availability and recent activity. Once initiated, a typical action potential is regenerative; stronger stimulation often changes firing frequency rather than proportionally increasing spike amplitude.

The absolute refractory period prevents another typical action potential while sufficient sodium channels remain inactivated. During the relative refractory period, stronger stimulation may be needed.

Local currents activate adjacent axonal membrane regions, allowing propagation. Myelination and saltatory conduction were introduced in [Chapter 03](03_neurons_and_glial_cells.md#32-axon-and-myelin).

## 3. Synaptic transmission

At a chemical synapse, an arriving action potential opens voltage-gated calcium channels in the presynaptic terminal. Calcium entry promotes vesicle fusion and neurotransmitter release. Neurotransmitters bind receptors on the target cell, changing its conductance or intracellular signaling.

![Chemical synaptic transmission](../assets/images/03_neurons_and_glial_cells/chemical_synapse.png)

*Figure 2. Chemical synaptic transmission (reused from Chapter 03).*

Unlike action potentials, postsynaptic potentials are graded: their magnitude depends on synaptic conductance, driving force and membrane properties. Their effects can combine across time and space. Neurotransmitter action ends through mechanisms such as reuptake, degradation or diffusion.

Electrical synapses instead allow direct ionic current flow between cells through gap junctions.

## 4. Excitation and inhibition

As introduced in Chapter 03, glutamate and GABA are the principal excitatory and inhibitory neurotransmitters, respectively, in the adult cerebral cortex.

| Mechanism | Typical effect |
|---|---|
| Excitatory postsynaptic potential (EPSP) | Depolarizes the membrane and increases firing probability |
| Inhibitory postsynaptic potential (IPSP) | Often hyperpolarizes the membrane and reduces firing probability |
| Shunting inhibition | Increases membrane conductance and reduces the effect of excitatory inputs, even without substantial hyperpolarization |
| Temporal summation | Combines inputs arriving close together in time |
| Spatial summation | Combines inputs arriving at different locations |

The effect of a synapse depends on its receptor, ionic reversal potential and cellular state. Inhibition is therefore not synonymous with hyperpolarization.

Neuronal firing depends on the combined influence of synaptic inputs and intrinsic membrane properties, rather than a simple count of excitatory and inhibitory signals.

## 5. Collective electrical activity

Individual neurons generate transmembrane currents during synaptic activity and action potentials. These currents create extracellular electrical fields. When appropriately oriented cortical neurons exhibit coordinated postsynaptic activity, their fields can combine and become measurable at the scalp.

![Generation of scalp EEG signals](../assets/images/03_neurons_and_glial_cells/eeg_signal_generation.png)

*Figure 3. Collective neuronal activity and scalp EEG (reused from Chapter 03).*

| Measurement | Typical scale | Meaning |
|---|---|---|
| Resting membrane voltage | Millivolts (mV) | Voltage across one cell membrane |
| Scalp EEG voltage | Microvolts (µV) | Potential difference between recording electrodes |

A scalp EEG is not a direct recording of individual action potentials or resting membrane voltages. Source orientation, synchronization, distance and tissue conductivity influence the measured signal. Coordinated activity can occur in healthy brain rhythms as well as during seizures.

## 6. Relationship with epilepsy and NeuroDetect AI

Altered ion channel function, extracellular potassium regulation and synaptic signaling can contribute to abnormal neuronal excitability. However, no single cellular mechanism explains all epileptic seizures.

The project analyzes the measurable consequences of network activity rather than estimating individual ion concentrations or membrane potentials.

| Biological mechanism | Possible observable consequence |
|---|---|
| Altered neuronal excitability | Changes in network activity |
| Altered synchronization | Changes in EEG rhythmicity and waveform morphology |
| Recruitment of neuronal populations | Changes across channels and time |

These associations are not unique to seizures. The detection model must be evaluated on annotated EEG data from independent patients rather than relying on a presumed biological signature.

Detailed seizure mechanisms are reserved for **Chapter 05 — Epilepsy and Seizure Mechanisms** (planned). EEG acquisition, frequency bands and artifacts will be studied in Phase 02.

## 7. Key scientific vocabulary

| Term | Definition |
|---|---|
| Electrochemical gradient | Combined chemical and electrical driving forces on an ion |
| Equilibrium potential | Voltage at which an individual ion has no net passive current |
| Depolarization | Change toward a less negative or more positive membrane voltage |
| Repolarization | Return toward the resting voltage after depolarization |
| Hyperpolarization | Change toward a more negative membrane voltage |
| Refractory period | Interval of absent or reduced ability to generate another action potential |
| Summation | Combination of postsynaptic effects across space or time |
| Shunting inhibition | Reduction of excitatory voltage responses through increased conductance |



## 98 Scientific references

- Kandel, E. R., et al. (2021). *Principles of Neural Science*. 6th ed.
- Bear, M. F., Connors, B. W., & Paradiso, M. A. (2016). *Neuroscience: Exploring the Brain*. 4th ed.
- Purves, D., et al. (2018). *Neuroscience*. 6th ed.
- Buzsáki, G., Anastassiou, C. A., & Koch, C. (2012). The origin of extracellular fields and currents — EEG, ECoG, LFP and spikes. *Nature Reviews Neuroscience*, 13, 407–420.
- [OpenStax — Anatomy and Physiology 2e](https://openstax.org/details/books/anatomy-and-physiology-2e).

