# Gisthub — v1 Spec

**Status:** Draft spec for ticket slicing. Not yet published to an issue tracker; no `ready-for-agent` label applied.

## Problem Statement

Managing gists through GitHub's default interface is clunky and unpleasant. Gists are hard to organize and find, have no native Folders, Collections, Tags, or separate title, multi-file editing is awkward, reading code and Markdown is uncomfortable, and inspecting change history takes too many steps. The user wants a browser-based alternative built on GitHub's Gist APIs with a fresh, modern, crisp UI and a local-first workflow — keeping GitHub as the source of truth while keeping the door open for a future multi-user version.

## Solution

Gisthub is a single-user browser application that manages the user's GitHub Gists through a fine-grained GitHub PAT. It presents a three-pane desktop workspace: a sidebar for Gists scopes, Folders & Collections, and Tags; a filtered and searchable Gist list; and a detail/editor pane with file tabs, CodeMirror editing, Markdown preview, Revisions with diffs, and comments.

Organization metadata is encoded directly in the Gist Description using the convention `[folder/collection] Title #tags`. Gists, Revisions, comments, and Drafts cache into an IndexedDB-backed Workspace scoped to the GitHub login. Edits and New Gist Drafts stay local as Pending changes until the user clicks **Save to GitHub**; publishing detects remote changes before overwriting and never silently discards work. The app ships with light and dark themes, local full-content search, Star toggling, comments, sharing actions, and a clear account/settings surface. Authentication and GitHub access sit behind seams so multi-user GitHub OAuth and a token-exchange backend can replace the PAT flow later.

## User Stories

### Onboarding, authentication, and Workspace

1. As a first-time user, I want a clear setup screen explaining the required fine-grained GitHub token, so that I can prepare credentials without guessing scopes.
2. As a first-time user, I want a direct link to create a fine-grained PAT, so that I can grant only the Gists permission.
3. As a first-time user, I want Gisthub to validate my PAT before saving it, so that I know immediately whether it works.
4. As a user, I want a clear error when my PAT is invalid, expired, or lacks the Gists permission, so that I can fix it without losing local work.
5. As a user, I want my PAT remembered on this device by default with a session-only opt-out, so that I can balance convenience and security.
6. As a user, I want GitHub access isolated behind an auth/session boundary, so that a future multi-user OAuth version can replace the PAT without changing my UI or data.
7. As a user, I want my Local Cache, Drafts, and Pending changes grouped into a Workspace keyed by my GitHub login, so that follow-up sign-ins resume the right data.
8. As a user, I want Forget token to remove only my credential, so that unpublished Drafts and Pending changes survive sign-out.
9. As a user, I want a separate Clear local data action with confirmation, so that I can intentionally wipe my Workspace.
10. As a user, I want to replace an expiring or revoked PAT without losing my Workspace, so that I can keep working after rotating credentials.
11. As a user, I want a link to GitHub token settings, so that I can revoke an old token quickly.
12. As a user, I want Gisthub never to log my token or show it in full after entry, so that my credential is not exposed in the UI.

### Workspace shell, themes, and navigation

13. As a user, I want a three-pane workspace with sidebar, Gist list, and detail/editor, so that I can browse and edit without losing context.
14. As a user, I want the layout optimized for desktop widths with a graceful fallback below 1024px, so that it stays usable on smaller laptop windows without a dedicated phone experience.
15. As a user, I want a top bar with Local Workspace identity, search, Sync Status, New Gist, and avatar menu, so that key actions are always reachable.
16. As a user, I want the sidebar to group Gists scopes, Folders & Collections, and Topics / Tags, so that I can switch views quickly.
17. As a user, I want each sidebar facet to show a count computed from my Local Cache, so that I can understand the size of each group.
18. As a user, I want the list header to show the selected scope path and count matching the sidebar count, so that the current view is unambiguous.
19. As a user, I want the status bar to show Local Cache and pending-change state plus the active file's language, encoding, line endings, and cursor position, so that I have useful at-a-glance context.
20. As a user, I want selecting a Gist card to open that Gist's detail in the main pane, so that I can move between Gists fluidly.
21. As a user, I want light and dark themes that follow my system preference by default, so that the app feels native to my environment.
22. As a user, I want a manual theme toggle in account/settings whose choice persists, so that my theme preference survives reloads.
23. As a user, I want the gear icon and avatar to open the same account/settings popover, so that account actions are easy to find.
24. As a keyboard user, I want visible focus states and keyboard-operable controls and menus, so that I can use Gisthub without a mouse.

