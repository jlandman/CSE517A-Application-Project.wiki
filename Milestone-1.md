# Dataset
## Motivation
Understanding the factors governing the popularity of online news articles has numerous benefits. Online advertisement revenue is determined by traffic, which in turn is correlated to shares, our target variable. News sites have direct incentives to optimize the number of shares on their websites. Similarly, writers may be interested in practices that increase the popularity of their work.
## Target Variable: Number of Shares
The distribution of the target variable in the dataset has a strong positive skew, as evident by the plot below. This posed a serious problem for the development of a linear regression model. The few heavily-shared articles would exert inequitable influence over whatever model and loss function was used. Our solution to this problem was to redefine the target variable from shares to log(shares):
![Histogram of the number of times an article was shared](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_1/graphs/target_comparison.png)
This transformation is arguably more intuitive, since the general magnitude of the number of shares contains about as much useful information as the actual number. As seen in the above graph, this representation is much more symmetric than the original number of shares.

## Feature description
There are 7 main classes of features in the data:
* Numbers of items, such as words, unique words, links, images, etc.
* The class of article, i.e. article is lifestyle, business, etc.
* Keyword statistics, the best, average and worst performance of the best, average and worst keywords
* Self-references, the shares of other referenced articles in Mashable
* The day of the week the article was released
* LDA, the latent dirichlet allocation, the closeness of words to different topics
* Text statistics, such as text subjectivity, polarity and positivity/negativity
# Learning
## Linear Regression Model Selection
After experimenting with Lasso, Ridge and Ordinary Least Squares Regressions, we selected Ridge Regression due to it performing better than OLS and being computationally less taxing than Lasso.
## Cross Validation and Hyperparameter selection
We used 10-fold cross validation to evaluate the best hyperparameter for the weight penalty term. The value of lambda that minimized the out of sample error was selected:
![Comparison of the in and out of sample errors for various lambdas](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_1/graphs/ridge_lambda.png)
After some experimentation, it was discovered that the minimum lambda value was heavily influenced by shuffling the data before the cross validation step. In some instances, a pronounced second minimum even appeared:
![A second minimum is found for this shuffling](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_1/graphs/ridge_lambda_2min.png)
To solve this problem, we minimized the cross validation error with respect to lambda using simulated annealing and constantly shuffling the data. For our dataset, a lambda of ~0.17 was found to be optimal:
![Comparison of the in and out of sample errors for various lambdas](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_1/graphs/min_lambda.png)
## Results
In addition, we can look at the final linear regression weight vector to determine which features and class of features have the greatest impact on our prediction. Dividing up into the aforementioned categories, we find the most significant category to be the text features and statistics, while keywords and self-references have the least impact. 
![](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_1/graphs/plot%20of%20feature%20weights.JPG)
Also from this chart, we can observe that there are a couple highly dominant features in the textFeatures category. The 3 largest magnitude weights from our regression are:

| Rank        | Feature           | Weight  |
| ------------- |:-------------:| -----:|
| 1.      | global_rate_negative_words | 0.80625|
| 2.      | global_rate_positive_words      |   -0.75465|
| 3. | global_subjectivity      |    0.51769 |

Which in general suggests the more negative and subjective the article, the greater the number of shares.

### In and Out of Sample Error

Based on randomly selecting a 20% test set from the data, performing our regression 100 times, and averaging together the mean error, mean squared error, and R<sup>2</sup> from each trial we find the following results:

|                    | In Sample | Out of Sample |
| ------------------ |:----------|:--------------| 
| Mean Error         | 0.64289   | 0.64976       |
| Mean Squared Error | 0.75278   | 1.02805       |
| R<sup>2</sup> score          | 0.12776   | -0.18592      |

These results show us that our data is not linearly correlated. The mean error shows us that our predictions are, on average, off by a factor of 2. The in sample R<sup>2</sup> of 0.13 is very weak and the negative out of sample R<sup>2</sup> shows us even that weak correlation is overfit to the training data and does not generalize to new examples, actually performing worse on average than a weight vector of all zeros. 