I think it would be helpful to include "Knowledge" in the formula for Bayes Rule.

A couple of authors, including Sivia (1996) _Data analysis: a Bayesian tutorial_, write Bayes Rule like this:

   ` prob(X | Y, I) proportional to prob(Y | X, I) x prob(X | I)`

where "I" represents our prior Information. Sivia comments (p.3) that "there is no such thing as an absolute probability!" and notes the need to be clear about information and assumptions, even if you choose not to include "I" in your equations.

There was a bit of discussion on [Gelman's blog](http://andrewgelman.com/2016/04/23/what-is-the-true-prior-distribution-a-hard-nosed-answer/#comments) recently, where folks used `p(theta | K)` for the prior, with "K" representing prior Knowledge, which I think is nicer. Whether I or K, it makes clear that the prior is conditional on our Knowledge, as are the likelihood and the posterior.

A good _prior probability_ expresses the _prior knowledge_ we have in K reasonably well. Using `p(theta | K)` makes it clear that they aren't the same thing. To adapt George Box's aphorism, "All priors are wrong, some are useful."

I think we can introduce this with the clouds-rain stuff: `Pr(clouds | rain, K) = 1` and `Pr(rain | clouds, K) << 1`. Especially for the 2nd one, K is important - if it's January in Laos, my "K" tells me it won't rain; in Kuching at 3pm, it's about 50-50.

Then we continue to include K in the expressions for Hep S, balloons, etc. It potentially adds a bit of clutter, but I think it actually helps to make it clearer.

Let's see what it would look like with the "ball under the cloth" activity if the 2nd ball drawn (ie, the data) is GREEN. K = our Knowledge that there are 3 balls in the bag, 2 green and 1 yellow, otherwise identical. One ball is drawn and hidden under the cloth, then a second ball is drawn and this one is displayed.

|   | ball under cloth is yellow | ball under cloth is green |  |
|---|---|---|---|
| Prior | Pr(yellow \| K) = 1/3 | Pr(green \| K) = 2/3 | |
| Likelihood | Pr(GREEN \| yellow, K) = 1  |  Pr(GREEN \| green, K) = 1/2 | |
| Prior x Likelihood | 1/3 x 1 = 1/3 | 2/3 x 1/2 = 1/3 |  Sum = 2/3 |
| Posterior | Pr(yellow \| GREEN, K) = 1/3 x 3/2 = 1/2 | Pr(green \| GREEN, K) =1/3 x 3/2 = 1/2 | |


