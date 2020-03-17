The easiest way to see which test scores are lore or less uncertain is to look at the two density distributions of patients with and without the targeted disease or impairment. 

The plot below (Figure 1) shows the results of a large dataset of patients with and without cognitive impairment.
  > Note: As an example we use a synthetic dataset of 6670 observations based on the dataset collected by the University of Washington’s National Alzheimer’s Coordinating Center (NACC). Researchers who want to use these data for other than illustrative purposes are kindly requested to submit a new request for the original data to the NACC (https://www.alz.washington.edu/). The synthetic data provide similar statistical results, but differ for individuals. Results of the real data are presented in Landsheer (https://doi.org/10.1097/WAD.0000000000000365).


```R
# Code to generate Figure 1
library(UncertainInterval)

data(synthdata_NACC)
names(synthdata_NACC)
barplotMD(synthdata_NACC$ref.1, synthdata_NACC$MOCATOTS.1, plot='densities')
```
![Moca dist](https://user-images.githubusercontent.com/37114265/76842806-27e68780-683b-11ea-9238-0459af1db86c.jpeg)
Figure 1: Mixed densities of patients with (1) and without cognitive impairment. 
