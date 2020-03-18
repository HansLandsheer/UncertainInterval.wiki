From 2016 onward I have worked on this project. In this time period some insights have changed, although the basic ideas have remained the same. On this page I explain the differences between the various methods.

# Usual procedures
Most medical tests or bio-markers are created and validated for distinguishing patients with a targeted disease or condition from patients who do not have that disease or condition.  

Commonly, two normative groups are used: a group of patients who have the disease and a group of patients who does not. The distinction between the two groups is made with a reference measurement, often called the '[gold standard](https://en.wikipedia.org/wiki/Gold_standard_(test))'. For these two groups, a single cut-point is determined: when higher scores indicate the presence of the disease, patients with a higher score receive a positive classification (for the probable presence of the disease) and patients with a lower score receive a negative classification (for the probable absence of the disease). Of course, this is reversed when lower test results  indicate the presence of the disease.   
A frequently used criterion for the determination of the single cut-point is the point where the sum of classification errors are minimized or (equally) where the sum of [sensitivity and specificity](https://en.wikipedia.org/wiki/Sensitivity_and_specificity) of the test is maximized. This criterion is best known as minimization of the [Youden J Statistic](https://en.wikipedia.org/wiki/Youden%27s_J_statistic) (_J = Sensitivity + Specificity -1_) and the resulting cut-point is often called the optimal cut-point. This cut-point is also equal to the point of intersection, where the densities of the two distributions are equal (see Figure 1).

![Moca dens](https://user-images.githubusercontent.com/37114265/76855164-da751500-6850-11ea-83ba-29de58ef7d05.jpeg)    
**Figure 1: Mixed densities of patients with (1) and without (O) the target condition. The red line is the point of intersection or optimal threshold. In this example, the lower scores indicate the presence of the condition. **

# Basic ideas behind the Uncertain Interval methods
* Not all test scores offer equal validity for distinguishing the two groups of patients. In this example, the highest and lowest offer the best distinction, but scores somewhere in the middle offer hardly a distinction. This is true for almost every medical test.
* The test scores around the point of intersection offer the lowest distinction. The [probability or likelihood](http://www.statisticalengineering.com/Weibull/likelihood.html) that the patient belongs to the population of 
patients with the disease present is at this point equal to the probability that the patient belongs to the population without the disease. In that case we call the test score uncertain or inconclusive.
* An interval around the point of intersection offers too much uncertainty about the true condition of the patient.
* It is often better to NOT use these uncertain test scores as a basis for decisive medical action. In stead, a more cautious line of action can be followed, such as [active surveillance or watchful waiting](https://www.cancer.org/cancer/prostate-cancer/treating/watchful-waiting.html).

# Functions for the determination of an Uncertain Interval
The following three functions all define the uncertain interval as an interval of test scores with a given low value for the Sensitivity and Specificity. For the test scores within this interval, the point of intersection is used as a cut-point for the determination of Sensitivity and Specificity.
* **ui.nonpar**: for the non-parametric determination of an uncertain interval around the point of intersection that can be applied to continuous test scores with unspecified distributions. This function searches iteratively for an interval of test scores around the point of intersection where the test scores within this interval have a low value for both Sensitivity and Specificity (the default value is .55). Simulation results and an application to a clinical example are published in Landsheer (2016). The clinical example concerns the prediction of the severity of prostate cancer and is applied to data published by Hosmer and Lemeshow (2000). 
* **ui.binormal**. This function is used for the determination of an uncertain interval when the two distributions of test scores are assumed to follow a bi-normal distribution. The function uses an optimization algorithm. In Landsheer (2018) simulation results are published. The capabilities of the trichotomization method are demonstrated on an empirical data set of 75 female Duchenne muscular dystrophy (DMD) carriers and 134 female DMD non-carriers using the serum creatine kinase (CK) marker for the determination of DMD carriers. 
* **nl.opt.general**. This function is used for the determination of an uncertain interval when the two distributions of test scores are assumed to follow a known distribution. A wide variety of different distributions are covered.
For comparison, the TG-ROC method of Greiner (1995; 1996) and the Grey-zone method of
Coste et al. (2006; 2003) have been used in the two publications (Landsheer 2016, 2018). 

* **ui.ordinal**. As tests can have a limited number discrete scores of interval level, while the available normative groups are small, a function has been added for the exploration of possible uncertain intervals of such ordinal test results (ui.ordinal). This function can be applied to small samples of tests with a limited number of ordinal outcomes but as such it is **intended for exploration**. Preferably, the determination of cutoff scores intended for general
use should be based on large samples. When the number of discrete scores is small, Se and Sp of a middle section can vary greatly and a specific value such as the default value of Se and Sp of .55 may be hard to obtain. The ui.ordinal function therefore allows for multiple criteria that can be used for the determination of an inconclusive middle section.


As
the software for these methods is not generally available, two functions (TG.ROC and greyzone)
have been added to the UncertainInterval package from version 0.5 onwards. These two methods
are also trichotomization methods but differ from the UncertainInterval methods. Both
methods are based on dichotomous operation characteristics for all possible cutoff-scores of
the test. The resulting middle section of the trichotomization (called intermediate or greyzone)
often overlaps the interval of uncertain test scores but is not necessarily related to the
optimal dichotomous cutoff score or to equality of densities and can have different properties.
These differences are discussed in Landsheer (2018).
