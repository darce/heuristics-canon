# Agent guide

This repository is a citation target. The project that sent you here decides
when to consult the canon and whether a missing copy blocks work. If it gave no
trigger list, read [GATE.md](GATE.md). This file says how to apply the canon,
not when.

For people: [README.md](README.md). Standalone gate: [GATE.md](GATE.md).
Card format: [reasoning/CONTRACT.md](reasoning/CONTRACT.md). Card inventory:
[reasoning/README.md](reasoning/README.md).

## Before you read further

Use one of two depths:

- Quick check (default for targeted changes not listed under Full protocol):
  match one route, filter `meta/trigger-index.jsonl` by that route via a local
  retrieval CLI (if your project provides one) or the bounded command below
  (never load the ~851 KB index or any lexicon file whole), open full rows only
  for fired triggers, and stop if nothing fires. Skip cross-domain
  `PRINCIPLES.md` sibling walks unless a tier-B trigger fires.
- Full protocol (for design proposals, ADRs, evaluation or experiment plans,
  multi-surface changes, or an explicit full-review request): run Steps 1 to 8
  below, including [PRINCIPLES.md](PRINCIPLES.md) cross-domain siblings and
  matching reasoning cards, while still filtering the index and opening only
  fired rows.

## Consumer contract

- IDs are the API. A published `[FAM-NN]` never changes meaning, and it is
  removed only in a breaking release.
