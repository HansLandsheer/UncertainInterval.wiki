The easiest way to see which test scores are more or less uncertain is to look at the two density distributions of patients with and without the targeted disease or impairment. 

The plot below (Figure 1) shows the results of a large dataset of patients with and without cognitive impairment.
  > Note: As an example we use a synthetic dataset of 6670 observations based on the dataset collected by the University of Washington’s National Alzheimer’s Coordinating Center (NACC). Researchers who want to use these data for other than illustrative purposes are kindly requested to submit a new request for the original data to the NACC (https://www.alz.washington.edu/). The synthetic data provide similar statistical results, but differ for individuals. Results of the real data are presented in Landsheer (https://doi.org/10.1097/WAD.0000000000000365).


```{r}
# Code to generate Figure 1
library(UncertainInterval)
data(synthdata_NACC)
# names(synthdata_NACC)
df = na.omit(data.frame(ref.1=synthdata_NACC$ref.1, MOCATOTS.1=synthdata_NACC$MOCATOTS.1))
x = barplotMD(df$ref.1, df$MOCATOTS.1, plot='densities')
get.intersection(df$ref.1, df$MOCATOTS.1)
# draw a red line at the point of intersection
segments(x0=(x[2,23+1]+x[1,24+1])/2, y0=0, y1=.12, col='red') 
# offset by 1, because the first score is 0
```
![Moca dens](https://user-images.githubusercontent.com/37114265/76855164-da751500-6850-11ea-83ba-29de58ef7d05.jpeg)    
**Figure 1: Mixed densities of the Montreal Cognitive Assessment (MoCA) scores of patients with (1) and without cognitive impairment (0).**

> Note: Regretfully there is a bug in the BarplotMD function of version 0.5.2 and earlier: the legend is coded reversely. This will be repaired in the next version. Figure 1 has the correct coding.

It is easy to see that not all MoCA test scores have the same validity. The lower scores uniquely identify patients with cognitive impairment, while the higher scores provide large probabilities to identify a patient without cognitive impairment while they also have a (low) probability to identify a patient with cognitive impairment. The upper and lower test scores at the ends of the scale offer therefore a high validity. There is an in-between interval of test scores that are problematic: they show both high probabilities to identify  patients with and patients without cognitive impairment. These test scores can be called uncertain.   

Clearly, the two distributions have considerable overlap. The red line shows the point of intersection where the densities of the two distributions are equal. This point is often called the optimal threshold, because the sum of errors (False Positive and False Negative classifications) is minimal when that point is used as a dichotomous cut-point for classification. However, a lot of errors (False Positives and False Negatives) are made when using this point of intersection (red line) as a single cut-point and most errors are concentrated around that point. We can also see that reducing decisions to errorless test scores where the two distributions do not overlap at all, would reduce the number of classifiable patients sharply. So the question is if we can find an interval of test scores where most errors are made, that do not offer a sound basis for classification for or against the presence of the target condition, while we still can classify most patients correctly (although not completely errorless). In that way, we could reduce the amount of errors substantially.   

Typically, the uncertain test scores are found around the point of intersection, the point where the two densities are equal to each other. In other words: most classification errors are made when test outcomes are close to the point of intersection. In figure 1, the estimate of the point of intersection is 23.5 (red line). The estimate of the point of intersection is equal (or almost equal) to the Youden threshold, the point where the sum of Sensitivity and Specificity is maximized and the sum of classification errors is minimized.  

The UncertainInterval package offers [various functions](https://github.com/HansLandsheer/UncertainInterval/wiki/The-various-functions-for-determining-an-uncertain-interval) to estimate the range of test scores that are considered to offer insufficient certainty to make a decision for or against the presence of the impairment or disease or for decisive medical action. The RPV function offers a straightforward criterion for the uncertainty: odds of the presence of the impairment between 2 and .5. In other words: when at best there is for every two correct decisions one false decision, this is called too uncertain. This criterion is not universal. There are situations where we accept considerable decision uncertainty. This is most evident when a disease is fatal if left untreated, while the effective treatment is relatively harmless for a patient who has been diagnosed false positively. However, in many situations we have to deal with illnesses which are less serious, with illnesses that have no known effective treatment, or with treatments that have serious side effects and that are most unwanted when a patient does not have the disease.

# What to do with uncertain test results?
When a test result is found that is considered as too uncertain, various line of actions can be taken:
* Re-testing, when there is the suspicion that the test result is not representative for the patient as the result of disturbing factors.
* Applying an additional, preferably better test.
* Awaiting further developments, after instructing the patient which signs indicate a worsening of the impairment or disease.
* Active periodical monitoring whether the disease has possibly grown worse.


