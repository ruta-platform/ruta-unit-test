# Ruta BSL Unit Tests — GitHub Action

Run 1C / Ruta BSL unit tests in GitHub Actions using the prebuilt [`ruta-test`](https://github.com/ruta-platform/rust-monorepo) binary — fast, zero-dependency, isolated VM execution with JUnit XML, JSON reports, and inline PR annotations.

## Quick Start

```yaml
name: BSL Unit Tests

on: [push, pull_request]

jobs:
  bsl-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run BSL unit tests
        uses: ruta-platform/ruta-unit-test@v0.1.0
        with:
          paths: tests/bsl
          junit: reports/junit.xml
          locale: uk
```

## Setup-Only Mode

Install `ruta-test` into `PATH` without running tests immediately, then invoke it in subsequent steps:

```yaml
steps:
  - uses: actions/checkout@v4

  - name: Setup ruta-test
    uses: ruta-platform/ruta-unit-test@v0.1.0
    with:
      setup-only: true

  - name: Run filtered suite
    run: ruta-test tests/bsl --filter "Math" --json reports/bsl.json
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | Release version to install (e.g. `0.1.0`, `v0.1.0`, or `latest`) |
| `setup-only` | `false` | Only install `ruta-test` into `PATH` without running tests |
| `paths` | `.` | Space- or newline-separated paths to `.bsl` test files or directories |
| `filter` | `""` | Run only tests matching substring (`Suite::Test`) |
| `format` | `text` | Stdout format: `text`, `json`, or `junit` |
| `junit` | `""` | File path to write JUnit XML report |
| `json` | `""` | File path to write JSON report |
| `lang` | `en` | Source language of the test modules (`en` or `ru`) |
| `session-lang` | `""` | Session language for value formatting (`en`, `ru`, or `uk`) |
| `locale` | `en` | Error message locale: `en` or `uk` |
| `jobs` | `""` | Number of parallel worker threads |
| `max-steps` | `""` | Max VM steps per test (default: `1000000`) |
| `max-depth` | `""` | Max call stack depth (default: `256`) |
| `pass-with-no-tests` | `false` | Exit `0` when no tests are discovered |
| `github-actions` | `true` | Emit GitHub Actions `::error` annotations on failures |
| `token` | `${{ github.token }}` | GitHub token for GitHub Releases API requests |

## Outputs

| Output | Description |
| --- | --- |
| `version` | Resolved version of `ruta-test` that was installed |
| `bin-path` | Absolute path to the installed `ruta-test` binary |

## Supported Platforms

- Linux `x86_64` (`x86_64-unknown-linux-musl`, static)
- Linux `arm64` (`aarch64-unknown-linux-musl`, static)
- macOS `arm64` (`aarch64-apple-darwin`)
- macOS `x86_64` (`x86_64-apple-darwin`)
- Windows `x86_64` (`x86_64-pc-windows-msvc`)

## License

MIT — see [LICENSE](LICENSE).
