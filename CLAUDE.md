# CLAUDE.md — kintsugi

`AGENTS.md` in this repo is the primary instruction file. Read it first;
this file only adds Claude Code notes specific to kintsugi.

## What this repo is

Kintsugi is a research manuscript repo: "joint attention for byte-size
models" — a deterministic protocol as the commitment layer for shared
goals in multi-agent systems, with small locally served models as the
perceptual layer producing canonical uptake restatements, and repair of
broken common ground recorded as a first-class event. The repo holds the
submittable manuscript plus its publication web page.

## Claude Code notes

- The manuscript source is a single file, `manuscript/manuscript.md`
  (pandoc Markdown with citeproc citations); the bibliography is
  `manuscript/references.bib`. This is distinct from `citation.bib` at
  the root, which is the cite-this-paper entry.
- Manuscript builds are driven from `manuscript/Makefile` (tex, pdf, and
  check targets). Per `.ai/memory/current.md`, the tex route is the
  verified one on primo; the pdf route depends on a working LaTeX engine.
- The `RESULTS PENDING` markers in the manuscript are pre-registered
  trial placeholders. Never edit around them or soften them: they are
  resolved by running the trials, and the Makefile check target lists
  them. Submission readiness lives in `SUBMISSION.md`.
- The publication page is an Astro site (`src/pages/index.mdx`, with
  React and Svelte islands and Tailwind) adapted from
  qompassai/pub_template. Its root `package.json` defines the usual
  Astro dev/build/preview scripts; per project memory the site build
  had not yet been verified in this repo, so verify it before claiming
  the page works.
- Citation and deposit metadata (`CITATION.cff`, `.zenodo.json`) are
  part of the deliverable — keep them consistent with the manuscript's
  title and authorship when either changes.
