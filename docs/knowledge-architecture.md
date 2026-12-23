# Knowledge Architecture (living document)

> **Status: EXPLORATORY.** A running record of how to store different kinds of
> knowledge when one person, several agents, and several AI providers all
> contribute. Entries are marked **Decided for now** (dated, with a revisit
> condition) or **Exploring**. Nothing here is implemented unless it says so.
> Unless a source is linked, the content is design reasoning, not a sourced
> claim. Settled principles live in [trust-doctrine.md](trust-doctrine.md).

## 1. Decision log

| Date | Decision | Status | Revisit when |
|---|---|---|---|
| 2026-12-23 | Choose a store by how data behaves, not by its subject (section 2) | Decided for now | A real item fits no row in the table |
| 2026-12-23 | Post-once data is read-only; other data may be mutable (section 3) | Decided for now | A data type needs a fifth change rule |
| 2026-12-23 | Every item gets a common Markdown card (section 5) | Exploring | The three-item pilot is done (section 8) |
| 2026-12-23 | Detail policy (section 4) | Exploring | The pilot is done |
| 2026-12-23 | Split authority: the vault owns documents, Jeli owns memories and evidence (section 6) | Exploring | Before vault sync is built. Conflicts with the "vault as source of truth" rule in `CLAUDE.md` |
| 2026-12-23 | Obsidian is enough today; expect to outgrow it as contributors multiply (section 6) | Decided for now | Any trigger in section 7 fires |
| 2026-12-23 | Graph, vector and binary stores may be needed (section 7) | Exploring | Per-store triggers in section 7 |
| 2026-12-23 | Jeli's scope is the user's knowledge and their agents' knowledge (section 9) | Decided for now | A kind of knowledge fits neither Jeli nor the vault |
| 2026-12-23 | Environmental, sensor and real-time activity data go in a separate data store, not Jeli (section 9) | Decided for now | The sensor pilot shows the split does not work |
| 2026-12-23 | Whether R&D needs a third kind of store (section 9). Proposal: an isolated lab, not a new store type | Exploring | An experiment cannot run on isolated copies of the existing stores |
| 2026-12-23 | OKF is an import/export format, not the native format (section 5) | Exploring | OKF reaches 1.0, or a tool in use requires it |

## 2. Pick a store by behavior

Three questions decide it:

1. **How does it change?** Edited, superseded, reissued, or only appended to.
2. **How is it queried?** Read, searched by meaning, calculated over, or sliced
   by time and place.
3. **What makes it trustworthy?** User approval, passing tests, a publisher's
   method, or sensor calibration.

| Knowledge | Original lives in | Change rule | Must carry |
|---|---|---|---|
| Articles | Vault Markdown plus a saved copy of the source | Versioned | URL, author, retrieval date, hash |
| Project decisions | Vault or repo Markdown | Superseded | Reason, alternatives, date, revisit condition |
| Code | Git | Commits | Commit, tests, license |
| Recipes | Vault Markdown, structured ingredients | Mutable | Yield, units, notes |
| Crime and voter statistics | Parquet, queried with DuckDB | Versioned | Publisher, method, definitions, geography, period |
| Financial transactions | Postgres | Post once | Exact decimal amount, currency, posting date, source document |
| Environmental readings | Postgres or Parquet, partitioned by time | Post once | Sensor ID, unit, location, calibration, quality flag |
| Robotics sensor data | Raw logs and media in a binary store; events in Postgres | Post once, with a retention limit | Clock sync, coordinate frame, device, firmware, run ID |
| Agent memories | Jeli | Superseded | Source, trust, evidence link |

An article that contains data is split into linked parts: the **article**, the
**dataset**, each **claim** (linked to the article, dataset version and query),
and any **conclusion** drawn from it. When a publisher revises the numbers,
every dependent conclusion can then be found.

## 3. Change rules

