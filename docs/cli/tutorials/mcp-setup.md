# Set up an MCP server

Connect open-agent to your external databases and services. In this guide,
you'll learn how to extend open-agent's capabilities by installing the GitHub
MCP server and using it to manage your repositories.

## Prerequisites

- open-agent installed.
- **Docker:** Required for this specific example (many MCP servers run as Docker
  containers).
- **GitHub token:** A Personal Access Token (PAT) with repo permissions.

## How to prepare your credentials

Most MCP servers require authentication. For GitHub, you need a PAT.

1.  Create a [fine-grained PAT](https://github.com/settings/tokens?type=beta).
2.  Grant it **Read** access to **Metadata** and **Contents**, and
    **Read/Write** access to **Issues** and **Pull Requests**.
3.  Store it in your environment:

**macOS/Linux**

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="github_pat_..."
```

**Windows (PowerShell)**

```powershell
$env:GITHUB_PERSONAL_ACCESS_TOKEN="github_pat_..."
```

## How to configure open-agent

You tell open-agent about new servers by editing your `settings.json`.

1.  Open `~/.openagent/settings.json` (or the project-specific
    `.openagent/settings.json`).
2.  Add the `mcpServers` block. This tells open-agent: "Run this docker
    container and talk to it."

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server:latest"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    }
  }
}
```

<!-- prettier-ignore -->
> [!NOTE]
> The `command` is `docker`, and the rest are arguments passed to it. We
> map the local environment variable into the container so your secret isn't
> hardcoded in the config file.

## How to verify the connection

Restart open-agent. It will automatically try to start the defined servers.

**Command:** `/mcp list`

You should see: `✓ github: docker ... - Connected`

If you see `Disconnected` or an error, check that Docker is running and your API
token is valid.

## How to use the new tools

Now that the server is running, the agent has new capabilities ("tools"). You
don't need to learn special commands; just ask in natural language.

### Scenario: Listing pull requests

**Prompt:** `List the open PRs in the haseeb-heaven/open-agent repository.`

The agent will:

1.  Recognize the request matches a GitHub tool.
2.  Call `mcp_github_list_pull_requests`.
3.  Present the data to you.

### Scenario: Creating an issue

**Prompt:**
`Create an issue in my repo titled "Bug: Login fails" with the description "See logs".`

## Example: Floo (remote Streamable HTTP server)

Not every MCP server runs locally. Floo is a remote MCP server that lets
open-agent build and run production web apps for you: hosting, Postgres,
auth, scheduled jobs and storage, managed through MCP. There is nothing to
install and no Docker container to run; you connect over Streamable HTTP.

### How to prepare your credentials

Create a Floo API key and store it in your environment:

**macOS/Linux**

```bash
export FLOO_KEY="your-floo-api-key"
```

**Windows (PowerShell)**

```powershell
$env:FLOO_KEY="your-floo-api-key"
```

### How to configure open-agent

Add a `floo` entry to the `mcpServers` block in your `settings.json`,
alongside any servers you already have:

```json
{
  "mcpServers": {
    "floo": {
      "httpUrl": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

<!-- prettier-ignore -->
> [!NOTE]
> `httpUrl` selects the Streamable HTTP transport. open-agent expands
> `${FLOO_KEY}` in header values from your environment, so your secret isn't
> hardcoded in the config file. Floo also supports OAuth if you prefer not to
> use an API key; see the
> [Floo MCP guide](https://getfloo.com/docs/guides/mcp).

### How to verify and use it

Restart open-agent and run `/mcp list`. You should see the `floo` server
connected. Then ask in natural language, for example:

**Prompt:** `Deploy this app on Floo with a Postgres database.`

**Prompt:** `List my Floo apps and show the latest deploy logs.`

## Troubleshooting

- **Server won't start?** Try running the docker command manually in your
  terminal to see if it prints an error (for example, "image not found").
- **Tools not found?** Run `/mcp reload` to force the CLI to re-query the server
  for its capabilities.

## Next steps

- Explore the [MCP servers reference](../../tools/mcp-server.md) to learn about
  SSE and HTTP transports for remote servers.
- Browse the
  [official MCP server list](https://github.com/modelcontextprotocol/servers) to
  find connectors for Slack, Postgres, Google Drive, and more.
