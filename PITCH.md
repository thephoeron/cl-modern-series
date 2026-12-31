# Pitch: CL-MODERN-SERIES — a "drop-in replacement" for SERIES that can sit beside it, on the modernized kernel

Date: 2026-12-31, revised the same day · Status: **approved by Colin on 2026-12-31, with his name for it and with the nickname `series` as an opt-in; pitch only, no code yet; survey done: no maintained replacement for SERIES was found; its own small library, not a fold-in**
Author: Claude (generated on request) · Orchestrator: "the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com>

## In short

- **What:** SERIES's interface on the modernized kernel, as the package `cl-modern-series`, nicknamed `modern-series`. It loads beside the classic SERIES.
- **The switch:** a second system, `cl-modern-series/series`, gives the package the nickname `series` and tells ASDF that the system `series` is already there. An application loads it first, and all its old code runs on the new library without an edit.
- **In Quicklisp beside the classic:** it defines no system file named `series`, so nothing has to be removed, and people can move in their own time.
- **It works in a trial:** through the switch, all 567 of SERIES's own tests pass in SBCL, and the 477 loops they generate are the same as the original's. The switch and both load orders were tried on seven Lisps.

## How this idea was chosen

It was part of CL-POWER-SERIES. When Colin approved that pitch he asked for the replacement to be a library of its own. The first version of this pitch had a real system named `series`, which couldn't enter Quicklisp before the classic left. Colin preferred one that can be added beside the classic, so that the community can migrate without pressure and nobody's code is overwritten. He named it, and asked that the documents say plainly what happens when both are in one image. Between two designs for the nickname he chose the opt-in one.

## The design

### 1. Two systems

| System | What it does | Who loads it |
|---|---|---|
| `cl-modern-series` | Defines the package, from `cl-power-series/kernel`. Touches nothing named `series` | Libraries and applications |
| `cl-modern-series/series` | Adds the nickname `series` to the package, and registers the system `series` with ASDF | Applications only, before anything that uses SERIES |

No algebra is loaded by either.

**A library must not depend on the second system.** It decides for the whole image, and that decision belongs to whoever builds the image.

### 2. The package

- **Exports:** the names that SERIES 2.2.11 exports, and only those. Each is the kernel's own symbol. The kernel's new names, such as `feedback`, are reached through `series-kernel`. Otherwise old code that uses the whole package could meet new names that collide with its own.
- **Internal names:** the ones from `series-kernel/compatibility`, so that `series::install` works after the switch. The trial needed 22, most of them only for SERIES's own tests.
- **The visible difference:** a symbol's home is `series-kernel`, so it prints as `series-kernel:scan`.

### 3. The switch

Loading `cl-modern-series/series` does three things:

1. **It checks.** If a package `series` exists and isn't ours, it signals an error that says to start a new image. It changes nothing.
2. **It adds the nickname** with `rename-package`, giving the package its own name again and one nickname more. The standard doesn't say outright that a package may be renamed to the name it has. It worked on all seven Lisps.
3. **It registers the system** `series` as immutable, at version 2.2.11, so that neither ASDF nor Quicklisp loads the classic afterwards.

The third step has to be exactly that. In the trial, registering the system as merely preloaded didn't help: Quicklisp loaded the classic all the same. Without a version, a system that asks for `series` 2.2.11 or later stopped.

## Both libraries in one image

I loaded the real SERIES 2.2.11 and a stand-in for this library on seven Lisps, each case in a new image: SBCL 2.7.0, CCL 1.14, ECL 21.2.1, CMUCL 21f, CLISP 2.49.93+, ABCL 1.10.0 and Clasp 3.0.1-432, all on Linux.

| Case | What happens |
|---|---|
| Classic first, then `cl-modern-series` | Both work, each under its own name |
| `cl-modern-series` first, then classic | Both work, each under its own name |
| Classic first, then the switch | The switch stops with its own error. The classic goes on working |
| The switch first, then something that asks for the system `series` | It gets this library. The classic is never loaded |
| The switch first, then the classic's files loaded by hand | Depends on the Lisp, as below. Don't do this |

The first four came out the same on every Lisp, with one exception that has nothing to do with this library: the classic doesn't compile on Clasp, so there "both work" holds for ours alone.

