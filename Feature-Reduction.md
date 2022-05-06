# Feature Reduction
## 1. Feature extraction
### 1.1 Principal Component Aanalysis - PCA
  (1) PCA: a linear dimensionality reduction technique that transforms a set of correlated variables into a smaller k number of uncorrelated variables
  (2) For image compression: PCA minimizes the size in bytes of an image while keeping as much of the quality of the image as possible
  (3) PCA is an unsupervised machine learning task
  (4) PCA directions are highly sensitive to the scale of the data, do feature scaling before applying PCA. the image data is measured on a similar scale. The pixel values of each image are ranging from 0 to 255. not need feature scaling for PCA in our dataset. 

### 1.2 Non-negative matrix factorization- NMF  
    (1) Like PCA, except the coefficients in the linear combination
must be non-negative
    (2) Generally leads to zeros for factors that don’t contribute
    (3) Explains the dataset through factoring into two non-negative
matrices
    (4) Much more stable and well-specified reconstruction when
assumptions are appropriate
    (5) Excellent for separating out additive factors
    (6) Advantages of NMF: 
       * data compression and visualization
       * Robustness to noise
       * Easier to interpret 




## Feature Selection