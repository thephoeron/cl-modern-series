# CL-MODERN-SERIES

A planned "drop-in replacement" for SERIES, Richard Waters's Common Lisp
library of series expressions. It gives the interface of SERIES 2.2.11 to the
modernized kernel in
[cl-power-series](https://github.com/thephoeron/cl-power-series). It loads
beside the classic SERIES, and takes over its name only where an application
asks for that.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code. It needs version 0.1.0 of
cl-power-series first.

- [PITCH.md](PITCH.md): the approved pitch, with the design, the trials, the
  premises checked, and the sources.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan as milestones,
  features and tasks.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only).

## How it is to work

There are two systems:

- **`cl-modern-series`** defines the package `cl-modern-series`, nicknamed
  `modern-series`. It touches nothing that is named `series`.
- **`cl-modern-series/series`** is the switch. It gives that package the
  nickname `series` as well, and tells ASDF that the system `series` is
  already loaded. ASDF then compiles whatever depends on SERIES again, into
  files of its own.

**To move an application** without editing the libraries it uses: load
`cl-modern-series/series` before anything else, or name it in the
application's `:defsystem-depends-on`. In `:depends-on` it comes too late, and
an error says so.

**To move a library:** depend on `cl-modern-series`, and write
`modern-series:` where the code says `series:`. It then works beside the
classic and with the switch alike. A library should never load the switch,
because that decides for the whole image.

## Both libraries in one Lisp image

These are results of a trial with the real SERIES 2.2.11 and a stand-in for
this library, in LispWorks 8.1.2 on Windows, and on Linux in SBCL 2.7.0, CCL
1.14, ECL 21.2.1, CMUCL 21f, CLISP 2.49.93+, ABCL 1.10.0 and Clasp 3.0.1-432.
Allegro is pending.

| What is loaded, in this order | Result |
|---|---|
| Classic, then `cl-modern-series` | Both work, each under its own name |
| `cl-modern-series`, then classic | Both work, each under its own name |
| Classic, then the switch | The switch stops with an error, and the classic goes on working |
| The switch, then anything that asks for the system `series` | It gets this library, and the classic isn't loaded |
| The switch, then the classic's files by hand | Undefined. **Don't do this:** see below |

The results were the same on all eight, except that the classic doesn't
compile on Clasp at all.

**Never load the classic's files by hand after the switch.** That goes round
ASDF. On LispWorks nothing stops it, and the package `cl-modern-series` is gone
afterwards: the name `series` belongs to the classic, and code that names
`cl-modern-series` can no longer be read. ECL overwrites this library's
functions with the classic's, without an error or a warning. SBCL, CCL and
CMUCL stop at the classic's package file, but loading its compiled code file
after that overwrites the functions too. CLISP stops, and takes the nicknames
away from this package. ABCL and Clasp change the package before they stop.

**Compiled files are kept apart.** Code that was compiled with one SERIES can't
be used with the other. So the switch gives everything that depends on SERIES
a second folder for its compiled files. Each set is compiled once, and images
with and without the switch can share one ASDF cache. This doesn't cover a
system that uses SERIES without declaring it, files loaded without ASDF, or a
finished executable or image, which has to be deleted before it is made again
with the other SERIES. The trial of this was on the same eight Lisps.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> proposed the
library, named it, chose the opt-in nickname, approved the pitch, and
orchestrates and maintains the project.

## License

MIT. See [LICENSE](LICENSE). The test suite of SERIES, which is to be included
here with more tests in its style, keeps its own notice from the Massachusetts
Institute of Technology. That notice comes into the repository together with
the suite.
