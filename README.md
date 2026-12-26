# RSCLR

## Reaction Similarity-Guided Catalyst Discovery Across Materials and Related Reactions via Two-Stage Contrastive Learning

This repository contains the datasets, source code, pretrained reaction encoders, learned reaction representations, and regression results associated with the manuscript:

**Reaction Similarity-Guided Catalyst Discovery Across Materials and Related Reactions via Two-Stage Contrastive Learning**

Wangqiang Lin, Jiayang Yu, Jinxin Sun, Xiuyun Zhang, Chongyi Ling, Qionghua Zhou, Qiang Li, and Jinlan Wang

## 1. Overview

RSCLR is a reaction similarity-guided two-stage contrastive learning framework for learning reaction representations and predicting reaction barriers across different catalytic materials and related elementary reactions.

The framework integrates local atomic environments, material and reaction categories, geometric changes, and reaction energetics into a shared reaction representation space.

The workflow consists of four main steps:

1. Extraction of local atomic environments and geometric features from initial-state (IS) and final-state (FS) structures.
2. Construction of initial reaction representations using a crystal graph convolutional neural network (CGCNN).
3. Two-stage contrastive learning of reaction representations.
4. Downstream reaction barrier prediction using XGBoost regression.

In the first stage of contrastive learning, material and reaction categories are used to establish a hierarchical organization of the reaction representation space. In the second stage, continuous reaction similarity information derived from geometric changes and reaction energies is incorporated to refine the learned representations.

The resulting reaction embeddings are used for reaction barrier prediction and catalyst screening across heterogeneous catalytic systems.

## 2. Dataset

The dataset contains 9,762 elementary reaction samples associated with methane oxidation to methanol.

### 2.1 Catalytic materials

Five classes of catalytic materials are included:

- Zeolites
- Alloys
- Oxides
- Metal–organic frameworks (MOFs)
- MN4–graphene

### 2.2 Elementary reactions

Three types of elementary reactions are considered:

- C–H activation
- C–O coupling
- Direct oxidation

### 2.3 Dataset statistics

| Description | Number of samples |
| --- | ---: |
| Total reactions for representation learning | 9,762 |
| Reactions with DFT-calculated barrier labels | 800 |
| Unlabeled reactions for barrier prediction | 8,962 |

All 9,762 reactions are used for reaction representation learning. The 800 reactions with available density functional theory (DFT) barrier labels are used for downstream supervised regression with a 9:1 training–test split.

The remaining 8,962 reactions are used for reaction barrier prediction and subsequent analysis.

Reaction energies and reaction barriers are expressed in eV. Interatomic distances are expressed in Å.

## 3. Repository structure

```text
.
├── pre-training/
│   ├── 879-9762-0330-reaction-list.csv
│   ├── IS-FS-20260829.zip
│   ├── MN4-20260829.tar
│   ├── MOF-20260829.tar
│   ├── oxide-20260829.tar
│   ├── all_geom_site_embedding.py
│   ├── extract_4_geom_features.py
│   ├── pearson-geom-deltaE.py
│   ├── train_two_stage_geomE_gaussian.py
│   ├── embeddings.zip
│   ├── loss_data.zip
│   ├── reaction_embeddings_before_training_128.npy
│   ├── reaction_embeddings_stage1_multilevel_128.npy
│   ├── reaction_embeddings_two_stage_multilevel_geomE_128.npy
│   ├── reaction_embeddings_geomE_only_128.npy
│   ├── reaction_encoder_stage1_multilevel.pth
│   ├── reaction_encoder_stage1_multilevel.pt
│   ├── reaction_encoder_two_stage_multilevel_geomE.pth
│   ├── reaction_encoder_two_stage_multilevel_geomE.pt
│   ├── reaction_encoder_geomE_only.pth
│   ├── reaction_encoder_geomE_only.pt
│   └── tsne_plots/
│
├── barrier_reg/
│   ├── Ea_DFT.npy
│   ├── reaction_embeddings_two_stage_multilevel_geomE_128.npy
│   ├── GBR_Regression-Ea.ipynb
│   └── contrastive-stage2-9762_800_128_Ea-1000-20-0.1-162-suoxiao-1/
│
├── LICENSE
└── README.md
```

Additional training logs and supporting files are included in the corresponding directories.

## 4. Description of files

### 4.1 Reaction structures and input data

The `pre-training/` directory contains the structural data, reaction information, feature extraction scripts, contrastive learning scripts, and pretrained models.

