# Dataset
See the Wiki page for Milestone 1 for a description of the dataset.

# Learning
## Kernel Selection
Linear, polynomial, and rbf kernels were selection for comparison due to their common use as well as their ease of implementation using common R packages.
## Parameter Value Selection
### Polynomial Kernel
We used 10-fold cross validation with training set 1 to select the best combination of kernel parameter values for the polynomial kernel. The current implementation of the polynomial kernel take 3 parameters: degree, scale, and offset. The parameter values tested included degrees: 1, 2, and 3; scales: 0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, and 4; offsets: -2, -1, 0, 1, and 2. Some combinations of these parameters produces negative values of the variance of the validation data, these combinations were dropped from consideration.
![Comparison of the nlpd of different combinations of parameter values](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_2/graphs/poly_error.png)
The chosen combination () is shown on the plot.
### RBF Kernel
Again, we used 10-fold cross validation with training set 1 to select the best sigma value for the rbf kernel. The values tested included the values from 0 to 1 with a step size of 0.1.
![Comparison of the nlpd of different parameter values](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_2/graphs/rbf_error.png)
As seen in the graph, the nlpd value converges to around -9 which is also seen when extending the margins of the graph. Each successive value for sigma changes the nlpd very little. For this reason, a sigma of 1 was chosen.
## Final Model Selection
We used 10-fold cross validation with training set 2 to choose between the linear, polynomial, and rbf kernels. Pairwise t-tests were used to assess the significance of differences between the distributions of nlpd values for each. All t-tests were significant implying that each kernel produces significantly different nlpd values than the others. We then chose the model with the smallest average nlpd value across all folds. The chosen model was a Gaussian Process using the polynomial kernel with degree=3, scale=4, and offset=2.
## Final Test Error
After selecting the best model, we retrained the model using all training data points (training sets 1 and 2 were combined) and tested it using the test set held out at the beginning. We calculated the nlpd value on the training and test sets as well as the mean squared error value for the training and test sets.