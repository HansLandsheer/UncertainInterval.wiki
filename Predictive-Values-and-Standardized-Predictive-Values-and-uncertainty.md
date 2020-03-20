Let us again visit the [simplified decision problem](https://github.com/HansLandsheer/UncertainInterval/wiki/A-simplified-decision-problem-and-uncertainty) with two urns:

We have a norm study with large samples of the distributions of the balls commonly found in these urns:

|        | Y  | R  | G  | B  | Total |
| ------ | -- | -- | -- | -- | ----- |
| Urn 1  | 250  | 170  | 185  | 5  | 610 |
| Urn 2  | 10  | 150  | 190 | 80  | 430  |

When a single ball is drawn (outcome of a test or biomarker) from one of the two urns (populations), we can use these norm data to decide whether the presented ball comes from urn 1 or urn 2. 

Please note that for this decision problem it is always assumed (whatever the decision model used) that the ball that is drawn (the outcome on a test or biomarker) comes from one of the two Urns (populations with and without the targeted disease) and that the norm sample that is used to calculate the necessary estimates is representative for these two urns (populations).

What are the predictive values?

Commonly, predictive values are defined for the positive and negative classification:  
Positive Predictive Value: PPV = (true positives) / (true positives + false positives)  
Negative Predictive Value: NPV = (true negatives) / (true negatives + false negatives) 
This requires a single cut-point for a positive or negative decision. We could Yellow and Red balls for a negative decision (for Urn 1) and and a draw of a Green or Blue ball for a positive decision (Urn 2). In that case:   
PPV = (190 + 80) / (185 + 5 + 190 + 80) = 0.59  
NPV = (250 + 170) / (250 + 170 + 10 + 150) = 0.72  
PPV is unsatisfactory low and NPV is barely sufficient.

It is also easy to calculate predictive values for other ranges of scores and even for a single discrete score:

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

Clearly, when we decide only to use a Yellow ball for a negative decision and a Blue ball for a positive decision, we have a high probability to be correct. In the case of a Red or Green ball we do not jump to a conclusion as we have a high probability to be incorrect. In stead we wait for more data, the result of a second test or we wait how the patients illness progresses (our Urn example fails us here).

It is easy to see that if calculate a predictive value for the same color value, the predictive value when urn 1 is true is 1 - the predictive value when urn 2 is true: PV<sub>Yellow|Urn1</sub> = 1 - PV<sub>Yellow|Urn2</sub>. This is also true for the common positive and negative predictive values, when they would be both calculated for the same range of scores. 

However, there is a well known problem with predictive values calculated in this way: They are dependent on the number of observations (balls) in each sample (urn). 

It is better to consider the two urns as **independent samples** and to use the relative frequencies of each urn. 

The table of relative frequencies:  

|        | Y  | R  | G  | B  | Total |
| ------ | -- | -- | -- | -- | ----- |
| Urn 1  | 0.410 | 0.279 | 0.303 | 0.008  | 1    |
| Urn 2  | 0.023 | 0.349 | 0.442 | 0.186| 1    |

These predictive values are known as **standardized predictive values**:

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
* In reality we often have good reasons to suspect that the patient does have the disease, but to stay at the safe side we choose a 50% chance. It is often difficult to find a good quantification for "good reasons".
* Please note that the "50% to be chosen for the two Urns" is not based on the number of balls commonly found in each urn (that is: it is independent of population prevalence).
* Bayesian calculations provide the same outcomes for the posttest probabilities as for the standardized predictive values, provided that the pretest probability is set to .5.
* The diagnostic decision problem differs from the epidemiological question: When given the test score of the patient, what is the probability that a randomly selected individual from a single large population is a true patient? In that case prevalence is relevant (see [the Bayesian example to find a true drug user](https://en.wikipedia.org/wiki/Bayes%27_theorem).)

The standardized predictive values deviate from the common predictive values and more so when the samples (urns) deviate more in size from each other. The standardized predictive values are equal to the common predictive values when each urn contains the same amount of balls (that is, when prevalence  is .5).

* The standardized predictive values are equal to the common predictive values and to the Bayesian posttest probabilities when the pretest probability is set to the ratio of the number of balls found in each urn, that is, the prevalence (in this two urns example 430/610 = 0.705). 

The standardized predictive values are closely related to the odds. The standardized predictive values are considered as uncertain when they are between .333 and .667. Predictive values lower than .333 "indicate the other urn". In this case, the decision outcomes are the same as when using the common predictive values, but this is not always the case.

These basic ideas are implemented in the RPV function of the UncertainInterval package.