# Canonical DyNeMo

Pre-trained [DyNeMo](https://osl-dynamics.readthedocs.io) models of MEG brain network dynamics, trained on 190 hours of source-reconstructed MEG from 583 subjects across 11 datasets and 15 sites. Models are provided for two parcellations: the 54-region Desikan-Killiany atlas (DK54) and the 38-region Giles atlas (Giles38). They can be applied to new MEG data without retraining: the [tutorial](tutorial.ipynb) shows how.

![Networks of the DK54 models from 4 to 10 modes](figures/dk54/networks_summary_own-scale.png)

## Models

There is one model for each number of modes, in `models/<parcellation>/modes-<K>/`: 4 to 10 modes for DK54 and 6 to 8 modes for Giles38. At each K, ten models were trained from different random seeds, and the one whose networks agree best with the other nine (the consensus run) is provided here.

**DK54**

| Modes | Agreement between runs (mean r) | Free energy, training set | Free energy, held-out sessions |
|---|---|---|---|
| 4 | 0.98 | 225.15 | 225.59 |
| 5 | 0.89 | 224.60 | 225.05 |
| 6 | 0.78 | 224.23 | 224.69 |
| 7 | 0.72 | 223.81 | 224.27 |
| 8 | 0.72 | 223.45 | 223.91 |
| 9 | 0.64 | 223.11 | 223.57 |
| 10 | 0.65 | 222.68 | 223.12 |

**Giles38**

| Modes | Agreement between runs (mean r) | Free energy, training set | Free energy, held-out sessions |
|---|---|---|---|
| 6 | 0.78 | 156.76 | 157.14 |
| 7 | 0.81 | 156.27 | 156.66 |
| 8 | 0.68 | 155.92 | 156.31 |

Agreement between runs is the mean correlation of the matched power maps over the 45 pairs of the ten runs. The held-out free energy keeps improving as K increases, so free energy alone does not pick a number of modes. Free energies are not comparable between parcellations, which have different numbers of channels. The summary figures show how the networks split as K increases: DK54 ([own colour scales](figures/dk54/networks_summary_own-scale.png), [shared scale](figures/dk54/networks_summary.png)) and Giles38 ([own colour scales](figures/giles38/networks_summary_own-scale.png), [shared scale](figures/giles38/networks_summary.png)).

Each model directory contains:

- `config.yml` and `model.weights.h5`: the model, loaded with `osl_dynamics.models.load`.
- `power_maps.npy`: the group power maps (1-45 Hz) of the model on its training data, from regression spectra, shape (n_modes, n_parcels).

## Training data

| Dataset | System | Sessions | Subjects | Hours |
|---|---|---|---|---|
| MEG-UK | CTF, Elekta | 672 | 249 | 81.5 |
| COGITATE | Elekta | 194 | 85 | 28.3 |
| MOUS | CTF | 103 | 68 | 20.4 |
| Cam-CAN | Elekta | 184 | 62 | 20.4 |
| WAND | CTF | 149 | 62 | 20.4 |
| Wakeman & Henson | Elekta | 51 | 17 | 5.7 |
| Cichy | Elekta | 14 | 14 | 4.7 |
| SMN4Lang | Elekta | 44 | 11 | 3.7 |
| ForrestGump-MEG | CTF | 21 | 10 | 3.3 |
| THINGS-MEG | CTF | 16 | 4 | 1.3 |
| LibriBrain | Elekta | 2 | 1 | 0.3 |
| **Total** | | **1,450** | **583** | **189.9** |

The sessions were drawn from a pool of 1,069 hours so that every site contributes equal hours where it can, with at most 20 minutes per subject. About 21% of the data is resting state and the rest is task. Subjects are adults aged 18-83 (where recorded). A further 20 hours from 63 different subjects were held out for the free energy above. The Giles38 models were trained on the same sessions except two MOUS sessions (1,448 sessions, 581 subjects, 189.5 hours).

## Preparing new data

The models expect parcel time courses processed the same way as the training data. All datasets were processed with [osl-dynamics](https://github.com/OHBA-analysis/osl-dynamics):

1. **Preprocessing** (Elekta data MaxFiltered): notch filter at the mains frequency and its first harmonic (50 and 100 Hz, or 60 and 120 Hz), band-pass filter at 0.5-80 Hz (5th-order Butterworth IIR), resample to 250 Hz, and annotate bad segments and channels (`osl_dynamics.meeg.preproc.detect_bad_segments` and `detect_bad_channels`).
2. **Source reconstruction**: single-layer forward model on an 8 mm grid (`rhino.forward_model`), then an LCMV beamformer (`source_recon.lcmv_beamformer`), using magnetometers and gradiometers with rank 60 for Elekta and axial gradiometers with rank 100 for CTF.
3. **Parcellation** with symmetric orthogonalisation (`parcellation.parcellate_lcmv`), saved as a FIF file (`parcellation.save_as_fif`). Bad segments are left out. The atlas is `atlas-DK_nparc-54_space-MNI_res-8x8x8.nii.gz` for DK54 or `atlas-Giles_nparc-38_space-MNI_res-8x8x8.nii.gz` for Giles38.
4. **Sign flipping** to the template in `preparation/<parcellation>/sflip_template.npy` (see the tutorial).
5. **Preparation**: time-delay embedding (15 lags), PCA onto the components in `preparation/<parcellation>/pca_components.npy`, then standardisation and whitening of each session (see the tutorial).

Steps 4 and 5 are in the tutorial. Steps 1-3 follow the standard osl-dynamics MEG pipeline with the settings above.

## Installation

Install osl-dynamics by following its [installation page](https://osl-dynamics.readthedocs.io/en/latest/install/index.html), then clone this repository:

```bash
git clone https://github.com/OHBA-analysis/Canonical-DyNeMo.git
```

## Quick start

```python
import numpy as np
from osl_dynamics.data import Data
from osl_dynamics.models import load

data = Data(files, picks="misc", reject_by_annotation="omit", sampling_frequency=250)
data.prepare({
    "tde_pca": {"n_embeddings": 15, "pca_components": np.load("preparation/dk54/pca_components.npy")},
    "standardize": {},
    "whiten": {},
})
model = load("models/dk54/modes-06")
alpha = model.get_alpha(data)
```

`files` are sign-flipped DK54 parcel FIF files (see the [tutorial](tutorial.ipynb)). For Giles38, use Giles38 parcel files and replace `dk54` with `giles38` in the paths.

## Repository layout

```
models/
    dk54/modes-<K>/            DK54 model for K modes (K = 04-10)
    giles38/modes-<K>/         Giles38 model for K modes (K = 06-08)
preparation/
    dk54/
        pca_components.npy     PCA basis, (810, 162): 54 parcels x 15 lags -> 162 components
        sflip_template.npy     sign-flipping template, (810, 810)
    giles38/
        pca_components.npy     PCA basis, (570, 114): 38 parcels x 15 lags -> 114 components
        sflip_template.npy     sign-flipping template, (570, 570)
figures/<parcellation>/        how the networks split as the number of modes increases
tutorial.ipynb                 applying a model to new data
```
