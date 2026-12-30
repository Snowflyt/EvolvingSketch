# Errata

These corrections refer to [Evolving Sketch: Time-Decaying Frequency Estimation for Evolving Streams](https://doi.org/10.1109/ICDE65706.2026.00023) (ICDE 2026, pp. 211–223).

## Corrections and clarifications

### I. Introduction

**Figure 2 (p. 212).** The [synthetic generator](scripts/synth.ts) changes both drift and short-term repetition in the middle phase.

### III. Evolving Sketch

**III-A. Main Idea (p. 214).** We incorrectly described [Ada-Sketches, p. 6](https://cs.rice.edu/~as143/Papers/16-ada-sketches.pdf#page=6) as resetting counters to zero. The authors suggest periodically dividing all counters by a constant and compensating at query time. They do not specify how to maintain the scaling factors over long streams with exponentially growing weights. Our [Ada baseline](benchmark/baselines/AdaSketch.hpp) uses unscaled exponential weights and is therefore susceptible to overflow.

**III-B. Data Structure (pp. 214–215).** To reduce hashing overhead in [CMS](benchmark/baselines/CountMinSketch.hpp), [Ada](benchmark/baselines/AdaSketch.hpp), [Evo-PO](src/sketch.hpp) and [Evo](benchmark/utils/sketch.hpp), we hashed each key once per operation and derived the other three bucket indices from the first. We overlooked that this optimization only permutes the buckets, so keys that collide in one row collide in all four.

**III-C. Pruning Process for Numerical Stability (p. 215).** For fixed exponential decay, the rescaling in Eqs. (3)–(4) is equivalent to shifting the time origin as described by Cormode et al. in [*Forward Decay*, Section VI-A](https://www.cs.ox.ac.uk/people/graham.cormode/pubs/papers/fwddecay.pdf#page=7) (ICDE 2009). We derived this rule independently and recognized the connection after submitting our paper.

**III-D. Parameter Adaptation Mechanism (p. 215).** An earlier threshold-triggered prune resets local time, so even when $I_t = I_a$, the adaptation counter must track updates since the last adaptation separately.

**III-F. Meta-Parameter Selection and Implementation Considerations (pp. 216–217).** The rule for choosing the pruning interval on p. 216 must account for the counter value retained after the previous prune. See [Theorem 4](#theorem-4) below.

**III-G. Example Adaptation Strategies (pp. 217–218)**

- **p. 217, Algorithm 2** · The pseudocode describes momentum. The [gradient adapter](src/adapters/GradientDescentAdapter.hpp) uses RMSProp.
- **p. 218, Algorithm 3** · The experiments used the [ε-greedy adapter](src/adapters/EpsilonGreedyAdapter.hpp). After the first interval it picks one of 100 arms at random and skips the reward update. Later updates use the hit fraction for caching and mean DCG per request for ranking.

### IV. Theoretical Analysis

**Error bounds (p. 218).** The Ada-CMS error bounds do not carry over directly because the rows share the same collisions, as described in Section III-B.

**IV-B. Theorems 1 and 2 (pp. 218–219).** Rescaling preserves the current estimate in exact arithmetic. In Proof 2, $c_j^{\mathrm{tuned}}$ denotes the rescaled counter. Each bucket sum must include all updates that hash to that bucket, weighted by their counts.

**IV-C. Theorem 3 (p. 219).** For exponential decay, the normalized bucket value satisfies $S_i = S_{i-1}\exp(-\alpha_i/k) + x_i$, where $x_i$ is the count added to that bucket at update $i$, or zero. A new α changes decay from the switch onward. Pruning at the switch suffices. Proof 3 overstates its necessity because one can also track the cumulative decay factor.

**IV-D. Numerical Stability and Complexity Analysis (p. 219)**

#### Theorem 4

The bound omitted the value $B$ retained after the preceding prune. For a fixed α during the next $T$ updates and $0 \le x_i \le c_{\max}$, the correct bound is

$$
M_T = B + \sum_{i=1}^{T} x_i f(i,\alpha)
\le B + c_{\max}\sum_{i=1}^{T} f(i,\alpha).
$$

A periodic schedule must account for $B$ when choosing $T$. For threshold-triggered pruning, the rescaled counter plus the next increment must fit under $U$. For example, with $f(t)=2^t$, unit updates to one bucket and pruning after every update, the first prune leaves 1. The second update brings the counter to 3, exceeding the published bound of 2. For the unit updates and α range in our experiments, the retained value in exact arithmetic is at most $1/(1-\exp(-0.01/10000)) \approx 1{,}000{,}000.5$.

#### Theorem 5

For $N$ updates and $P$ full rescales, the amortized cost per update is $O(d + dwP/N + A/I_a)$, where $P$ counts all actual scans and $A$ excludes rescaling. With $m$ arms, ε-greedy uses $O(m)$ additional space and takes $O(m)$ time in the worst case to select an arm.

### V-A. Experimental Setup

**Baselines and sketch sizes (p. 220).** The [ranking benchmark](benchmark/benchmarks/hm.cpp) scores each incoming product against the list before updating it. Other products can retain stale scores, so DCG measures the maintained approximate top-K list.

The [ranking commands](README.md#steps-to-reproduce) request 10% of the product cardinality for both K = 100 and K = 1,000. Only the caching commands switch between 1% and 10%.

**Pruning and adaptation (p. 220).** The pruning threshold was $U = 2^{24}-1 = 16{,}777{,}215$, well below the largest finite 32-bit float. We disabled periodic pruning. The adaptive variants also prune at each adaptation. The 16 α values in Section V-A are the starting values we tested.

## Minor corrections

The first two rows use the baselines in [Section V-B](#v-b-performance) and round to one decimal place.

| Page | Item | As printed | Correction |
| --- | --- | --- | --- |
| 211, 212, 221, 222 | Meta KV miss ratio for CMS | 26.3% | 26.4% |
| 211, 212, 221, 222 | H&M DCG gain over Ada | 21.8% | 21.9% |
| 215 | III-B, pruning trigger | exceeds predefined interval | reaches the predefined interval |
| 219 | IV-D, proof of Theorem 4 | integral of the decay function | finite sum of the decay weights |
| 220 | Table I, H&M transactions | 31,788,325 | 31,788,324 transactions, excluding the [header](benchmark/hm/reader.hpp) |
| 220 | V-A, comparison methods | four baseline algorithms | three baselines (CMS, Ada, and Evo-PO) |
| 221 | V-B, initial α for Figure 6 | 1% | 1, as in the caption |
| 222 | Figure 7(b) and (d), vertical axis | Query Throughput (Mops/s) | Update Throughput (Mops/s) |

## Typographical corrections

<details>
<summary>15 corrections by page</summary>

| Page | Section | As printed | Correction |
| --- | --- | --- | --- |
| 211 | Abstract | holistic parameters tuning | holistic parameter tuning |
| 211 | I | at this sacle | at this scale |
| 212 | I | adaptively adjust its decay parameter | adaptively adjusts its decay parameter |
| 213 | II-B | aguments | augments |
| 213 | II-B | multi-timesacle | multi-timescale |
| 213 | II-B | functions that gradually down-weights | functions that gradually down-weight |
| 214 | III-B | rather than a $c_i$ | rather than $c_i$ |
| 214 | III-B | For query | For a query |
| 217 | III-F | n many deployments | In many deployments |
| 217 | III-G | denote the its value estimate | denote its value estimate |
| 220 | V-A | Table. I | Table I |
| 220 | V-A | of the of the cardinality | of the cardinality |
| 220 | V-A | Github | GitHub |
| 220 | V-B | precision loss that compromise | precision loss that compromises |
| 221 | V-C | meansure | measure |

</details>
