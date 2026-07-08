# Olfaction ImageNet Odor Atlas

**A standardised multimodal odor atlas workflow for molecular smell representation learning.**

This repository contains a Jupyter notebook that simulates a public, standardised odor-event atlas designed to illustrate how the field could create an **ImageNet moment for olfaction**. The workflow links molecular structure, mixture context, sensor-array responses, receptor-like biological signals, perceptual descriptors, real-world domains, and uncertainty-aware deployment metrics.
<img width="1536" height="1024" alt="Olfaction" src="https://github.com/user-attachments/assets/9c333687-13c4-4081-992b-000ad8c37579" />
## Project goal

The aim is to prototype the computational architecture for a global odor atlas that teaches AI how molecular structure becomes biological smell, sensor signal, and real-world meaning.

The decisive test is generalisation. A model should be able to encounter a new molecule, a new mixture, a new sensor batch, a new lab, or a new biological sample and still place it meaningfully in odor space.

## What the notebook demonstrates

- Standardised odor-event schema
- Shared sample-handling metadata
- Validated sensor calibration standards
- Synthetic single-molecule and mixture odor events
- Clinical, food, environmental, and safety validation domains
- GC-MS-like feature simulation
- Electronic-nose sensor-array simulation
- Sensor drift, humidity, temperature, lab, and batch effects
- Receptor-like biological response vectors
- Perceptual descriptor prediction
- Multimodal odor embeddings
- Open odor-embedding API prototype
- Benchmark leaderboards
- Leave-lab-out generalisation
- Leave-sensor-batch-out generalisation
- Leave-molecule-out generalisation
- Mixture generalisation
- Uncertainty estimates for deployment triage

## Notebook

```text
imagenet_moment_for_olfaction_standardised_odor_atlas.ipynb
```

## Scientific basis

The simulated data are not real patient, commercial, or unpublished data. Values and biological assumptions are benchmarked from peer-reviewed olfaction, electronic-nose, VOC, and molecular-representation-learning literature indexed in journal references, including work on olfactory receptor coding, the DREAM Olfaction Prediction Challenge, principal odor-map representation learning, electronic-nose machine learning, sensor drift, and volatile organic compound profiling.

## Suggested environment

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install numpy pandas scikit-learn matplotlib scipy jupyter
jupyter notebook
```

Optional packages can be added later for richer cheminformatics and deep learning workflows:

```bash
pip install rdkit-pypi xgboost shap umap-learn torch
```

## Repository structure

```text
.
├── README.md
├── .gitignore
└── imagenet_moment_for_olfaction_standardised_odor_atlas.ipynb
```

## Citation note

This repository is a research and demonstration. Cite the original scientific journal-indexed literature and clearly state that the notebook uses simulated datasets benchmarked from published ranges.
