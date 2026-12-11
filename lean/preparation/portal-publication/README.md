# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Existence of the least reflection cardinal for omega-chain partitions

## Original statement

    An $\omega$-chain is a subset whose inherited order is isomorphic to the usual order on $\omega$. A partition into $\omega$-chains covers the entire poset by pairwise disjoint $\omega$-chains.
    
    For a cardinal $\kappa$, let $R(\kappa)$ mean that the following holds for every set-sized poset $P$ with no maximal element. If every subset $S\subseteq P$ with $|S|<\kappa$ that has no maximal element in its inherited order admits a partition into $\omega$-chains in that order, then $P$ admits such a partition. Write $\kappa_P$ for the least cardinal satisfying $R(\kappa)$, if such a cardinal exists. The same cardinal serves as the bound for all $P$.
    
    Must $\kappa_P$ exist in every model of ZFC?

## Source or original work

    Remi Salinas Schmeis, General Criterion for a Poset to Admit a Partition Into Omega Chains. Question Two dot Thirty, first interrogative, on printed page thirteen of the first arXiv version.

## Definitions and assumptions

    ZFC denotes Zermelo–Fraenkel set theory with the axiom of choice. A poset has no maximal element when each element has a strictly larger element in that poset. The empty poset is allowed and has the empty partition.

## Source attribution

Authors: Remi Salinas Schmeis

Location: Question Two dot Thirty, first interrogative, on printed page thirteen of the first arXiv version.

Remi Salinas Schmeis posed the existence question and followed it with the relative-consistency question about the second uncountable cardinal. The paper credits Galvin's conjecture on countably many chains as motivation and cites Stevo Todorcevic's Combinatorial Dichotomies in Set Theory.

Previous manuscript commit: `2b64177195726b8200ca2c639a5bf0f09958eead`

## 中文题名

欧米伽链划分的最小反射基数是否存在

## 中文题面

若偏序集的一个子集在继承序下与 $\omega$ 的通常顺序同构，就称它为一条 $\omega$ 链。划分为 $\omega$ 链是指用两两不交的 $\omega$ 链覆盖整个偏序集。

给定基数 $\kappa$，令 $R(\kappa)$ 表示以下性质对每个无极大元的底集为集合的偏序集 $P$ 成立。如果 $P$ 的每个满足 $|S|<\kappa$ 且在继承序下无极大元的子集 $S\subseteq P$ 都能按该继承序划分为 $\omega$ 链，那么 $P$ 也能划分为 $\omega$ 链。若存在满足 $R(\kappa)$ 的基数，记其中最小者为 $\kappa_P$。所有 $P$ 共用同一个基数界。

每个 ZFC 模型中是否都存在这样的最小基数 $\kappa_P$？

## 中文假设

ZFC 指带选择公理的策梅洛–弗兰克尔集合论。无极大元指每个元素在该偏序集中都有严格大于它的元素。允许空偏序集，其划分为空族。

## 中文来源说明

Remi Salinas Schmeis，《偏序集可划分为欧米伽链的一般判据》。arXiv 第一版印刷页第十三页，第二点三零问的第一句问句。

## Mathematical value

The question asks whether ZFC guarantees a single least cardinal bound for inferring a partition of a poset into omega chains from the corresponding partitions of its sufficiently small subposets without maximal elements.

## 中文价值说明

本题询问带选择公理的集合论是否保证一个最小统一基数界，使得每个充分小且无极大元的子偏序集都能划分为欧米伽链时，整个偏序集也能如此划分。
