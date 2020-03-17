The easiest way to see which test scores are lore or less uncertain is to look at the two density distributions of patients with and without the targeted disease or impairment. 

The plot below (Figure 1) shows the results of a large dataset of patients with and without cognitive impairment.
  > Note: As an example we use a synthetic dataset of 6670 observations based on the dataset collected by the University of Washington’s National Alzheimer’s Coordinating Center (NACC). Researchers who want to use these data for other than illustrative purposes are kindly requested to submit a new request for the original data to the NACC (https://www.alz.washington.edu/). The synthetic data provide similar statistical results, but differ for individuals. Results of the real data are presented in Landsheer (https://doi.org/10.1097/WAD.0000000000000365).


```R
# Code to generate Figure 1
library(UncertainInterval)
data(synthdata_NACC)
# names(synthdata_NACC)
df = na.omit(data.frame(ref.1=synthdata_NACC$ref.1, MOCATOTS.1=synthdata_NACC$MOCATOTS.1))
x = barplotMD(df$ref.1, df$MOCATOTS.1, plot='densities')
get.intersection(df$ref.1, df$MOCATOTS.1)
segments(x0=(x[2,23+1]+x[1,24+1])/2, y0=0, y1=.12, col='red')
# offset by 1, because the first score is 0
```
![Moca dens](https://user-images.githubusercontent.com/37114265/76850353-7f8af000-6847-11ea-835f-125722749a2e.jpeg)  
**Figure 1: Mixed densities of the Montreal Cognitive Assessment scores of patients with (1) and without cognitive impairment (0).**

> Note: Regretfully there is a bug in the BarplotMD function of version 0.5.2 and earlier: the legend is coded reversely. This will be repaired in the next version. Figure 1 has the correct coding.

It is easy to see that not all MoCA test scores have the same validity. The lower scores uniquely identify patients with cognitive impairment, while the higher scores provide large probabilities to identify a patient without cognitive impairment while they have a low probability to identify a patient with cognitive impairment. There is a middle range of test scores that are problematic: they show both high probabilities to identify  patients with and patients without cognitive impairment. These test scores are called uncertain.

Typically, these uncertain test scores are found around the point of intersection, the point where the two densities are equal to each other.


