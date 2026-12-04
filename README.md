# The order of the collineation group of a projective plane of order 18

> **Status.** Draft preprint, **not peer reviewed**; novelty not verified against the literature.
> Most derivations were done by AI (Claude, Anthropic) under the author's direction; the author set the problem, directed the research and judged the results.

**Main result.** If a projective plane of order 18 exists, every group of collineations has order
3^a · m with m ∈ {1, 5, 7, 19, 49, 343}.

**Update (2026-12-05).** The plane admits no abelian collineation group of order 81 (by hand: a Hughes-type parity condition for elements of order 9, and the fact that a group of elations with common centre and axis of order n/2 = 9 would give a Hadamard matrix of order 18). So every 3-subgroup of Aut Π has order at most 3^6, and Aut Π is a 3-group, C5, C15, C5 × C3², C7, 7⋊3 or C19; see [plane18-small-words](https://github.com/yudaikobayashi/plane18-small-words), Lemma hadel, Theorem noab81 and Corollary autcor. (An intermediate version of this note had a gap, since 9 divides 18; it is now closed.)

**Update (2026-12-04).** The group 19⋊3 is excluded as well (computer-assisted, three independent encodings; Proposition o57 there), so if Π has a collineation σ of order 19 then Aut Π = ⟨σ⟩ ≅ C19.

**Update (2026-12-04).** The case m = 49 is also excluded (computer-assisted, two independent implementations; [plane18-small-words](https://github.com/yudaikobayashi/plane18-small-words), Proposition f147), so m ∈ {1, 5, 7, 19}.

**Update (2026-12-03).** The case m = 343 is excluded for the groups of exponent 7 by a ternary-code argument in [plane18-small-words](https://github.com/yudaikobayashi/plane18-small-words) (Proposition w7); the remaining groups of order 343 contain a subgroup of order 49 and are excluded by the 2026-12-04 update. (Corrected 2026-12-04: this note earlier said the argument covers all groups of order 343.)

The proof is by hand from known results: Hughes (1957, no collineations of even order for n ≡ 2 mod 4),
Feit–Thompson, Bruck's subplane bound, Gordon (1994, abelian planar difference sets), and the author's
computer-assisted exclusion of collineations of order 17
([finite-projective-plane-order-18](https://github.com/yudaikobayashi/finite-projective-plane-order-18)).
The paper also excludes one case of a collineation of order 15.

- Paper: [`paper/main.pdf`](paper/main.pdf) (source `paper/main.tex`)

License: CC BY 4.0.
