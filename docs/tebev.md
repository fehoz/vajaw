# tebev

tebev checks Vercel and Netlify config files for redirects and rewrites shadowed by earlier rules.

## Why
Rules are matched in order, so a broad rule early on hides a specific one later. The specific redirect never runs. The check finds rules that can never match.

## Install
```sh
npm install -g tebev
```

## Usage
```sh
tebev vercel.json
tebev netlify.toml public/_redirects
```
```javascript
import { shadowedRules } from "tebev";

const report = await shadowedRules("vercel.json");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps tebev easy to wire into scripts. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `tebev vercel.json` on a tree with this mistake prints a line like:
```
vercel.json: redirect "/docs/old-page" (rule 7) is shadowed by "/docs/:path*" (rule 3)
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--test PATH` | show which rule matches a sample path |
| `--platform NAME` | vercel or netlify |

## In CI
Most teams run tebev as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. tebev works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: tebev
      name: tebev
      entry: tebev vercel.json
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.tebevrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "json": true
}
```

## Limits
Header and condition matching are approximate.
