# Determination of the uncertain interval of ordinal test scores

## The `RPV` function
First, we determine the uncertain interval of the MoCA dataset. As these data are ordinal, the `RPV` function is suitable.
```{r}
library(UncertainInterval)
data(synthdata_NACC)
df = na.omit(data.frame(ref.1=synthdata_NACC$ref.1, MOCATOTS.1=synthdata_NACC$MOCATOTS.1))
ui = RPV(df$ref.1, df$MOCATOTS.1, reliability = .83, roll.length=5)
ui$result
## $result
##                   Negative Decisions Uncertain Positive Decisions
## scores            26-30              22-25     0-21              
## n                 1912               1406      1750              
## total.sample      37.7%              27.7%     34.5%             
## correct.decisions 85.1%              NA%       91.7%             
## true.neg.status   66.8%              27.2%     6.0%              
## true.pos.status   10.8%              28.3%     60.9%             
## realized.odds     5.732              1.124     10.986   
```

The `$result` table shows the results for the current sample, calculated with the provided parameters. The rows show for each of the three classifications (Negative, Uncertain, and Positive):   
* scores: ranges of the test scores for the three categories.
* total.sample: percentages of the total sample.
* correct.decisions: percentages of correct negative and positive decisions (NPV and PPV).
* true.neg.status: percentages of patients with a true negative status 
* true.pos.status: percentages of patients with a true positive status 
* realized.odds: The odds that are realized in the sample for each of the three categories. The odds of the Negative classification concerns the absence of the targeted condition, the odds of the uncertain range of test scores concerns the odds for the targeted condition and the odds of the negative classification concerns the presence of the target condition. 

Although Sp = Negative Decisions | true.neg.status = .668 and Se = Positive Decisions | true.pos.status = .609, please be aware that these are underestimates, as **all** test scores in the uncertain interval are considered as errors. Both specificity and sensitivity are developed for dichotomous classifications, not for three classes.   
NPV = proportion of Negative Classifications that are correct = .851. PPV = proportion of Positive Classifications that are correct = .917. NPV and PPV can be calculated over any interval of test scores and are therefore also suitable for trichotomous classifications. The NPV can also be calculated from the odds: `NPV = 5.732/(1+5.732) = 0.8514557` and `PPV = 10.986 / (1+10.986) = 0.9165693`. For all test scores in the uncertain interval, `PPV = 1.124/(1+1.124) = 0.5291902` (all test scores used for positive predictions) and `NPV = 1 - PPV = 1 - 0.5291902 = 0.4708098` (all test scores used for negative predictions). Please note that these predictive values are close to .5, that is, for every patient with a test score in this interval and correctly classified, there is close to 1 patient erroneously classified.

The reliability is used to calculate the roll.length that determines the amount of smoothing that is applied. The smoothing is applied by calculating the rolling mean of several consecutive test scores. The roll.length is the total length of the range around the test score, for example with roll.length = 5, the test score 3 is smoothed by using the mean of the test scores 1 to 5.

To ensure regular smoothing the roll.length has to be even. When the calculations produce an uneven roll.length a warning is issued to allow for an adjustment. When roll.length is set to 1, no smoothing is applied.

Often, the smoothing has no large effect on the determination of the interval of uncertain test scores. In this case:

```{r}
RPV(df$ref.1, df$MOCATOTS.1, reliability = .83, roll.length=1)$result["scores","Uncertain"] 
RPV(df$ref.1, df$MOCATOTS.1, reliability = .83, roll.length=3)$result["scores","Uncertain"] 
RPV(df$ref.1, df$MOCATOTS.1, reliability = .83, roll.length=5)$result["scores","Uncertain"] 
RPV(df$ref.1, df$MOCATOTS.1, reliability = .83, roll.length=7)$result["scores","Uncertain"] 

```
| reliability | roll.length  | Uncertain Interval |
| ------------- | ------------- | ------------- |
| 1 | 1  | 23-25 |
| .97 | 3  | 23-25  |
| .86 | 5 | 22-25  |
| .80 |  7 | 22-25  |

This also means that, as such,  the reliability of the test has no large influence on the determination of the uncertain interval. When the reliability is unknown, the effect for different values can be studied in a what-if scenario. In that case, do not use roll.length, as this overrides the use of reliability.

```{r}
RPV(df$ref.1, df$MOCATOTS.1, reliability = 1)
RPV(df$ref.1, df$MOCATOTS.1, reliability = .97)
RPV(df$ref.1, df$MOCATOTS.1, reliability = .88) 
RPV(df$ref.1, df$MOCATOTS.1, reliability = .80) 
# Results not shown here
```


> In the next version the default of reliability will be set to 1, leaving it to the user to use it or not (and making the error message disappear when reliability is not set). It is recommended to use more smoothing when the reliability is lower.

## The 'ui.ordinal' function

An older function in the UncertainInterval package is ui.ordinal. This function is intended for exploration of relatively small samples. To obtain a similar result as for the `RPV` results, the constraints have to be tweaked.
```{r}
ui.ordinal(df$ref.1, -df$MOCATOTS.1, constraints = c(C = 1, Acc = 1, lower.ratio = .5, upper.ratio = 2))$candidates[1:2,]
```
By setting the constraints C (AUC) and Acc (Accuracy) to 1, they are disabled. Setting the lower.ratio to .5 and the upper.ratio to 2, similar constraints are used as in the `RPV` function. In this function no smoothing takes place.  

