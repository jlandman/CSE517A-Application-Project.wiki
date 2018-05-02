# Experiment

In this task, we compared the performance of the various machine learning models used throughout the application project:

* Ridge Regression
* Gaussian Process Regression (GPR)
* Support Vector Machines (SVM)
* Principal Component Regression (PCR)
    * 2 and 3 Components

This was done by applying an Analysis of Variance (ANOVA) test, which compares the means of multiple populations. ANOVA was used to compare the means absolute error (MAE) of each of the models.

# Results

For each of the four models, 100 trials were conducted with a random 80-20 split into training and test data. The results are shown below:

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/GP.png)

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/Ridge.png)

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/pca2.png)

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/pca3.png)

All four models in a single graph:

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/Comparison.png)

# Discussion