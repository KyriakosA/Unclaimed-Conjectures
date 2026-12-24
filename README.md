# Unclaimed conjectures

A browser for the 270 open conjectures in [Claude Conjectures](https://conjectures.claude.com),
built for bioengineers and synthetic biologists choosing a project.

Unofficial. Conjecture titles, significance statements, suggested follow-ups, status and
dataset lists come from Anthropic's open catalog, read on 24 December 2026. The
plain-language lines, the grouping and the six entry points were written for this page and
simplify the originals: read the full write-up before building on one.

## Running it

Two static files, no build step: `index.html` fetches `conjectures.json` beside it.
Serve the folder over HTTP (`python3 -m http.server`); opening index.html straight from
disk will not work, because the browser blocks the fetch.

## Refreshing the data

The catalog changes, including which conjectures are being tested. Rebuild
`conjectures.json` from `https://api.anthropic.com/v1/conjectures/<number>`.