> **Negation**. Most functions in the UncertainInterval package assume that higher scores indicate the target condition. As the MoCA uses the lower scores to indicate impairment, the scores need to be negated (`-df$MOCATOTS.1`).  

The results are:  
```{r}
#    lowerbound upperbound     UI.Sp     UI.Se    UI.Acc  UI.ratio
# 3         -25        -23 0.7663866 0.3576779 0.5730735 0.8306454
# 11        -25        -22 0.6888218 0.5389785 0.6095306 1.0401748
#         UI.C UI.n    MCI.Sp    MCI.Se   MCI.Acc     MCI.C MCI.n
# 3  0.5631401 1129 0.8843020 0.8646330 0.8738258 0.9209535  3939
# 11 0.6312565 1406 0.9177001 0.8495763 0.8825778 0.9257795  3662
#    Loss
# 3  0.2677218
# 11 0.2925008
```

The UI estimates (`UI.Sp, UI.Se, UI.Acc, UI.ratio and UI.C`) provide the results for the uncertain interval, while the MCI estimates (`MCI.Sp, MCI.Se, MCI.Acc and MCI.C`) provide the results for the more certain intervals outside the uncertain interval. The `C` stands for concordance or AUC or AUROCC (Area Under the Receiver Operating Characteristics Curve).  

Please note that the estimates for `MCI.Se` and `MCI.Sp` differ from the (inappropriate) estimates of Se and Sp mentioned below the table of the `RPV` results. For `MCI.Se` and `MCI.Sp` the test scores of the uncertain interval are omitted, another way to handle the inappropriateness of the sensitivity and specificity statistics.

These results can also be obtained by using the functions 'quality.threshold' (for the more certain intervals) and 'quality.threshold.uncertain' (for the uncertain interval).

```{r}
quality.threshold(df$ref.1, -df$MOCATOTS.1, -25, -22)
# $table
#                             ref
# class                         0    1  Sum
# 0 (test < threshold.lower) 1628  284 1912
# NA                          662  744 1406
# 1 (test > threshold.upper)  146 1604 1750
# Sum                        2436 2632 5068
# 
# $cut
# threshold.lower threshold.upper 
# -25             -22 
# 
# $indices
# prevalence correct.classification.rate 
# 0.5155653                   0.8825778 
# balance.correct.incorrect   specificity 
# 7.5162791                   0.9177001 
# sensitivity   negative.predictive.value 
# 0.8495763                   0.8514644 
# positive.predictive.value   SNPV 
# 0.9165714                   0.8591701 
# SPPV                        neg.likelihood.ratio 
# 0.9116837                   0.1639138 
# pos.likelihood.ratio        concordance 
# 10.3229336                  0.9257795 
```
Please not that the negation is also applied to the thresholds. Some of the terminology is different:   
* correct.classification.rate = MCI.Acc
* negative.predictive.value = predictive value for the negative MCI class
* positive.predictive.value = predictive value for the positive MCI class   
but most names speak for themselves.  

The function `quality.threshold.uncertain` uses the intersection as a threshold within the uncertain interval, so that the higher scores are used for a positive classification and the lower scores for a negative classification. This allows the calculation of sensitivity and specificity for these scores. 

> The NPV and PPV reported by the `quality.threshold.uncertain` function are also calculated using the intersection as a threshold, causing these values to deviate from the NPV and PPV mentioned above for the RPV function. The latter are calculated using all test scores of the uncertain interval for either a positive or a negative classification. As this may be confusing this will be resolved in some way in later versions.

```{r}
quality.threshold.uncertain(df$ref.1, -df$MOCATOTS.1, -25, -22)
# $intersection
# [1] -23.53688
# 
# $table
# ref
# UI.class                                        0   1  Sum
# 0 (threshold.lower <= test < intersection)  456 343  799
# 1 (intersection <= test <= threshold.upper) 206 401  607
# Sum                                         662 744 1406
# 
# $cut
# threshold.lower threshold.upper 
# -25             -22 
# 
# $X2
# n   n  sum     X2 df     p
# TN.FP   456 206  662 94.411  1 0.000
# FN.TP   343 401  744  4.522  1 0.033
# overall 799 607 1406 73.169  1 0.000
# 
# $t.test
# mean.0        mean.1             t            df             p 
# -2.396224e+01 -2.342742e+01 -9.376687e+00  1.403276e+03  2.632542e-20 
# 
# $indices
# prevalence                  correct.classification.rate 
# 0.5291607                   0.6095306 
# balance.correct.incorrect   specificity 
# 1.5610200                   0.6888218 
# sensitivity                 negative.predictive.value 
# 0.5389785                   0.5707134 
# positive.predictive.value   SNPV 
# 0.6606260                   0.5990571 
# SPPV                        neg.likelihood.ratio 
# 0.6339754                   0.6692900 
# pos.likelihood.ratio        balance.with.without 
# 1.7320571                   1.1238671 
# concordance 
# 0.6312565 
```
