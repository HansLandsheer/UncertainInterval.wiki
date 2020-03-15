# A basic decision problem and uncertainty

The basic medical decision question is: Given an outcome on a test or biomarker, does that outcome indicate the presence of the targeted illness or not?

For example: we have a test for the presence of of metastatic disease to the liver. The test has 4 different values (1 to 4), and the outcome of the test for a patient is 3. Does the test outcome of 3 indicate the possible presence of metastatic disease to the liver or not? See for a comparable medical dataset tostbegg2 in the UncertainInterval package: Hepatic metastasis ultrasound study - Tosteston & Begg (96 patients).

Let us simplify the problem:
Let's have two urns. There is one ball presented to you and you have to decide from which urn this ball originates. You have not seen from which urn the ball is drawn and do not know the exact content of each urn. (The drawn ball is the test outcome, urn 1 is the population of healthy patients and urn 2 is the population of patients with the disease. The decision question is: Do we have a patient form the healthy population (urn 1) or from the population of patients with the disease (urn 2)).

But luckily you know from a previous norm study of a large sample the distributions of the balls commonly found in these urns:

|        | Y  | R  | G  | B  | Total |
| ------ | -- | -- | -- | -- | ----- |
| Urn 1  | 250  | 170  | 185  | 5  | 610 |
| Urn 2  | 10  | 150  | 190 | 80  | 430  |

Or as a proportional table:
|        | Y  | R  | G  | B  | Total |
| ------ | -- | -- | -- | -- | ----- |
| Urn 1  | 0.410 | 0.279 | 0.303 | 0.008  | 1    |
| Urn 2  | 0.023 | 0.349 | 0.442 | 0.186| 1    |
  
We use these data to decide whether the presented ball comes from urn 1 or urn 2. We calculate the odds for each color:

Yellow ball: p(Y) = 0.410/0.023 = 25.000  
Red ball:    p(R) = 0.279/0.349 = 1.1333  
Green ball:  p(G) = 0.303/0.442 = 0.9737  
Blue ball:   p(B) = 0.008/0.186 = 0.0625

When these odds are between .5 and 2 we call these odds uncertain, and odds > 2 or odds < .5 more certain.

When a Yellow ball is presented, we conclude that the ball most probably originates from urn 1.
When a Red ball or a Green ball is presented, we conclude that it is too uncertain to decide whether the ball originates from urn 1 or urn 2.
When a Blue ball is presented, we conclude that the ball most probably originates from urn 2.

