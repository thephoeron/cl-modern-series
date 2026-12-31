# Pitch: CL-MODERN-SERIES — a "drop-in replacement" for SERIES that can sit beside it, on the modernized kernel

Date: 2026-12-31, revised four times the same day · Status: **approved by Colin on 2026-12-31, with his name for it and with the nickname `series` as an opt-in; pitch only, no code yet; survey done: no maintained replacement for SERIES was found; its own small library, not a fold-in**
Author: Claude (generated on request) · Orchestrator: "the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com>

## In short

- **What:** SERIES's interface on the modernized kernel, as the package `cl-modern-series`, nicknamed `modern-series`. It loads beside the classic SERIES.
- **The switch:** a second system, `cl-modern-series/series`, gives the package the nickname `series` and tells ASDF that the system `series` is already there. An application loads it first, and all its old code runs on the new library without an edit. ASDF compiles that code again by itself, into files of its own.
- **In Quicklisp beside the classic:** it defines no system file named `series`, so nothing has to be removed, and people can move in their own time.
- **It works in a trial:** through the switch, all 567 of SERIES's own tests pass in SBCL, and the 477 loops they generate are the same as the original's. The switch and both load orders were tried on eight Lisps, LispWorks among them.

## How this idea was chosen

It was part of CL-POWER-SERIES. When Colin approved that pitch he asked for the replacement to be a library of its own. The first version of this pitch had a real system named `series`, which couldn't enter Quicklisp before the classic left. Colin preferred one that can be added beside the classic, so that the community can migrate without pressure and nobody's code is overwritten. He named it, and asked that the documents say plainly what happens when both are in one image. Between two designs for the nickname he chose the opt-in one. He then asked whether the switch could make ASDF compile everything that depends on SERIES again. It can, and that is now part of the design.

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
- **Internal names:** the ones from `series-kernel/compatibility`, so that `series::install` works after the switch. The trial needed 23, most of them only for SERIES's own tests. folio2 needs one, the class `foundation-series`.
- **It uses `common-lisp`,** as the classic package does, because folio2 has a file that is written inside the package `series`.
- **The visible difference:** a symbol's home is `series-kernel`, so it prints as `series-kernel:scan`.

### 3. The switch

Loading `cl-modern-series/series` does five things:

1. **It checks.** If a package `series` exists and isn't ours, it signals an error that says to start a new image. It changes nothing.
2. **It adds the nickname** with `rename-package`, giving the package its own name again and one nickname more. The standard doesn't say outright that a package may be renamed to the name it has. It worked on all eight Lisps.
3. **It registers the system** `series` as immutable, at version 2.2.11, so that neither ASDF nor Quicklisp loads the classic afterwards.
4. **It keeps compiled files apart.** Whatever depends on `series`, directly or through other systems, is compiled into a folder of its own.
5. **It guards against coming too late.** If ASDF's current plan already has the classic in it, the classic isn't loaded, and an error says what to change.

The third step has to be exactly that. In the trial, registering the system as merely preloaded didn't help: Quicklisp loaded the classic all the same. Without a version, a system that asks for `series` 2.2.11 or later stopped.

## Both libraries in one image

The real SERIES 2.2.11 and a stand-in for this library were loaded together on eight Lisps. Colin ran them on LispWorks 8.1.2 for Windows, with my script. I ran them on Linux, in SBCL 2.7.0, CCL 1.14, ECL 21.2.1, CMUCL 21f, CLISP 2.49.93+, ABCL 1.10.0 and Clasp 3.0.1-432. On Linux each case had an image of its own. On LispWorks these cases shared one, and the packages were deleted between them.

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
| LispWorks | **Goes through, and our package is gone.** `SERIES` is then a package of its own | **Goes through.** The classic takes our place |
| CCL, CMUCL | Stops: `SERIES` is a nickname of our package | Source: stops. Compiled earlier: **overwrites our functions without a word** |
| SBCL | The same | The same, but with a warning for each redefinition |
| ECL | **Goes through, and changes our package** | **Overwrites our functions without a word** |
| CLISP | Stops, but **takes both nicknames from our package** first | Stops |
| ABCL | **Goes through, and changes our package** | Stops |
| Clasp | **Goes through, and changes our package** | Stops, as it does without us |

The standard leaves this open: when a package definition is at variance with the existing package, the consequences are undefined, and a Lisp may change the package. So the documentation says not to do it. The opposite case is settled: a nickname that already names another package must signal an error, and it did on all eight.

**LispWorks deserves the plainest warning,** because there nothing stops. (Its code file was loaded with the permanent nickname only.) After the switch, loading the classic's package file by hand left no package `CL-MODERN-SERIES` at all. Code that names it can then no longer be read. LispWorks's manual describes this: `defpackage` on an existing package that differs warns, and changes the package to conform, unless `hcl:*handle-existing-defpackage*` says otherwise. The likely course is that it found ours by the nickname and made it the classic's, but I haven't confirmed that. My script hides warnings, so its report doesn't show whether one was given.

