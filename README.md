# julia-benchmark-action

Shared CI for Julia package benchmarks. A reusable workflow runs a
[BenchmarkTools](https://github.com/JuliaCI/BenchmarkTools.jl) suite on every push
and pull request, compares a PR against its base on the same runner, and publishes
a trend dashboard to GitHub Pages.

One copy of the runner, comparison, and dashboard lives here. A consuming repo
provides only its suite.

## What it does

- **Push to the default branch**: runs the suite, appends the result to the
  `gh-pages` branch under `benchmarks/results/`, rebuilds the index, and publishes
  the dashboard.
- **Pull request**: runs the suite on the PR head and on the base commit (same
  runner, to neutralise hardware variance), writes a Markdown comparison to the job
  summary, and posts a single link comment on the PR.
- **Dashboard**: a static page at `https://<owner>.github.io/<repo>/benchmarks/`
  that fetches the stored JSON and charts each benchmark over time.

## Use it

Add `.github/workflows/benchmark.yml` to your repo:

```yaml
name: Benchmark

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  benchmark:
    uses: MichaelHatherly/julia-benchmark-action/.github/workflows/benchmark.yml@v1
    permissions:
      contents: write
      pull-requests: write
```

Then add a benchmark project to your repo at `benchmark/`:

- `benchmark/Project.toml` — depends on `BenchmarkTools`, `JSON`, and your package.
- `benchmark/benchmarks.jl` — defines `const SUITE = BenchmarkTools.BenchmarkGroup()`
  and populates it.

A minimal suite:

```julia
import BenchmarkTools
import MyPackage

const SUITE = BenchmarkTools.BenchmarkGroup()
SUITE["parse"] = BenchmarkTools.@benchmarkable MyPackage.parse("input")
```

The dashboard publishes to GitHub Pages from the `gh-pages` branch. Enable Pages
for that branch once in repository settings.

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `julia-version` | `'1'` | Julia version to run under. |
| `project` | `benchmark` | Path to the benchmark project. |
| `develop-path` | `'.'` | Path to the package developed into the project. |
| `timeout-minutes` | `50` | Job timeout. |

## Suite contract

`benchmarks.jl` runs under the benchmark project with the package available. It
must define `SUITE`. Nested `BenchmarkGroup`s flatten to slash-joined keys
(`parse/julia`), which become the dashboard's benchmark names.