### Organization and Gist Description parsing

25. As a user, I want to write `[folder/collection] Title #tags` in a Gist Description, so that title and organization live with the Gist on GitHub.
26. As a user, I want `[projects/react]` to mean Folder `projects` → Collection `react`, so that a Folder can own many Collections.
27. As a user, I want a single segment like `[WIP]` to mean Folder `wip` with no Collection, so that loose groups share one sidebar entry.
28. As a user, I want Folder and Collection names trimmed, whitespace-collapsed, and lowercased, so that variant spellings group predictably.
29. As a user, I want malformed or 3+ segment prefixes like `[a/b/c]`, `[]`, or `[/x]` treated as plain Title text with no Folder or Collection, so that stray brackets don't create bogus groups.
30. As a user, I want trailing Tags such as `#react` or `#Hooks` recognized case-insensitively, lowercased, and deduplicated in first-seen order, so that Tags stay consistent.
31. As a user, I want Tags recognized even without a valid Folder prefix, so that unfiled Gists can still be tagged and filtered.
32. As a user, I want title text like `Fix #123` to stay Title text rather than becoming a Tag, so that issue numbers are safe.
33. As a user, I want the displayed Title to retain the bracketed prefix while Tags render as chips, so that organization is visible on cards and headers.
34. As a user, I want an empty Title to fall back to the first filename, then `Untitled Gist`, so that every Gist has a readable label.
35. As a user, I want non-conforming Gist Descriptions shown verbatim as unfiled, untagged Titles and never rewritten implicitly, so that existing Gists remain untouched.
36. As a user, I want pasted or typed newlines in a Gist Description collapsed to spaces, so that the single-line convention is preserved.
37. As a user, I want the right panel to show the raw Gist Description with a pencil edit action and a parsed Folder/Collection/Tags breakdown that updates live, so that I can edit and verify metadata in one place.
38. As a user, I want the Gist Description to remain the single source of truth so that organization syncs through GitHub and survives moving to another browser or a future multi-user version.

### Filtering, sorting, and searching

39. As a user, I want sidebar scopes for All gists, Starred, Secret, Public, and Untagged, so that I can focus on a meaningful subset.
40. As a user, I want Untagged to mean zero Tags regardless of Folder or Collection, so that the facet has one clear meaning.
41. As a user, I want to scope the list to a Folder, showing all its Collections, so that I can browse a whole Folder.
42. As a user, I want to scope the list to a Folder/Collection pair, so that I can narrow to one Collection.
43. As a user, I want to scope the list to a Tag, so that I can see tagged Gists across Folders.
44. As a user, I want only one sidebar scope active at a time, so that the list header and counts remain predictable.
45. As a user, I want a filter popover that refines the active scope by visibility (Any, Public, Secret), so that I can narrow Folder and Tag views further.
46. As a user, I want an "Only with pending changes" filter, so that I can quickly find Drafts and unpublished edits.
47. As a user, I want a Clear action in the filter popover, so that I can reset refinements in one step.
48. As a user, I want to sort by Recently updated, Recently created, or Title A–Z, so that I can order the list for my task.
49. As a user, I want Recently updated as the default sort, so that fresh work appears first.
50. As a user, I want ⌘K or Ctrl+K to focus the search bar, so that I can search from the keyboard.
51. As a user, I want search to narrow within my active scope and filters, so that results respect the view I'm in.
52. As a user, I want search to match Title, Gist Description, Folder, Collection, Tags, filenames, and file contents, so that I can find Gists by what's inside them.
53. As a user, I want comments excluded from search results, so that search stays focused on Gist content.
54. As a user, I want Esc to clear the search and restore the previous scope view, so that I can return to browsing quickly.

### Gist view, files, editing, and preview

