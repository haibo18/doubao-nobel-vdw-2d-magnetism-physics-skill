# Two-Dimensional van der Waals Magnets: Layer-Dependent Ferromagnetism in CrI3 and Cr2Ge2Te6

- Date: 2026-12-11 02:13 (Asia/Shanghai)
- Field: Physics (condensed matter / 2D magnetism, spintronics)
- Status: Open — formal statement stub, NOT proved

## Background

Two-dimensional van der Waals (vdW) magnets are layered crystals that can be mechanically exfoliated down to a monolayer while retaining intrinsic long-range magnetic order. For a long time the Mermin-Wagner theorem (1966) held that thermal fluctuations destroy long-range magnetic order in the two-dimensional isotropic Heisenberg model at finite temperature; magnetic anisotropy (easy-axis anisotropy), however, removes this restriction and allows 2D Ising ferromagnetism. Under this theoretical caveat, whether intrinsic magnetism could actually be observed in atomically thin layers remained an open question in condensed-matter physics.

In June 2017, two back-to-back papers in *Nature* reported intrinsic ferromagnetism in mechanically exfoliated monolayer vdW crystals for the first time:

- Huang, Clark, Navarro-Moratalla, Klein, Cheng, Seyler, Zhong, Schmidgall, McGuire, Cobden, Yao, Xiao, Jarillo-Herrero, Xu et al. — "Layer-dependent ferromagnetism in a van der Waals crystal down to the monolayer limit," *Nature* 546, 270–273 (2017-06-08, DOI 10.1038/nature22391): using magneto-optical Kerr effect (MOKE) microscopy on chromium triiodide (CrI3), the team showed that the monolayer is an Ising ferromagnet with out-of-plane spin orientation and a Curie temperature of about 45 K, only slightly below the 61 K of the bulk crystal, consistent with weak interlayer coupling; the bilayer CrI3 shows suppressed magnetization with metamagnetic behavior (interlayer antiferromagnetic alignment), while the trilayer restores the bulk interlayer ferromagnetism. The work was a collaboration between the University of Washington (Xiaodong Xu), MIT (Pablo Jarillo-Herrero) and Oak Ridge National Laboratory (Michael A. McGuire, bulk CrI3 crystals).
- Gong et al. (Xiang Zhang group) — "Discovery of intrinsic ferromagnetism in two-dimensional van der Waals crystals," *Nature* 546, 265–269 (2017, DOI 10.1038/nature22060): scanning magneto-optical Kerr microscopy revealed intrinsic long-range ferromagnetic order in atomic layers of Cr2Ge2Te6 (CGT), a magnetically soft 2D vdW ferromagnetic insulator whose ferromagnetic–paramagnetic transition temperature can be tuned by a small field below 0.3 T.

Together the two papers established the new field of "two-dimensional vdW magnets": magnetism no longer requires a three-dimensional bulk skeleton but can exist and be switched in a monolayer and in layer-number-tunable heterostructures. The family later extended to itinerant ferromagnetism in Fe3GeTe2 (FGT; Fei, Huang, Xu et al., *Nature Materials* 2018, 17, 778–782, a monolayer itinerant ferromagnet with strong perpendicular anisotropy).

## Open Problem

The open scientific question recorded here is: after easy-axis magnetic anisotropy overcomes Mermin-Wagner thermal fluctuations, what is the microscopic origin of intrinsic magnetic order in 2D vdW crystals? Can the layer-dependent phase diagram of CrI3 — monolayer ferromagnet, bilayer antiferromagnet, trilayer ferromagnet — be quantitatively explained by a unified anisotropy-and-interlayer-coupling model? Where lies the boundary between the local-spin mechanism of CrI3/CGT and the itinerant mechanism of FGT?

The `Topic.lean` in this repository is a placeholder stub kept only to align with the series layout: `candidateStatement : Prop := True`, `theorem candidate : candidateStatement := by sorry`. Here `sorry` marks an absent proof object, not an unfinished proof; the open physics question itself is not formalized as a decidable proposition here.

## Expected Contribution

