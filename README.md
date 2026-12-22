# Winkler's lower bound for reversing piles of two cards

## Original statement

For every $n\ge2$, every sequence of moves that reverses the order of the $n$ piles $\{1,1\},\dots,\{n,n\}$ has at least $\lceil n(2n-1)/3\rceil$ moves; that is, $a(n)\ge\lceil n(2n-1)/3\rceil$.

## Source or original work

Martin Strehler, arXiv 2612.11309 version 1, Section 1, crediting Peter Winkler; proof in Section 2, Theorem 3.

## Definitions and assumptions

Cards are named by their starting pile, so pile $i$ starts as $\{i,i\}$ and must end as $\{n+1-i,n+1-i\}$. A move exchanges a card $x$ of pile $i$ with a card $y\ne x$ of pile $i+1$, and $a(n)$ is the least number of moves that reverse the order of the $n$ piles.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 1, Introduction

https://arxiv.org/pdf/2612.11309v1

Paper 6b2a01fcc055d8e48efa95e3 / 9 / s1

SHA-256: 14a0a0020f6a06114448902fc4dbec09adad6d8dd83f56253509fbefbd46edc4

Page 1, Section 1, third paragraph, Winkler's lower bound

Winkler [7] gave the lower bound ⌈n(2n − 1)/3⌉.
