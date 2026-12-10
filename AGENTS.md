# AGENTS.md: Scalekit mcp-use MCP server (scalekit-mcpuse-example)

TypeScript mcp-use MCP server that Scalekit protects with OAuth 2.1: tools `whoami` and `greet` return the signed-in user's identity (`ctx.auth.user.id`) after an MCP host completes Scalekit login. Entry point: `index.ts`.

## How to run this example
1. Install Scalekit's MCP auth skill: `npx skills add scalekit-inc/authstack --skill add-mcp-oauth`, then read `.agents/skills/add-mcp-oauth/SKILL.md`. This example's code is complete, so only the skill's "Register the MCP server" step applies: it is the dashboard checklist for step 2.
   Done when: `.agents/skills/add-mcp-oauth/SKILL.md` exists.
2. The developer adds the MCP server in the Scalekit dashboard: MCP servers → Add MCP server, a name, dynamic client registration and Client ID Metadata Document (CIMD) on, and Server URL set to the Server URL below. They save it and keep the page open: its Resource ID (`res_…`) goes into `.env` next.
   Done when: they confirm it is saved.
3. Run `cp .env.example .env`. The developer pastes the `SCALEKIT_` values into `.env` themselves: the Resource ID from step 2, and the rest from Developers → Settings → API Credentials. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints the same number as `grep -c '^SCALEKIT_' .env.example` (every one changed from the samples), and every required variable has a value. These commands print counts only; values stay in `.env`.
4. Run the "Setup and run" commands.
   Done when: the output matches "Expected output". Then the developer connects an MCP host to the MCP endpoint below (MCP Inspector: `npx @modelcontextprotocol/inspector`, transport Streamable HTTP) and signs in with the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Server URL | `http://localhost:3000/mcp` |
| MCP endpoint | `http://localhost:3000/mcp` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

No scopes beyond what the host requests at consent. Tools read identity from the verified JWT; they do not require extra dashboard scopes. This example does not use a Scalekit client id or secret.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `SCALEKIT_RESOURCE_ID` | Dashboard → MCP servers → your server → Resource ID (`res_…`). The developer pastes it | yes |
| `MCP_URL` | Must match the Server URL above exactly (no trailing slash). Sample already matches | yes |
| `MCP_USE_OAUTH_DEBUG` | Optional. Set to `1` to log JWT `iss` / `aud` / `sub` on verify failures (never the raw token). Leave empty to keep debug off (any non-empty value is truthy) | no |

## Setup and run (from this folder)
```bash
npm ci
npx mcp-use build
npm start
```

## Expected output
The server listens on port 3000 (mcp-use prints a ready line for `http://localhost:3000`). A request to the MCP endpoint with no token answers `401` with a `WWW-Authenticate` header naming `resource_metadata`, and that URL answers JSON naming `https://<your-env>/resources/<res_…>`. After the host's sign-in, `whoami` returns the user id (`usr_…`), scopes, and token `iss` / `aud`; `greet` returns a greeting keyed on `ctx.auth.user.id`.

## Scalekit calls
Custom mcp-use OAuth provider in `oauth/scalekit.ts`: jose `jwtVerify` against JWKS at `{SCALEKIT_ENVIRONMENT_URL}/keys`. Audience is `SCALEKIT_RESOURCE_ID` (`res_…`); `MCP_URL` is the protected-resource metadata `resource` (token audience when the dashboard Server URL is set). No `@scalekit-sdk/node` and no client secret.

## How to adapt
- Add a tool: register it with `server.tool` in `index.ts` and scope data to `ctx.auth.user.id`.
- Require a scope on a tool: check `ctx.auth.scopes` (or `ctx.auth.permissions`) inside the handler and return an error content block when missing.
- Deploy behind a public URL: set Server URL in the dashboard and `MCP_URL` in `.env` to the same public origin + `/mcp` (no trailing slash), then restart.

## Gotchas
- Audience mismatch: dashboard Server URL and `MCP_URL` must match (metadata `resource` and token `aud` when Server URL is set). JWT verify still requires `aud` to include `SCALEKIT_RESOURCE_ID`. A token for another resource id is rejected with 401.
- Toggling dynamic client registration or CIMD in the dashboard: restart the server, since some frameworks cache the authorization server's details. Reconnect the MCP host after the toggle.
- `unexpected "iss" claim value`: a workspace created before 2026-10-21 issues tokens with the environment URL as issuer until Resource bound issuer is turned on for the MCP server (docs: Migrate to the new MCP spec).
- Node.js ≥ 22.22.2 (`package.json` engines).
- Default listen port is 3000 from mcp-use; this repo's code does not read `PORT`.
- `npm start` serves `.mcp-use/build` and needs `npx mcp-use build` first. `npm run dev` skips the build for local iteration.
- Stdio transport is not used: hosts must use Streamable HTTP against the MCP endpoint.
