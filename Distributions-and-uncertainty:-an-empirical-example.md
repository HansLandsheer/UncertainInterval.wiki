The easiest way to see which test scores are lore or less uncertain is to look at the two density distributions of patients with and without the targeted disease or impairment. 

The plot below (Figure 1) shows the results of a large dataset of patients with and without cognitive impairment.
  > Note: For use as an example, a single data set of 6670 observations is generated based on the NACC dataset,  collected by the University of Washington’s National Alzheimer’s Coordinating Center (NACC). The synthetic data provide similar statistical results, but differ for each individual and each clinical center. These data are provided as data for the replication of the examples. Results of the real data are presented in Landsheer (https://doi.org/10.1097/WAD.0000000000000365).

  > Researchers who want to use these data for other purposes than replication of the results presented here, are kindly requested to submit a new request for the original data to the NACC. The user of the data may either get a new file or request a file using the specifications of the original data file (https://www.alz.washington.edu/).


```R
# Code to generate Figure 1
library(UncertainInterval)

data(synthdata_NACC)
names(synthdata_NACC)
barplotMD(synthdata_NACC$ref.1, synthdata_NACC$MOCATOTS.1, plot='densities')
```
