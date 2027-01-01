# Neo System — Read Me First

**One sentence:** Obsidian is where knowledge lives. Notion is the cockpit you look at and act from. Everything else is a tool that sends its useful output back to Obsidian.

This folder is the map, the inventory, and the setup order. You should not need to remember any repo or link.

---

## If you are tired or lost, do only this

1. Put anything worth keeping in **`05 Inbox`**.
2. Once a day, open `05 Inbox` and move useful things to the right folder. Delete the rest.
3. Use **Notion** only for things with a deadline or next action, and link each one back to its Obsidian note.
4. Use **NotebookLM** only on a small pack of related notes; save the answer to **`35 Briefs`** as a draft, verify it, then promote it.
5. Heavy jobs go to the clusters. Their results come back as files + a manifest.

Nothing else is required day to day.

---

## The one rule

> If a tool holds unique knowledge, it belongs in the vault (or is linked from it). If it is a view, a worker, or a temporary room, it must have a return path.

- **Canon:** `brains` — plain Markdown, git, iCloud, off-Mac backup when enabled.
- **Cockpit:** Notion — Now page, Tasks, optional graph view, widgets, project metadata. It reads from the vault; it is not a second full note store.
- **Reading room:** NotebookLM — bounded packs in, sourced drafts out to `35 Briefs`.
- **Wiring:** MCP — three local servers: vault, Zotero, Notion tasks. Draft/create only; no delete, no SSH, no NotebookLM scraper.
- **Workers:** local models (oMLX), Handy/Buzz, MarkItDown/MinerU, agents, compute jobs.
- **Compute:** MacBook holds the job spec and manifest; remote machines are disposable.

---

## The architecture, in order

```text
CAPTURE                INGEST                 CANON                         THINK                         COCKPIT
web / voice / PDF  →   MarkItDown             OBSIDIAN (brains)       →   Study loop (human)        →   NOTION
screenshot / idea      MinerU (heavy/remote)  05 Inbox / 35 Briefs          NotebookLM (reading room)     Now / Tasks
Zotero / SMB           OCR / transcript        10–60 existing folders        oMLX (private local)          graph + widgets
                                               90 Assets / 99 Provenance     agents + MCP                  links → vault
                                                     │
                                                     │ job spec + limits
                                                     ▼
                                              BURST / COMPUTE
                                              SSH + tmux → Slurm / launcher → HPC / lab / cloud
                                              artifacts + manifest + logs → verify → vault
```

### Layer 0 — Protect, version, access
Vault git repo, backups, `uv`, `ssh`, `tmux`, Keychain. Real hostnames/users/keys stay in `~/.ssh/config` and Keychain; the raw access roster lives outside the vault in `~/.config/neo/compute-access.local.md`.

### Layer 1 — Canon: Obsidian
Everything that must not be lost lives in `brains`. Existing atlas folders stay untouched. Added only:
- `05 Inbox/` — unfiled capture
- `35 Briefs/` — AI/NotebookLM drafts with sources
- `60 Templates/Capture.md`, `60 Templates/Brief.md`

UI plugins:
- **Bases** — already enabled (core).
- **Notebook Navigator 3.6.2** — installed and enabled.
- **Templater 2.27.0** — installed and enabled; template folder set to `60 Templates`.
- Optional later, only when needed: Media Extended + SourceLayer Import (video study), Excalidraw, K-plex, Waypoint, Folder Notes. Atlas VTT belongs on the fun shelf, not in core.

### Layer 2 — Capture
- Quick voice → **Handy**
- Long audio/video → **Buzz**
- Web/PDF/screenshot → Web Clipper or manual drop into `05 Inbox`
- All raw capture first goes to `05 Inbox`; originals go to `99 Provenance`.

### Layer 3 — Ingest
- Fast documents → **MarkItDown**
- Heavy scanned/scientific PDFs → **MinerU** on compute, not local
- Citations/PDF library → **Zotero**; vault holds notes and citation keys, not the PDF library
- Raw result + hash/manifest → `99 Provenance`; distilled note → the right atlas folder.

