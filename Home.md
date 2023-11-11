This program is intended to make written music more in tune.

## Background
The defacto tuning for almost all contemporary western music is 12 tone equal temperament. It is a good solution given the constraint that tuning an instrument in real-time during the performance and even between different musical pieces in a single sitting can be a tedious and time-consuming task. The most famous example is probably the piano where the tuning requires a separate profession.

We believe that 12 tone equal temperament is not necessarily the best tuning system for every melody if retuning is an easy operation like in electronic music. InTune aims to compute a better tuning tailored to a given musical piece. 

It has two modes of operation:

## Fixed Tuning Mode
This mode proposes a 12 tone (usually unequal) temperament specifically tailored for a given musical score. It assumes that the input score consists of at most 12 distinct pitches per octave, and that for at least one kind of step-interval (like 4 steps) there is a unique pure interval (like 386 cents) that is ideally desired anywhere the step-interval occurs within the score.

We use a loss function to express how good a tuning fits to a given score. The problem is easy enough to be solved analytically. There are 12 pitch classes that repeats over and over again. Let us represent them with integers from 0 to 11, where 0 corresponds to the pitch class C. Let $x_i$ denote the exact interval between pitch classes 0 and $i$ in cents for all $0 \le i \le 11$. $x_0 = 0$ by definition. Let $\tau_i$ be the ideally wanted cent value for the interval of $i$ steps. Let $\kappa_{ij}$ denotes the weight associated with pitch class pair $i,j$ and let $\kappa_i$ denotes the weight associated with an interval of $i$ steps. The loss function is really just a weighted sum of squared errors. More formally we define our loss function to be:

$$ L = \sum_{i=0}^{11} \sum_{j=i+1}^{11} \kappa_{i,j}\kappa_{j-i}\left(x_j - x_i - \tau_{j-i}\right)^2 $$

The coefficients $\kappa_{i,j}$ are intended to be computed from the input score. There are multiple algorithms for this computation. The coefficients $\kappa_i$ are for putting emphasis on different kind of intervals. The default map assigns 1 to all consonant intervals and 0 to all dissonant ones. Consonances are thirds, sixths, perfect fourth and fifth.

To minimize the loss, we must compute the $x_i$ values that vanish the partial derivative of $L$ with respect to $x_i$ for each $i$. This is just a linear system of equations with 11 unknowns. If some pitch classes never appear in the score (if there are less than 12 distinct pitch classes) the system is degenerate, however we still output a 12 tone scale for convenience, using 12 tone equally tempered versions of missing pitch classes. We use SymPy to solve this problem analytically.

It can be proven that if $\kappa_{i,j}$ is the same for all possible pairs of $i,j$ (there are 132 of them), then regardless of the interval weights $\kappa_i$ and the pure intervals $\tau_i$, the solution is the famous 12 tone equal temperament simply because of the symmetry of the problem.

Here is the list of currently implemented weighting algorithms to compute $\kappa_{i,j}$.

### Frequency Weight
This algorithm weighs a pair of pitch class proportional to the number of times the pair appears anywhere in the score, no matter how distant the pair is along the time axis. So the computation of $\kappa_{i,j}$ reduces to counting the number of occurrences of pitch classes $i$ and $j$ and multiplying them. It is a reasonable, straightforward and cheap algorithm, but it completely omits the dimension of time proximity.

### Window Weight
This algorithm slides a fixed-sized time window throughout the score and sets $\kappa_{i,j} = 1$ if the pair $(i,j)$ ever appears together in a window and 0 else. This binary scheme cares about minimizing the dissonance of the most ill-sounding interval, even if it occurs only once in the whole score. It completely omits the frequency of occurrences and instead focuses on time proximity. A notable property of this scheme is that it assigns 12 tone equal temperament or a very close approximation of it to many classical western music pieces that make full use of the all intervals at some point.

## Variable Tuning Mode

The algorithm of this mode is as follows:
1. Partition the given score into subscores each of which (except maybe the last) has length $t$ seconds.
1. Compute weights for each subscore.
1. Recursively merge consecutive subscores if their weights are similar enough.
1. Compute fixed tuning for each of the resulting subscores. Leave underdetermined solutions as they are.
1. Align tunings of each subscore so that the arithmetic mean of tunings of consecutive subscores are as close as possible to each other.