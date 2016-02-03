The content of our Boot Camp in *Wildlife* Study Design and Data Analysis differs from most standard biostatistics courses, because:

- Our research results have implications for wildlife management. So we need to provide information which is useful for decision making. Bayesian results can be directly used for formal decision making methods, while hypothesis testing is much less useful and can often be misleading.

- We can't do experiments, with units randomly allocated to treatment and control groups. We are dealing with real, complex ecosystems with many factors affecting outcomes, and need to build models to understand the processes at work. Building and selecting good models is more appropriate than looking for significant effects.

- Most of the data we collect are either binary data (detected/not detected, alive/dead, etc) or count data. Such data don't fit the normal distribution which underpins standard statistical analysis. We need to use the binomial and Poisson distributions.

- We rarely detect everything when we collect data. Assuming that we do can lead to biased estimates and wrong conclusions. We need to use survey designs and analysis methods that allow us to estimate and correct for detection probabilities less than 1. Standard statistical software packages such as SPSS do not allow for this.

The Boot Camp content has evolved over the years, bringing it more into line with these principles. Originally we began with experiments and hypothesis testing, but dropped those in 2013, when we also replaced the PRESENCE and MARK software programs with R statistical software and the `wiqid` package. In 2015 we moved to a "Bayes first" schedule, with frequentist methods introduced on Day 4. We have also dropped biodiversity measures (and EstimateS) and distance sampling (and DISTANCE), while bringing in SECR and expanding the time spent on study design.

# Sequence of concepts

**Prior information:** *Before* every activity or analysis, we gather data from the web about the parameter of interest. There is always some information out there! This is later used to develop prior distributions, but also emphasises the value of a proper literature review at the beginning of a study. Most participants don't read!

## Day 1

**Introduction to binary and count data.** After searching for prior information, we generate simulated data for (1) probability of detecting frog calls and (2) counts of orangutan. We calculate 'intuitive' estimates of probability of detection (*p = x/n*) and orangutan density (*lambda = x/area*); these are the maximum likelihood estimators, but we do not introduce that terminology yet!

The participants come up with a range of estimates, so we cover the basic ideas of random variables and sampling error. We introduce the binomial and Poisson distributions. Samples sizes of 10 are very small for binary data, and small too for count data, so many estimates are far from the true value. Pooling all the data for the group (so n = 200 or more) gives good estimates.

We also talk more generally about the value of simulations, where we know the true value, and the mechanical interpretation of probability. Is the die with the red spots fair? Nature is never fair!

**Introduction to R**

## Day 2

**Bayes Rule.** We work up from basic ideas to a "comb" analysis of the orangutan counts with following activities:

1. Clouds and Rain: The idea that Pr(clouds | rain) is not the same as Pr(rain | clouds). In this case it's clear, but we need to drum this in, so that we can use the phrase "cloud rain, rain clouds" when the difference is not so clear.

2. Interpreting screening tests (Hep S activity): What's the (POSTERIOR) probability of having the disease given that you test positive? Pr(disease | +ve) not the same as Pr(+ve | disease)! Calculation involves PRIOR (disease prevalence in the population) and LIKELIHOOD (sensitivity and specificity of the test). We do the calcuation by considering a large number of people from the population and the expected numbers with the disease and positive results, rather than abstract probabilities.

3. Quality control (balloons activity): What's the probability of having 0, 1, 2, 3,...6 defectives in a packet of 6 balloons? Here the observation is the result of testing 1 balloon drawn randomly from the packet. This is more complicated than the Hep S test as there are more than 2 possibilities, and we use a Bayes Table (in a spreadsheet) with columns for PRIOR probabilities based on previous experience with packets of balloons and LIKELIHOOD based on the mechanics of the test. Thomas Bayes appears to explain his Rule: Posterior proportional to prior times likelihood. So calculate PRIOR x LIKELIHOOD and then scale so it adds up to 1, as the POSTERIOR must.

4. Bayesian analysis of the simulated orangutan data: The "comb method" in a spreadsheet is an extension of the Bayes Table used for the balloons analysis, but now we have some 600 possible values, not just seven. Now we have to use our prior information to develop a PRIOR probability distribution: we want a hump with a given centre and spread, and a normal distribution will give us that. (Actually a gamma distribution would be better, but we can't just specify centre and spread in spreadsheet software.) Use the Poisson distribution for the LIKELIHOOD. Go through the Bayes Rule steps to get the POSTERIOR distribution. We can plot the prior, (scaled) likelihood, and the posterior, and also find the posterior mode and mean. With the cumulative posterior distribution, we can find a (symmetrical) 95% Credible Interval. We do the same thing in R, and use `wiqid::plotComb` to get a nice plot with a 95% HDI.

**Continuous variables.** 

1. Ages: How to summarise the ages of the people in the room with just 1 or 2 numbers? We have everyone in the room line up from youngest to oldest. 'Everyone' is important, so we are dealing with a population, not a sample. Look at the median (the middle person in the line), and the mode (the biggest group) - the mode doesn't always work as we get a multi-modal distribution. For the mean, we put the ages into a spreadsheet and use the AVERAGE function (or better, use SUM then divide by the number of people). Use the idea of Bill Gates in a coffee shop to talk about the relative advantages of mean and median as summaries. Introduce deviation, and show that the median is the value which minimizes the total absolute deviation; we can use median absolute deviation (MAD) to indicate the spread around the median. Show that the mean is the value which minimises the total squared deviation; this is important, as a lot of estimation in statistics uses the idea of "least squares". We can use the mean squared deviation (called the "variance") to summarise spread, but the units are in square years! Better to take the square root, the standard deviation (SD), which is in years. Note that we are dealing with a population; it's a bit different for a sample. Also stress that we can calculate median, mean, MAD, and SD for any series of numbers; we don't need to make any assumptions about the distribution. Show the streadsheet functions MEDIAN, VARP, and STDEVP.

2. Squirrel weights and sampling: What can we deduce about the weights of the squirrels in a forest based on a sample? Search for prior information about the weights of giant squirrels. Then everyone draws a sample of 10 "squirrels" and calculates the sample mean; summarise the values, which are not too far from the true values - 10 is a reasonable sample for continuous data - and cluster around the true value. The sample mean is a good estimator of the population mean. Try the root mean square deviation (or use STDEVP) and compare with the true value: it's biased low, because you are comparing each value to the sample mean, which is calculated from the same 10 numbers, so is inevitably in the middle of the sample. We get a better estimate of the population variance by dividing the sum of squares by n - 1 instead of n, ie, by the degrees of freedom.

## Day 3

(More to come... )
