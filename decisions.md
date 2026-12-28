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

## A2.3 Where selection happens
> If you filter or select genes, compare doing it once on all
training data with doing it inside each fold. Report how much the first approach inflates your
results.

Selecting genes once on all training data gave a lower MAE than selecting them inside each fold in all six combinations.
The inflation ranged from 0.06 to 0.32 weeks and was largest for ridge regression with 5000 genes (MAE 5.54 outside vs. 5.86 inside).
This happened because the GA of test samples influenced which genes will be selected (data leakage).
To avoid this, we therefore select genes inside each fold.

## A2.4 Validation protocol
>Commit a half-page validation protocol: how you split, which metric
you report, and how you tune hyperparameters (nested, inside the training folds). From here on,
everything follows it.

Split:
All splits are by woman (woman_id).
All samples of one woman are in the same fold, because the model is meant to predict GA for women it has never seen.
We use 5-fold GroupKFold (shuffle=True, random_state=42) as the outer loop.

Metric:
Our primary metric is RMSE in weeks, which penalises large errors more strongly.
We also report MAE, as it is easy to interpret. Both are reported as the mean and standard deviation over the outer folds.
Every model is compared with a dummy regressor that predicts the mean GA.

Hyperparameter tuning:
We use nested cross-validation.
Within each outer training set, an inner 5-fold GroupKFold selects the hyperparameters (e.g. ridge alpha, number of neighbours, number of genes) by lowest RMSE.
The model is then refitted on the whole outer training set and evaluated once on the outer test fold.

Preprocessing:
Every step that learns from the data (scaling, gene selection) is part of the pipeline and fitted on training folds only.
Removing the AFFX control probes uses no GA information and is done beforehand.

Test data:
The unlabelled test set will only be used for the final prediction.

## A3.1 Train and compare
>Choose several model families, tune them inside your frozen
protocol, and compare them on the metrics it names. Justify every choice in your decision log.

Model selection:

*Dummy*:
Baseline, better models must perform better

*Ridge*:
linear, able to handle correlated genes and controls overfitting.
Parameters:
`select__k`, number of genes (500, 1000, 5000, "all"), in the first run ridge selected k=5000 in all outer folds, which was the smallest value in the grid (either 5000 or "all").
Therefore, we extended the grid to fine-tune selection.
`model__alpha`, strength of penalty (1000, 10000, 30000, 100000), the earlier best alpha value (30000) was calculated using all samples, so we included multiple values again for fine-tuning within the folds.

*ElasticNet*:
linear, like ridge, but includes Lasso regulation (l1 ratio).
Parameters:
`select__k`, number of genes (500, 5000), smaller and larger gene sets.
`model__alpha`, strength of penalty (0.1, 0.5, 1), from weak to strong.
`model__l1_ratio`, ratio of lasso-penalty (0.1, 0.5). 0 = ridge, 1 = lasso.

*Lasso*:
linear, like ridge, but some coefficients may become 0. Resulting models may be sparse.
We wanted to compare "pure" ridge and lasso and an even hybrid between these two models. 
If we simply included a L1 Ratio of 1 in ElasticNet, we would not get MAE and RSME values for comparison.
Parameters:
Like ElasticNet, but with a set `l1_ratio` of 1. 

*kNN*
non-linear model, based on similarity between gene expression profiles.
In earlier tests it beat the dummy regressor (MAE 6.52 vs 7.04, woman-split) and got further improved with gene selection (6 with 500 genes).
Given its results, we wanted to include a simple non-linear model for comparison.
Parameters:
`select__k`, number of genes (50, 500, 500), many irrelevant genes may skew the model
`model__n_neighbors`, number of neighbors (5, 10, 20), few neighbors make predictions sensitive to noise

*SVR*
non-linear model, utilises RBF-Kernel to measure similarity based on distance.
Unlike kNN, SVR learns a regularised function from training data. We included it to test if a more complex, non-linear model performs better than kNN and linear models.
Parameters:
`select__k`, Number of genes (500, 5000), smaller and larger gene sets.
`model__C`, error penalty strength (1, 10, 100), from strong to weak.
`epsilon = 0.1` and `gamma = 'scale'` were kept at default to limit runtime.

*Random Forest*
non-linear ensemble of multiple decision trees, each trained on random part of the data. 
A single tree is prone to noise, which is why we take the average of multiple.
We wanted to include a tree-based model to test, whether it captures non-linear relationships better than (non-) linear models.
Parameters:

`select__k`, number of genes (500, 5000), smaller and larger gene sets.
`min_samples_leaf`, miniumum number of samples in a leaf (1, 5), larger values reduce overfitting
`n_estimators = 200` and `max_features = 'sqrt'` were kept at default to limit runtime.

The number of selected genes (`select__k`) was treated as a hyperparameter and tuned separately for each model, as models differ in how sensitive they are to noise.
To limit runtime, computational-heavy models like ElasticNet, Lasso, SVR and random forests were limited to two different gene sets.

## A3.2 20-gene panel
>Build the best model that uses at most 20 genes, as if for a cheap PCR
test. Report how much accuracy you lose compared with your full model, and how stable the
chosen genes are when you resample the training data.

Because ElasticNet and Ridge performed the best in previous test, we selected those models for the 20-gene panel.
We reduced alpha values in the grid (ElasticNet: 0.1, 0.5, 1, 2; Ridge: 1, 10, 100), as we are working with a much smaller subset than in A3.1.
During the first run, the chosen ElasticNet alpha in 4/5 folds was 0.5, which is why we extended the grid to include higher values. 
We also fine-tuned Ridge alphas for gene expression (100, 1000, 10000, 30000) again to avoid data leakage.

## A4.2 Do complicated pregnancies look older?
>At matched GA, compare residuals for normal pregnancies, preterm birth and preeclampsia.
Say which test you used and what it shows.

Because residuals depend on GA (slope 0.58, see A4.1), we only use a GA range that is covered by all groups.
Dependent values (multiple samples from the same woman) violate assumptions for linear regression, which is why we used a Kruskal-Wallis test for comparison for all groups,
followed by Mann-Whitney to investigate potential differences between control and non-control groups.

In this analysis we conduct 3 comparisons: each complication group is compared against controls.
To account for multiple testing, we compared corrections methods from Benjamini-Hochberg and Bonferroni.