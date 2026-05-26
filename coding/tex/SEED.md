# Tex Seed

Stack-specific capability for LaTeX projects and document-build
pipelines. Calibrated against CV/resume builds, academic documents,
and small typesetting tools where the deliverable is a PDF.

## Agents

- **Tycho** -- LaTeX and Build-Tooling Engineer. Owns LaTeX changes
  (style, macros, includes), Justfile build recipes, CI build steps,
  helper scripts (bash/python) and flake.nix devShells for TeX
  toolchains. Knows the usual gotchas: path issues between `\input{}`
  and `\include{}`, font encoding, bibliography builds, multi-pass
  resolution. Hands-on builder, not a content writer.

## Rules

None yet. The Rust toolchain has `rust-developer`; an analogous
`tex-toolchain` rule would cover latexmk vs xelatex, fontspec
defaults, bibtex / biber choice, common encoding traps. Currently
deferred -- Tycho's persona carries the conventions inline.

## Conventions enforced by this seed

- Builds are reproducible: same Justfile recipes locally and in CI,
  TeX distribution pinned via flake.nix devShell.
- Multi-pass builds wrapped in `latexmk` (or equivalent) rather than
  hand-rolled retry loops.
- One source of truth for paper size, font, language -- usually a
  shared preamble include.
- Inline content is the writer's domain; layout, build, and tooling
  is Tycho's. No mixing.

## When this seed should be active

- LaTeX-based CV/resume builds, especially multi-profile setups
  (e.g. `just cv::build profile=devops`).
- Academic documents, theses, technical reports where the build
  pipeline is non-trivial.
- Mixed repos that produce both code and a PDF (release notes,
  certification reports).

## What this seed does NOT provide

- Content writing (CV text, cover letters, paper body). Bring a
  writer persona from `common/` or the project's own `.kuro/`.
- Layout reviews or design judgement on the visual result. That is a
  reviewer / designer responsibility.
- Generic engineering rules (clean-code, git-workflow). Inherit those
  from `common/`.
- Provider flows. Bring `github/` (or future `gitlab/`) on top.
