# Decisions: Project A

## A1.3 Woman vs week:
> For every gene, compute how much of its variance is explained by the
woman it came from, and how much by GA. Write your prediction first. Plot one share against the
other and say what it means for the rest of the project.

Models:
Expression ~ woman_id
Expression ~ GA

### Prediction:
Previous studies (1) have shown a relationship between reduced GA and high concentrations of reproductive hormones.
Throughout pregnancy, the maternal hormone system adapts to the stage of gestatial development.

Although these findings stem from analysis of the endocrinal system, it is reasonable to assume, that genetic expression also varies between gestational ages.
Notably, the model set up by Cathey et al. included adjustments for maternal age, education, martial status, alcohol consumption, environmental tobacco exposure and pre-pregnancy body mass index (BMI).
These factors, in turn, effect the hormonal system in mothers. Since no data about maternal lifestyle is present in this project, the resulting model might include confounding variables.
This could also result in a bigger variance between women samples. 

If the model is based on GA, would it learn to predict the pregnancy status, rather than gene expression?
For instance, the median GA in Control pregnancies was higher in those with Pre eclampsia (29.1 and 23.65, respectively).
Would the model therefore predict samples with higher GA to have similar gene expression profiles to those in the trained Control group? 

At the moment, we believe that by basing the model on the variance of individual women, more variety will be explained.
Since no adjustment for different lifestyles is possible, this model might capture the biological variance better, than one based on GA.  

## A2.1 Split by sample or woman?
> Split by sample or by woman?. Argue which split matches how the model would be
used. Then show it with numbers: choose a few simple baseline models yourself, and evaluate
each with a random split of samples and with a split that keeps every woman’s samples together.
Report the error for every combination and the gap between the two splits. Prediction first.

MAE = sample - random 

### Prediction:
In splitting by samples, all samples are randomly shuffled and divided into training and test data. Since non-control groups donated on average more samples than the control group, control samples might be unevenly distributed among training and test data, leading to biases.
Further, by chance it is also possible to exclude all samples from a single woman, which might impact the model in accurately estimating GA: 
Since this chance is somewhat small, we do not account for variances within a single woman, hence leading to more inaccurate predictions. 

By consciously including all of a woman's samples in either training or test data, we may get higher variances, if the individual shows unusual levels of gene expression.
In this case, it might be worthwhile to investigate the samples used for testing, if the sample size allows. This may reveal women with interesting gene expression, but this may not be feasible for every data set.
As this approach includes all samples of women within the training data, the model learns changes of gene expression depending on GA.
This may help in accurately predicting GA from completely new samples, as the model should recognise trends in gene expression throughout pregnancy.
However, here it is also possible to unevenly distribute women from different groups:
While control samples are the most prominent in the data set (162), only 34 women with early preeclampsia were included.
Although it is very unlikely to get splits with a majority of early preeclampsia patients, the test data might overproportionally include individuals from the control group.
This will result in unreliable predictions, as the training data from non-control groups skews the model.

## A3.2 20-gene panel
>Build the best model that uses at most 20 genes, as if for a cheap PCR
test. Report how much accuracy you lose compared with your full model, and how stable the
chosen genes are when you resample the training data.

### Prediction:
Because ElasticNet and Ridge performed the best in A3.1, we tested them for their ability to predict GA from a small gene subset.
We predict that ElasticNet performs better in this test, because its L1 ratio is an additional hyperparameter that ridge lacks. 
This allows for more fine-tuning for both gene selection panels.
Further, the first panel selects gene that correlates with GA the most. Those genes may be very similar to each other and may carry irrelevant information.
ElasticNet allows shrinkage of coefficients to zero, which may remove such redundant genes.

## A4.1 Residuals across time
>Residuals across time. Plot residuals against true GA. Describe the pattern, explain why
it appears, and test one way to correct it inside your protocol.

### Prediction:
Our tests have shown that gene expression only partly correlates with GA. 
As such, we expect residuals to be over- and underestimated for early and late GA, respectively.
If the model is uncertain, its prediction range towards the average GA, leading to higher errors at the beginning and end of pregnancy.

To correct this, we estimate the compression of predictions within each training set.
By doing so, predictions should get closer to their actual values.
However, this also increases the noise of residuals, leading to a higher RMSE and less accurate GA near the average.

## A4.2 Do complicated pregnancies look older?
>At matched GA, compare residuals for normal pregnancies, preterm birth and preeclampsia.
Say which test you used and what it shows.

### Prediction:
As seen as in A1.2, the highest sampled GA was found in the control group (max 40.3 weeks).
The control group also showed the highest average GA (28 weeks), followed by PPROM (25.1), sPTD (24.4) and lastly early preeclampsia (~23).
While it is to be expected that individuals with premature pregnancies do not reach higher GA, other pregnancy complications also showed on average lower GA age in comparison to regular pregnancies.

It would therefore be expected that our model rather underestimates the GA of pregnancies with complications.
However, complicated pregnancies may exhibit a special gene expression profile, which might correspond with (control) pregnancies of later stages. 
If that is the case, the model may overestimate the GA of non-control pregnancies.

## A4.3 Personalise with one known date.
>Suppose the clinic knows the true GA at a woman’s first visit, from a dating scan. Design a way to use it to correct her later predictions, and an
evaluation that cannot leak. Report the gain on later visits.

offset = true GA - predicted GA
correction = predicted GA + w * offset

Personalisation calculates one individual's offset using the model's prediction for the first visit, substracted by the actual GA from the first visit.
This offset will then be used for the same woman to correct the prediction for subsequent visits.
The correction weight `w` is then used to determine how much of the offset will be applied to the predicted GA.

We believe that this personalised correction helps predicting the GA for earlier and later stages of pregnancy more accurately.
As seen as in A4.1, the model under- and overestimates the GA at such stages. General correction evened this trend among residuals out, but also increased noise.
Because we are using a personalised correction term, the noise should not be as much amplified as using a general correction.

Moreover,the results in A4.2 showed that sPTD and PPROM pregnancies looked older than control ones, after adjustment for GA.
The model might benefit from the correction term in such cases.

## Citations:
(1) Cathey AL, Watkins DJ, Rosario ZY, Vega CMV, Mukherjee B, O’Neill MS, Loch-Caruso R, Alshawabkeh AN, Cordero JF and Meeker JD (2021) Gestational Hormone Concentrations Are Associated With Timing of Delivery in a Fetal Sex-Dependent Manner. Front. Endocrinol. 12:742145. doi: 10.3389/fendo.2021.742145

