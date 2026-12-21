# ISP: Biological Plausibility and Neural Representations

Computational research repository for the ISP 2026–2027 NeuroAI project.

## Research Project

**Does Biological Plausibility Improve Neural Representations?**

*A Comparison of Recurrent and Spiking Neural Networks on a Context-Dependent Cognitive Task.*

This project investigates how biological constraints, learning dynamics, and weight initialization influence the internal representations developed by artificial neural networks.

Building on preliminary comparisons of vanilla recurrent neural networks (RNNs), Dale's-law-constrained RNNs, and spiking neural networks (SNNs), we investigate the factors contributing to representational differences and their relationship to biological neural activity.

## Research Objectives

- Compare neural representations across recurrent and spiking neural network architectures.
- Investigate the influence of excitatory/inhibitory connectivity constraints.
- Evaluate biologically motivated learning mechanisms.
- Examine the effects of network initialization on generalization and robustness.
- Analyse population-level and single-unit neural activity.
- Compare model representations with prefrontal cortex (PFC) recordings.

## Project Components

| Component | Description |
|---|---|
| Baseline Models | Vanilla RNN, Dale's-law RNN and SNN |
| Initialization | Original, corrected and structured initialization |
| Learning Mechanisms | Three-factor learning and feedback alignment |
| Representation Analysis | PCA and Representational Similarity Analysis (RSA) |
| Evaluation | Cross-context generalization and robustness |
| Neural Dynamics | Single-unit analysis and Dynamical Similarity Analysis (DSA) |
| Biological Comparison | Model representations and PFC recordings |

## Repository Structure

```text
isp-bio-plausibility/
│
├── notebooks/
│   ├── baselines/
│   ├── initialization/
│   ├── learning_rules/
│   └── analysis/
│
├── src/
│   ├── models/
│   ├── learning/
│   ├── initialization/
│   └── analysis/
│
├── configs/
│   └── baseline/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Development Environment

The project uses Python and Jupyter/Google Colab notebooks for model development, training, experimentation and analysis.

Install the project dependencies using:

```bash
pip install -r requirements.txt
```

## Research Resources

- **Publication Repository:** [ISP 2026–2027 Internals](https://github.com/kelvinyelyen/isp-2026-2027-internals)
- **Research Files:** Shared Google Drive — NMA Impact Scholars

Datasets, model checkpoints and large experimental outputs are maintained in the shared Google Drive rather than committed to this repository.
