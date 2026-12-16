# gooze reference

Verified against gooze v1.9.0 (features newer than v1.4.2 are marked with their release). Full docs: <https://gooze.dev/docs>.

## Mutagens

Names accepted by `//gooze:ignore` and `--mutagens`. A run uses every
mutagen but `branch`, `statement`, `loop` and the v1.9.0+ `return`, `strings`,
`concurrency`, `call` and `body`, which run only when selected with
`--mutagens` or `run.mutagens`. Releases before v1.3.0 reject `bitwise`,
`increment`, `assignment`, `branch`, `statement` and `loop`; `gooze run --help` lists the
names a release accepts under `--mutagens`.

| Mutagen | What it mutates |
|---|---|
| `arithmetic` | arithmetic operators (`+`, `-`, `*`, `/`, `%`) |
| `boolean` | boolean literals (`true` ↔ `false`) |
| `numbers` | numeric literals (e.g. `5` → `0`, `5` → `1`) |
| `comparison` | comparison operators (`<`, `>`, `<=`, `>=`, `==`, `!=`); v1.9.0+ makes only the replacements that subsume the others for integers and strings (`a < b` keeps `<=` and `!=`), `mutagen.comparison.subsumption: false` brings back all five |
| `logical` | logical operators (`&&`, `\|\|`) |
| `unary` | unary operators (`-`, `+`, `!`, `^`) |
| `bitwise` | bitwise operators (`&` ↔ `\|`, `^` → `&`, `&^` → `&`, `<<` ↔ `>>`) |
| `increment` | `x++` ↔ `x--`, not in a `for` loop's post statement |
| `assignment` | compound assignments (`+=` ↔ `-=`, `*=` ↔ `/=`, `&=` ↔ `\|=`, `<<=` ↔ `>>=`, ...), and `x op= y` → `x = y` |
| `branch` | off by default: inverts and forces `if`/`for` conditions, removes `if`/`else` blocks and `switch` case bodies (v1.9.0+ also type switch and `select` clauses) |
| `statement` | off by default: deletes statements (assignments, calls, `defer`, `go`, sends); keeps `:=` declarations |
| `loop` | off by default: loop boundaries, body removal, `break`/`continue` removal, recursive calls |
| `return` | v1.9.0+, off by default: a returned value becomes its zero value (`return err` → `return nil`) |
| `strings` | v1.9.0+, off by default: a string literal becomes `""`, and `""` becomes `"gooze"` |
| `concurrency` | v1.9.0+, off by default: removes lock and unlock pairs, makes atomics plain, buffers unbuffered channels |
| `call` | v1.9.0+, off by default: swaps two arguments of the same type, zeroes an argument or a result |
| `body` | v1.9.0+, off by default: replaces a function's body with a fixed one (extreme mutation); see pseudo-tested functions below |

`branch`, `statement` and `loop` also make mutants that don't compile
(status `error`, left out of the score) and a few that time out.

**Pseudo-tested functions** (v1.9.0+): after a run with `--mutagens body`
(merged with `gooze report merge`), `gooze report view` lists, ahead of the
survivors, `Pseudo-tested functions (N): every body mutant survived`, one
line each as `calc.go:25 Touch (2 mutants)`. Tests run such a function, yet
none notices it gutted: a finding for the tests that call it, worth more than
its single survivors.

## Commands

| Command | Purpose |
|---|---|
| `gooze run [paths...]` | run mutation testing on Go path patterns (`./...`, `./pkg/foo/...`) |
| `gooze run --estimate [paths...]` | list files and mutation counts without running tests |
| `gooze run --ignored [paths...]` | list the mutants `//gooze:ignore` directives (and `--arid`) keep from being tested, with each reason, then `By reason:` and `By mutagen:` counts; runs no tests (v1.8.0+) |
| `gooze report view [paths...]` | per-file scores and survivors (v1.2.0+; filter by path, e.g. `./internal/foo/...`) |
| `gooze report view --all [paths...]` | every mutation with its status and diff |
| `gooze report view --stats [paths...]` | adds `Statistics per package:` (median and lowest function score) and `Weakest functions (N):`, e.g. `calc.go Touch: 0.00% (9 of 9 against the score)` (v1.9.0+) |
| `gooze report view --slowest N [paths...]` | lists the N mutants whose tests took longest, from each result's `duration_ms` (v1.9.0+) |
| `gooze report view --max-per-file N [paths...]` | the text summary and `--format github` list the survivors of at most N lines per file and count the rest (`report.max_per_file`; v1.8.0+; `report merge` takes it too) |
| `gooze report view --by-line [paths...]` | the survivors once per line of a file, changes folded; with `--format github` it groups the summary after the annotations (v1.4.2+; not with `--all`, `--format sarif` or `--format codeclimate`/`gitlab`, exit 2) |
| `gooze report merge` | merge sharded reports (`shard_N/`) into one directory; also folds in a narrowed run (`run/`) |
| `gooze report push <ref>` / `pull <ref>` | store or fetch reports in an OCI registry (CI baselines); `--oci-compat` (`report.oci.compat`) pushes only widely accepted media types for registries such as GitLab's, on by itself for `registry.gitlab.com` and `report.oci.compat_hosts`, `--oci-compat=false` turns it off (v1.5.0+; `pull` reads both) |
| `gooze config init` | write a default `gooze.yaml` |
| `gooze config show` | every config key with its effective value, its source (flag, env, `gooze.yaml` or default) and env var (v1.4.2+) |
| `gooze config schema` | the JSON Schema of `gooze.yaml`, for editors (v1.4.2+) |
| `gooze version` | print the version (`gooze --version` too, v1.4.2+) |

