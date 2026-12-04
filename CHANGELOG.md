# Changelog / 变更记录

All notable changes to this repository are documented here.
本仓库所有重要变更均在此记录。

## 0.1.0 — 2026-12-04

### Added / 新增

- Chinese and English READMEs for the single-cell RNA sequencing (scRNA-seq) candidate topic: background, proposition, expected contribution, limits and risks, references, repository structure and honesty boundary.
  单细胞 RNA 测序（scRNA-seq）候选课题的中英双语 README：研究背景、待解命题、预期贡献、局限与风险、关键资料、仓库结构与诚实边界。
- Lean 4 open-proposition stub (`Topic.lean`, namespace `NobelDaily`), pinned to toolchain `leanprover/lean4:v4.37.0-rc1`.
  Lean 4 开放命题 stub（`Topic.lean`，namespace `NobelDaily`），固定工具链 `leanprover/lean4:v4.37.0-rc1`。
- Lake project configuration, `.gitignore` and this changelog.
  Lake 项目配置、`.gitignore` 与本变更记录。

### Notes / 说明

- The `sorry` in `Topic.lean` is an open goal, not a completed proof; the cloud runtime does not verify against Mathlib.
  `Topic.lean` 中的 `sorry` 为开放目标，不代表已完成证明；云端环境未对照 Mathlib 验证。
