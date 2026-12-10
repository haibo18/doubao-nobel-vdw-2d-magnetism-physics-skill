# Changelog / 变更记录

## 0.1.0 — 2026-12-11 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：二维范德华磁体——CrI₃ 层数依赖铁磁（单层 Ising 铁磁 Tc≈45 K、双层反铁磁、三层恢复）与 Cr₂Ge₂Te₆ 本征二维铁磁绝缘，2017 年两篇同期 Nature 首次实现本征二维铁磁（物理学）。
- README.md（中文摘要）与 README.en.md（英文摘要，章节逐条对齐）。
- Topic.lean：Lean 4 占位 stub，namespace NobelDaily；开放物理问题未形式化为可判定命题，证明目标以 sorry 标记，无证明对象。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- References 节列出可追溯来源：两篇 2017 Nature（CrI₃ nature22391、CGT nature22060）、UW News、OSTI 记录、arXiv 综述。

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明，本开放物理问题本身未在此形式化为可判定命题。
- 二维磁有序的微观机制仍为开放问题；本仓库未为该方向虚构任何未核实奖项。

### Added (English)

- Initial topic repository: two-dimensional van der Waals magnets — layer-dependent ferromagnetism in CrI3 (monolayer Ising ferromagnet Tc~45 K, bilayer antiferromagnet, trilayer restored) and the intrinsic 2D ferromagnetic insulator Cr2Ge2Te6; two back-to-back 2017 Nature papers first demonstrated intrinsic 2D ferromagnetism (Physics).
- README.md (Chinese summary) and README.en.md (English summary, aligned section by section).
- Topic.lean: Lean 4 placeholder stub, namespace NobelDaily; the open physics question is not formalized as a decidable proposition, the proof target is marked with sorry and there is no proof object.
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- References list traceable sources: the two 2017 Nature papers (CrI3 nature22391, CGT nature22060), UW News, the OSTI record, and an arXiv review.

### Notes (English)

- "Potential laureate" is a selection judgment based on public visibility and influence; it is not a prize prediction and does not represent original research.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a completed proof, and the open physics question is not formalized as a decidable proposition here.
- The microscopic mechanism of 2D magnetic order remains an open problem; no unverified prize is attributed to this direction in this repository.
