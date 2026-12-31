# Gisthub

Gisthub is a browser-based alternative front end for managing GitHub Gists. This glossary defines the shared language for the Gisthub domain.

## Language

**Gist**:
A GitHub-hosted snippet made up of one or more files, a description, and either public or secret visibility.
_Avoid_: Snippet, paste

**Gist Description**:
The single text field GitHub stores as a **Gist**'s description. Gisthub interprets it as encoded organization metadata and a title.
_Avoid_: Caption, summary

**Folder**:
The first segment of the bracketed prefix in a **Gist Description** (for example, `projects` in `[projects/react]`), grouping one or more **Collections**. A single-segment prefix such as `[WIP]` creates a Folder with no Collection.
_Avoid_: Group, category

**Collection**:
The optional second segment of the bracketed prefix in a **Gist Description** (for example, `react` in `[projects/react]`), always nested under exactly one **Folder**.
_Avoid_: Subfolder, category

**Title**:
The displayable name of a **Gist**: the text of its **Gist Description** after removing trailing **Tags**, retaining any **Folder**/**Collection** prefix (for example, `[projects/react] useLocalStorage hook`).
_Avoid_: Gist name, heading

**Tag**:
A lowercase label attached to a **Gist** through trailing `#token` markers in its **Gist Description**, used to filter gists.
_Avoid_: Topic, hashtag

**Public Gist**:
A **Gist** that is visible to everyone and discoverable on GitHub.

**Secret Gist**:
A **Gist** that is hidden from discovery but readable by anyone who has its URL; it is not private.
_Avoid_: Private Gist

**Draft**:
A locally created **Gist** that has not yet been published to GitHub. A Draft's visibility can still be changed until it is saved.
_Avoid_: Local Gist, temporary Gist

**Pending changes**:
Unpublished local edits to a **Gist**'s **Gist Description** or files, waiting to be published to GitHub.
_Avoid_: Unsaved changes, dirty state

**Local Cache**:
The browser-local copy of published **Gists** and their **Revisions** that powers browsing, search, and offline access. GitHub remains the source of truth.
_Avoid_: Local store, mirror

**Workspace**:
The local data belonging to one GitHub account: its **Local Cache**, **Drafts**, and **Pending changes**.
_Avoid_: Profile, account

**Revision**:
A GitHub-recorded snapshot of a **Gist** at a point in time, identified by its commit SHA. A Gist's revisions form its change history.
_Avoid_: Version, commit, history entry
