## A2.1 Split by sample or woman?
> Split by sample or by woman?. Argue which split matches how the model would be
used. Then show it with numbers: choose a few simple baseline models yourself, and evaluate
each with a random split of samples and with a split that keeps every woman’s samples together.
Report the error for every combination and the gap between the two splits. Prediction first.

(point to table)

Although the difference between the two splits was small in our experiments, we chose to split our data set by women:
The model is meant to predict the GA for new pregnant women, whose samples it has never seen. A random split of samples puts samples for the same women in both training and testing data, which might make the error look smaller than it would be in practise.
Since each woman contributed multiple samples, the data is not independent. Samples from the same woman are likely to share similar genetic expression profiles.
Therefore, the model would learn individual expression patterns, which in turn lowers the resulting test error values.

## A2.2 Explain the gap
> For each test sample, find its most similar training sample in expression
space. How often is it another sample from the same woman, under each split? Use that number
to explain the gap you found in A2.1.

(point to table)

Nearest neighbor analysis showed that for around 60% of test samples, the most similar training sample came from the same women, when splitting by samples.
The kNN (k=5) gap found in A2.1 was small (0.07) likely because of the differences in GA between samples of the same woman.
Despite the similarities, the calculated gap was around 8 weeks, which is larger than the average time between samples (5.52).
Therefore, finding similarities between gene expression profiles does not help in predicting a similar GA.

The GA gap between different women was smaller in women-splits (8.25 weeks) than in sample-splits (9.23). This indicates that splitting the data set by women may improve GA prediction.