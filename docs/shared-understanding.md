# Gisthub — Shared Understanding

**Status:** Design locked on 2026-12-31. No application code has been written yet.

This document captures the agreed design for Gisthub so work can resume later without re-running the interview. The domain vocabulary lives in [GLOSSARY.md](../GLOSSARY.md), the architectural decisions in [`docs/adr/`](./adr/), and the visual reference in [`docs/design/mockup.webp`](./design/mockup.webp).

## 1. Product and Goals

Gisthub is a browser-based alternative front end for managing your own GitHub Gists. It targets a single user's personal workspace in v1 while keeping the authentication and API boundaries ready for a future multi-user version using GitHub OAuth.

Core goals:

- Fix GitHub's default gist management experience with a fresh, modern, crisp UI.
- Organize, filter, and search gists locally using metadata encoded in the Gist Description.
- Edit multi-file gists locally first and publish explicitly to GitHub.
- Read code and Markdown comfortably.
- Browse Gist change history (GitHub Revisions) with diffs.

## 2. Scope

### In scope for v1

- Single-user, browser-only app using a fine-grained GitHub PAT.
- Local-first Workspace (Local Cache, Drafts, Pending changes) in IndexedDB.
- Sidebar scopes: All gists, Starred, Secret, Public, Untagged, Folders & Collections, Topics / Tags.
- Local full-text search across cached gist metadata and file contents.
- Filter popover and sorting.
- Multi-file tabs, read-only code view, CodeMirror editing, Markdown preview.
- Add, rename, and delete text files in a gist.
- New Gist Drafts and explicit "Save to GitHub".
- GitHub Revisions list, revision diffs, and per-file history filtering.
- Comments panel under the editor: view, add, edit/delete own comments.
- Star/unstar toggle and Starred filter.
- Copy URL, View on GitHub, Download ZIP, Clone via HTTPS, Delete Gist.
- Light and dark themes.
- Account/settings popover with token management and sync controls.

### Out of scope or deferred

- Multi-user OAuth and any backend (only the seam is designed now).
- Forking.
- Notification bell / notifications.
- Star counts (REST has no count; GraphQL is not used).
- "More …" overflow menu.
- Binary/image uploads and editing (binary files fall back to "Open on GitHub").
- A separate command palette (⌘K focuses the search bar).
- Restoring/reverting to an old Revision.
- A local git-like commit history feature for local changes — parked as a future idea, separate from GitHub Revisions.

### Mockup cleanups still pending

The design is locked, but the mockup still needs visual edits to match it:

- Remove the notification bell.
- Remove the `★ 1 star` count (keep the Star toggle and Starred filter).
- Remove the "More …" button.
- Restore the Secret → Public "Change on GitHub" hint instead of "Cannot be changed after creation".
- Fix the `projects / react 28` vs `React Snippets 26` count mismatch; the list header should show the scope path and matching count.
- Add the comments panel beneath the gist editor.
- Provide light-theme variants.

## 3. Architecture and Stack

- **Frontend:** React + TypeScript + Vite single-page app, no backend.
- **Styling:** Tailwind CSS with theme tokens for light and dark.
- **Editor:** CodeMirror 6.
- **Local persistence:** IndexedDB via Dexie.
- **Testing:** Vitest + Playwright.
- **Hosting:** static-hostable; calls `api.github.com` directly from the browser using CORS.

### Layout and themes

- Desktop-first three-pane layout matching the mockup: sidebar, gist list, detail/editor + right panel.
- Optimized for ≥1200px; graceful narrow-screen fallback below 1024px (sidebar collapses, list/detail stack). No dedicated phone UX.
- Light and dark themes; default follows system preference; manual toggle persisted locally in the account/settings popover.

## 4. Domain Model and Gist Description Grammar

See [GLOSSARY.md](../GLOSSARY.md) for canonical terms.

### Canonical terms

- **Gist** — GitHub-hosted snippet with files, a description, and public or secret visibility.
- **Gist Description** — the single GitHub `description` field; single canonical home for title and organization metadata.
- **Folder** — first segment of the bracketed prefix; groups one or more Collections.
- **Collection** — optional second segment of the bracketed prefix; always nested under exactly one Folder.
- **Title** — displayable name: Gist Description minus trailing Tags, retaining the bracketed prefix.
- **Tag** — lowercase label from a trailing `#token`, used for filtering.
- **Public Gist** — visible to everyone and discoverable on GitHub.
- **Secret Gist** — hidden from discovery, readable by anyone with its URL; not private.
- **Draft** — locally created Gist not yet published to GitHub; visibility remains editable until published.
- **Pending changes** — unpublished local edits to a published Gist's Gist Description or files.
- **Local Cache** — browser-local copy of published Gists and Revisions; GitHub remains the source of truth.
- **Workspace** — local data for one GitHub account: Local Cache, Drafts, and Pending changes.
- **Revision** — GitHub-recorded snapshot identified by commit SHA.

