# Living Stack

**Try the free Community proof loop.** Open a scoped session, record evidence from one action, and check a claim against it. [Run the walkthrough](guides/first-proof.md).

**Living Stack Complete Local ($19 once, no subscription): memory for your AI coding agent, kept on your own computer.**

- New chats anywhere in your home folder can recall what you told them before.
- Works in Claude Code and Codex, with one shared memory. (Codex: shown in live Codex CLI chats on Windows; the Codex desktop app is not tested yet.)
- Install by pasting one sentence into Claude Code, then say yes. No folder to pick.
- Known kinds of passwords and keys are filtered out before anything is saved.
- Small talk like "thanks" isn't saved.
- Only your words become your rules. Claude's own replies never do.
- Memory lives on your machine. Living Stack sends nothing over the internet to save or find your notes. The notes it gives your agent in a chat go to your AI provider with the rest of that chat.
- Tested on Windows and Linux. macOS not tested yet.

**Install Complete Local in one sentence.** After checkout, open Claude Code or Codex and paste:

> Install Living Stack. The download is in my Downloads folder; follow the AGENT-INSTALL.md inside it.

A Yes/No box then asks you to switch it on: click Yes yourself (the agent is told never to answer it). No box where you are, such as a Claude Code cloud session? It shows a one-time 4-digit code instead: type `yes` and that code in the chat within 10 minutes. To switch it off later: `living-stack off`; to uninstall: `living-stack uninstall` (moves its program files aside, nothing deleted, memory kept). Buy at <https://livingstack.steellantern.com/#pricing>; 23 tools, up to five installations.

---

## Living Stack Community (this repository, free)

Living Stack Community is the free **seven-tool proof loop** for MCP-capable agents: open a scoped session, authorize a bounded action, record typed evidence, check a claim against the exact subject and outcome, and close the session with a tamper-evident local ledger.

It does **not** include memory across chats or the other paid parts: recovery checkpoints, portable signed traces, release-byte verification, adoption receipts and multi-agent coordination. Those are in Complete Local.

**Free, 7 tools, no account.** ([compare editions](guides/choose-edition.md))

Buyer guides: [run a real proof loop](guides/first-proof.md) · [choose the right edition](guides/choose-edition.md).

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

## Upgrade to Complete Local

[Complete Local](https://livingstack.steellantern.com/#pricing) ($19 once) has 23 tools and adds one shared memory for Claude Code and Codex, checkpoint recovery, Ed25519-signed portable traces, release verification, opt-in adoption receipts, and multi-agent Team workflows for up to five installations.

Community is not a time-limited trial. It is the permanent proof edition. Complete Local is the product for ongoing work.

## Privacy and boundaries

- State is local by default.
- Raw goals, scopes, targets, evidence references, summaries, and close reasons are stored only as SHA-256 digests.
- The default policy rejects external and destructive actions.
- The server gates and records host actions; it never executes them.
- Community has no telemetry or network calls.

See [PRODUCT.md](PRODUCT.md) and [SECURITY.md](SECURITY.md).
