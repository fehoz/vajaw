# nuvob

nuvob detects Java resources like streams and connections opened without try-with-resources.

## Why
Unclosed connections leak until the pool is empty and requests hang. The leak only shows up under load. Try-with-resources closes them on every path.

## Install
```sh
curl -fsSLo nuvob.jar https://repo1.maven.org/maven2/dev/nuvob/nuvob-cli/1.4.0/nuvob-cli-1.4.0.jar
```

## Usage
```sh
nuvob src/main/java
nuvob --types java.sql.Connection,java.io.InputStream src/
```
```java
var report = Nuvob.unclosedResources(Path.of("src/main/java"));
for (var f : report.findings()) {
    System.out.println(f.file() + ":" + f.line() + " " + f.message());
}
```
When nuvob detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `nuvob src/main/java` on a tree with this mistake prints a line like:
```
ReportDao.java:64  Connection from dataSource.getConnection() is not closed on exception paths
```

## Options
| Flag | What it does |
|---|---|
| `--types LIST` | classes treated as resources |
| `--json` | output findings as JSON |
| `--fields-ok` | skip resources stored in fields |

## In CI
Because it only parses the files, nuvob gives the same answer on a laptop and on a build server. nuvob is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: nuvob
      name: nuvob
      entry: nuvob src/main/java
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.nuvob.toml` file at the repository root, which nuvob reads before parsing flags.
```toml
types = "java.sql.Connection,java.io.InputStream"
json = true
fields_ok = true
```

## Limits
Resources passed to other methods are assumed to be closed there.
