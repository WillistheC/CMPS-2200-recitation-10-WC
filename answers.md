# CMPS 2200 Recitation 10

## Answers

**Name:**_________________________
**Name:**_________________________


Place all written answers from `recitation-10.md` here for easier grading.



- **1) (3 pts)** In star contraction, what is the probability that a vertex $v$ with degree $d$ is removed?

For vertex $v$ to be removed, it needs to be a satellite (probability of $0.5) and have a neighbor that is a center (probability of $1-0.5^{d}$)

This gives a total probability of $0.5-0.5^{d+1}$

- **2) (2 pts)** Suppose I come up with a contraction algorithm that is guaranteed to reduce $|V|$ by 5 at each iteration. In Big-Oh notation, what is the worst-case number of iterations this contraction algorithm will have?

The worst case occurs when $n = |V|$ (when there is the highest amount of reductions to be done)

Reducing $|V|$ by $5$ each round leaves $n - 5k$ vertices after $k$ iterations, so it will take $~\frac{n}{5}$ iterations to complete giving $O(n)$
