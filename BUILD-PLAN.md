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
- **Compiled files** of whatever depends on SERIES are kept apart by the switch,
  automatically.
- **No system file named `series`,** so the library can be in Quicklisp beside
  the classic.
- **SERIES's own tests** come with this library as they are, with more in the
  same style, to show that it conforms to the original interface.
  cl-power-series ports them to cl-falsify for its kernel. Colin settled this
  split on 2026-12-31.
- **generalized-reference** changes to ask for the class `foundation-series`,
  so the kernel's series can be standard objects.

## M1. The package

### F1.1 System and package

- Define the system `cl-modern-series`, which depends on
  `cl-power-series/kernel` only.
- Define the package from the kernel's own symbols, with the nickname
  `modern-series`. It uses `common-lisp`, as the classic package does.
- Make the internal names from `series-kernel/compatibility` present and
  unexported, `foundation-series` among them.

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

### F2.2 Compiled files kept apart

- Find out whether a system depends on `series`, by every way that a system
  definition can name it, visiting each system once.
- Give those systems a folder of their own for compiled files and bundles, by
  methods on ASDF's `output-files`.
- Compile them again when this library changes, by a method on `input-files`.
- Test with images of both kinds in turn on one cache, and count what is
  compiled.
- Measure the time it adds to a load that compiles nothing.
- Document the limits: undeclared uses, finished programs, files loaded
  without ASDF, and folders that can't be written to.

### F2.3 The guard

- Signal our own error when ASDF's current plan already has the classic in it,
  before any of the classic is loaded.
- Test the switch in `:depends-on`, where it is too late, and in
  `:defsystem-depends-on`, where it works.

### F2.4 Tests of the switch

- Test it after the classic, before a system that depends on `series`, and
  before one that asks for version 2.2.11.
- Record on each Lisp what happens when the classic's files are loaded by
  hand, and which warnings it gives.
- Try a guard against that on LispWorks, where it removes our package without
  an error: `hcl:*packages-for-warn-on-redefinition*` for our packages, set by
  the switch, and `hcl:*handle-existing-defpackage*`, as advice to applications.
- Try package locks for the same purpose on the Lisps that have them.
- Keep a guard only if it stops the classic and lets this library be loaded
  again.

### F2.5 SERIES's own suite

- Bring in the original test file unchanged, on the small harness that it
  contains, with M.I.T.'s notice in the file and beside `LICENSE`.
- Run its 567 tests through the switch on every Lisp in CI, and the same file on
  the classic for comparison.
- Record a cause for each test that fails with either library.
- Report tests 389 to 405 apart. They call internal functions, so they show that
  old code works here and say nothing about the interface.

### F2.6 More tests in the same style

- Write them for the original's harness, in a file of their own, numbered after
  the original's. Each has a form and its expected values, and runs both
  optimized and not.
- Run each on the classic first. What the classic answers is what the test
  expects, so the tests describe the original's behaviour. Where the classic
  contradicts its own manual, record it and put it to Colin.
- Cover the 12 exported names that no original test uses: `collect-ignore`,
  `collect-product`, `collect-stream`, `scan-stream`, `gather-next`,
  `gather-result`, `gatherlet`, `fgather-result`, `fgatherlet`,
  `*series-expression-cache*`, `*last-series-loop*` and `*last-series-error*`.
- Then the 8 that only one or two tests use: `collect-hash`, `collect-plist`,
  `scan-hash`, `scan-symbols`, `series-element-type`, `indefinite-extent`,
  `to-alter` and `*suppress-series-warnings*`.
- Then every other exported name, with each of its documented arguments.
- Turn every example in the original's manual into a test, about 90 of them, if
  no test has it yet. The file keeps M.I.T.'s notice, because the examples come
  from the manual.
- Keep a table from each of the 84 exported names, the readers `#Z` and `#M`,
  and the `install` options to its tests. A test checks that none is missing.

*Done when* that table has no gap, and every test gives the same result on the
classic and through the switch in SBCL.

## M3. Libraries that use SERIES

### F3.1 The three in Quicklisp

- Run the tests of generalized-reference on the classic and with the switch.
  It now tells a series by its being a structure. Before M6 of cl-power-series
  it is changed to ask for the class `foundation-series`.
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
