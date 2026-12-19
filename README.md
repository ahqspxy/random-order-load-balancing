# Optimal Random-Order Load Balancing on Unrelated Machines

Xin Cheng, Michal Feldman, Bo Peng, and Zhihao Gavin Tang

*Work in progress* · [Read the paper (PDF, 44 pages)](random-order-load-balancing.pdf)

## Main result

An adversary fixes a multiset of jobs, which arrive in uniformly random order.
Each job reveals its processing times on the $m$ machines upon arrival.
We must assign it immediately and irrevocably to an eligible machine.
The goal is to minimize the maximum load on any machine.

We show that the optimal competitive ratio is

$$
\Theta\!\left(\sqrt{\log m}\right).
$$

[Im, Kumar, Li, Petety, and Purohit](https://arxiv.org/abs/2405.07949)
proved the lower bound even for randomized algorithms on unit-weight trees.
We match it with a deterministic algorithm for unrelated machines.

Our guarantee holds both in expectation and with high probability.
The algorithm needs to know only $m$ in advance and runs in near-linear
time on every arrival order.

## Research process and use of AI

We obtained the main result and completed the first draft on November 9, 2026.
The version posted here is a revision of that draft.

We developed the algorithm and its analysis through a series of interactions
with AI tools. We also used these tools to check the proofs and to draft
and revise parts of the paper.
