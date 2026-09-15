# CytoskeletonMorphology

Code and analysis pipelines associated with the paper:

**Soumik Ghosh, Lilianna Houston, Alejandra Vasquez, Kingshuk Ghosh, Ashok Prasad.**  
*Morphological parameters can capture emergent properties of dynamic disordered cytoskeletal networks.*  
bioRxiv (2026).  
https://doi.org/10.64898/2026.03.01.708800

ACCEPTED: APS Open Science (September 2, 2026) https://journals.aps.org/apsos/accepted/10.1103/b8cz-s9ld

---

# Environment Setup (Windows)

The following steps create a reproducible Python environment using **Miniforge / Conda**.

### 1. Download Miniforge

```bash
curl -L https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Windows-x86_64.exe -o "%USERPROFILE%\miniforge.exe"
```

### 2. Install Miniforge silently

```bash
start /wait "" "%USERPROFILE%\miniforge.exe" /InstallationType=JustMe /RegisterPython=0 /S /D=%USERPROFILE%\miniforge3
```

### 3. Initialize Conda for Command Prompt

```bash
%USERPROFILE%\miniforge3\condabin\conda.bat init cmd.exe
```

Close all command prompt windows and open a new one.

### 4. Create environment

```bash
conda create -n vision python=3.11 -y
```

### 5. Activate environment

```bash
conda activate vision
```

### 6. Install required packages

```bash
mamba install -y opencv numpy pandas matplotlib scikit-image scikit-learn seaborn mahotas imageio umap-learn pytables openpyxl
```

(You can use `conda install` instead of `mamba` if preferred.)

### 7. Install Jupyter kernel

```bash
mamba install -y ipykernel
```

Register kernel:

```bash
python -m ipykernel install --user --name vision --display-name "Python (vision)"
```

### 8. Test installation

```bash
python -c "import cv2, numpy, pandas, matplotlib, skimage, sklearn, seaborn, mahotas, imageio, umap, tables, openpyxl; print('all imports OK')"
```

Use this environment to run all notebooks and code provided.

---

# Generating Cytosim Simulations

### Simulation configuration

Simulation configuration files are stored in:

```
inicon/
```

Initial condition generation configs are stored in:

```
coord_gen/
```

Outputs are written to:

```
longobjs/   (long filaments, contain "2RA")
shortobjs/  (short filaments, contain "RA")
```

For one simulation run:

- The `.cym` config file must be present with the respective longobjs or shortobjs file.
- Rename the object file to:

```
longobjs.cmo
```

or

```
shortobjs.cmo
```

---

### Simulation condition folders

| Folder | Description |
|------|------|
| `base_prod` | Actin rigidity, high crosslinker concentration |
| `base_prod_lcl` | Actin rigidity, low crosslinker concentration |
| `rig_prod` | Low rigidity, high crosslinker concentration |
| `rig_prod_lcl` | Low rigidity, low crosslinker concentration |

---

### Run Cytosim

