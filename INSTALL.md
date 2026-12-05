# Install the Heuristics Canon

## Pin and verify

Use these steps to install or update the canon. Replace `<tag>` with the
release tag you chose, including the leading `v`. Find the default tag in
[AGENTS.md](AGENTS.md#pin-and-verify).

From your project root, download the tag archive and unpack it
once into a visible `heuristics-canon-<tag>` folder beside your project. The
`grep` command reads rows directly from the unpacked files.

```sh
tag='<tag>'
dir="../heuristics-canon-$tag"
mkdir -p "$dir"
curl -L "https://github.com/darce/heuristics-canon/archive/refs/tags/$tag.tar.gz" |
  tar -xz --strip-components=1 -C "$dir"
grep '^| RES-' "$dir/lexicons/engineering.md"
```

Resolve `$dir` once with `cd "$dir" && pwd` and give the printed full path to
the agent. Relative paths such as `../` depend on the working copy. If you
cannot write beside the project, give the user these commands and ask for
the full path to a visible folder they create outside the project tree.
If neither you nor the user can save a local copy, see
[Read without a local copy](#read-without-a-local-copy).

For a fresh Git copy, set `tag` and `dir` as shown above and clone the tag.

```sh
git clone --branch "$tag" --depth 1 https://github.com/darce/heuristics-canon "$dir"
```

For an existing Git clone, fetch and check out the release tag before
checking its digests.

```sh
git fetch --tags
git checkout "$tag"
shasum -a 256 lexicons/*.md
find reasoning -type f 2>/dev/null | sort | xargs shasum -a 256
```

Change to the installed folder with `cd "$dir"` and run the manifest check
from there. The manifest's `schema` field identifies its format.

Published tags use `heuristics-canon/release@1`, `@2`, `@4`, or `@5`. Schema
numbering skips `@3`. From `heuristics-canon/release@4`, the manifest maps
each withdrawn rule ID to its successor. Schema `@5` carries
`withdrawn_cards` (withdrawn cards and their successors) and adds `card_ids`
(each reasoning card's stable ID, status, and slug). Every schema lists the
full rule-ID set and per-file digests for lexicons. Schema `@1` (v0.1.0 to
v0.13.0) covers lexicon files only. From schema `@2` (v0.14.0 on), the manifest
also lists per-file digests for docs and reasoning cards and a `sources` map.
That map has three files in v0.14.0 and is empty in later tags. The `docs` map
includes checksums for `INSTALL.md`, `CLAUDE.md`, each route shard,
`meta/routes.json`, and `meta/principles.json` in releases that publish them.
The same check covers all listed paths.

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

The script checks that each file listed in the manifest exists and matches
its digest. It names any maps the manifest omits. Publisher identity
requires separate evidence.

After verifying the digests, return to the project root. Make the tag folder
read-only and point the shared symlink at it for day-to-day work across projects:

```sh
chmod -R a-w "$dir"
ln -sfn "heuristics-canon-$tag" "../heuristics-canon-current"
```

Pass the full path to `heuristics-canon-current` to agents. Verify each new
tag before flipping the symlink, and keep previous `heuristics-canon-<old-tag>`
folders intact for rollback. Agents must read and cite the concrete `version`
in `meta/release-manifest.json`, never `"current"`. For CI, evaluations, and
locked audits, pass the explicit `heuristics-canon-<tag>` folder so updates
cannot shift results mid-run. Updating the symlink is an explicit operator
step; agents must never auto-fetch or auto-upgrade during a routine review.
On Windows without symlink permissions, use a directory junction or the
explicit `heuristics-canon-<tag>` folder.

## Read without a local copy

Use the local copy whenever it exists. If neither you nor the user can
provide one, fetch raw files at one pinned tag using
`https://raw.githubusercontent.com/darce/heuristics-canon/<tag>/<path>`.
Use the user's tag or the latest release. Use that tag for every file and
state which tag you used. Read row text only from those raw files.

Follow [Apply the canon](AGENTS.md#apply-the-canon), fetching each file only
as the previous step calls for it.

1. Read the routing table in `AGENTS.md` or the route index in
   `meta/routes.json`. Since v0.31.0, route labels and index keys are already
   snake_case. On older tags, replace spaces in the selected route label with
   underscores to get its key.
2. Open the raw file `meta/routes/<route>.jsonl` at your pinned tag. The 37
   data-only shards range from about 20 to 145 KB. The
   [Python filter](#filter-a-route-shard) prints about 7 to 60 KB of key fields. In web chat, read the
   shard directly. Scan its triggers, check `source_state`, and fetch full rows
   only for candidates that fire. On older tags with only
   `meta/trigger-index.jsonl`, filter it by route. If the tag predates the
   trigger index, scan Trigger cells in the routed families.
3. Use `meta/principles.json` (~4 KB) for sibling rule IDs when the protocol
   calls for them; fetch `PRINCIPLES.md` only for deeper explanation or on
   older tags without the index.
4. Fetch a `reasoning/` card when the trigger data shows that at least two
   kept rules share it and the protocol calls for cards.
5. Fetch `SOURCES.md` rows for cited sources.

Use the full row to corroborate the shard's `source_state` (`published`,
`practice_label`, `discovery_only`, or `hypothesis_unverified`) before citing
the source.
Each rule is one line starting `| FAM-NN`. When a tool fetches family
sections, keep just the family heading (`## N. FAM: Name`), table headers,
and whole rows whose triggers fire, unchanged and in order.

Label each chunk with release, file, and anchor. Before use, check that it
starts at the heading, each kept row has six cells and ends with `|`, and the
last row is complete. If a fetch returns a summary, prose without table
lines, or a truncated row, fetch a smaller part if possible. If that fails,
ask the user to paste the section from its raw URL or attach it. Report
unreadable rows and use only complete rows from the source files. Discard
sections with no fired triggers before fetching the next file. Refetch chunks
that left context before citing them.

Digests need full-file bytes. With a code tool, compute each fetched file's
SHA-256 and compare it with `meta/release-manifest.json` at the same tag.
Without one, report that rows were read from raw files at `<tag>` and digests
were not verified.

```text
https://raw.githubusercontent.com/darce/heuristics-canon/<tag>/AGENTS.md
https://raw.githubusercontent.com/darce/heuristics-canon/<tag>/meta/routes/database_schema_or_migration.jsonl
https://raw.githubusercontent.com/darce/heuristics-canon/<tag>/lexicons/engineering.md

canon <tag> lexicons/engineering.md#fam-res
## 2. RES: Resilience & Failure Modes<a name="fam-res"></a>
| ID | Trigger | Rule | Answers | T·P | Src |
| --- | --- | --- | --- | --- | --- |
| RES-NN | ... | ... | ... | ... | ... |
```

## Filter a route shard

Open the route shard directly when you have no Python tool. From the canon
root (`<canon-path>`), the Python filter prints key fields for one route and
exits with an error on an unknown route, missing file, or malformed JSON.
For example, filter the database schema route and read any rows that fire.

```sh
python3 -I - database_schema_or_migration <<'PY'
import json
import re
import sys
from pathlib import Path

route = sys.argv[1]
if not re.fullmatch(r"[a-z0-9_]+", route):
    raise SystemExit(f"invalid route key: {route}")
shards = Path("meta/routes")
path = shards / f"{route}.jsonl" if shards.is_dir() else Path("meta/trigger-index.jsonl")
if not path.is_file():
    raise SystemExit(f"missing trigger data for route {route}: {path}")
with path.open(encoding="utf-8") as stream:
    rows = [row for row in map(json.loads, stream) if route in row["routes"]]
if not rows:
    raise SystemExit(f"unknown route: {route}")
for row in rows:
    print(row["id"], row["tier"] + "·" + row["phase"], row["lexicon"],
          ",".join(row["cards"]) or "-",
          ",".join(map(str, row["principles"])) or "-", row["trigger"],
          row.get("source_state", "-"), sep=" | ")
PY
grep -hE '^\| (MODEL-01|PG-01)<' lexicons/*.md
```

On older tags with a monolithic index and no Python tool, run
`grep '"database_schema_or_migration"' meta/trigger-index.jsonl`.
On tags before `v0.28.0`, scan Trigger cells in the routed families directly.
