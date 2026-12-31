# Local-first drafts with explicit publish

Drafts and pending changes live in the browser's local storage (IndexedDB) and reach GitHub only when the user clicks Save to GitHub; background sync refreshes clean Gists and never silently overwrites dirty drafts. GitHub's Gist API supports no conditional writes (`If-Match` is unsupported), so before publishing Gisthub compares the draft's base revision SHA with a fresh GET; if the remote Revision changed, publishing blocks and offers **Keep local & overwrite remote** or **Discard local & load remote**.

## Considered Options

- **Remote-first saves on every edit**: simpler and always in sync, but loses offline drafting and the pending-changes model, creates a Revision per save, and leaves no local recovery path.
- **Last-writer-wins**: simple, but silently destroys either the user's draft or remote edits.

## Consequences

- There is no atomic compare-and-swap; a small race remains between the pre-publish GET and the PATCH, so Gisthub re-fetches after publishing to confirm the saved state.
- A Gist deleted on GitHub while a draft exists leaves an orphaned draft that can be saved as a new Gist or discarded.
- A new Gist is a Draft until first published; visibility stays editable until then and is locked by GitHub's rules afterward.