- Provides a traceable factual timeline from the Mermin-Wagner restriction, through the 2017 CrI3 and CGT *Nature* first demonstrations of intrinsic 2D ferromagnetism, to the FGT itinerant extension, as a source base for condensed-matter candidate assessment.
- Records the key physical quantities: CrI3 monolayer Tc ~45 K (bulk 61 K), out-of-plane Ising anisotropy, bilayer antiferromagnet/metamagnetic, trilayer restored ferromagnetism; CGT Tc tunable below 0.3 T; FGT monolayer itinerant ferromagnetism.
- Records the key authors and institutions (UW Xu, MIT Jarillo-Herrero, ORNL McGuire, Xiang Zhang group), giving a structured reference for comparing other condensed-matter candidates.
- Notes the value of this system for 2D spintronics, atom-scale magnetic memory, gate/electric-field control of magnetism, and vdW-interface physics.

## Limitations and Risks

- "Potential laureate" is a selection judgment based on public visibility, milestone papers and field influence; it is not a prediction of the Nobel Physics Prize outcome. The microscopic mechanism remains open, and selection is subject to committee preference and timing.
- Curie temperatures, fields and layer-number values are taken from the original abstracts and public institutional sources; consult the original *Nature* / *Nature Materials* papers when citing, and note device-to-device scatter.
- This repository organizes public material; it is not an independent experimental replication or theoretical conclusion and does not represent original research; no unverified prize is attributed to this direction.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof.

## Key References

- Huang, Clark, Navarro-Moratalla, Klein, Cheng, Seyler, Zhong, Schmidgall, McGuire, Cobden, Yao, Xiao, Jarillo-Herrero, Xu — Layer-dependent ferromagnetism in a van der Waals crystal down to the monolayer limit, *Nature* 546, 270–273 (2017) (CrI3 monolayer Ising ferromagnet Tc~45 K, bilayer antiferromagnet/metamagnetic, trilayer restored, MOKE; DOI 10.1038/nature22391): https://www.nature.com/articles/nature22391
- University of Washington News — Scientists discover a 2-D magnet (the Xu and Jarillo-Herrero team reports intrinsic magnetism in monolayer CrI3; McGuire previously characterized bulk CrI3): https://www.washington.edu/news/2017/06/07/scientists-discover-a-2-d-magnet/
- Gong et al. (Xiang Zhang group) — Discovery of intrinsic ferromagnetism in two-dimensional van der Waals crystals, *Nature* 546, 265–269 (2017) (CGT intrinsic ferromagnetic insulator, scanning MOKE, Tc tunable below 0.3 T; DOI 10.1038/nature22060, PDF): https://xlab.hku.hk/pdf/10.1038_nature22060.pdf
- OSTI.GOV record — Layer-dependent ferromagnetism in a van der Waals crystal down to the monolayer limit (Mermin-Wagner background, anisotropy lifting the restriction, CrI3 45 K/61 K abstract): https://www.osti.gov/pages/biblio/1376527-layer-dependent-ferromagnetism-van-der-waals-crystal-down-monolayer-limit
- arXiv review — Two dimensional magnets: forgotten history and recent progress towards spintronic applications (2017 Gong CGT and Huang CrI3 side by side; bilayer antiferromagnet/trilayer restored; FGT route): https://arxiv.org/pdf/2406.13206v1.pdf

## Repository Structure

- `README.md`: Chinese summary (this file's counterpart).
- `README.en.md`: English summary, aligned section by section with the Chinese version.
- `Topic.lean`: Lean 4 placeholder stub, namespace NobelDaily; the open physics question is not formalized as a decidable proposition, and the proof target is marked with sorry (no proof object).
- `lakefile.toml`: Lake build configuration, library name `NobelDaily`.
- `lean-toolchain`: locked Lean toolchain version (leanprover/lean4:v4.37.0-rc1).
- `.gitignore`: ignores Lean build artifacts.
- `CHANGELOG.md`: bilingual version history.

## License

Code and documentation in this repository are released under the Apache-2.0 license; copyright remains with the original authors, journals and rights holders.

### Honesty Note

"Potential laureate" is a selection judgment based on public visibility and influence; it **is not a prize prediction and does not represent original research**. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof, and the open physics question itself is not formalized as a decidable proposition here.
