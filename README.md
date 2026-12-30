# Building Dimensionality Reduction

Six transparent educational examples of dimensionality reduction, spanning variance-preserving projection, matrix factorization, neighborhood embeddings and reconstruction-based learning.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) [![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/lucalullo)

[Kaggle profile](https://www.kaggle.com/lucalullo) · [Technical report](project-report.pdf)

[![Project roadmap and architecture](project-infographic.png)](project-infographic.png)

## Overview

The notebooks compare different mathematical meanings of a low-dimensional representation. PCA, truncated SVD and non-negative matrix factorization expose linear and factorization objectives. Two simplified neighborhood-based demonstrations illustrate the ideas behind t-SNE and UMAP. The final linear autoencoder learns a bottleneck by minimizing reconstruction error.

## Current capabilities

- Center two-dimensional observations and compute a principal component via covariance eigenvectors.
- Estimate a rank-one SVD representation without explicit centering.
- Approximate nonnegative observations through lower-rank nonnegative factors.
- Construct pairwise affinities and nearest-neighbor graphs for simplified nonlinear embeddings.
- Learn a one-dimensional linear bottleneck and inspect the reconstructed inputs.

## Architecture

The workflow or conceptual map is summarized below.

```text
2D observations
    ├─ PCA / truncated SVD → rank-one projection
    ├─ NMF → nonnegative factor pair
    ├─ t-SNE-inspired → pairwise affinities → 1D embedding
    ├─ UMAP-inspired → neighborhood graph → 1D embedding
    └─ Linear autoencoder → 1D bottleneck → reconstructed 2D observations
```

## Version guide

Each numbered notebook is an independent technique with its own report and visual explanation.

| Version | Focus | Notebook | Report | Infographic |
| --- | --- | --- | --- | --- |
| V01 | **Principal component analysis** - Project centered observations onto the direction of greatest variance. | [Notebook](v01-pca/building-dimensionality-reduction.ipynb) | [PDF](v01-pca/version-report.pdf) | [PNG](v01-pca/version-infographic.png) |
| V02 | **Truncated SVD** - Use a rank-one approximation without explicitly centering the input matrix. | [Notebook](v02-truncated-svd/building-dimensionality-reduction.ipynb) | [PDF](v02-truncated-svd/version-report.pdf) | [PNG](v02-truncated-svd/version-infographic.png) |
| V03 | **Non-negative matrix factorization** - Approximate a nonnegative input with two nonnegative lower-rank factors. | [Notebook](v03-nmf/building-dimensionality-reduction.ipynb) | [PDF](v03-nmf/version-report.pdf) | [PNG](v03-nmf/version-infographic.png) |
| V04 | **t-SNE-inspired embedding** - Map two local neighborhoods to 1D using high- and low-dimensional similarity distributions. | [Notebook](v04-t-sne/building-dimensionality-reduction.ipynb) | [PDF](v04-t-sne/version-report.pdf) | [PNG](v04-t-sne/version-infographic.png) |
| V05 | **UMAP-inspired embedding** - Use an explicit nearest-neighbor graph and attraction/repulsion to learn 1D positions. | [Notebook](v05-umap/building-dimensionality-reduction.ipynb) | [PDF](v05-umap/version-report.pdf) | [PNG](v05-umap/version-infographic.png) |
| V06 | **Linear autoencoder** - Learn a one-dimensional bottleneck by reconstructing two-dimensional inputs. | [Notebook](v06-autoencoder/building-dimensionality-reduction.ipynb) | [PDF](v06-autoencoder/version-report.pdf) | [PNG](v06-autoencoder/version-infographic.png) |

## Observed results

The saved PCA and truncated-SVD examples reduce a 5 × 2 input to a 5 × 1 representation. The linear autoencoder reduces its saved training reconstruction MSE from approximately 14.5 to 0.167. These small numerical examples illustrate objectives and do not establish embedding quality on real-world data.

## Getting started

### Requirements

Python 3, Jupyter and NumPy.

Install the main dependencies in a suitable Python environment if running locally. The requirements are indicative, not a version lock.

```bash
pip install jupyter numpy
```

### Data and execution

The small datasets are embedded within their respective notebooks. No external dataset or trained model is needed.

Use the original export linked in the version guide for the exact archived notebook. Start Jupyter in the project directory:

```bash
jupyter notebook
```

For example, open:

```text
v06-autoencoder/building-dimensionality-reduction.ipynb
```

Read the cells in order. If local paths, dependencies or runtime settings need adjustment for execution, work on a separate copy of the notebook; keep the original export intact.

## Repository structure

The structure below follows the standardized project files. Each version folder keeps the original notebook filename unchanged.

```text
building-dimensionality-reduction/
├── README.md
├── project-report.pdf
├── project-infographic.png
├── v01-pca/
│   ├── building-dimensionality-reduction.ipynb
│   ├── version-report.pdf
│   └── version-infographic.png
├── ...
└── v06-autoencoder/
    ├── building-dimensionality-reduction.ipynb
    ├── version-report.pdf
    └── version-infographic.png
```

## Documentation

- [Project report](project-report.pdf) - technical explanation, evidence and interpretation.
- [Project infographic](project-infographic.png) - visual overview of the series.
- Version-specific reports and infographics are linked individually in the version guide.
- Reports and figures interpret the original saved outputs. Cell references use one-based notebook positions, including Markdown cells. The version guide links to the archived notebooks. The Kaggle link opens the author’s profile.

## Limitations

- Input sizes are deliberately tiny and the illustrations do not measure scalability or out-of-sample embedding quality.
- The t-SNE-inspired and UMAP-inspired implementations are simplified experiments, not complete library-equivalent algorithms.
- The final autoencoder is linear, uses reconstruction on the provided training points and does not demonstrate nonlinear deep learning.

## Project status

The six documented techniques complete the current educational collection. The supplied Kaggle notebook exports are preserved byte-for-byte; code, metadata and outputs have not been edited or rerun.

## License

This project is licensed under the [MIT License](LICENSE). Third-party datasets, models and dependencies remain subject to their own terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