55. As a user, I want a selected Gist's detail header to show Title, Tag chips, visibility badge, updated/created times, file count, and action buttons, so that I can assess it at a glance.
56. As a user, I want multi-file tabs for the selected Gist, so that I can move between files without losing my place.
57. As a user, I want a read-only syntax-highlighted file view with line numbers, so that reading code is comfortable.
58. As a user, I want Raw, Copy, Edit, and History controls for each file, so that common file actions are one click away.
59. As a user, I want Raw to open GitHub's raw URL in a new tab, disabled for Drafts and unsaved new files, so that I can fetch the canonical file outside Gisthub.
60. As a user, I want Copy to copy the displayed file content including my Pending changes, so that I can reuse the current text.
61. As a user, I want Edit to switch the file into CodeMirror editing and mark my changes as Pending changes, so that I can modify code with a real editor.
62. As a user, I want + Add file to create a new text file in the Gist, so that I can extend a Gist.
63. As a user, I want to rename an existing file from the Files panel, so that I can fix filenames as part of my edits.
64. As a user, I want to delete an existing file from the Files panel, so that I can remove files from the Gist.
65. As a user, I want Preview to render the active Markdown file with GFM and sanitized output, so that README files read cleanly.
66. As a user, I want Preview disabled for non-Markdown files and raw HTML ignored, so that preview stays predictable and safe.
67. As a user, I want binary or image files to show an "Open on GitHub" fallback and not be editable or uploadable, so that text-only v1 is honest about its limits.
68. As a user, I want API-truncated files (over 1 MB) to open via raw URL with editing disabled and a warning, so that I never overwrite a full file with truncated content.
69. As a user, I want Gists with more than 300 files to show the available files and point me to GitHub for the remainder, so that partial data is clear.
70. As a user, I want the status bar to show the active file's language, UTF-8 encoding, line endings, and line/column position, so that editor state is visible.
71. As a user, I want Markdown preview and comments protected from injected scripts and raw HTML, so that viewing untrusted content is safe.

### Drafts, Pending changes, publishing, and conflicts

72. As a user, I want New Gist to create a local Draft immediately and open it in the main pane, so that I can compose before touching GitHub.
73. As a user, I want Drafts to appear in the Gist list with a Draft badge, so that unpublished work is easy to recognize.
74. As a user, I want a Draft's Gist Description to be optional, so that I can create a Gist without writing metadata first.
75. As a user, I want Save to GitHub disabled for a Draft until it has at least one named file, so that invalid Gists aren't submitted.
76. As a user, I want a Draft's visibility selector to default to Secret and remain editable until first publish, so that I can choose the right visibility before it locks.
77. As a user, I want Drafts and Pending changes to auto-save locally while I type, so that I never lose work to a reload.
78. As a user, I want to discard an unpublished Draft locally, so that abandoned ideas don't linger.
79. As a user, I want Drafts to hide Revisions, comments, Raw, clone, and ZIP actions, so that unavailable GitHub features aren't shown.
80. As a user, I want edits to published Gists' Gist Description and files to accumulate as Pending changes, so that I control when GitHub is updated.
81. As a user, I want switching Gists to preserve each Gist's Draft or Pending changes, so that I can work across several Gists safely.
82. As a user, I want the status bar and sync area to reflect whether Pending changes exist, so that I know what remains unpublished.
83. As a user, I want Save to GitHub to publish only the selected Gist, so that unrelated edits aren't pushed unexpectedly.
84. As a user, I want Save to GitHub to POST a Draft or PATCH an existing Gist, then replace the Draft with the real Gist, so that local and remote identity stay aligned.
85. As a user, I want background sync to refresh clean Gists automatically, so that remote updates appear without manual work.
86. As a user, I want publishing to re-fetch the Gist and compare the latest Revision SHA with my draft's base, so that remote changes are detected before overwrite.
87. As a user, I want a conflict prompt with "Keep local & overwrite remote" and "Discard local & load remote" when the remote changed, so that I decide whose changes win.
88. As a user, I want Gisthub never to silently overwrite remote edits or local drafts, so that my work is protected.
89. As a user, I want Gisthub to re-fetch the Gist after publishing and clear Pending changes only after confirmation, so that the Local Cache reflects the saved state.
90. As a user, I want a Gist that is deleted on GitHub while I hold local changes to be flagged "Deleted on GitHub" with "Save as new Gist" or "Discard", so that my draft isn't lost.
91. As a user, I want Delete Gist to require confirmation and delete immediately on GitHub (while Drafts discard locally only), so that destructive actions are deliberate.

