# Changelog / 变更日志

All notable changes to this repository are documented here.
本仓库的所有重要变更均记录于此。

## 0.1.0 — 2026-12-08 (Asia/Shanghai)

### Added / 新增

- Initial candidate-topic repository for CFTR chloride-channel physiology and
  mutation-specific corrector/potentiator precision therapy for cystic fibrosis.
  初始课题仓库：CFTR 氯离子通道生理学与囊性纤维化突变特异性校正剂/增效剂精准治疗。
- Bilingual README (`README.md`, `README.en.md`) with aligned sections.
  中英双语 README，章节逐条对齐。
- Lean 4 open-problem stub `Topic.lean` under namespace `NobelDaily` (`sorry` open goal, not a proved result).
  Lean 4 开放命题 stub `Topic.lean`，命名空间 `NobelDaily`（`sorry` 为开放目标，非已证结论）。
- Lake project configuration, `lean-toolchain`, `.gitignore`.
  Lake 项目配置、`lean-toolchain`、`.gitignore`。

### Notes / 说明

- Topic selection reflects public prominence and impact; it is not a Nobel prediction and does not represent original research.
  选题基于公开热度与影响力，不构成获奖预测，不代表原创科研成果。
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass.
  云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。
