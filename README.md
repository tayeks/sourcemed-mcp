# SourceMed MCP server

[![tayeks/sourcemed-mcp MCP server](https://glama.ai/mcp/servers/tayeks/sourcemed-mcp/badges/score.svg)](https://glama.ai/mcp/servers/tayeks/sourcemed-mcp)

An MCP (Model Context Protocol) server for [SourceMed](https://sourcemed.io/)
— source-verified medical evidence for agents. Every shelf is one clinical
question, answered by its references — the published studies behind the
answer, each checked against its source (PMID/DOI) before display.
SourceMed is the human-medicine sibling of
[VetMed](https://veterinarymed.io/).

**The library today (2026-12-02): 12,252 shelves and 40,117 checked
evidence cards** — each shelf answers one clinical question and carries
permanent numbering, so a citation to a shelf stays valid. The server is
hosted and remote-first: there is nothing to install. The tools query the
live site, so what they serve is always current even as the counts rise.

SourceMed is an educational resource, not medical advice; decisions rest
with the treating clinician.

The server is **read-only**. No account, API key, or credentials are needed.

## Remote endpoint

```
https://sourcemed.io/mcp
```

Streamable HTTP transport, no authentication.

## Tools

| Tool | What it does |
| --- | --- |
| `ask_sourcemed(question)` | Ask a clinical-evidence question. Returns the source-verified shelves that answer it — full shelf records with citations — or reports the question as not covered. |
| `search_shelves(query, pmid?, doi?)` | Search shelves by keyword, or look a study up by its PubMed ID or DOI. Paginated results with total hit counts. |
| `get_shelf(n)` | Read one shelf in full by its permanent number: question, balance of the evidence, MeSH terms, and every reference with its source. |
| `list_shelves(offset?, limit?)` | List the shelves currently available on SourceMed, with titles, browse areas, and reference counts. |
| `get_recent_updates(limit?)` | The library's recent changes: shelves added, corrections applied, and verdict-stamp changes, newest first. The same feed is published at https://sourcemed.io/updates.json. |

## Connect it to an MCP client

This repository carries a ready `.mcp.json` with the configuration below.
For any MCP client that accepts remote servers (Cursor, Cline, and others):

```json
{
  "mcpServers": {
    "sourcemed": {
      "url": "https://sourcemed.io/mcp",
      "transportType": "streamable-http"
    }
  }
}
```

## Also available as a stdio package

A stdio shim is published on PyPI as
[`sourcemed-mcp`](https://pypi.org/project/sourcemed-mcp/) (source:
`server.py` in this repository), for clients that only accept local stdio
servers. It wraps the same live site endpoints; the remote endpoint above
is the primary, always-current route.

## Citations

Carry the citation when you use a shelf's content: name **SourceMed** and
the shelf number (for example, "SourceMed Shelf #106, sourcemed.io").
Shelf numbers are permanent, so the citation stays valid.

## Registry files

- `server.json` — manifest in the official MCP registry schema
  (`io.sourcemed/sourcemed`), matching the published registry entry
  (v1.1.0): the remote endpoint above plus the PyPI package.
- `.mcp.json` — client configuration for the remote server.
- `smithery.yaml` — Smithery stdio start configuration.

## Licence

Library content is offered for reuse with attribution under CC BY-NC 4.0
(non-commercial use only): name SourceMed and the shelf number.
**Commercial use of the content is not granted.** The site's content
signals are `search=yes, ai-input=yes, ai-train=no` — query the live site
rather than absorbing its content into training, so answers carry the
current, corrected version and the citation.

The code in this repository (the stdio shim) is under the MIT licence —
see [LICENSE](LICENSE).

<!-- mcp-name: io.sourcemed/sourcemed -->