### Revisions and diffs

92. As a user, I want a Revisions panel listing GitHub Revisions newest first with number, short SHA, relative time, and "Current" on the newest, so that I can understand the change history.
93. As a user, I want each Revision row to show `+`/`−` change volume from GitHub commit stats, so that I can gauge each change.
94. As a user, I want revision numbers to start at 1 for the oldest Revision, so that v1/v2/v3 labels stay stable.
95. As a user, I want clicking a Revision to show a read-only unified diff of revision N against N−1 in the main pane, so that I can see exactly what changed.
96. As a user, I want revision 1 to diff against an empty Gist, so that initial creation is readable as all additions.
97. As a user, I want Gist Description changes shown as old → new at the top of a revision diff and omitted when unchanged, so that metadata edits are visible.
98. As a user, I want changed files to appear as tabs with per-file `+`/`−` counts, so that I can inspect each file's diff.
99. As a user, I want deleted files to show all lines removed and renamed files to render as delete + add, so that v1 behavior for file changes is explicit.
100. As a user, I want a file's History button to filter Revisions to those where that file changed, so that I can focus on one file's evolution.
101. As a user, I want "Back to current" to return me to the editor, so that history browsing is reversible.
102. As a user, I want viewing a Revision or diff to never mutate my Draft or Pending changes, so that history is safely read-only.
103. As a user, I want Revisions to show only GitHub data with no commit messages, local notes, or restore action, so that the UI never promises unsupported behavior.

### Comments

104. As a user, I want a comments panel beneath the Gist editor, so that discussion lives alongside the code.
105. As a user, I want comments shown oldest → newest with author, relative time, and sanitized rendered Markdown, so that conversations read naturally and safely.
106. As a user, I want a composer at the bottom to post a new comment, so that I can join the discussion.
107. As a user, I want comments to post immediately to GitHub without entering Pending changes, so that discussion stays real-time.
108. As a user, I want to edit my own comments, so that I can fix mistakes.
109. As a user, I want to delete my own comments, so that I can remove them when needed.
110. As a user, I want comments disabled for unpublished Drafts, so that Gisthub doesn't imply GitHub features that don't exist yet.
111. As a user, I want comments fetched when a Gist opens and cached locally, so that revisiting a Gist is fast.
112. As a user, I want a failed comment action to keep my text and show an error, so that I can retry without retyping.
113. As a user, I want comments excluded from local search and unaffected by Pending changes, so that search and drafts remain predictable.

### Starring, sharing, and destructive actions

114. As a user, I want an immediate optimistic Star/Unstar toggle that rolls back on failure, so that starring feels instant.
115. As a user, I want the Starred scope to list Gists starred by my GitHub account, so that I can revisit favorites.
116. As a user, I want no visible star count, so that the UI only promises data GitHub's REST API provides.
117. As a user, I want Copy URL to copy the Gist's GitHub HTML URL, so that I can share it anywhere.
118. As a user, I want View on GitHub to open the Gist's GitHub page in a new tab, so that I can inspect native GitHub actions.
119. As a user, I want Download ZIP to open GitHub's archive download for the Gist, so that I can download it without cloning.
120. As a user, I want Clone via HTTPS to copy the Gist's HTTPS clone URL, so that I can clone it from a terminal.
121. As a user, I want Delete Gist in the Actions panel with confirmation, so that I can remove a Gist deliberately.
122. As a user, I want failed sharing or destructive actions to show clear errors, so that I know the action didn't complete.
123. As a user, I want Visibility shown read-only, with "Change on GitHub" for Secret Gists where secret → public is possible and no impossible public → secret affordance, so that the UI reflects GitHub's rules accurately.

### Sync, Local Cache, offline behavior, and API limits

