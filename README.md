# Protein Contact-Map Classification

This project trains a compact convolutional neural network to classify 89 × 89
binary protein contact maps into six RRM conformational states: `F`, `U`, `PF`,
`MFH`, `MFB`, and `MFBH`.

The complete workflow is in
[`deep-learning-dataset.ipynb`](deep-learning-dataset.ipynb): dataset checks,
class exploration, representative contact maps, model construction, stratified
train/validation/test splitting, class-weighted training, and evaluation plots.

## Setup

Python 3.11 or 3.12 is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Open `deep-learning-dataset.ipynb` and run the cells in order.

## Dataset

Simulation data are intentionally excluded from Git because they can be large
and may have separate sharing requirements. By default, place them under:

```text
data/contact_map/
├── em_prot.pdb
└── contact_maps_3000/
    ├── dssp/ref.dat
    └── npy/
        ├── all_frames_labels.dat
        ├── ref.npy
        └── contact_*.npy
```

The notebook expects 2,999 labeled `contact_*.npy` arrays plus `ref.npy`; every
array must have shape `(89, 89)` and contain binary values. The paths to the PDB
and DSSP reference files follow the layout used by the original analysis.

To keep the data elsewhere, set an absolute path before starting Jupyter:

```bash
export CONTACT_MAP_DATA_DIR=/path/to/contact_maps/npy
jupyter lab
```

## Reproducibility notes

- The random seed is fixed at `42`.
- The split contains 2,099 training, 450 validation, and 450 test frames.
- The split is stratified by conformational class.
- Raw data, trained models, checkpoints, and local notebook state are ignored.
- Random frame splitting may leak information between temporally adjacent MD
  frames; trajectory-block splitting is recommended for a stronger final study.

## GitHub checks

GitHub Actions validates the notebook JSON and checks its code cells for Python
syntax errors. It does not train the model because the simulation dataset is not
stored in this repository.

## Citations

The RRM molecular-dynamics simulations and their structural analyses underlying
  this dataset are described in:

  > K. Rahimi, A. Gupta, K. Malekzadeh, and G. H. Zerze,
  > “Stabilizing Effect of Neighboring Disordered RGG Domain on the Folded State
  > of FUS-RRM,” *The Journal of Physical Chemistry B*, vol. 130, no. 27,
  > pp. 6773–6781, 2026.
  > https://doi.org/10.1021/acs.jpcb.6c02052

  If you use the simulation data, contact maps, or conformational-state definitions
  from this repository, please cite the paper above.

  The convolutional neural-network workflow presented in this repository was
  developed separately and is not part of the analyses reported in that paper.
