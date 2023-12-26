# Overview
We make many iterations of random walk on 1D lattice with a fixed number of steps `N`. Then we leave only that iterations that finished at some specific point from the start and analyze their trajectories. More specifically, we look the distribution of particle's position after 10%, 20%, ... of `N`. According to Lagrangian mechanics, the most probable trajectory must be uniform motion, i.e. after 10% of steps we have 10% of displacement, after 70% of steps -- 70% of displacement.

# Purpose
Check that that the most probable trajectory is indeed a uniform motion and determine how many iterations are needed to prove that (to estimate resources better for the further experiments).

# Tasks
[] Generate such many iterations, so that the most probably trajectory exctly corresponds to the theoretical prediction.
[] Find the most probable trajectories with different number of iterations (by sampling the iteration set) and find threshold, when the number of iterations is enough
[] Look how this threshold depends on the number of steps
[] Find the variation and other statistic values of the most probable positions depending on time
[] Check different definitions of "the most probable trajectory" (see in *Rationale* section below) and determine when we can aggregate over the whole ensemble and when we must first calculate statistics by individual trajectories and only then aggregate
[] Determine the law that can be used to calculate the required number of steps


# Rationale
Intuitively this should be true, because displacement of the particle after `N/10` approximates with normal distribution. Log probability of normal distribution is a squere function -- just like a Lagrangian of a free particle. When we speak about trajectory, we consider combined events (at time `t_1` particle is here and at `t_2` there), so log probabilities are sumed up. The most probable trajectory is the one with the minimal total (or "integral") log probability, which corresponds to action functional minimization in Lagrangian mechanics.

"The most probable" trajectory can be understood in two ways. First -- we check the most probable position at each time in set. Second -- for each iteration we form a tuple of positions for give set of times and find the most probable tuple. Obviously the second way requires more iterations to converge but is closer to the physical sense.

# Hypothesis
## Hypothesis 1: simple walk
### Overview
### Concrete Numbers
### Implementations
1-20
### Incorrect Implementations List

# Results