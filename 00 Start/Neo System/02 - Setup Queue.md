# Neo System — Setup Queue

Build in this order. Do not install everything at once. Each phase ends with a gate you can pass or fail.

Legend: `[x]` done, `[ ]` pending, `[~]` optional/bench.

---

## Phase 0 — Protect the canon (almost done)

- [x] Vault exists in iCloud: `~/Library/Mobile Documents/com~apple~CloudDocs/brains`
- [x] `05 Inbox/` and `35 Briefs/` created
- [x] `60 Templates/Capture.md` and `60 Templates/Brief.md` created
- [x] `.gitignore` added
- [x] Local git repo initialized, first commit `475e409`
- [x] Compute access roster copied to `~/.config/neo/compute-access.local.md` (local only, chmod 600)
- [x] Public GitHub repo `Misiere/brains` created and pushed (you authorized public visibility)
- [ ] Restore test from the remote clone on a second location

### Backup (done)

```bash
cd "$HOME/Library/Mobile Documents/com~apple~CloudDocs/brains"
git remote -v
git status
git log -1
gh repo view Misiere/brains --json url,visibility
```

What is pushed: the vault’s notes, `.obsidian` settings/plugins (workspace state ignored), templates, assets, provenance. The repo is public because you authorized it; no secrets, SSH roster, or PHI are in the vault.

**Gate:** `git status` is clean, `git log -1` shows the commit, and `https://github.com/Misiere/brains` is reachable.

---

## Phase 1 — Make Obsidian feel like an OS

- [x] Bases core plugin enabled
- [x] **Notebook Navigator 3.6.2** installed and enabled
- [x] **Templater 2.27.0** installed and enabled; template folder set to `60 Templates`
- [~] Study Atlas City: data file exists; custom plugin has no manifest/main.js in the active vault, so it is not loaded. Old code is in `brains 2`; reconstruct manifest if you want it back.
- [~] Later, only if needed: Media Extended + SourceLayer Import, Excalidraw, K-plex, Waypoint, Folder Notes
- [~] Atlas VTT only if you run tabletop games

### What was installed

- `notebook-navigator` 3.6.2 → `.obsidian/plugins/notebook-navigator/`
- `templater-obsidian` 2.27.0 → `.obsidian/plugins/templater-obsidian/`
- Both enabled in `.obsidian/community-plugins.json`.
- `.obsidian/templates.json` points to `60 Templates`.

**Gate:** you can open the vault, use Notebook Navigator to browse, and insert `Capture` or `Brief` into a note from `60 Templates`.

---

## Phase 2 — Capture and ingest one item end to end

- [x] Install **Handy** 0.10.3; grant microphone/accessibility; test one 20-second dictation
- [ ] Install **Buzz** later for a long lecture/meeting; test one short audio file
- [x] Install **MarkItDown** 0.1.10 and convert one ordinary PDF to Markdown
- [ ] Drop the raw output into `99 Provenance` and write one distilled note (staged in `~/Documents/NeoStaging/one.md`; hold until public-repo privacy check)

### MarkItDown test

```bash
uv tool install markitdown
mkdir -p "$HOME/Documents/NeoStaging"
markitdown "/path/to/one.pdf" -o "$HOME/Documents/NeoStaging/one.md"
```

Open `one.md`, check structure, then move the raw extraction to `99 Provenance/`. Do not put the PDF in the vault if it belongs in Zotero or SMB.

**Gate:** one PDF and one voice memo each make it into `05 Inbox`/`99 Provenance` and one distilled note exists; you can do it in under 5 minutes.

---

## Phase 3 — Build the Notion cockpit

- [x] Create one **Now** page — https://www.notion.so/Now-448442f258d88021b55cf79417b7247b
- [x] Create one **Tasks** database — https://www.notion.so/448442f258d88041acddc609bae724bb
- [x] Fields: `Task` (title), `Status` (select), `Due` (date), `Project` (select), `Vault link` (URL), `Next action` (text)
- [x] Add 3 current tasks only (Handy install, NotebookLM pack, one study-loop rep); don’t migrate everything
- [ ] Export old Notion note pages to Markdown; archive in `99 Provenance/notion-export/`
- [ ] Move unique notes into Obsidian; delete duplicate trackers
- [ ] Choose **Notion or Obsidian** for tasks; not both
- [~] Optional: add a graph custom block mapped to a synced metadata database; each node opens the vault note
- [~] Optional: add one cozy widget/music room as home-page skin

**Gate:** no task exists in two places; no note body lives in Notion; every task opens its vault note in one click; if you add a graph, you can delete it and rebuild it from metadata.

---

## Phase 4 — One thinking loop

