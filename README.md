# Living Stack Community MCP

**Looking for memory across chats? [Get Living Stack Free](https://livingstack.steellantern.com/free).** It recalls your 300 newest notes in Claude Code or Codex. Your standing rules stay available outside that limit, and older notes stay on your computer.

**Want Claude Code and Codex to share one memory? [See Living Stack Complete Local](https://livingstack.steellantern.com/team).** It can recall older notes and adds checkpoints for resuming interrupted work, signed traces, and Team tools.

## Community MCP (this repository)

Community is the free, open-source, seven-tool evidence workflow. Open a scoped session, authorize an action, record what happened, and check a claim against the evidence. Community stores its session ledger locally.

[Run the Community walkthrough](guides/first-proof.md) · [Compare the three editions](guides/choose-edition.md)

## Install Community

Requires Node.js 22 or newer.

**Claude Desktop (one click):** download the [`.mcpb` bundle](https://github.com/equinoxaifinance-rgb/living-stack-community/releases/download/v0.4.1-beta.1/living-stack-community-0.4.1-beta.1.mcpb) and open it. Its SHA-256 is listed in [`server.json`](server.json).

**Claude Code:**

```bash
claude mcp add living-stack -- npx -y github:equinoxaifinance-rgb/living-stack-community
```

**Codex:**

```bash
codex mcp add living-stack -- npx -y github:equinoxaifinance-rgb/living-stack-community
```

Want the exact commit we tested instead of the newest? The [start page](https://livingstack.steellantern.com/start.html#install) has the same commands pinned to one commit.

**Cursor, Claude Desktop (manual) and other MCP clients:** add this to the client's MCP config (`~/.cursor/mcp.json`, or `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "living-stack": {
      "command": "npx",
      "args": ["-y", "github:equinoxaifinance-rgb/living-stack-community"]
    }
  }
}
```

**Check it works:** `npx -y github:equinoxaifinance-rgb/living-stack-community --self-test` prints `"decision": "PASS"`.

From a clone, the MCP command is `node /path/to/living-stack-community/server.mjs`.

## Included tools

- `livingstack.status`
- `livingstack.session_start`
- `livingstack.session_status`
- `livingstack.authorize_action`
- `livingstack.record_outcome`
- `livingstack.check_claim`
- `livingstack.session_close`

## Privacy and boundaries

- State is local by default.
- Raw goals, scopes, targets, evidence references, summaries, and close reasons are stored only as SHA-256 digests.
- The default policy rejects external and destructive actions.
- The server gates and records host actions; it never executes them.
- Community has no telemetry or network calls.

See [PRODUCT.md](PRODUCT.md) and [SECURITY.md](SECURITY.md).
