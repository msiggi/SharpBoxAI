# SharpBoxAI

**An MCP server written in C#/.NET that makes your e-mail inbox accessible to AI assistants like Claude via IMAP.**

SharpBoxAI implements the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) and provides an MCP client (e.g. Claude Desktop) with a set of e-mail tools. This lets the assistant respond to natural-language requests: summarize unread mail, sort out newsletters, clean up spam, or tidy the inbox — without your credentials ever leaving your machine. The server runs locally and talks directly to your mail provider's IMAP server.

## Features

- **Read the inbox**: list unread and read messages, fetch individual messages including text content and attachment names — strictly read-only, without touching the seen flag
- **Organize the inbox**: move messages to folders, put them in the trash (nothing is deleted permanently), mark them as spam
- **Manage flags**: mark as read/unread, flag/unflag messages
- **Two transports**: runs over stdio by default (for a local client such as Claude Desktop) or, with `--http`, as a Streamable HTTP server — so it can live on a small always-on machine (e.g. a Raspberry Pi) and serve other clients on the home network
- **Provider-independent**: works with any IMAP server; special folders (trash, spam) are detected via the IMAP `SPECIAL-USE` extension, with a fallback to common German and English folder names for servers that don't support it
- **Secure configuration**: credentials are best kept in .NET user secrets or environment variables, so they never end up in files checked into the repository

### Available MCP tools

| Tool | Description |
|---|---|
| `list_unread_emails` | Lists unread messages in the inbox (UID, subject, sender, date) |
| `list_read_emails` | Lists read messages, newest first (count is limitable, default 20) |
| `get_email` | Reads a message by its UID: headers, text content, attachment names |
| `list_folders` | Lists all folders of the mailbox |
| `move_email` | Moves one or more messages (list of UIDs) to another folder |
| `delete_email` | Moves one or more messages (list of UIDs) to the trash (no permanent deletion) |
| `mark_as_spam` | Moves one or more messages (list of UIDs) to the spam/junk folder |
| `mark_as_read` / `mark_as_unread` | Sets or clears the seen flag |
| `flag_email` / `unflag_email` | Sets or clears the flag (`\Flagged`) |

## Project structure

```
src/
├── SharpBoxAI.ImapMcpServer/            # The MCP server (stdio + HTTP transport)
│   ├── Program.cs                       # Host setup, configuration, MCP registration
│   ├── EmailTools.cs                    # All MCP tools (MailKit/IMAP)
│   ├── ImapSettings.cs                  # Configuration model
│   └── appsettings.json                 # IMAP connection settings
├── SharpBoxAI.ImapMcpServer.TestClient/ # Console client for testing the read-only tools
└── SharpBoxAI/                          # Placeholder for future extensions
```

Packages used: [MailKit](https://github.com/jstedfast/MailKit) for IMAP, the official [ModelContextProtocol C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) for MCP.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- An e-mail account with IMAP access

## Configuration

The IMAP connection is configured in `src/SharpBoxAI.ImapMcpServer/appsettings.json`:

```json
{
  "Imap": {
    "Host": "imap.example.com",
    "Port": 993,
    "UseSsl": true,
    "User": "",
    "Password": ""
  }
}
```

The `User` and `Password` fields show where your account goes, but are intentionally left empty: to avoid accidentally committing credentials, prefer storing them in the user secrets instead:

```bash
cd src/SharpBoxAI.ImapMcpServer
dotnet user-secrets set "Imap:User" "user@example.com"
dotnet user-secrets set "Imap:Password" "secret"
```

Alternatively (with highest priority), use the environment variables `IMAP_HOST`, `IMAP_USER`, `IMAP_PASSWORD`.

## Usage

### Build

```bash
dotnet build
```

### Connect to Claude Desktop

Register the server as an MCP server in the Claude Desktop configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "sharpboxai": {
      "command": "dotnet",
      "args": [
        "run",
        "--project",
        "/path/to/repo/src/SharpBoxAI.ImapMcpServer",
        "--no-build"
      ]
    }
  }
}
```

Then restart Claude Desktop — the e-mail tools are now available in the chat, for example:

> "Summarize my unread mail and move all newsletters to the 'Newsletter' folder."

### Run as an HTTP server (network / Raspberry Pi)

Started without arguments, the server uses stdio (as above). Pass `--http` to run it as a Streamable HTTP server on `http://0.0.0.0:5100` instead, so other machines on your network can reach it:

```bash
dotnet run --project src/SharpBoxAI.ImapMcpServer -- --http
```

Clients then connect over HTTP rather than launching the process themselves. For Claude Code, for example:

```bash
claude mcp add --transport http imap http://<host>:5100
```

> **Note:** The HTTP endpoint is unauthenticated and binds to all interfaces. Only expose it inside a trusted network. Put authentication (e.g. a bearer token) and TLS in front of it before making it reachable from the internet.

On a Raspberry Pi, publish a self-contained build and supply the credentials via environment variables (for example through a systemd `EnvironmentFile`):

```bash
dotnet publish -c Release -r linux-arm64 --self-contained
```

### Run as a Docker container

