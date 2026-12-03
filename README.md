# NeuroVSA

**Explainable CI test selection and auditable decisions, built on a deterministic
Hyperdimensional Computing (HDC) toolkit in Go.** NeuroVSA tells you which CI checks a
pull request actually needs, explains why, and records a receipt that anyone can replay
later. Under the hood it is a CPU-only vector symbolic architecture (VSA) library: binary
vectors, associative memory, and replayable decisions. No model downloads or GPU required.

[![CI](https://github.com/JGautam09/NeuroVSA/actions/workflows/ci.yml/badge.svg)](https://github.com/JGautam09/NeuroVSA/actions/workflows/ci.yml)
[![Go 1.22+](https://img.shields.io/badge/Go-1.22%2B-00ADD8?logo=go)](https://go.dev/)
[![Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

[See a real-world example](#a-real-world-example) · [Try check selection](#try-check-selection) ·
[Open RuleGarden](#open-rulegarden) · [Architecture](#architecture) · [Benchmarks](#benchmarks) ·
[FAQ](#faq) · [Contribute](CONTRIBUTING.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/ci-check-selection-dark.svg">
  <img src="docs/images/ci-check-selection-light.svg" width="680"
       alt="Cartoon comparing CI with and without NeuroVSA. Without it, a one-line docs fix runs all eight CI checks and nobody can prove why a check was skipped. With it, nvsa-check recommends only the checks the change needs and keeps a receipt an auditor can verify.">
</picture>

## A real-world example

A payments team keeps one large Go repository. Every pull request runs the whole CI
suite (unit tests, race tests, a cross-compile matrix, API smoke tests), so a one-line
docs fix waits as long as a change to the payment router. Their auditor also asks a
question nobody can answer: *"When a check didn't run, why not, and can you prove the
decision wasn't edited afterwards?"*

With NeuroVSA the team:

1. **Starts in report-only mode.** `nvsa-check` posts which checks each pull request
   needs while every existing CI job keeps running, so the team compares its advice with
   real failures before trusting it.
2. **Keeps a safety net.** A change to a folder no rule covers, or a Git history it cannot
   read, makes the tool recommend the entire suite. It never guesses.
3. **Catches policy mistakes.** `nvsa-check compare -gate` fails a policy change that would
   drop a required check, such as race tests for API code.
4. **Answers the auditor.** Each decision can be saved as a receipt. `nvsa-check verify`
   rebuilds it from the recorded change and policy and must reach the same answer.
5. **Shares knowledge safely.** A platform team can publish a signed pack that suggests
   extra checks to other repositories. Each repository chooses which signers to trust, and
   a pack can add optional checks but never remove a required one.

On the [check-selection benchmark](arena/check-selection/RESULTS.md) (57 held-out labeled
cases from two Go projects, NeuroVSA and go-chi), explicit rules selected 143 check IDs instead of the full
catalog's 288 and omitted no labeled required check. That measures agreement with labeled
cases, not CI minutes saved: measure your own savings in report-only mode first.

| I want to… | Start here |
| --- | --- |
| Understand which CI checks a change calls for | [Try the report-only go-chi example](examples/check-selection/chi/README.md). Keep your existing CI jobs. |
| See what a learned decision used, and what changes when a lesson is removed | [Run RuleGarden](rulegarden/README.md), the browser-based artificial-life sandbox. |
| Use binary vectors, mergeable associative memory, or re-executable decisions from Go | Start in [`core/`](core/) and [`engine/`](engine/); see the [developer guide](docs/developer_guide.md). |
| Reproduce the routing or check-selection measurements | See the [routing arena](arena/README.md) and [test-selection report](arena/check-selection/RESULTS.md). |

## Try check selection

`nvsa-check` is an experimental, local CLI for adding **explainable check recommendations**
to an existing CI workflow. It reads a committed Git diff or a saved change fixture and
returns check IDs and the rules that matched. It does not run tests or decide whether a PR
can merge.

With Go 1.22 or later, from a checkout that contains `cmd/nvsa-check`:

```sh
go build -o ./nvsa-check ./cmd/nvsa-check

./nvsa-check recommend \
  -config arena/check-selection/chi-policy.json \
  -fixture examples/check-selection/chi/middleware-change.json
```

```text
Required: ci-matrix
Optional: middleware-unit
Rule middleware matched ["middleware/request_size_test.go"]
```

If a path is uncovered or Git history cannot be read, the CLI recommends the entire
configured catalog. Repository policy owns required checks. Locally approved, signed packs
can suggest extra optional checks; they cannot remove requirements or suppress fallback.

- [Adopt it in another repo](examples/check-selection/chi/README.md): pinned real Git diff,
  deliberate policy regression, and a report-only GitHub Actions example.
- [CLI reference, receipts, packs, and MCP](docs/check-selection-replay.md): replay a decision,
  restrict signing keys by repo and check ID, and call the evaluator from a local MCP client.

## Open RuleGarden

RuleGarden is a deterministic world with creatures you can **teach**, **inspect**,
**forget**, and merge across exported worlds. **NeuroMesh** merges lesson ledgers and
tombstones; **ProofRoute** records the chosen action and the evidence needed to re-execute it.

```sh
sh web/rulegarden/build.sh
python3 -m http.server 8090 --bind 127.0.0.1 -d web/rulegarden
```

Open [localhost:8090](http://localhost:8090). Place a creature and a predator, then
select the creature to inspect its decision. Open **Check recommendation demo** to see
a separate signed check pack update, conflict, or get revoked without changing the
required check. The [RuleGarden guide](rulegarden/README.md) covers both kinds of
receipts and the optional peer-to-peer features.

## Architecture

```mermaid
flowchart TD
    V["core: binary vectors and seeded encoding"] --> E["engine: associative memory, NeuroMesh, ProofRoute"]
    V --> P["parser: Go AST encoding"]
    E --> W["RuleGarden: simulation and Go WASM"]
    E --> A["WebSocket API and terminal UI"]
    P --> A
    G["Git diff or change fixture"] --> S["checkselect: rules and full-suite fallback"]
    T["Local policy and trusted signed packs"] --> S
    S --> O["nvsa-check: required and optional check IDs"]
    S --> M["Read-only MCP tools"]
    S --> R["Replayable recommendation receipt"]
    W --> D["RuleGarden: check-pack demo"]
    S --> D
    E -. "HDC, benchmark only" .-> B["Check-selection arena"]
    S -. "Rules baseline" .-> B
```

The VSA engine binds vectors with XOR, bundles them by majority vote, rotates them to encode
order, and compares them by Hamming distance. Each 10,000-bit vector uses 1,256 bytes of
packed storage. Live check recommendations use explicit rules.
Its HDC selector is an offline comparison, not part of live recommendations.

[Architecture reference](docs/architecture.md) · [Developer guide](docs/developer_guide.md) ·
[User manual](docs/user_manual.md) · [Signed RuleGarden pack registry](registry/README.md)

## Benchmarks

| Experiment | What the measurements show |
| --- | --- |
| [Check selection](arena/check-selection/RESULTS.md) | On 57 held-out labeled cases, explicit rules selected 143 check IDs vs. 288 for the full catalog and omitted no labeled required checks after fallback. HDC added no coverage and reached 83.3% optional precision, so it remains benchmark-only. |
| [Text routing](arena/routing-refresh/RESULTS.md) | In five paired CPU repeats on Banking77 and CLINC150, HDC had lower median latency and Model2Vec Potion 8M had higher accuracy on both datasets. The Banking77 p99 ranges overlap across repeats. |
| [Vector operations](BENCHMARKS.md) and [dimensionality](docs/DIMENSIONALITY.md) | Reproducible timings and capacity tradeoffs explain why the default remains 10,000 bits. |

## Honest limitations

- HDC matches structure, not semantic intent; use a semantic embedding model for
  open-vocabulary routing.
- Selecting fewer check IDs does **not** establish lower CI runtime or equal defect
  detection. The benchmark measures agreement with labeled cases.
- A check receipt replays a recommendation. It does not attest to Git provenance or
  prove a check ran.

## Build, test, and contribute

```sh
go test -race ./...
go vet ./...
go build ./...
```

For the optional terminal UI, see the [server and UI setup](docs/user_manual.md).
For patches, fork the repo and open a pull request; see [Contributing](CONTRIBUTING.md)
for the workflow and [Security](SECURITY.md) for private reporting. See the
[changelog](CHANGELOG.md) for released and unreleased changes. This is a research toolkit:
interfaces may change and the new check-selection features should start in report-only mode.

## FAQ

**How do I run only the CI checks a pull request needs?**
Point `nvsa-check recommend` at the pull request's Git diff and a small policy file that
maps paths to check IDs. It returns required and optional checks with the rules that
matched, and falls back to the full suite when a path is uncovered. The
[go-chi example](examples/check-selection/chi/README.md) includes a report-only GitHub
Actions workflow.

**Does it replace my CI system or test runner?**
No. It recommends check IDs; your existing CI (GitHub Actions or anything else) still runs
the tests and decides whether a pull request can merge.

**How is this different from test impact analysis tools?**
Decisions come from explicit, reviewable rules rather than an opaque model, and every
recommendation can be saved as a receipt and replayed bit-for-bit later — useful for
audits and compliance reviews.

**What is hyperdimensional computing (HDC), or a vector symbolic architecture (VSA)?**
A way to represent data as very long binary vectors and combine them with simple bitwise
operations (XOR, majority vote, rotation). It is deterministic, fast on a CPU, and easy to
inspect. NeuroVSA implements it from scratch in Go; see the
[architecture reference](docs/architecture.md).

**Do I need a GPU or a machine-learning model?**
No. Everything runs on a CPU with integer and bitwise operations, and nothing is downloaded.

**Is HDC a replacement for neural embeddings or LLMs?**
No. On real intent-classification datasets a small embedding model is more accurate; the
[routing benchmarks](arena/README.md) show exactly where HDC wins (latency, determinism)
and where it loses (understanding meaning).

## License

[Apache License 2.0](LICENSE). Copyright 2026 Jitendra Gautam.