| File | Description |
| --- | --- |
| `879-9762-0330-reaction-list.csv` | Reaction metadata, material categories, reaction types, IS and FS structure paths, atomic indices, reaction energies, and available DFT barrier labels. |
| `IS-FS-20260829.zip` | IS and FS structures for zeolites and alloys. |
| `MN4-20260829.tar` | Reaction structures for MN4–graphene. |
| `MOF-20260829.tar` | Reaction structures for MOFs. |
| `oxide-20260829.tar` | Reaction structures for oxides. |
| `embeddings.zip` | Precomputed structural embeddings, geometric descriptors, reaction energies, barrier labels, and associated metadata. |
| `loss_data.zip` | Training loss records for contrastive learning. |

### 4.2 Feature extraction and representation learning

| File | Description |
| --- | --- |
| `all_geom_site_embedding.py` | Extracts local active-site structures, computes geometric descriptors, and generates IS and FS embeddings using CGCNN. |
| `extract_4_geom_features.py` | Extracts the four selected geometric features used for reaction similarity learning. |
| `pearson-geom-deltaE.py` | Calculates Pearson correlations between the selected geometric features and reaction energies. |
| `train_two_stage_geomE_gaussian.py` | Performs contrastive learning, generates reaction representations, saves trained reaction encoders, and produces embedding visualizations. |

### 4.3 Learned reaction representations

| File | Description |
| --- | --- |
| `reaction_embeddings_before_training_128.npy` | Initial reaction representations before contrastive learning. |
| `reaction_embeddings_stage1_multilevel_128.npy` | Reaction representations obtained after the first stage of contrastive learning. |
| `reaction_embeddings_two_stage_multilevel_geomE_128.npy` | Final reaction representations obtained after two-stage contrastive learning. |
| `reaction_embeddings_geomE_only_128.npy` | Reaction representations obtained using geometric and energetic similarity learning alone. |

Each reaction embedding array has a shape of `(9762, 128)`, corresponding to 9,762 reaction samples and 128 representation dimensions.

The trained reaction encoders are provided in `.pth` and `.pt` formats.

The `tsne_plots/` directory contains t-SNE visualizations of the reaction representations.

### 4.4 Downstream reaction barrier regression

The `barrier_reg/` directory contains the input data, Jupyter Notebook, fitted regression models, and prediction results for the downstream reaction barrier regression task.

| File | Description |
| --- | --- |
| `Ea_DFT.npy` | DFT-calculated reaction barrier labels. Unlabeled samples are represented by NaN values. |
| `reaction_embeddings_two_stage_multilevel_geomE_128.npy` | Final 128-dimensional reaction embeddings used as input features for regression. |
| `GBR_Regression-Ea.ipynb` | Jupyter Notebook for data preprocessing, XGBoost hyperparameter optimization, model training, evaluation, and barrier prediction. |

## 5. Software requirements

The implementation is based on Python. The supplied regression notebook was saved using Python 3.9.16.

The main Python dependencies are:

- NumPy
- pandas
- Matplotlib
- scikit-learn
- PyTorch
- Atomic Simulation Environment (ASE)
- Open Catalyst Project models (`ocpmodels`)
- XGBoost
- Hyperopt
- Jupyter Notebook

The dependencies required for each workflow are described below.

### 5.1 Downstream regression environment

A separate Python environment is recommended.

For example, using Conda:

```bash
conda create -n rsclr python=3.9
conda activate rsclr
```

Install the main dependencies for downstream regression:

```bash
python -m pip install numpy pandas matplotlib scikit-learn xgboost hyperopt notebook
```

### 5.2 Contrastive learning environment

To perform contrastive learning using the provided structural embeddings, install PyTorch in addition to the relevant scientific Python packages:

```bash
python -m pip install torch
```

A PyTorch installation compatible with the available hardware should be used.

### 5.3 Structural feature extraction environment

To regenerate the structural embeddings from the supplied atomic structures, ASE and a compatible version of the Open Catalyst Project codebase are additionally required.

ASE can be installed using:

```bash
python -m pip install ase
```

The structural embedding script uses the following imports:

```python
from ocpmodels.models import CGCNN
from ocpmodels.preprocessing import AtomsToGraphs
```

Please use a compatible OCP environment that provides these interfaces.

The precomputed structural embeddings are provided in `embeddings.zip`, allowing users to perform contrastive learning without repeating the structural embedding extraction step.

## 6. Reproducing the results

The repository supports three starting points, depending on the calculations users wish to reproduce.