Follow the Cytosim documentation ( https://gitlab.com/f-nedelec/cytosim ) and obtain the executables:

```
sim
play
report
```

---

### Extract force data

For a default config file name (config.cym), the report command ( https://gitlab.com/f-nedelec/cytosim-2023/-/blob/master/doc/sim/report.md ) is as follows:

```bash
report fiber:force > fibre_forces.txt
```

Store resulting `.txt` files in the:

```
forces/
```

directory, in the respective condition folder.

---

### Generate simulation snapshots 
Generate snapshots of the simulation using the play commmand ( https://gitlab.com/f-nedelec/cytosim/-/blob/main/doc/main/executables.md )

```bash
play movie
```

---

### Generate video

```bash
ffmpeg -r 10 -f image2 -s 500x500 -i movie%04d.ppm -vcodec libx264 -crf 25 -pix_fmt yuv420p presentation_video.mp4
```

Movies are stored in:

```
movies/
```

directory, in the respective condition folder.

---

### Minimum working example

For a minimum working example, the respective forces and videos for 3 replicates for 2 cases (4.1 and 4.2 cases) can be made available [here](https://drive.google.com/file/d/1xtlSJvkbinUo9GysHwhODddI4kIviGGA/view?usp=sharing).

---

# Evaluating Filament Features

### 1. Place force files

Place force files into:

```
inicon/base_prod/forces
inicon/rig_prod/forces
```

### 2. Run analysis notebook

Place the notebook:

```
GroundTruthFilamentFeaturesAnalysis.ipynb
```

in the same folder as the `inicon` directory.

### 3. Run the notebook

The notebook will:

- Extract frame data and store it in:

```
framesdata/
```

- Extract filament features
- Generate PCA and UMAP embeddings
- Save plots and analysis files.

---

### Required data columns

Input filament data must include:

| Column | Description |
|------|------|
| `frame_col` | serial number of the stored frame |
| `time_col` | simulation time |
| `fibname_col` | fiber type identifier |
| `identity_col` | fiber identity |
| `posX_col` | x coordinate |
| `posY_col` | y coordinate |

As long as the required data columns are present and the corresponding column names are input in the code, any filament data (including skeletonized data from other methods) can be analyzed. For each fiber, there should be data for multiple positions along the fiber, given in order. Read in the dataframes, and add/remove number of sections accordingly, and change `label_alias` and `label_alias_rigcomp` dictionaries to account for new classes.

---

# Evaluating Haralick Features (Simulation Videos)

### 1. Place videos

Place `.mp4` files into:

```
inicon/base_prod/movies
inicon/rig_prod/movies
```

### 2. Run notebook

Place the notebook:

```
SimulationVideoHaralickFeaturesAnalysis.ipynb
```

in the same directory as `inicon`.

### Output

The notebook generates:

- Haralick feature datasets
- PCA embeddings
- UMAP embeddings
- Save plots and analysis files.

Any video can be analysed provided the regex is configured according to the name and path. Even single images can be analysed provided a dummy column for frames is provided. For different classes, change the sections and `label_alias` and `label_alias_rigcomp` dictionaries to account for new classes. 

---

# Evaluating Combined Features (Both Haralick and Filament Features at once)

### 1. Run the analysis above to generate the datafiles for haralick and filament features analysis

By default (if the notebooks are run as is), the datafiles will be generated in 

```
pca_files
```

### 2. Run notebook

Place the notebook:

```
CombinedFeaturesAnalysis.ipynb
```

in the same directory as `inicon`.

### Output

The notebook generates:

- Combined feature datasets
- PCA embeddings
- UMAP embeddings
- Save plots and analysis files.

Any set that contains BOTH haralick and filament files can be analysed, assuming the paths are correct and they exist together (Eg. Haralick for Case 1 and Filament Features for Case 2 cannot be analysed together)
---


# Example: Experimental Image Analysis

See:

```
CytoskeletonMorphology/ExperimentalFilamentClassification_Haralick/HaralickExtraction_ExperimentalFilamentClasses.ipynb
```

for an example of single-image analysis.

---

Experimental datasets are derived from:

**Hauke et al. (2023)**  
*FilamentSensor 2.0: An open-source modular toolbox for 2D/3D cytoskeletal filament tracking.*  
PLOS ONE 18(2): e0279336.

Dataset available on Zenodo:

https://zenodo.org/records/7314056

---

### Experimental data structure

Experimental data is stored in:

```
FilSens2_DOI/Fig2_Jenn/Raw/
```

Within folders:

```
Filament_c2
Filament_c3
Filament_c4
```

These path names match the dataset download structure.

---

### Required files

Minimum files needed to recreate results:

```
PreProcessImages.ipynb
HaralickExtraction_ExperimentalFilamentClasses.ipynb
```

---

### Step 1 — Preprocess images

Run:

```
PreProcessImages.ipynb
```

in the same directory as:

```
FilSens2_DOI
```

This notebook:

- extracts necessary images
- generates masks
- produces overlay images for actin masks on:

```
actin
vimentin
microtubules
```

---

### Step 2 — Extract Haralick features

Run:

```
HaralickExtraction_ExperimentalFilamentClasses.ipynb
```

This generates:

- PCA embeddings
- UMAP embeddings
- Excel datasets
- visualization plots.

---

