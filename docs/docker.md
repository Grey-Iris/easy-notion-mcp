# Running easy-notion-mcp with Docker

The Docker image runs the stdio MCP server (`node dist/index.js`). Your MCP client starts the container and talks to it over stdin/stdout, the same way it would start `npx easy-notion-mcp`. Run it with `-i` so stdin stays open, and with `--rm` so each session's container is removed when it ends. There is no port to publish.

Images are published to GitHub Container Registry for `linux/amd64` and `linux/arm64` on every release tag:

- `ghcr.io/grey-iris/easy-notion-mcp:<version>` (for example `1.1.1`)
- `ghcr.io/grey-iris/easy-notion-mcp:latest`

## Quick start

```bash
docker pull ghcr.io/grey-iris/easy-notion-mcp:latest
```

The image contains no credentials. Create an integration at [notion.so/profile/integrations](https://www.notion.so/profile/integrations), share your pages with it, and pass its token at run time:

```bash
docker run -i --rm \
  -e NOTION_TOKEN=ntn_your_integration_token \
  ghcr.io/grey-iris/easy-notion-mcp:latest
```

Run by hand, the server waits for JSON-RPC on stdin. In normal use your MCP client runs this command for you.

## MCP client configuration

**Claude Desktop / Cursor / Windsurf:**

```json
{
  "mcpServers": {
    "notion": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "NOTION_TOKEN",
        "ghcr.io/grey-iris/easy-notion-mcp:latest"
      ],
      "env": {
        "NOTION_TOKEN": "ntn_your_integration_token"
      }
    }
  }
}
```

`-e NOTION_TOKEN` with no value tells Docker to copy the variable from the client's environment, so the token stays in the `env` block and out of the argument list. Add `"-e", "NOTION_ROOT_PAGE_ID"` (and the matching `env` entry) to set a default parent page.

**Claude Code:**

```bash
claude mcp add notion -s user \
  -e NOTION_TOKEN=ntn_your_integration_token \
  -- docker run -i --rm -e NOTION_TOKEN ghcr.io/grey-iris/easy-notion-mcp:latest
```

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `NOTION_TOKEN` | Yes | Notion integration token |
| `NOTION_ROOT_PAGE_ID` | No | Default parent page for `create_page` |
| `NOTION_TRUST_CONTENT` | No | Set to `true` to skip the content notice on markdown read responses |
| `NOTION_MCP_WORKSPACE_ROOT` | No | Directory the server may read local files from, for `create_page_from_file` and `file://` uploads (defaults to the container's working directory, `/app`) |

See [Configuration](../README.md#configuration) in the README for details.

## Reading local files

`create_page_from_file` and `file://` uploads can only read files inside the container, and only under `NOTION_MCP_WORKSPACE_ROOT`. To use them, mount a host directory and point `NOTION_MCP_WORKSPACE_ROOT` at it. Paths you give the server are container paths (for example `/workspace/meeting.md`):

```bash
docker run -i --rm \
  -e NOTION_TOKEN=ntn_your_integration_token \
  -e NOTION_MCP_WORKSPACE_ROOT=/workspace \
  -v "$PWD/notes:/workspace:ro" \
  ghcr.io/grey-iris/easy-notion-mcp:latest
```

The server runs as the unprivileged `node` user, so mounted files must be readable by it.

## Building locally

```bash
docker build -t easy-notion-mcp .
docker run -i --rm -e NOTION_TOKEN=ntn_your_integration_token easy-notion-mcp
```

## HTTP mode

The image's default entrypoint is the stdio server. For the HTTP server (OAuth or a static bearer), see [OAuth / HTTP transport](../README.md#oauth--http-transport) in the README.
