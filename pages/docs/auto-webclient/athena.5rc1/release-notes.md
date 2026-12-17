---
layout: "doc"
origin: "auto-webclient"
language: "release notes"
version: "athena.5rc1"
type: "release notes"
url: "/pages/docs/auto-webclient/athena.5rc1/release-notes.html"
---
## athena.5rc1 (after athena.4)

Changes:
- Collections: the new `list` collection feature shows the entries of a small collection as a list of
  labels, with an optional `label` property and `indicators`: a dot for each listed state the entry is
  in, with a description and a style (default, the style of the state, or a color). Hovering an entry
  shows its outline properties and indicators. The `@list` annotation is deprecated and gives a
  warning; use the `list` feature instead
- Reference collections in the collection property list use the new label picker, with re-ordering
- The entry style is shown as a line in breadcrumbs, references and text inputs, and in front of
  reference options (inline candidates are laid out as reference options)
- Outline properties are inherited along the key reference chain: the popup shows the outline
  properties of the referenced entries too, with a heading per level
- Printing: the whole page is printed, windowed table rows are built before printing, and the planning
  prints in landscape when it is wide and builds all its rows first
- Planning: grab the planning to scroll, move a reference range into view, build only the tags that
  show, and no accidental navigation by a sideways swipe
- Queries: a query whose filters changed only requests the widened part; the default sort is included
  in the reference set members query; the texts filter can be cleared
- A datastore that rejects a save keeps the unsaved values in the client, and unanswered mutations are
  rejected when the connection closes
- Fixes: candidates of a rule in a collection default are filtered correctly, a parent step in a
  candidate no longer alters the shared main rule path, and the "collection must contain at least one
  item" message is no longer shown wrongly
- Reports: report names may contain non-ASCII characters, uploads that cannot be stored are reported,
  downloads have a time limit and can be cancelled, and the configured timezone applies to report
  generation
- Excel reports: graph query columns, row order and decimals are correct, and templates that cannot
  be used fail the report

### Before the upgrade

Nothing.

### After the upgrade

From athena.4 the syntax is unchanged. Replace `@list` by the `list` collection feature to get rid of
the deprecation warning.
