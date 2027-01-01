# Releasepult Check

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Official GitHub Action for **Releasepult**: CRA-oriented CycloneDX & SPDX SBOM, VEX and lockfile validation, 100 % local and offline, using the public container image [`ghcr.io/klippstein-digital/releasepult-cli`](https://github.com/orgs/klippstein-digital/packages/container/package/releasepult-cli).

> **Technical guidance only — explicitly not legal advice.**
> Technische Orientierungshilfe – ausdrücklich keine Rechtsberatung.

Website: <https://www.releasepult.com> · API docs: <https://www.releasepult.com/api-docs/>

This repository contains only the Action wrapper. The CLI runs from the public image `ghcr.io/klippstein-digital/releasepult-cli:v1.1.0` (pinned by default); no source checkout is needed.

## Usage

```yaml
name: Releasepult
on: [push, pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: klippstein-digital/releasepult-action@v1
        with:
          file: sbom.cdx.json
          profile: bsi-2.1,cisa-2026
          fail-on: error
          lang: en
```

Upload the SARIF report to GitHub code scanning:

```yaml
      - uses: klippstein-digital/releasepult-action@v1
        id: releasepult
        with:
          file: sbom.cdx.json
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: ${{ steps.releasepult.outputs.sarif-file }}
```

Pin a different CLI image tag:

```yaml
      - uses: klippstein-digital/releasepult-action@v1
        with:
          file: sbom.cdx.json
          image-tag: v1.1.0
```

Optional Plus archive upload (token from the environment, never logged):

```yaml
      - uses: klippstein-digital/releasepult-action@v1
        env:
          RELEASEPULT_API_TOKEN: ${{ secrets.RELEASEPULT_API_TOKEN }}
        with:
          file: sbom.cdx.json
          upload: "true"
          endpoint: https://www.releasepult.com
          product-id: "1"
          version: "1.2.3"
```

The Action needs a Linux runner with Docker (for example `ubuntu-latest`).

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `file` | yes | | Path to the SBOM (CycloneDX or SPDX, JSON or XML), VEX document or lockfile |
| `profile` | no | `bsi-2.1,cisa-2026` | Check profiles (aliases or pinned IDs, comma-separated) |
| `fail-on` | no | `error` | `error` or `warning` |
| `lang` | no | `en` | Finding language: `de`, `en`, `fr`, `es`, `it` |
| `sarif` | no | `releasepult.sarif` | SARIF output file |
| `junit` | no | `releasepult.junit.xml` | JUnit output file |
| `image-tag` | no | `v1.1.0` | Tag of `ghcr.io/klippstein-digital/releasepult-cli` |
| `upload` | no | `false` | Set to `true` for the optional Plus archive upload |
| `endpoint` | no | | API base URL for the upload |
| `product-id` | no | | Product ID for the upload |
| `version` | no | | Release version for the upload |
| `placed-on-market` | no | | Placed on market (YYYY-MM-DD) |
| `support-until` | no | | Support end (YYYY-MM-DD) |

## Outputs

| Output | Description |
| --- | --- |
| `verdict` | `pass`, `warn` or `fail` |
| `exit-code` | `0` pass/warn, `1` fail, `2` usage or input error |
| `sarif-file` | Path to the SARIF file |
| `junit-file` | Path to the JUnit file |

A green result is not a CRA conformity certificate.

## License

Apache-2.0. Copyright 2026 Klippstein Digital. See [LICENSE](LICENSE).
