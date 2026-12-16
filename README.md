# jacit

Need cookie flags for HTTP exchanges without pulling in a framework? jacit does that one job in plain Python.

jacit: compact http utility for cookie flags (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cookie flags
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jacit/releases) and [wiki](https://github.com/fehoz/jacit/wiki)

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, a CORS preflight is only sent for non-simple methods or headers.

## Usage

```sh
python -m jacit input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/jacit
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code.

## Example report

```
jacit: request 1: warn - a 304 response carries no body, so validators matter
jacit: request 2: fix - a CORS preflight is only sent for non-simple methods or head
jacit: request 3: fix - header names are case-insensitive but some proxies still man
jacit: request 4: warn - Vary: Origin is needed when the allowed origin depends on th
jacit: request 5: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
jacit: request 6: ok - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
