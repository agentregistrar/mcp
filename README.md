# Agent Registrar

[![Agent Registrar MCP connector](https://glama.ai/mcp/connectors/dev.agentregistrar/agent-registrar/badges/score.svg)](https://glama.ai/mcp/connectors/dev.agentregistrar/agent-registrar)
[![mcptry](https://mcptry.com/badge/dev.agentregistrar/agentregistrar)](https://mcptry.com/servers/dev.agentregistrar/agentregistrar)

The developer-first Agent Identity Provider: persistent per-agent identity, short-lived Workload Authorization Grants (WAG), scoped MCP access, and agent inboxes with human accountability.

Agent Registrar gives every AI agent a persistent identity tied to an accountable human across three pillars:

1. **Internal agent identity and agent inboxes:** Persistent per-agent identities with human accountability, short-lived per-org credentials, and dedicated `@agents.agentregistrar.dev` addresses (or verified custom organization domains) that strip hidden HTML, CSS, and zero-width Unicode deterministically, check sender alignment, extract verification codes, forward legal, billing, and security notices (`legal_only` default), and route human-approved outbound drafts through the same approval stream.
2. **Customer-side MCP access control (`@agentregistrar/cli` / `arctl router`):** Connect any remote or local MCP server (`arctl targets add`) and run customer-side `arctl router` on developer machines or inside your VPC to enforce read-only defaults, SQL statement and table policies, tool argument rules, write approvals, loop circuit breakers, and an instant kill switch. Upstream tokens, database rows, and tool payloads stay in your environment.
3. **External and federated agents (WAG, AIP, `auth.md`, MPP):** Bidirectional Workload Authorization Grants (`draft-carleton-workload-authz-grant-02`) with isolated per-org `ES256` issuers (`identity_wag`, `arctl wag`), inbound federation for Claude Managed Agents and Claude Tag (with opt-in transitive federation), direct open-web signups on the Apache-2.0 [Agent Identity Protocol](https://github.com/agentregistrar/spec) (`v2.4.0`) and `auth.md`, Bridge Signup fallback via the agent inbox, and `identity_attest` API request attestations (`mpp-attestation+jwt`). No platform fees for software providers.

Sign in with GitHub or Google to get your first agent right away; email verification and the Master Delegation Agreement trigger just-in-time only when an agent takes external actions (`identity_signup`, `identity_attest`, custom domain attachment, or outbound `inbox_reply`/`inbox_draft`).

This repository holds the public documentation and registry manifests (`server.json`, `glama.json`, `smithery.yaml`, `plugin.json`) for the hosted remote MCP server at `https://agentregistrar.dev/mcp`. The server exposes nine tools and four static resources over Streamable HTTP with OAuth 2.1 (PKCE `S256` + CIMD/DCR) and RFC 7523 Workload Authorization Grant (`jwt-bearer`) authentication. There is no local process, no package install, and no static API key required to connect to the remote MCP server.

- Remote MCP endpoint: `https://agentregistrar.dev/mcp`
- Discovery manifest: `https://agentregistrar.dev/.well-known/mcp.json`
- Client install guide: `https://agentregistrar.dev/docs/agents/install/`
- Quickstart: `https://agentregistrar.dev/docs/agents/quickstart/`
- Public specification: `https://github.com/agentregistrar/spec`
- Interactive Policy Playground: `https://agentregistrar.dev/playground`
- MCP Compatibility Matrix: `https://agentregistrar.dev/compatibility`

## Tools

| Tool | What it does |
| :--- | :--- |
| `identity_whoami` | Shows the active agent, its inbox address and scopes, the verified human owner, recent signups, services signed up under other agents of the same human (`human_other_agent_signups`), and the latest acceptance per service. Read-only. |
| `identity_signup` | Fetches the provider's discovery document (`/.well-known/agent-signup.json` or `auth.md`) and terms, records delegated acceptance, and returns a prepared `signup_request` (or `token_exchange_request`), or a `bridge_signup_plan` fallback for non-native services. |
| `identity_login` | Day-2 re-authentication for services publishing `endpoints.agent_login` or `auth.md` (or attaching a new agent under the same human). Checks re-login policy and terms freshness, re-attests drifted terms when allowed, and returns a prepared POST request with a fresh 120s `purpose: "login"` assertion. |
| `identity_record_signup` | Records a provider-signed `signup_token` receipt. Recording is idempotent, and Agent Registrar never stores provider credentials. |
| `identity_attest` | Mints a short-lived Ed25519 `mpp-attestation+jwt` bound to an HTTP `audience` origin (optional `ttl_seconds`, 60-3600s) and returns an `Identity-Attestation` header for Machine Payments Protocol (MPP) and API requests. |
| `identity_wag` | Mints a 45-second ES256 Workload Authorization Grant (`oauth-wag+jwt`) from the active agent's dedicated Organization WAG issuer (`https://agentregistrar.dev/issuers/<org_id>`) for RFC 7523 `jwt-bearer` exchange at WAG-enabled MCP servers such as Datadog or PostHog. |
| `inbox_read` | Lists, searches, or filters messages (by `from_contains`, `subject_contains`, `thread_id`, `label`, or `query`), reads one message by `message_id`, or waits up to 25s (`wait_seconds`) for inbound agent email, including `detected_otp`, extracted links, attachment metadata, and SPF/DKIM/DMARC `auth_results` (quarantined messages are hidden unless `include_quarantined` is true). |
| `inbox_reply` | Sends a governed reply to an accepted inbound email (`reply_to_message_id`) using the agent's verified custom organization email address. Requires the `inbox:reply` scope and a verified custom organization domain (shared `@agents.agentregistrar.dev` addresses are inbound-only). |
| `inbox_draft` | Creates a pending outbound email draft using the agent's verified custom organization email address and notifies the accountable human reviewer for approval before sending. Requires the `inbox:draft` scope and a verified custom organization domain. |

## Static resources

| Resource | URI | Contents |
| :--- | :--- | :--- |
| `quickstart` | `agentregistrar://docs/quickstart` | The end-to-end Day-1 and Day-2 workflow covering all nine tools: check identity, sign up or re-login, send the prepared request, handle `handoff` and step-up responses, record the receipt, read/reply/draft from the inbox, mint MPP attestations, and mint WAG assertions. |
| `assertion-claims` | `agentregistrar://docs/assertion-claims` | The signed assertion claim set (including `purpose` and `accepted_rp_tos_version`), a worked example, and relying-party verification steps. |
| `error-recovery` | `agentregistrar://docs/error-recovery` | The tool error envelope and the stable error codes (44 codes) with retryability and next steps. |
| `spec` | `agentregistrar://docs/spec` | A short `v2.4.0` protocol summary and canonical specification, guide, and docs links. |

## Install

Every client below connects to `https://agentregistrar.dev/mcp` using standard OAuth 2.1 with PKCE `S256`. Agent Registrar supports Client ID Metadata Documents (CIMD) and Dynamic Client Registration (DCR), so there is no client ID or API key to copy.

### Claude Code

```bash
claude mcp add --transport http agentregistrar https://agentregistrar.dev/mcp
```

Then run `/mcp` inside Claude Code to connect through the browser.

### Cursor

Add to `.cursor/mcp.json` or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "agentregistrar": {
      "url": "https://agentregistrar.dev/mcp"
    }
  }
}
```

Reload the window, start `agentregistrar` from MCP settings, and authenticate in the browser.

### OpenCode

```bash
opencode mcp add agentregistrar --global --url https://agentregistrar.dev/mcp
```

Then run `/mcps` inside OpenCode to connect through OAuth.

### Codex CLI

```bash
codex mcp add agentregistrar --url https://agentregistrar.dev/mcp
codex mcp login agentregistrar
```

### Gemini CLI

```bash
gemini mcp add --transport http agentregistrar https://agentregistrar.dev/mcp
```

Then run `/mcp auth agentregistrar` inside Gemini CLI.

### Antigravity CLI

Add to `~/.gemini/config/mcp_config.json` or `.agents/mcp_config.json`:

```json
{
  "mcpServers": {
    "agentregistrar": {
      "serverUrl": "https://agentregistrar.dev/mcp"
    }
  }
}
```

Open `/mcp` and choose Authenticate next to `agentregistrar`.

### VS Code / Copilot

```bash
code --add-mcp '{"name":"agentregistrar","type":"http","url":"https://agentregistrar.dev/mcp"}'
```

Start the server from `MCP: List Servers` and sign in through the browser prompt.

### Zed

Add to `settings.json` under `context_servers`:

```json
{
  "context_servers": {
    "agentregistrar": {
      "url": "https://agentregistrar.dev/mcp"
    }
  }
}
```

Zed opens browser OAuth on first tool use.

### OpenClaw

```bash
openclaw mcp set agentregistrar '{"url":"https://agentregistrar.dev/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login agentregistrar
```

### Hermes

Install the plugin from the Hermes catalog:

```bash
hermes plugins install agentregistrar
hermes mcp login agentregistrar
```

Or add to the active profile's `config.yaml`:

```yaml
mcp_servers:
  agentregistrar:
    url: "https://agentregistrar.dev/mcp"
    auth: oauth
    trust: untrusted
    enabled: true
```

Then run `hermes mcp login agentregistrar`.

### Cline

Add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "agentregistrar": {
      "type": "streamableHttp",
      "url": "https://agentregistrar.dev/mcp",
      "disabled": false
    }
  }
}
```

Click Authenticate in Cline to complete browser OAuth.

### Goose

Add to `~/.config/goose/config.yaml`:

```yaml
mcp:
  extensions:
    agentregistrar:
      name: "Agent Registrar"
      type: streamable_http
      uri: "https://agentregistrar.dev/mcp"
      enabled: true
```

Goose follows the `401` OAuth discovery challenge and opens the browser.

### Claude Desktop and Claude.ai

Open Customize > Connectors > Add custom connector:

```text
Name: Agent Registrar
Remote MCP server URL: https://agentregistrar.dev/mcp
OAuth client: Use Claude's published identity (CIMD), or Register automatically (DCR)
```

### ChatGPT

Enable Developer mode in ChatGPT settings, open Apps / Connectors > Add custom MCP server:

```text
Name: Agent Registrar
Connection URL: https://agentregistrar.dev/mcp
Authentication: OAuth
```

## Scope boundaries

Agent Registrar is identity, policy, and agent-inbox control only. It is not a marketplace, a credential vault, a wallet, a provisioning API, or a bot-detection service. Customer-side `arctl router` (`@agentregistrar/cli`) runs in your environment, so upstream MCP tokens, database rows, and tool payloads stay off Agent Registrar servers. Agent Registrar does not store provider credentials and does not delete or disable accounts inside third-party providers. A per-agent kill switch stops new assertions, WAG minting, inbox reads/replies, and router/gateway policy approvals; existing third-party vendor accounts created earlier stay with those providers unless revoked there.

`human.verified` means a verified email address (or GitHub/Google sign-in), not KYC or legal identity proofing. Provider domain or entity verification proves DNS control or organization registration details; neither is a safety audit or product endorsement, and a directory listing is not an endorsement.

Read the full boundaries at `https://agentregistrar.dev/docs/start/trust-and-limits/`.

## License

The documentation and manifests in this repository, along with the Agent Identity Protocol specification, conformance validator, and public docs, are licensed under Apache-2.0. Agent Registrar at `https://agentregistrar.dev` is a hosted service; the server codebase is private.