- Pin a release tag, not `main`. Verify digests against
  [`meta/release-manifest.json`](meta/release-manifest.json) once when
  installing or updating a local copy (and whenever integrity is in doubt), not
  by re-hashing every file on every review turn (see
  [Pin and verify](#pin-and-verify)).
- Semver: removing a published rule ID or reasoning card is a major change;
  adding one (or relocating rules between lexicons, or extending the public
  entrypoint contract) is minor; changing content at the same path is a patch.
- The tier sets a rule's force. `B` blocks; `S` is a strong default with
  named exemptions; `J` needs context. A context-poor agent escalates a `J`
  rule; it does not skip it.
- Rules are evidence-backed defaults. They do not override the task, observed
  facts, or a documented exemption.
- Consumer integration boundaries: route once at the project root gate
  ([GATE.md](GATE.md)) rather than embedding canon pointers, static rule-ID
  lists, or `(no canon row)` placeholders in routine or per-task skills. Never
  make a missing or digest-mismatched canon copy a hard stop in automation
  unless the operator explicitly sets one, and keep deterministic checks in
  code or lints rather than prose checklists.

## Apply the canon

Go deeper only when the decision needs it:

```text
trigger scan  ->  rule row  ->  reasoning card  ->  original source
(trigger-index)   (lexicons/)   (reasoning/)        (publisher's copy)
```

1. **Route.** Match what the change touches to the
   [routing table](#routing-by-artifact); a rule fires on what changed, not on
   its file type. Under Quick check, if the first route does not fit, try one
   other route, then stop; under Full protocol for multi-surface changes, scan
   each touched route. When no route matches, write
   `Canon <release>: no route matched` if a check was requested, and nothing
   otherwise. Write `0 fired` only after reading the Trigger cells of that
   route's families.
2. **Filter the trigger index by route.** Route keys in
   `meta/trigger-index.jsonl` are the routing-table labels with spaces replaced
   by underscores (for example, `database_schema_or_migration`). Use a local
   retrieval CLI over `meta/trigger-index.jsonl` when your project provides
   one, or run the bounded filter under
   [Read and cite a row](#read-and-cite-a-row) (output is about 6 to 53 KB
   depending on route), narrowed by phase bucket when helpful. Never load the
   whole index (~851 KB) or a whole lexicon file (~25 KB to 340 KB) in either
   Quick check or Full protocol.
3. **Keep only rows that fire on the artifact.** Keep a row when you can quote
   the line in the target artifact that satisfies its `Trigger` cell and the
   row's `Answers` question has a failing or unknown answer there; otherwise
   drop it silently and never stretch a trigger to fit compliant work. A kept
   `B` row leaves only by fix, documented exemption, or escalation. Read the
   whole row, especially exemptions and tier. Distinguish source states cleanly:
   - A broken anchor or a `Source` slug that does not resolve in `SOURCES.md`
     is a corpus defect: report it instead of citing the rule as authority.
   - Rows explicitly marked as unsourced practice (`bootstrap`,
     `agent-operations`, `video-pipeline-practice`) still apply at their stated
     tier; cite their source as `practice label` per Step 7.
   - Rows whose `Rule` cell contains `*Hypothesis — primary passage unverified;
     proposed control.*` apply at tier `J`: evaluate the risk in context (a
     context-poor agent still escalates a `J` rule) and cite with
     `hypothesis; primary passage unverified`.
4. **Check principles (Full protocol, or Quick check on a tier-B hit).** If
   [PRINCIPLES.md](PRINCIPLES.md) lists a kept rule, retrieve its siblings from
   unrelated domains and look for the same mechanism in the new material.
   Siblings are mechanism checks, not votes and not a checklist. See
   [Agent application](PRINCIPLES.md#agent-application).
5. **Open cards (Full protocol).** Open a reasoning card only when two or more
   kept rules list it (check the `cards` field in `meta/trigger-index.jsonl`),
   once each in ascending slug order. Read `Observable triggers` and
   `Exemptions and boundaries` first; close the card if no Observable trigger
   holds or an exemption or boundary applies. Otherwise apply `Required action`
   and `Verification` (and resolve any listed `Tensions`). Cards do not cover
   every principle.
6. **Resolve conflicts.** When two rules pull in opposite directions,
   partition them by surface, object, or sequence. If no partition works,
   record a contextual judgment; do not average the rules. When two rules
   watch the same failure at different stages, apply both.
7. **Cite.** Cite a rule only when it was kept under Step 3 and changed,
   blocked, exempted, or escalated a decision in this turn. Re-read
   the local row in this turn before citing it; never cite from memory, from an
   earlier turn after compaction, or from this file. Do not cite unfired rules
   or card slugs alone; citation count is not review quality. Beside each
   `[FAM-NN]`, give the bold rule name, the `Source` cell verbatim (saying
   "practice label" for `bootstrap`, `agent-operations`, or
   `video-pipeline-practice`, adding "hypothesis; primary passage unverified"
   when the row carries that marker, and never adding a chapter or book the
   cell does not carry), a short verbatim quote from the `Trigger` cell, and
   the concrete file/line where it shows. Keep each citation under 60 words.
   Read the release version from `meta/release-manifest.json` and name
   `Canon <release>` once per report. When a route was scanned and nothing
   fired, write one line:
   `Canon <release>: route <route>, families <list>, 0 fired`.
8. **Stop** when every applicable `B` and `S` rule is satisfied, exempted with
   evidence, or explicitly escalated. Do not expand scope or force unrequested
   changes.

Original sources are the last resort. [SOURCES.md](SOURCES.md) identifies each
work and what it feeds; it does not replace the work. Obtain originals through
ordinary legal channels.

## Read and cite a row

Every rule is one Markdown table row:

```text
| RES-02 | Connect/read/pool-checkout/HTTP client with no timeout | Timeout on every blocking call … | What bounds this wait? | B·w | Release It!, ch. 5 |
```

The columns are ID, Trigger, Rule, Answers, Tier·phase, and Source. Cite
`[RES-02]`, and deep-link the row as `lexicons/engineering.md#res-02` when the
reader needs its full text. The Answers cell is the cheapest useful review
prompt. The source slug resolves in [SOURCES.md](SOURCES.md). On a card, rule
IDs and evidence slugs are links to lexicon anchors and `SOURCES.md` rows.
Cite that RES-02 row as
`Timeout on every blocking call ([RES-02], *Release It!*, ch. 5)`.
Its Source cell prints `Release It!, ch. 5`. The
[SOURCES.md](SOURCES.md#src-release-it) key resolves to the full
bibliographic entry.

Run these commands from the canon root (`<canon-path>`) to filter
`meta/trigger-index.jsonl` by route key (routing-table label with spaces
replaced by underscores), then pull only fired rows across lexicons (note the
inline `<a name="...">` anchor immediately after each rule ID):

```sh
python3 -I -c 'import json,sys; rows=[r for r in map(json.loads, open("meta/trigger-index.jsonl", encoding="utf-8")) if sys.argv[1] in r["routes"]]; assert rows, f"unknown route: {sys.argv[1]}"; [print(r["id"], r["tier"]+"·"+r["phase"], r["lexicon"], ",".join(r["cards"]) or "-", ",".join(map(str, r["principles"])) or "-", r["trigger"], sep=" | ") for r in rows]' database_schema_or_migration
grep -hE '^\| (RES-02|WEB-08)<' lexicons/*.md
```

When Python is unavailable, filter the index with raw JSON `grep` (about 19 to
134 KB by route):
`grep '"database_schema_or_migration"' meta/trigger-index.jsonl || echo "unknown route" >&2`.
On tags before `v0.28.0` (which have no trigger index), scan Trigger cells with
`awk -F'|' '/^\| (MODEL|DATA|STOR)-/ {print $2 "|" $3}' lexicons/engineering.md`.

## Lexicons

<!-- BEGIN GENERATED LEXICONS -->

| Lexicon | Rule families |
|---|---|
| [`lexicons/accessibility.md`](lexicons/accessibility.md) | [A11Y](lexicons/accessibility.md#fam-a11y) |
| [`lexicons/business-marketing.md`](lexicons/business-marketing.md) | [STRAT](lexicons/business-marketing.md#fam-strat) · [PROD](lexicons/business-marketing.md#fam-prod) · [AIPX](lexicons/business-marketing.md#fam-aipx) · [GTM](lexicons/business-marketing.md#fam-gtm) · [NEG](lexicons/business-marketing.md#fam-neg) · [BOOT](lexicons/business-marketing.md#fam-boot) · [CLM](lexicons/business-marketing.md#fam-clm) |
| [`lexicons/depiction.md`](lexicons/depiction.md) | [ATTRIB](lexicons/depiction.md#fam-attrib) · [BOUND](lexicons/depiction.md#fam-bound) |
| [`lexicons/design-aesthetics.md`](lexicons/design-aesthetics.md) | [IDNT](lexicons/design-aesthetics.md#fam-idnt) · [TYPE](lexicons/design-aesthetics.md#fam-type) · [COL](lexicons/design-aesthetics.md#fam-col) · [LAY](lexicons/design-aesthetics.md#fam-lay) · [BRND](lexicons/design-aesthetics.md#fam-brnd) |
| [`lexicons/engineering.md`](lexicons/engineering.md) | [AGT](lexicons/engineering.md#fam-agt) · [RES](lexicons/engineering.md#fam-res) · [CON](lexicons/engineering.md#fam-con) · [DATA](lexicons/engineering.md#fam-data) · [MODEL](lexicons/engineering.md#fam-model) · [STOR](lexicons/engineering.md#fam-stor) · [FLOW](lexicons/engineering.md#fam-flow) · [PERF](lexicons/engineering.md#fam-perf) · [REF](lexicons/engineering.md#fam-ref) · [TEST](lexicons/engineering.md#fam-test) · [DBG](lexicons/engineering.md#fam-dbg) · [DIAG](lexicons/engineering.md#fam-diag) · [OBS](lexicons/engineering.md#fam-obs) · [API](lexicons/engineering.md#fam-api) · [DOM](lexicons/engineering.md#fam-dom) · [ARCH](lexicons/engineering.md#fam-arch) · [ALG](lexicons/engineering.md#fam-alg) · [NAME](lexicons/engineering.md#fam-name) · [UI](lexicons/engineering.md#fam-ui) · [RLSE](lexicons/engineering.md#fam-rlse) |
| [`lexicons/epistemics.md`](lexicons/epistemics.md) | [FORE](lexicons/epistemics.md#fam-fore) · [NDM](lexicons/epistemics.md#fam-ndm) · [BIAS](lexicons/epistemics.md#fam-bias) · [RSCH](lexicons/epistemics.md#fam-rsch) · [MEAS](lexicons/epistemics.md#fam-meas) · [EXP](lexicons/epistemics.md#fam-exp) |
| [`lexicons/graph-theory.md`](lexicons/graph-theory.md) | [GRPH](lexicons/graph-theory.md#fam-grph) |
| [`lexicons/interaction-ux.md`](lexicons/interaction-ux.md) | [PERC](lexicons/interaction-ux.md#fam-perc) · [COG](lexicons/interaction-ux.md#fam-cog) · [NAV](lexicons/interaction-ux.md#fam-nav) · [INT](lexicons/interaction-ux.md#fam-int) · [FORM](lexicons/interaction-ux.md#fam-form) · [HAI](lexicons/interaction-ux.md#fam-hai) · [VIZ](lexicons/interaction-ux.md#fam-viz) · [UXR](lexicons/interaction-ux.md#fam-uxr) |
| [`lexicons/ml-systems.md`](lexicons/ml-systems.md) | [MLDATA](lexicons/ml-systems.md#fam-mldata) · [EMB](lexicons/ml-systems.md#fam-emb) · [IDX](lexicons/ml-systems.md#fam-idx) · [EVAL](lexicons/ml-systems.md#fam-eval) · [AUDIT](lexicons/ml-systems.md#fam-audit) · [CAL](lexicons/ml-systems.md#fam-cal) · [DRIFT](lexicons/ml-systems.md#fam-drift) · [SERVE](lexicons/ml-systems.md#fam-serve) · [FAIR](lexicons/ml-systems.md#fam-fair) · [PROV](lexicons/ml-systems.md#fam-prov) · [HITL](lexicons/ml-systems.md#fam-hitl) · [TRACK](lexicons/ml-systems.md#fam-track) · [VSEG](lexicons/ml-systems.md#fam-vseg) · [COST](lexicons/ml-systems.md#fam-cost) · [FM](lexicons/ml-systems.md#fam-fm) · [RAG](lexicons/ml-systems.md#fam-rag) |
| [`lexicons/planning.md`](lexicons/planning.md) | [OPS](lexicons/planning.md#fam-ops) · [TEAM](lexicons/planning.md#fam-team) |
| [`lexicons/security.md`](lexicons/security.md) | [SEC](lexicons/security.md#fam-sec) · [WEB](lexicons/security.md#fam-web) · [PHP](lexicons/security.md#fam-php) · [WP](lexicons/security.md#fam-wp) · [PG](lexicons/security.md#fam-pg) · [SECD](lexicons/security.md#fam-secd) |
| [`lexicons/writing.md`](lexicons/writing.md) | [WRIT](lexicons/writing.md#fam-writ) |

<!-- END GENERATED LEXICONS -->

## Phase codes

Each lexicon has its own phase letters. This table maps them to four shared
buckets: plan, write, review, and ship. Use the bucket unless you mean one
lexicon's code.

<!-- BEGIN GENERATED PHASES -->

| Lexicon | Codes (label → bucket) |
|---|---|
| accessibility | p plan→plan · w write→write · r review→review · g gtm→ship |
| business-marketing | s strategy→plan · p product→plan · g gtm→ship · o ops→ship |
| depiction | d draft→write · e edit→review · v verify→review |
| design-aesthetics | i identity→plan · b brand→plan · t type→write · c colour→write · l layout→write · im image→write |
| engineering | p plan→plan · w write→write · r review→review |
| planning | p plan→plan · w write→write · r review→review · o ops→ship · s strategy→plan |
| graph-theory | p plan→plan · w write→write · r review→review |
| interaction-ux | p plan→plan · w write→write · r review→review |
| ml-systems | p plan→plan · w write→write · r review→review |
| security | p plan→plan · w write→write · r review→review |
| writing | d draft→write · e edit→review · v verify→review |
| epistemics | p plan→plan · e estimate→write · r review→review |

<!-- END GENERATED PHASES -->

## Routing by artifact

<!-- BEGIN GENERATED ROUTES -->

| Changed artifact | Consult families |
|---|---|
| database schema or migration | [MODEL](lexicons/engineering.md#fam-model) · [DATA](lexicons/engineering.md#fam-data) · [STOR](lexicons/engineering.md#fam-stor) · [PG](lexicons/security.md#fam-pg) |
| index or query change | [STOR](lexicons/engineering.md#fam-stor) · [DATA](lexicons/engineering.md#fam-data) · [PERF](lexicons/engineering.md#fam-perf) |
| batch or stream worker | [FLOW](lexicons/engineering.md#fam-flow) · [RES](lexicons/engineering.md#fam-res) · [OBS](lexicons/engineering.md#fam-obs) · [COST](lexicons/ml-systems.md#fam-cost) |
| architecture proposal or adr | [ARCH](lexicons/engineering.md#fam-arch) · [DOM](lexicons/engineering.md#fam-dom) · [TEAM](lexicons/planning.md#fam-team) · [PERF](lexicons/engineering.md#fam-perf) · [FORE](lexicons/epistemics.md#fam-fore) · [NDM](lexicons/epistemics.md#fam-ndm) · [BIAS](lexicons/epistemics.md#fam-bias) |
| codeowners or service catalog or org change | [TEAM](lexicons/planning.md#fam-team) · [ARCH](lexicons/engineering.md#fam-arch) · [DOM](lexicons/engineering.md#fam-dom) |
| concurrency or async code | [CON](lexicons/engineering.md#fam-con) · [DATA](lexicons/engineering.md#fam-data) · [RES](lexicons/engineering.md#fam-res) |
| security sensitive change | [SEC](lexicons/security.md#fam-sec) · [WEB](lexicons/security.md#fam-web) · [SECD](lexicons/security.md#fam-secd) · [PG](lexicons/security.md#fam-pg) |
| ui or frontend change | [PERC](lexicons/interaction-ux.md#fam-perc) · [COG](lexicons/interaction-ux.md#fam-cog) · [NAV](lexicons/interaction-ux.md#fam-nav) · [INT](lexicons/interaction-ux.md#fam-int) · [FORM](lexicons/interaction-ux.md#fam-form) · [VIZ](lexicons/interaction-ux.md#fam-viz) · [A11Y](lexicons/accessibility.md#fam-a11y) · [UI](lexicons/engineering.md#fam-ui) · [TYPE](lexicons/design-aesthetics.md#fam-type) · [LAY](lexicons/design-aesthetics.md#fam-lay) · [COL](lexicons/design-aesthetics.md#fam-col) |
| embedding or face recognition change | [EMB](lexicons/ml-systems.md#fam-emb) · [CAL](lexicons/ml-systems.md#fam-cal) · [FAIR](lexicons/ml-systems.md#fam-fair) · [PROV](lexicons/ml-systems.md#fam-prov) · [TRACK](lexicons/ml-systems.md#fam-track) · [GRPH](lexicons/graph-theory.md#fam-grph) · [COST](lexicons/ml-systems.md#fam-cost) · [SEC](lexicons/security.md#fam-sec) · [IDX](lexicons/ml-systems.md#fam-idx) |
| video timeline segmentation change | [VSEG](lexicons/ml-systems.md#fam-vseg) · [TRACK](lexicons/ml-systems.md#fam-track) · [EVAL](lexicons/ml-systems.md#fam-eval) · [COST](lexicons/ml-systems.md#fam-cost) · [PERF](lexicons/engineering.md#fam-perf) |
| model weights or training change | [MLDATA](lexicons/ml-systems.md#fam-mldata) · [EVAL](lexicons/ml-systems.md#fam-eval) · [CAL](lexicons/ml-systems.md#fam-cal) · [FAIR](lexicons/ml-systems.md#fam-fair) · [PROV](lexicons/ml-systems.md#fam-prov) · [SERVE](lexicons/ml-systems.md#fam-serve) · [DRIFT](lexicons/ml-systems.md#fam-drift) · [SEC](lexicons/security.md#fam-sec) |
| prompt or generation contract change | [FM](lexicons/ml-systems.md#fam-fm) · [EVAL](lexicons/ml-systems.md#fam-eval) · [PROV](lexicons/ml-systems.md#fam-prov) · [SEC](lexicons/security.md#fam-sec) |
| rag corpus or index change | [RAG](lexicons/ml-systems.md#fam-rag) · [EMB](lexicons/ml-systems.md#fam-emb) · [DRIFT](lexicons/ml-systems.md#fam-drift) · [PROV](lexicons/ml-systems.md#fam-prov) · [SEC](lexicons/security.md#fam-sec) · [COST](lexicons/ml-systems.md#fam-cost) · [OBS](lexicons/engineering.md#fam-obs) · [IDX](lexicons/ml-systems.md#fam-idx) · [GRPH](lexicons/graph-theory.md#fam-grph) |
| rag retrieval or reranking change | [RAG](lexicons/ml-systems.md#fam-rag) · [EVAL](lexicons/ml-systems.md#fam-eval) · [EMB](lexicons/ml-systems.md#fam-emb) · [COST](lexicons/ml-systems.md#fam-cost) · [OBS](lexicons/engineering.md#fam-obs) · [IDX](lexicons/ml-systems.md#fam-idx) · [GRPH](lexicons/graph-theory.md#fam-grph) |
| agent loop change | [FM](lexicons/ml-systems.md#fam-fm) · [RES](lexicons/engineering.md#fam-res) · [COST](lexicons/ml-systems.md#fam-cost) · [OBS](lexicons/engineering.md#fam-obs) · [PROV](lexicons/ml-systems.md#fam-prov) · [SEC](lexicons/security.md#fam-sec) · [GRPH](lexicons/graph-theory.md#fam-grph) |
| agent tool side effect change | [FM](lexicons/ml-systems.md#fam-fm) · [SEC](lexicons/security.md#fam-sec) · [DATA](lexicons/engineering.md#fam-data) · [API](lexicons/engineering.md#fam-api) · [SERVE](lexicons/ml-systems.md#fam-serve) · [HAI](lexicons/interaction-ux.md#fam-hai) · [PROV](lexicons/ml-systems.md#fam-prov) |
| ai review or curation ui | [HAI](lexicons/interaction-ux.md#fam-hai) · [HITL](lexicons/ml-systems.md#fam-hitl) · [CAL](lexicons/ml-systems.md#fam-cal) · [PROV](lexicons/ml-systems.md#fam-prov) · [VIZ](lexicons/interaction-ux.md#fam-viz) · [PERC](lexicons/interaction-ux.md#fam-perc) · [A11Y](lexicons/accessibility.md#fam-a11y) |
| agent session or skill change | [AGT](lexicons/engineering.md#fam-agt) · [FM](lexicons/ml-systems.md#fam-fm) · [PROV](lexicons/ml-systems.md#fam-prov) · [SEC](lexicons/security.md#fam-sec) |
| failing test or incident investigation | [DBG](lexicons/engineering.md#fam-dbg) · [DIAG](lexicons/engineering.md#fam-diag) · [OBS](lexicons/engineering.md#fam-obs) · [TEST](lexicons/engineering.md#fam-test) · [RES](lexicons/engineering.md#fam-res) · [NDM](lexicons/epistemics.md#fam-ndm) · [BIAS](lexicons/epistemics.md#fam-bias) |
| release or deploy change | [RLSE](lexicons/engineering.md#fam-rlse) · [OPS](lexicons/planning.md#fam-ops) · [OBS](lexicons/engineering.md#fam-obs) · [TEST](lexicons/engineering.md#fam-test) · [NDM](lexicons/epistemics.md#fam-ndm) · [BIAS](lexicons/epistemics.md#fam-bias) |
| public naming or api surface | [NAME](lexicons/engineering.md#fam-name) · [API](lexicons/engineering.md#fam-api) · [DOM](lexicons/engineering.md#fam-dom) · [BRND](lexicons/design-aesthetics.md#fam-brnd) |
| algorithm or data structure choice | [ALG](lexicons/engineering.md#fam-alg) · [PERF](lexicons/engineering.md#fam-perf) · [GRPH](lexicons/graph-theory.md#fam-grph) · [DATA](lexicons/engineering.md#fam-data) |
| prose or documentation change | [WRIT](lexicons/writing.md#fam-writ) · [CLM](lexicons/business-marketing.md#fam-clm) |
| image description or alt text change | [ATTRIB](lexicons/depiction.md#fam-attrib) · [BOUND](lexicons/depiction.md#fam-bound) · [A11Y](lexicons/accessibility.md#fam-a11y) · [WRIT](lexicons/writing.md#fam-writ) · [CLM](lexicons/business-marketing.md#fam-clm) · [PROV](lexicons/ml-systems.md#fam-prov) |
| archival description or catalogue change | [ATTRIB](lexicons/depiction.md#fam-attrib) · [WRIT](lexicons/writing.md#fam-writ) · [CLM](lexicons/business-marketing.md#fam-clm) · [PROV](lexicons/ml-systems.md#fam-prov) · [FM](lexicons/ml-systems.md#fam-fm) |
| strategy or product bet | [STRAT](lexicons/business-marketing.md#fam-strat) · [PROD](lexicons/business-marketing.md#fam-prod) · [AIPX](lexicons/business-marketing.md#fam-aipx) · [BOOT](lexicons/business-marketing.md#fam-boot) · [NEG](lexicons/business-marketing.md#fam-neg) · [FORE](lexicons/epistemics.md#fam-fore) · [NDM](lexicons/epistemics.md#fam-ndm) · [BIAS](lexicons/epistemics.md#fam-bias) · [RSCH](lexicons/epistemics.md#fam-rsch) · [HAI](lexicons/interaction-ux.md#fam-hai) |
| task decomposition or wave plan | PLAN · EST · [GRPH](lexicons/graph-theory.md#fam-grph) · [TEAM](lexicons/planning.md#fam-team) · [OPS](lexicons/planning.md#fam-ops) · [PERF](lexicons/engineering.md#fam-perf) · [FORE](lexicons/epistemics.md#fam-fore) |
| estimate or forecast in a plan | PLAN · EST · [FORE](lexicons/epistemics.md#fam-fore) · [STRAT](lexicons/business-marketing.md#fam-strat) · [EVAL](lexicons/ml-systems.md#fam-eval) · [CAL](lexicons/ml-systems.md#fam-cal) · [NDM](lexicons/epistemics.md#fam-ndm) · [BIAS](lexicons/epistemics.md#fam-bias) · [MEAS](lexicons/epistemics.md#fam-meas) |
| choosing a problem or research direction | [RSCH](lexicons/epistemics.md#fam-rsch) · [STRAT](lexicons/business-marketing.md#fam-strat) · [FORE](lexicons/epistemics.md#fam-fore) · [NDM](lexicons/epistemics.md#fam-ndm) · [BIAS](lexicons/epistemics.md#fam-bias) |
| data analysis or experiment | [EXP](lexicons/epistemics.md#fam-exp) · [MEAS](lexicons/epistemics.md#fam-meas) · [EVAL](lexicons/ml-systems.md#fam-eval) · [FORE](lexicons/epistemics.md#fam-fore) · [BIAS](lexicons/epistemics.md#fam-bias) · [MLDATA](lexicons/ml-systems.md#fam-mldata) · [AUDIT](lexicons/ml-systems.md#fam-audit) |
| corpus audit or population rate claim | [AUDIT](lexicons/ml-systems.md#fam-audit) · [EVAL](lexicons/ml-systems.md#fam-eval) · [CAL](lexicons/ml-systems.md#fam-cal) · [MLDATA](lexicons/ml-systems.md#fam-mldata) · [FAIR](lexicons/ml-systems.md#fam-fair) · [MEAS](lexicons/epistemics.md#fam-meas) |
| pricing positioning or launch | [GTM](lexicons/business-marketing.md#fam-gtm) · [CLM](lexicons/business-marketing.md#fam-clm) · [PROD](lexicons/business-marketing.md#fam-prod) · [BRND](lexicons/design-aesthetics.md#fam-brnd) |
| brand or visual identity change | [IDNT](lexicons/design-aesthetics.md#fam-idnt) · [BRND](lexicons/design-aesthetics.md#fam-brnd) · [TYPE](lexicons/design-aesthetics.md#fam-type) · [COL](lexicons/design-aesthetics.md#fam-col) · [LAY](lexicons/design-aesthetics.md#fam-lay) |
| php or wordpress change | [PHP](lexicons/security.md#fam-php) · [WP](lexicons/security.md#fam-wp) · [SEC](lexicons/security.md#fam-sec) · [WEB](lexicons/security.md#fam-web) |
| usability evaluation or metric | [UXR](lexicons/interaction-ux.md#fam-uxr) · [HAI](lexicons/interaction-ux.md#fam-hai) · [VIZ](lexicons/interaction-ux.md#fam-viz) · [PERC](lexicons/interaction-ux.md#fam-perc) |
| generated rule index or registry change | [REF](lexicons/engineering.md#fam-ref) · [DATA](lexicons/engineering.md#fam-data) · [STOR](lexicons/engineering.md#fam-stor) · [PROV](lexicons/ml-systems.md#fam-prov) · [FM](lexicons/ml-systems.md#fam-fm) · [PERF](lexicons/engineering.md#fam-perf) · [TEST](lexicons/engineering.md#fam-test) |
| canon rule or card change | [WRIT](lexicons/writing.md#fam-writ) · [CLM](lexicons/business-marketing.md#fam-clm) · [PROV](lexicons/ml-systems.md#fam-prov) · [ATTRIB](lexicons/depiction.md#fam-attrib) · [DOM](lexicons/engineering.md#fam-dom) · [API](lexicons/engineering.md#fam-api) · [FM](lexicons/ml-systems.md#fam-fm) |

<!-- END GENERATED ROUTES -->

## Pin and verify

Install or update only; skip this section during routine reviews.

For a local copy, download the tag archive (about 842 KB) and unpack it once
into the visible folder `heuristics-canon-<tag>` in the directory that holds
your project. Keep it beside the project, never inside the project tree or in
a hidden directory such as `~/.cache`. Read rows from those files with `grep`
or a file reader. Do not use a web page summary for row text:

```sh
tag=v0.29.0
dir="../heuristics-canon-$tag"
mkdir -p "$dir"
curl -L "https://github.com/darce/heuristics-canon/archive/refs/tags/$tag.tar.gz" |
  tar -xz --strip-components=1 -C "$dir"
grep '^| RES-' "$dir/lexicons/engineering.md"
```

Resolve `$dir` once with `cd "$dir" && pwd` and give the printed full path to
the agent; `../` points elsewhere from another working copy. If you cannot
write beside the project, give the user these commands, ask for the folder's
path, and use it; never use an inside-project or hidden folder.
If neither you nor the user can save the folder (for example, a web chat with no
file access), read the files as in [Read without a local copy](#read-without-a-local-copy).

To make a fresh Git copy instead of using the archive above, clone the release
tag:

```sh
git clone --branch "$tag" --depth 1 https://github.com/darce/heuristics-canon "$dir"
```

To verify a Git copy that is already a clone, fetch and check out the release
tag:

```sh
git fetch --tags
git checkout "$tag"
shasum -a 256 lexicons/*.md
find reasoning -type f 2>/dev/null | sort | xargs shasum -a 256
```

Run the check below from the root of the local tree. First change to the
copy's folder with `cd "$dir"`, for an archive or a clone. Read the manifest's
`schema` field to identify its format.
Published tags use `heuristics-canon/release@1`, `@2`, `@4`, or `@5`; no tag
uses `@3`. From `heuristics-canon/release@4`, the manifest maps each withdrawn
rule ID to its successor. Schema `@5` carries `withdrawn_cards` (withdrawn
cards and their successors) and adds `card_ids` (each reasoning card's stable
ID, status, and slug). Every schema lists the full rule-ID set and per-file
digests for lexicons. Schema `@1` (v0.1.0 to v0.13.0) lists nothing else, so
its manifest cannot verify docs or reasoning cards. From schema `@2` (v0.14.0
on), the manifest also lists per-file digests for docs and reasoning cards and
a `sources` map; that map has three files in v0.14.0 and is empty in later
tags.

```sh
python3 - <<'PY'
import hashlib
import json
from pathlib import Path

manifest = json.loads(Path("meta/release-manifest.json").read_text())
missing_sections = []
issues = []
checked = 0
for section in ("lexicons", "docs", "reasoning", "sources"):
    if section not in manifest:
        missing_sections.append(section)
        continue
    for path, entry in manifest[section].items():
        checked += 1
        try:
            actual = hashlib.sha256(Path(path).read_bytes()).hexdigest()
        except OSError:
            issues.append(("MISSING", path))
            continue
        if actual != entry["sha256"]:
            issues.append(("MISMATCH", path))

if missing_sections:
    print(f"not in this manifest: {', '.join(missing_sections)}")
for kind, path in issues[:20]:
    print(f"{kind} {path}")
if len(issues) > 20:
    print(f"... and {len(issues) - 20} more")
if checked == 0:
    print("no digests listed")
    raise SystemExit(1)
if issues:
    raise SystemExit(1)
print(f"all {checked} listed digests match")
PY
```

This verifies that the copy contains every file listed in the manifest and
that those files match its digests. A manifest covers only the maps it
carries, which is why the check names the maps it did not find; an `@1`
manifest does not cover docs or reasoning cards. It does not prove who
published the release.

## Read without a local copy

Use this secondary method only if neither you nor the user can save the folder
or provide a saved-copy path. Use the local copy whenever it exists.
Use only raw files at one pinned tag: `https://raw.githubusercontent.com/darce/heuristics-canon/<tag>/<path>`.
Use that tag for every file. Use the user's tag or the latest release; say
which. Never use `main`, a rendered github.com page, a search snippet, or a web
summary for row text.

Follow [Apply the canon](#apply-the-canon); fetch each file only when selected
by the prior step: `AGENTS.md` (routing table, lexicon list, phase codes) ->
route-named lexicon files (routed family sections only) -> `PRINCIPLES.md`
entries for kept rules -> `reasoning/` cards only when two or more kept rules
share a card (if you cannot check shared cards without filtering the index,
skip cards) -> `SOURCES.md` rows for cited sources.

Fetch one family section from its `## N. FAM: Name` heading through the line
before the next `## ` heading, with table headers. Each rule is one line starting
`| FAM-NN`; keep each retained row whole and byte for byte: never split, trim,
merge, reorder, or paraphrase it. If too large for context, keep its heading,
table headers, and only whole rows whose triggers fire. Never load a whole large
lexicon (about 25 KB to 340 KB) or load `meta/trigger-index.jsonl` (~851 KB)
whole into context.

Label each chunk with release, file, and anchor. Before use, check that it
starts at the heading, each kept row has six cells and ends with `|`, and the
last row is complete. A summary, prose without table lines, or truncated row
is not row text. Fetch a smaller part if possible; otherwise ask the user to
paste the section from its raw URL or attach it. Never fill gaps from memory;
report unreadable rows. Drop sections whose triggers did not fire before
fetching the next file. Refetch chunks that left context before citing them.

Digests need full-file bytes. With a code tool, compute each fetched file's
SHA-256 and compare it with `meta/release-manifest.json` at the same tag.
Without one, report that rows were read from raw files at `<tag>` and digests
were not verified.

```text
https://raw.githubusercontent.com/darce/heuristics-canon/<tag>/AGENTS.md
https://raw.githubusercontent.com/darce/heuristics-canon/<tag>/lexicons/engineering.md

canon <tag> lexicons/engineering.md#fam-res
## 2. RES: Resilience & Failure Modes<a name="fam-res"></a>
| ID | Trigger | Rule | Answers | T·P | Src |
| --- | --- | --- | --- | --- | --- |
| RES-NN | ... | ... | ... | ... | ... |
```