124. As a user, I want initial sync to fetch all my Gists and each Gist's detail so that file contents and Revisions metadata are cached locally, with progress shown.
125. As a user, I want later syncs to refetch only changed Gists and remove clean Gists deleted on GitHub, so that sync stays fast and accurate.
126. As a user, I want sync to run on app load, after my mutations, on window focus when stale, periodically while the page is visible, and manually via Sync Status, so that local data stays fresh.
127. As a user, I want to browse, filter, search, and read cached Gists while offline, so that Gisthub remains useful without connectivity.
128. As a user, I want to create Drafts and edit Pending changes while offline, with publishing and remote mutations failing clearly until I'm back online, so that I can keep working without false success.
129. As a user, I want rate-limit responses handled with Retry-After and backoff while showing sync status, so that sync pauses politely instead of failing hard.
130. As a user, I want an expired or revoked token mid-session to prompt a replacement while preserving my Workspace, so that I don't lose unpublished work.
131. As a user, I want failed sync or mutation calls not to corrupt my Local Cache and to surface a retryable error, so that recovery is safe.
132. As a user, I want Sync now available from both the Sync Status control and account/settings, so that refreshing is always one click away.
133. As a user, I want Sync Status to show the last successful sync time and any in-progress sync, so that I know whether local data is current.
134. As a user, I want Revisions and comments fetched on demand and cached for opened Gists, so that sync doesn't waste requests yet history and discussion feel immediate later.
135. As a user, I want Clear local data to wipe my Workspace after confirmation while leaving my PAT intact unless I separately Forget token, so that cache clearing and credential removal are independent.

## Implementation Decisions

### Platform and stack

- Single-page React + TypeScript application built with Vite; no backend.
- Tailwind CSS with color tokens for light and dark themes; default follows system preference, manual override persisted locally.
- CodeMirror 6 for file viewing/editing and Markdown preview rendering with GFM and sanitization; raw HTML disabled.
- Dexie/IndexedDB for the Workspace; browser Web APIs for clipboard and downloads.
- Vitest for focused domain tests and Playwright for browser-level end-to-end tests.
- Desktop-first responsive layout: optimized for ≥1200px; graceful fallback below 1024px (collapsible sidebar, stacked list/detail); no dedicated phone UX.

### Domain: Gist Description parsing

- A pure parser/normalizer converts a raw Gist Description into a **Title**, optional **Folder**, optional **Collection**, and **Tag** list.
- Optional prefix at the start: `[segment]` or `[segment/segment]`. Exactly one or two non-empty segments after trimming; Folder = first segment; Collection = optional second. Whitespace is collapsed and segments are lowercased.
- Malformed or 3+ segment prefixes remain part of the Title text and produce no Folder/Collection.
- Trailing tag tokens are whitespace-separated tokens beginning with `#`, followed by a letter and then letters, digits, underscores, or hyphens. They are lowercased, deduplicated in first-seen order, and recognized even when no valid prefix exists. Tokens like `#123` remain Title text.
- Title is the Gist Description with trailing Tags removed; bracketed prefix is retained. If Title is empty, fall back to the first filename, then `Untitled Gist`.
- Newlines are collapsed to spaces. Non-conforming descriptions are never rewritten implicitly.
- The right panel shows raw Gist Description editing with live re-parse; parsed breakdown shows Folder and Collection separately, plus Tags.
- Sidebar label may remain "Topics / Tags"; the canonical domain term is **Tag**.

### Data model and local Workspace

- **Workspace** is keyed by authenticated GitHub login and owns all local data.
- **Cached Gist record**: GitHub ID, owner, raw Gist Description, parsed Title/Folder/Collection/Tags, visibility, files (name, content, language, size, truncation flags, raw URL, binary marker), timestamps, GitHub HTML URL, git pull URL, commit/revision URL, starred membership, and cached commit/history summaries.
- **Revision record**: commit SHA (`version`), `committed_at`, `change_status` (`total`, `additions`, `deletions`), commit API URL, derived sequence number (oldest = 1), and optional cached snapshot (Gist Description + files at that SHA).
- **Draft**: local identifier, Gist Description, files map, visibility (default Secret, editable until first publish), timestamps.
- **Pending change set** for a published Gist: base Revision SHA, optional Gist Description edit, file operations (add, modify, rename, delete), timestamps. Auto-saved as the user types and preserved when switching Gists.
- **Comment record**: GitHub comment ID, author login/avatar, body, created/updated timestamps, ownership flag for the current login; cached per Gist.
- **Sync state**: last successful sync time, in-progress status/progress, last error, and starred Gist IDs.
- Token storage is separate from Workspace data: `localStorage` by default with a session-only opt-out.

