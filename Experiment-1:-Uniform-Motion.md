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

For target positions, take `{0, 6, 12, 60, 120, 600}` both in positive and negative directions. If convergece to 600 will be slow, we can stop experiment before we reach it.

**UPD**: After experiment it become clear that convergence for 600 will require too much iterations (see details in the *Result* section).

### Column list
| Column Name               | Column Type                  | Description                                              |
|---------------------------|------------------------------|----------------------------------------------------------|
| epoch                     | UInt64                       | Ordinal number of a successful epoch (epoch is successful if it is finished on the target position) |
| target_position           | LowCardinality(Int32)        | Final position in epoch                                  |
| checkpoint10_position     | Int32                        | Position at time `N/6`                                   |
| checkpoint11_position     | Int32                        | Position at time `N/6+1`                                 |
| checkpoint12_position     | Int32                        | Position at time `N/6+5`                                 |
| checkpoint13_position     | Int32                        | Position at time `N/6+10`                                |
| checkpoint14_position     | Int32                        | Position at time `N/6+50`                                |
| checkpoint15_position     | Int32                        | Position at time `N/6+100`                               |
| checkpoint20_position     | Int32                        | Position at time `2N/6`                                  |
| checkpoint21_position     | Int32                        | Position at time `2N/6+1`                                |
| checkpoint22_position     | Int32                        | Position at time `2N/6+5`                                |
| checkpoint23_position     | Int32                        | Position at time `2N/6+10`                               |
| checkpoint24_position     | Int32                        | Position at time `2N/6+50`                               |
| checkpoint25_position     | Int32                        | Position at time `2N/6+100`                              |
| checkpoint30_position     | Int32                        | Position at time `3N/6`                                  |
| checkpoint31_position     | Int32                        | Position at time `3N/6+1`                                |
| checkpoint32_position     | Int32                        | Position at time `3N/6+5`                                |
| checkpoint33_position     | Int32                        | Position at time `3N/6+10`                               |
| checkpoint34_position     | Int32                        | Position at time `3N/6+50`                               |
| checkpoint35_position     | Int32                        | Position at time `3N/6+100`                              |
| checkpoint40_position     | Int32                        | Position at time `4N/6`                                  |
| checkpoint41_position     | Int32                        | Position at time `4N/6+1`                                |
| checkpoint42_position     | Int32                        | Position at time `4N/6+5`                                |
| checkpoint43_position     | Int32                        | Position at time `4N/6+10`                               |
| checkpoint44_position     | Int32                        | Position at time `4N/6+50`                               |
| checkpoint45_position     | Int32                        | Position at time `4N/6+100`                              |
| checkpoint50_position     | Int32                        | Position at time `5N/6`                                  |
| checkpoint51_position     | Int32                        | Position at time `5N/6+1`                                |
| checkpoint52_position     | Int32                        | Position at time `5N/6+5`                                |
| checkpoint53_position     | Int32                        | Position at time `5N/6+10`                               |
| checkpoint54_position     | Int32                        | Position at time `5N/6+50`                               |
| checkpoint55_position     | Int32                        | Position at time `5N/6+100`                              |


# Results
## It would be hard to study motion with large speeds
After running experiment locally it become clear that convergence for target position equal 600 will be very slow. Below are the number of iterations with different target positions (statistics is valid only as order of magnitude because contains data from different implementations):
|target_position  |count()  |
|-----------------|---------|
|               0 |  107993 |
|              12 |  107966 |
|              60 |   80531 |
|             120 |   32619 |
|             122 |   15195 |
|             222 |     854 |

It is reasonable because target position 600 corresponds to `0.1` of maximal speed ("speed of light") and so is extremely unprobable.