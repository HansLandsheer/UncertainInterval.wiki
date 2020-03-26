On this page, several visualization methods from the UncertainInterval package are demonstrated. 

First, we start with the visualization of Montreal Cognitive Assessment (MoCA) data. The MoCA is one of the best instruments to assess the possible presence of cognitive impairment (CI). The UncertainInterval package offers a synthetic dataset that is based on real data and that offers similar statistical outcomes as the real dataset.  
> If you want to study the real data, you can submit a new request for the original data to the National Alzheimer’s Coordinating Center (NACC). The user of the data may either get a new file or request a file using the specifications of the original data file (https://www.alz.washington.edu/). Results of the real data are presented in Landsheer (https://doi.org/10.1097/WAD.0000000000000365).

## Visualize ordinal data
For any dataset, it is a good idea to study the data visually. The UncertainInterval package offers several possibilities for visualizing of the data of the two groups, patients with and without the impairment. The MoCA test offers 31 different test scores (from 0 to 30) with lower scores indicating stronger impairment.  
> To keep it simple, we use in the examples list wise deletion of missing values. In many cases [multiple imputation] (https://uvastatlab.github.io/2019/05/01/getting-started-with-multiple-imputation-in-r/) is often a better, but more complex way to deal with missing values.

First, we show the ordinal densities of the two distributions with the function `barplotMD`.

```{r}
library(UncertainInterval)
data(synthdata_NACC)
# names(synthdata_NACC)
df = na.omit(data.frame(ref.1=synthdata_NACC$ref.1, MOCATOTS.1=synthdata_NACC$MOCATOTS.1))
x = barplotMD(df$ref.1, df$MOCATOTS.1, plot='densities')
```
![Moca dens](https://user-images.githubusercontent.com/37114265/76855164-da751500-6850-11ea-83ba-29de58ef7d05.jpeg)   

This plot shows the estimated relative probabilities that a (patient with a) test score is drawn from the two populations. All test scores are shown individually.  
> Note: Regretfully there is a bug in the `barplotMD` function of version 0.5.2 and earlier: the legend is coded reversely. This will be repaired in the next version. The figure above has the correct coding.   

To draw the red line for the dichotomous optimal cut-point in the plot, we collect the positions of each test score for both distributions in variable x. This is necessary, because `barplot` does not use a one-on-one value on the x-axis for each test score.
```{r}
x = barplotMD(df$ref.1, df$MOCATOTS.1, plot='densities')
(is = get.intersection(df$ref.1, df$MOCATOTS.1, model = 'ordinal'))
x2 = floor(is)
segments(x0=(x[2,x2+1]+x[1,x2+1])/2, y0=0, y1=.12, col='red')
```


The optimal cut-point or point where the Youden index is maximized can be obtained in several ways. Maximizing the Youden index is the same as minimizing the sum of False Positives and False Negatives. This is the same point as where the densities of the two distributions are equal, that is, the point of intersection. The 'get.intersection' function to estimate the point of intersection uses the kernel densities of the two distributions. The obtained value is 23.3, which means that with this single cut-point the test scores of 23 and lower are used for a positive classification (cognitive impairment is present) and test scores of 24 and higher for a negative classification (cognitive impairment is absent).   
> Theoretically the point of intersection is equal to the point where the Youden Index is maximized. The two different ways to estimate this point may sometimes result in slight differences.

Although this single cut-point minimizes the sum of false classifications, it is easy to see that most false classifications are made close to the point of intersection. Due to the unreliability of the test, it is common that a patient scores a little lower or higher on a second measurement.

To show the point of intersection we draw a vertical line between test score 23 and 24. The x-values of the bar of the second distribution (black line) of test score 23 is found in `x[2,23+1]` and the x-values of the bar of the first distribution (white line) of test score 24 is found in `x[1,24+1]`. We have an offset of 1, because the test scores start at 0. The read line of the intersection is drawn in-between.

One of the methods to obtain the uncertain interval is the `RPV` function. This function needs the reliability of the test. Based on another study, we estimate the test-retest reliability as .83. We will discuss the functions to determine the uncertain interval on another page in more detail.

```{r}
x = barplotMD(df$ref.1, df$MOCATOTS.1, plot='densities')
(is = get.intersection(df$ref.1, df$MOCATOTS.1))
x2 = floor(is)
segments(x0=(x[2,x2+1]+x[1,x2+1])/2, y0=0, y1=.12, col='red')
ui = RPV(df$ref.1, df$MOCATOTS.1, reliability = .83, roll.length=5)$result["scores", "Uncertain"]
ui.n = as.numeric(strsplit(ui, split = "-")[[1]])
segments(x0=(x[2,ui.n[1]]+x[1,ui.n[1]+1])/2, y0=0, y1=.12, col='blue')
segments(x0=(x[2,ui.n[2]+1]+x[1,ui.n[2]+2])/2, y0=0, y1=.12, col='blue')
```
![Moca2](https://user-images.githubusercontent.com/37114265/77646248-71825100-6f64-11ea-8b43-c0b47c7b6edf.jpeg)  

The interval of uncertain test scores is 22-25. We show this with two blue lines. The lower limit is therefore drawn between test scores 21 and 22 and the upper limit is drawn between test scores 25 and 26. Scores lower than 22 are used for a positive classification and test scores higher than 25 are used for a negative classification, while test scores from 22 to 25 are considered to be too uncertain to warrant a classification.

Another way to visualize the data is to make a frequency plot. This shows the exact frequencies of the two samples for each test score.
```{r}
barplotMD(df$ref.1, df$MOCATOTS.1, plot='frequencies')
```
![Moca3](https://user-images.githubusercontent.com/37114265/77646707-5b28c500-6f65-11ea-99be-e258ccc788b0.jpeg)  

The `plotMD` function offers the possibility to plot ordinal data as well. This plot also shows the kernel densities of the two distributions and their point of intersection and the point of intersection. It is easy to add lines with the standard function 'abline' as in this plot the x-axis conforms to the scale of the MoCA scores.
```{r}
plotMD(df$ref.1, df$MOCATOTS.1, model="ordinal")
abline(v=ui.n, col='blue')
```
![Moca4](https://user-images.githubusercontent.com/37114265/77646838-9c20d980-6f65-11ea-9ba5-ef02c7dd56a0.jpeg)

Perhaps it is in this plot more easy to see the overlap between the two distributions. Please note that the uncertain interval includes the scores 22 and 25. The `plotMD` function is suited for continuous scores as well and can also draw binormal distributions.
