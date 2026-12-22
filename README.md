# poliz

HTTP request replay tool: poliz takes requests captured in a browser HAR file and sends selected ones again with changes.

## From capture to reproduction

A bug appears after a particular sequence of requests with a particular set of headers. Copying them one at a time as curl commands loses the order, and the session cookie expires halfway through. Working from the archive keeps the whole exchange together.

## Usage

```sh
poliz list session.har
poliz send session.har --match '/api/cart' --host staging.local
poliz send session.har --set 'header:Authorization=Bearer $TOKEN' --diff
```

`list` numbers each request with its method, status, size and time. Selection works by number, range or pattern.

## Safety first

Only GET and HEAD requests are sent unless `--allow-write` is given. Replaying a captured POST can place a second order or delete something again. Requests are also never sent to the original host unless `--original-host` is passed, so the default failure mode is a refusal.

## Changing requests

`--set` overrides a header, query parameter or JSON body field. Values may refer to environment variables, so tokens stay out of your shell history when the reference is single quoted. `--drop` removes a header, which is the quick way to find out which one the server actually depends on.

## Comparing responses

With `--diff`, each new response is compared with the recorded one: status, selected headers and body. JSON bodies are compared structurally, and fields that always change such as timestamps can be ignored by path. The result is a short report of real behavioural differences.

## Carrying values forward

A login response often supplies an identifier that later requests need. `--extract name=body.data.id` captures it and `{name}` in subsequent requests is replaced, including inside recorded URLs when the old value is found there. Without this a replay fails at the second step for reasons unrelated to the bug.

## Handling the file

A HAR contains cookies and tokens in clear text. `poliz scrub` writes a copy with authorisation headers, cookies and common secret fields replaced, which is the version to attach to a ticket. Response bodies may still hold personal data, so read it before sending.

## Timing

Requests are sent one after another by default. `--preserve-timing` reproduces the original gaps, useful for bugs that depend on overlapping calls, and `--parallel` reproduces the concurrency recorded in the capture. It is not a load testing tool and caps repetition at one hundred.

## Exit status

It exits 0 if every sent request matched expectations, 1 if any differed and 2 if the archive could not be parsed.

## Large captures

A browsing session can hold thousands of entries, mostly images, fonts and analytics beacons. `--api-only` keeps requests whose response was JSON or XML, which usually reduces the list to the handful that matter.

## Exporting

`poliz curl 12` prints a single entry as a curl command with secrets replaced by variable references, convenient for pasting into a bug report. The order of headers is kept as recorded.

## Installing

It is a small command with no browser extension to add.

## Scripted use

All commands accept `--json`, so results can be collected and compared by another program.
