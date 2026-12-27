# Does Quet’s coprimality rule for the last two terms give a permutation?

## Original statement

Does Quet’s sequence based on the reduced residues of $a(n-1)+a(n-2)$ give a permutation of the positive integers? In other words, are all $a(n)$ positive for $n\ge1$, with exactly one index $n\ge1$ satisfying $a(n)=k$ for every positive integer $k$?

## Source or original work

Leroy Quet asked the permutation question in December 2006. Ray Chandler extended the table and supplied the program for this rule. Michael De Vlieger’s factor test for Quet’s companion sequence also gives a way to check individual choices here.

## Definitions and assumptions

Set $a(1)=1$ and $a(2)=2$. For each integer $n\ge3$ put
$$s=a(n-1)+a(n-2),\qquad R(s)=\{r\in\mathbb Z:1\le r\le s,\ \gcd(r,s)=1\}.$$
Choose $a(n)$ to be the least positive integer $k$ absent from $a(1),\ldots,a(n-1)$ such that $\gcd(r,k)=1$ for every $r\in R(s)$. The bound $s$ applies only to $r$. An unused prime larger than $s$ always qualifies.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Leroy Quet on a greedy permutation test using the sum of the last two terms

https://raw.githubusercontent.com/oeis/oeisdata/539e9c691cf8155b3c1aee211f57bd15f6acab75/seq/A124/A124653.seq

Paper 6b3071fde12f3bcc6364032c / 3 / root

SHA-256: 9c1fc8eefafedda0a1036163ff20cc4f384c8cab511abd47da66d258b2a79f9f

Leroy Quet, OEIS A124653, revision eleven, lines five and six, last pair rule and permutation question.

%N A124653 a(1)=1. a(2)=2. a(n) = smallest positive integer not occurring earlier in the sequence such that every positive integer <= and coprime to (a(n-1)+a(n-2)) is also coprime to a(n).
%C A124653 Is this sequence a permutation of the positive integers?
