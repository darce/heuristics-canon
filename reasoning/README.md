# Reasoning cards

Optional depth above a lexicon rule row. When several rules describe one causal
mechanism, a card rebuilds the *decision*: what to notice, why it fails, what
to do, and how to check.

## Audiences

| Reader | Use these sections |
|---|---|
| Human | Title, Scope, Observable triggers, Causal mechanism, Predicted failure, Worked example, Exemptions and boundaries, Non-claims |
| Agent / integrator | Required action, Tensions, Disconfirmers, Verification, Rule IDs, Principles, Evidence / source slugs |

Agents also check `Observable triggers` and `Exemptions and boundaries` first
as applicability gates before acting on `Required action`.

Schema and anti-reconstruction rules: [CONTRACT.md](CONTRACT.md). Apply cards
with the progressive-retrieval steps in [AGENTS.md](../AGENTS.md).

## Reading order

```text
rule row  ->  reasoning card  ->  original source
 (lexicon)     (this tree)         (publisher copy)
```

1. Start with the rule rows that fired after filtering `meta/trigger-index.jsonl`
   by route.
2. Open a card only when two or more kept rules list it (check the `cards`
   field in `meta/trigger-index.jsonl`), once each in ascending slug order.
   Read `Observable triggers` and `Exemptions and boundaries` first; close the
   card if no Observable trigger holds or an exemption or boundary applies.
   Otherwise apply `Required action` and `Verification`.
3. Go to the original work only when you need primary text. Obtain it through
   ordinary legal channels. [SOURCES.md](../SOURCES.md) names the works; it is
   not a substitute for them.

Cards do not replace rows and do not override row tiers or source-state labels.
Cards are selective pilots, not full coverage of every principle or force.

## Cards in this tree

| Card | Mechanism |
|---|---|
| [attribute-claims-to-their-bearer](attribute-claims-to-their-bearer.md) | Attribute non-visual claims to artefact, source, or viewer |
| [bounded-role-lets-a-small-model-be-safe](bounded-role-lets-a-small-model-be-safe.md) | Match model capacity to each stage's contract |
| [compose-at-the-boundary-before-inside-the-graph](compose-at-the-boundary-before-inside-the-graph.md) | Compose independent graphs at the session boundary first |
| [compression-is-selection-not-truncation](compression-is-selection-not-truncation.md) | Rank what survives under budget before writing the short form |
| [condition-matched-reference](condition-matched-reference.md) | Match the reference to the query's conditions |
| [constrained-domains-have-solved-it](constrained-domains-have-solved-it.md) | Prefer a constrained domain's solved vocabulary over free invention |
| [constraint-before-capacity](constraint-before-capacity.md) | Name the limiting stage before adding capacity |
| [context-obedience-is-a-separate-capability](context-obedience-is-a-separate-capability.md) | Score context use separately from bare-image caption quality |
| [contract-before-components](contract-before-components.md) | Author the gatekeeper contract before building the surface |
| [controlled-vocabulary-caps-hallucination](controlled-vocabulary-caps-hallucination.md) | Bind free attributes to a closed named vocabulary |
| [correction-at-source](correction-at-source.md) | Corrections that reach the thing that was wrong |
| [designed-unknown](designed-unknown.md) | Unknown and abstention as first-class states |
| [dual-control-two-keys](dual-control-two-keys.md) | High-impact acts need two independent keys |
| [durable-decision-memory](durable-decision-memory.md) | Decisions that outlive the person who made them |
| [evidence-before-commitment](evidence-before-commitment.md) | Inspectable evidence before durable state |
| [fail-loudly-succeed-quietly](fail-loudly-succeed-quietly.md) | Failure impossible to miss; success not noise |
| [falsification-disconfirmers](falsification-disconfirmers.md) | Name what would prove you wrong, then look for it |
| [feedback-bounded-waiting](feedback-bounded-waiting.md) | Timeouts, queues, and automation loop bounds |
| [frozen-base-additive-delta](frozen-base-additive-delta.md) | Freeze the shared trunk; train only additive residual |
| [least-privilege-blast-radius](least-privilege-blast-radius.md) | Shrink what one compromise can reach |
| [licence-provenance-is-transitive](licence-provenance-is-transitive.md) | Check transitive licence closure, not one-hop permissiveness |
| [margin-and-design-effect-before-the-run](margin-and-design-effect-before-the-run.md) | Seal margin and size n_eff before the run |
| [measurement-integrity](measurement-integrity.md) | Unshaped sampling frames and denominators |
| [perceived-enforced-boundaries](perceived-enforced-boundaries.md) | Perceived boundary equals enforced boundary |
| [proxy-outcome-integrity](proxy-outcome-integrity.md) | Proxies that must still track the real outcome |
| [quantization-delta-on-the-failure-metric](quantization-delta-on-the-failure-metric.md) | Gate precision change on the failure metric that decides adoption |
| [reversible-commitments](reversible-commitments.md) | Cheap reversible choice; underpriced irreversibility |
| [runtime-fork-is-part-of-provenance](runtime-fork-is-part-of-provenance.md) | Treat required runtime fork as production and lineage dependency |
| [second-exit-hostile-landlord](second-exit-hostile-landlord.md) | Second exit before a landlord turns |
| [signal-density-not-length](signal-density-not-length.md) | Score description density, not raw length |
| [step-size-by-feedback](step-size-by-feedback.md) | Plan and rollout step size inside the feedback loop |
| [synthetic-artifact-control-arm](synthetic-artifact-control-arm.md) | Control for compositing signature before claiming occlusion competence |

## How principles relate

[PRINCIPLES.md](../PRINCIPLES.md) groups cross-domain arrivals into four forces
(contracts, evidence, reversibility, feedback) for navigation only. Principles
stay separate; cards operationalize one multi-rule decision each. Open siblings
as independent checks, not as a citation quota. Do not treat a force as a
single mega-card.

## Rights

Card prose follows the same rights boundary as the rest of the repository; see
[NOTICE.md](../NOTICE.md).
