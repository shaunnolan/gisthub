# Browser-held fine-grained PAT now, OAuth seam for later

Gisthub v1 is a single-user, backend-free single-page app authenticated with a browser-persisted fine-grained GitHub PAT limited to the Gists permission, calling `api.github.com` directly over CORS. Authentication and API access sit behind an auth-session and GitHub-client seam, and the local Workspace is scoped by GitHub login, so the planned multi-user version can replace the PAT with GitHub OAuth and a token-exchange backend without rewriting UI or cache layers.

## Considered Options

- **GitHub OAuth App now**: requires a client secret and a backend/proxy for the token exchange, which is unnecessary for a single-user tool.
- **GitHub App user access tokens**: more setup and lifecycle than needed for v1.
- **Classic PAT**: works, but grants broader scopes than the fine-grained Gists permission.

## Consequences

- The PAT is readable by client-side script (localStorage by default, with a session-only opt-out), so Gisthub must sanitize Markdown, forbid raw HTML, avoid third-party scripts, and provide Forget token/revoke guidance.
- Multi-user support will need a backend for OAuth code exchange, session handling, and expiring-token refresh.
- Workspace data is keyed by GitHub login; Forget token removes only the credential, while Clear local data deletes the Workspace after confirmation.
