# nokif

nokif is a linter that detects GraphQL schemas with fields deprecated without a reason or a replacement.

## Why
`@deprecated` without a reason leaves clients guessing what to use. Tools show only "deprecated" and teams keep using the field. The check requires a reason that names a replacement.

## Install
```sh
npm install -g nokif
```

## Usage
```sh
nokif schema.graphql
nokif --pattern "Use \\w+" src/schema/
```
```typescript
import { deprecations } from "nokif";

for (const f of await deprecations("schema.graphql")) {
  console.warn(f.rule, f.location, f.message);
}
```
When nokif detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `nokif schema.graphql` reports:
```
schema.graphql:88  User.fullName is @deprecated with no reason
```

## Options
| Flag | What it does |
|---|---|
| `--pattern RE` | text the reason must match |
| `--json` | output findings as JSON |
| `--age` | flag deprecated fields older than a date in the reason |

## In CI
nokif is quick enough to run on every push, and it only reads files, so it never changes what it audits. Running nokif in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: nokif
  run: nokif schema.graphql
```

## Configuration
Defaults can live in a `.nokifrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "pattern": "Use \\w+",
  "json": true,
  "age": true
}
```

## Limits
Schemas built in code must be printed to SDL first.
