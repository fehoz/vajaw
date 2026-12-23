# zudop

zudop checks `.editorconfig` files for section globs that match no file in the repository.

## Why
EditorConfig sections are easy to write with the wrong glob, such as `[*.{js, ts}]` with a space. The rule then silently applies to nothing, and people wonder why their editor ignores it. Listing dead sections makes these mistakes obvious.

## Install
```sh
go install github.com/zudop-dev/zudop/cmd/zudop@latest
```

## Usage
```sh
zudop .
zudop --root src/
```
```go
findings, err := zudop.DeadSections(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
zudop exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `zudop .` on a tree with this mistake prints a line like:
```
.editorconfig:21  section [*.{js, ts}] matches 0 files; spaces inside braces are literal
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | evaluate globs from this directory |
| `--unknown-keys` | also flag property names EditorConfig does not define |
| `--json` | output findings as JSON |

## In CI
zudop is quick enough to run on every push, and it only reads files, so it never changes what it audits. Because it only parses the files, zudop gives the same answer on a laptop and on a build server.
```yaml
- name: zudop
  run: zudop .
```

## Configuration
Defaults can live in a `.zudop.toml` file at the repository root, which zudop reads before parsing flags.
```toml
root = "src/"
unknown_keys = true
json = true
```

## Limits
Files ignored by git are not counted as matches. Nested `.editorconfig` files are checked one at a time.
