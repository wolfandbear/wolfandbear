# Alison Michan

**Applied AI Scientist** | Consultant, Colibri Group · PhD Chemistry, University of Cambridge

I build and deploy applied AI systems, from production ML models to LLM agents, drawing on a
background in battery chemistry, solid-state NMR and computational chemistry.

- 🚀 Recently built and deployed a production ML model and its API for a consulting client
- 🤖 Building an LLM agent that assigns solid-state NMR spectra of the battery SEI, automating my PhD workflow
- 🔋 Battery characterisation, modelling and algorithms
- 🧪 Computational NMR: DFT (Gaussian) shift prediction for spectral assignment
- 📈 Inventor on a granted US patent for ML anomaly detection in industrial process signals

[Google Scholar](https://scholar.google.com/citations?user=cZftWjcAAAAJ) (publications and patents) · [LinkedIn](https://www.linkedin.com/in/alison-michan-4207361/)

## Featured projects

### Interphase: an AI chemist for battery ageing · [live demo](https://adot--sei-nmr-agent-web.us-east.modal.run)
Identifies the molecules that form inside ageing lithium-ion batteries, from solid-state NMR spectra. An LLM agent
that automates my PhD workflow: given a battery's electrolyte and the peaks of a solid-state NMR
spectrum of the solid electrolyte interphase, it finds which decomposition products explain them, with structures
and literature sources for every candidate. Mistral tool calling over a curated reference library, formation rules
and an nmrshiftdb2 fragment index; exact precision/recall evaluation against published assignments; FastAPI on Modal.
Work in progress: evaluations and expert checks are still running. Source code available on request.
`Python` `Mistral` `tool calling` `FastAPI` `Modal` `RDKit` `evals`

<table>
<tr>
<td width="33%"><a href="images/interphase/home.png"><img src="images/interphase/home.png" alt="Interphase home page: lithium-ion cell with the SEI layer and battery-health curves"></a><br><sub>The problem: the SEI layer decides battery lifetime</sub></td>
<td width="33%"><a href="images/interphase/species.png"><img src="images/interphase/species.png" alt="Species the agent found in an EC/DMC SEI spectrum, with structures and literature sources"></a><br><sub>The agent's answer: molecules found, with structures and sources</sub></td>
<td width="33%"><a href="images/interphase/peak-matches.png"><img src="images/interphase/peak-matches.png" alt="Per-peak candidates from the reference library and nmrshiftdb2 fragments"></a><br><sub>Every peak: library matches and database fragments</sub></td>
</tr>
</table>

### [LFP Cell Characterisation & 2-RC Model](https://github.com/wolfandbear/Li-ion-batt-cell-model)
Characterised a ~89 Ah LiFePO₄ cell from lab data, identified a second-order equivalent-circuit
model by nonlinear least squares, and validated it on an unseen dynamic profile
(**14.8 mV MAE**). Also covers where the model breaks down at high current.
`Python` `SciPy` `pandas` `battery algorithms`

### [Reinforcement Learning + Neural Network from Scratch](https://github.com/wolfandbear/RobotLearningCode)
A Robocode tank that learns to win with Q-learning, using a backpropagation network written from
scratch in Java as the Q-function. Removing state quantisation raised the win rate from ~45% to a
**92% peak**.
`Java` `Q-learning` `backpropagation`

## Selected publications
Solid-state NMR and DFT studies of the solid electrolyte interphase (SEI) in lithium-ion batteries.
1,400+ citations ([Google Scholar](https://scholar.google.com/citations?user=cZftWjcAAAAJ)).

- [Fluoroethylene carbonate and vinylene carbonate reduction: understanding lithium-ion battery electrolyte additives and solid electrolyte interphase formation](https://pubs.acs.org/cmatex/article-abstract/28/22/8149/1484455). *Chemistry of Materials*, 2016
- [Solid electrolyte interphase growth and capacity loss in silicon electrodes](https://pubs.acs.org/doi/abs/10.1021/jacs.6b02882). *Journal of the American Chemical Society*, 2016
- [Voltage dependent solid electrolyte interphase formation in silicon electrodes: monitoring the formation of organic decomposition products](https://pubs.acs.org/doi/abs/10.1021/acs.chemmater.5b04408). *Chemistry of Materials*, 2016
- [Surface-sensitive NMR detection of the solid electrolyte interphase layer on reduced graphene oxide](https://pubs.acs.org/doi/abs/10.1021/acs.jpclett.6b02590). *Journal of Physical Chemistry Letters*, 2017 ([arXiv](https://arxiv.org/abs/1805.03068))

## Patent
- [System and method for detecting and measuring anomalies in signaling originating from components used in industrial processes](https://patents.google.com/patent/US11989010B2/en). US 11,989,010 B2, 2024 (developed at Bühler)

## Background
- **PhD, Chemistry**, University of Cambridge: *Understanding Failure Mechanisms of Silicon Electrodes in Lithium-ion Batteries* (2016)
- **M.A.Sc., Engineering Physics**, University of British Columbia: [*Nuclear magnetic resonance characterization of solid polymer electrolyte materials*](https://open.library.ubc.ca/media/download/pdf/24/1.0072863/1) (2012)