**The last case,** where someone loads the classic's two files directly and so goes round ASDF:

| Lisp | The classic's package file | Then its code file |
|---|---|---|
| SBCL, CCL, CMUCL | Stops: `SERIES` is a nickname of our package | Source: stops. Compiled earlier: **overwrites our functions without a word** |
| ECL | **Goes through, and changes our package** | **Overwrites our functions without a word** |
| CLISP | Stops, but **takes both nicknames from our package** first | Stops |
| ABCL | **Goes through, and changes our package** | Stops |
| Clasp | **Goes through, and changes our package** | Stops, as it does without us |

The standard leaves this open: when a package definition is at variance with the existing package, the consequences are undefined, and a Lisp may change the package. So this library can't prevent it, and the documentation says not to do it. The opposite case is settled: a nickname that already names another package must signal an error, and it did on all seven.

### Compiled files

This is the trap that people will meet. A library compiled against one SERIES and loaded with the other stops as soon as it needs an internal function, and ASDF doesn't compile it again by itself. In SBCL:

| Compiled against | Then used with | Result |
|---|---|---|
| Classic | The switch | "The function CL-MODERN-SERIES::DO-NEXT-IN is undefined" |
| The switch | Classic | An error about the missing package `SERIES-KERNEL` |
| Either | The same | Works |

Compiling the library again cures it. But two applications on one machine that share Quicklisp's libraries, one with the switch and one without, would undo each other's work each time. So M2 settles how the switch keeps its compiled files apart. My proposal is a folder of its own in ASDF's cache for an image that has the switch, offered as a documented setting and never turned on silently.

## How people migrate

**An application,** without touching the libraries it uses:

1. Load `cl-modern-series/series` before anything else.
2. Compile everything that uses SERIES once more.

**A library,** when its author is ready:

1. Change `series` to `cl-modern-series` in the system definition.
2. Change `series:` to `modern-series:` in the code, or give the package a local nickname.

Until step 2, a library that says `series:` works only in images that have the switch. After both steps it works beside the classic and with the switch alike. So libraries can move one at a time, and an image can hold migrated and unmigrated ones together.

## The alternative for the nickname

**A permanent nickname** in the main package was the other design. A library would migrate by editing its system definition only. But the trial shows the price. Classic first, then ours: every Lisp stopped with an error. Ours first, then any library that still depends on the classic: SBCL, CCL, CMUCL, CLISP, ABCL and Clasp stopped, and **on ECL the classic replaced our functions without an error or a warning.** So one library that hasn't migrated would block every one that has. Colin chose the opt-in design.

The two differ in one line of the package definition and in the second system, so going from the opt-in design to the permanent one later is easy. The other direction would break code.

## Getting into Quicklisp

- **Nothing stands in the way of the name.** Quicklisp's build code compares the names of system files. This library's file is `cl-modern-series.asd`, and no project in the dist of 2026-12-26 has it.
- **CL-POWER-SERIES goes first,** since this library needs its kernel.
- **It can be called a "drop-in replacement"** in the description, in quotation marks, with the switch named in the same sentence.
- **The classic stays** as long as anyone wants it. Whether it is ever retired is for its maintainer and Quicklisp's to decide, and this plan doesn't need it.

## Out of scope

- Any change to what SERIES does. New features belong in the kernel.
- The manual, which lives with the kernel. This repository links to it.
- Asking for the classic to be removed.

## Who benefits

- People with code on SERIES: a maintained library, and series that are read by index quickly.
- generalized-reference, Colin's own library, among them.
- CL-POWER-SERIES: a wide test of its kernel by code that wasn't written for it.

## Portability

LispWorks, current Allegro, and the seven in CI: SBCL, CCL, ECL, ABCL, Clasp, CLISP and CMUCL. Only SBCL has to pass. The code here is portable Common Lisp and ASDF. What works on each Lisp depends on the kernel.

The trial also met two faults of the classic: it doesn't compile on Clasp, for the reason that the pitch of CL-POWER-SERIES guessed, and a four-line program that uses it didn't compile on ABCL.

## Tests

- **SERIES's own suite,** all 567 tests, through the switch, with the loops compared to the original's.
- **Both load orders** and the switch, each case in an image of its own, on every Lisp in CI.
- **The three libraries** that depend on SERIES in Quicklisp, on the classic and with the switch, with the same results expected.
- **Exports:** exactly those of 2.2.11, no more and no fewer.
- **Compiled files:** the trap above, and whatever M2 settles for it.

