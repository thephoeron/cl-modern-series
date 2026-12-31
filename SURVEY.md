# Novelty survey: CL-MODERN-SERIES

Date: 2026-12-31, revised twice the same day · Written with the on-demand pitch, [PITCH.md](PITCH.md)
Author: Claude (generated on request) · Orchestrator: "the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com>

## Summary

This is a short **metadata survey**. It reuses the searches for the survey of [cl-power-series](https://github.com/thephoeron/cl-power-series) of the same day and adds the questions that only a replacement raises.

**Verdict: no replacement for SERIES was found,** maintained or not. What exists are copies of the original.

## Candidates

| Candidate | Where | What it is | Overlap |
|---|---|---|---|
| SERIES 2.2.11 | Quicklisp, release series-20131111-git, from SourceForge; M.I.T.'s own notice | The original. Last code change in 2013 | What this library can stand in for |
| rtoy/cl-series | GitHub, last commit March 2020 | The same source, with a licence file, a README and a system definition for current ASDF | None beyond the original |
| tokenrove/series | GitHub, last commit November 2013 | The same source | None beyond the original |
| Taps | Mentioned on SERIES's CLiki page | Extra functions for SERIES | An addition, not a replacement. Not read |
| Older copies | GitHub, mostly inside MCL | Earlier versions | None |

Transducer and generator libraries in the dists serve similar ends with their own interfaces, and none takes SERIES's names, as far as their names and descriptions show.

## Who uses SERIES in Quicklisp

By the system list of 2026-12-26: folio2 (three of its systems), generalized-reference and periods-series. I searched their release archives, checked against the index's MD5. generalized-reference and periods-series use exported names only. folio2 also imports the internal class `foundation-series`, and one of its files is written inside the package `series`. An earlier version of this survey missed both. generalized-reference also relies on series being structures. generalized-reference uses the whole package, and so does periods-series, so new exports could collide with their names.

## Quicklisp and names

- **Build code:** the table of system files stops with an error when a name comes twice (`asdf-systems-table` in `dist-cache.lisp`). Read in the public copy, whose last commit is of October 2021.
- **Current dist:** no name of a system file appears in two projects.
- **What this means here:** `cl-modern-series.asd` clashes with nothing in the dist, so this library can be there beside SERIES.
- **Precedent for moving a project to a new repository,** which this plan no longer needs: Screamer, issue 2455, December 2024 to November 2026.

## Name

`cl-modern-series` and `modern-series`: no system of either name in the lists of Quicklisp (2026-12-26) or Ultralisp (20261231012000), and no hit in GitHub's code search. The search for repositories failed (HTTP 502), so a repository of that name isn't ruled out.
