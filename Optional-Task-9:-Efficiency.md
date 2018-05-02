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

|Method: |Training: |Testing: |
|Ridge   |          |         |
|GP      |          |         |
|SVM     |          |         |
|PCA 2   |          |         |
|PCA 3   |          |         |
|:------:|:--------:|:-------:|

# Discussion

The most striking feature of this experiment is the significant amount of time required by Gaussian Process Regression.

Normal distribution assumption may not be good

[Complexities of each method]
