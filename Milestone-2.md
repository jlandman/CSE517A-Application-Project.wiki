# Dataset
See the Wiki page for Milestone 1 for a description of the dataset.

# Learning
## Kernel Selection
Linear, polynomial, and rbf kernels were selection for comparison due to their common use as well as their ease of implementation using common R packages.
## Parameter Value Selection
### Polynomial Kernel
We used 10-fold cross validation to select the best combination of kernel parameter values for the polynomial kernel. The current implementation of the polynomial kernel take 3 parameters: degree, scale, and offset. The parameter values tested included degrees: 1, 2, and 3; scales: 0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, and 4; offsets: -2, -1, 0, 1, and 2. Some combinations of these parameters produces negative values of the variance of the validation data, these combinations were dropped from consideration.
![Comparison of the nlpd of different combinations of parameter values](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_2/graphs/poly_error.png)
### RBF Kernel
Again, we used 10-fold cross validation to select the best sigma value for the rbf kernel. The values tested included the values from 0 to 1 with a step size of 0.1.
![Comparison of the nlpd of different parameter values](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_2/graphs/rbf_error.png)
## Final Model Selection
## Final Test Error