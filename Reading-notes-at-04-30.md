1. Feature Selection
   * sift: good at classification
   * surf: 
   * haar cascade: 
2. common pipeline: preprocessing, dimension reduction, feature selection, feature extraction, model, feature interpretation, interpretability
   * Each individual focus on a piece in the pipeline and combine it together to have a nice project. 

3. face segmentation-> put a mask on the image(black outside the mask)-> haar cascade-> generate some features -> backward feature selection

4. model should work on the dataset, if it works in the real world
   * hair shape: female and male
   * head shape

5. feature interpretation

6. Face Detection with Haar Cascade
   * Haar Cascade: It is an object detection Algorithm used to identify faces in an image or a real-time video. The algorithm uses edge or line detection features proposed by Viola and Jones in their research paper. 
   * Haar features:  features on the image make it easy to find out the edges of the lines in the image or to pick areas where there is a sudden change in the intensities of the pixels.
   * a haar kernel 
   * Eg: Finding a vertical edge: The haar calculation is done by finding out the difference between the average of the pixel values in the darker region and the average of the pixel values in the lighter region. If the difference is close to 1, then there is an edge detected by the haar feature.
   * To detect an edge anywhere in the image, the haar feature needs to traverse the whole image. In its actual work, the haar feature would traverse pixel by pixel in the image. Also, all possible sizes of the haar features will be applied.
   * Haar features categories: 
    (1) two rectangle features:  responsible for finding out the edges in a horizontal or a vertical direction.
    (2) Three rectangle features: responsible for finding out if there is a lighter region surrounded by darker regions on either side or vice-versa.
    (3) Four rectangle features: responsible for finding out change of pixel intensities across diagonals.
   * An Integral Image is calculated from the Original Image in such a way that each pixel in this is the sum of all the pixels lying on its left and above in the Original Image. 
   * An Integral Image reduces the time complexity of each addition gradually. 
   * Haar Cascade implementation:
     (1) AdaBoost: in which each of these 180,000 haar features were applied to the images separately to create Weak Learners. With this technique, their final set of features got reduced to a total of 6000 of them.
     (2) The Attentional Cascade: Features are applied on the images in stages, the second stage processing would start, only when the features in the first stage are detected in the image.