# Cryptographic assurance gate

`tools/assurance` turns the repository's tests and generated code into a
reproducible release record. It does not claim independent review. It keeps
algorithm availability, automated evidence, and human review as separate
facts.

## Release command

Run the gate from a clean, committed tree with the release compiler on `PATH`:

```sh
tools/assurance run
```

The gate first resolves the dependencies of the package and of every project it
tests, so it runs from a fresh clone or worktree, and has `mach dep verify` hold
what is under `dep/` to the commits `mach.toml` pins. The command fails unless
every required command, manifest, dependency, test, target, profile, and
generated artifact is present. It publishes only a complete run. Partial work
remains in a temporary directory and is removed on exit.

Successful evidence is written to an immutable timestamped directory below
`out/assurance/`. `out/assurance/current` points to the latest complete run.
The gate immediately verifies the published result before returning success.

## Evidence layers

The layers run separately so one kind of evidence cannot stand in for another:

1. Every package and focused test project runs in debug and release mode.
2. Each official-vector test runs alone in both profiles.
3. Each independent or differential test runs alone in both profiles.
4. Each hostile or invalid-input test runs alone in both profiles.
5. Each behavioral zeroization test runs alone in both profiles. A test of
   layers 2 to 5 that skips on the host fails the gate, since it shows nothing.
6. Every constant-time algorithm in `assurance/algorithms.tsv` is recorded as
   accepted by mach's secret-flow checker in the verified build of every
   target and profile. That the checker refuses what it must, among it a
   secret-dependent branch and a table read at a secret index, which is the
   shape the fixed-base comb tables must never take (they read every entry
   under a mask), is checked by mach's own test corpus, in `test/refuse/secret/`
   of the mach repository, which every compiler release runs. So are the
   targets on which mach admits a secret multiply as constant-time hardware,
   which decide where `crypto.internal.word` computes secret products in
   hardware: `test/run/secret/hard_admitted.mach` must build on each of them
   and `test/refuse/secret/hard_target.mach` is refused on the others.
7. Every project is built for every target its manifest declares and both
   profiles with emitted IR, optimized IR and, where the target has a listing,
   assembly. mach verifies the IR of every build.
8. A second clean matrix build must produce byte-identical artifacts.
9. Every wipe the source asks for is in the generated code of every target and
   profile, as `tools/wipes` checks (see below).

`assurance/tests.tsv` binds each focused test to its category, algorithm, and
vector or contract source. `assurance/algorithms.tsv` is the algorithm and
constant-time coverage inventory; its `hardware_multiply` column is `word`
when the algorithm's secret products go through `crypto.internal.word`
(`word.multiply` and `word.multiply_wide`, the processor's multiply where
`$mach.build.ct_mul` admits it as constant time and the bit-serial masked sum
elsewhere) and `none` when the algorithm performs no secret multiply. GHASH
in AES-GCM multiplies carry-less and does not use `word`. `assurance/projects.tsv` is
the complete build matrix. These files are release policy, not advisory
documentation.

## Wipes

A wipe is a `$zeroize`, a call of std's `ct.zeroize`, or a call of a function of
this package named for wiping (`wipe`, `dnit`) that reaches one. mach lowers
`$zeroize` to a kept fill. mirl's IR marks it `#[kept]`, no pass may remove it,
and the mark stays on every store the fill becomes, in whichever function it is
inlined. So a wipe is followed by its mark, not by a call that release code no
longer makes. An ordinary loop of zero stores has no mark, and the optimizer
does remove it when the memory is dead.

`tools/wipes` fails unless, on each target and in each profile:

1. Each module's source has exactly as many wipes as the `wipes` column of
   `assurance/zeroization.tsv` says, and no module has wipes without a row. A
   count is `2,aarch64=5` where an architecture has its own. Removing a wipe
   fails here, and so does adding one, until the policy says so too.
2. Each function named `wipe` reaches a kept fill.
3. Each of those wipes still has a kept store or a wiping call behind it in the
   optimized IR, in every function that holds it and in every inlined copy.
   `assurance/unreachable.tsv` lists the wipes on a path the target can never
   take, with the reason. A row that no longer matches fails too.
4. Each function's assembly stores at least as many zero bytes as its optimized
   IR does, and makes the same wiping calls. This reads the release build
   itself, for every module with `assembly_required` set to `yes`. wasm32 has no
   listing, so its evidence ends at the optimized IR.