### Authentication and GitHub boundary

- An auth-session abstraction owns PAT validation, storage, current login identity, Forget token, and future OAuth replacement. A GitHub client abstraction wraps all REST calls; UI never calls `fetch` directly.
- Onboarding: show token setup when no valid session exists; validate the token against GitHub, load the authenticated login, scope the Workspace, then run initial sync.
- Fine-grained PAT with the Gists permission is required for mutations; reads cover the user's own Gists including Secret Gists.
- REST endpoints used: list own Gists (paginated), get Gist detail, create Gist, update Gist, delete Gist, list/get/update/delete Gist comments, list starred Gists, star/unstar Gist, list Gist commits, and fetch a Gist revision by the commit `url` / SHA.
- Standard headers: `Accept: application/vnd.github+json`, pinned `X-GitHub-Api-Version` (verify current version during implementation), and JSON content type for bodies.
- Error taxonomy: unauthenticated/expired token, insufficient permission, rate limited (with retry-after/reset metadata), not found (including remote deletion), validation, network/offline, and unexpected server errors.
- Login identity scopes the Workspace; switching login (future) selects a different Workspace. Forget token removes only the credential. Clear local data wipes the current Workspace after confirmation.

### Sync and Local Cache

- Initial sync paginates the user's Gist list and fetches each Gist's detail to cache file contents, description, truncation flags, and history metadata; requests are queued with bounded concurrency and pacing to respect GitHub's secondary limits.
- Starred membership is synced from the starred-Gists endpoint; secret-gist coverage is verified against a real PAT during implementation.
- Incremental sync refreshes changed Gists (based on remote `updated_at`/Revision changes), removes clean cached Gists missing remotely, and never overwrites a Gist with Draft/Pending changes; dirty Gists capture remote changes as conflict state.
- Sync triggers: app load; after successful mutations; on window focus when data is stale; periodically while the page is visible; manual Sync now from Sync Status or account/settings. Runs never overlap.
- Rate-limit handling honors `Retry-After`, rate-limit reset headers, and exponential backoff; failures leave the Local Cache intact and surface retryable errors.
- Global search, scope counts, and filtering operate on the Local Cache without network calls; comments are excluded from the search index.
- Revision commit statistics and snapshots and comments are fetched on demand when a Gist is opened or Revisions/comments are viewed, then cached.

### Drafts, Pending changes, publishing, and conflicts

- New Gist creates a local Draft; Save to GitHub requires at least one named file. The Gist Description is optional.
- Drafts and Pending changes auto-save locally with debouncing. Save to GitHub publishes only the selected Gist.
- Publishing an existing Gist: fresh GET, compare latest `history[0].version` to the pending change set's base Revision SHA. If equal, PATCH only locally changed fields/files (using GitHub semantics: omitted files unchanged, rename via filename change, delete via null). If different, block and present the conflict choice.
- **Keep local & overwrite remote** applies the local Pending changes over the latest remote state (overwriting only locally changed fields/files and preserving untouched remote files). **Discard local & load remote** replaces the local Gist state with the fresh remote Gist and clears Pending changes.
- Publishing a Draft POSTs the Gist with chosen visibility, replaces the local Draft with the returned Gist record, and selects the real Gist.
- After every publish, re-fetch the Gist to confirm the saved state before clearing Pending changes. There is no atomic compare-and-swap in GitHub's Gist API; a small residual race between pre-check GET and PATCH is accepted.
- Remote-deleted Gist with local work: flag "Deleted on GitHub"; **Save as new Gist** converts the local content into a Draft seeded with the Gist Description and files (visibility editable until published); **Discard** drops the local draft.
- Delete Gist is immediate after confirmation. Deleting an unpublished Draft is local only.
- Immediate GitHub actions: Star/Unstar (optimistic with rollback), Delete Gist, comments, and share/download links. Edits to published Gists' description/files are the only Pending changes for published Gists.