### Encoding format

```text
[folder/collection] Title #tag1 #tag2
```

Example: `[projects/react] useLocalStorage hook #react #typescript #hooks`

Rules:

- The bracket prefix is optional.
- A prefix is valid only when the description starts with `[...]` containing **1 or 2** non-empty `/`-separated segments.
  - `[projects/react]` → Folder `projects`, Collection `react`.
  - `[WIP]` → Folder `wip`, no Collection.
  - `[a/b/c]`, `[]`, `[/x]` → not a prefix; ordinary title text; no Folder or Collection.
- Folder and Collection names are trimmed, internal whitespace collapsed, and normalized to lowercase; grouping/matching is case-insensitive.
- Tags are trailing whitespace-separated tokens matching `#[A-Za-z][A-Za-z0-9_-]*`, normalized to lowercase, deduplicated preserving first-seen order. Tags are still recognized without a valid prefix. `Fix #123` stays title text.
- **Title** = description with trailing Tags removed, prefix retained. If no title text remains, fall back to the first filename, else `Untitled Gist`.
- Newlines in an edited/pasted Gist Description are collapsed to spaces.
- Descriptions without a valid prefix/tags are treated as Title verbatim, unfiled and untagged, and are never rewritten implicitly.
- Tags can appear without a folder prefix (unfiled, tagged).

### Display and editing

- Cards and the main header show the Title with prefix retained (e.g. `[projects/react] useLocalStorage hook`), with Tags rendered as separate chips.
- The right panel shows the raw Gist Description (editable via pencil), a parsed breakdown (`Folder: projects · Collection: react`), and parsed Tags.
- The pencil edits the raw Gist Description string; parsing updates live as you type.
- Sidebar label may stay "Topics / Tags", but the domain term is **Tag**.
- List header shows the selected scope path and matching count (e.g. `projects / react · 26`).

### Visibility

- Visibility is read-only in Gisthub.
- Public → Secret is impossible on GitHub.
- Secret → Public is web-only on GitHub; show a "Change on GitHub" link.
- A Draft may change visibility freely until first published; after publishing, GitHub's rules lock it.

## 5. Authentication and Workspace

- v1 is single-user and backend-free.
- Authentication uses a **fine-grained GitHub PAT** with the Gists permission, entered by the user and validated at onboarding.
- On first launch without a token, show a setup screen with an explanation and link to create the PAT; after validation, run initial sync.
- PAT is persisted in `localStorage` by default, with a session-only opt-out; provide clear Forget token and revoke guidance.
- All GitHub access sits behind an auth-session and GitHub-client seam so multi-user GitHub OAuth + token exchange can replace the PAT later without rewriting UI or cache layers.
- Local data is a **Workspace keyed by GitHub login**.
  - **Forget token** removes only the credential; drafts and local data remain for that login.
  - **Clear local data** deletes the Workspace after confirmation.
- Security posture: sanitize Markdown, disable raw HTML, avoid third-party scripts, never log the token, and apply a restrictive CSP.

## 6. Local-First Behavior: Drafts, Pending Changes, Publishing

- Drafts and Pending changes are stored in IndexedDB and auto-saved while typing.
- Switching gists keeps Drafts and Pending changes intact.
- **Save to GitHub** publishes only the selected Gist's pending changes (not a global publish-all).
- **New Gist:**
  - Creates a local Draft immediately and opens it in the main pane.
  - Gist Description is optional (falls back to first filename).
  - At least one named file is required.
  - Visibility defaults to Secret and can be changed until published.
  - Appears in the gist list with a Draft badge.
  - Discard removes it locally.
  - Drafts have no Revisions, comments, Raw, clone, or ZIP actions.
  - First Save to GitHub POSTs it; the Draft is replaced by the real Gist.
- **Immediate GitHub actions:** Star/Unstar, Delete Gist (after confirmation), posting/editing/deleting comments, and copy/clone/download/view links.
- Deleting an unpublished Draft is local only. Delete Gist on a published Gist is immediate after confirmation.

### Conflict handling

GitHub has no conditional gist writes (`If-Match` is unsupported), so publish performs optimistic conflict detection:

1. Re-fetch the Gist before publishing.
2. Compare the fresh `history[0].version` against the draft's base revision SHA.
3. If unchanged, PATCH/POST and re-fetch to verify the saved state.
4. If remote changed while local Pending changes exist, block and let the user choose:
   - **Keep local & overwrite remote**
   - **Discard local & load remote**