**Two guards for LispWorks** come from its manual, and neither has been tried:

- **Setting `hcl:*handle-existing-defpackage*` to signal an error.** It should stop the package file. But it holds for every package in the image, so an application may set it, and the switch shouldn't.
- **Naming our packages in `hcl:*packages-for-warn-on-redefinition*`.** LispWorks then signals an error when their exported names are defined again. It touches only our packages, but it can't stop the package file, and it would have to be lifted while this library itself is loaded.

M2 tries both, and package locks on the Lisps that have them.

### Compiled files

A library compiled against one SERIES can't be used with the other, and ASDF doesn't notice by itself. Without the fourth step, SBCL gives:

| Compiled against | Then used with | Result |
|---|---|---|
| Classic | The switch | "The function CL-MODERN-SERIES::DO-NEXT-IN is undefined" |
| The switch | Classic | An error about the missing package `SERIES-KERNEL` |
| Either | The same | Works |

Forcing ASDF to compile the libraries again at each switch would cure one image and break the next one that uses the classic, because both share one cache. So the switch gives the dependents a second place instead: a folder `cl-modern-series` beside the usual compiled file. Each set is compiled once.

**How.** The switch adds methods to ASDF's own generic functions:

- `output-files`, for compiling and for bundles, moves the files of a system that depends on `series`.
- `input-files`, for compiling, adds the switch's own compiled file. A new version of this library then compiles its dependents again. ASDF wouldn't do that otherwise, because it never looks behind an immutable system.
- `perform` signals the error of the fifth step.

ASDF has no smaller hook for this. Its output translations see a path and not the system that it belongs to, so they could only move everything.

**The trial.** Images with and without the switch took turns on one cache, on the same eight Lisps, with ASDF 3.1.8.8 to 3.3.7.4. LispWorks had 3.3.7, and each image there was new. The dependents were stand-ins that name `series` in nine different ways: plainly, through another system, by version, by feature, weakly, in `:defsystem-depends-on`, in `:in-order-to`, as an uninterned symbol, and through a package-inferred system. All ran right in every image, and each set was compiled once. A tenth system, which has nothing to do with SERIES, was compiled once for both. Bundles stayed apart too. With 118 systems and 590 files, all of which had to be checked, a load that compiles nothing took 0.25 seconds in place of 0.07.

**With real libraries,** in SBCL, on my changed copy of SERIES:

| Library | Compiled apart, once | Result with the switch |
|---|---|---|
| periods-series | Yes | Loads. It has no tests |
| folio2 | Yes | Loads, with the two additions to the package in part 2. All 109 tests of its three systems that use SERIES pass, as on the classic |
| generalized-reference | Yes | 50 of its 54 tests pass. All 54 pass on the classic |

The four failures have nothing to do with compiling. generalized-reference tells a series by its being a structure, and in the changed copy it is a standard object. So generalized-reference is to change and ask for the class `foundation-series`, before the kernel rewrites series objects in M6 of CL-POWER-SERIES. Colin settled that on 2026-12-31. The other way was for the kernel to keep them as structures, on which generic functions can still specialize.

**What it can't do:**

- **It comes too late inside one plan.** An application whose definition lists the switch in `:depends-on` beside a library that uses SERIES gets the error of the fifth step, because ASDF plans the whole load first. Without that step, LispWorks, ECL and Clasp went on with the classic and signalled no error. The switch belongs in `:defsystem-depends-on`, which worked on all eight, or in a load of its own before.
- **Uses that nobody declared.** A system that uses `series` without naming it, or anything that does, keeps one compiled file and breaks as before.
- **Finished programs.** An executable or an image made by ASDF keeps its one place, and ASDF doesn't make it again after a change from one SERIES to the other. Delete it first.
- **Files loaded without ASDF,** and libraries that come compiled in a folder that can't be written to. I didn't try the second.
- **Another library that adds the same methods** to ASDF would replace ours, or be replaced.

## How people migrate

**An application,** without touching the libraries it uses:

1. Load `cl-modern-series/series` before anything else, or name it in the application's `:defsystem-depends-on`. A place in `:depends-on` is too late.
2. Nothing more. What uses SERIES is compiled again the first time.

**A library,** when its author is ready:

1. Change `series` to `cl-modern-series` in the system definition.
2. Change `series:` to `modern-series:` in the code, or give the package a local nickname.

Until step 2, a library that says `series:` works only in images that have the switch. After both steps it works beside the classic and with the switch alike. So libraries can move one at a time, and an image can hold migrated and unmigrated ones together.

## The alternative for the nickname