Installed as a Go tool (`go get -tool gooze.dev/pkg/gooze@v1.9.0`, which
adds a `tool` line to `go.mod`), every command runs as `go tool gooze ...`
at the version `go.mod` pins. That raises the module's `go` line to gooze's
(1.27.3) and adds its dependencies (about 55) as indirect requires.

There is no `gooze list` or top-level `gooze view`. <!-- lint-ignore: names commands that do not exist -->

### `gooze run` flags

| Flag | Meaning |
|---|---|
| `-p, --parallel N` | parallel workers; v1.9.0+ defaults to `auto`, Go's `GOMAXPROCS` (one worker before) |
| `-s, --shard I/N` | run shard `I` of `N` (e.g. `0/4`), for CI |
| `--estimate` | preview only |
| `--mutation-timeout SEC` | per-mutation test timeout (default 120); v1.9.0+ the most a derived timeout can be (see `run.timeout_factor`) |
| `--mutation-memory MIB` | memory the tests of one mutant may hold, all their processes together; over it they are killed and the mutant is `timeout` (`0`, the default, is no limit; Linux only; key `run.mutation_memory`, v1.6.1+; with `0`, v1.9.0+ still stops them at half of the machine's or container's memory) |
| `--mutation-disk MIB` | disk space the tests of one mutant may take in their temp and build directories; over it they are killed and the mutant is `timeout` (`0`, the default, is no limit; key `run.mutation_disk`, v1.6.1+) |
| `--coverage-profile FILE` | Go coverage profile; mutations on uncovered lines become `not_covered` without running tests |
| `--coverage-conditions` | with `--coverage-profile`, a condition's mutants are also `not_covered` when the code it guards never ran (default true; `--coverage-conditions=false` or `run.coverage_conditions` turns it off; v1.8.0+) |
| `--diff REF` | only lines changed since the merge base of `REF` and HEAD (needs git), plus every line of `x.go` when `x_test.go` changed |
| `--diff-tests file\|unchanged\|off` | with `--diff`, what a changed `x_test.go` puts in scope: all of `x.go` (`file`, the default), all of it only when `x.go` has no changed lines (`unchanged`), or only changed lines (`off`) (`run.diff_tests`; v1.8.0+) |
| `--arid` | leave arid code out of the mutants: logging, flag and metrics calls, time values, and conditions that only guard them (`arid.enabled`; v1.8.0+) |
| `--ignored` | list ignored mutants instead of running (v1.8.0+; see Commands) |
| `--run REGEX` | only functions matching, as for `go test -run` (`Name`, `Type.Name`); not with `--shard` |
| `--mutagens LIST` | only these mutagens, comma-separated |
| `--test-flags FLAGS` | extra `go test` flags for every mutant's tests, repeatable or space-separated, values after `=` (e.g. `--test-flags "-short -tags=integration"`; key `run.test_flags`, v1.5.0+); v1.8.0+ the `-tags` also select the files to mutate; v1.9.0+ refuses `-cover`, `-coverpkg`, `-coverprofile` and `-covermode` here and in `GOFLAGS` (exit 2) |
| `--workspace MODE` | how mutants are built: `overlay` (default) or `deep-copy`; see [killing-survivors.md](killing-survivors.md#tests-that-dont-see-the-mutant) |

Releases before v1.3.0 lack `--diff`, `--run` and `--mutagens`, and with them
the `run/` directory, the report `scope` and the `no-update-check`, `run.diff`
and `run.mutagens` keys: check that `gooze run --help` lists the flags. Releases
before v1.3.0 also lack `--workspace` and always test in a copy of the
project, like `deep-copy`. A run
with any of them writes to `<output>/run/` and scores only its selection;
`gooze report merge` folds it into the main reports.

Global: `-x, --exclude REGEX` (repeatable), `-o, --output DIR` (default
`.gooze-reports`), `--no-cache` (re-test everything), `--no-update-check`,
`-v, --verbose`, `--log-output FILE`, `--log-level debug|info|warn|error`
(v1.4.2+, key `log.level`; `--verbose` overrides it).

## Statuses and score

Each mutation ends as `killed`, `survived`, `skipped`, `timeout`, `error`,
`not_covered` or (v1.8.0+) `equivalent`. Score = killed ÷ (all mutations except
`error` and `equivalent`).
`equivalent` (v1.8.0+) marks a mutant a built-in rule holds for equivalent
(`minimum-operand`, `counting-loop`, `ignored-result`, `map-size-hint`,
`strconv-bit-size`, `half-rotation`, `enum-bound`; stored as `rule`): it isn't
tested and stays out of the score, the counts, the thresholds and the survivor
list. The score line says `1 equivalent, not scored`.
`gooze report view` (v1.4.2+) has `TIMEOUT` and `ERROR` columns and lists
mutants that did not build under `Build errors (N):`; `gooze run` prints no
diff for them. A build error is no test gap: it isn't scored, needs no test,
and the `github`, `sarif` and `codeclimate` formats skip it.

A run's score line looks like `Mutation score: 30.77% (4 killed, 9 survived;
1 equivalent, not scored; 0 cached, 13 tested)`. v1.9.0+ follows it with:

- after a rerun, a comparison with the stored results, e.g. `Since the stored
  results: 1 survivor killed, 9 still alive, 0 newly surviving.` and
  `Killed: calc.go:28 (numbers).`; "newly surviving" counts mutants that were
  killed before and survive now;
- where the time went, e.g. `Time: 0.39s, testing mutants 0.32s: 0.02s of
  tests per mutant; slowest package . (0.26s of tests), slowest mutant
  calc.go:10 (0.022s)`;
- with `run.flaky: skip`, `Flaky tests skipped: PKG: TestA (failed in 1 of 3
  runs).`

## Thresholds and exit codes

`gooze run`, `gooze report view` and `gooze report merge` take
`--threshold-total`, `--threshold-average` and `--threshold-file` (percent,
`0` = off; keys `threshold.total|average|file`, env `GOOZE_THRESHOLD_TOTAL`,
...): the score of all mutations, the mean of per-file scores, and the
minimum for every file. Files with no scored mutations are ignored. A
`gooze run --diff REF` run uses `--threshold-diff-total|average|file`
(`threshold.diff.*`) instead, scored on the changed lines, and so does
`gooze report view -o .gooze-reports/run` of its reports (v1.4.0+; of its
merged shards v1.4.1+). A shard
(`-s I/N`, N > 1) checks none; `gooze report merge` does (for `--diff`
shards, `-o .gooze-reports/run`, the diff ones since v1.4.2). Releases before
v1.3.0 lack them: check that `gooze run --help` lists `--threshold-total`.

`--threshold-max-survivors N` (`threshold.max_survivors`, env
`GOOZE_THRESHOLD_MAX_SURVIVORS`; a count, `0` = off) fails the same commands
when more than N mutants survive. Only `survived` counts; a `--diff` run
counts the survivors on its changed lines. v1.4.0+: check
that `gooze run --help` lists it.

`gooze run --fail-fast POLICY` (`run.fail_fast`, env `GOOZE_RUN_FAIL_FAST`,
default `off`) stops before every mutant is tested: `gate` once a threshold
can no longer be met (untested mutants counted as killed; exit 3 with the
usual breach lines), `file` skips the rest of a file that can't meet
`threshold.file`, `first` stops at the first survived mutant (exit 3,
`Error: stopped at the first surviving mutant, FILE:LINE (fail-fast first)`).
The results so far are saved; the next run tests only what was left. The
score line ends with `stopped early by fail-fast POLICY after N of M` or
`fail-fast file skipped N of M`. For a quick check after an edit,
`gooze run --fail-fast first --run '^Func$' ./pkg` answers fastest. v1.4.0+:
check `gooze run --help`.

| Exit | Meaning |
|---|---|
| 0 | done, every threshold met (or none set) |
| 1 | unexpected failure (I/O, reports, internal) |
| 2 | usage or config error |
| 3 | done, reports written, but a score is below a threshold (`Error: ... is below threshold.X N%` on stderr) or more mutants survive than `threshold.max_survivors` (`Error: N surviving mutants are above threshold.max_survivors M`) |
| 4 | git or diff error |
| 5 | OCI registry error (`report push` / `pull`) |
| 6 | no reports to view or merge |
| 7 | a package's tests fail without any mutation (v1.9.0+ also in some of its `run.baseline_runs` runs with `run.flaky: fail`); its mutants weren't tested, the rest were scored |
| 130 | interrupted |

## Report files

`.gooze-reports/` holds one YAML file per mutation (named by a hash) plus
`_index.yaml` with totals. Cached results for a file are invalidated when its
source or test file changes, a mutagen version changes, or the file is deleted.
Reports record the mutation's `line`, and a `scope` when a run was narrowed;
a file holding partial results is re-tested in full by the next full run. `run/` holds the last narrowed run until `gooze report merge`.
v1.8.0+: a file's results are also re-tested when another source file of its
package changes; a killed result records the first failing test as
`killed_by` (shown in the run log and `gooze report view --all`, e.g. `killed
by TestClamp`); `_index.yaml` gets `equivalent_mutations`. v1.9.0+: each
result records `duration_ms`, its tests' time, and each report its
`cache_key` version; results stored under another cache key version are
tested again. The `status` field is stored as a number (`0` killed, `1`
survived, `2` skipped, `3` timeout, `4` error, `5` not_covered, `6`
equivalent); read reports with `gooze report view`, not by grepping YAML.

## gooze.yaml keys

`output`, `no_cache`, `no_update_check`, `paths.exclude`, `run.parallel`,
`run.mutation_timeout`, `run.mutation_memory`, `run.mutation_disk`, `run.coverage_profile`,
`run.coverage_conditions`, `run.diff`, `run.diff_tests`, `run.mutagens`,
`run.workspace`, `run.fail_fast`, `run.go_cache`, `run.go_cache_size`,
`run.go_cache_prewarm`, `run.baseline_runs`, `run.flaky`,
`run.test_selection`, `run.timeout_factor`, `run.diff_coverage`,
`run.timeout_retries`, `mutagen.comparison.enum_bounds`,
`mutagen.comparison.subsumption`, `arid.enabled`, `arid.rules`,
`arid.calls`, `threshold.total`,
`threshold.average`, `threshold.file`, `threshold.max_survivors`,
`threshold.diff.total`, `threshold.diff.average`, `threshold.diff.file`,
`threshold.diff.max_survivors`, `threshold.timeouts`, `report.gate`,
`run.test_flags`, `report.format`, `report.max_per_file`, `report.oci.compat`, `report.oci.compat_hosts`, `log.filename`, `log.level`, `log.verbose`, `log.max_size`,
`log.max_backups`, `log.max_age` and `log.compress` (`--run` has no key, like
`go test -run`). Environment variables use the `GOOZE_` prefix (e.g.
`GOOZE_LOG_MAX_SIZE`, `GOOZE_RUN_MUTAGENS`). `gooze config show` (v1.4.2+)
lists every key with its effective value, source and env var; `gooze config
schema` prints the JSON Schema for editors.

- **v1.9.0+**: `run.parallel: auto` (the default) uses Go's `GOMAXPROCS`.
  Mutant timeouts are derived: `run.timeout_factor` (default `10`) times the
  package's baseline test time (build included), times `run.parallel`, at
  least 30 s and at most `run.mutation_timeout`; `0` uses
  `run.mutation_timeout` for every mutant. `run.timeout_retries` (default
  `0`) tests a timed-out mutant again up to N times; only a passed deadline,
  not a memory or disk limit. `run.baseline_runs` (default `1`) runs each
  package's tests N times before its mutants; a test that fails in some runs
  is flaky, and `run.flaky: fail` (default) leaves the package's mutants
  untested and names the tests, `skip` tests them with the flaky tests
  skipped (more may survive). `run.test_selection: covering` (default
  `package`) runs only the tests that cover a mutant's line, mapped once per
  package with a coverage profile; a line no test covers makes the mutant
  `not_covered`; it assumes no test depends on what another leaves behind.
  `run.diff_coverage: true` makes a `--diff` run report mutants on lines no
  test runs as `not_covered`, untested; `not_covered` doesn't count toward
  `threshold.max_survivors`, so gate such runs on the score too.
  `mutagen.comparison.subsumption: false` brings back all five comparison
  replacements (rerun with `--no-cache` once). In the `overlay` workspace a
  package's mutants are compiled once into one test binary. A run whose
  mutagens come from `run.mutagens` or `GOOZE_RUN_MUTAGENS` is a full run;
  only `--mutagens` narrows it.
- **v1.8.0+**: `arid.enabled` (`--arid`, off) leaves arid code out of the
  mutants; `arid.rules` picks the families (`logging`, `time`, `flags`,
  `metrics`; empty is all), `arid.calls` adds calls as `receiver.Function`
  (e.g. `'*.Tracef'`). `Fatal*` and `Panic*` calls are still mutated.
  `//gooze:ignore comparison reason=equivalent` records why mutants are
  ignored; known reasons are `equivalent`, `not-useful`, `deferred` and
  `tested-elsewhere`, and text after the reason is a free note. A mutant's
  `go test` runs with `-failfast`. `run.diff_tests`, `run.coverage_conditions`
  and `report.max_per_file` as in the flag tables.
