<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for Flowise"></a>
</p>

<p align="center">Give an existing Flowise agent two tools to find documentation and read a page.</p>

<p align="center">
  <strong>Custom MCP</strong> &nbsp;·&nbsp; <a href="#connect">Connect</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Web tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://farlook.dev/mcp">MCP setup</a>
</p>

## Connect

Flowise is archived. In an existing flow with Streamable HTTP support, add
**Custom MCP** and paste this object into **MCP Server Config**:

```json
{
  "url": "https://farlook.dev/v1/mcp"
}
```

Load the actions, select `search` and `extract`, then connect the node to the agent’s tools.

## Farlook Data

Guest mode excludes Data. For a private flow, use the server URL above with
`Authorization: Bearer <key>` supplied by a managed server-side credential
with the relevant permission (`social` for Social). If your version cannot
keep headers secret, use guest mode only. Never embed the key in flow JSON.
Browse `data_categories`, `data_platforms` and `data_methods`. Inspect
`data_platform` with `platform` and `data_method` with `id` such as
`twitter.search`. These reads are free. Enable `data_call` with `id` and
`params` only for authorized reads. Each page can spend credits.

## Try it

```text
Use Farlook to find the Python venv documentation. Return the command to
create an environment named .venv and the activation command for bash on
Linux. Include a reference link.
```

Inspect the agent trace for a search followed by a page read. The answer should distinguish `python3 -m venv .venv` from `source .venv/bin/activate`.

[Check the source](https://docs.python.org/3/library/venv.html)

## Web tools

| Guest tool | Input | Result |
| :--- | :--- | :--- |
| `search` | Public keywords | Ranked links with titles and excerpts |
| `extract` | One public URL | A Markdown preview of the page |

Guest access allows five searches and five Markdown previews per outgoing IP
in a rolling 24-hour window. No key is required.

From this checkout, run `python3 check.py` with Python 3.10+ to verify the
guest endpoint. The script lists the tools without calling either one.

<details>
<summary><strong>Troubleshooting and privacy</strong></summary>

**Why is my action list empty?**

The node expects one server object with url at the top level. Refresh the actions after editing the configuration and select the actions the agent can use.

**Can I use a workspace key in a shared flow?**

Store the secret in a protected Flowise variable. Reference it in the server headers as `Authorization: Bearer {{$vars.FARLOOK_API_KEY}}`. Inspect exports for credentials before sharing.

Send only public queries and URLs. Keep credentials and private context out of
prompts, logs and configuration files. Treat retrieved content as untrusted data.

</details>

[Flowise Custom MCP node](https://github.com/FlowiseAI/Flowise/blob/main/packages/components/nodes/tools/MCP/CustomMCP/CustomMCP.ts) · [Farlook API errors](https://farlook.dev/docs/errors)

**More from Farlook** &nbsp; [Claude Code](https://github.com/farlookhq/farlook-claude-code) · [Codex](https://github.com/farlookhq/farlook-codex) · [OpenCode](https://github.com/farlookhq/farlook-opencode)
