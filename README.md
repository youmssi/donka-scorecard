![donka-scorecard](.github/assets/banner.svg)

<h1 align="center">donka-scorecard</h1>

<p align="center">
    Build an explainable statistical scorecard and export it as a Donka pack
</p>

<p align="center">
    <a href="https://github.com/youmssi/donka-scorecard/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/youmssi/donka-scorecard/ci.yml?branch=develop&label=CI" alt="CI"/></a>
    <a href="https://scorecard.dev/viewer/?uri=github.com/youmssi/donka-scorecard"><img src="https://api.securityscorecards.dev/projects/github.com/youmssi/donka-scorecard/badge" alt="OpenSSF Scorecard"/></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/licence-Apache--2.0-1d4f91" alt="Licence: Apache-2.0"/></a>
    <a href="pyproject.toml"><img src="https://img.shields.io/badge/python-3.11%20%C2%B7%203.12%20%C2%B7%203.13-3776ab?logo=python&logoColor=white" alt="Python 3.11 to 3.13"/></a>
    <a href="https://github.com/guillermo-navas-palencia/optbinning"><img src="https://img.shields.io/badge/OptBinning-1.0-1d4f91" alt="OptBinning 1.0"/></a>
    <a href="https://github.com/youmssi/donka"><img src="https://img.shields.io/badge/part%20of-Donka-1d4f91" alt="Part of Donka"/></a>
</p>

<p align="center">
    <a href="https://github.com/youmssi/donka-docs">Documentation</a> ·
    <a href="https://github.com/youmssi/donka/blob/develop/packs/README.md">Packs</a> ·
    <a href="CONTRIBUTING.md">Contributing</a> ·
    <a href="SECURITY.md">Security</a> ·
    <a href="LICENSE">Licence</a>
</p>

## Introduction

donka-scorecard builds a binary statistical scorecard with
[OptBinning](https://github.com/guillermo-navas-palencia/optbinning) and exports it as a Donka
pack (format v1), ready to import into [Donka Studio](https://github.com/youmssi/donka). It runs on
the data scientist's machine: training data is not uploaded to Studio or copied into the pack.

## Features

- **Explainable points**: binned features and a logistic regression turned into points per bin
- **An honest report**: Gini and KS on an out-of-time window, bin counts, sample sizes and the
  limits of accepted-only data
- **A pack Studio checks**: the decision graph, its input contract and sample scenarios that
  Studio runs on import
- **Nothing leaves the machine**: no upload, and no training row in the pack beyond the sample
  scenarios drawn from the out-of-time window

## How it fits

```
CSV + config ──▶ donka-scorecard ──▶ pack (graph, contract, scenarios) + model report
                                         │
                                         ▼
                     Donka Studio: Projects → From a pack → test, approve, release
```

## Quick start

```sh
uv sync --extra dev
uv run donka-scorecard build examples/config.json
```

The example writes `examples/dist/statistical-scorecard-example/` and
`examples/model-report.json`. Import that directory or zip its contents and use Studio's
**Projects → From a pack → Pack file** flow. Studio evaluates the generated sample scenarios
against the imported graph. The example data is deterministic synthetic data and the example
policy must not be used for lending.

## Configuration

The version-1 JSON config names a CSV file, binary target and labels, development and out-of-time
date windows, and the feature list. Each feature has a unique lowercase name, a source column,
an input field, and `numeric` or `categorical` type. Categorical features also list the allowed
input values. Binning sizes and points scaling are explicit. Keep input field names and allowed
values aligned with the source application contract.

The development window fits bins and logistic regression. The later out-of-time window measures
Gini and KS and supplies real rows to the pass scenarios. The report includes bin counts and
points, target/window metadata, sample sizes, and accepted-only/small-sample limitations. A run
stops before fitting when development has fewer bad outcomes than `minimum_bad_outcomes`.

## Boundaries

This tool does not perform reject inference, upload data, or promote releases. A lender must
validate target definitions, representativeness, fairness, calibration, performance, local
regulations, and policy thresholds before use. Use synthetic or approved local data and keep
training files out of version control.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Stories live in the
[Studio backlog](https://github.com/youmssi/donka/tree/develop/docs/backlog).

```sh
uv sync --extra dev
uv run ruff check .
uv run pytest
```

## License

Apache-2.0, see [LICENSE](LICENSE).
