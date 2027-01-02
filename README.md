[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23125636.svg)](https://doi.org/10.5281/zenodo.23125636)

<!-- Copyright (c) 2026 Benjamin Stanley Frohman. Licensed under Apache-2.0. -->
# CubicFourfold

[![Kernel certificate](https://github.com/BenFrohman/CubicFourfold/actions/workflows/kernel-certificate.yml/badge.svg?branch=main)](https://github.com/BenFrohman/CubicFourfold/actions/workflows/kernel-certificate.yml) [![Lean header](https://github.com/BenFrohman/CubicFourfold/actions/workflows/lean-header.yml/badge.svg?branch=main)](https://github.com/BenFrohman/CubicFourfold/actions/workflows/lean-header.yml)

**Author:** Benjamin Stanley Frohman ([@BenFrohman](https://github.com/BenFrohman))
**Copyright:** (c) 2026 Benjamin Stanley Frohman.
**License:** Apache-2.0. See `LICENSE` and `COPYRIGHT`.
**Author:** Benjamin Stanley Frohman ([@BenFrohman](https://github.com/BenFrohman), ORCID: [0009-0006-7068-3718](https://orcid.org/0009-0006-7068-3718))  
**Published Zenodo DOI:** [10.5281/zenodo.23125636](https://doi.org/10.5281/zenodo.23125636) (Concept DOI: [10.5281/zenodo.23125635](https://doi.org/10.5281/zenodo.23125635))  
**License:** Apache-2.0

This repository is **not** a proof of the general Hodge conjecture.
It records the *known* classical theorem of Zucker (1977) and Beauville–Donagi (1985) for smooth cubic fourfolds in $\mathbb{P}^5$ via the Fano variety of lines.

## What this records

A smooth cubic fourfold $X \subset \mathbb{P}^5$ has middle Hodge numbers

$$h^{4,0}=0,\quad h^{3,1}=1,\quad h^{2,2}=21,\quad h^{1,3}=1,\quad h^{0,4}=0 \qquad (b_4 = 23).$$

The rational Hodge conjecture for every such $X$ is a classical theorem of Zucker (1977), proved via the Fano variety of lines $F(X)$ and the incidence correspondence (cf. Beauville–Donagi 1985).
`CubicFourfold/Basic.lean` states that classical theorem as the named hypothesis `ZuckerHodge`, taken as an explicit argument by `zucker_hodge`, with a trivial satisfiability example. No `sorry`, no axioms. The repository has no lakefile; check with `lean CubicFourfold/Basic.lean`. It does not replay the geometric construction and does not claim a new proof of the general fourfold Hodge conjecture.

A *very general* cubic still has rational Hodge lattice $\mathrm{Hdg}^2(X) = \mathbb{Q} h^2$.
Special cubics (Hassett divisors) can have extra algebraic $(2,2)$ classes; those extra classes are still algebraic by Zucker's theorem, which is distinct from high-degree Noether–Lefschetz vanishing.

## What this is not

- Not [NoetherLefschetz](https://github.com/BenFrohman/NoetherLefschetz) (`d ≥ 6`, no extra class).
- Not [FermatPlanes](https://github.com/BenFrohman/FermatPlanes) (easy arrow on Fermat quartic).
- Not [HODGE](https://github.com/BenFrohman/HODGE) `HodgeConjecture.general_fourfold` (open extra-class fourfold).
- Not a `CycleSection`.
- Not a Clay prize claim.

## Sister repositories

- [HODGE](https://github.com/BenFrohman/HODGE)
- [FermatPlanes](https://github.com/BenFrohman/FermatPlanes)
- [NoetherLefschetz](https://github.com/BenFrohman/NoetherLefschetz)
- [StandardConjectures](https://github.com/BenFrohman/StandardConjectures)
- [TateConjecture](https://github.com/BenFrohman/TateConjecture)
- [DerivedCategories](https://github.com/BenFrohman/DerivedCategories)
- [hodge-counterexample-audit-schema](https://github.com/BenFrohman/hodge-counterexample-audit-schema)
- Not [BenFrohman/NoetherLefschetz](https://github.com/BenFrohman/NoetherLefschetz) ($d \ge 6$, no extra class).
- Not [BenFrohman/FermatPlanes](https://github.com/BenFrohman/FermatPlanes) (easy arrow on the Fermat quartic).
- Not [BenFrohman/HODGE](https://github.com/BenFrohman/HODGE) `HodgeConjecture.general_fourfold` (open extra-class fourfold).
- Not a `CycleSection` for general projective fourfolds.
- Not a Clay Millennium Prize claim.

## License

Copyright (c) 2026 Benjamin Stanley Frohman. Licensed under the Apache License, Version 2.0 (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)).


## How to reproduce

One command, from a clone (needs [elan](https://github.com/leanprover/elan); it installs `leanprover/lean4:v4.30.0-rc1` from `lean-toolchain`):

```bash
lake build
```

The lock file `lake-manifest.json` was produced by Lake in the **Lake manifest** CI workflow. The **Kernel certificate** workflow rebuilds every Lean module, scans every tracked `.lean` file and the full build log for `sorry`/`admit`/`native_decide`/`axiom` (no skip lists), runs `#print axioms` on every theorem, replays every module through Lean's external kernel checker, and uploads the official `kernel-certificate` artifact. Accepted axioms: `propext`, `Classical.choice`, `Quot.sound`.

## Zenodo archive

- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23867501.svg)](https://doi.org/10.5281/zenodo.23867501) The Hodge Conjecture for Smooth Cubic Fourfolds: Classical Fano Variety of Lines Correspondence and Lean 4 Axiomatic Specification — all versions: [10.5281/zenodo.23867501](https://doi.org/10.5281/zenodo.23867501); latest version: [10.5281/zenodo.23867502](https://doi.org/10.5281/zenodo.23867502)

## Citation

Cite this work with [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button). Zenodo DOI: [10.5281/zenodo.23125636](https://doi.org/10.5281/zenodo.23125636).

## Paper

- Published Zenodo paper (10.5281/zenodo.23125636): [zucker_cubic_fourfold_1.pdf](paper/zucker_cubic_fourfold_1.pdf)
