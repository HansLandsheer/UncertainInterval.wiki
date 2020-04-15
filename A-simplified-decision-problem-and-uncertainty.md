The basic medical decision question is:  
Given an outcome on a test or biomarker, does that outcome indicate the presence of the targeted illness or not?

For example: we have a test for the presence of of metastatic disease to the liver. The test has 4 different values (1 to 4), and the outcome of the test for a patient is 3. Does the test outcome of 3 indicate the possible presence of metastatic disease to the liver or not? See for a comparable medical dataset tostbegg2 in the UncertainInterval package: Hepatic metastasis ultrasound study - Tosteston & Begg (96 patients).

Let us simplify the problem:
Let's have two urns. There is one ball presented to you and you have to decide from which urn this ball originates. You have not seen from which urn the ball is drawn and do not know the exact content of each urn. (The drawn ball is the test outcome, urn 1 is the population of healthy patients and urn 2 is the population of patients with the disease. The decision question is: Do we have a patient drawn from the healthy population (urn 1) or drawn from the population of patients with the disease (urn 2)).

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
  
We use these data to decide whether the presented ball comes from urn 1 or urn 2. We calculate the odds of Urn 1 for each color:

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

barplot(t2,beside=T,ylim=c(0,.5),xlab="Ball Color",ylab="Density",
        col=c('white', 'black'),axis.lty="solid")
legend('top', legend=c('Urn 1', 'Urn 2'), fill = c("white", "black"))
```
![Two Urns](https://user-images.githubusercontent.com/37114265/79370236-9a3dab00-7f52-11ea-8ff3-f20d1f6b5a5d.jpeg)

It is easy to see that the probability that the ball is drawn from Urn 1 is largest when it is a Yellow ball and that the probability that the ball is drawn from Urn 2 is largest if it is a Blue ball. It is also easy to see that the probabilities for a Red or a Green ball do not differ much for the two Urns. In other words: the validity of a decision for or against Urn 1 or Urn 2 is low when the decision is based on a draw of a Red or Green ball.  A decision based on a Red or Green ball is therefore called uncertain. 

Please note that small differences may be statistically significant in large samples, but here we consider the correctness or validity of the decision, not statistical significance.

Please note that the choice to define uncertainty in this way (odds > 2 or odds < .5) is arbitrary (but not unreasonable). These odds for uncertainty indicate that for each of the uncertain outcomes we find at best two out of three patients with the disease (odds = 2) or two of three patients without the disease (odds = .5). In other words, finding at best two True Positives against one False Positive, or two True Negatives against one False Negative is considered as insufficient for decisive medical action.   

However, this quantification of uncertainty is not cast in concrete: when costs of effective treatment are low and have no serious side effects, we would mind less for False Positives. Similarly, if we have no effective treatment available and there are little consequences for the patient to be diagnosed falsely with the disease, a False Negative would be less important. In all other cases: ignoring the possibility of uncertain test outcomes most often leads to over treatment.

These basic ideas are implemented in the RPV function of the UncertainInterval package.