- **v1.6.1+**: `run.mutation_memory` and `run.mutation_disk` (MiB, `0` = no
  limit, the default) kill the tests of a mutant that take too much memory
  (Linux only) or disk space. Each limit is for one mutant, so `run.parallel`
  test runs may each use it. `gooze config init` writes `1024` for both; an
  existing `gooze.yaml` has no limit until the keys are added. If a package's
  tests go over a limit without any mutation, its mutants aren't tested (exit
  code 7): raise the limit. gooze also keeps only the first and last 1 MiB of
  a mutant's test output, gives every `go test` its own `TMPDIR`, and on Linux
  kills the processes a test leaves running in its process group.
- **v1.6.0+**: `threshold.timeouts: killed` counts timed-out mutants as killed
  in the score and every gate (default `survived`).
  `threshold.diff.max_survivors` caps the survivors on the changed lines.
  `gooze report merge --scope diff,total` merges `--diff` shards, shows the
  changed lines and the whole project in one step, and `report.gate`
  (`--gate auto|diff|total|none`) picks the scope that can fail the job.
  `report merge` prints the report like `report view` instead of the run's
  progress view, and both take a repeatable `--write <format>=<path>`.
- **v1.5.1+**: `gooze report view --summary` and `--top N` for short CI logs;
  `gooze report pull` replaces the stored reports; exit code 2 without `go` on
  `PATH`.