| Rule | Correction |
|---|---|
| **Post once** | Never edited. A new reversing or correcting row points at the original |
| **Versioned** | A new release is added; the old one stays |
| **Superseded** | A new record replaces the old and links to it |
| **Mutable** | Edited in place, with history where useful |

The rule can depend on state: a pending transaction is mutable, a posted one is
not. Enforce rules with database permissions, not convention.

## 4. How much detail to keep

Detail can be summarized later; discarded detail cannot be recovered. Ask in
order:

1. **Can it be obtained again?** If a publisher reliably keeps it, store the
   version used. If the moment is gone, lean toward keeping it.
2. **What decision would the extra detail change?** If none is plausible,
   summarize.
3. **How fast does the thing change?** Sample at more than twice the fastest
   change that matters, with margin.
4. **How accurate is the source?** Do not store precision it does not have.
5. **What harm could the detail do?** Coarsen personal or location data before
   storing it. Prefer aggregates to individual voter records, and never embed
   individual records.
6. **What does it cost?** Often almost nothing:

| Source | Uncompressed size |
|---|---|
| One 16-byte reading per second | ~0.5 GB per year |
| Six-axis, 32-bit motion sensor at 1,000 Hz | ~2 GB per day |
| Raw 24-bit 1080p video at 30 fps | ~16 TB per day |

**Shapes**

- **Point:** value, unit, time, place, source, uncertainty, quality flag.
- **Cluster:** count, sum, min, max, spread, number missing, and how the group
  was defined. Never only an average. Percentiles cannot be combined later, so
  keep a histogram or the raw points.
- **Matrix:** one chunked array, not a row per cell. Record axes, resolution,
  units and coordinate system once.

**Retention**

- **Raw:** a fixed window, or permanent if small or irreplaceable.
- **Events:** full detail around anything unusual, plus a random sample of
  normal periods so the record is not limited to what a detector already knew
  to look for.
- **Summaries:** permanent, with the version of the code that produced them.
- **Evidence:** raw data behind a decision or claim never expires.
- **Financial transactions:** every posted line in full; legal requirements set
  retention.

## 5. The common card

A small Markdown file describes each item and points to it. Agents search cards
first, then use the right tool for the store. Embed cards and summaries, not
rows. Hash each file or batch and record that hash in Jeli, not every reading.

```yaml
type: Dataset
title: Office temperature
resource: /data/office-temperature/
x-jeli-change-rule: post-once            # required
x-jeli-grain: one reading per sensor per second   # required
x-jeli-decision-supported: detect HVAC failure within 10 minutes   # required
x-jeli-accuracy: "±0.5 °C"
x-jeli-raw-retention: 90d
x-jeli-rollup: 1min [count, sum, min, max, stddev, missing]
x-jeli-sensitivity: private
x-jeli-sha256: <hash of the batch manifest>
```

If `decision-supported` cannot be filled in, use the cheapest reasonable detail
and set a review date.

