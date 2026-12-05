# Licensing and rights

This notice states what the repository offers under open license and what remains
outside that grant. Nothing here is a legal conclusion about fair use or
downstream redistribution rights.

## Own expression (CC BY 4.0)

The original material listed below is offered under **CC BY 4.0**.

| Material | Location |
|---|---|
| Rule rows | `lexicons/*.md` |
| Convergence principles | `PRINCIPLES.md` |
| Reasoning-card prose | `reasoning/**` |
| Entrypoint prose | `README.md`, `AGENTS.md`, `GATE.md`, `INSTALL.md`, `CLAUDE.md`, this notice |
| Trigger index | `meta/trigger-index.jsonl`, `meta/routes.json`, `meta/principles.json`, `meta/routes/*.jsonl` |
| Bibliography registry | `SOURCES.md` |

A rule states a condition and the action it calls for. What it takes from a
source is the *idea*, not the source's sentences. Material that reproduces a
source's phrasing rather than restating its mechanism is a defect.

`SOURCES.md` lists works and what they feed. It is a registry, not licensed
source text and not chapter-level commentary.

Attribution string:

> Heuristics Canon by Daniel Arcé (github.com/darce/heuristics-canon), licensed under CC BY 4.0.

## Outside the CC BY grant

The CC BY 4.0 grant covers the original material listed above. The following
material remains outside the grant.

- third-party books, papers, standards, or other works identified in
  `SOURCES.md` or rule `Src` cells;
- any quotation, paraphrase, or chapter-level condensation of those works;
- third-party marks, titles, or identities used only for citation.

Cited works remain the property of their authors and publishers. Citation is
not a license to reproduce expression. Obtain original works through ordinary
legal channels.

## Tooling

Any tooling distributed with this repository is MIT-licensed. This repository
publishes the rule corpus only and ships none.

## Integrity

Published releases include `meta/release-manifest.json` with SHA-256 digests
for lexicons, reasoning files, `AGENTS.md`, `CLAUDE.md`, `GATE.md`, `INSTALL.md`,
`NOTICE.md`, `PRINCIPLES.md`, `README.md`, `SOURCES.md`, `meta/trigger-index.jsonl`,
`meta/routes.json`, `meta/principles.json`, and `meta/routes/*.jsonl`. The
manifest also lists the published rule IDs.
Pin a release tag and verify digests when integrity matters. See
[INSTALL.md](INSTALL.md#pin-and-verify).

_Last reviewed: 2026-12-04._
