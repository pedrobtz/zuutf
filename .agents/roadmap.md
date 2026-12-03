# zuutf: roadmap

Status: draft 2026-10-13; re-planned 2026-11-12, after the assurance pass
(#64-#68) and the bug hunt (#70-#75, #77) found work to do before the
submission. Stages 8-10 were added with the fewest pull requests the work
allows, since the account's runners are shared. Implements
[design.md](design.md).
Target: v0.1.0, the first CRAN release.
Tracking: [v0.1.0 (#1)](https://github.com/pedrobtz/zuutf/issues/1), with one sub-issue per
stage; [CRAN-submission (#10)](https://github.com/pedrobtz/zuutf/issues/10).

Where the package stands on 2026-10-13: a `usethis` skeleton (placeholder
`DESCRIPTION`, an empty `src/zuutf.c`, one placeholder test), the
`R-CMD-check`, `coverage` and `pkgdown` workflows, a pkgdown site, and the
adopted design. Nothing of simdutf is vendored and no function exists.

Sizes are relative: **S** is a sitting, **M** a few. A stage is done when
its exit criteria hold in CI on every r-actions leg, not when the code is
written. Sections marked § are in design.md.

## Stages

| Stage | Title | CI | Issue | Pull request | Done |
| --- | --- | --- | --- | --- | --- |
| 0 | [Package identity](#stage-0--package-identity) | – | [#2](https://github.com/pedrobtz/zuutf/issues/2) | [#12](https://github.com/pedrobtz/zuutf/pull/12) | 2026-10-13 |
| 1 | [Vendor simdutf and the Windows go/no-go](#stage-1--vendor-simdutf-and-the-windows-gono-go) | – | [#3](https://github.com/pedrobtz/zuutf/issues/3) | [#14](https://github.com/pedrobtz/zuutf/pull/14) | 2026-10-13 |
| 2 | [Validation, counts and kernel reporting](#stage-2--validation-counts-and-kernel-reporting) | – | [#4](https://github.com/pedrobtz/zuutf/issues/4) | [#15](https://github.com/pedrobtz/zuutf/pull/15), [#16](https://github.com/pedrobtz/zuutf/pull/16) | 2026-10-13 |
| 3 | [Conversion](#stage-3--conversion) | – | [#5](https://github.com/pedrobtz/zuutf/issues/5) | [#17](https://github.com/pedrobtz/zuutf/pull/17) | 2026-10-13 |
| 4 | [Base64](#stage-4--base64) | – | [#6](https://github.com/pedrobtz/zuutf/issues/6) | [#18](https://github.com/pedrobtz/zuutf/pull/18) | 2026-10-13 |
| 5 | [The C table and the consumer fixture](#stage-5--the-c-table-and-the-consumer-fixture) | – | [#7](https://github.com/pedrobtz/zuutf/issues/7) | [#19](https://github.com/pedrobtz/zuutf/pull/19) | 2026-10-13 |
| 6 | [Oracles, hostile input, fuzzing and benchmarks](#stage-6--oracles-hostile-input-fuzzing-and-benchmarks) | – | [#8](https://github.com/pedrobtz/zuutf/issues/8) | [#21](https://github.com/pedrobtz/zuutf/pull/21) | 2026-10-13 |
| 7 | [v0.1.0 readiness](#stage-7--v010-readiness) | – | [#9](https://github.com/pedrobtz/zuutf/issues/9) | [#22](https://github.com/pedrobtz/zuutf/pull/22) | 2026-10-13 |
| 8 | [Assurance and CI economy](#stage-8--assurance-and-ci-economy) | quick | [#78](https://github.com/pedrobtz/zuutf/issues/78) | | |
| 9 | [Fixes from the bug hunt](#stage-9--fixes-from-the-bug-hunt) | full | [#79](https://github.com/pedrobtz/zuutf/issues/79) | | |
| 10 | [Review](#stage-10--review) | full | [#80](https://github.com/pedrobtz/zuutf/issues/80) | | |

## Stage 0 — Package identity

**Issue.** [#2](https://github.com/pedrobtz/zuutf/issues/2), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** The repository says what the package is, carries the family's
`DESCRIPTION` fields and `CLAUDE.md`, and `R CMD check` is green on every
r-actions leg before any simdutf code arrives. Size: S.

**Work.**
- `DESCRIPTION`: real `Title`, `Description` (naming simdutf and what it
  does), `Authors@R` with `cre`/`aut` for the maintainer and `cph` for
  Daniel Lemire and the simdutf contributors, `Depends: R (>= 4.1)`,
  `Language: en-GB`, `SystemRequirements: C++17`, `URL` and `BugReports`,
  `Suggests: testthat (>= 3.0.0), withr` (§3).
- `LICENSE` and `LICENSE.md` for zuutf's MIT; `LICENSE.note` naming
  simdutf's MIT option (§8).
- `.claude/CLAUDE.md` from `templates/package-CLAUDE.md` in
  `pedrobtz/packages` (alignment R8), pointing at design.md as the
  specification and at this roadmap.
- `R/zuutf-package.R` with the package documentation; `README.md` with the
  one-line statement and the installation block; the placeholder test
  replaced by a test that the namespace loads.
- `.Rbuildignore` covers `.agents`, `.claude`, `.github`, `tools`,
  `_pkgdown.yml`, `pkgdown`, `docs`, `cran-comments.md`.
- `R-CMD-check.yaml` stays on `r-cmd-check.yml@v1` with the quick profile on
  pull requests and the full profile on `main` and the `full-ci` label
  (R5); the stage label and the tracking issues of this roadmap exist.

**Exit criteria.**
- `R CMD check --as-cran` passes on every r-actions leg of the full profile
  with no `NOTE` other than "New submission".
- `spelling::spell_check_package()` is clean with `inst/WORDLIST`.
- `DESCRIPTION` carries every field §3 lists, and `Version: 0.0.0.9000`.
- `.claude/CLAUDE.md` exists and links design.md and roadmap.md.

**Design.** §1, §3, §8 (licence), §12.2 (workflow set).

## Stage 1 — Vendor simdutf and the Windows go/no-go

**Issue.** [#3](https://github.com/pedrobtz/zuutf/issues/3), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** simdutf v9.2.1 is in the tree with its manifest, compiles under
CRAN's flags on every leg including Rtools, and the §12.1 question is
answered with numbers. Nothing user-facing exists yet; one internal
function proves the kernels work. Size: M.

**Work.**
- `tools/vendor/manifest.tsv`, `checksums.sha256` and the `fetch`, `apply`
  and `verify` scripts in zucrypt's shape; `src/vendor/simdutf/simdutf.h`,
  `simdutf.cpp`, `simdutf_c.h` from the `v9.2.1` `singleheader.zip`, SHA-256
  as recorded in §8; `inst/COPYRIGHTS` (§8).
- `src/Makevars` and `Makevars.win`: `CXX_STD = CXX17`,
  `PKG_CXXFLAGS = $(CXX_VISIBILITY)`, `PKG_CFLAGS = $(C_VISIBILITY)`,
  `PKG_CPPFLAGS = -Isrc/vendor/simdutf` (§12.2).
- `src/zut_impl.cpp`, the `extern "C"` shim: active kernel name, the list
  of compiled kernels with whether the CPU supports each, and
  `zut_force_kernel()` (§4, D10).
- An internal `.zut_probe(raw)` that validates UTF-8 through the C API, and
  `zuutf_info()` reporting the simdutf version, the kernels compiled in and
  the kernel in use (§5, §12.1).
- Workflows: `vendor.yaml` (`vendor.yml@v1`, running `tools/vendor/verify`),
  `native-checks.yaml` (sanitizers, valgrind, gctorture, rchk, lto, as
  zudedup's), and a `kernel-matrix` job that runs the test suite once per
  kernel the runner supports with `SIMDUTF_FORCE_IMPLEMENTATION` set before
  R starts and asserts `zuutf_info()$kernel` equals it (§10).
- `test-abi.R`: the installed shared object exports `R_init_zuutf` and, on
  Linux with GCC, libstdc++ template instantiations only (§12.2, R3).
- `test-vendor.R`: the installed object references none of `printf`,
  `abort`, `exit`, `stderr` (§8).
- §12.1 **Outcome** and §12.2 measurements (compile time, object size,
  export count on each leg) written into design.md in this pull request.
  If a kernel fails under Rtools, `Makevars.win` carries its
  `SIMDUTF_IMPLEMENTATION_<KERNEL>=0` switch and the outcome says which.

**Exit criteria.**
- `R CMD check --as-cran` passes on every leg, Windows included, with no
  "non-portable flags" or "compilation flags in Makevars" finding.
- `tools/vendor/verify` passes in `vendor.yaml`; the manifest's SHA-256
  matches §8.
- The `kernel-matrix` job is green on `fallback` and `westmere` on every
  x86-64 leg, `haswell` where the runner has AVX2, `icelake` where it has
  AVX-512 VBMI2, and `arm64` on macOS, with the asserted kernel name in
  each log.
- `native-checks.yaml` is green.
- `test-abi.R` and `test-vendor.R` pass on every leg.
- design.md §12.1 has an **Outcome** paragraph and §12.2 has the measured
  numbers for Linux and Windows beside the macOS ones.

**Deviations (2026-10-13).** `PKG_CPPFLAGS` is `-Ivendor/simdutf`, not
`-Isrc/vendor/simdutf`: the compiler runs inside `src/`. It also carries
`-DSIMDUTF_IMPLEMENTATION_FALLBACK=1` (design D16), so the `fallback` kernel
exists on arm64 and the kernel matrix runs it on macOS beside `arm64`.
`src/Makevars` lists `OBJECTS`, and `src/zuutf-win.def` limits the Windows
DLL's exports to `R_init_zuutf`. On Windows `test-vendor.R` allows the four
imports Rtools' statically linked C++ runtime brings (`abort`, `exit`,
`_exit`, `__acrt_iob_func`) and still fails on any other (design §8).

**Design.** §4, §8, §10 (kernel matrix), §12.

## Stage 2 — Validation, counts and kernel reporting

**Issue.** [#4](https://github.com/pedrobtz/zuutf/issues/4), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** `utf_valid()`, `utf_error_at()`, `utf_is_ascii()`, `utf_count()`
and `utf_length_as()` work on character, raw and list-of-raw input in every
encoding §5 names, and errors are classed. Size: S.

**Work.**
- The R layer's shared argument handling: input shapes, encoding-name
  matching, encoding marks and `useBytes`, `NA` and `NULL` elements (§5).
- `src/zut_validate.c`, `zut_count.c`: per-element loops over the C API's
  `validate_*_with_errors`, `count_*` and `*_length_from_*` functions, with
  `R_CheckUserInterrupt()` between elements; UTF-32BE through the byte-swap
  scratch buffer (§6, D13); 1-based offsets in the input's units (§9).
- The condition classes `zuutf_error`, `zuutf_invalid_argument`,
  `zuutf_encoding_error`, `zuutf_internal_error` and their constructors (§9).
- Tests against `validUTF8()` on Markus Kuhn's stress test and on every
  malformed class §6 lists; `utf_count()` against `nchar(type = "chars")`
  on valid input; offsets by hand-built cases; the first `tests/testthat/
  fixtures/MANIFEST.tsv`.
- Reference pages for every function above, with examples.

**Exit criteria.**
- Every function listed in the goal is exported, documented and tested on
  all three input shapes and on every encoding name §5 accepts.
- `utf_valid()` agrees with `validUTF8()` on every fixture and on 10,000
  random byte strings of lengths 0–200.
- `utf_error_at()` returns the offset of the first error on every hand-built
  case, in the input's units, after any BOM.
- All of Stage 1's workflows stay green, kernel matrix included.

**Design.** §5, §6, §9.

## Stage 3 — Conversion

**Issue.** [#5](https://github.com/pedrobtz/zuutf/issues/5), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** `utf_convert()`, `utf_decode()`, `utf_encode()` and
`utf_detect()` convert between every pair §2 lists under all three
`invalid` policies, with BOM handling and encoding detection. Size: M.

**Work.**
- `src/zut_convert.c`: output sized by the C API's length functions and
  allocated once as the R result; `_safe` variants wherever the C API has
  one; the replacement loop over `_with_errors` positions and
  `convert_valid_*` runs, with the maximal-subpart rule for UTF-8 (§6, D8);
  `?` for unrepresentable code points in a Latin-1 target.
- BOM stripping and `"UTF-16"`, `"UTF-32"` and `"auto"` on input; no BOM on
  output (§6).
- `utf_detect()` over the BOM first and `detect_encodings` second, with
  the §6 order (§6).
- `zuutf_nul_error` and `zuutf_size_error` (§9); NUL detection before a
  `CHARSXP` is made.
- Tests: byte-identical to `iconv()` wherever `iconv()` succeeds, on the
  corpus and on random valid input generated from random code points;
  round trips through every pair; the replacement loop against simdutf's
  own `convert_utf16*_to_utf8_with_replacement` on the corpus; WHATWG's
  replacement positions on the UTF-8 stress test; UTF-16 and UTF-32
  fixtures in both byte orders with and without BOM.

**Exit criteria.**
- Every pair of UTF-8, UTF-16LE/BE, UTF-32LE/BE and Latin-1 converts in
  both directions, and the `"error"`, `"replace"` and `"na"` policies each
  have a test per source encoding.
- Conversions match `iconv()` byte for byte on every fixture where
  `iconv()` succeeds, on every leg.
- `utf_decode()` on a sequence containing U+0000 raises `zuutf_nul_error`
  with the right offset under every policy.
- `utf_detect()` returns the BOM's encoding alone when a BOM is present,
  and the §6 order otherwise, on the fixtures.
- Kernel matrix and native checks green.

**Deviations (2026-10-13).** `utf_detect()` runs simdutf's five
validators rather than `detect_encodings`, which never reports a
big-endian candidate (design §6). The "replace" fixtures for the stress
test come from Node's WHATWG `TextDecoder`, and CPython gives the same
bytes. iconv() cannot judge failure on a list of raw vectors, since it
returns a failed element unchanged, so Latin-1 targets are compared on
text Latin-1 can hold (design §10). `zuutf_size_error` is implemented but
not tested, because a test would need a 2 GB input.

**Design.** §5, §6, §9.

## Stage 4 — Base64

**Issue.** [#6](https://github.com/pedrobtz/zuutf/issues/6), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** `base64_encode()` and `base64_decode()` cover both alphabets,
padding, forgiving and strict decoding and line wrapping. Size: S.

**Work.**
- `src/zut_base64.c` over `binary_to_base64`, `binary_to_base64_with_lines`
  and `base64_to_binary_safe`, mapping `url`, `pad` and `forgiving` to the
  `simdutf_base64_options` and last-chunk enums; the whitespace scan for
  strict mode; `zuutf_base64_error` with the offset (§6, §9, D14).
- The WHATWG forgiving-base64 test vectors and RFC 4648 test vectors as
  fixtures; round trips over random raw vectors of every length modulo 4;
  every byte value in every position of a short input.
- Decide §16 Q1 (the `base64_` prefix) and Q4 (`url = NA`) and record them
  in §15 before the functions are exported.

**Exit criteria.**
- Round trip `base64_decode(base64_encode(x))` is identical to `x` for
  10,000 random raw vectors under each alphabet and padding setting.
- Every WHATWG vector decodes or fails as the specification says with
  `forgiving = TRUE`; every strict-mode rejection (whitespace, missing
  padding, non-zero trailing bits) raises `zuutf_base64_error` with the
  offending offset.
- `line_length` output matches `base64enc::base64encode(linewidth = )` with
  `"\n"` separators on the fixtures.
- §15 records the decisions on Q1 and Q4.

**Deviations (2026-10-13).** The WHATWG vectors are web-platform-tests'
`fetch/data-urls/resources/base64.json`, kept as hex TSV
(`tools/fixtures/make-base64-fixtures.py`) so the tests need no JSON
parser. `base64enc::base64encode(linewidth = )` rounds the width down to a
multiple of 4 and returns lines unjoined, so the comparison joins them with
`"\n"` and uses widths that are multiples of 4.

**Design.** §5, §6, §9, §16.

## Stage 5 — The C table and the consumer fixture

**Issue.** [#7](https://github.com/pedrobtz/zuutf/issues/7), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** A consumer package can validate, convert and decode Base64 through
`zuutf_api_v1` without including simdutf's headers, and CI proves it. Size: S.

**Work.**
- `inst/include/zuutf.h`: `zuutf_result`, the `ZUUTF_ERR_*` codes mirrored
  from simdutf's enum with a `static_assert` in `src/` that the values
  match, the `zuutf_api` struct with `struct_size` first,
  `ZUUTF_API_HAS()` and `ZUUTF_DEFINE_API_GET` (§7).
- `src/zut_api.c`: the members, each with an explicit output capacity;
  registration in `R_init_zuutf` with `R_RegisterCCallable()` (§7, §12.2).
- `tools/zuutftest`: a fixture package with `Imports` and `LinkingTo` on
  zuutf and `importFrom(zuutf, zuutf_info)`, calling every member through
  `zuutf_api_get()`, with a frozen copy of the 0.1.0 table whose offsets
  must match the header (§7).
- `consumer.yaml`: installs the fixture with zuutf's source tree off the
  library path (R10.4); `vignette("linking")` showing the `DESCRIPTION`,
  `NAMESPACE` and C side of a consumer.

**Exit criteria.**
- `consumer.yaml` is green on every leg: the fixture builds, loads and
  calls every member with the expected results.
- The frozen-table offset check fails the fixture build when a member is
  reordered (verified once by a deliberate change on a branch, recorded in
  the pull request).
- `inst/include/zuutf.h` compiles standalone under `-Werror` in C99 and
  C++17 with no simdutf or R header included.
- `test-abi.R` still passes: registration adds no exported symbol.

**Deviations (2026-10-13).** The table adds `base64_decoded_max_length`
and gives `base64_encode` a capacity (design §7). The error codes are
checked against simdutf's with `static_assert` in `src/zut_impl.cpp`, the
one C++ file, and the frozen table in `tools/zuutftest` with C11
`_Static_assert`, since the fixture is CI-only. `consumer.yaml` copies the
fixture out of the source tree before installing it, so only the installed
header satisfies its `#include`; zuutf's source tree itself was never on
the library path.

**Design.** §7, §12.2.

## Stage 6 — Oracles, hostile input, fuzzing and benchmarks

**Issue.** [#8](https://github.com/pedrobtz/zuutf/issues/8), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** Every §10 gate exists and every §11 row has a measured number.
Size: M.

**Work.**
- `tools/zuutforacle`: a CI-only fixture with `LinkingTo: zufast` that runs
  zufast's `zuf_utf8_valid()`, `zuf_utf8_count()` and strict Base64 decoder
  against zuutf on every corpus file and on a million random byte strings,
  comparing results, counts and offsets (§10, D12), run by `hardening.yaml`.
- The full corpus with provenance in `MANIFEST.tsv`: `unicode_lipsum`
  samples, Windows-written UTF-16 files, simdutf's own test inputs where
  their licence allows (§10).
- Hostile input: every length 0–200 and around 4096 at each buffer
  boundary, a BOM alone, a NUL in every position, Base64 with every byte
  value in every position (§10).
- libFuzzer targets for `validate`, `convert` and `base64_decode` in
  zucbor's shape, run by `fuzz.yml@v1` from `hardening.yaml`; each target
  trusted once a planted canary has crashed (§10).
- `ZUUTF_SKIP_HEAVY`, `ZUUTF_SLOW_TESTS`, `ZUUTF_TIMING_TESTS` wired as R7
  says; the CRAN suite timed.
- `tools/run-benchmarks` over the §11 table on 256 MB inputs, on every
  kernel the machine supports, with the numbers written into §11 in this
  pull request.

**Exit criteria.**
- `hardening.yaml` is green: the zufast oracle agrees on every corpus file
  and on the random sweep, and every fuzz target runs its canary and its
  clean corpus.
- The CRAN test suite runs in under 15 s on the plain `R CMD check` leg.
- §11 has a measured number in every row, for at least the `fallback`
  kernel and the best kernel of each CI platform, and any missed target is
  recorded rather than lowered.
- `native-checks.yaml`, `kernel-matrix` and `consumer.yaml` stay green.

**Deviations (2026-10-13).** The `unicode_lipsum` samples are fetched at
a pinned commit by `hardening.yaml`, not bundled: that repository has no
licence of its own. The "UTF-16 files written by Windows tools" are
written by Windows PowerShell 5.1 on the Windows oracle leg each run,
rather than committed. simdutf's own tests generate inputs in code, so
nothing of theirs is taken. zufast reports no offset, so the oracle derives
one from its count (design §10). The fuzz targets embed R and fuzz zuutf's
`.Call` glue with simdutf, as zubin's R targets do.

**Design.** §10, §11.

## Stage 7 — v0.1.0 readiness

**Issue.** [#9](https://github.com/pedrobtz/zuutf/issues/9), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**Goal.** Only the submission itself is left. Size: S.

**Work.**
- `Version: 0.1.0` and the matching `NEWS.md` heading listing the §5
  surface and the C table.
- `README.md` with worked examples for validation, UTF-16 decoding and
  Base64; a `vignette("zuutf")` on encodings, error policies and offsets;
  `vignette("linking")` from Stage 5 reviewed.
- `cran-comments.md` listing the r-actions CI legs as test environments
  and the §12.1 outcome.
- The `pkg-cran-review` skill run, every finding resolved;
  `urlchecker::url_check()` and `spelling::spell_check_package()` clean.
- A full-profile r-actions run on the release commit; `pkgdown` site
  rebuilt.

**Exit criteria.**
- `Version: 0.1.0`, `NEWS.md` has a `# zuutf 0.1.0` section, and
  `cran-comments.md` exists.
- `pkg-cran-review` reports no `FAIL` and every `WARN` is resolved or
  explained in `cran-comments.md`.
- `urlchecker::url_check()` and `spelling::spell_check_package()` are clean.
- A full-profile r-actions run is green on the release commit, every
  workflow of §12.2 included.
- Every §14 acceptance criterion holds.

**Deviations (2026-10-13).** The `pkg-cran-review` findings were all
WARNs and are resolved in this stage's pull request: method references in
`Description` (the simdutf papers, by their arXiv DOIs), quotes kept for
software names only, Daniel Lemire as `ctb` and `cph`, and a CRAN
install line in the README. `cran-comments.md` explains the Linux
installed-size INFO and the Windows outcome.

**Design.** §13, §14.

**CI tiers (2026-11-12).** Stages 0-7 predate the column. Stages 8 and 10
follow the CI policy of `pkg-roadmap`. Stage 9's full-profile run, with a
dispatched step-100 gctorture run, stands in for a separate `Full CI`
stage: Stage 7 already did readiness, and a stage of its own would cost
one more pull request on the shared runners for no extra check.

## Stage 8 — Assurance and CI economy

**Issue.** [#78](https://github.com/pedrobtz/zuutf/issues/78), sub-issue of [v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**CI.** `quick`. It adds workflows that run on a schedule or by dispatch,
and gates existing jobs. The package code does not change.

**Goal.** Documentation-only pull requests stop using runners. Every
required check of `.claude/shared/assurance.md` is wired and backed by
`.agents/assurance.md`, so Stage 9 is measured by them.

**Work.**
- #59: a `changes` job calling r-actions' `changes.yml`, and the gate on
  `consumer.yaml`, `hardening.yaml` (`canaries`, `oracle`) and
  `kernel-matrix.yaml`. Done first, so the roadmap and report pull
  requests after it cost no runners.
- The assurance file and its caller from #69, folded in here, with
  `ungated-jobs: fail`. #69 is closed in favour of this pull request.
- #64: `alloc-failure.yml` called from `native-checks.yaml`, on the
  schedule and by dispatch.
- #65: a C test binary for Mull. The three fuzz harnesses are built as
  replay drivers over their seed corpora (`tools/fuzz`, `-runs=0`, with
  `rfuzz.c`'s embedded R), and `mutation.yml` runs them on the schedule
  and by dispatch. The first report is read; survivors that show a
  missing oracle are filed.
- #66: `reach-floor` set per fuzz target, a few points under what the
  last scheduled run reached.
- This roadmap's re-plan, committed on the same branch.

**Tests.**
- Gating: the `changes` job's output, seen in two runs. A Markdown-only
  commit skips the four jobs. A commit to `src/` runs them.
- alloc-failure: a dispatched run on the branch reports no leak or
  crash. Planted once, a `malloc()` scratch in `zut_scratch_alloc()` that
  is freed after the loop is reported (then reverted).
- mutation: a dispatched run kills the hand-made `<` to `<=` mutant in
  `find_nul()` (`zut_convert.c`) before the survivors are trusted.
- fuzz-reach: with the floor set, a harness that returns before calling
  `zut_convert()` turns the reach step red (tried once, reverted).

**Exit criteria.**
- `assurance.yml` green with `ungated-jobs: fail`. `.agents/assurance.md`
  rows for alloc-failure, mutation and fuzz-reach say `done`.
- Each **Tests.** line was seen: the skip and the run, the planted
  leak, the killed mutant and the red floor, with the run links in the
  pull request.
- The quick profile is green on the pull request.
- Closes #59, #64, #65, #66.

**Design.** §10, §12.2.

## Stage 9 — Fixes from the bug hunt

**Issue.** [#79](https://github.com/pedrobtz/zuutf/issues/79), sub-issue of [v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**CI.** `full` — it changes the conversion and Base64 decoders, which read
untrusted input, and the C limits on output sizes. ASan, valgrind, the
fuzz targets, and a dispatched step-100 gctorture run before it merges.

**Goal.** Every finding of the 2026-11-12 bug hunt is fixed, the size
limits are tested at their edges, and the design records the three
decisions the hunt raised. The package is a release candidate again.

**Work.**
- The decisions of 2026-11-12 in design §5 and §6, already recorded,
  are what #70, #71 and #72 implement.
- #70: the BOM skip applies to raw input only. In a character string
  U+FEFF is text (`zut_convert.c`, `zut_validate.c`, `zut_count.c`).
- #71: one U+FFFD for a trailing unpaired high surrogate plus an odd
  byte; the roxygen sentence in `R/convert.R` matches.
- #72: a native non-ASCII string in a session whose charset is neither
  UTF-8 nor Latin-1 is refused with `zuutf_invalid_argument`
  (`prepare_input()`, `base64_input()`).
- #73: the shared input checks take the caller's argument names and
  remedies; `check_bytes_input()` gets a raw-only message.
- #74: `raise_status()` formats the index with `%s`.
- #75: the Base64 error offset is the minimum over the pre-scans and
  simdutf, and `last_significant()` points at the leftover character.
- #77: `zuutf_info()`'s roxygen matches design §12.2.
- #67, #68: an internal output limit, `INT_MAX` by default, that tests can
  lower through an unexported setter. It is used by `zut_base64_encode()`
  and `zut_convert()`.
- `NEWS.md` under the unreleased `# zuutf 0.1.0` heading; `man/`
  regenerated.

**Tests.**
- #70: random strings with U+FEFF first, second and nowhere.
  `utf_encode()` against `iconv(toRaw = TRUE)`, `utf_count()` against
  `nchar()`, `utf_length_as()` against the encoded length, and
  `utf_error_at()` against the byte position. Raw input with a BOM keeps
  today's skip. In `test-convert.R` and `test-count.R`.
- #71: UTF-16LE and UTF-16BE ending in each of {nothing, high surrogate,
  low surrogate} × {0, 1 trailing byte}, under `"replace"`, against
  Python's decoder output stored as a fixture with its generator in
  `tools/fixtures/` (as `whatwg-decode.js` is). In `test-convert.R`.
- #72: the native-string tests rerun under `LC_ALL=C` and a Latin-1
  locale, in subprocesses started with `system2(R.home("bin/Rscript"))`,
  expecting `zuutf_invalid_argument` for non-ASCII native strings under C,
  and the UTF-8 session's answers under Latin-1, in a new
  `test-locale.R`. Skipped on CRAN.
- #73: a snapshot of every exported function's refusal message for each
  refused input class, in `test-messages.R`.
- #74: `raise_status()` and `run_base64()` with an index and an offset of
  2^31 + 5, expecting the zuutf classes, in `test-conditions.R`.
- #75: one bad character and one whitespace or `=` at every pair of
  positions, in all nine modes, expecting the smaller position. The C
  table's offset must equal the R offset minus one. In `test-base64.R`.
- #77: under a forced kernel the processor cannot run,
  `zuutf_info()$kernel` reports its name, in `test-conditions.R`.
- #67, #68: with the limit lowered to `m`, outputs of `m - 1`, `m` and
  `m + 1` characters or bytes through every sizing path (Base64 padded,
  unpadded and with `line_length`; conversion from UTF-8, UTF-16LE,
  UTF-32BE and Latin-1, and under `"replace"`). `m` succeeds,
  `m + 1` raises `zuutf_size_error`, and `utf_length_as()` agrees. In a
  new `test-limits.R`.

**Exit criteria.**
- Every **Tests.** line exists, compares against the named oracle, and was
  seen to fail on `7ec8d2b` (or before its fix).
- `.agents/assurance.md`: the two limit rows say `done`, and the marked-
  encoding row names the new locale test.
- A full-profile run green on the pull request, and a dispatched one green
  on the merge commit. A dispatched step-100 gctorture run green on the
  pull request's last commit.
- `NEWS.md` lists the user-visible changes (#70, #71, #72, #75).
- Closes #67, #68, #70, #71, #72, #73, #74, #75, #77.

**Design.** §5, §6, §9, §12.2.

## Stage 10 — Review

**Issue.** [#80](https://github.com/pedrobtz/zuutf/issues/80), sub-issue of [v0.1.0](https://github.com/pedrobtz/zuutf/issues/1).

**CI.** `full`. No pull request unless the reviews find something.

**Goal.** The changed release candidate is reviewed again before the
submission.

**Work.**
1. `pkg-critical-review` on the default branch after Stage 9. Its
   blocking and required findings become sub-issues of this stage's
   issue and are fixed together in one pull request.
2. `pkg-cran-review`, after those fixes, so it sees the submitted code.

**Exit criteria.**
- Every blocking and required review issue closed, and the
  `pkg-cran-review` table clean.
- `NEWS.md` reflects any user-visible fix.
- A full-profile run green on the default branch; its head becomes the
  release commit named in #10.

**Design.** §13, §14.

## After 0.1.0

- Streaming conversion over connections and a `readLines()`-style reader
  for UTF-16 files: deferred until a consumer asks (§2, §16 Q3).
- `find` helpers in the C table: deferred until a consumer asks (§2).
- Re-vendoring to the simdutf release that adds UTF-8 to UTF-16 with
  replacement and `validate_utf8_with_counts`, so the §6 loop can use
  them (§8).
- zufast's own header-only SIMD validator: not zuutf's decision (§16 Q2).

## Blocking open questions

None. The three questions the 2026-11-12 bug hunt raised were decided the
same day and are recorded in design.md: #70 in §6 (BOM), #71 in §6
(Errors) and #72 in §5 (Character input).

## Open questions

- §16 Q1 and Q4: decided in Stage 4 (D17 `base64_`, D18 `url = NA`).
- §12.1, Windows: not a question but a measurement; Stage 1 settles it and
  every later stage depends on its outcome.
- §16 Q2 and Q3 block nothing before 0.1.0.
