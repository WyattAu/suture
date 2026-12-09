# AGENTS.md — suture

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Connector/driver platform; 40 crates, last release 2026-05.

| Registry | |
|---|---|
| area | app |
| status | core |
| crates.io | `suture-cli`, `suture-common`, `suture-connector-airtable`, `suture-connector-notion`, `suture-core`, `suture-daemon`, `suture-driver`, `suture-driver-csv`, `suture-driver-docx`, `suture-driver-example`, `suture-driver-feed`, `suture-driver-html`, `suture-driver-ical`, `suture-driver-image`, `suture-driver-json`, `suture-driver-markdown`, `suture-driver-otio`, `suture-driver-pdf`, `suture-driver-pptx`, `suture-driver-sql`, `suture-driver-svg`, `suture-driver-toml`, `suture-driver-xlsx`, `suture-driver-xml`, `suture-driver-yaml`, `suture-git-bridge`, `suture-hub`, `suture-lsp`, `suture-merge`, `suture-ooxml`, `suture-platform`, `suture-plugin-sdk`, `suture-protocol`, `suture-raft`, `suture-s3`, `suture-tui`, `suture-vfs`, `suture-wasm-plugin` |
| site | https://suture.wyattau.com/ |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->
