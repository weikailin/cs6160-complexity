---
layout: home
title: CS6160 Complexity (UVA)
nav_exclude: true
permalink: /:path/
seo:
  type: Course
  name: Complexity (Theory of Computation)
---


UVA CS 6160 Complexity (Theory of Computation)
----------------------------------------
This is the course website of CS 6160, Theory of Computation, instructed by Wei-Kai Lin. The meetings are [Mondays and Wednesdays at **2--3:15pm** Fall 2026](https://hooslist.virginia.edu/ClassSchedule/ClassHistory?subject=CS&catalogNumber=6160).
Please login to [Hoos' List](https://hooslist.virginia.edu/ClassSchedule/ClassHistory?subject=CS&catalogNumber=6160) to see the location.
This is the graduate-level course of Theory of Computation, but we focus on *Complexity* mostly.
Hence, we more often use *Complexity* in the course name for short.


## Recent Announcements

[(List of announcements)](#list-of-updates)

### Class 27: Expander Graphs
(Dec 7, 2026.)

We finished Quiz 2, which reviewed IP, PCP, and circuit lower bounds.

Andrew talked about derandomization and Nisan-Wigderson PRG (PseudoRandom Generators).
If you have seen PRGs in other contexts, such as cryptography or statistics, the definition of PRG here is different and tailored to the purpose of derandomization.
Namely, the goal is to derandomize a complexity class (e.g., RL) and thus we wanted PRGs that fool algorithms in the class (RL for the example).
Notice that there are also [*targeted* PRGs](https://arxiv.org/pdf/1610.01199), which are designed to fool only a given algorithm, which are also designed for the derandomization purpose.

We introduced sorting networks, which restricts circuits by allowing only the comparator gates, where the correctness requires the output to be a sorted list.
Because the network requires that all comparisons are fixed for any input, it is a significant restriction compared to comparison-based sorting algorithm.
It was unclear whether we could still sort using $$O(n \log n)$$ comparisons in this model.
Using constant-degree expander graphs, in 1983, [Ajtai-Komlós-Szemerédi constructed an optimal sorting network](https://dl.acm.org/doi/10.1145/800061.808726) that achieves size $$O(n \log n)$$ and depth $$O(\log n)$$.
We just showed the very first step, that is to construct an $$\epsilon$$-halver with size $$O(n)$$ and depth $$O(1)$$ from constant-degree bipartite expanders.
There are several steps to construct the full sorting, but the [AKS83] paper is compressed.
I would be happy to talk about it if you are interested.

Another highly related and magical implication is called superconcentrator graphs, [considered and defined by Valiant](https://dl.acm.org/doi/pdf/10.1145/800116.803752) due to the connection with circuit complexity.
A superconcentrator is a (undirected) graph $$G$$, consisting of two disjoint sets of $$n$$ input and output nodes;
Moreover, we require that for any $$k \le n$$ and any $$k$$-subset $$S$$ of input nodes and any $$k$$-subset $$T$$ of output nodes, there exists $$k$$ vertex-disjoint paths from $$S$$ to $$T$$.
A trivial superconcentrator is to put $$n^2$$ edges, but we want to minimize the size.
It was surprising that there exists superconcentrators of size $$O(n)$$, and we can construct them efficiently.
Later, [Pippenger improved the depth](https://epubs.siam.org/doi/abs/10.1137/0206022) to $$O(\log n)$$ while preserving $$O(n)$$ size.

[&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe27-dec7.pdf)


### Class 26: Expander Graphs
(Dec 2, 2026.)

Avery talked about another circuit lower bound, for any distinct primes $$p, q$$, the function $$MOD_p$$ is not in the class $$\mathbf{ACC}^0_q$$.
The function $$MOD_p(x_1, \dots x_t)$$ outputs 0 iff the summation $$x_1+\dots x_t = 0 \mod p$$
The class $$\mathbf{ACC}^0_q$$ is similar to $$\mathbf{AC}^0$$, but it allows using $$MOD_q$$ gates in the circuits.
The motivation and the result is to extend the impossibility on the parity, which is exactly $$MOD_2$$.

We introduced expander graphs.
There are two definitions.
The first one is motivated by the probability distribution of random walk on the graph, and it is called spectral expansion due to the eigenvalue.
The seecond one is considered by the edge connectivity on the graph, called eedge expansion.
With proper parameters, each of the two implies the other, but there is a loss in the parameters.

The above are just definitions, stating the desired properties.
To see they exist, using probabilistic method, we can easily show that by sampling random graphs, we obtain edge expanders with a constant probability for any graph size $$n \in \N$$.
That is, almost all graphs are expanders and achieve what we want!
Indeed, that is an efficient way to get an expander: randomly sample a graph, calculate the eigenvalue, repeat if unsatisfactory.

Next, the question is how to *deterministically* compute it for any given $$n$$.
We do not want to use randomness partly because expanders are applied to derandomized.
This is "[to find hay in a haystack" as the solution is so abundant](https://www.quantamagazine.org/why-mathematicians-cant-find-the-hay-in-a-haystack-20180917/).
We talked about the earliest one by Margulis, it is simple to describe.
See [the Abel Prize explanation in two pages](https://abelprize.no/sites/default/files/2021-04/Margulis_construction_expander_english.pdf).

[&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe26-dec2.pdf)


### Class 25: Natural Proofs
(Nov 30, 2026.)

Nathan talked about the spectral expansion, i.e., the 2nd largest eigenvalue, of connected undirected graphs.
The expansion almost immediately proves that random walks solve the connectivity problem on such graphs.
Expander graphs are extremely useful, and they are applied to [prove the PCP Theorem](https://doi.org/10.1145/1236457.1236459).

Deebak talked about communication complexity.
Particularly, he showed that when Alice and Bob each holds a string $$x$$ and $$y$$, computing the equality of $$x$$ and $$y$$ requires at least $$n$$ bits of communication.
Communication is a natural and sometimes bottleneck efficiency matric, and it is also applied to obtain other complexity lower bounds.

I introduced natural proofs and the result of Razborov and Rudich (1994).
They show that certain kinds of "proofs" cannot prove circuit lower bounds (so the quoted proofs are not really proofs), otherwise, we could refute the existence of the cryptographic object, subexponential one-way functions (OWFs).
That explains why proving circuit lower bounds is hard, but it does not say anything about feasibility.
If we believe OWFs exist and we want lower bounds, we better to look for other kinds of proofs.
Also notice that Section 23.4 gives an unnatural proof.

(&#x1F4DD; no scribed notes.)


### Class 24: Circuit Lower Bounds, Håstad's Switching Lemma
(Nov 23, 2026.)

I chatted about proving circuit lower bounds.
An example, in introduction to aglorithms, is that comparison-based sorting requires $$\Omega(n \log n)$$ comparison operations.
Such a lower bound also holds for any comparison-based circuits, where the circuit is only allowed to use the specific compare-and-swap gate.
However, standard boolean circuits compute on wires arbitrarily, and the comparison-based restriction is making the lower bound easier to prove.
Indeed, counting sort easily achieves linear circuit size when we just want to sort n bits.
It is wild that for any NP problem, the best lower bound we have is no more than $$5n$$.
See also the recent paper that proved that [a *symmetric exponential time* language requires exponential circuit size](https://dl.acm.org/doi/pdf/10.1145/3778166).

We continued to prove that the Parity function is not in $$\mathbf{AC}^0$$, where Parity is simply the XOR of n bits.
The history is interesting: the lower bound was proved by Furst, Saxe, Sipser (1981) and indpendently by Ajtai (1983), and then Håstad (1986) simplified the proof with the Switching Lemma, and then Razborov (1993) simplified the proof of Switching Lemma.
It is a long-time effort.

In Arora-Barak, $$k_i = 10 b 2^i$$ is chosen to be the parameter of the DNF/CNF after the $$i$$-th Switching Lemma.
We have the circuit size defined to be $$n^b$$, so $$b$$ is a constant.
Thus, $$k_0 = 10b$$ is a constant; this is WLOG because when we want a greater-than-constant fan-in at the leaf level, we can increase the depth by 2 and move the large fan-in to inner nodes.
(I assumed that $$k_0 \le n^{1/100}$$, unnecessary.)
Also notice that $$k_{i+1}$$ increases from $$k_i$$ by factor 2 because we want to amplify the probability of Switching Lemma when $$n_i$$ decreases.
(I chose a constant $$k_i$$, maybe to weak in probability.)

[&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe24-nov23.pdf)




### Older Updates and Notes

* [1. Time, Space, Alternation, Circuits](1-timespace.md)
* [2. Interactive Proofs and Probabilistic Checkable Proof](2-ip-pcp.md)


<!-- 
### Tentative syllabus posted
(Jan 9, 2026)

Please take a look at [the syllabus](syllabus.md) although it could change later.
 -->


## List of Updates
1. TOC
{:toc}