| Workflow | Starting point |
| --- | --- |
| Downstream reaction barrier regression | Provided final reaction embeddings |
| Two-stage contrastive learning | Provided structural embeddings and geometric descriptors |
| Complete representation learning workflow | Supplied IS and FS structures and reaction metadata |

Users can download the repository as a ZIP archive or clone it using Git:

```bash
git clone https://github.com/14wqlin/reaction_similarity_contrastive_learning_representations.git
cd reaction_similarity_contrastive_learning_representations
```

The commands below assume that the current working directory is the repository root unless otherwise specified.

### 6.1 Quick start: downstream reaction barrier regression

The final reaction embeddings and DFT barrier labels are already available in the `barrier_reg/` directory. Therefore, the downstream regression task can be performed directly without repeating the contrastive learning procedure.

Navigate to the regression directory:

```bash
cd barrier_reg
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
GBR_Regression-Ea.ipynb
```

Run all cells sequentially from top to bottom.

The notebook loads the following input files:

```text
reaction_embeddings_two_stage_multilevel_geomE_128.npy
Ea_DFT.npy
```

The expected input dimensions are:

```text
X shape: (9762, 128)
Y shape: (9762,)

Number of labeled samples: 800
Number of unlabeled samples: 8962
```

The input data can also be checked using the following Python code:

```python
import numpy as np

X = np.load("reaction_embeddings_two_stage_multilevel_geomE_128.npy")
Y = np.load("Ea_DFT.npy")

print("X shape:", X.shape)
print("Y shape:", Y.shape)
print("Labeled samples:", np.sum(~np.isnan(Y)))
print("Unlabeled samples:", np.sum(np.isnan(Y)))
```

The main regression settings are:

| Parameter | Value |
| --- | --- |
| Regression model | XGBoost |
| Input feature dimension | 128 |
| Training–test split | 90% / 10% |
| Random seed for data splitting | 162 |
| Hyperparameter optimization | Hyperopt with TPE |
| Maximum optimization evaluations per run | 1,000 |
| Number of regression runs | 20 |

The notebook generates predictions for the training set, test set, and unlabeled reaction set.

The predictions from the 20 regression models are averaged to obtain the final predicted reaction barriers. The corresponding standard deviations are also calculated.

The supplied notebook uses the 80-sample split for hyperparameter selection and performance reporting. This split is therefore not an independent external validation set.

**Important:** The repository already contains the original regression outputs. Before rerunning the notebook, use a separate working copy of the input files and notebook or specify a new output directory to avoid appending new results to the existing output files.

### 6.2 Reproducing two-stage contrastive learning

To reproduce the representation learning procedure using the provided structural embeddings, navigate to the `pre-training/` directory from the repository root:

```bash
cd pre-training
```

Extract the precomputed embeddings:

```bash
python -m zipfile -e embeddings.zip .
```

After extraction, the following directory should be present:

```text
embeddings/
```

The directory contains the structural embeddings, geometric features, reaction categories, reaction energies, and associated metadata required for contrastive learning.

The main input files include:

```text
embeddings/IS_embeddings.npy
embeddings/FS_embeddings.npy
embeddings/substrates.npy
embeddings/reaction_types.npy
embeddings/IS_names.npy
embeddings/FS_names.npy
embeddings/geom_delta_080_4_fea.npy
embeddings/deltaE_mlp.npy
```

Run the two-stage contrastive learning script:

```bash
python train_two_stage_geomE_gaussian.py
```

The first stage uses the material and reaction categories to learn hierarchical reaction representations.

The second stage incorporates continuous similarity weights derived from four geometric descriptors and the reaction energy to further refine the reaction representations.

The script also generates initial and comparison representations for analysis.

The main output files are:

```text
reaction_embeddings_before_training_128.npy
reaction_embeddings_stage1_multilevel_128.npy
reaction_embeddings_two_stage_multilevel_geomE_128.npy
reaction_embeddings_geomE_only_128.npy
```

The corresponding trained reaction encoders, training loss records, and embedding visualizations are also generated.

To perform downstream regression using newly generated representations, copy the following file into a separate regression working directory containing the regression notebook and DFT labels:

```text
reaction_embeddings_two_stage_multilevel_geomE_128.npy
```

Then follow Section 6.1.

### 6.3 Reproducing the workflow from atomic structures

To regenerate the structural embeddings and geometric descriptors, navigate to the `pre-training/` directory and extract the structural archives:

```bash
python -m zipfile -e IS-FS-20260829.zip .
tar -xf MN4-20260829.tar
tar -xf MOF-20260829.tar
tar -xf oxide-20260829.tar
```

The extracted structure directories should be organized as follows:

