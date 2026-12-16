# Slow runs and timeouts

Read this when a gooze run is slower than expected, mutants end as `timeout`
(often an infinite loop), a run is slow or fails only in CI, or gooze itself
looks like the bottleneck. Measure before changing anything:
find out whether the time goes into generating mutants, into running the
tests, or into one mutant that never finishes.

## Suggest only fixes you have tried

The user acts on what you suggest, so a fix that doesn't work costs them a
run, or a CI cycle, for nothing. For every problem:

1. **Measure the baseline**: the timing, the profile, or the mutant's status.
2. **Try the fix without touching the user's files**, through
   `go test -overlay` (see [Trying a change](#trying-a-change-without-editing-files)),
   or in a scratch copy of the project.
3. **Measure again with the same command.** Keep the fix only if the number
   moved: the tests got faster, the mutant is now `killed`, the timeout is
   gone.
4. **Then suggest it**, with the before and after numbers and the exact edit.
   Change the user's code only if they agree.

Don't suggest what can't work. Raising `--mutation-timeout` never fixes an
infinite loop. `-p` above the core count doesn't speed anything up. A
`//gooze:ignore` is not a fix for a mutant the tests can detect. If nothing
you tried helped, say so, show what you measured, and leave the code as it
is.

## Trying a change without editing files

`go test -overlay` swaps files in for one test run, the way gooze tests its
mutants, so you can try a mutant or a fix and leave the project untouched.
Write the changed file to a temporary directory, then a JSON file that maps
the original's absolute path to it:

```
mkdir -p /tmp/try
cp internal/foo/scan.go /tmp/try/scan.go          # then edit /tmp/try/scan.go
printf '{"Replace":{"%s":"/tmp/try/scan.go"}}\n' "$PWD/internal/foo/scan.go" > /tmp/try/overlay.json
go test -count=1 -overlay /tmp/try/overlay.json ./internal/foo/
```

Several files go in the same `Replace` map; a test file can be replaced too,
to try a new or faster test. The overlay is invisible to code the test builds
or reads in another process (see
[killing-survivors.md](killing-survivors.md#tests-that-dont-see-the-mutant));
for those tests, try the change in a scratch copy of the project instead.

## Generation or testing?

A run does two things: it generates mutants (parse, mutate, diff) and it runs
the tests once per mutant. `--estimate` does only the first, so timing it
separates the two:

```
time gooze run --estimate --no-cache ./...
```

`--no-cache` makes it look at every file, as a first run would. If the
estimate takes seconds and the run takes minutes, the time is in the tests;
skip to [Slow tests](#slow-tests). To see what an option costs, time the
estimate with and without it, e.g. `--mutagens branch`. If generation itself
is slow, see [Profiling gooze itself](#profiling-gooze-itself).

**One wall-clock number is not a measurement.** Other `gooze run` or
`go test` processes on the same machine share the CPU: the same estimate has
taken anywhere from 4 to 14 seconds depending on what else was running. Check
with `pgrep -fa "gooze run"` first, repeat a timing a few times, and prefer a
CPU profile, which shows where the time goes whatever the load. If other jobs
must keep running, move them to other cores (`taskset -a -p -c 8-11 PID`
for each) and time on the cores left free.

## Slow tests

Every mutant reruns the package's whole test suite, so a 2-second suite times
300 mutants is 10 minutes on one worker. gooze v1.9.0+ ends a run with where
the time went, e.g. `Time: 0.39s, testing mutants 0.32s: 0.02s of tests per
mutant; slowest package . (0.26s of tests), slowest mutant calc.go:10
(0.022s)`, and `gooze report view --slowest 10` lists the slowest mutants:
start from those. Work through these in order; each says how to check it
helped before you suggest it.

1. **Run in parallel**: `-p $(nproc)` (`run.parallel` in `gooze.yaml`; v1.9.0+
   defaults to `auto`, one worker per CPU Go may use, so check whether the
   project caps it lower).
   Check: the same `gooze run` with a few hundred mutants finishes in roughly
   1/N of the time. Above the core count it only adds contention, and tests
   that share files or ports between workers may start failing; if they do,
   that's a test isolation problem to report, not a reason to suggest a lower
   `-p` silently.
2. **Make fewer mutants**: scope the run to the package being worked on, pass
   `--coverage-profile coverage.out` so uncovered lines are skipped, or use a
   narrowed run (`--run`, `--diff`, see [SKILL.md](SKILL.md)). Check: the
   mutant count from `gooze run --estimate` with the same flags drops.
3. **Run only the covering tests** (v1.9.0+): `run.test_selection: covering`
   runs, per mutant, only the tests that cover its line, instead of the
   package's whole suite. Check: time the same `gooze run --no-cache` with
   `GOOZE_RUN_TEST_SELECTION=covering` and compare the score: the statuses
   should match. It assumes no test depends on state another test leaves
   behind; if mutants survive that the default `package` kills, don't suggest
   it.
4. **Keep the overlay workspace** (the default). `deep-copy` tests in a copy of
   the project and is slower (v1.9.0+ compiles a package's mutants once into
   one test binary in `overlay` only); it's needed only for the tests described in
   [killing-survivors.md](killing-survivors.md#tests-that-dont-see-the-mutant).
   If `gooze.yaml` sets `run.workspace: deep-copy`, check whether it's still
   needed: run the same selection with `--workspace overlay` and compare the
   statuses. Suggest switching back only if every mutant ends the same way.
5. **Speed up the suite itself**, since its cost is multiplied by the mutant
   count. Profile it:

   ```
   go test -count=1 -cpuprofile cpu.out ./internal/foo/
   go tool pprof -top -cum -nodecount=30 cpu.out
   go test -count=1 -v ./internal/foo/ 2>&1 | grep -E -- '--- (PASS|FAIL)' | sort -t'(' -k2 -n | tail
   ```

   The `-v` line lists the slowest tests last. Common causes, each a concrete
   fix to try through the overlay and time before suggesting:
   - `time.Sleep` or polling with a fixed wait: wait on a channel or a
     condition, or inject a clock.
   - Real network or databases: a fake or an `httptest.Server`.
   - Large fixtures built in every test: build once in `TestMain` or with
     `sync.Once`, or shrink them.
   - Independent tests run one by one: `t.Parallel()`, if they share no state.
   - Retries and backoff with real delays: make the delay a parameter the
     test sets to zero.

   Report the before and after time of the suite and of one `gooze run`, not
   just "should be faster".

## Timeouts

A mutant ends as `timeout` when its tests run past `--mutation-timeout`
(`run.mutation_timeout`, default 120 seconds), or, in v1.6.1+, when they go
over `run.mutation_memory` or `run.mutation_disk` and gooze kills them.

Since v1.9.0 the timeout is derived per package: `run.timeout_factor`
(default `10`) times the package's tests' time without any mutation (build
included), times `run.parallel`, at least 30 seconds and at most
`run.mutation_timeout`. A fast suite thus stops an infinite loop in seconds,
and raising `run.mutation_timeout` changes nothing for it. A slow but
finishing mutant is helped by a higher `run.timeout_factor`, not by
`--mutation-timeout`; `0` turns the derivation off. Timeouts that come and go
between runs on a loaded machine (CI) can be retried with
`run.timeout_retries: 1`; a mutant that loops forever times out every time,
so retries only cost time there. A timed-out mutant is one of three things:

- **An infinite loop**: the mutant changed a loop condition so the loop never
  ends. Raising the timeout never helps; don't suggest it.
- **A slow but finishing test**: raising the timeout (v1.9.0+:
  `run.timeout_factor`) helps, but the test is worth speeding up anyway (see
  [Slow tests](#slow-tests)).
- **A mutant over a memory or disk limit** (v1.6.1+): the mutant allocates or
  writes without end, and gooze stopped it before the timeout. It is most
  often an infinite loop that was caught early, and raising the limit doesn't
  help then. The limit is too low when the tests need more than it without
  any mutation: gooze then exits 7 and names the setting.

A timeout counts as not killed in the score, so it fails a `threshold.*: 100`
gate even though the tests did notice the mutant. With `threshold.timeouts:
killed` (v1.6.0+) it counts as killed in the score and every gate.

**Tell them apart by applying the mutant through an overlay.** Take the
original and mutated line from `gooze report view` (or `gooze report view
--all`), put the mutated file in `/tmp/try` as in
[Trying a change](#trying-a-change-without-editing-files), and time the
package tests against the unmutated baseline:

```
time timeout 300 go test -count=1 ./internal/foo/                                    # baseline, e.g. 2 s
time timeout 300 go test -count=1 -overlay /tmp/try/overlay.json ./internal/foo/     # the mutant
```

Exit status 124 means `timeout` stopped it: the mutant never finished, so it
is an infinite loop. If it finishes, compare its time with the mutation
timeout and the baseline to see how slow it is.

### Fighting infinite-loop mutants

A mutant that makes a loop spin is a sign the function does too much: the
loop is buried in it, so no test reaches the edge case where the mutated
condition never becomes false. Fix the code's shape, in this order, trying
each through the overlay before suggesting it:

1. **Move the loop into its own small function and test it directly**, with
   table cases for the edge that made it spin: empty input, the last
   position, a value at the end of the input.
2. **Bound the loop** so a mutated condition can't spin, and make the bound
   itself killable: add a case that needs exactly that many iterations.
   Otherwise the bound's own `+ 1` or `<` mutants survive as equivalents.
3. **Replace counter loops over ranges with data.** A loop that fills one
   map entry per line, `for line := first; line <= last; line++`, has a
   `line >= last` mutant that never ends when `first == last`. Store the
   `[first, last]` range instead and look a line up with a small function.

A real case, a token scanner:

```go
for {
	pos, tok, lit := s.Scan()
	if tok == token.EOF || file.Offset(pos) > offset {
		return found
	}
	// ...
}
```

Its `tok < token.EOF` and `||` to `&&` mutants loop forever only when
`offset` equals the input length, a deletion at the end of the file: EOF's
offset is then not greater than `offset`, and the mutated test for EOF never
fires. The package tests went from 2 seconds to never finishing. The fix:

- extract `tokenAt(src, offset)` and `tokenText(tok, lit)` and test both
  directly, including `offset == len(src)` and an empty `src`;
- bound the scan with `for range len(src) + 1`, since every token but one is
  at least one byte;
- pin the bound with a case that needs every iteration: `src` `a<b` at offset
  3 needs 4 tokens, because the scanner inserts a zero-width `;` at the end,
  so a bound of `len(src)` returns `b` and `len(src) - 1` returns `<`, and
  both get killed.

**Check each fix the same way you diagnosed it.** With the fix applied (in a
scratch copy or the overlay), apply the mutant again and run the tests under
`timeout 60`: exit status 124 means it still hangs, and a fixed loop makes
the tests **fail** within seconds. Then confirm with gooze itself. gooze
builds its own overlay from the files on disk, so copy the project to a
scratch directory, apply the fix there, run
`gooze run --run '^Func$' ./internal/foo` in the copy, and check the mutant
now ends as `killed`, not `timeout`. Suggest the fix with that result. Never
raise `run.mutation_timeout` or `run.timeout_factor` to make an infinite loop
pass.

## Slow, timing out or failing only in the pipeline

When mutants time out or survive in CI but not locally, reproduce the CI run
instead of guessing. The usual causes:

- **Fewer, slower cores.** A GitHub `ubuntu-latest` runner has 4 vCPUs and
  16 GB. `-p` above the runner's cores, or several gooze jobs sharing one
  machine, makes tests slow enough to time out: those timeouts aren't real.
  Keep `-p` at or below the runner's cores, and with shards, `-p` times the
  shards per machine. (v1.9.0+ `auto` uses Go's `GOMAXPROCS`, which follows
  the CPU affinity and a container's CPU limit, but not other jobs on the
  same machine.) Derived timeouts (v1.9.0+) scale with the
  baseline measured on the runner, so they track a slow runner better than a
  fixed `--mutation-timeout`.
- **Running as root.** In a `golang` container the job runs as root, so tests
  that rely on file permissions skip themselves, and the mutants they would
  kill survive only in CI. Run the job on the runner with
  `actions/setup-go` instead of in the container.
- **Flaky tests.** A test that fails now and then makes a package exit 7 in
  one job and pass in the next. With gooze v1.9.0+, `run.baseline_runs: 3`
  runs each package's tests three times before its mutants and names a test
  that fails in only some runs; report it to be fixed. `run.flaky: skip`
  tests the mutants without it, at the cost of more survivors.
- **The diff run covers more than the change.** See
  [SKILL.md](SKILL.md#narrowed-runs-one-function-some-mutagens-a-branchs-changes):
  editing a test file pulls its whole source file into `--diff`.

**Reproduce under runner-like limits**, in a fresh clone, not the working
copy, so local reports and edits don't leak in. Pin the cores with `taskset`
(Go sizes `GOMAXPROCS` from the CPU affinity) and cap memory with a systemd
scope, then run exactly the workflow's commands, for example for a PR with
sharded diff runs:

```
git clone https://github.com/OWNER/REPO /tmp/ci-repro && cd /tmp/ci-repro && git checkout BRANCH
for i in 0 1 2 3 4 5; do
  taskset -c 0-3 systemd-run --user --scope -p MemoryMax=16G gooze run -p 2 -s $i/6 --diff origin/main ./...
done
gooze report merge -o .gooze-reports/run
gooze report view -o .gooze-reports/run --threshold-diff-total 100
```

**Run it on the exact commit you will push, and push only when the local
gate passes.** Pushing to find out costs a full CI cycle per try; the local
run is minutes. Done this way it reproduced a GitHub run exactly: the same
98.58% score, the same 3 timeouts and the same exit status 3. To test a
commit that isn't pushed yet, clone the local repository and fetch the base
branch from the remote, so `--diff` compares against the real base:

```
git clone /path/to/local/repo /tmp/ci-repro && cd /tmp/ci-repro
git checkout BRANCH
git remote add upstream https://github.com/OWNER/REPO && git fetch upstream main
gooze run -p 2 -s 0/6 --diff upstream/main ./...
```

`taskset` limits the number of cores, not their speed, so a laptop core is
still faster than a runner's. A CPU quota needs the cgroup cpu controller,
which often isn't delegated to users, and Docker runs as root, which brings
back the permission skips above. Treat a local pass as necessary, not as
proof; a timeout that appears only under these limits is a slow test (see
[Slow tests](#slow-tests)), and one that appears without them too is an
infinite loop.

**Shape the pipeline so pull requests stay fast**: run the shards themselves
with `--diff` on pull requests (each shard tests its share of the changed
lines) rather than a separate unsharded diff job next to full shards, and
keep the full sharded run, with the baseline publish, on the default branch.
See the ci-setup skill for the workflow.

## Profiling gooze itself

When generation is slow (the `--estimate` timing above), profile gooze. It
has no profiling flag, so build it from source with a throwaway hook. In a
clone of gooze (`git clone https://github.com/gooze-dev/gooze`), add a file to
package `main`, for example `zz_prof.go`. This one fits v1.9.0, where the
commands live in `internal/controller/cli` and `main.go` wires them; before,
call `cmd.Execute()` from `gooze.dev/pkg/gooze/cmd` instead:

```go
package main

import (
	"os"
	"runtime/pprof"

	"gooze.dev/pkg/gooze/internal/controller/cli"
)

// Throwaway CPU profiling hook: never commit this file.
func init() {
	path := os.Getenv("GOOZE_CPUPROFILE")
	if path == "" {
		return
	}
	f, _ := os.Create(path)
	_ = pprof.StartCPUProfile(f)
	code := cli.Execute(wire(cli.UI()))
	pprof.StopCPUProfile()
	f.Close()
	os.Exit(code)
}
```

Build it, remove the hook straight away, and profile a run in the project
being tested:

```
go build -o /tmp/gooze-prof . && rm zz_prof.go
cd /path/to/project
GOOZE_CPUPROFILE=/tmp/gooze.prof /tmp/gooze-prof run --estimate --no-cache ./...
go tool pprof -top -cum -nodecount=35 /tmp/gooze-prof /tmp/gooze.prof
```

Profile `gooze run` without `--estimate` the same way to include testing, but
most of that time is spent in the `go test` child processes, which this
profile doesn't see; profile the tests as in [Slow tests](#slow-tests).

**Reading `-top`.** `flat` is time spent in the function's own code, `cum` is
the time spent in it and everything it calls. Sorting by `cum` (`-cum`) puts
the call chain on top: `Estimate`, `StreamMutations` and the AST walk near
100% are expected. Look for the first function with a large `cum` that
shouldn't be there, then narrow down with a grep:

```
go tool pprof -top -cum -nodecount=200 /tmp/gooze-prof /tmp/gooze.prof | grep -E 'packageFiles|Parse|Diff'
```

A real reading, from an unreleased change, on gooze's own 70 files:

| Function | cum | What it meant |
|---|---|---|
| `UnifiedDiffer.Diff` | ~27% | the diff of each mutant, the expected main cost |
| `runtime.gcBgMarkWorker` | ~27% | garbage collection: allocation per mutant |
| `packageFiles` → `parser.ParseFile` | 18% | the change re-parsed every file of a package for each source file: a bug, fixed by parsing once per package |

The two hotspots that change had, and their fixes, as patterns to look for:

- **Re-parsing a package's files for every source file.** Cache the parsed
  package per directory, keyed by the files' contents, so a changed file is
  parsed again and an unchanged package never is.
- **Rescanning the whole file for every mutant.** Scan from the mutant's own
  offset (or its node's start), so the cost is the token, not the file.

Together they took generation on gooze from 3.89 to 0.98 seconds.

**Profile before optimizing, and prove the optimization changes nothing.**
Optimize only what the profile names. Then check that the generated mutants
are the same: save the `--estimate` table (per-file mutant counts) from the
old and the new build and diff them, on the project and on a second real
module:

```
/tmp/gooze-old run --estimate --no-cache ./... > /tmp/before.txt
/tmp/gooze-new run --estimate --no-cache ./... > /tmp/after.txt
diff /tmp/before.txt /tmp/after.txt && echo "same mutants"
```

Any difference is a behaviour change, not a speed-up.

**Measure what a speed-up buys before paying for it with churn.** A speed-up
that changes a widely used function signature forces edits to every test file
that calls it, and each edited test file pulls its whole source file into a
`--diff` run (see
[SKILL.md](SKILL.md#narrowed-runs-one-function-some-mutagens-a-branchs-changes)).
One such change pulled 25 old survivors in for a code path that rarely ran.
Prefer an optional interface or a new method next to the old one: keeping
`StreamMutations` as it was and adding `StreamMutationsWith` took the same
change's gate from 127 survivors to 0.

To check a fix to gooze, build both versions, then profile or time the same
command with each, several times. Report a gooze performance problem as an
issue on [gooze-dev/gooze](https://github.com/gooze-dev/gooze/issues) with the
command, the file and mutant counts from `--estimate`, the top of the
profile, and the fix if you measured one; don't present an untested idea as
the fix.

## Tooling gotchas

**A `pgrep -f` wait loop can wait forever.** A script like
`while pgrep -f "gooze run" >/dev/null; do sleep 15; done` matches its own
command line when the pattern appears in it (for example inside `bash -c`),
so it never ends. Wait on the PIDs you started (`wait PID`), on an exit
marker the job writes to its log, or match on something only the job's
command line contains.

### golangci-lint on Go 1.27

gooze's module needs Go 1.27. A `golangci-lint` built with an older Go fails
with `the Go language version (go1.26) used to build golangci-lint is lower
than the targeted Go version`. Run `go install` for it from inside the
module, so the `go.mod` toolchain line picks the right Go (gooze's own
`make install-golangci-lint` does this); running it elsewhere builds it with
the default Go again.
