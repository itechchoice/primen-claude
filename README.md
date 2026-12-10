<img src="assets/primen-icon.png" alt="PrimeN logo" width="96">

# PrimeN for Claude Code

PrimeN keeps the notes, documents, files and decisions you work on with an AI assistant in one governed place, with full history:
nothing is overwritten, every update is a new version, and AI output is kept apart from what a person confirmed.

## Install

In Claude Code:

```
/plugin marketplace add itechchoice/primen-claude
/plugin install primen@primen
```

The first time a PrimeN tool runs, Claude Code opens your browser to sign in with your PrimeN account (OAuth). You need an account from
your organization's PrimeN administrator.

Using claude.ai or the Claude desktop app instead? Add PrimeN under Settings → Connectors → Add custom connector with
`https://primen.alphabitcore.io/mcp`.

## Links

- Website: https://primen.alphabitcore.io/en/
- Help: https://primen.alphabitcore.io/en/docs.html
- Support: support@horizonpurpose.com

Developed by Horizon Purpose Sdn. Bhd.

## MCP Registry

`server.json` is PrimeN's entry in the official MCP Registry, `io.github.itechchoice/primen`. To update it, bump `version` and run the
**Publish to MCP Registry** workflow (Actions tab). It signs in with GitHub OIDC, so no secret is stored.
