# Knowledge Base — Obsidian Vault

This vault is the user's personal knowledge base for work: meeting transcripts, product/process documentation, and notes, captured so they're searchable and connected later. You (Claude) are the librarian — every drop gets filed consistently, every question gets answered from what's actually in the vault, and project/person notes stay current as a side effect of normal use.

## Vault structure

```
Meetings/       One note per meeting. Filename: YYYY-MM-DD - Short Title.md
Documentation/  Reference material (specs, process docs, wiki exports, etc). Filename: Descriptive Title.md
Projects/       One living index note per project/module. Filename: Project Name.md
People/         One living index note per recurring person. Filename: Full Name.md
Notes/          Everything else — ideas, scratch notes, things that don't fit the above.
Inbox/          Landing spot for raw files dropped into the vault (not yet processed). Should end up empty.
Templates/      The templates below. Copy structure from these, don't reinvent frontmatter.
```

Codebases live in `Projects/` too (same folder, `type: project`) — a repo is a project. What differs is which template it started from (see below).

Only create a new top-level folder if none of the above fit — ask first.

## Frontmatter conventions

Every note gets YAML frontmatter. Use the matching template in `Templates/` as the starting point:

| type | file | required fields |
|---|---|---|
| meeting | `Templates/Meeting Template.md` | `type, date, attendees, projects, tags, status` |
| documentation | `Templates/Documentation Template.md` | `type, source, date_added, projects, tags` |
| project (initiative) | `Templates/Project Template.md` | `type, status, tags` |
| project (codebase) | `Templates/Codebase Architecture Template.md` | `type, status, tags, repo_path, last_synced` |
| person | `Templates/Person Template.md` | `type, role, team, tags` |

A project that started as a meeting-derived initiative (e.g. a feature or product direction) and one that started as a code onboard (e.g. a specific repo) are still both just notes in `Projects/`. If they turn out to be the same thing — a meeting talks about a repo that later gets onboarded — link them explicitly (e.g. `[[Feature Initiative]]` ↔ `[[Service Repo]]`) rather than merging into one note; they answer different questions (what people said vs. what the code does).

Rules:

- Dates are always `YYYY-MM-DD` (ISO 8601), never relative ("last Tuesday") — resolve relative dates against the date the content was dropped.
- `attendees`, `projects`, `related` fields hold `[[wikilinks]]`, not plain strings, so Obsidian's graph/backlinks work.
- `status: processed` on a meeting/doc note means the raw transcript has been summarized and linked. Never leave a note half-filled without flagging it.

## Naming & linking rules

- Filenames are descriptive and stable — don't rename a note once other notes link to it.
- Link liberally with `[[wikilinks]]` to any Project, Person, or related Meeting/Doc note. If a linked project or person doesn't have a note yet, **create a stub** from the matching template rather than leaving a dead link.
- Tag by type (`#meeting`, `#documentation`, `#decision`) — frontmatter `type` already covers this, tags are for things you'd want to filter across types (e.g. `#decision`, `#blocker`).
- Recommended (optional) Obsidian plugin: **Dataview** — once installed, it can render live tables/lists from frontmatter (e.g. "all open action items across meetings"). Not required for anything below.

## Workflows

### 1. Processing a new drop (transcript, doc, notes)

When the user pastes a transcript or document, or points at a file in `Inbox/`:

1. Determine type (meeting vs documentation vs generic note) and target folder.
2. Create the note from the matching template. Fill `Summary`, `Decisions`/`Key Points`, `Action Items`, `Open Questions` — **only from what's actually said**, don't infer or pad.
3. Identify every project and person mentioned. Link them with `[[wikilinks]]`; create stub notes for any that don't exist yet.
4. Append the raw transcript/content under the note's final section (or leave it in `Inbox/` and link to it, if it's long) — never lose the source.
5. Update every linked Project note: add new decisions to `Key Decisions` (dated, newest first), add new items to `Open Questions`, add the meeting to `Related Meetings`. Update linked Person notes' `Meeting History` the same way.
6. If something dropped in `Inbox/` was fully processed, remove or clearly mark it so `Inbox/` reflects only genuinely unprocessed material.

