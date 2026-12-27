# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does Quet’s coprimality rule for the last two terms give a permutation?

## Original statement

    Does Quet’s sequence based on the reduced residues of $a(n-1)+a(n-2)$ give a permutation of the positive integers? In other words, are all $a(n)$ positive for $n\ge1$, with exactly one index $n\ge1$ satisfying $a(n)=k$ for every positive integer $k$?

## Source or original work

    Leroy Quet asked the permutation question in December 2006. Ray Chandler extended the table and supplied the program for this rule. Michael De Vlieger’s factor test for Quet’s companion sequence also gives a way to check individual choices here.

## Definitions and assumptions

    Set $a(1)=1$ and $a(2)=2$. For each integer $n\ge3$ put
    $$s=a(n-1)+a(n-2),\qquad R(s)=\{r\in\mathbb Z:1\le r\le s,\ \gcd(r,s)=1\}.$$
    Choose $a(n)$ to be the least positive integer $k$ absent from $a(1),\ldots,a(n-1)$ such that $\gcd(r,k)=1$ for every $r\in R(s)$. The bound $s$ applies only to $r$. An unused prime larger than $s$ always qualifies.
