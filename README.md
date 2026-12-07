# Big-Data-Hypothesis

# Hypothesis 1:
# Comparing Average Bicycle Rental Durations in Spring and Autumn 2014
In this hypothesis, my focus lies on the theory stating that bicyclists tend to ride longer 
in the Autumn than in the Spring. To analyze this claim, I utilized a dataset 
encompassing bike rental data, such as each ride's beginning and ending times. The main goal 
was to identify whether there is a notable disparity in average ride durations between the Spring 
(March, April, May) and Autumn (September, October, November) of the year 2014.

# Hypothesis 2:
# MORE PEOPLE DIED FROM ASTHMA IN AUTUMN THAN IN SPRING IN 2014
This hypothesis presents an analysis of asthma deaths in England and Wales from 2001 to 2014. The 
dataset used for this analysis was obtained from the Office of National Statistics (ONS). 
This analysis aims to explore the trends and patterns in asthma deaths over the specified 
time period.

## Corrections (December 2026)

* **Spring is March, April and May.** The original notebooks filtered spring as months 3 to 6, which also included June.
  * **Asthma (Hypothesis 2):** with the correct months, spring 2014 had **273** asthma deaths and autumn **271** (the earlier version reported 338 for spring). The two seasons were almost equal, so the hypothesis is still not supported. The spring and autumn chart was also fixed: it previously plotted the number of table rows instead of the number of deaths.
  * **Bike rides (Hypothesis 1):** re-run on Google Colab with the corrected filter, the average ride was **25.3 minutes** in spring (March to May) against **22.5 minutes** in autumn, so the hypothesis is still not supported. (The earlier version reported 25.5 minutes for March to June.)
* **Runs on current Colab.** The Spark setup now installs PySpark with pip, because Colab's current Python 3.12 no longer supports the standalone Spark 3.3.2 download.
