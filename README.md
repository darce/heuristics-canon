# Heuristics canon

A library of 1,969 short, checkable rules across 12 domains for software
engineering, writing, product strategy, security, and judgment under
uncertainty. Nearly every rule draws on a published book, paper, or standard.
The registry's 291 entries comprise 287 published works, one discovery-only
entry (`ai-writing-tropes`), and three unsourced practice labels. Twenty-seven
rules carry a practice label, 25 with no published work beside it. Seven tier-J
security rules are marked as unverified-passage hypotheses. All apply at
their stated tier. [SOURCES.md](SOURCES.md)

That makes the canon a grounding layer for planning, writing, and review. It
holds the cited evidence you or your agent check a decision against, so a
recommendation rests on a source you can open rather than on someone's say-so.
It does not run the work, pick your tools, or decide for you. The person or
agent doing the work still chooses which rules apply.

A rule names something you can observe in the work, says what to do about it,
and gives you one question to ask. Every rule has a permanent ID, such as
`RES-02`, so a person or a tool can cite it in a review, a plan, or a commit
message instead of restating the argument.

## A rule at work

You are reading a marketing brief before it goes to an agency. Its proof of
demand is a survey in which people said they would buy. That matches
[GTM-01](lexicons/business-marketing.md#gtm-01), **Ask them to buy**: stated
intent is not demand. GTM-01 is tier B, so the brief waits until it shows paid
intent, such as a pre-order or a paid pilot, or carries a written exemption.
You write `[GTM-01]` in the margin and move on to the next line.

## Reading a rule

Each lexicon is a Markdown table, and each row is one rule:

```text
| RES-02 | Connect/read/pool-checkout/HTTP client with no timeout | Timeout on every blocking call … | What bounds this wait? | B·w | Release It!, ch. 5 |
```

| Column | What it holds |
|---|---|
| ID | The permanent ID; the row's anchor is `#res-02` |
| Trigger | What you can see in the work when the rule applies |
| Rule | The rule's name in bold, then what to do and why |
| Answers | The question to ask when the trigger appears |
| Tier·phase | How hard the rule is, and when in the work it tends to apply |
| Source | The work behind the rule, listed in [SOURCES.md](SOURCES.md) |

The tier sets how hard a rule is:

- `B` blocks the work until you fix the issue or record an exemption.
- `S` is a strong default with named exemptions.
- `J` calls for your judgment.

Across lexicons, these labels keep the same action meaning, but the consequence
bar that separates B from S is domain-specific. In security, B marks a missing
safeguard that risks an exploit, data loss, or an authorization bypass. In
business and marketing, B marks an existential or irreversible mistake. When a
route crosses lexicons, read each rule against the Tier bar in its owning
lexicon. A B in one domain is a blocker under that domain's bar, not a
cross-domain severity ranking.

Rules are evidence-backed defaults. They do not override your judgment, the
facts in front of you, or a documented exemption.

## Using it with an agent

Give your agent a verified local copy of the canon rather than pasting rules into
a prompt, and tell it which surfaces should trigger a lookup so it skips the
canon on routine edits.

1. Pick a release tag from the [releases page](https://github.com/darce/heuristics-canon/releases).
2. Download or clone that tag into a visible folder named `heuristics-canon-<tag>`
   beside your projects. Verify its SHA-256 checksums once when installing with
   the commands in [INSTALL.md], then keep the folder read-only.
   For day-to-day agent work across projects, point `heuristics-canon-current`
   at the latest verified folder with `ln -sfn heuristics-canon-<tag>
   heuristics-canon-current` from their parent directory, and pass
   `<parent>/heuristics-canon-current` as `<canon-path>`. One verified symlink
   swap upgrades all local repos. For CI, benchmarks, or locked audits, pass
   the exact `heuristics-canon-<tag>` folder instead so updates cannot shift
   results mid-run. Agents must read and cite the concrete `version` in
   `meta/release-manifest.json`, never `"current"`. Updating the symlink is an
   explicit operator step; agents must never auto-fetch or auto-upgrade the
   local copy during a routine review.
3. Embed [GATE.md](GATE.md) in your project's agent instructions, or paste the
   prompt below once with the folder's full path as `<canon-path>`. If your
   harness auto-loads a harness-specific file instead of `AGENTS.md`, such as
   `CLAUDE.md`, embed [GATE.md](GATE.md)'s text there or import the project
   file that holds it so the gate is not silently skipped.

```text
A read-only copy of the heuristics canon is at <canon-path> (release version is in meta/release-manifest.json).
Consult it before you decide or approve anything that touches access control, secrets, or untrusted input reaching SQL, a shell, a path, a template, or a prompt; locks, shared state, retries, timeouts, or ordering; a database schema, migration, query, index, or data deletion; prompts, tool definitions, skills, RAG/retrieval, or agent instructions; evaluation data, metrics, splits, or thresholds; exported names, routes, flags, or wire formats; an architecture proposal, ADR, or delivery plan; or a claim about results, safety, security, or performance.
Also consult it whenever I ask for a canon check. Judge by what the change
touches, never by size, file count, or what I called it. A one-line change to
a listed surface counts. "Review" alone is not a trigger; apply the same
surface test to the change under review.
If unsure whether a listed surface is touched, run Quick check. For anything
else, skip it and do not mention it.
When consulted, start at AGENTS.md. Pick route keys in meta/routes.json or the
routing table in AGENTS.md and read meta/routes/<route>.jsonl for each selected
route. On older tags with only meta/trigger-index.jsonl, filter it by route.
Open full rows only for fired triggers. Keep full trigger indexes and lexicon
files out of context. Cite a rule only when it was kept after checking its
Trigger cell and Answers question and it changed, blocked, exempted, or
escalated a decision in this turn. Zero firing rules is a normal result; never
stretch a trigger to fit compliant work. If a listed surface is touched (or a
check was requested) and the copy is missing or unreadable, keep working unless
I set a hard stop-gate, and write "Canon: not run (unavailable at <canon-path>)"
or "Canon: not run (unreadable at <canon-path>)" once; on a manifest digest mismatch, do
not cite rows and write "Canon: not run (digest mismatch at <canon-path>)".
```

Projects in the same parent directory can share one copy of a tag. If your
agent cannot read local files, such as in a web chat, it can fetch raw files at
the pinned tag. Fetch one `meta/routes/<route>.jsonl` shard to scan the route
without Python. See [Read without a local copy][install-raw] in `INSTALL.md`.

A gated review runs in two steps. [GATE.md](GATE.md) decides whether to consult
the canon, and [AGENTS.md](AGENTS.md) picks the depth. Targeted changes take a
**Quick check** that scans one route and walks principles only on a tier-B
hit. Design proposals, evaluation plans, multi-surface changes, and explicit
full reviews take the **Full protocol** with cross-domain principles and
reasoning cards.

```text
  you                                    the agent
  ---                                    ---------
  "Check this launch brief               checks GATE.md (claims surface matches)
   against the canon."              -->  opens AGENTS.md -> routes to pricing_positioning_or_launch
                                         reads meta/routes/pricing_positioning_or_launch.jsonl
                                         opens full rows only for fired triggers
                                         edits the brief where a rule applies
                                    <--  the edited brief and a short list:
                                         each change, and the rule ID behind it
  you read the list and
  keep or undo each change
```

The list is what makes the review checkable. An agent can miss a trigger, or
apply a rule to a case its exemptions cover. With the ID, you can open the
rule and decide in under a minute.

You say what the work is and, if it helps, where to look. The agent chooses
which rules to read. Here are three requests, each with the rules an agent
might cite on a typical draft or diff.

**A backend pull request** spanning two routes (security and concurrency) that
adds an endpoint with an unverified object ID, an HTTP call with no timeout,
and a dual write to SQL plus a search index:

```text
Check this endpoint change against the heuristics canon.
```

```text
WEB-08   B  handler query    uses path ID without checking owner       verify tenant/owner before read or write
RES-02   B  HTTP client      no request timeout configured             bound every blocking network wait
DATA-14  B  save path        writes DB and search index independently  derive the index from the DB change log
```

**A campaign brief** spanning two routes (strategy and launch) that sets
targets without naming an obstacle, leans on a survey, funds press before a
conversion path, uses a pun title, and uses bare trust adjectives:

```text
Review this campaign brief against the heuristics canon.
```

```text
STRAT-20  B  goals section    lists targets, never names the obstacle   say what stands in the way
GTM-01    B  "demand" section survey says people would buy              get a paid pre-order first
GTM-05    S  media plan       press spend before a way to convert       build the path, then buy press
GTM-07    S  campaign title   pun that needs explaining                 one feeling, said plainly
CLM-04    S  claims           "secure" and "compliant" as adjectives    say how, where, and what fails
```

**A blog post** with manufactured contrast pivots, vague magnitude words, and
misplaced em-dashes:

```text
Edit this post with the canon's writing rules. Keep my argument.
```

```text
WRIT-07  B  three "not X, it's Y" pivots             keep at most one
WRIT-05  S  "significant, notable" without numbers   state the measured size
WRIT-30  S  em-dash creates a misleading parse       reposition or replace the punctuation
CLM-04   S  "secure" as a bare adjective             mechanism, location, failure
```

A good answer cites a handful of IDs, each beside a concrete line, and says
what changed and why. Zero rules is a normal result when no trigger fires; do
not ask the agent to cite rules just to prove it read the canon. Twenty rules
for a one-page brief means the agent read too much. Ask it to keep only the
rules whose trigger it can point to.

### Integration pitfalls

When wiring the canon into your project's agent setup, avoid four common
mistakes:

- Do not paste canon pointers into every routine or per-task skill; keep one
  trigger gate at the project root for high-stakes surfaces.
- Do not copy static rule-ID lists or `no canon row` placeholders into skill
  prose. Let the agent open the relevant route shard on demand.
- Do not turn a missing or digest-mismatched canon copy into a hard stop in
  automation unless you explicitly want a stop-gate; fail open and log
  `Canon: not run` once.
- Do not write prose checklists for checks a linter or CLI refusal can enforce
  deterministically.

## What is inside

| Path | What it is |
|---|---|
| [GATE.md](GATE.md) | Standalone trigger gate: which surfaces consult the canon and which skip it |
| [AGENTS.md](AGENTS.md) | Agent guide with two review depths, 37 artifact routes, and phase codes |
| [INSTALL.md] | Installation, checksum verification, and raw-file access |
| [CLAUDE.md](CLAUDE.md) | Short instructions for agents opening the canon directory |
| [lexicons/](lexicons/) | 1,969 rules in 12 domain files, grouped into 75 families, keyed by permanent ID |
| `meta/routes.json` | Machine-readable index of route keys, families, and shard paths (about 11 KB) |
| `meta/routes/<route>.jsonl` | 37 shards for scanning one route at a time (about 20 to 145 KB raw, about 7 to 60 KB with the Python filter in [INSTALL.md](INSTALL.md#filter-a-route-shard)) |
| `meta/trigger-index.jsonl` | Full data-only index for tools that query across routes (about 905 KB) |
| `meta/principles.json` | Machine-readable index of principles and their sibling rule IDs (about 4 KB) |
| [PRINCIPLES.md](PRINCIPLES.md) | 20 convergence principles: failures that rules from unrelated fields describe in different words |
| [reasoning/](reasoning/) | 32 reasoning cards: optional decision depth when several rules share one trade-off |
| [SOURCES.md](SOURCES.md) | Registry of 287 published works, one discovery-only provenance entry, and three unsourced practice labels |
| [GRAPH.md](GRAPH.md) | Cross-reference graph showing how the lexicons connect |
| [NOTICE.md](NOTICE.md) | License, attribution, and file-checksum rules |

Sizes use decimal KB (1,000 bytes). Trigger data includes rule IDs, routes,
cards, principles, triggers, and review questions. The `source_state` field
flags published citations (`published`), unsourced practice (`practice_label`),
discovery provenance only (`discovery_only`), or a proposed control whose
primary passage has yet to be verified (`hypothesis_unverified`).

The 12 lexicons cover accessibility, business and marketing, depiction, design,
engineering, epistemics, graph theory, interaction and UX, ML systems,
planning, security, and writing. Depiction sets what a description may claim
about what it depicts; epistemics covers judgment under uncertainty. Within
each lexicon, rules are grouped into families with short prefixes, such as
[`RES`](lexicons/engineering.md#fam-res) for resilience or
[`WRIT`](lexicons/writing.md#fam-writ) for writing.

## Principles and reasoning cards

Most reviews stop at the one-line rule. When a trade-off spans several rules,
[PRINCIPLES.md](PRINCIPLES.md) and [reasoning/](reasoning/) add depth.

[PRINCIPLES.md](PRINCIPLES.md) records 20 failures that rules from unrelated
fields describe in different words. When a rule you applied appears there, the
rules beside it offer independent checks of the same failure, so a database
schema review can draw on evidence from forms, contracts, or experiments. Treat
those sibling rules as a second opinion rather than extra citations.

The 32 cards in [reasoning/](reasoning/) each cover one trade-off that several
rules share. Each card lays out its triggers, causal mechanism, required action,
competing pressures, evidence that would refute the rule, and verification
steps.

## License and sources

[NOTICE.md](NOTICE.md) covers licensing, attribution, and checksum
verification. The rules, principles, cards, entrypoint docs, and trigger data
are licensed under CC BY 4.0. The repository publishes data only, ships no
executables, and includes SHA-256 file checksums in
`meta/release-manifest.json`. The license does not cover the works listed in
[SOURCES.md](SOURCES.md); obtain those through ordinary legal channels.

[INSTALL.md]: INSTALL.md
[install-raw]: INSTALL.md#read-without-a-local-copy
