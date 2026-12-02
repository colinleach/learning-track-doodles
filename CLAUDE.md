# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal scratchpad for drafting [Exercism](https://exercism.org/) learning tracks (syllabus concepts + concept exercises) before they're ready for PRs to the official `exercism/<language>` repos. It has no official status. Content is mostly Markdown; there is no repo-wide build, lint, or CI.

Each top-level directory is one language (`r/`, `kotlin/`, `scheme/`, `futhark/`, `julia/`, `ocaml/`, `groovy/`, `C/`, `old-kotlin/`), except `docs/` and `randomness/`, which are Quarto write-ups.

## Structure conventions

Files follow Exercism's track layout so they can be copied into a real track repo with little change:

- **Concepts**: `<lang>/concepts/<slug>/` containing `about.md`, `introduction.md`, `links.json`, and `.meta/config.json`. Less mature tracks (`futhark/`, `ocaml/`, `scheme/concepts/`, `old-kotlin/`) keep a single flat `<concept>.md` per concept instead.
- **Concept exercises**: `<lang>/concept-exercises/<slug>/` (R) or `<lang>/exercises/concept/<slug>/` (Kotlin, Scheme), containing:
  - the student stub (e.g. `cheese-club.R`) and test file (e.g. `test_cheese-club.R`)
  - `.docs/` with `introduction.md`, `instructions.md`, `hints.md`
  - `.meta/` with `config.json` (authors, file lists, `forked_from`, blurb), `design.md`, and the reference solution (`exemplar.R`, etc.)
- **`flowchart.md`** in each language directory is a Mermaid graph of the planned concept dependency tree. Edges are labelled with concept slugs, nodes with exercise slugs, and `style ... fill:#0f0` marks merged work. Update it when adding or renaming concepts or exercises.

Many exercises reuse stories from other Exercism tracks (recorded in `forked_from`), so the exercise slugs match exercises in other languages.

## R track (most active)

See `r/README.md`. The R track was originally written for base R only. The Exercism test runner now includes the tidyverse (`purrr`, `stringr`, `readr`, `tibble`, `dplyr`, `lubridate`), and bringing that into the concepts is a known gap.

Tests use `testthat` and `source("./<slug>.R")`, so run them from inside the exercise directory:

```bash
cd r/concept-exercises/<slug>
Rscript -e 'testthat::test_file("test_<slug>.R")'
```

The stub file is meant to fail. To check the exemplar, copy `.meta/exemplar.R` over the stub temporarily, run the tests, then restore the stub.

## Kotlin exercises

Each exercise under `kotlin/exercises/concept/<slug>/` is a standalone Gradle project: run `./gradlew test` from the exercise directory.

## Quarto documents

`randomness/` and `docs/` hold `.qmd` sources with rendered HTML/PDF committed next to them. Re-render with `quarto render <file>.qmd`. The supporting R script is `docs/random_plots.R`.