### Layer 4 — Think
- **Study loop:** retrieve → solve → classify error → correct → schedule another retrieval. This is the only step that creates mastery.
- **NotebookLM:** one topic pack at a time; ask for source maps, contradictions, recall questions, briefs; return only the brief to `35 Briefs`; verify before promoting.
- **oMLX:** private local drafting/tagging when cloud is not allowed.
- **Agents + MCP:** read/search/draft. A human promotes drafts. Agents never delete or overwrite canon.
- **Graphify / Paper2Agent:** bench tools for one corpus/paper, not core.

### Layer 5 — Cockpit: Notion
- One **Now** page.
- One **Tasks** database with fields: Task, Status, Due, Project, Vault link, Next action.
- Optional **graph view** built from synced metadata (custom block + database). Custom blocks are beta; keep it optional.
- Optional aesthetic widgets (music/room) as a home-page skin.
- No note bodies, no PDF library, no raw data, no secrets.

### Layer 6 — Compute
- SSH aliases + tmux.
- Heavy jobs go through Slurm/launcher; never run heavy work on a login node.
- Job spec: inputs (path + sha256), command, environment, expected outputs, target profile, data classification, limits.
- Fetch artifacts + manifest + logs, verify hashes, record job note in `99 Provenance`, clean remote scratch.
- Approved institutional targets only for PHI/DUA/IRB data; public cloud only for public/synthetic data or with written approval.

### Layer 7 — Pipelines / research bench
Jupyter, Pluto, Kedro, Cromwell, D2, RepoBar, etc. Project-scoped. Not part of the vault. Outputs and run manifests return to the vault; notebooks stay in project repos.

### Layer 8 — Creative and project lanes
DeepMuse (music synth), PhotoCraft (image editing), Craft Anything, OpenCut (video), Kodama (Japanese → Anki), Translation Lens, LumaRing, scrapers, Mango. Keep separate project folders; link finished work from the vault.

**Fun shelf (explicitly not core):** Atlas VTT for tabletop campaigns and Anki 3D Forest for gamified drills. They are allowed to be fun, separate, and unintegrated. No vault automation, no data obligations.

### Layer 9 — Skips and references
Clip, OpenNotes, NX18, AppContainer, Octotree, AllChat, Turnitout Humanizer, Hyprland gestures, Notion Photoshop, etc. No role on a MacBook-only knowledge system. Reddit/rice/worldbuilding links are inspiration.

---

## Where each thing lives

| Thing | Location |
|---|---|
| Canonical notes, atlas, maps, methods | `brains` in iCloud |
| Unfiled capture | `05 Inbox/` |
| AI / NotebookLM drafts | `35 Briefs/` |
| Templates | `60 Templates/` |
| Raw sources, manifests, job records | `99 Provenance/` |
| Export packs for NotebookLM | `90 Assets/exports/notebooklm/<date-topic>/` |
| Raw large data | Institutional storage / SMB / Zotero; vault gets pointer + hash |
| Tasks, deadlines, cockpit, graph view | Notion (links back to vault) |
| Repo/tool inventory | This folder → `01 - Tool Registry.md` / `registry.json` |
| Build order and checklists | This folder → `02 - Setup Queue.md` |
| What the Reddit/repo links actually said | This folder → `03 - Link Notes.md` |
| Compute aliases, data rules | This folder → `04 - Compute Access.md` |
| Raw host/user/IP roster | `~/.config/neo/compute-access.local.md` (local only, chmod 600) |
| Existing aliases | `~/.ssh/config` |

---

## Daily loop — 10 minutes

1. Capture into `05 Inbox`.
2. Triage: raw source → `99 Provenance`; distilled idea → atlas/concept note; commitment → Notion task linked to the note.
3. One study-loop rep.
4. At most one AI question; useful output → `35 Briefs` as draft with sources.
5. `git add -A && git commit`.

## Weekly loop — 30 minutes

1. Empty `05 Inbox` to zero (or delete what you skipped twice).
2. One pack → one NotebookLM brief; verify and promote only what survives.
3. Reconcile Notion: close done tasks, fix dates, check vault links.
4. Review error logs and choose next week’s retrieval set.
5. Confirm backup, timebox one optional bench tool.