Steps 1 to 3 need source positions, which only a build with debug information
has. Debug information changes the code mach emits, so the release profile is
built a second time with it, and both builds have to wipe the same bytes and
make the same wiping calls in every function.

Step 4 counts zero bytes for a function as a whole. A register that happens to
hold zero when it is spilled adds a few, 24 at most and in at most ten functions
of a target, so a lost store no larger than that could hide there. The check
covers the wipes of memory that the language guarantees, not registers.

`tools/wipes linux-x86_64` checks one target by itself in a few seconds, and
`tools/wipes` every target. CI runs the first, and `tools/test-selection`.

## Test selection

`tools/test-selection` fails unless the `tests` artifact collects every test
declared under `src`: a test at the top of its module on every target the
artifact declares, and a test inside a `$if` on at least one of them. The
artifact leaves out uefi and freestanding, which have not the pages and entropy
that the system modules it tests need.

## Machine-readable output

Each evidence directory contains:

- `metadata.tsv` with the Git commit, clean-tree assertion, exact compiler
  binary SHA-256, compiler version, dependency-pin SHA-256, policy SHA-256,
  targets, profiles, and creation time
- `results.tsv` with one result per independent test, build, leakage check, and
  zeroization inspection
- `artifacts.tsv` with the size and SHA-256 of every generated file from the
  second clean build
- `artifacts-pass-a.tsv` with the first clean build for reproducibility review
- `state.tsv` with functional availability, the automated assurance level, and
  independent review as separate columns
- `logs/` with Mach's NDJSON test output and build diagnostics
- `wipes.tsv` with the wipes, kept bytes and wiping calls of each module on
  each target and profile, and the zero bytes its assembly stores
- `generated/` with the inspected optimized IR and assembly
- `evidence.sha256` covering every evidence file

TSV fields never contain tabs or newlines. Test logs retain Mach's native NDJSON
format.

## Freshness and verification

Run:

```sh
tools/assurance verify
```

Verification fails closed when the working tree is dirty, `HEAD` differs, the
compiler binary changes, the dependency pins change or `dep/` differs from them,
policy changes, an evidence file changes, a required status is not `PASS`, review state is conflated with
availability, or a live generated artifact is missing or has a different size
or hash.

Release automation should preserve the complete evidence directory as a build
artifact and must run `tools/assurance verify` immediately before creating a
tag. Copying only `state.tsv` is insufficient because its integrity and
provenance depend on the rest of the directory.

## Assurance state

The public `crypto.assurance.CURRENT` value is a source-only floor and therefore
remains `SCAFFOLD`. The release report can advance its `automated_level` to
`LEAKAGE_TESTED` only after every automated layer passes. This avoids a stale
source constant claiming evidence that is absent on the verifying machine.

`availability` reports whether implementations are callable. The
`independent_review` field reports only third-party review evidence. A
successful automated run does not change `independent_review` from
`NOT_RECORDED`.

## Performance

No test judges wall-clock time: mach's test policy keeps tests deterministic,
so the release gate carries no performance budget. The measurements below
characterize the implementation, and `test/benchmark/` measures AES-GCM on
demand.

On 2026-08-31, nine isolated warm release-profile NIST P-384 verification runs
took 110 through 113 milliseconds, with a 111-millisecond median, on an AMD
Ryzen 7 5800X3D 8-Core Processor with frequency boost disabled and Mach 4.26.5.
On 2026-09-19, with Mach 5.9.0 on the same machine, RSA-PSS with SHA-256 on
OpenSSL-generated 2048 and 3072-bit keys signed in 13.5 and 42 milliseconds and
verified in 0.32 and 0.66 milliseconds. Signing runs the private exponent
through a masked-scan windowed exponentiation, so its cost is the constant-time
cost of the full exponent width, not a fast path.

On 2026-12-24, with Mach 8.24.5 on the same machine, one AES-128-GCM record under
a context took, in nanoseconds:

| record | seal, wide | open, wide | seal, hardware | open, hardware |
| --- | ---: | ---: | ---: | ---: |
| 64 bytes | 130 | 127 | 134 | 129 |
| 1200 bytes | 342 | 314 | 469 | 441 |
| 16 KiB | 2,753 | 2,701 | 4,694 | 4,640 |

Expanding a key for one AES block took 0.73 microseconds.
