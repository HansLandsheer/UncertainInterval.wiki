As an example we use a file of the PSA bio-marker for the identification of prostate cancer (Etzioni R, Pepe M, Longton G, Hu C, Goodman G, 1999). First we show the mixed densities of patients with and without the disease:
```{r}
library(UncertainInterval)
data(psa2b)
names(psa2b)
#> [1] "id"   "d"    "t"    "fpsa" "tpsa" "age"
plotMD(psa2b$d, psa2b$tpsa)
abline(v=4, col='red')
```
![Mixed Distributions of PSA scores](https://user-images.githubusercontent.com/37114265/79335028-a2c9bd80-7f21-11ea-8ba9-d70580c546de.jpeg)

It is easy to see that the interpretation of these distributions of scores is problematic. A large overlap is found in the lower region, both distributions have long tails and there are multiple intersections. Both patients with (1) and without (0) prostate cancer can have low or high PSA scores. Using the usual threshold of 4 micro gram per liter (red line), there are a considerable number of miss classifications and especially the number of false negatives (FN = 101) is high when compared to the number of true positives (TP = 128), resulting in a low sensitivity of .56. The table below shows the confusion matrix of all 683 patients.
````{r}
t2 = table (psa2b$tpsa > 4, psa2b$d)
rownames(t2) <- c('PSA <= 4', 'PSA > 4')
addmargins(t2)
#            0   1 Sum
# PSA <= 4 414 101 515
# PSA > 4   40 128 168
# Sum      454 229 683
````
The higher the PSA score, the more certain the presence of prostate cancer is, but patients without prostate cancer can have high PSA values as well. Only the highest PSA values (> 40) leave little doubt that these patients have prostate cancer, but choosing such a high threshold makes that the percentage of false negatives increases greatly.

Determination of the most uncertain test scores may help. The function ui.nonpar dynamically calculates the sensitivity and specificity of the test scores around the intersection to determine the lower and upper threshold of this interval of uncertain scores. This function uses the rank order of the sampled test scores and is non-parametric. The default values for the sensitivity and specificity of the test scores within the uncertain interval is .55, which means that the ratios TP/FN and TN/FP are .55/(1-.45) = 1.22.

This interval is located around the intersection, which is determined in the ui.nonpar function by density estimation. The estimation of the point of intersection is therefore semi-parametric. If needed, this estimation can be overridden by setting the intersection parameter of the ui.nonpar function.
````{r}
(res=ui.nonpar(psa2b$d, psa2b$tpsa))
#        cp.l         cp.h           FN           TP           TN           FP 
#     1.92000      4.00000     27.00000     33.00000     55.00000     45.00000 
#       UI.Se        UI.Sp intersection 
#     0.55000      0.55000      2.81317 
# Warning message:
# In ui.nonpar(psa2b$d, psa2b$tpsa) : More than one point of intersection. Highest density used. 
````
> Please note that a warning is generated. A second point of intersection is found. We ignore these secondary points, as there are low densities there.

The thresholds found are 1.92 and 4.00 and 27 + 33 + 55 + 45 = 160 observations are considered as uncertain or indeterminate. The function quality.threshold provides the quality indices of the lower and upper less uncertain intervals (called MCI’s or More Certain Intervals). The MCI’s concern the patients who actually receive a classification for or against the possible presence of the targeted condition. Patients with an uncertain test score do not receive the classification 'uncertain'. A classification as uncertain points to the necessity of additional data before making a decision or awaiting further developments by watchful waiting or active monitoring. In this case (using the default uncertain interval), the number of false negatives is reduced to 41 of the 355 patients who receive a classification against the targeted condition.
````{r}
(out=quality.threshold(psa2b$d, psa2b$tpsa, res[1], res[2]))
#> $table
#>                             ref
#> class                          0   1 Sum
#>   0 (test < threshold.lower) 314  41 355
#>   Uncertain / NC             100  60 160
#>   1 (test > threshold.upper)  40 128 168
#>   Sum                        454 229 683
#> 
#> $cut
#> threshold.lower threshold.upper 
#>            1.92            4.00 
#> 
#> $indices
#> MCI.Proportion.True             MCI.CCR         MCI.balance 
#>           0.3231358           0.8451243           5.4567901 
#>              MCI.Sp              MCI.Se             MCI.NPV 
#>           0.8870056           0.7573964           0.8845070 
#>             MCI.PPV            MCI.SNPV            MCI.SPPV 
#>           0.7619048           0.7943659           0.8638364 
#>             MCI.LR-             MCI.LR+               MCI.C 
#>           0.2588657           6.3441048           0.8689366
````
The sensitivity for the patients who receive a decision for or against the disease has increased to .76. It was 128/228 = .56, so there is a big improvement but it is still a sensitivity that is wanting. Specificity is reduced slightly to .89, as the uncertain interval deselects 55 (TN) + 45 (FP) = 100 non-patients, for which the test score is considered as too uncertain. The Negative Predictive Value (NPV) has increased from .80 to .88. Of course, the Positive Predictive Value (PPV) remains the same as the upper threshold is equal to the commonly used single threshold of 4.

> NOTE: For the calculation of MCI.Se and MCI.Sp only the scores outside the uncertain interval are considered. The indicators Se and Sp are developed for use with a single cut-point. Using the upper and lower bound of the uncertain interval as single cut-points would lead to considering the uncertain test scores as classification errors, which makes no sense. The classification 'uncertain' would lead to more cautious action, such as awaiting further developments.  

> NOTE: The size of the uncertain interval is open for discussion. In the case of PSA it is certainly possible to argue for a wider interval of uncertain test scores.  

The function quality.threshold.uncertain provides detailed quality indices for the uncertain interval when applied to the sample. This functions only considers the test scores within the uncertain interval, using the point of intersection as a natural cut-point. The point of intersection is the place where the two distributions have equal densities and the point where the sum of the errors `(FP + FN)` is minimized. The point of intersection is in principle equal to the threshold where the Youden index `(Se + Sp - 1)` is maximized. The indices show a low quality for this range of test scores, indicating that these test scores provide very uncertain information about the true status of these patients.
````{r}
(t2 = quality.threshold.uncertain(psa2b$d, psa2b$tpsa, res[1], res[2]))
#> $intersection
#> [1] 2.81317
#> 
#> $table
#>                                              ref
#> UI.class                                        0  1 Sum
#>   0 (threshold.lower <= test < intersection)   55 27  82
#>   1 (intersection <= test <= threshold.upper)  45 33  78
#>   Sum                                         100 60 160
#> 
#> $cut
#> threshold.lower threshold.upper 
#>            1.92            4.00 
#> 
#> $indices
#> Proportion.True          UI.CCR      UI.balance           UI.Sp 
#>       0.3750000       0.5500000       1.2222222       0.5500000 
#>           UI.Se          UI.NPV          UI.PPV         UI.SNPV 
#>       0.5500000       0.6707317       0.4230769       0.5500000 
#>         UI.SPPV          UI.LR-          UI.LR+            UI.C 
#>       0.5500000       0.8181818       1.2222222       0.5740000
````
It is easy to see in figure 3, that the scores of the patients in the uncertain interval have a relatively flat distribution, have a considerable overlap and can hardly be distinguished from each other. Patients from both distributions have similar or slightly lower or higher scores.
````{r}
sel = psa2b$tpsa >= res[1] & psa2b$tpsa <= res[2]
plotMD(psa2b$d[sel], psa2b$tpsa[sel], subtitle='Uncertain Interval PSA Scores')
````
![PSA UI](https://user-images.githubusercontent.com/37114265/79340963-571c1180-7f2b-11ea-901a-3e0c9421f4f6.jpeg)
