# Agent guide

The project that sent you here decides when to consult the canon and whether a
missing copy blocks work. Use [GATE.md](GATE.md) if it supplied no trigger list.

See the [overview](README.md), [card inventory](reasoning/README.md), and
[card format](reasoning/CONTRACT.md).

## Before you read further

Use one of two depths:

- Use Quick check for targeted changes. Match one route, read its shard,
  and open full rows only for fired triggers. Stop if nothing fires.
  Check cross-domain siblings when a tier-B trigger fires.
- Use Full protocol for design proposals, ADRs, evaluation or experiment
  plans, multi-surface changes, or explicit full reviews. Run Steps 1 to 8
  for the touched routes, including cross-domain siblings and matching cards.

## Consumer contract

- IDs are the API. A published `[FAM-NN]` never changes meaning, and it is
  removed only in a breaking release.
- Pin a release tag, not `main`. Verify digests against
  [`meta/release-manifest.json`](meta/release-manifest.json) once when
  installing or updating a local copy (and whenever integrity is in doubt), not
  by re-hashing every file on every review turn (see
  [Pin and verify](#pin-and-verify)).
- Semver treats removal of a published rule ID, lexicon, reasoning card, or
  pinned docs path (including a route shard) as major. Additions and rule
  relocations between lexicons are minor. Same-path content edits are patch.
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
(meta/routes/)    (lexicons/)   (reasoning/)        (publisher's copy)
```

1. Route. Use `meta/routes.json` (about 11 KB) or the
   [routing table](#routing-by-artifact) to match what the change touches to a
   route key. Under Quick check, if the first route does not fit, try one
   other route, then stop. Under Full protocol, scan each touched route. If no
   route matches, write `Canon <release>: no route matched` only when a check
   was requested. Write `0 fired` only after reading the Trigger cells of that
   route's families.
2. Read `meta/routes/<route>.jsonl` for the selected key, such as
   `database_schema_or_migration`. The 37 shards range from about 20 to 145 KB.
   Open the shard directly or print about 7 to 60 KB of key fields with the
   [Python filter](INSTALL.md#filter-a-route-shard). On older tags with only
   `meta/trigger-index.jsonl`, filter it by route. Keep full trigger indexes
   and lexicon files out of context.
3. Keep only rows that fire on the artifact. Keep a row when you can quote
   the line in the target artifact that satisfies its `Trigger` cell and the
   row's `Answers` question has a failing or unknown answer there; otherwise
   drop it silently and never stretch a trigger to fit compliant work. A kept
   `B` row leaves only by fix, documented exemption, or escalation. Read the
   whole row, especially exemptions and tier. Check its `Source` against
   [SOURCES.md](SOURCES.md). Report a broken anchor or unresolved source as
   a corpus defect. Use `source_state` in the shard to assess source authority.
   - `published` includes published works cited alongside a practice label.
   - `practice_label` marks unsourced practice (`bootstrap`,
     `agent-operations`, `video-pipeline-practice`). Apply the stated tier
     and cite the source as `practice label`.
   - `discovery_only` marks rows sourced only to discovery notes. Evaluate
     the observable defect on its own merits and cite `ai-writing-tropes`
     solely as discovery provenance.
   - `hypothesis_unverified` marks rows whose Rule cell flags the primary
     passage as unverified. Evaluate the proposed control in context at tier
     `J` and cite with `hypothesis; primary passage unverified`.

   For older indexes without `source_state`, read the markers in the full row.
4. Check principles (Full protocol, or Quick check on a tier-B hit). Look up
   kept rule IDs in `meta/principles.json` (about 4 KB). Retrieve siblings from
   unrelated domains and check the new material for the same mechanism. Open
   [PRINCIPLES.md](PRINCIPLES.md) for a deeper explanation or to find siblings
   on an older tag without the index.
5. Open cards (Full protocol). Open a reasoning card only when two or more
   kept rules list it (check the `cards` field in the trigger data),
   once each in ascending slug order. Read `Observable triggers` and
   `Exemptions and boundaries` first; close the card if no Observable trigger
   holds or an exemption or boundary applies. Otherwise apply `Required action`
   and `Verification` (and resolve any listed `Tensions`). Cards do not cover
   every principle.
6. Resolve conflicts. When two rules pull in opposite directions,
   partition them by surface, object, or sequence. If no partition works,
   record a contextual judgment; do not average the rules. When two rules
   watch the same failure at different stages, apply both.
7. Cite. Cite a rule only when it was kept under Step 3 and changed,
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
8. Stop when every applicable `B` and `S` rule is satisfied, exempted with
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

Use [Filter a route shard](INSTALL.md#filter-a-route-shard) to print one route's
key fields, or open the shard directly. From the canon root, pull the full
rows for fired IDs, such as `MODEL-01` and `PG-01`.

```sh
grep -hE '^\| (MODEL-01|PG-01)<' lexicons/*.md
```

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

| Route key | Families |
|---|---|
| `database_schema_or_migration` | MODEL · DATA · STOR · PG |
| `index_or_query_change` | STOR · DATA · PERF |
| `batch_or_stream_worker` | FLOW · RES · OBS · COST |
| `architecture_proposal_or_adr` | ARCH · DOM · TEAM · PERF · FORE · NDM · BIAS |
| `codeowners_or_service_catalog_or_org_change` | TEAM · ARCH · DOM |
| `concurrency_or_async_code` | CON · DATA · RES |
| `security_sensitive_change` | SEC · WEB · SECD · PG |
| `ui_or_frontend_change` | PERC · COG · NAV · INT · FORM · VIZ · A11Y · UI · TYPE · LAY · COL |
| `embedding_or_face_recognition_change` | EMB · CAL · FAIR · PROV · TRACK · GRPH · COST · SEC · IDX |
| `video_timeline_segmentation_change` | VSEG · TRACK · EVAL · COST · PERF |
| `model_weights_or_training_change` | MLDATA · EVAL · CAL · FAIR · PROV · SERVE · DRIFT · SEC |
| `prompt_or_generation_contract_change` | FM · EVAL · PROV · SEC |
| `rag_corpus_or_index_change` | RAG · EMB · DRIFT · PROV · SEC · COST · OBS · IDX · GRPH |
| `rag_retrieval_or_reranking_change` | RAG · EVAL · EMB · COST · OBS · IDX · GRPH |
| `agent_loop_change` | FM · RES · COST · OBS · PROV · SEC · GRPH |
| `agent_tool_side_effect_change` | FM · SEC · DATA · API · SERVE · HAI · PROV |
| `ai_review_or_curation_ui` | HAI · HITL · CAL · PROV · VIZ · PERC · A11Y |
| `agent_session_or_skill_change` | AGT · FM · PROV · SEC |
| `failing_test_or_incident_investigation` | DBG · DIAG · OBS · TEST · RES · NDM · BIAS |
| `release_or_deploy_change` | RLSE · OPS · OBS · TEST · NDM · BIAS |
| `public_naming_or_api_surface` | NAME · API · DOM · BRND |
| `algorithm_or_data_structure_choice` | ALG · PERF · GRPH · DATA |
| `prose_or_documentation_change` | WRIT · CLM |
| `image_description_or_alt_text_change` | ATTRIB · BOUND · A11Y · WRIT · CLM · PROV |
| `archival_description_or_catalogue_change` | ATTRIB · WRIT · CLM · PROV · FM |
| `strategy_or_product_bet` | STRAT · PROD · AIPX · BOOT · NEG · FORE · NDM · BIAS · RSCH · HAI |
| `task_decomposition_or_wave_plan` | GRPH · TEAM · OPS · PERF · FORE |
| `estimate_or_forecast_in_a_plan` | FORE · STRAT · EVAL · CAL · NDM · BIAS · MEAS |
| `choosing_a_problem_or_research_direction` | RSCH · STRAT · FORE · NDM · BIAS |
| `data_analysis_or_experiment` | EXP · MEAS · EVAL · FORE · BIAS · MLDATA · AUDIT |
| `corpus_audit_or_population_rate_claim` | AUDIT · EVAL · CAL · MLDATA · FAIR · MEAS |
| `pricing_positioning_or_launch` | GTM · CLM · PROD · BRND |
| `brand_or_visual_identity_change` | IDNT · BRND · TYPE · COL · LAY |
| `php_or_wordpress_change` | PHP · WP · SEC · WEB |
| `usability_evaluation_or_metric` | UXR · HAI · VIZ · PERC |
| `generated_rule_index_or_registry_change` | REF · DATA · STOR · PROV · FM · PERF · TEST |
| `canon_rule_or_card_change` | WRIT · CLM · PROV · ATTRIB · DOM · API · FM |

<!-- END GENERATED ROUTES -->

## Pin and verify

Use this tag with [Pin and verify][install-pin] in `INSTALL.md`.

```sh
tag=v0.31.0
```

## Read without a local copy

Follow [Read without a local copy][install-raw] in `INSTALL.md` to fetch raw
files from one pinned release tag.

[install-pin]: INSTALL.md#pin-and-verify
[install-raw]: INSTALL.md#read-without-a-local-copy
