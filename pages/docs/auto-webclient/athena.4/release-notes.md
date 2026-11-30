---
layout: "doc"
origin: "auto-webclient"
language: "release notes"
version: "athena.4"
type: "release notes"
url: "/pages/docs/auto-webclient/athena.4/release-notes.html"
---
## athena.4 (after athena.3)

Changes:
- CSV import: the popup shows a progress bar and the toolbar shows the rows done
  while importing; the popup closes when the import is done
- CSV import: the import stops at the first batch that is not saved; the rows
  after it are reported as not imported
- A window shows its loading indicator while its own view is rendering, instead
  of whenever the client is busy
- The client stays responsive while it processes datastore updates, renders
  entries and receives query results
- Render performance upgrades

### Before the upgrade

Nothing.

### After the upgrade

From athena.3 the syntax is unchanged.
