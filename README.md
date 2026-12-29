# The Fourth Root of a Logarithm: Sharp Bandit Regret at Littlestone Dimension Two

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/bandit-regret-littlestone-dimension-two.html) | [DOI](https://doi.org/10.5281/zenodo.25760228)

What is the worst stochastic contextual bandit regret for a policy class of Littlestone dimension two?

With two actions and a pointwise optimal policy whose reward gap has a fixed lower bound strictly between zero and one half, minimax regret over T rounds is of order √T (log T)^(1/4). This lies between the square-root rate at dimension one and the larger logarithmic penalty possible at dimension three. At a gap threshold of one half the rate drops to √T, and above one half regret is at most logarithmic. Grouping contexts by policy disagreement removes any dependence on class size. The lower bound also gives a fixed dimension-two class with the same regret obstruction in agnostic apple tasting.

Keywords: contextual bandits, Littlestone dimension, stochastic regret, apple tasting, online learning
