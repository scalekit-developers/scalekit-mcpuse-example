<p align="left">
  <a href="https://scalekit.com" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.scalekit.cloud/v1/scalekit-logo-dark.svg" height="64" alt="Scalekit">
  </a>
</p>

# mcp-use + Scalekit MCP Auth

An [mcp-use](https://mcp-use.com) MCP server that authenticates with [Scalekit](https://scalekit.com) OAuth 2.1. Teammates share one server URL; each person signs in, and tools see *their* identity (`ctx.auth.user.id`), not a shared API key. Scalekit handles OAuth for the MCP host, so the code never stores a token.

This example does **not** use `@scalekit-sdk/node` and does **not** need a Scalekit client id or secret. The resource server verifies JWTs against Scalekit JWKS.

**Apps:** MCP host (Inspector, Cursor, Claude) · **Scalekit:** MCP server registration, DCR/CIMD, JWT/JWKS token verification

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/scalekit-mcpuse-example.
If the current folder isn't this example in a clone of that repo, run
`git clone https://github.com/scalekit-developers/scalekit-mcpuse-example.git` and `cd scalekit-mcpuse-example`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill add-mcp-oauth`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** the server listens on port 3000. An unauthenticated call to `http://localhost:3000/mcp` returns **401** with `resource_metadata`. After you connect MCP Inspector (or another host) and sign in with any `@example.com` address in a development environment, `whoami` shows your `usr_…` id and scopes.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites
- Node.js 22.22.2 or newer
- A [Scalekit](https://app.scalekit.com) account ([sign up](https://scalekit.com) if you do not have one)
- At least one [auth method](https://docs.scalekit.com/mcp/auth-methods/social/) enabled (Google, GitHub, passwordless, or [enterprise SSO](https://docs.scalekit.com/mcp/auth-methods/enterprise/))

## Run it yourself
Clone the repo:

```bash
git clone https://github.com/scalekit-developers/scalekit-mcpuse-example.git
cd scalekit-mcpuse-example
```

1. In the Scalekit dashboard, open **MCP servers → Add MCP server**. Give it a name, turn **dynamic client registration** and **Client ID Metadata Document (CIMD)** on, and set **Server URL** to `http://localhost:3000/mcp` (no trailing slash). Save and copy the **Resource ID** (`res_…`).
2. `cp .env.example .env`, then paste your Environment URL (Developers → Settings → API Credentials) and the Resource ID. Keep `MCP_URL=http://localhost:3000/mcp`. There is no client id or secret.
3. Install and start:

   ```bash
   npm ci
   npx mcp-use build
   npm start
   ```

4. Connect an MCP host to `http://localhost:3000/mcp` (Inspector: `npx @modelcontextprotocol/inspector`, transport Streamable HTTP). The first call returns **401**; complete Scalekit login with any `@example.com` email in a development environment, then call **`whoami`** and **`greet`**.

| | |
| --- | --- |
| MCP endpoint | http://localhost:3000/mcp |
| Inspector (bundled path) | http://localhost:3000/mcp/inspector |

## What you get

- Streamable HTTP MCP at `/mcp`
- 401 + `WWW-Authenticate` pointing at RFC 9728 protected-resource metadata
- Scalekit as the authorization server (DCR and CIMD)
- `whoami` — authenticated user, scopes, and token `iss` / `aud`
- `greet` — a tool that keys off `ctx.auth.user.id`

## How a client signs in

```mermaid
sequenceDiagram
  participant Client as MCP client
  participant Server as This server
  participant SK as Your Scalekit env

  Client->>Server: POST /mcp (no token)
  Server-->>Client: 401 + WWW-Authenticate
  Client->>Server: GET /.well-known/oauth-protected-resource/mcp
  Server-->>Client: authorization_servers = Scalekit resource issuer
  Client->>SK: Discover AS metadata, register via DCR or CIMD
  Client->>SK: User signs in and consents
  SK-->>Client: Access token (aud includes res_…)
  Client->>Server: POST /mcp Authorization: Bearer …
  Server-->>Client: Tool result scoped to ctx.auth.user.id
```

## How verification works

```ts
oauth: oauthScalekitProvider({
  environmentUrl: process.env.SCALEKIT_ENVIRONMENT_URL!,
  resourceId: process.env.SCALEKIT_RESOURCE_ID!,
  resource: process.env.MCP_URL!,
}),
```

`resourceId` is the JWT `aud` (`res_…`). `resource` is the public MCP URL. mcp-use puts `resource` in RFC 9728 protected-resource metadata.

| Check | Source |
| --- | --- |
| Signature | JWKS at `{environmentUrl}/keys` |
| `iss` | Environment root **or** `{environmentUrl}/resources/{resourceId}` |
| `aud` | Must include `resourceId` (`res_…`) |
| Identity | `ctx.auth.user.id` is the token `sub` |

## Project structure

| Path | Role |
| --- | --- |
| `index.ts` | mcp-use server, OAuth wiring, `whoami` and `greet` |
| `oauth/scalekit.ts` | JWT + JWKS provider |
| `docs/v2/.../scalekit.mdx` | Cookbook: authenticate an mcp-use server with Scalekit |
| `.env.example` | Placeholders only |
| `AGENTS.md` | Steps and rules for a coding agent |

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Server throws on boot about `SCALEKIT_*` or `MCP_URL` | `.env` is missing or a value is empty |
| Inspector never starts login | DCR and CIMD both off — enable at least one and save. If they are already on, reconnect Inspector to drop cached metadata |
| Login works, every tool is 401 | **Server URL** does not match `MCP_URL` (trailing slash, wrong port, `http` vs `https`) |
| `whoami` `aud` has only `res_…` | Server URL was left empty in the dashboard — still valid; this example binds on `resourceId` |
| Need claim details on a 401 | Set `MCP_USE_OAUTH_DEBUG=1` and retry. Logs print `iss`, `aud`, `sub` — never the raw token |

Scalekit also publishes a [MCP auth troubleshooting](https://docs.scalekit.com/authenticate/mcp/troubleshooting/) guide.


## Changing the public URL

1. Set **Server URL** in Scalekit to that origin + `/mcp` (no trailing slash).
2. Set `MCP_URL` to the same string.
3. Rebuild and restart (`npx mcp-use build && npm start`).

## Security

- Do not put client secrets, API keys, or personal environment URLs in this repository.
- `.env` is gitignored. Commit only `.env.example`.
- This process never calls Scalekit with a client secret. It only verifies bearer tokens.
- `MCP_USE_OAUTH_DEBUG=1` decodes the JWT payload for `iss` / `aud` / `sub`. It does not print the token.

## Docs

- [Authenticate an mcp-use server with Scalekit](docs/v2/typescript/server/authentication/providers/scalekit.mdx)
- [Scalekit MCP Auth quickstart](https://docs.scalekit.com/authenticate/mcp/quickstart/)
- [Scalekit MCP overview](https://docs.scalekit.com/authenticate/mcp/overview/)
- [mcp-use](https://docs.mcp-use.com)
- [MCP authorization spec](https://modelcontextprotocol.io/specification/latest/basic/authorization)
