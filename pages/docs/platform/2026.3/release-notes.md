---
layout: "doc"
origin: "platform"
language: "release notes"
version: "2026.3"
type: "release notes"
url: "/pages/docs/platform/2026.3/release-notes.html"
---
## 2026.3

Platform 2026.3 brings model 109, with partitions. A 2026.2 project first runs `./alan fetch`, which
brings the 2026.2 `alan` script that carries the upgrade command.

Run `./alan upgrade platform 2026.3` from the project root. `./alan upgrade` first fetches
the latest builds of the current versions, its own script included, then checks that the project
builds and every deployment packages, writes `versions.json`, fetches the bundles, runs the
transformations the new bundles ship for the old versions (interface, model, system types, in that
order), formats every directory of a changed component with the pretty printer, then builds,
compiles the migrations and packages every deployment. When one of these fails, the upgrade stops
and names the command that failed; every deployment can be checked on its own with `./alan package
dist/project.pkg deployments/<name>`. A stopped upgrade continues with `./alan upgrade`, and
`./alan upgrade --abort` ends it; `./alan upgrade --help` lists both. Its report lists every changed component with the path of its RELEASE.md, and
what is left by hand.

Deployments: a system deployed from a configuration template must now set every option of a plural
type with a static keyset in `deployment.alan`, as a custom system already had to; for such a system
these options used to be optional. For a connector system with `configuration: 'default'` these are
`'texts'` and `'integers'`, with a value for each of their keys. `./alan upgrade` does not fill them
in: choose each value (`instance/values.json` is not read). `./alan package` names every option that
is missing.

Session manager: 2026.3 publishes session-manager 35; 34 is withdrawn, do not deploy it. A 2026.3
project on 34 runs `./alan upgrade system-type session-manager`. Its configuration in every
`deployment.alan` changes by hand, `./alan upgrade` does not do this: delete `'token interval'` (a
session now lasts until its `'token limit'` or logout) and add `'openid authority client secrets'`,
keyed like `'openid authority client ids'`, `( )` when no authority has a secret. An OpenID login
now returns to `<base uri>oidc/resume`: register that address with the client at every provider
before the application moves to 35, or the provider refuses the login.

Web clients: 2026.3 publishes auto-webclient athena.4 and webclient athena.4.0 (since athena.2: a
derived property opens its derivation, queries in graph order, actions inside operation parameters,
CSV import progress, a client that stays responsive while it processes updates). `./alan upgrade
platform 2026.3` moves a 2026.2 project to them with the platform. A project already on 2026.3 runs
the same command; it then moves only the system types, a session manager on 34 included (see above).
The bundles convert an auto-webclient system on zora.1, zora.2, zora.3, zora.4, athena.1, athena.2 or
athena.3, and a webclient system on zora.3.0, zora.3.1, zora.4.0, athena.1.0, athena.2.3 or
athena.3.1. A webclient system on another version, such as zora.1.0 or athena.2.0 (the 2026.3 pin so
far), is changed by hand, fixing what the build reports; athena.2.1 to athena.2.3 have no notes of
their own. The RELEASE.md of a bundle covers only its last step (auto-webclient athena.4 after
athena.3, webclient athena.4.0 after athena.3.1). A project also reads the notes of each version
between its own and athena.4. They are published from athena.1 on, at
`https://alan-platform.com/pages/docs/<system type>/<version>/release-notes.html`: auto-webclient
athena.1, athena.2 and athena.3, webclient athena.1.0, athena.2.3 and athena.3.1. They give the hand
fixes the build reports, such as the planning annotations (auto-webclient athena.2). For a project
that comes from zora.1 the athena.1 notes also list checks the build does not report ("Check by
hand"); the upgrade report does not name them.