```R
# R code to create barplot
t1 = read.table(text="	Y	R	G	B
Urn1	0.410	0.279	0.303	0.008
Urn2	0.023	0.349	0.442	0.186")
t2 = as.matrix(t1)

barplot(t2,beside=T,ylim=c(0,.5),xlab="Ball Color",ylab="Frequency",
        col=c('white', 'black'),axis.lty="solid")
legend('top', legend=c('Urn 1', 'Urn 2'), fill = c("white", "black"))
```
![Two Urns](https://user-images.githubusercontent.com/37114265/76705586-80a20d00-66e1-11ea-9a53-1cddc56d217e.jpeg)

It is easy to see that the probability that the ball is drawn from Urn 1 is largest when it is a Yellow ball and that the probability that the ball is drawn from Urn 2 is largest it is a Blue ball. It is also easy to see that the probabilities for a Red or a Green ball do not differ much for the two Urns. In other words: the validity of a decision for or against Urn 1 or Urn 2 is low. Please note that small differences may be statistically significant in large samples, but here we consider the correctness or validity of the decision, not statistical significance.

Please note that the choice to define uncertainty in this way is arbitrary (but not unreasonable). These odds for uncertainty indicate that for each of the uncertain outcomes we find at best two out of three patients with the disease (odds = 2) or one of three patients without the disease (odds = .5). In other words, finding at best two True Positives against one False Positive, or two True Negatives against one False Negative is considered as insufficient for decisive medical action.  However, this quantification of uncertainty is not cast in concrete: when costs of effective treatment are low and have no serious side effects, we would mind less for False Positives. Similarly, if we have no effective treatment available and there are little consequences for the patient to be diagnosed falsely with the disease, a False Negative would be less important. In all other cases: ignoring the possibility of uncertain test outcomes most often leads to over treatment.

## Predictive values and standardized predictive values

Commonly, predictive values are defined for the positive and negative classification:  
Positive Predictive Value: PPV = (true positives) / (true positives + false positives)  
Negative Predictive Value: NPV = (true negatives) / (true negatives + false negatives)  

but it is also easy to calculate predictive values for each outcome:

If we consider Urn 1 as the urn containing all "true positive outcomes":  
PV<sub>Yellow|Urn1</sub> = 250 / (250 + 10) = 0.9615     
PV<sub>Red|Urn1</sub> = 170 / (170 + 150) = 0.5312  
PV<sub>Green|Urn1</sub> = 185 / (185 + 190) = 0.4933  
PV<sub>Blue|Urn1</sub> = 5 / (5 + 80) = 0.0588  

If we consider Urn 2 as the urn containing all "true negative outcomes":  
PV<sub>Yellow|Urn2</sub> = 10 / (250 + 10) = 0.0385   
PV<sub>Red|Urn2</sub> = 150 / (170 + 150) = 0.4688  
PV<sub>Green|Urn2</sub> = 190 / (185 + 190) = 0.5067  
PV<sub>Blue|Urn1</sub> = 80 / (5 + 80) = 0.9412  

It is easy to see that if calculate a predictive value for the same color value, the predictive value when urn 1 is true is 1 - the predictive value when urn 2 is true: PV<sub>Yellow|Urn1</sub> = 1 - PV<sub>Yellow|Urn2</sub>. This is also true for the common positive and negative predictive values, when they would be calculated for the same classification. 

However, there is a well known problem with predictive values calculated in this way: They are dependent on the number of observations (balls) in each sample (urn). 

It is better to consider the two urns as **independent samples** and to use the relative frequencies of each urn. These predictive values are known as **standardized predictive values**:

If we consider Urn 1 as the urn containing all "true positive outcomes":  
SPV<sub>Yellow|Urn1</sub> = 0.410 / (0.410 + 0.023) =  0.9463      
SPV<sub>Red|Urn1</sub> = 0.279 / (0.279 + 0.349) = 0.4441    
SPV<sub>Green|Urn1</sub> = 0.303 / (0.303 + 0.442) = 0.4070   
SPV<sub>Blue|Urn1</sub> = 0.008 / (0.008 + 0.186) = 0.0422    

If we consider Urn 2 as the urn containing all "true negative outcomes":  
SPV<sub>Yellow|Urn2</sub> = 0.023 / (0.410 + 0.023) =  0.0537    
SPV<sub>Red|Urn2</sub> = 0.349 / (0.279 + 0.349) = 0.5559     
SPV<sub>Green|Urn2</sub> = 0.442 / (0.303 + 0.442) = 0.5930     
SPV<sub>Blue|Urn2</sub> = 0.186 / (0.008 + 0.186) = 0.9578   

These Standardized Predictive Values too add up to 1: SPV<sub>Yellow|Urn1</sub> = 1 - SPV<sub>Yellow|Urn2</sub>  

Please note:
* We do not know from which urn the ball is drawn and we assume a random draw and therefore that each urn has a 50% chance to be chosen.
* I reality we often have good reasons to suspect that the patient does have the disease, but to stay at the safe side we choose a 50% chance. It is often difficult to find a good quantification of "good reasons".
* Please note that the "50% to be chosen" is not based on the number of balls commonly found in each urn (that is: it is independent of population prevalence).
* Bayesian calculations provide the same outcomes for the posttest probabilities as for the standardized predictive values, provided that the pretest probability is set to .5.
* The diagnostic decision problem differs from the epidemiological question: When given the test score of the patient, what is the probability that a randomly selected individual from a single large population is a true patient? In that case prevalence is relevant (see [the Bayesian example to find a true drug user](https://en.wikipedia.org/wiki/Bayes%27_theorem).)

The standardized predictive values deviate from the common predictive values and more so when the samples (urns) deviate more in size from each other. The standardized predictive values are equal to the common predictive values when each urn contains the same amount of balls (that is, when prevalence  is .5).

* The standardized predictive values are equal to the common predictive values and to the Bayesian posttest probabilities when the pretest probability is set to the ratio of the number of balls found in each urn, that is, the prevalence (in this example 430/610). 

The standardized predictive values are closely related to the odds. The standardized predictive values are considered as uncertain when they are between .333 and .667. Predictive values lower than .333 "indicate the other urn". In this case, the decision outcomes are the same as when using the common predictive values, but this is not always the case.

These basic ideas are implemented in the RPV function of the UncertainInterval package.