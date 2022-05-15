Welcome to the Facial-Attribute-Classification-by-ML-Algorithms wiki!
# Human Face Characteristics exploration
# Model performance on face characteristic classification

### The First Meeting Notes
* dataset: UTK Face
* Task: Explore the dataset
* Next meeting time： Thursday at 1 pm
-------------------------------------------------------------------
### The Second Meeting notes
* Task Deadline: Thursday 11:59 pm 
* Next Meeting time: Friday at 1 pm

1. The first-week task:
(1). Labeling (Thomas)
(2). Upload the image: (Oxana, Thomas, Jenifer, Yinzi)
(3). Research models:
* NN (Thomas)
* Gradient Boosting (Yinzi)
* Random forest (Jenifer)
* haar cascade (Oxana)
* sift
* surf
* vgg

2. The second-week task:
   (1). Implement the A/B model
   (2).  Evaluation
   (3). pick the best model
   (4). Paper (if needed) 
   (5). The model of improvements, Normalization, Regularization, hyperparameter tuning. 
3. The Third-week task:
   (1). debugging 
   (2). feature interpretation
   (3). visualization and explanation
* **Note: May 15: Project Presentation (double confirm with the professor?)**

### The Third Meeting notes
* Next Task deadline: Thursday (04/28 at 11 am)
* Next Meeting: office hour + meeting on Thursday (04/28 at 11 am)

1. Next task:
* all algorithm models are built(SVM, CNN, Gradient Boosting, Random forest etc) 
* Talk to Professor to make sure our project direction is on the right track. 
* some issues for the project talk to professor on Thursday

### The Fourth Meeting notes

1. Next Task:
* Haar Cascade, SIFT can input images and output similarity scores
* Facial Segmentation can crop out facial images of everything except a feature (nose, mouth, eyes, etc.)
* Label balancing can take unbalanced labels and balance them while hopefully avoiding overfitting
2. Next Meeting time: Monday (05/02) 1pm

### The fifth meeting
1. meeting details
   * building the GitHub cookiecutter framework.
   * Show all the parts about haar cascade, unbalance label, mask, and sift from each individual. 
   * show the problems we have on our own part and discussed those problems with teammates during the meeting
2. Task for every teammate
   (1) new mask for the image --- Jenifer
   (2) complete the sift part  ---  Thomas
   (3) take care of the unbalanced label part (age label, race label) --- Oxana
   (4) finish the haar cascade part ---- Yinzi
3. Next Meeting time 
   Thursday （ chat the specific meeting time on slack on Wednesday) 

### The sixth meeting notes
   1. tasks
    (1) dimension reduction
    (2) apply all the feature extraction techniques to the machine learning model
    (3) Prepare for presentation
   2. Next meeting time
   *  Saturday 7 pm
### The seventh Meeting notes
   1. Tasks before next Monday(05/09) meeting:
     (1) get all the mask images
     (2) combine all the techniques with our own model and get the accuracy, pick two best accuracy for your model
     (3) Our current technique list:
         *  Balanced Labels
         *  PCA
         *  RFS
         *  PCA,RFS
         *  PCA Balanced Labels
         *  RFS Balanced Labels
         *  PCA, RFS Balanced Labels
         *  SIFT Labels
         *  SIFT Balanced Labels
         *  SIFT w/ PCA
         *  SIFT w/ RFS
         *  SIFT w/ PCA,RFS
         *  SIFT w/ PCA Balanced Labels
         *  SIFT w/ RFS Balanced Labels
         *  SIFT w/ PCA, RFS Balanced Labels
         *  Mask Labels
         *  Mask Balanced Labels
         *  Mask PCA
         *  Mask RFS
         *  Mask PCA, RFS
         *  Mask PCA Balanced Labels
         *  Mask RFS Balanced Labels
         *  Mask PCA, RFS Balanced Labels
         *  Mask SIFT Labels
         *  Mask SIFT Balanced Labels
         *  Mask SIFT w/ PCA
         *  Mask SIFT w/ RFS
         *  Mask SIFT w/ PCA
      2. Next Meeting time: 
         *  Monday(05/09): 11am
### The eighth meeting notes
     1. Tasks: continue applying masks, sift, on our models. 
         *  Stratified sampling
     2. Next meeting time:
         *  Tuesday(09/10): 9am 
### The tenth Meeting Notes:
    1. part Finished
       * apply all 10 masks to our individual model
       * apply sift to our individual model
       * apply PCA and RFS to our individual model
       * apply balanced labels to our individual model
       * prepare the powerpoint and presentation for today class
    2. Next task: 
       * Continue working on apply masks, PCA, RFS, sift, balanced label to our individual model
       * Plot graph about our result 
       * Hyperparameter tuning for our individual model
       * Cross validation for our best model
       * pick the best model and dig inside why/which features make this model works best. 
       * paper
    3. next meeting 
       * will chat on the slack
### The eleventh meeting notes (05/13/2022)

   1. Next tasks:
      * Develop a simple model for comparison: KNN(Thomas)
      * Develop a dummy model for comparison(Jennifer)
      * Develop a simple model for comparison: Logistic Regression (Oxana)
      * EDA (Yinzi) 
   2. * Train - test split 30%
      * Test on 5000 images
      * Test size split 25%
      * Use the original dataset
      * Create Markdown in all notebooks 
      * Use Dataframe functions Thomas posted
   3. Next meeting: Sunday (05/15/22) 1pm
### The 12th meeting notes
    1. Gradient Boosting/other Feature interpretation(feature extraction)
    2. PPT: dataset, base model, best model, feature extraction, best model pipeline
    3. Gradient Bossting Hyperparameter tuning
    4. the best model why is better and why does it work
    * Next Meeting Tuesday 9am