### Revisions and diffs

- Revision list comes from the commits endpoint (paginated). Newest first; numbers assigned ascending from the oldest as 1. Rows display revision number, short SHA, relative time, and additions/deletions totals; newest row gets "Current".
- Selecting revision N fetches snapshot N and N−1 (N = 1 compares against an empty Gist) using the commit `url` endpoint. Snapshots cache locally.
- Diff engine computes unified diffs per changed file; changed files become tabs with per-file `+`/`−` counts. Added files are all additions; deleted files are all removals; renames render as delete + add.
- If the Gist Description changed between revisions, show old → new above the file diffs; omit if unchanged. Raw Gist Description and title metadata participate in the description diff.
- A file's History action filters the Revisions list to revisions where that file's content changed (computed from snapshots).
- Diff view is read-only; "Back to current" returns to the editor; viewing history never mutates Drafts or Pending changes. No restore/revert in v1.
- GitHub exposes no commit messages; Gisthub does not invent local revision labels.

### Comments

- Comments load from GitHub when a Gist opens, are cached per Gist, and render oldest → newest with author, relative time, and sanitized GFM Markdown.
- Composer posts immediately; own comments support immediate edit and delete. Empty comments are rejected; GitHub's 65,535-character limit applies.
- Comments are disabled for unpublished Drafts; on failure the composer preserves text and shows an error. Comments are not part of Pending changes and are excluded from search.

### Search, scope, filter, sort

