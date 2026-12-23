# sifiz

sifiz audits CORS configurations for responses that reflect any Origin with credentials allowed.

## Why
Echoing the request's Origin into `Access-Control-Allow-Origin` with `Allow-Credentials: true` lets any site read user data. It is a common shortcut in API code. The audit sends test origins and reads the responses.

## Install
```sh
pipx install sifiz
```

## Usage
```sh
sifiz https://api.staging.example.test/me
sifiz --urls api-urls.txt
```
```python
import sifiz

report = sifiz.reflected_origins("https://api.staging.example.test/me")
if report.findings:
    raise SystemExit(report.summary())
```
sifiz returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `sifiz https://api.staging.example.test/me` meets this mistake, the report reads:
```
/me  reflects Origin "https://evil.test" with Access-Control-Allow-Credentials: true
```

## Options
| Flag | What it does |
|---|---|
| `--urls FILE` | endpoints to test |
| `--origins LIST` | origins to send |
| `--json` | output findings as JSON |

## In CI
sifiz needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run sifiz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: sifiz
      name: sifiz
      entry: sifiz https://api.staging.example.test/me
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.sifiz]`, so local runs and CI use the same settings.
```toml
[tool.sifiz]
urls = "api-urls.txt"
json = true
```

## Limits
Only run it against servers you are allowed to test.
