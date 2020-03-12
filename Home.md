# A basic decision problem and uncertainty

The basic medical decision problem is that given an outcome on a test or biomarker, does that outcome indicate the presence of the targeted illness or not.

Let us say we have a test for the presence of of metastatic disease to the liver. The test has 4 different values (1 to 4), and the outcome of the test for a patient is 3.

Does the test outcome of 3 indicate the possible presence of metastatic disease to the liver or not? 

Let us simplify the problem:
Let's have two urns, one with 3 yellow balls, 2 red balls and 2 green balls, and a second urn with 2 red balls, 2 green balls and 1 blue ball. There is a total of 12 balls. In a table:

|        | Y  | R  | G  | B  | Total |
| ------ | -- | -- | -- | -- | ----- |
| Urn 1  | 3  | 2  | 2  | 0  | 7     |
| Urn 2  | 0  | 2  | 2  | 1  | 5     |

There is one ball presented to you and you have to decide from which urn this ball originates. You have not seen from which urn the ball is drawn and do not know the exact content of each urn, but you know from a previous study of a much larger sample the distributions of the balls found in these urns:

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

Please note that the choice to define uncertainty in this way is arbitrary (but not unreasonable). These odds for uncertainty indicate that for each of the uncertain outcomes we find at best two out of three patients with the disease (odds = 2) or one of three patients without the disease (odds = .5).

## Predictive values and standardized predictive values

Commonly, predictive values are defined for the positive and negative classification:  
Positive Predictive Value: PPV = (true positives) / (true positives + false positives)  
Negative Predictive Value: NPV = (true negatives) / (true negatives + false negatives)  

but it is easy to calculate predictive values for each outcome of the test:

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

It is easy to see that if calculate a predictive value for the same color value, the predictive value when urn 1 is true is 1 - the predictive value when urn 2 is true: PV_{Yellow|Urn1} = 1 - PV_{Yellow|Urn2}. This is also true for the common positive and negative predictive values, when they would be calculated for the same classification. 

However, there is a well known problem with predictive values calculated in this way. They are dependent on the number of observations (balls) in each sample (urn). This is called the **prevalence** problem.

It is better to consider the two urns as independent samples and to use the relative frequencies of each urn. These predictive values are known as **standardized predictive values**:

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

Clearly, these standardized predictive values deviate from the common predictive values and more so when the samples (urns) deviate more in size from each other. The standardized predictive values are equal to the common predictive values when each urn contains the same amount of balls (that is, when prevalence  is .5).

The standardized predictive values are closely related to the odds. The standardized predictive values are considered as uncertain when they are between .333 and .667. Predictive values lower than .333 "indicate the other urn". In this case, the decision outcomes are the same as when using the common predictive values, but this is not alway the case.