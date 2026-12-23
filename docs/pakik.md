# pakik

pakik detects nginx `add_header` lines in nested blocks that drop headers set at the server level.

## Why
nginx does not inherit add_header from outer blocks if an inner block has its own. A location that adds one header silently loses all security headers. The check lists the headers lost per location.

## Install
```sh
pipx install pakik
```

## Usage
```sh
pakik /etc/nginx/nginx.conf
pakik conf.d/
```
```python
import pakik

report = pakik.lost_headers("/etc/nginx/nginx.conf")
if report.findings:
    raise SystemExit(report.summary())
```
pakik returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `pakik /etc/nginx/nginx.conf` meets this mistake, the report reads:
```
conf.d/site.conf:40  location /static adds Cache-Control; loses Strict-Transport-Security, X-Frame-Options from server
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--include` | follow include directives |
| `--headers LIST` | only report these headers |

## In CI
Point pakik at a single file while editing, or at the repository root in CI to audit everything at once. pakik works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: pakik
  run: pakik /etc/nginx/nginx.conf
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.pakik]`, so local runs and CI use the same settings.
```toml
[tool.pakik]
json = true
include = true
```

## Limits
The headers-more module is treated like add_header.
