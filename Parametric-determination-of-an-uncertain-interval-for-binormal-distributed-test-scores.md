Generalization is easier when a valid parametric model can be applied, such as the bi-normal model. The advantage of a valid parametric model for the test is that we have a population model that allows for greater precision, accuracy and power. Results of a representative sample can be used to estimate population values and can be more easily generalized to other representative samples. 

Another approach of the PSA data-set is the use of a transformation, so that a bi-normal model can be applied. From a statistical point of view, we can ask whether a transformation of these test scores could be used to improve on the distribution. In this case, we can use the Box-Cox transformation (available in the car package) to improve the distributions.

````{r}
library(UncertainInterval)
library(car)
data(psa2b)
p1 = powerTransform(psa2b$tpsa)
t_tpsa = bcPower(psa2b$tpsa, p1$roundlam)

par(mfrow=c(1,2), oma = c(0, 0, 2, 0))
qqPlot(t_tpsa[psa2b$d==0])
#> [1] 116 362
qqPlot(t_tpsa[psa2b$d==1])
#> [1] 200 214
mtext('Normalized PSA scores', outer = TRUE, cex = 1.5)
par(mfrow=c(1,1))
````
![normalized psa](https://user-images.githubusercontent.com/37114265/79346945-48395d00-7f33-11ea-8dd9-0dd07a7273a5.jpeg)

The Box-Cox transformation limits skewness of the data by applying a power transformation. This transformation maintains the rank order of the data, but changes its distribution. The method searches for the power transformation that results in the lowest variance. The intention of the method is to transform the data to a shape that is more similar to a normal distribution. There is no guarantee, but the two qq plots above show that a reasonable approximation of normal distributions is reached. The qqPlot function reports the cases that are outliers, both for the patients without prostate cancer (psa2b$d==0) and for the patients with prostate cancer (psa2b$d==1). Clearly, the transformation does not solve all problems with outliers.    

The next figure shows how the data are approximated using a bi-normal model and the result for the uncertain interval when applying the bi-normal model with the `ui.binormal` function. The red lines show the uncertain interval.
````{r}
plotMD(psa2b$d, t_tpsa, model='binormal', position.legend = 'topleft')
(res1=ui.binormal(psa2b$d, t_tpsa))
#> Warning in nlopt.ui(UI.Se = UI.Se, UI.Sp = UI.Sp, mu0 = m0, sd0 = sd0, mu1
#> = m1, : More than one point of intersection. Highest used.
#> $status
#> [1] 4
#> 
#> $message
#> [1] "NLOPT_XTOL_REACHED: Optimization stopped because xtol_rel or xtol_abs (above) was reached."
#> 
#> $intersection
#> [1] 0.8597443
#> 
#> $results
#> exp.UI.Sp exp.UI.Se       mu0       sd0       mu1       sd1 
#> 0.5500000 0.5500000 0.3002297 0.7219207 1.3208021 0.8378606 
#> 
#> $solution
#>         L         U 
#> 0.6318927 1.0991342
abline(v=res1$solution, col= 'red')
````
![norm PSA](https://user-images.githubusercontent.com/37114265/79351052-7e2d1000-7f38-11ea-9298-3b2a97eb423f.jpeg)
It is easy to see that the outliers in the lower tail are problematic: low scores < -3 indicate both a patient and a non-patient. These extreme scores in the sample also influence the estimates of the bi-normal distributions somewhat. Leaving out these extreme values may improve the normalization and the estimates. This is not demonstrated here, but it is easy to apply such an improvement.

A relevant question is how these estimates using the bi-normal model compare to the estimates obtained with the `ui.nonpar` function. Converting the normalized to straight PSA values is not difficult:
````{r}
invBoxCox <- function(x, lambda)
  if (lambda == 0) exp(x) else (lambda*x + 1)^(1/lambda)
invBoxCox(c(res1$intersection, res1$solution), p1$roundlam)
#                 L        U 
# 2.544410 1.955678 3.402414
````
The intersection has been moved somewhat to the left and the uncertain interval is somewhat smaller. The difference between the `ui.nonpar` function and the `ui.binormal` function is that the first function searches for the best solution for the sample, while the second function offers a perfect solution for the estimated normal distributions.

Also, a relevant question is whether it would be better to use a somewhat larger uncertain interval, given the weaknesses of the test.

A more detailed analysis can be found in the "Vignette UncertainInterval" ([UI-vignette](https://cran.r-project.org/web/packages/UncertainInterval/vignettes/UI-vignette.html)).

# Other distributions than bi-normal
In the UncertainInterval package there is also a function that can be applied to estimate an uncertain interval for other distributions than bi-normal: `nlopt.ui.general`. This function can be used for the determination of the population thresholds of an uncertain interval for test scores with a known common continuous distribution. The use of this function is complicated and is not for the faint-hearted. The function may not always find a suitable solution. Also, it requires the knowledge how to estimate the parameters of the distributions. See the examples in the documentation of the function.