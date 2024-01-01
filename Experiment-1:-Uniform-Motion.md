# Overview
We make many iterations of random walk on 1D lattice with a fixed number of steps `N`. Then we leave only that iterations that finished at some specific point from the start and analyze their trajectories. More specifically, we look the distribution of particle's position after 10%, 20%, ... of `N`. According to Lagrangian mechanics, the most probable trajectory must be uniform motion, i.e. after 10% of steps we have 10% of displacement, after 70% of steps -- 70% of displacement.

# Purpose
Check that that the most probable trajectory is indeed a uniform motion and determine how many iterations are needed to prove that (to estimate resources better for the further experiments).

# Tasks
- Generate such many iterations, so that the most probably trajectory exctly corresponds to the theoretical prediction.
- Find the most probable trajectories with different number of iterations (by sampling the iteration set) and find threshold, when the number of iterations is enough
- Look how this threshold depends on the number of steps
- Find the variation and other statistic values of the most probable positions depending on time
- Check different definitions of "the most probable trajectory" (see in *Rationale* section below) and determine when we can aggregate over the whole ensemble and when we must first calculate statistics by individual trajectories and only then aggregate
- Determine the law that can be used to calculate the required number of steps

# Rationale
Intuitively this should be true, because displacement of the particle after `N/10` approximates with normal distribution. Log probability of normal distribution is a squere function -- just like a Lagrangian of a free particle. When we speak about trajectory, we consider combined events (at time `t_1` particle is here and at `t_2` there), so log probabilities are sumed up. The most probable trajectory is the one with the minimal total (or "integral") log probability, which corresponds to action functional minimization in Lagrangian mechanics.

"The most probable" trajectory can be understood in two ways. First -- we check the most probable position at each time in set. Second -- for each iteration we form a tuple of positions for give set of times and find the most probable tuple. Obviously the second way requires more iterations to converge but is closer to the physical sense.

# Hypothesis
## Hypothesis 1: Simple Walk
### Overview
We make a balanced random walk on unlimited 1D lattice with probability. At each point particle moves either left or right. After `N` steps we check the final position -- if it does't have target value, we drop this iteration. In practice, we have multiple target values to check how convergence depends on particle speed.

We divide each iteration into 6 equal parts and check particle position after `N/6`, `2N/6`, ..., `5N/6` steps. The choice of checkpoints gives us possibility to check if how convergency changes when we going from the beginning to the end of a trajectory.

After each checkpoint we add additional checkpoints `N+1`, `N+5`, `N+10`, `N+50`, `N+100` to check correlation self-correlation of the process after leaving only iterations that ended on the target position.

### Concrete Numbers
For start, take `N=6000`.

For target positions, take `{0, -6, 6, 12, 60, 120, 600}`. If convergece to 600 will be slow, we can stop experiment before we reach it.

### Column list
1. epoch (UInt64) -- ordinal number of a successful epoch (epoch is successful if it is finished on the target position)
2. target_position (LowCardinalyty(Int32)) -- what was the final position in epoch
3. checkpoint10_position (Int32) - position at time `N/6`
4. checkpoint11_position (Int32) - position at time `N/6+1`
4. checkpoint11_position (Int32) - position at time `N/6+5`
4. checkpoint11_position (Int32) - position at time `N/6+10`
4. checkpoint11_position (Int32) - position at time `N/6+50`
4. checkpoint11_position (Int32) - position at time `N/6+100`
3. checkpoint10_position (Int32) - position at time `2N/6`
4. checkpoint11_position (Int32) - position at time `2N/6+1`
4. checkpoint11_position (Int32) - position at time `2N/6+5`
4. checkpoint11_position (Int32) - position at time `2N/6+10`
4. checkpoint11_position (Int32) - position at time `2N/6+50`
4. checkpoint11_position (Int32) - position at time `2N/6+100`
3. checkpoint10_position (Int32) - position at time `3N/6`
4. checkpoint11_position (Int32) - position at time `3N/6+1`
4. checkpoint11_position (Int32) - position at time `3N/6+5`
4. checkpoint11_position (Int32) - position at time `3N/6+10`
4. checkpoint11_position (Int32) - position at time `3N/6+50`
4. checkpoint11_position (Int32) - position at time `3N/6+100`
3. checkpoint10_position (Int32) - position at time `4N/6`
4. checkpoint11_position (Int32) - position at time `4N/6+1`
4. checkpoint11_position (Int32) - position at time `4N/6+5`
4. checkpoint11_position (Int32) - position at time `4N/6+10`
4. checkpoint11_position (Int32) - position at time `4N/6+50`
4. checkpoint11_position (Int32) - position at time `4N/6+100`
3. checkpoint10_position (Int32) - position at time `5N/6`
4. checkpoint11_position (Int32) - position at time `5N/6+1`
4. checkpoint11_position (Int32) - position at time `5N/6+5`
4. checkpoint11_position (Int32) - position at time `5N/6+10`
4. checkpoint11_position (Int32) - position at time `5N/6+50`
4. checkpoint11_position (Int32) - position at time `5N/6+100`

### Implementations
1-20
### Incorrect Implementations List

# Results