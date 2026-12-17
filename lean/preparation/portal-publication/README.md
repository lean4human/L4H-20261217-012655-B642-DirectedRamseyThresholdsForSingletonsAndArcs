# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Exact directed Ramsey thresholds for single vertices and single arcs

## Original statement

    For all positive integers $n$ and $m$, the exact thresholds are $k(1,m)=1$, $k(n,1)=1$, and $k(n,2)=n$.

## Source or original work

    Erdős and Rado, Partition Relations and Transitivity Domains of Binary Relations (1967), p. 624 after Theorem 1 and p. 626 at the start of Section 5. These are exact cases of Erdős Problem 112.

## Definitions and assumptions

    For positive integers $n$ and $m$, let $k(n,m)$ be the least positive order at which every loopless directed graph contains an independent set of $n$ vertices or a transitive tournament on $m$ vertices as a subgraph. Arcs in both directions between two distinct vertices are allowed. An independent set has no arcs in either direction between any two of its vertices. A transitive tournament copy consists of distinct vertices $v_1,\ldots,v_m$ with the arc $v_i\to v_j$ for every $i<j$. The copy uses those forward arcs and may have reverse arcs in the host. Each asserted value requires the guarantee at that order and a graph avoiding both configurations at each smaller order.
