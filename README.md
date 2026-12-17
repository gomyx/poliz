# poliz

poliz handles alpn scan for TLS certificates with no configuration and no third-party packages.

poliz - alpn scan for TLS certificates, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alpn scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/poliz/releases) and [wiki](https://github.com/gomyx/poliz/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/poliz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m poliz sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
poliz [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
poliz [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
poliz [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
poliz [note] certificate #4: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
