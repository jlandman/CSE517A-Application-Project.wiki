# Experiment

In this task, we compared the performance of the various machine learning models used throughout the application project:

* Ridge Regression
* Gaussian Process Regression (GPR)
* Support Vector Machines (SVM)
* Principal Component Regression (PCR)
    * 2 and 3 Components

This was done by applying an independent t-test, which compares the distributions of two independent populations. These tests were used to compare the mean absolute error (MAE) of each of the models on test data.

# Results

For each of the five models, 100 trials were conducted with a random 90-10 split into training and test data. The results are shown below:

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/GP.png)

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/Ridge.png)

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/SVM.png)

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/pca2.png)

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/pca3.png)

All four models in a single graph:

![Gaussian Process Regression Error Results](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_4/graphs/Comparison.png)

Pairwise t-tests were performed for the test error of each model. The table below contains the t-statistic and p-value for each pair:

(? , ?) | *Ridge*| *GPR* | *SVM* | *2-PCR* | *3-PCR*
--- | --- | --- | --- | --- | ---
*Ridge* | X | (-9.4 , 2.7e-19) | (-36 , 4.8e-62) | (-46 , 4.6e-109) | (-30 , 7.5e-76)
*GPR* | X | X | (0.21 , 0.83) | (1.0 , 0.32) | (3.63 , 3.5e-4)
*SVM* | X | X | X | (0.57 , 0.56) | (4.66 , 9.0e-6)
*2-PCR* | X | X | X | X | (10 , 2.2e-19)
*3-PCR* | X | X | X | X | X


# Discussion
When looking at all four regression methods on one chart, it is immediately apparent that the gaussian process return results with the most noise. When performing the gaussian process, due to computation restrictions, we used a limited sample of 500 data points randomly sampled from the 40,000 we had available. All other methods were run on the full data set. This may explain some of the randomness in the data.

The best performing method was simple ridge regression, which had a training error between 0.6 and 0.67 and a testing error between 0.64 and 0.66. PCR with 2 components slightly outperformed PCR with 3 components. In general, the error produced by the methods run on all data points were remarkably consistent, even over 100 trials. This suggests how you cut the data into training and testing sets has little effect on the efficacy of these methods and you can expect the results we found here to generalize well to new examples. However, all of these error values are fairly poor. This suggests that the data set is difficult to work with, and despite the results generalizing well, they may not be very useful, as the error is consistently high.