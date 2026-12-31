# Encode organization metadata in the Gist Description

Gisthub needs Folders, Collections, and Tags, but GitHub Gists expose only a flat description field and files. We encode organization directly in the single-line Gist Description as an optional `[folder/collection]` prefix followed by a title and trailing `#tags` — for example, `[projects/react] useLocalStorage hook #react #typescript #hooks` — with the first segment acting as the Folder and the optional second segment as its Collection. GitHub remains the single source of truth: metadata travels with each Gist and will continue to work for a future multi-user version without a backend database or migration. Descriptions that do not follow the convention are shown verbatim as unfiled, untagged Titles and are never rewritten implicitly.

## Considered Options

- **Local-only metadata in IndexedDB**: simple, but lost when browser data is cleared and unable to travel across devices or to other users.
- **Backend database**: supports richer metadata, but adds infrastructure, authentication, and sync work that a single-user, GitHub-backed app does not need.
- **Metadata file inside each Gist**: self-contained, but pollutes the user's files on GitHub and creates extra Revisions when metadata changes.

## Consequences

- Organization is visible in GitHub's own UI as part of the Gist Description.
- The description is treated as single-line, and parser behavior is part of the product contract.
- GitHub documents no description length limit, so the parser must tolerate long descriptions gracefully.
