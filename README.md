# vista-docs

A trial of searching VA's published VistA manuals in the reader's own
browser, with no server. The test page is at
https://vista-forge.github.io/vista-docs/ and is not the VistA Docs site,
which is reached from https://vista-forge.github.io/.

- `search.db.gz` and `starter.db.gz` are made from the public manuals release
  `manuals-2026-11-08` of
  [toolkit-releases](https://github.com/vista-forge/toolkit-releases). The
  manuals come from the [VA Software Document Library](https://www.va.gov/vdl/).
- `expect.json` holds the right answers to the page's four test searches.
- `sqlite/` is the official browser build of [SQLite](https://sqlite.org/),
  version 3.55.0, under the licence in `sqlite/LICENSE.md`.

This is an independent project, not a VA website.