- Scope union: All gists, Starred, Secret, Public, Untagged, Folder, Folder/Collection, Tag. Exactly one primary scope active at a time.
- Filters: visibility (Any/Public/Secret) and "Only with pending changes", with Clear. Search composes with scope and filters; Esc clears search.
- Sort: Recently updated (default), Recently created, Title A–Z.
- Search is case-insensitive local matching across Title, Gist Description, Folder, Collection, Tags, filenames, and file contents.
- All sidebar counts are facets computed from the Local Cache; the list header shows the scope path and matching count (never the mockup's mismatched placeholder counts).

### UI interactions, files, actions

- Shell: top bar (Local Workspace identity, search, Sync Status, New Gist, avatar; no bell), sidebar (scopes, Folders & Collections, Topics / Tags, cache count, gear, ⌘K hint), list column (scope header, sort, filter, cards), detail pane (breadcrumb, Title, Tag chips, visibility badge, Save to GitHub, Star, Copy URL, View on GitHub, metadata line), right panel (Gist Description editor/parsed info, Visibility, Files, Revisions, Actions), status bar (Local Cache state, pending count, active file stats).
- Account/settings popover is shared by gear and avatar: token status, Replace/Forget token, Sync now, theme toggle, Clear local data, link to GitHub token settings.
- File view is read-only syntax-highlighted with Raw/Copy/Edit/History controls; Edit enters CodeMirror editing for that file; Add file, rename, and delete come from the Files panel. Preview is a mode for the active Markdown file and disabled otherwise.
- Raw opens GitHub's raw URL (disabled for Drafts/new unsaved files). Copy copies displayed content including Pending changes. Binary/image files show an "Open on GitHub" fallback. Files with API `truncated: true` (>1 MB) open via raw URL and are not editable in-app; Gists with top-level `truncated: true` (>300 files) show the available files and link to GitHub for the rest.
- Download ZIP navigates at top level to `{html_url}/archive/{sha}.zip` (derived pattern to verify during implementation). Clone via HTTPS copies `git_pull_url`. Copy URL copies `html_url`; View on GitHub opens `html_url`.
- Visibility is read-only: Secret Gists show a "Change on GitHub" link for the web-only secret → public path; public → secret is shown as impossible/not offered. Draft visibility is editable until publish.
- Markdown preview and comments sanitize output and reject raw HTML; the app avoids third-party scripts, uses a restrictive CSP, and never logs the PAT.

### Future OAuth seam

- Auth and GitHub client interfaces are independent of React components and storage; a future OAuth provider can supply and refresh tokens from a backend without changing sync, draft, parser, or UI behavior.
- Workspace scoping by GitHub login is in place from v1 so multi-user data separation does not require a migration.

## Testing Decisions

### What makes a good test

- Test observable behavior and user-facing outcomes, not internal implementation details. Avoid asserting on private functions, component internals, CSS class names, or Dexie table shapes.
- Prefer the highest seam possible and mock only at the network boundary (`api.github.com`). Use real IndexedDB/localStorage in browser tests.
- Tests must be deterministic: a stateful fake GitHub Gist API replaces network calls; no live GitHub dependency in the automated suite.
- Use accessible queries (roles, labels, visible text) for UI tests and fresh isolated Workspaces per test.

### Proposed test seams (please confirm)

1. **Primary seam — browser app with fake GitHub API (Playwright):** drive the real UI end to end with a stateful fake GitHub service intercepting `api.github.com` requests and real IndexedDB/localStorage. The fake implements Gists, files, commits/revisions, comments, stars, pagination, and error injection (401/403/404/429/5xx, rate-limit headers, truncation, conflict-inducing remote edits).
2. **Focused seam — pure domain logic (Vitest):** direct contract tests for the Gist Description parser/normalizer, revision diff computation, scope/filter/search/sort selectors, and pending-change/conflict helpers.

No prior test art exists because the repository is greenfield; these seams establish the conventions.

### Modules covered at each seam

- **Browser seam (Playwright):** onboarding/PAT validation, Workspace scoping, initial and incremental sync, offline reading/editing, organization-driven sidebar facets, scope/filter/sort/search flows, Draft lifecycle, pending-change editing, publish and conflict choices, remote-deleted drafts, revision diff view and per-file history, comments (list/add/edit/delete/disabled on Drafts), Star toggle and Starred scope, sharing links/clipboard/download, delete flows, theme switching/persistence, account/settings, Markdown sanitization, truncated/binary fallbacks.
- **Focused seam (Vitest):** prefix parsing (1/2/malformed/3+ segments, normalization, lowercase), tag recognition/dedupe/order, title/prefix retention and fallbacks, newline collapsing; revision numbering and diff generation (v1 vs empty, added/modified/deleted/renamed files, description changes); facet counts and scope/filter/search/sort; visibility/pending filters; conflict comparison and file-operation mapping for PATCH payloads.

## Out of Scope

- Multi-user GitHub OAuth, backend services, token-exchange proxy, sessions, and expiring-token refresh.
- Forking, comments notifications, notification bells, and any notifications UI.
- Star counts or GraphQL API usage.
- "More …" overflow menu and a separate command palette.
- Binary/image upload, binary file editing, and file previews beyond the GitHub fallback.
- Revision restore/revert and local revision notes.
- A local git-like commit history feature for local changes (future idea, separate from GitHub Revisions).
- A dedicated mobile/phone layout.
- GitHub Enterprise Server/custom host support; v1 targets `github.com` / `api.github.com`.
- Deployment automation, CI pipeline configuration, and browser-extension packaging.

## Further Notes

- This spec has not been published to an issue tracker and has not received the `ready-for-agent` label because `/setup-matt-pocock-skills` has not yet configured a tracker. Run that setup and then `/to-tickets` to slice this spec into tracer-bullet tickets.
- The locked design artifacts remain the source of truth: the project glossary, ADRs 0001–0003, the shared-understanding document, and the mockup.
- The mockup still needs cleanup to match the locked design: remove the bell, star count, and "More …" button; restore the Secret → Public "Change on GitHub" hint; fix the `28` vs `26` count mismatch and scope header; add the comments panel under the editor; add light-theme variants.
- Re-verify with a real PAT during implementation: starred secret-Gist coverage in `/gists/starred`, description length/newline behavior, the archive ZIP URL pattern, and the current GitHub REST API version header.
- GitHub's Gist API has no conditional writes; conflict detection is optimistic and in-app only. Do not imply atomic conflict prevention in UI copy.
- The two testing seams above are proposed and should be confirmed before ticket slicing/implementation.
