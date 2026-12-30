# A lower bound for Witsenhausen's counterexample at k = 4/10, in Lean 4

[Statement](Challenge.lean) · [Proof](Solution.lean) · [Metadata](formalization.yaml)

**The Lean proofs of these results are already complete in our main development
[assets/Lean](https://github.com/kzhang66/kzhang66.github.io/tree/master/assets/Lean), in Lean 4.19.
This repository migrates them to Lean 4.36 for registration in Palomar. It contains no new results.**
The main development already proves [the same bound](https://github.com/kzhang66/kzhang66.github.io/tree/master/assets/Lean/other-parameter-lower-bounds).

For effort weight $k=4/10$ and standard deviation $\sigma=5$, the infimum of the cost over all admissible
pairs of Borel control laws satisfies

    0.4739682537791 < optimalCost (4 / 10) 5.

No symmetry, monotonicity or number of jumps of the control laws is assumed.

## Layout

| Path | Content |
| --- | --- |
| [Challenge.lean](Challenge.lean) | The model and the statement, over Mathlib alone |
| [Solution.lean](Solution.lean) | The same statement with its proof, `Witsenhausen.lower_bound_four_tenths` |
| [WitsBounds/](WitsBounds), [Wits/](Wits) | The library. The bound is `WitsBounds.k4` in [WitsBounds/FewFinal4.lean](WitsBounds/FewFinal4.lean) |

The definitions of the model are those of [witsenhausen-palomar](https://github.com/kzhang66/witsenhausen-palomar). The
proof bounds the cost from below by a relaxed problem with prices, and bounds that problem by four finite
tables. Lean's kernel checks every certificate that the proof uses. The programs that produced them need
not be trusted.

## Checking the proof

This repository is a Lake project with Lean 4.36.0 and the Mathlib revision pinned in
[lake-manifest.json](lake-manifest.json). The proof uses only the axioms `propext`,
`Classical.choice` and `Quot.sound`. To check it, run the following in its root.

```sh
lake exe cache get
lake build
```

In our run, one replay of the proof through Lean's kernel took about 1.7 hours.

## Authorship

Kaiqing Zhang. The proofs, the port and the certificates were made with AI assistance.

## License

[Apache-2.0](LICENSE)
