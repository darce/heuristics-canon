## Heuristics canon

Canon root: `<canon-path>` (read-only; release version is in `meta/release-manifest.json`).

Before you decide or approve a change that touches any of these surfaces, consult `<canon-path>/AGENTS.md`: access control, secrets, or untrusted input reaching SQL, a shell, a path, a template, or a prompt; locks, shared state, retries, timeouts, or ordering; a database schema, migration, or data deletion; prompts, tool definitions, skills, or agent instructions; evaluation data, metrics, splits, or thresholds; exported names, routes, flags, or wire formats; an architecture proposal or ADR; or a claim about results, safety, security, or performance. Also consult whenever the user asks for a canon check. After routing in `<canon-path>/AGENTS.md`, filter `<canon-path>/meta/trigger-index.jsonl` by route and open full rows only for fired triggers; never load the index or a lexicon file whole.

Judge by what the change touches, never by size, file count, or what the request calls it. A one-line change to a listed surface counts. "Review" alone is not a trigger; apply this same surface test to the change under review. If unsure whether a listed surface is touched, run Quick check. Zero firing rules is a normal outcome; never stretch a trigger to fit compliant work. For anything else, skip the canon and do not mention it.

If a listed surface is touched (or a check was requested) and the root is missing or unreadable, keep working unless the user set a hard stop-gate, and write once: `Canon: not run (unavailable at <canon-path>)` or `Canon: not run (unreadable at <canon-path>)`. If manifest digest verification fails, do not cite rows and write `Canon: not run (digest mismatch at <canon-path>)`.
