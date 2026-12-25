# donka-scorecard

[![CI](https://img.shields.io/github/actions/workflow/status/youmssi/donka-scorecard/ci.yml?branch=develop&label=CI)](https://github.com/youmssi/donka-scorecard/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/youmssi/donka-scorecard/badge)](https://scorecard.dev/viewer/?uri=github.com/youmssi/donka-scorecard)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-1d4f91)](LICENSE)
[![Python 3.11 to 3.13](https://img.shields.io/badge/python-3.11%20%C2%B7%203.12%20%C2%B7%203.13-3776ab?logo=python&logoColor=white)](pyproject.toml)
[![Part of Donka](https://img.shields.io/badge/part%20of-Donka-1d4f91)](https://github.com/youmssi/donka)

[Documentation](https://github.com/youmssi/donka-docs) · [Packs](https://github.com/youmssi/donka/blob/develop/packs/README.md) ·
[Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Licence](LICENSE)

Build a binary statistical scorecard with [OptBinning](https://github.com/guillermo-navas-palencia/optbinning)
and export it as a Donka pack (format v1). The tool runs on the data scientist's machine;
training data is not uploaded to Studio or copied into the generated pack.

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

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under Apache-2.0.
