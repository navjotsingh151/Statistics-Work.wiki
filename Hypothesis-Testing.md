## Hypothesis Testing:

### Hypothesis Testing

**Hypothesis testing** was introduced by Ronald Fisher, Jerzy Neyman, Karl Pearson and Pearson’s son, Egon Pearson.   Hypothesis testing is a statistical method that is used in making statistical decisions using experimental data.  Hypothesis Testing is basically an assumption that we make about the population parameter.

### Key terms and concepts:

* **Null hypothesis**: Null hypothesis is a statistical hypothesis that assumes that the observation is due to a chance factor.  Null hypothesis is denoted by; H0: μ1 = μ2, which shows that there is no difference between the two population means.
* **Alternative hypothesis**: Contrary to the null hypothesis, the alternative hypothesis shows that observations are the result of a real effect.
* **Level of significance**: Refers to the degree of significance in which we accept or reject the null-hypothesis.  100% accuracy is not possible for accepting or rejecting a hypothesis, so we therefore select a level of significance that is usually 5%.
* **Type I error**: When we reject the null hypothesis, although that hypothesis was true.  Type I error is denoted by alpha.  In hypothesis testing, the normal curve that shows the critical region is called the alpha region.
* **Type II errors**: When we accept the null hypothesis but it is false.  Type II errors are denoted by beta.  In Hypothesis testing, the normal curve that shows the acceptance region is called the beta region.
* **Power**: Usually known as the probability of correctly accepting the null hypothesis.  1-beta is called power of the analysis.
* **One-tailed test**: When the given statistical hypothesis is one value like H0: μ1 = μ2, it is called the one-tailed test.
* **Two-tailed test**: When the given statistics hypothesis assumes a less than or greater than value, it is called the two-tailed test.

### Statistical decision for hypothesis testing:

In statistical analysis, we have to make decisions about the hypothesis.  These decisions include deciding if we should accept the null hypothesis or if we should reject the null hypothesis.  Every test in hypothesis testing produces the significance value for that particular test.  In Hypothesis testing, if the significance value of the test is greater than the predetermined significance level, then we accept the null hypothesis.  If the significance value is less than the predetermined value, then we should reject the null hypothesis.  For example, if we want to see the degree of relationship between two stock prices and the significance value of the correlation coefficient is greater than the predetermined significance level, then we can accept the null hypothesis and conclude that there was no relationship between the two stock prices.  However, due to the chance factor, it shows a relationship between the variables.

### How to choose a Null and Alternate Hypothesis:

In science proofs, you can never prove anything, you can only demonstrate that your model describes the data better than another model. You want your alternate hypothesis to come from the new model under test, and the null hypothesis to be from a different model.

The null hypothesis should come from a model which others would choose to use when challenging your scientific claims! The most common pattern for a scientific claim is "I think that X is a factor in process Y. If everyone already believes X is a factor in the process, then there is nothing to prove, and everyone can just go out and talk about it over drinks. Scientific arguments with null hypothesis are interesting because, if someone takes the opposing view, "X is not a factor in process Y, then there is a disagreement. This is where science does its thing.

If you believe "X is a factor in process Y" enough to run an experiment, you should generally know what you're looking to see in the results. So now your phrase becomes "X is a factor in process Y, producing visible outcome Z."

This is where you pick your null hypothesis. If someone believes X is not a factor, and your experiment does indeed show Z, then they need an explanation for Z. With your choice of null hypothesis, you are effectively challenging their explanation. The dead simplest explanation is always "Z was caused by random chance because science is based on statistics." Accordingly, most null hypothesis are in the form of "The outcome should be predicted using the previously accepted model plus some random chance to account for statistics.

Here are a few examples to help you understand how these are properly chosen.

1. Suppose I am an epidemiologist in public health, and I'm investigating whether the incidence of smoking among a certain ethnic group is greater than the population as a whole, and therefore there is a need to target anti-smoking campaigns for this sub-population through greater community outreach and education. From previous studies that have been published in the literature, I find that the incidence among the general population is p0. I can then go about collecting sample data (that's actually the hard part!) to test

                                   ```H0:p=p0 vs. Ha:p>p0```

This is a one-sided binomial proportion test. Ha is the statement that, if it were true, would need to be strongly supported by the data we collected. It is the statement that carries the burden of proof. This is because any conclusion we draw from the test is conditional upon assuming that the null is true: either Ha is accepted, or the test is inconclusive and there is insufficient evidence from the data to suggest Ha is true. The choice of H0 reflects the underlying assumption that there is no difference in the smoking rates of the sub-population compared to the whole.

2. Now suppose I am a researcher investigating a new drug that I believe to be equally effective to an existing standard of treatment, but with fewer side effects and therefore a more desirable safety profile. I would like to demonstrate the equal efficacy by conducting a bioequivalence test. If μ0 is the mean existing standard treatment effect, then my hypothesis might look like this:

                                    ```H0:|μ−μ0|≥Δ vs. Ha:|μ−μ0|<Δ```

for some choice of margin Δ that I consider to be clinically significant. For example, a clinician might say that two treatments are sufficiently bioequivalent if there is less than a Δ=10% difference in treatment effect. Note again that Ha is the statement that carries the burden of proof: the data we collect must strongly support it, in order for us to accept it; otherwise, it could still be true but we don't have the evidence to support the claim.

3. Now suppose I am doing an analysis for a small business owner who sells three products A, B, C. They suspect that there is a statistically significant preference for these three products. Then my hypothesis is

                                ```H0:μA=μB=μC vs. Ha:∃i≠j such that μi≠μj```

Really, all that Ha is saying is that there are two means that are not equal to each other, which would then suggest that some difference in preference exists.
