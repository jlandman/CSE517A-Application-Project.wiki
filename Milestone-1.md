# Dataset
## Importance
Estimating the shares performance of a news article before release primarily has financial benefits. Ad revenue on websites is determined by traffic, which in turn is correlated to shares, our target variable. News sites have direct incentives to optimize the number of shares on their websites.
## Share nature
Based on the following plots, we can see our output values are heavily skewed right. As a result, we had much more success developing a classifier for log(shares) rather than number of shares itself.
![Histogram of the number of times an article was shared](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_1/graphs/target_comparison.png)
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
We used 10-fold cross validation to evaluate the best hyperparameter to minimize in sample and out of sample error. For our dataset, 0.05 was found to be optimal.
![Comparison of the in and out of sample errors for various lambdas](https://github.com/jlandman/CSE517A-Application-Project/blob/master/milestone_1/graphs/ridge_lambda.png)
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

Based on randomly selecting a 20% test set from the data, performing our regression 100 times, and averaging together the mean error, mean squared error, and R^2 from each trial we find the following results:

|                    | In Sample | Out of Sample |
| ------------------ |:----------|:--------------| 
| Mean Error         | 0.64289   | 0.64976       |
| Mean Squared Error | 0.75278   | 1.02805       |
| R^2 score          | 0.12776   | -0.18592      |

These results show us that our data is not linearly correlated. The mean error shows us that our predictions are, on average, off by a factor of 2. The in sample R^2 of 0.13 is very weak and the negative out of sample R^2 shows us even that weak correlation is overfit to the training data and does not generalize to new examples, actually performing worse on average than a weight vector of all zeros. 