- [x] Export one NotebookLM pack into `90 Assets/exports/notebooklm/2027-01-01-study-methods/` (7 study-method notes)
- [x] Add a `manifest.json` with vault paths + sha256 hashes
- [x] Generate one brief and one question set in NotebookLM (`Study Methods — 2027-01-01`)
- [x] Save only the brief to `35 Briefs` with frontmatter and sources (`2027-01-01 Study Methods Brief.md`)
- [x] Verify one claim and promote it: five error categories checked against `Study loop.md`; question set saved separately in `50 Learning Methods`
- [ ] Run three study-loop reps and log one error review
- [~] Install oMLX later and test one private summary

### Pack export

```bash
cd "$HOME/Library/Mobile Documents/com~apple~CloudDocs/brains"
mkdir -p "90 Assets/exports/notebooklm/$(date +%F)-topic"
# copy 5–20 selected notes/PDFs into that folder, then hash them
shasum -a 256 "90 Assets/exports/notebooklm/$(date +%F)-topic"/* > "90 Assets/exports/notebooklm/$(date +%F)-topic/SHA256SUMS"
```

Then create `manifest.json` listing each vault path + hash. Keep the notebook disposable.

**Gate:** the brief lives in `35 Briefs` with sources and `status: draft`; one claim was checked and promoted; no notebook is the only copy of anything.

---

## Phase 5 — MCP and local models

- [ ] Install oMLX locally; keep it on `127.0.0.1`
- [ ] Add MCP server: vault (read/search/create drafts only)
- [ ] Add MCP server: Zotero (search/metadata)
- [ ] Add MCP server: Notion (task rows only)
- [ ] Do **not** add SSH MCP, NotebookLM scraper, or any delete permission
- [ ] Put any token in Keychain, never in a prompt/config file

**Gate:** an agent can create a draft in `05 Inbox` or `35 Briefs` and cannot delete/move a canonical note; secrets are not in the vault or repo.

---

## Phase 6 — Compute burst

- [ ] Complete SSH aliases in `~/.ssh/config` (currently only `peabrain`, `pibrain`, `prebrain` exist)
- [ ] Verify UT VPN off campus before using institutional hosts
- [ ] Write one harmless job spec
- [ ] Run it through SSH + tmux, or Slurm/launcher on the approved target
- [ ] Fetch artifacts + manifest + logs; verify hashes
- [ ] Save job record under `99 Provenance/jobs/<date-job>/`
- [ ] Delete or expire remote scratch
- [ ] Test a dropped local connection; confirm the remote job survives

**Gate:** the job survives a dropped connection; every fetched artifact matches its hash; remote scratch is gone/expired; data classification is recorded.

---

## Phase 7 — Optional bench and project lanes

Pick at most one bench tool for a real task, timeboxed:

- [~] LumaRing — local file actions before ingestion
- [~] Graphify — graph one project corpus
- [~] Paper2Agent — agentify one paper
- [~] D2 — polished static diagram
- [~] Kodama — only if learning Japanese
- [~] Translation Lens — ad hoc reading utility
- [~] RepoBar — GitHub menu bar

Keep separate lanes separate: DeepMuse (music), PhotoCraft (images), OpenCut (video), Craft Anything, scrapers, Mango. Link finished outputs from the vault; don’t merge their working files into canon.

**Gate:** the bench tool either replaced a named step or was removed. No project lane writes directly into the vault.

---

## Daily 10-minute checklist

- [ ] Capture anything into `05 Inbox`
- [ ] Triage one item
- [ ] One study-loop rep
- [ ] One AI question at most → draft with sources
- [ ] Commit: `git add -A && git commit -m "session: <topic>"`

## Weekly 30-minute checklist

- [ ] Empty `05 Inbox`
- [ ] One pack → one brief → verify
- [ ] Reconcile Notion tasks/dates/links
- [ ] Review error log; choose next retrieval set
- [ ] Confirm backup; timebox one experiment

---

## Current machine state (checked)

- Vault size: ~404 KB; 69 tracked files at first commit; no large binaries.
- Obsidian core plugins already on: graph, backlink, canvas, templates, daily notes, bases, webviewer, etc.
- Obsidian app updated to 1.16.2 on reopen. Community plugins installed and enabled: Notebook Navigator 3.6.2, Templater 2.27.0. Study Atlas City data exists but the custom plugin is not loaded (no manifest/main.js in the active vault).
- Installed apps found: Obsidian, Notion, Zotero.
- Tools found: git, uv, python3, conda, tmux, ssh, node, npm, brew, ollama CLI.
- Not installed: Docker app, Handy, Buzz, oMLX, LumaRing.
- Current SSH aliases: peabrain, pibrain, prebrain.
