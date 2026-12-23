# vivud

vivud checks Spring configuration files for properties that no `@Value` or `@ConfigurationProperties` reads.

## Why
Renamed properties keep living in `application.yml` and do nothing. Operators then change a value and see no effect. Listing unused keys points at the mistake.

## Install
```sh
sdk install vivud
```

## Usage
```sh
vivud src/main/resources
vivud --classes target/classes
```
```java
var report = Vivud.unusedProperties(Path.of("src/main/resources"));
for (var f : report.findings()) {
    System.out.println(f.file() + ":" + f.line() + " " + f.message());
}
```
vivud returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `vivud src/main/resources` reports:
```
application.yml:44  app.cache.ttl-secs is not read by any bean (did you mean app.cache.ttl-seconds?)
```

## Options
| Flag | What it does |
|---|---|
| `--classes DIR` | compiled classes with metadata |
| `--json` | output findings as JSON |
| `--profiles LIST` | only check these profile files |

## In CI
vivud needs no network access and no running services, which makes it safe for locked-down build agents. Point vivud at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: vivud
      name: vivud
      entry: vivud src/main/resources
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.vivud.toml` file at the repository root, which vivud reads before parsing flags.
```toml
classes = "target/classes"
json = true
```

## Limits
Spring Boot's own properties come from bundled metadata. Properties read through Environment.getProperty are matched by string.