SERIES's suite comes with M.I.T.'s notice, which stays on it. The rest uses cl-falsify.

**Benchmark:** the speed comparison with the original is the kernel's, and this repository points to it. What is measured here is loading time.

## Licence

MIT for what is written here. SERIES's test file keeps M.I.T.'s own notice, in the file and beside `LICENSE`.

## Premises checked

| Premise | From | Result |
|---|---|---|
| Quicklisp can hold this library beside the classic | Colin | Verified: its build code compares names of system files, and these differ |
| It needs time for the community to migrate, without overwriting anything | Colin | Agreed, and it decided the design. With a permanent nickname, ECL would have let the classic overwrite this library |
| Package nicknames alone make it a drop-in replacement | Colin, implied | Partly: code that depends on the system `series` still loads the classic, unless ASDF is told otherwise. That is the switch's third step |
| Registering `series` as preloaded is enough | Claude, earlier in the chat | Corrected: it has to be immutable, with a version |
| Nothing is overwritten when both meet | Claude, earlier in the chat, from SBCL | Corrected: ECL overwrites, and so do SBCL, CCL and CMUCL when the classic's compiled code file is loaded by hand |
| The original has to leave Quicklisp | Claude, in the first version | Corrected: only for a system that is itself named `series` |

## Implementation plan

The implementation plan is in [BUILD-PLAN.md](BUILD-PLAN.md), as milestones, the features in each and the tasks in each feature. It starts after cl-power-series 0.1.0, and each milestone waits for the maintainer's approval.

## Settled on 2026-12-31

1. **Name.** `cl-modern-series`, with the package nickname `modern-series`. Colin's choice.
2. **The nickname `series`.** Opt-in, through the second system. Colin's choice.
3. **Exports.** Exactly those of SERIES 2.2.11.
4. **If the classic is already loaded,** the switch signals an error.

## Alternatives considered

1. **An opt-in switch in a second system:** this pitch.
2. **A permanent nickname:** described above.
3. **A library with a real system named `series`:** the first version of this pitch. No switch is needed, but it can enter Quicklisp only when the classic leaves. That has a precedent: Screamer was pointed to a new repository, asked for in December 2024 and released in November 2026.
4. **Offering the changes to the original's maintainer:** the last code change there was in 2013, the change is a rewrite, and the kernel would have to live in that project. It can still be offered.
5. **No replacement:** people change `series` to `series-kernel` in their code. Most code would never move.

## Prior art

No maintained or modernized replacement for SERIES turned up. rtoy/cl-series and tokenrove/series on GitHub hold the same source as the Quicklisp release, last changed in 2013. [SURVEY.md](SURVEY.md) has the details.

## Uncertainties

- **LispWorks and Allegro weren't tried.** A script for the same cases on LispWorks is ready.
- **The trial used stand-ins.** For the load orders, a package with SERIES's exported names and two functions that say who answers. For SERIES's suite and the compiled files, my changed copy of SERIES in SBCL. The kernel isn't written.
- **generalized-reference, folio2 and periods weren't run.** That is step M3.
- **Quicklisp's build code** was read in its public copy, last changed in 2021. I can't tell whether the build uses exactly that today.
- **All runs were on Linux.**

## Sources

- The Common Lisp HyperSpec, `defpackage` and `rename-package`: https://www.lispworks.com/documentation/HyperSpec/Body/m_defpkg.htm and https://www.lispworks.com/documentation/HyperSpec/Body/f_rn_pkg.htm
- Quicklisp's build code, `dist-cache.lisp`: https://github.com/quicklisp/quicklisp-controller
- Quicklisp's blog, "Some problems when adding libraries to Quicklisp": http://blog.quicklisp.org/2015/01/some-problems-when-adding-libraries-to.html
- The request to move Screamer: https://github.com/quicklisp/quicklisp-projects/issues/2455
- SERIES 2.2.11, Quicklisp release series-20131111-git, and its test suite
- The Quicklisp releases of generalized-reference (2026-12-26), folio2 (2019-10-07) and periods (2026-01-01), searched for their uses of SERIES