The card follows [Open Knowledge Format v0.3](https://raw.githubusercontent.com/open-knowledge-format/open-knowledge-format/main/SPEC.md):
Markdown with YAML frontmatter, only `type` required, `x-` prefixes for custom
keys. Two limits matter here. `[[wikilinks]]` are not links in OKF, so a vault
needs link conversion on export. OKF also defines no signing, hashing or
authentication, so a `verified: human:...` entry is a claim. It must never
raise trust in Jeli.

## 6. Many contributors

Today the vault is enough. The first thing likely to break is not storage type
but **uncoordinated writing**: conflicting edits, duplicate notes, unclear
authorship, and agents treating each other's output as fact. New databases do
not fix that.

Proposed rules:

1. **Agents propose; they do not write to canonical notes.** Proposals go to an
   inbox. Jeli already has one for memories (`src/jeli_scoped_mcp/inbox/`);
   vault documents have no equivalent.
2. **One writer applies approved changes** to the vault, through Git.
3. **Every contribution carries an identity:** person, agent, model provider,
   session. Agreement between agents is not independent evidence.
4. **One authority per item.** Everything else is a rebuildable index.

| Role | System |
|---|---|
| Authority for documents | Vault and Git |
| Authority for memories, trust, rulings, audit | Jeli |
| Authority for datasets and media | Parquet, Postgres tables, binary store |
| Rebuildable indexes | Vector, graph, full-text |

## 7. Which stores to add, and when

| Store | Today | Add a dedicated one when |
|---|---|---|
| **Vector** | Exists: pgvector with an HNSW index (migration 004) | Measured search speed or quality misses a stated target after tuning |
| **Graph** | Exists: entity and relation tables (migration 015), limited to six entity types and memory records | Real questions need multi-hop traversal that Postgres recursive queries answer too slowly |
| **Binary files** | **Missing** | First image, audio, PDF snapshot or robot log that must be kept |
| **Time series** | Missing | Partitioned Postgres or Parquet misses a stated target |

- **Binary store, first version:** a directory of files named by their SHA-256
  hash, with metadata in Postgres. Move to S3-compatible storage when more than
  one machine needs access. Keep binaries out of the vault and Git.
- **Graph, first step:** extend the existing tables to link articles, datasets,
  claims and decisions before adopting a graph database.
- Each extra database adds backups, access control, and another copy that can
  drift or be poisoned. Vectors and graphs must be rebuildable from an
  authority.

## 8. Next steps

- [ ] Pilot the card on three real items: one article with a table, one project
      decision, one week of sensor readings.
- [ ] Settle split authority, then update `CLAUDE.md` to match.
- [ ] Design a proposal inbox and single writer for vault documents.
- [ ] Build the hash-named binary store.
- [ ] Vault sync: retire old versions of edited notes, keep frontmatter, set
      trust per source.
- [ ] `jeli export --format okf`, and import capped at the existing 0.3 ceiling.

**Known gaps in current code** (found 2026-12-23)

- `portability/exporter.py`: `_check_chain_valid` runs a `COUNT(*)` and checks no
  hashes, so the exported `chain_valid` flag is not evidence of integrity.
  `jeli verify` is separate and does walk the chain.
- `portability/exporter.py`: superseded records are omitted, so an export is not
  a full history.
- `bin/import_obsidian.py`, `scripts/import_markdown.py`: re-importing an edited
  note leaves the old version current, and frontmatter is discarded.
- `scripts/import_markdown.py`: defaults to trust 0.9 for a whole folder and
  bypasses the 0.6 agent ceiling.

## 9. Scope: Jeli, observations, and R&D

| | Jeli | Observation store | R&D lab |
|---|---|---|---|
| Holds | What the user and their agents know | What was measured or happened | What is being tested |
| Examples | Preferences, decisions, conclusions, evidence links | Environmental, sensor and activity data | Experiment runs, test copies, planted attacks |
| Lifetime | Long; amended, not erased | Post once; raw data may expire | Disposable, except the record |
| Status | Exists | To be built | Proposed |

**The bridge from observations to Jeli.** Readings do not enter Jeli one by one.
A conclusion does, with a link to the dataset, time range, query and batch hash
behind it. A conclusion an agent draws from sensor data is agent-inferred, and
does not gain trust because the sensor is accurate. Evidence that a conclusion
links to is exempt from raw-data expiry.

**R&D (proposal).** R&D differs in lifecycle, not in data shape, so it needs
isolation rather than a new kind of database: separate instances of the same
stores, with separate credentials and keys.

- Experiments read frozen, versioned copies, never live data.
- Nothing in the lab is written straight to production. A finding is
  re-captured as new knowledge with its own provenance.
- Runs, media and test copies are disposable. The experiment record is kept:
  question, code version, dataset version, settings, result and decision,
  **including failures**.
- Poisoning tests follow the stricter, still-proposed
  [quarantine-lab contract](quarantine-lab-contract.md).

A dedicated experiment tracker becomes worthwhile when there are too many runs
to compare by hand.