---

## What is already done on this Mac

- Vault found in iCloud at `~/Library/Mobile Documents/com~apple~CloudDocs/brains`.
- `05 Inbox/` and `35 Briefs/` created.
- `60 Templates/Capture.md` and `60 Templates/Brief.md` created.
- `.gitignore` added for `.DS_Store`, `.trash/`, `.smart-env/`, workspace files, logs.
- Local git repo initialized; first commit `475e409`.
- Bases core plugin already enabled. Obsidian updated to 1.16.2 on reopen. Notebook Navigator 3.6.2 and Templater 2.27.0 installed and enabled. Study Atlas City data is present, but its custom plugin has no manifest/main.js in the active vault and is not loaded.
- `git`, `uv`, `tmux`, `ssh` available; current SSH aliases found: `peabrain`, `pibrain`, `prebrain`.
- Raw compute access roster saved locally (outside vault) at `~/.config/neo/compute-access.local.md`.
- Notion cockpit built: `Now` page (https://www.notion.so/Now-448442f258d88021b55cf79417b7247b) and `Tasks` database (https://www.notion.so/448442f258d88041acddc609bae724bb) with `Task`, `Status`, `Due`, `Vault link`, `Project`, `Next action`; 3 real tasks added. Optional graph/widgets not built.
- **Handy 0.10.3** installed and tested; default push-to-talk is `Option+Space`.
- **MarkItDown 0.1.10** installed via `uv tool install "markitdown[all]"`; one test PDF converted to `~/Documents/NeoStaging/one.md` (held outside the public vault pending privacy review).
- NotebookLM test pack prepared in `90 Assets/exports/notebooklm/2027-01-01-study-methods/`: 7 study-method notes + `manifest.json` with vault paths and sha256 hashes. NotebookLM notebook `Study Methods — 2027-01-01` created with all 7 sources; brief saved to `35 Briefs/2027-01-01 Study Methods Brief.md`, question set saved to `50 Learning Methods/2027-01-01 Study Methods Retrieval Questions.md`. One claim (five error categories) checked and promoted to `Study loop.md`.

## What is next

1. **GitHub backup**: public repo `Misiere/brains` created and pushed (you authorized public). Contains study notes/assets only; the local-only access roster is not included.
2. Notion cockpit built: Now + Tasks (links above). Optional graph view/widgets remain later.
3. Handy installed and tested; **Buzz** later for long audio.
4. MarkItDown installed and tested; NotebookLM test loop completed (pack → brief → one verified claim). Next: three study-loop reps and log one error review.
5. Configure compute profiles and run one harmless burst job.
6. Optional: reconstruct the Study Atlas City plugin manifest if you want its City view back.

See `02 - Setup Queue.md` for the exact order and commands.

---

## Non-negotiables

- No PHI, DUA/IRB data, credentials, tokens, or SSH details in the vault, git repo, NotebookLM, Notion, or public cloud.
- One task system. One agent chat surface. One canonical note store.
- Every generated note is a draft with sources; verify before promoting.
- No agent deletes, moves, or silently overwrites canonical notes.
- Every remote job has a manifest and verified hashes.
- If a tool cannot name where its output lands in the vault, it is not part of the system.

---

## If you only remember one thing

**Capture into Obsidian. Think in Obsidian. Look and act from Notion. Send heavy work to compute. Everything comes back to Obsidian.**

## Files in this folder

- [[00 Start/Neo System/01 - Tool Registry|01 - Tool Registry]] — all 75 tools/links, status, role, boundary, setup
- [[00 Start/Neo System/02 - Setup Queue|02 - Setup Queue]] — ordered build steps and checklists
- [[00 Start/Neo System/03 - Link Notes|03 - Link Notes]] — what each Reddit thread and repo actually contained
- [[00 Start/Neo System/04 - Compute Access|04 - Compute Access]] — sanitized access map and safety rules
- [[00 Start/Neo System/Neo-System-Visual.html|Neo-System-Visual.html]] — one-screen flow + exact setup order
- `registry.json` / `registry.csv` — machine-readable inventory
- `build_registry.py` — generator for the registry
