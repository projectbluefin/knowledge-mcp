# Security policy

## Reporting

Report security vulnerabilities through [GitHub Private Vulnerability Reporting](https://github.com/projectbluefin/knowledge-mcp/security/advisories/new). Do not disclose an unpatched vulnerability in a public issue.

Include:

- vulnerability description and impact
- reproduction steps or proof of concept
- affected component (Worker entrypoint, corpus parser/filter, tripwire, Wrangler config, or CI workflows)
- suggested mitigation, if available

## Response

The maintainers acknowledge reports within 48 hours and aim to assess them
within 7 days. Fix and disclosure timing depends on severity and coordination
with upstream Hive and affected consumers of the public MCP endpoint.

## Scope

This policy covers the Cloudflare Worker (`src/index.js`), the knowledge corpus
parser and withholding/tripwire logic (`src/knowledge.mjs`,
`scripts/build-index.mjs`), the Wrangler configuration (`wrangler.toml`), and
the CI/deploy workflows (`.github/workflows/`).

Report vulnerabilities in upstream dependencies (`agents`,
`@modelcontextprotocol/server`, `zod`, `wrangler`) to their respective
upstream projects unless the issue is introduced by this repository's
integration or pinning.

## Safe handling

Do not commit credentials, private keys, tokens, or exploit payloads. Preserve
`security`-tag and tripwire withholding in the corpus indexer, SHA-pinned
GitHub Actions, and minimal workflow permissions when investigating or fixing
a security issue.
