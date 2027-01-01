# Canonical Dynamic Network Modes

Pre-trained [DyNeMo](https://osl-dynamics.readthedocs.io/en/latest/user_guide/models/dynemo.html) models of MEG brain network dynamics, trained on 200 hours of source-reconstructed, parcellated MEG from 618 subjects across 11 datasets and 15 sites. They can be used to infer the same networks in your own MEG data, without training a model: see the [tutorial](tutorial.ipynb).

![Networks of the Glasser52 models from 4 to 9 modes](figures/glasser52/networks_summary.png)

## Models

Models are provided for three parcellations: the 54-region Desikan-Killiany atlas (DK54), the 52-region Glasser atlas (Glasser52) and the 38-region Giles atlas (Giles38). There is one model for each parcellation and number of modes from 4 to 9, in `models/<parcellation>/modes-<K>/`. At each K, ten models were trained from different random seeds, and the one whose networks agree best with the other nine (the consensus run) is provided here.

The modes are in the same anatomical order in every model: roughly from the back of the brain to the front, with the background mode (a small, widespread power decrease) last. With 6 modes they are visual, sensorimotor, right temporal, left temporal, frontal and background. When a network splits, its modes stay next to each other.

The summary figures show how the networks split as K increases, with the modes numbered from left to right: [DK54](figures/dk54/networks_summary.png), [Glasser52](figures/glasser52/networks_summary.png), [Giles38](figures/giles38/networks_summary.png).

Each model directory contains:

- `config.yml` and `model.weights.h5`: the model, loaded with `osl_dynamics.models.load`.
- `power_maps.npy`: the group power maps (1-45 Hz) of the model on its training data, from regression spectra, shape (n_modes, n_parcels).
- `free_energy.npy`: the free energy of each of the 1,522 training sessions, in random order, to compare new recordings with.

## Training data

| Dataset | System | Sessions | Subjects | Hours |
|---|---|---|---|---|
| [MEG-UK](https://meguk.ac.uk/database/) | CTF, Elekta | 701 | 257 | 84.5 |
| [COGITATE](https://cogitate-consortium.github.io/cogitate-data/) | Elekta | 216 | 94 | 31.3 |
| [MOUS](https://data.ru.nl/collections/di/dccn/DSC_3011020.09_236) | CTF | 100 | 75 | 21.1 |
| [Cam-CAN](https://opendata.mrc-cbu.cam.ac.uk/projects/camcan/) | Elekta | 191 | 66 | 21.1 |
| [WAND](https://gin.g-node.org/CUBRIC/WAND) | CTF | 155 | 64 | 21.1 |
| [Wakeman & Henson](https://openneuro.org/datasets/ds000117) | Elekta | 57 | 19 | 6.3 |
| [Cichy](https://userpage.fu-berlin.de/rmcichy/fusion_project_page/main.html) | Elekta | 15 | 15 | 5.0 |
| [SMN4Lang](https://openneuro.org/datasets/ds004078) | Elekta | 48 | 12 | 4.0 |
| [ForrestGump-MEG](https://openneuro.org/datasets/ds003633) | CTF | 22 | 11 | 3.7 |
| [THINGS-MEG](https://openneuro.org/datasets/ds004212) | CTF | 16 | 4 | 1.3 |
| [LibriBrain](https://huggingface.co/datasets/pnpl/LibriBrain) | Elekta | 1 | 1 | 0.3 |
| **Total** | | **1,522** | **618** | **200.0** |

The sessions were drawn from a pool of 1,063 hours so that every site contributes equal hours where it can, with at most 20 minutes per subject. About 21% of the data is resting state and the rest is task. Subjects are adults aged 18-84 (where recorded). The models for all three parcellations were trained on the same sessions.

## Quick start

The models need [osl-dynamics](https://osl-dynamics.readthedocs.io/en/latest/install/index.html) to be installed.

```python
import numpy as np
from osl_dynamics.data import Data
from osl_dynamics.models import load

data = Data(files, picks="misc", reject_by_annotation="omit", sampling_frequency=250)
data.prepare({
    "tde_pca": {"n_embeddings": 15, "pca_components": np.load("preparation/glasser52/pca_components.npy")},
    "standardize": {},
    "whiten": {},
})
model = load("models/glasser52/modes-06")
alpha = model.get_alpha(data)
```

`files` are parcel FIF files, processed the same way as the training data and sign flipped to the template in `preparation/<parcellation>/sflip_template.npy`. The [tutorial](tutorial.ipynb) gives the processing settings and goes through each step, from sign flipping to summary statistics and networks.

For another parcellation, replace `glasser52` with `dk54` or `giles38` in the paths, and use parcel files from its atlas in osl-dynamics:

- DK54: `atlas-DK_nparc-54_space-MNI_res-8x8x8.nii.gz`
- Glasser52: `atlas-Glasser_nparc-52_space-MNI_res-8x8x8.nii.gz`
- Giles38: `atlas-Giles_nparc-38_space-MNI_res-8x8x8.nii.gz`
