# CL-MODERN-SERIES build plan

This is the implementation plan for [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

Each milestone starts only after Colin approves it, and is built on a draft
pull request opened at its start. The novelty survey is done; see
[SURVEY.md](SURVEY.md).

## Order

It starts after 0.1.0 of
[cl-power-series](https://github.com/thephoeron/cl-power-series), which
releases the kernel. Each milestone is one version and one pull request.

| Milestone | Version |
|---|---|
| M1, the package | 0.0.1 |
| M2, the switch | 0.0.2 |
| M3, libraries that use SERIES | 0.0.3 |
| M4, documentation | 0.0.4 |
| M5, release | 0.1.0 |

1.0.0 follows once the kernel's interface is frozen.

## What would stop the plan

A difference in M3 that the kernel can't close without giving up its design.
Then the difference is documented, and the words "drop-in replacement" come
out of the description.

## Settled at the approval

- **Name:** `cl-modern-series`, with the package nickname `modern-series`.
- **The nickname `series`** is opt-in, in the system
  `cl-modern-series/series`.
- **Exports:** exactly those of SERIES 2.2.11.
- **If the classic is loaded already,** the switch signals an error.
- **No system file named `series`,** so the library can be in Quicklisp beside
  the classic.

## M1. The package

### F1.1 System and package

- Define the system `cl-modern-series`, which depends on
  `cl-power-series/kernel` only.
- Define the package from the kernel's own symbols, with the nickname
  `modern-series`.
- Make the internal names from `series-kernel/compatibility` present and
  unexported.

### F1.2 Exports

- Test that the exports are those of SERIES 2.2.11, no more and no fewer.
- Test that each is the kernel's own symbol.

### F1.3 Both load orders

- Write the runner that gives each case a Lisp image of its own.
- Test classic first and this library first, with functions from both called
  after each.

### F1.4 Continuous integration

- Run on SBCL, CCL, ECL, ABCL, Clasp, CLISP and CMUCL. Only SBCL has to pass,
  and every result is shown.

## M2. The switch

### F2.1 The system `cl-modern-series/series`

- Check for the classic first, and signal an error of our own class that
  changes nothing.
- Add the nickname with `rename-package`.
- Register the system `series` with ASDF as immutable, at version 2.2.11.
- Make loading it twice harmless.

### F2.2 Tests of the switch

- Test it after the classic, before a system that depends on `series`, and
  before one that asks for version 2.2.11.
- Record on each Lisp what happens when the classic's files are loaded by
  hand.

### F2.3 SERIES's own suite

- Bring in the suite, with M.I.T.'s notice in the file and beside `LICENSE`.
- Run its 567 tests through the switch.
- Compare the loops it generates with the original's.

### F2.4 Compiled files

- Test that a library compiled with the other SERIES stops, and what it says.
- Settle how an image with the switch keeps its compiled files apart. The
  proposal is a folder of its own in ASDF's cache, as a documented setting
  that is never turned on silently.

## M3. Libraries that use SERIES

### F3.1 The three in Quicklisp

- Run the tests of generalized-reference on the classic and with the switch.
- Run those of folio2 the same way.
- Run those of periods the same way.

### F3.2 Differences

- Fix each difference in the kernel, by a pull request there.
- Write down any that stays, with its reason.

## M4. Documentation

### F4.1 Migration

- Write the guide for applications.
- Write the guide for libraries, with a worked example.

### F4.2 Both libraries in one image

- Replace the trial's table in the README with results from the real library.
- Document the errors that people will see, and what to do about each.

### F4.3 Loading time

- Measure the loading time of this library and of the classic, and say how to
  repeat it. Link to the kernel's benchmark for the speed of the loops.

## M5. Release

### F5.1 Review

- Review all of the code, docstrings and tests, and fix what turns up.
- Run everything on LispWorks, and add the result to the README.

### F5.2 Release files

- Write the change log for 0.1.0.
- Draft the request to add the library to Quicklisp, for the maintainer to
  send.
