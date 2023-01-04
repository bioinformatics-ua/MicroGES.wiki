<p align="center"><img src="https://github.com/bioinformatics-ua/MicroGES/blob/master/docs/images/logo.png" alt="MicroGES" height="150" border="0" /></p>

<p align="center"><b>A solution to identify a gene expression signature in microarray datasets</b></p>

# What is MicroGES?

MicroGES is an R package that provides a suite of tools for identifying gene expression signatures in microarray datasets. It includes functions for preprocessing microarray data, performing differential expression analysis, and training machine learning models for classification. The package includes the following files:

- `batchRemoval_ComBat.R`: Contains functions for batch removal using the ComBat algorithm.
- `batchRemoval_fsva.R`: Contains functions for batch removal using the FSVA algorithm.
- `featureSelection_limma.R`: Contains functions for feature selection using the limma package.
- `linearSvm.R`: Contains functions for training a linear support vector machine for classification.
- `neuralNetwork.R`: Contains functions for training a neural network for classification.
- `plot_mds.R`: Contains functions for visualizing microarray data using multidimensional scaling.
- `preprocessing_affymetrix.R`: Contains functions for preprocessing Affymetrix microarray data.
- `preprocessing_illumina.R`: Contains functions for preprocessing Illumina microarray data.
- `randomForest.R`: Contains functions for training a random forest for classification.

## Installation

You can install the latest version of MicroGES from GitHub using the `devtools` package:

```r
if (!require("devtools")) install.packages("devtools")
devtools::install_github("bioinformatics-ua/MicroGES")
```