**A permanent nickname** in the main package was the other design. A library would migrate by editing its system definition only. But the trial shows the price. Classic first, then ours: every Lisp stopped with an error. Ours first, then any library that still depends on the classic: SBCL, CCL, CMUCL, CLISP, ABCL and Clasp stopped, and **on ECL the classic replaced our functions without an error or a warning.** LispWorks stopped too with the classic first. With ours first, the classic's files loaded by hand took our place there; the way through ASDF wasn't run. So one library that hasn't migrated would block every one that has. Colin chose the opt-in design.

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

- **SERIES's own suite,** all 567 tests as they are, through the switch and on the classic.
- **More tests in the same style,** on the suite's own harness, to show that this library conforms to the original interface. The original suite leaves out 12 of the 84 exported names. Each added test runs on the classic first, so it states what the original does.
- **Both load orders** and the switch, each case in an image of its own, on every Lisp in CI.
- **The three libraries** that depend on SERIES in Quicklisp, on the classic and with the switch, with the same results expected.
- **Exports:** exactly those of 2.2.11, no more and no fewer.
- **Compiled files:** images with and without the switch in turn on one cache, with every way to name a dependency, bundles, and a new version of this library.
- **The guard:** the switch in `:depends-on` and in `:defsystem-depends-on`.

SERIES's suite comes with M.I.T.'s notice, which stays on it, and on the added tests where they take examples from the original's manual. The other tests, of load orders, compiled files and the guard, use cl-falsify. CL-POWER-SERIES ports the original suite to cl-falsify, expands it for the kernel, and compares the generated loops.

**Benchmark:** the speed comparison with the original is the kernel's, and this repository points to it. What is measured here is loading time.

## Licence

MIT for what is written here. SERIES's test file keeps M.I.T.'s own notice, in the file and beside `LICENSE`. So do the added tests that take examples from its manual.

## Premises checked

| Premise | From | Result |
|---|---|---|
| Quicklisp can hold this library beside the classic | Colin | Verified: its build code compares names of system files, and these differ |
| It needs time for the community to migrate, without overwriting anything | Colin | Agreed, and it decided the design. With a permanent nickname, ECL would have let the classic overwrite this library |
| Package nicknames alone make it a drop-in replacement | Colin, implied | Partly: code that depends on the system `series` still loads the classic, unless ASDF is told otherwise. That is the switch's third step |
| Registering `series` as preloaded is enough | Claude, earlier in the chat | Corrected: it has to be immutable, with a version |
| Nothing is overwritten when both meet | Claude, earlier in the chat, from SBCL | Corrected: when the classic's files are loaded by hand, LispWorks loses our package, ECL overwrites it, and SBCL, CCL and CMUCL overwrite it if the code file was compiled |
| The switch can make ASDF compile again what depends on SERIES | Colin | Verified on eight Lisps, within the limits above |
| Forcing it is the way to do that | Colin | Partly: a forced compile breaks the next image that uses the classic. Separate files do the same without that |
| The three libraries in Quicklisp use exported names only | Claude, in the survey | Corrected: folio2 also uses an internal class and has a file in the package `series` |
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

- **Allegro wasn't tried.**
- **LispWorks was run once,** on Windows, with stand-ins. SERIES's own suite and the libraries that use it haven't run there with the switch.
- **The trial used stand-ins.** For the load orders, a package with SERIES's exported names and two functions that say who answers. For SERIES's suite and the compiled files, my changed copy of SERIES in SBCL. The kernel isn't written.
- **periods-series was loaded and not tested,** since it has no tests. The tests of folio2 and generalized-reference ran in SBCL only.
- **Quicklisp's build code** was read in its public copy, last changed in 2021. I can't tell whether the build uses exactly that today.
- **Only LispWorks was tried on Windows.** The other runs were on Linux.

## Sources

- The Common Lisp HyperSpec, `defpackage` and `rename-package`: https://www.lispworks.com/documentation/HyperSpec/Body/m_defpkg.htm and https://www.lispworks.com/documentation/HyperSpec/Body/f_rn_pkg.htm
- Quicklisp's build code, `dist-cache.lisp`: https://github.com/quicklisp/quicklisp-controller
- Quicklisp's blog, "Some problems when adding libraries to Quicklisp": http://blog.quicklisp.org/2015/01/some-problems-when-adding-libraries-to.html
- The request to move Screamer: https://github.com/quicklisp/quicklisp-projects/issues/2455
- SERIES 2.2.11, Quicklisp release series-20131111-git, and its test suite
- ASDF's source, read in version 3.3.7
- The LispWorks 8.1 manual, `*handle-existing-defpackage*` and `*packages-for-warn-on-redefinition*`: https://www.lispworks.com/documentation/lw81/lw/lw-hcl-96.htm and https://www.lispworks.com/documentation/lw81/lw/lw-hcl-113.htm
- The Quicklisp releases of generalized-reference (2026-12-26), folio2 (2019-10-07) and periods (2026-01-01), searched for their uses of SERIES and loaded
