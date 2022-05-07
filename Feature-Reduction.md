# Feature Reduction
## 1. Feature extraction
### 1.1 Principal Component Aanalysis - PCA
  * PCA: a linear dimensionality reduction technique that transforms a set of correlated variables into a smaller k number of uncorrelated variables
  * For image compression: PCA minimizes the size in bytes of an image while keeping as much of the quality of the image as possible
  * PCA is an unsupervised machine learning task
  * PCA directions are highly sensitive to the scale of the data, do feature scaling before applying PCA. the image data is measured on a similar scale. The pixel values of each image are ranging from 0 to 255. not need feature scaling for PCA in our dataset. 

### 1.2 Non-negative matrix factorization- NMF  
    * Like PCA, except the coefficients in the linear combination
must be non-negative
    * Generally leads to zeros for factors that don’t contribute
    * Explains the dataset through factoring into two non-negative
matrices
    * Much more stable and well-specified reconstruction when
assumptions are appropriate
    * Excellent for separating out additive factors
    * Advantages of NMF: 
       * data compression and visualization
       * Robustness to noise
       * Easier to interpret 
## Feature Selection
   * Random forest feature selection