5. Never silently overwrite remote edits or local drafts.
6. Background sync never overwrites a dirty draft; only clean gists update automatically.
7. If a Gist was deleted on GitHub while a Draft exists, flag it "Deleted on GitHub" with **Save as new Gist** or **Discard**.

A small race remains between the pre-publish GET and the PATCH (no atomic compare-and-swap exists).

## 7. Sync, Cache, Search, Filtering, and Sorting

### Sync

- Initial sync fetches `GET /gists` (paginated) and each gist's detail so full file contents and Revisions metadata are cached locally.
- Later syncs refetch only gists whose data changed; remove clean local gists that disappear from GitHub.
- Sync triggers: app load, after your own mutations, on window focus when stale, periodically while the page is visible, and manually via the Sync Status control.
- Show sync progress/status (e.g. "Synced 2m ago").
- Respect GitHub rate limits, `Retry-After`, and pacing; queue requests rather than firing unbounded parallel calls.

### Search, filter, sort

- Search (⌘K focuses the search bar) narrows within the active sidebar scope and filters.
- Search covers Title, Gist Description, Folder/Collection, Tags, filenames, and file contents; excludes comments.
- Sidebar scope (one active at a time): All gists, Starred, Secret, Public, Untagged, a Folder, a Folder/Collection, or a Tag.
- **Untagged** = zero Tags, regardless of Folder/Collection.
- Counts are facets computed from Local Cache; list header counts must match sidebar counts.
- **Filter icon** opens a popover refining the active scope by visibility (Any / Public / Secret) and "Only with pending changes", with Clear.
- **Sort options:** Recently updated (default), Recently created, Title A–Z.
- The "⌘K Command Palette" label refers to the search shortcut, not a separate command palette.

## 8. UI Surfaces and Behavior

### Shell

- Top bar: brand/local workspace + GitHub login, search bar, Sync Status, New Gist, avatar/account menu. No notification bell.
- Sidebar: Gists scopes with counts, Folders & Collections, Topics / Tags, local cache count, settings gear, ⌘K hint.
- Middle column: list header (scope name + count), sort dropdown, filter icon, gist cards.
- Detail pane: breadcrumb, Title, tag chips, visibility badge, Save to GitHub, Star, Copy URL, View on GitHub; metadata line (updated, created, files count).
- Right panel: Gist Description (editable raw + parsed Folder/Collection + Tags), Visibility, Files list, Revisions, Actions (Download ZIP, Clone via HTTPS, Delete Gist).
- Status bar: Local Cache sync status + pending change count; active file language, encoding, EOL, cursor position.
- Account/settings popover (gear and avatar open the same): token status, Replace/Forget token, Sync now, theme toggle, Clear local data, link to GitHub token settings.

### Files and editing

- File tabs across the top; `+ Add file` to create a new text file.
- Default file view is read-only syntax-highlighted code with **Raw**, **Copy**, **Edit**, **History**.
- **Edit** switches that file to CodeMirror editing mode and marks changes as Pending changes.
- **Copy** copies displayed content; **Raw** opens GitHub's raw URL in a new tab (disabled for Drafts/new files).
- Existing files can be renamed or deleted from the Files panel.
- **Preview** renders the active Markdown file (GFM, sanitized, raw HTML disabled); disabled for non-Markdown files.
- v1 supports text/code/Markdown files only. Binary/image files show an "Open on GitHub" fallback and cannot be uploaded.
- API-truncated files (>1 MB, `truncated: true`) are opened via raw URL and must not be edited in-app to avoid overwriting full content with truncated content.
- Gists with more than 300 files (top-level `truncated: true`) show available files and direct the user to GitHub for the rest.

### Revisions and diffs

- Revisions are GitHub-only.
- Rows show revision number (oldest = 1), short SHA, relative time, `+`/`−` change stats from commit `change_status`, with "Current" on the newest.
- Data source: `GET /gists/{id}/commits` for the revision list/change stats; revision `url` (or `GET /gists/{id}/{sha}`) for that revision's snapshot (Gist Description + files).
- Clicking a revision replaces the editor area with a **read-only unified diff of revision N vs N−1**, grouped by changed file with per-file `+`/`−` counts; Revisions panel stays visible.
- Revision 1 diffs against an empty Gist (all additions).
- If the Gist Description changed, show old → new at the top; omit when unchanged.
- Changed files appear as tabs; deleted files show all lines removed; renamed files render as delete + add (no rename detection in v1).
- Per-file **History** filters Revisions to revisions where that file changed.
- No restore/revert in v1; "Back to current" returns to the editor and viewing a revision never mutates the Draft or Pending changes.

