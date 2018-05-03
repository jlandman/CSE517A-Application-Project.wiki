# Experiment

In this task, we compared the testing and training efficiency of four different machine learning models examined over the course of the application project:

* Ridge Regression
* Gaussian Process Regression (GPR)
* Support Vector Machines (SVM)
* Principal Component Regression (PCR)
    * 2 and 3 Components

# Results

For each model, the wall clock time was recorded for both training and testing 100 trials. The plots and mean values of these times are as follows:


| ![RidgeTrain](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/Ridge_train.png)  | ![RidgeTest](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/Ridge_test.png) | 
|:---:|:---:|

| ![GPR Train](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/GP_train.png)  | ![GPR Test](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/GP_test.png) | 
|:---:|:---:|

| ![SVM Train](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/SVM_train.png)  | ![SVM Test](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/SVM_test.png) | 
|:---:|:---:|

| ![2PCR Train](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/pca2_train.png)  | ![2PCR Test](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/pca2_test.png) | 
|:---:|:---:|

| ![3PCR Train](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/pca3_train.png)  | ![3PCR Test](https://github.com/jlandman/CSE517A-Application-Project/blob/master/optional_9/graphs/pca3_test.png) | 
|:---:|:---:|

Mean Times:

|Method  |Training Time (s)  |Testing Time (s)  |
|:------:|:--------:|:-------:|
|Ridge   |0.0150    |0.2197   |
|GPR*     |0.1714    |0.0497   |
|SVM     |-         |-        |
|2-PCR   |0.0123    |0.0063   |
|3-PCR   |0.0090    |0.0078   |


Pairwise t-tests were performed for the total time taken by each model. The table below contains the t-statistic and p-value for each pair:

(T , p) | *Ridge*| *GPR* | *SVM* | *2PCR* | *3PCR*
--- | --- | --- | --- | --- | ---
*Ridge* | X | (-38 , 4.9e-96) | (? , ?) | (14 , 2.0e-32) | (-16 , 2.6e-37)
*GPR* | X | X | (? , ?) | (42 , 2.6e-105) | (43 , 4.2e-106)
*SVM* | X | X | X | (? , ?) | (? , ?)
*2PCR* | X | X | X | X | (2.5 , 0.014)
*3PCR* | X | X | X | X | X


# Discussion

The most striking feature of this experiment is the significant amount of time required by Gaussian Process Regression and SVM. Due to significant computation time, for the gaussian process, we only performed training on 450 samples and tested on 50 samples. Regardless, the regression was outperformed by both Ridge Regression and PCA. For SVM, we evaluated the whole set, but only ran 10 iterations, again due to significant computation time. Both Ridge Regression and PCA run quickly, taking an average of [] and [] to train, respectively and [] and [] to test, respectively. This is significantly faster than the performance of SVM and GP.

One feature of the data that we can observe in PCA and in Ridge regression is a significant peak close to 0 seconds. As part of the [scikit-learn library](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html) we are using, you can select the solver you use to minimize the loss function. Ours is set to "auto", which means the program can select which solver it feels is the most appropriate for the dataset. As a result, for some problems, it may select a solver that can solve that particular problem quickly, resulting in bimodality in the results.

Here are the complexities of each method:
* Ridge Regression: O(n,d) = O(d^2*(n + d))
* Gaussian Processes: O(n,d) = O(n^3)
* SVM with RBF Kernel: O(n,d) = O(max(n,d)  min (n,d)^2)
* PCA: O(n,d) = O(nd log(k) + (d + n)k^2) (where k is number of principle components)

Sources:

* Chapelle, Olivier. "Training a support vector machine in the primal." Neural Computation 19.5 (2007): 1155-1178.
* Halko et al. "Finding Structure With Randomness: Probabilistic Algorithms for Constructing Approximate Matrix Decompositions" (2010)


