# Repository Guidelines

## Project Structure & Module Organization

GNU Make is primarily C99. Core implementation and public interfaces live in
`src/`; platform-specific code is under `src/w32/` and the VMS sources are
alongside the portable sources. `lib/` and `gl/` provide portability support.
The manual and man page are in `doc/`, translations in `po/`, and regression
tests in `tests/scripts/`, grouped by behavior such as `functions/`,
`features/`, `options/`, and `variables/`. Build metadata is rooted in
`configure.ac` and `Makefile.am`.

## Build, Test, and Development Commands

From a Git checkout, bootstrap before configuring (it requires Autoconf,
Automake, gettext, Texinfo, GCC, GNU Make, and Perl):

```sh
./bootstrap
./configure
make -j"$(nproc)"          # build the make executable
make check                 # run the regression suite
make check-alt-config      # exercise alternate configure combinations
```

Use an in-tree build for Git sources; VPATH builds are unsupported there. If
your host make cannot build the project, run `sh build.sh` after `configure`.
Run an individual suite against the local binary with
`(cd tests && ./run_make_tests -make ../make)`; failed-test artifacts are left
under `tests/work/`.

## Coding Style & Naming Conventions

Follow the GNU Coding Standards and the style of the surrounding code. Use
spaces only—never tabs—in source files; preserve existing indentation and
wrapping rather than applying a bulk formatter. The codebase permits ISO C99,
but remains conservative for bootstrap portability. Use lowercase C file
names and place focused tests in the behavior-appropriate `tests/scripts/`
subdirectory, using existing tests as templates. Retain the standard FSF
copyright and license header in new source files.

## Testing Guidelines

Every behavioral change should add or update a Perl-driven regression test.
Run `make check` after building; Perl and GNU `diff` are expected by the test
suite. Keep tests deterministic and do not run suites concurrently: they share
their work area. For memory-sensitive changes, use the documented Valgrind
mode: `(cd tests && ./run_make_tests -make ../make -memcheck)`.

## Commit & Patch Guidelines

Use standard ChangeLog-style commit messages, e.g.
`* src/file.c (function_name): Explain the change.` Keep lines at 70 columns
where practical (72 maximum), since release tooling formats them as ChangeLog
entries. Include the Savannah issue identifier when applicable. Inspect
`git status` and `git diff`, describe the user-visible or portability impact,
and state validation in the patch or review. Submit patches through Savannah
or `bug-make@gnu.org`; non-trivial changes require FSF copyright paperwork.
Do not force-push shared `master` history.