### Comments

- Panel beneath the gist editor.
- Show GitHub comments oldest → newest with author, relative time, and sanitized rendered Markdown.
- Composer at the bottom posts a new comment.
- Users can edit/delete their own comments.
- Comments post immediately to GitHub (no pending state), are disabled on unpublished Drafts, load when a gist is opened, are cached locally, and are excluded from search.

### Links and actions

- **Copy URL** copies `html_url`.
- **View on GitHub** opens `html_url`.
- **Download ZIP** uses `{html_url}/archive/{sha}.zip` as top-level navigation (derived pattern, live-verified; not an API field).
- **Clone via HTTPS** copies `git_pull_url`.
- **Star** toggles star via REST; Starred filter is powered by `/gists/starred` (no visible star count).
- **Delete Gist** asks for confirmation, then deletes via API.

## 9. GitHub API Facts and Constraints

Researched against GitHub docs and unauthenticated live probes on 2026-12-31; re-verify with a real PAT during implementation.

- `api.github.com` supports CORS for authenticated browser requests with `Authorization: Bearer …`.
- Only browser-only auth path is a PAT. OAuth web/device flows need a backend/proxy.
- Fine-grained PAT account permission **Gists** covers create/update/delete/star/comment/fork; read endpoints require no additional permission, so any valid token owned by the user can list their own gists including secret gists.
- Rate limits: authenticated 5,000/hr; secondary limits include ≤100 concurrent, ≤900 points/min per endpoint, content creation caps; honor `Retry-After`, `X-RateLimit-*`, `Link`, and `ETag`/`Last-Modified`.
- No conditional writes on gist PATCH (`If-Match` unsupported); conflict detection must be optimistic client-side.
- List endpoints (`GET /gists`, `/gists/starred`) return file metadata only, not file contents or history; detail fetch (`GET /gists/{id}`) adds `files.content`, `forks`, and `history`.
- `history[]` and `/commits` expose `{ user, version, committed_at, change_status, url }`; there are **no commit messages** and create/update cannot set one.
- Revision description fetched via `url` is just the Gist Description at that revision, not a per-commit message.
- No REST route to toggle gist visibility; public → secret is impossible, secret → public is web-only. PATCH does not document a `public` parameter.
- REST exposes no star count or `viewerHasStarred` flag. GraphQL's Gist type has `stargazerCount` and `viewerHasStarred`; GraphQL is intentionally not used because the star count was dropped. `/gists/starred` supplies starred membership (verify secret-gist coverage with a real token).
- `GET /gists/{id}/star` returns 204/404 for per-gist star status.
- API returns ≤1 MB per file; `truncated: true` files must be fetched from `raw_url`. Top-level `truncated: true` means only the first 300 files were returned.
- PATCH file updates: keys must match current filenames including extension; `null` deletes a file; `{"filename":"new"}` renames; omitted files stay unchanged; at least one of `description`/`files` is required.
- Recommended headers: `Accept: application/vnd.github+json`, `X-GitHub-Api-Version` (pin/verify the version at implementation time), `Content-Type: application/json` for bodies; browsers supply User-Agent.
- Description is effectively single-line; no documented max length.
- No gist search/tag/folder API exists; search and organization are entirely client-side.
- OAuth/device-flow CORS behavior is live-probe based and backend-required regardless for the future multi-user version.
- New OAuth/GitHub Apps registered from 2027-01-05 get expiring user tokens (8-hour access, 6-month refresh); refresh needs a client secret unless device-flow issued.

## 10. Related Documents

- [GLOSSARY.md](../GLOSSARY.md) — domain glossary
- [ADR 0001 — Encode organization metadata in the Gist Description](./adr/0001-encode-organization-metadata-in-gist-description.md)
- [ADR 0002 — Local-first drafts with explicit publish](./adr/0002-local-first-drafts-with-explicit-publish.md)
- [ADR 0003 — Browser-held fine-grained PAT now, OAuth seam for later](./adr/0003-browser-pat-now-oauth-seam-later.md)
- [Mockup](./design/mockup.webp)

## 11. Suggested Implementation Order (not yet started)

1. Initialize git and scaffold Vite + React + TypeScript + Tailwind, plus Vitest/Playwright.
2. Implement the pure Gist Description parser/normalizer with unit tests.
3. Build the Dexie/IndexedDB Workspace persistence layer.
4. Build the auth-session / GitHub-client seams and PAT onboarding.
5. Build the sync engine with rate-limit handling and optimistic conflict detection.
6. Build the UI shell matching the mockup, then files/editor/preview, revisions/diffs, comments, and settings.