The repository ships a `Dockerfile` and a `compose.yaml` that run the server in HTTP mode. The base images (`mcr.microsoft.com/dotnet/sdk:10.0` and `aspnet:10.0`) are published for `linux/arm64`, so the image builds and runs natively on a Raspberry Pi 5 — no cross-compilation and no .NET SDK installed on the Pi itself.

Put the credentials into a `.env` file next to `compose.yaml` (it is git-ignored):

```
IMAP_HOST=imap.example.com
IMAP_USER=user@example.com
IMAP_PASSWORD=secret

# Optional: use the pre-built image from Docker Hub instead of building on the Pi
SHARPBOXAI_IMAGE=<dockerhub-user>/sharpboxai:latest
# Optional: name of the existing n8n Docker network (default: n8n_default)
N8N_NETWORK=n8n_default
```

By default `compose.yaml` publishes **no port**. The container joins the existing Docker network of an [n8n](https://n8n.io/) installation, so only n8n can reach the server — at `http://sharpboxai:5100`, e.g. from n8n's *MCP Client Tool* node attached to an *AI Agent*. Find the network name with `docker network ls`; the network must exist before you start the container.

With the pre-built image (no build on the Pi):

```bash
docker compose pull && docker compose up -d
```

Or build locally:

```bash
docker compose up -d --build
```

To serve other clients on your home network instead (e.g. Claude Code), uncomment the `ports` entry in `compose.yaml` and connect via:

```bash
claude mcp add --transport http imap http://<pi>:5100
```

If n8n runs directly on the Pi rather than in Docker, publish the port on loopback only (`127.0.0.1:5100:5100`, also prepared in `compose.yaml`) and point n8n at `http://localhost:5100`.

Without compose it works just as well:

```bash
docker build -t sharpboxai .
docker run -d --name sharpboxai --restart unless-stopped --network n8n_default --env-file .env sharpboxai
```

The published image is built for `linux/amd64` and `linux/arm64`, so the Pi needs a **64-bit** OS.

Notes:

- Only the **HTTP** transport makes sense in a container. In stdio mode the MCP client starts the server process itself and talks to it over stdin/stdout — that does not fit a long-running container.
- The container runs as the non-root `app` user and contains no credentials; they are injected as environment variables at run time.
- If you publish the port, `5100:5100` binds every interface of the Pi. Since the MCP endpoint is unauthenticated, keep it inside a trusted network — or bind it to `127.0.0.1:5100:5100` and put a reverse proxy with TLS and authentication in front of it.
- Building on a Pi 5 takes a few minutes; the restore layer is cached separately, so subsequent code-only rebuilds are much faster.

### Publishing the image via GitHub Actions

`.github/workflows/docker-publish.yml` builds a multi-arch image (`linux/amd64` + `linux/arm64`) and pushes it to Docker Hub as `<dockerhub-user>/sharpboxai`.

Configure one repository variable and one secret (*Settings → Secrets and variables → Actions*):

| Name | Kind | Value |
|---|---|---|
| `DOCKERHUB_USERNAME` | Variable (*Variables* tab) | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Secret (*Secrets* tab) | A Docker Hub **access token** (*Account Settings → Personal access tokens*) with write permission — not your account password |

Pull-request builds only build the image and don't push it, so they also pass before these are configured.

When it runs, and what it tags:

- **Push to `master`** → `latest` and `sha-<short-commit>`
- **Tag `v1.2.3`** → `1.2.3`, `1.2` and `sha-<short-commit>`
- **Pull request** → builds both architectures as a check, but does not push and does not log in
- **Manually** via *Run workflow* (`workflow_dispatch`)

The arm64 image is cross-compiled by the SDK (`dotnet publish -a`) rather than emulated under QEMU, so the build stage always runs natively on the amd64 runner and stays fast. Layer caching uses the GitHub Actions cache.

### Test client

The included test client starts the server, lists the available tools, and automatically calls the **read-only** tools (`list_unread_emails`, `list_read_emails`, `list_folders`, `get_email`). Tools that modify the mailbox, such as `move_email` or `delete_email`, are deliberately not executed automatically.

```bash
dotnet build
dotnet run --project src/SharpBoxAI.ImapMcpServer.TestClient
```

To test the HTTP transport instead, start the server with `--http` (see above) and point the test client at it — it connects to a running server rather than starting one:

```bash
dotnet run --project src/SharpBoxAI.ImapMcpServer.TestClient -- --http
```

## Security & design decisions

- **No credentials in the repository**: the checked-in `appsettings.json` ships with empty `User`/`Password` fields; user secrets and environment variables are the recommended place for real credentials.
- **No permanent deletion**: `delete_email` only moves messages to the trash. If no trash folder is found, nothing happens.
- **Reading really is just reading**: listing and fetching messages opens the inbox read-only and does not modify any flags.
- **No sending of mail**: the server can only read and organize — SMTP is deliberately not included.
- **Bounded output**: message bodies are truncated at 10,000 characters and listings are limited to the newest matches, so the MCP client's context does not overflow.
- **Logging goes to stderr**: in stdio mode stdout is reserved for the MCP protocol.
- **HTTP is unauthenticated by design**: the `--http` transport is meant for a trusted local network. Add authentication and TLS (e.g. a reverse proxy) before exposing it beyond that.

## License

This project is licensed under the [MIT License](LICENSE).
