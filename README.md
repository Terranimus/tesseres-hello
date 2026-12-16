# tesseres-hello

A starter Tesseres project: one flow that sends a new company member from Identity to Meet. Use it two ways.

- With your own AI (Claude Code, claude.ai, Claude Desktop, Codex, Cursor, VS Code): Claude builds, runs and fixes the flow for you over MCP.
- With the `tesseres` command: edit the JSON, and each save runs in your sandbox.

Both use the same tools and the same sandbox, so you can switch between them at any time.

Guides: https://tesseres.com/docs/quick-start/ and https://tesseres.com/docs/ai-agents/

## Route 1: Claude Code

```
git clone https://github.com/Terranimus/tesseres-hello
cd tesseres-hello
claude
```

`.mcp.json` already names the server, so Claude Code asks once whether to use it. Type `/mcp`, choose `tesseres` and sign in with Terranimus Identity in the browser. Then ask, for example:

> Run the flow in flows/ with its payload in the sandbox and tell me what happened.

> The run failed. Find out why and fix the flow.

`CLAUDE.md` tells Claude how to work here: sandbox first, save with the version it read, never confirm a send for you.

Other clients: https://tesseres.com/connect-ai/

## Route 2: the tesseres command

```
tesseres configure --profile sandbox   # endpoint https://tesseres.com, sign-in sso
tesseres dev                           # runs every flow now, then again on each save
```

Edit `flows/directory.member@1~meet.graph.json` or `payloads/directory.member@1~meet.event.json` and save: `tesseres dev` saves the flow to the sandbox, runs it with the payload and prints the run's state with a link to it in the console.

When it works:

```
tesseres configure --profile prod
tesseres deploy --profile prod         # asks before it switches the flows on in your real company
```

To start from an empty folder instead, `tesseres init --profile sandbox` drafts the same starter flow and writes these files.

The `tesseres` command is in early access and does not have a public download yet. Until it does, use route 1.

## Files

| File | What it is |
|---|---|
| `tesseres.json` | the project: which profile `dev` and `deploy` use |
| `flows/*.graph.json` | one flow each, as `flow_graph_get` answers it |
| `payloads/*.event.json` | the test event for the flow of the same name |
| `.mcp.json` | the Tesseres MCP server for Claude Code |
| `CLAUDE.md` | how Claude should work in this project |
