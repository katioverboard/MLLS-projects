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
Notably, the model set up by Cathey et al. included adjustments for maternal age, education, martial status, alcohol consumption, evnironmental tobacco exposure and pre-pregnancy body mass index (BMI).
These factors, in turn, effect the hormonal system in mothers. Since no data about maternal lifestyle is present in this project, the resulting model might include confounding variables.
This could also result in a bigger variance between women samples. 

If the model is based on GA, would it learn to predict the pregnancy status, rather than gene expression?
For instance, the median GA in Control pregnancies was higher in those with Pre eclampsia (29.1 and 23.65, respectively).
Would the model therefore predict samples with higher GA to have similar gene expression profiles to those in the trained Control group? 

At the moment, I believe that by basing the model on the variance of individual women, more variety will be explained.
Since no adjustment for different lifestyles is possible, this model might capture the biological variance better, than one based on GA.  


## Citations:
(1) Cathey AL, Watkins DJ, Rosario ZY, Vega CMV, Mukherjee B, O’Neill MS, Loch-Caruso R, Alshawabkeh AN, Cordero JF and Meeker JD (2021) Gestational Hormone Concentrations Are Associated With Timing of Delivery in a Fetal Sex-Dependent Manner. Front. Endocrinol. 12:742145. doi: 10.3389/fendo.2021.742145