```text
pre-training/
├── IS-FS/
├── MN4-0326/
├── MOF-0327/
├── oxide-0325/
└── 879-9762-0330-reaction-list.csv
```

Please preserve these directory names because the relative structure paths are specified in the reaction metadata CSV file.

Run the following scripts sequentially.

#### Step 1. Extract local structures and structural embeddings

```bash
python all_geom_site_embedding.py
```

This script reads the reaction metadata and atomic structures, extracts local active-site environments, calculates geometric descriptors, and generates IS and FS structural embeddings.

The generated data are saved in the `embeddings/` directory.

#### Step 2. Extract the selected geometric descriptors

```bash
python extract_4_geom_features.py
```

The selected geometric features are saved as:

```text
embeddings/geom_delta_080_4_fea.npy
```

#### Step 3. Analyze geometric and energetic correlations

```bash
python pearson-geom-deltaE.py
```

This script calculates Pearson correlation coefficients between the selected geometric descriptors and reaction energies.

This analysis is optional for running the subsequent contrastive learning script.

#### Step 4. Perform two-stage contrastive learning

```bash
python train_two_stage_geomE_gaussian.py
```

#### Step 5. Perform downstream reaction barrier regression

Use the resulting two-stage reaction embeddings as input to the regression notebook following Section 6.1.

## 7. Provided regression results

The original regression results are provided in:

```text
barrier_reg/
└── contrastive-stage2-9762_800_128_Ea-1000-20-0.1-162-suoxiao-1/
    └── Feature_Engineering_Result_FF/
```

The main output files are described below.

| File | Description |
| --- | --- |
| `trainY.dat` | Reference DFT reaction barriers for the training set. |
| `testY.dat` | Reference DFT reaction barriers for the test set. |
| `predicted_train_average_FF.dat` | Mean predictions and standard deviations for the training set. |
| `predicted_test_average_FF.dat` | Mean predictions and standard deviations for the test set. |
| `predicted_predict_average_FF.dat` | Mean predictions and standard deviations for the 8,962 unlabeled reactions. |
| `best_model_*_FF.model` | Fitted XGBoost regression models. |
| `predicted_trainY_*_FF.dat` | Training-set predictions from individual regression runs. |
| `predicted_testY_*_FF.dat` | Test-set predictions from individual regression runs. |
| `Regression_average_FF.jpg` | Comparison of predicted and DFT-calculated reaction barriers. |
| `features_importance_average_FF.dat` | Aggregated feature importance results. |

For the averaged prediction files, the first column contains the mean predicted reaction barrier and the second column contains the standard deviation across regression models.

Users can inspect these files directly without retraining the models.

## 8. Evaluation of the provided predictions

The coefficient of determination (R2) and mean absolute error (MAE) are used to evaluate reaction barrier prediction performance.

To calculate the metrics from the supplied averaged test-set predictions, run the following Python code from the `barrier_reg/` directory:

```python
from pathlib import Path
import numpy as np
from sklearn.metrics import r2_score, mean_absolute_error

result_dir = (
    Path("contrastive-stage2-9762_800_128_Ea-1000-20-0.1-162-suoxiao-1")
    / "Feature_Engineering_Result_FF"
)

y_true = np.loadtxt(result_dir / "testY.dat")
y_pred = np.loadtxt(
    result_dir / "predicted_test_average_FF.dat"
)[:, 0]

print("Number of test samples:", len(y_true))
print("R2:", r2_score(y_true, y_pred))
print("MAE (eV):", mean_absolute_error(y_true, y_pred))
```

The results can be evaluated directly from the archived predictions without repeating hyperparameter optimization.

Numerical results obtained from retraining may vary slightly depending on software versions, hardware configurations, and stochastic optimization.

## 9. Citation

If you use the datasets, code, or reaction representations in this repository, please cite the following work:

Wangqiang Lin, Jiayang Yu, Jinxin Sun, Xiuyun Zhang, Chongyi Ling, Qionghua Zhou, Qiang Li, and Jinlan Wang. *Reaction Similarity-Guided Catalyst Discovery Across Materials and Related Reactions via Two-Stage Contrastive Learning.*

The complete bibliographic information will be updated upon publication.

## 10. License

The original source code and associated software documentation in this repository are distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

The research datasets are provided for academic research and reproducibility. Third-party materials remain subject to their respective licenses and terms of use.

## 11. Contact

For questions regarding the datasets, implementation, or reproduction of the results, please contact the corresponding authors listed in the manuscript or open an issue in this GitHub repository.
