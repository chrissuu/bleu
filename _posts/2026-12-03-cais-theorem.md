---
layout: post
title: cai's theorem
subtitle: (seemingly) 2 quantifiers using only 1 quantifier + coins
tags: [complexity theory]
fav: y
---
For my second video project in my grad complexity class (15-855), I covered Cai's Theorem. He showed that the complexity class $$\textsf{S}_2^\textsf{P}$$ is contained in $$\textsf{ZPP}^\textsf{NP}$$.

Formally, a language $$L$$ is in $$\textsf{S}_2^\textsf{P}$$ if there is a polynomial-time verifier $$V$$ such that for every input $$x$$ (where $$y$$ and $$z$$ range over strings of length polynomial in the length of $$x$$):

$$
\begin{aligned}
x \in L &\implies \exists y \; \forall z \; V(x, y, z) = 1, \\
x \notin L &\implies \exists z \; \forall y \; V(x, y, z) = 0.
\end{aligned}
$$

This is a very strange theorem at first since the naive upper bound we can place on $$\textsf{S}_2^\textsf{P}$$ is $$\textsf{S}_2^\textsf{P} \subseteq \Sigma_2^\textsf{P} \cap \Pi_2^\textsf{P}$$. This makes it feel like it should have a 2-quantifier lower bound but indeed, we can actually simulate it with just one quantifier if you allow some randomness.

Furthermore, under some hardness assumptions, it is possible to get that $$\textsf{S}_2^\textsf{P} = \textsf{P}^\textsf{NP} = \textsf{ZPP}^\textsf{NP}$$. 

This result is useful for getting better Karp-Lipton-type theorems (i.e., if $$\textsf{NP}$$ has poly-size circuits then $$\textsf{PH}$$ collapses to xxx-class). 

The proof main idea is a very clever hybrid of the Baker-Gill-Solovay diagonalization algorithm with sampling / hashing techniques of Valiant-Vazirani. 

Check it out [here](https://youtu.be/6XEVSXgQVD0)!