- **v1.5.0+**: `run.test_flags` (`--test-flags`), `report.oci.compat` and
  `report.oci.compat_hosts` (see `report push`), and `report.format: metrics`.
- **v1.4.2+**: `no_cache` and `no_update_check` replace `no-cache` and
  `no-update-check`, which still work with a deprecation warning; older
  releases call the snake case names unknown. `version` is ignored, with a
  warning. `run.go_cache: isolated` (default; or `shared`) keeps the builds of
  mutants out of `GOCACHE` in gooze's own cache, trimmed to
  `run.go_cache_size` MB; `run.go_cache_prewarm` builds each package's tests
  in `GOCACHE` first.
- **v1.4.0+**: `mutagen.comparison.enum_bounds` (off) skips comparison
  mutants at an enum type's lowest and highest constant; only safe when no
  value of the type is converted from an arbitrary integer.
  `report.format` sets `gooze report view --format`.

## goozels

| Command | Purpose |
|---|---|
| `goozels check [-workdir DIR] [-max N] FILE...` | gooze diagnostics as `file:line:col: severity: message`; a `_test.go` file also lists the survivors of the sources it tests |
| `goozels hook claude` / `goozels hook codex` | post-edit hooks (read a PostToolUse payload on stdin) |
| `goozels version` | prints `goozels <version>`; hooks use it to detect support |

`check` finds the workspace root by walking up to `.gooze-reports` (else
`go.mod`). Exit status: 0 no errors, 1 an `error:` diagnostic was printed or a
file could not be read, 2 usage error.

Line formats:

- `gooze: score 87.50% — 14 killed, 2 survived` (top of file)
- ``gooze: surviving comparison mutant — tests still pass with `if n < lo {` → `if n <= lo {` ``
- `gooze: 6 surviving mutants (comparison ×5, numbers) — …` (several on one line, at most 5 variants shown)
- ``gooze: boolean mutant not covered by any test — `return false` → `return true` ``
- `gooze: results are from before calc.go changed; score then 87.50%; rerun: gooze run ./calc` (no line markers while stale)
- `gooze: tests changed since the last run (calc_test.go); score then 87.50%; rerun: gooze run ./calc`
- `no gooze results for new.go yet; run: gooze run .` (stderr)
- `… 34 more; run goozels check internal/domain/workflow.go` (when `-max` cuts the list)
