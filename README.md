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

donka-scorecard is a command-line tool for data scientists. From a CSV of past outcomes and a
JSON config, it bins the features with
[OptBinning](https://github.com/guillermo-navas-palencia/optbinning), fits a logistic regression,
turns it into points per bin, measures it on a later out-of-time window and writes a model
report. It runs on the data scientist's machine: training data is not uploaded anywhere or
copied into what it produces.

What it produces is a Donka pack (format v1): the scorecard as a decision graph, its input
contract and sample scenarios, ready to import into
[Donka Studio](https://github.com/youmssi/donka), the business rules management system, where
the scorecard is tested, approved and released like any other rule.

## Features

- **Explainable points**: binned features and a logistic regression turned into points per bin
- **An honest report**: Gini and KS on an out-of-time window, bin counts, sample sizes and the
  limits of accepted-only data
- **A pack Studio checks**: the decision graph, its input contract and sample scenarios that
  Studio runs on import
- **Nothing leaves the machine**: no upload, and no training row in the pack beyond the sample
  scenarios drawn from the out-of-time window

## How it fits

The tool stops at the pack: it calls no Donka service. Studio checks the pack on import, and the
released scorecard is served by the [Donka Runtime](https://github.com/youmssi/donka-runtime).

```mermaid
flowchart LR
    csv["CSV of past outcomes<br/>+ JSON config"] --> tool
    subgraph tool["donka-scorecard · this repository"]
        bin["Binning<br/>OptBinning"] --> fit["Logistic regression<br/>and points"]
        fit --> check["Out-of-time<br/>Gini and KS"]
    end
    tool --> pack["Pack<br/>graph, contract, scenarios"]
    tool --> report["Model report"]
    pack -- "Projects → From a pack" --> studio["Donka Studio"]
    studio -- "released scorecard" --> runtime["Donka Runtime"]
    style tool fill:#e8eef7,stroke:#1d4f91,stroke-width:2px
```

## Stack

| Part | Technology |
| --- | --- |
| Language | Python 3.11 to 3.13, managed with uv |
| Modelling | OptBinning 1.1, scikit-learn 1.9, pandas 3 |
| Pack checks | jsonschema, against the pack format |
| Quality | ruff, pytest with a 70% coverage floor |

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
