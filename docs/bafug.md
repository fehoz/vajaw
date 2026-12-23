# bafug

bafug is a validator that detects SSH `authorized_keys` files with weak key types or old RSA sizes.

## Why
DSA keys and RSA keys under 2048 bits are no longer safe. They tend to stay in `authorized_keys` for years. The check lists each weak key with its comment.

## Install
```sh
pip install bafug
```

## Usage
```sh
bafug ~/.ssh/authorized_keys
bafug --min-rsa 3072 /home/*/.ssh/authorized_keys
```
```python
import bafug

report = bafug.weak_keys("~/.ssh/authorized_keys")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps bafug easy to wire into scripts. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `bafug ~/.ssh/authorized_keys` reports:
```
authorized_keys:4  ssh-rsa 1024-bit key "deploy@old-ci" is too weak
```

## Options
| Flag | What it does |
|---|---|
| `--min-rsa BITS` | smallest RSA size allowed |
| `--json` | output findings as JSON |
| `--options` | also flag keys without from= restrictions |

## In CI
bafug works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run bafug as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: bafug
      name: bafug
      entry: bafug ~/.ssh/authorized_keys
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.bafug]`, so local runs and CI use the same settings.
```toml
[tool.bafug]
min_rsa = 3072
json = true
options = true
```

## Limits
It reads key types and sizes only. Certificates are checked by their key.
