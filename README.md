# Unclaimed conjectures

A browser for the open conjectures in [Claude Conjectures](https://conjectures.claude.com),
built for bioengineers and synthetic biologists choosing a project.

Unofficial. Conjecture titles, significance statements, methods, limitations, suggested
follow-ups, status and dataset lists all come from Anthropic's open catalog. The
plain-language lines, the grouping, the search terms and the six entry points were written
for this page and simplify the originals: read the full write-up before building on one.

## Files

Six files, all at the repository root, no build step:

| file | what it holds |
| --- | --- |
| `index.html` | the whole page: layout, drawings, behaviour |
| `conjectures.json` | one record per conjecture: title, plain-language line, status, significance, follow-up questions, dataset names, access flags |
| `accessions.json` | the public accession numbers per conjecture, grouped by dataset |
| `starters.json` | the catalog's own method steps and limitation paragraphs |
| `queries.json` | two search terms per conjecture and a flag for whether they are distinctive enough to be worth searching |
| `meta.json` | the date the catalog was last read, shown in the page header |

`index.html` fetches the other five by relative path, so serve the folder over HTTP
(`python3 -m http.server`). Opening index.html straight from disk will not work, because
the browser blocks those fetches.

## Refreshing

The catalog changes, including which conjectures are being tested. Rebuild the data files
from `https://api.anthropic.com/v1/conjectures` and
`https://api.anthropic.com/v1/conjectures/<number>`. Keep the hand-written
plain-language lines and groupings in `conjectures.json`, which cannot be regenerated
from the API.