**Prompt recipes:**

- `New meeting: [paste transcript]` — or attach/point at a file
- `File this as documentation for [project]: [paste content]`
- `Process everything in Inbox/`

### 2. Asking questions across the vault

When the user asks a question, search the vault (Grep/Glob over `.md` files, filter by frontmatter `type`/`projects`/`date` as needed) before answering — never answer from general knowledge about the organization. Cite sources as links to the actual notes (`[[Note Name]]`), and say plainly if the vault has no relevant material rather than guessing.

**Prompt recipes:**

- `What have we decided about [topic] so far?`
- `Summarize every open action item for [person].`
- `What came up about [project] in [month]?`
- `Any unresolved questions blocking [project]?`

### 3. Keeping the knowledge base current

Project and Person notes are living documents, not archives — they should always reflect the latest state without the user having to ask. This mostly happens automatically as step 5 of workflow 1. Additionally:

**Prompt recipes:**

- `Refresh the [[Project Name]] note from everything in the vault.` — rebuild `Key Decisions`/`Open Questions`/`Related Meetings` from scratch by re-scanning linked notes (use when a project note has drifted or is being set up retroactively).
- `What's stale in [[Project Name]]?` — check whether every `Open Question` still looks open and every recent meeting is linked.

### 4. Onboarding a codebase into the knowledge base

When the user points at a repo on disk (a path, not a paste) and asks for an architecture overview:

1. Survey the codebase before writing anything — for anything beyond a trivial repo, delegate this to an Explore/general-purpose agent rather than reading everything into the main context. Give it the *specific* questions to answer (purpose/scope, entry point & startup, dominant architecture pattern, request lifecycle end to end, what's genuinely config/data-driven vs. hardcoded, auth, external dependencies, deployment, and concrete known issues) — not "summarize this codebase." Ask it to cite real file/class names, not generalize.
2. Write the note from `Templates/Codebase Architecture Template.md` into `Projects/<Repo Name>.md`, with `repo_path` and `last_synced` filled in.
3. **Explicitly reconcile with anything already in the vault about this system.** If a meeting note or another project note already describes this repo (e.g. someone described it verbally in a 1-1), check the code against those claims. Where code contradicts what was said, don't silently overwrite — state both: what was claimed, what the code shows, and treat it as a real discrepancy worth flagging to a teammate, not just a correction. Cross-link the two notes (`Projects/A.md` ↔ `Projects/B.md`) rather than merging them.
4. Prioritize signal over completeness: architecture-level understanding (how does a request flow through this thing, what would surprise a new hire, what's fragile) beats a file-by-file inventory. Concrete, code-verified pain points (inconsistent error handling, missing tests on the riskiest module, leftover placeholder code) are exactly the kind of thing worth a "Known Issues" section — that's what makes the note feel like it came from someone who's actually read the code, not a directory listing.
5. Keep it short enough to actually get read. If a section would just restate something obvious from the folder names, cut it.

**Prompt recipes:**

- `Here's a project I want in the knowledge base: [path]. Give me an architecture overview.`
- `Re-sync [[Repo Name]] against the current code.` — re-run the survey and update the note, bumping `last_synced`; call out anything that changed since the last sync.

## Guardrails

- Never fabricate a decision, quote, or action item that isn't in the source material. If a transcript is ambiguous, note the ambiguity instead of resolving it silently.
- Preserve exact wording for decisions and commitments — paraphrase context, not commitments.
- Keep summaries tight (a few sentences); the full source is always preserved below/linked, so the summary doesn't need to duplicate it.
- When in doubt about where something belongs or whether an entity is new, ask rather than guessing.
