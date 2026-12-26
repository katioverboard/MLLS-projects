## A2.1 Split by sample or woman?
> Split by sample or by woman?. Argue which split matches how the model would be
used. Then show it with numbers: choose a few simple baseline models yourself, and evaluate
each with a random split of samples and with a split that keeps every woman’s samples together.
Report the error for every combination and the gap between the two splits. Prediction first.

(point to table)

The dummy regression showed practically no gap, which was to be expected: It simply predicted the mean GA without taking gene expression into account. kNN showed only a small gap (MAE 0.07 weeks).

For most models, splitting by samples gave slightly smaller errors than splitting by women.
However, the results were very small, the biggest gap being in ridge regression (alpha = 1) 0.36 weeks (~ 2 days).
As the resulting RMSE in both sample and women splits were higher (10.56 and 10.7, respectively) than those of the dummy regression (8.4), the ridge alpha was too weak.
We therefore tested different alpha values (100, 1000, 10000, 30000 and 100000) to find a better penalty-weighting.
The lowest MAE for sample-splits was found with alpha = 10000 (5.79 and alpha = 30000 for women-splits (5.79).
Further, at alpha = 30000 there was pratically no difference between sample and women splits. 
Interestingly, the difference in MSE between the best ridge alpha for sample-splits (a=10000, 5.75) and women-split (a=30000, 5.79) is negligable (0.04, ~ 7 hours), 

Although the difference between the two splits was small in our experiments, we chose to split our data set by women:
The model is meant to predict the GA for new pregnant women, whose samples it has never seen. A random split of samples puts samples for the same women in both training and testing data, which might make the error look smaller than it would be in practise.
Since each woman contributed multiple samples, the data is not independent. Samples from the same woman are likely to share similar genetic expression profiles.
Therefore, the model would learn individual expression patterns, which in turn lowers the resulting test error values.
