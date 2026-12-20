# Belgee X50 HA Integration agent guide

Native Home Assistant custom integration (`custom_components/belgee_x50`). It
owns Config Flow, secure pairing/webhook intake, devices/entities/actions and
connection-mode policy. The current version is an installable read-only
preview; do not silently absorb Control Center UI responsibilities.

Read `README.md`, `ARCHITECTURE.md`, `ROADMAP.md` and `docs/`. The deployed
legacy HA package remains at `../home-assistant/`; simulator compatibility is
at `../x50-simulator-addon/`; the UI consumer is
`../belgee-x50-control-center/`.

Run `pytest` from this repository (configuration is in `pyproject.toml`). Keep
diagnostics privacy-redacted. Pairing codes, webhook URLs, Bearer tokens and
fingerprints are secrets: never hardcode them or place them in test snapshots.

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->
