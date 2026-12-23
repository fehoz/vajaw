# vajaw

vajaw is a small TypeScript tool for list indent on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

vajaw: compact md utility for list indent (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about list indent
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vajaw/releases) and [wiki](https://github.com/fehoz/vajaw/wiki)

## Why

Two details cause most bugs here. First, HTML blocks inside Markdown switch the parser into a different mode. Second, setext headings (underlined with === or ---) are easy to miss with a regex.

## Usage

```sh
npx vajaw input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/vajaw
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
vajaw: file 1: ok - HTML blocks inside Markdown switch the parser into a differe
vajaw: file 2: warn - setext headings (underlined with === or ---) are easy to mis
vajaw: file 3: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
vajaw: file 4: warn - trailing double spaces create hard line breaks that editors 
vajaw: file 5: warn - heading anchors differ between renderers when titles contain
vajaw: file 6: fix - fenced code blocks can use backticks or tildes, and the fenc
vajaw: file 7: fix - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Related docs

- https://raw.githubusercontent.com/gomyx/mibos/main/docs/vobur.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/wunet.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/gomat.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/ritub.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/b21_41.md
- https://raw.githubusercontent.com/gomyx/covog/main/USAGE.md
- https://raw.githubusercontent.com/gomyx/tucow/main/DESIGN.md

## Docs files

- https://raw.githubusercontent.com/gomyx/covog/main/docs/fomat.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/lazut.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/semup.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/mapud.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/gukof.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/lovik.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/tibaf.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/gigup.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/zefev.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/vitos.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/numax.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/suder.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/rogix.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/nusip.md
- https://raw.githubusercontent.com/gomyx/vufif/main/docs/bebuf.md
- https://raw.githubusercontent.com/gomyx/weruf/main/docs/nizor.md
- https://raw.githubusercontent.com/gomyx/weruf/main/docs/tatos.md
- https://raw.githubusercontent.com/fehoz/vajaw/main/docs/dapeb.md
