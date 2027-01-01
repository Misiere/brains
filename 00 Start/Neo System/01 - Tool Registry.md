# Neo System — Tool Registry

This is the exhaustive inventory. It is generated from `registry.json`; edit that file or `build_registry.py` and rebuild rather than hand-editing the table.

**Total entries:** 75  
**GitHub repos represented:** 32 / 32 from the user’s list  
**Vault copy:** `00 Start/Neo System/01 - Tool Registry.md`  
**Companion plan:** `Neo-Knowledge-OS.html`

## How to read the columns

- **Status:** `done` (present now), `next` (do first), `planned` (later in the build), `burst` (remote/compute only), `bench` (optional/timeboxed), `separate` (own project lane), `skip` (no role), `reference` (pattern/inspiration only).
- **Where output goes:** every tool must have a return path or a named boundary.

## Status counts

| Status | Count |
|---|---:|
| done | 10 |
| next | 2 |
| planned | 13 |
| burst | 9 |
| bench | 16 |
| separate | 9 |
| skip | 9 |
| reference | 7 |

## Layer 0 — Protect, version, access

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `git` | [git](https://git-scm.com) | `done` | Version the vault and control repos separately. | Vault + control repo; commits and remote mirror. | Local vault repo initialized; pushed to public GitHub repo Misiere/brains as authorized. Public by user choice; no secrets/PHI in vault. |
| `uv` | [astral-sh/uv](https://github.com/astral-sh/uv) | `done` | Fast Python package/project manager; replaces pip, pipx, pyenv, poetry, virtualenv. | Local tool environments and scripts. | Installed at ~/.local/bin/uv; use `uv venv`, `uv run`, `uv pip install`. |
| `ssh` | ssh + ~/.ssh/config | `done` | Key-based access to institutional hosts; aliases only in docs. | Real hostnames/users/keys live in ~/.ssh/config and Keychain. | Current aliases found: peabrain, pibrain, prebrain. Add others from the local access file before use. |
| `tmux` | [tmux](https://github.com/tmux/tmux) | `done` | Durable remote sessions so a dropped Wi-Fi connection does not kill a job. | Remote session; job ID/log path written to the job manifest. | Installed at /opt/homebrew/bin/tmux. |
| `compute-access` | Institutional access roster | `reference` | List of HPC/lab/SMB/Mac targets and access notes. | Local-only file outside the vault: ~/.config/neo/compute-access.local.md (chmod 600). | Raw roster copied to that file; never put it in Obsidian, git, NotebookLM, or the web. |

## Layer 1 — Canon: Obsidian vault and UI

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `obsidian` | [Obsidian + Study Atlas vault](https://obsidian.md) | `done` | Knowledge engine: notes, atlas, graph, Canvas, study loop; single source of truth. | brains in iCloud; all canonical notes live here. | Installed. Active vault at ~/Library/Mobile Documents/com~apple~CloudDocs/brains. Added 05 Inbox, 35 Briefs, templates, .gitignore, git. |
| `study-atlas-city` | Study Atlas City plugin (data + old code) | `bench` | Existing interactive City map / preserved 3D City for the study atlas. | Vault data at .obsidian/plugins/study-atlas-city/atlas-data.json. | Data is present in the active vault. The custom plugin has no manifest/main.js there; old main.js/atlas-map.js sit in brains 2 without a manifest and are not loaded. |
| `bases` | Bases (Obsidian core) | `done` | Database-style views and dashboards from note properties inside Obsidian. | Vault views; reads note frontmatter. | Already enabled in .obsidian/core-plugins.json (`bases`: true). No install needed. |
| `notebook-navigator` | [Notebook Navigator](https://github.com/johansan/notebook-navigator) | `done` | Navigation/home: file browsing, tags, daily notes, customizations. | Obsidian UI only. | Installed 3.6.2 in .obsidian/plugins/notebook-navigator; enabled in community-plugins.json. |
| `templater` | [Templater](https://github.com/SilentVoid13/Templater) | `done` | Powerful template insertion/automation for Capture and Brief notes. | 60 Templates/Capture.md and Brief.md; notes created in 05 Inbox / 35 Briefs. | Installed 2.27.0 in .obsidian/plugins/templater-obsidian; enabled; .obsidian/templates.json points to 60 Templates. |
| `media-extended` | Media Extended | `planned` | Play video inside Obsidian and drop timestamp links into notes. | Notes in 30 Concepts / 35 Briefs with timestamped source links. | Install only if you study from video. Community plugin. |
| `sourcelayer-import` | [SourceLayer Import](https://community.obsidian.md/plugins/sourcelayer-import) | `planned` | Import a map of a YouTube video’s key ideas, each linked to its timestamp. | Draft notes in 35 Briefs; verify against the video before promoting. | Install only if studying from video; community plugin by the Media Extended commenter. |
| `excalidraw` | Excalidraw | `planned` | Hand-drawn diagrams and visual notes inside Obsidian. | Drawings embedded in notes or 40 Maps. | Install later if Canvas/drawing is not enough. |
| `k-plex` | K-plex | `planned` | Enhanced local graph view to encourage linking. | Obsidian UI only. | Install later; optional visual upgrade. |
| `waypoint` | Waypoint | `planned` | Folder tables of contents / landmarks for navigating large folders. | Folder notes and tables of contents. | Install later if the atlas grows large; needs folder notes. |
| `folder-notes` | Folder Notes | `planned` | Let a folder have its own note page. | Folder note pages. | Install later; commonly paired with Waypoint. |
| `web-clipper` | [Obsidian Web Clipper](https://obsidian.md/clipper) | `planned` | Default web capture into 05 Inbox until a named local alternative is tested. | Clipped Markdown → 05 Inbox. | Use browser extension if you capture web pages; configure template destination to 05 Inbox. |

## Layer 2 — Capture

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `handy` | [cjpais/Handy](https://github.com/cjpais/Handy) | `next` | Free, open-source, offline speech-to-text; press a shortcut and dictate into any text field. | Transcript → 05 Inbox. | Download macOS release from GitHub; grant microphone/accessibility permissions; pick model. |
| `buzz` | [chidiwilliams/buzz](https://github.com/chidiwilliams/buzz) | `planned` | Offline transcription/translation of audio, video, YouTube links; speaker ID; live transcription. | Transcript → 05 Inbox, raw audio/file reference → 99 Provenance. | Install Mac app later. Apple Silicon supported; large models need disk/RAM. |
| `obsidian-116` | [Obsidian 1.16 release](https://www.reddit.com/r/ObsidianMD/comments/1yrcm89/obsidian_116_native_ios_and_android_interface/) | `reference` | Native mobile UI, Markdown Gamepad, drawing, scanning, Quick Capture, Voice Capture. | Mostly mobile capture; on MacBook use desktop features only. | Update Obsidian when convenient; no extra config. |

## Layer 3 — Ingest

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `markitdown` | [microsoft/markitdown](https://github.com/microsoft/markitdown) | `planned` | Lightweight converter for PDFs, Office docs, slides, web pages into Markdown for LLMs. | Extraction → 99 Provenance; distilled note → 10/20/30. | Install in a uv tool env (`uv tool install markitdown` or project env); test on one PDF. |
| `mineru` | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | `burst` | Heavy PDF/OFD/Office/EPUB OCR and extraction to Markdown/JSON; tables, formulas, figures, page/block citations. | Remote result + manifest → 90 Assets / 99 Provenance; distilled note in atlas. | Install on the remote environment; run via burst profile. Not the first local install. |
| `zotero` | [Zotero](https://www.zotero.org) | `done` | Citations, PDF library, BibTeX keys. | PDFs stay in Zotero; notes link by citation key; don’t duplicate the library. | Installed. Optional: Zotero Integration/Obsidian citation plugin and Better BibTeX later. |

## Layer 4 — Think: study loop, NotebookLM, local models, agents

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `study-loop` | Study loop (human) | `done` | Retrieve → solve → classify error → correct → schedule another retrieval. | Concept/Error review notes; mastery fields. | Already in 50 Learning Methods/Study loop.md; use one rep per day. |
| `notebooklm` | [NotebookLM](https://notebooklm.google.com) | `planned` | Source-grounded reading room for a bounded pack: source map, contradictions, recall questions, brief. | Brief → 35 Briefs as draft, with sources; verify before promoting. | No account setup needed if you already use it. Export pack to 90 Assets/exports/notebooklm/<date-topic>/. |
| `omlx` | [jundot/omlx](https://github.com/jundot/omlx) | `planned` | LLM inference optimized for Mac; continuous batching, tiered KV cache, menu-bar management. | Local drafts, tags, summaries → 35 Briefs / 05 Inbox; loopback only. | Install Mac app later; choose a small/medium model; keep server on 127.0.0.1. |
| `mcp` | [MCP (vault + Zotero + Notion)](https://modelcontextprotocol.io) | `planned` | Narrow connector layer for agents to read/search and create drafts. | Vault server: read/search/create in 05 Inbox/35 Briefs; Zotero search; Notion task rows. | Start with three local stdio servers. No SSH MCP, no NotebookLM scraper. |
| `graphify` | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | `bench` | Claude Code skill that builds a multimodal knowledge graph over a project folder; exports graph.html/Obsidian. | Scoped graphify-out/ in the project folder; never replaces Study Atlas graph. | Use only for a specific corpus; install skill in Claude Code when needed. |
| `paper2agent` | [jmiao24/Paper2Agent](https://github.com/jmiao24/Paper2Agent) | `bench` | Turns a research paper + code into an interactive AI agent/MCP server/skill. | Project-scoped MCP; source paper note links to the agent. | Use with coding agent for one paper; not a core install. |

## Layer 5 — Cockpit: Notion

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `notion` | [Notion cockpit](https://www.notion.so) | `next` | Visual cockpit: Now page, Tasks, synced graph view, widgets, project status. | Notion holds metadata + links; note bodies/PDFs/raw sources stay in Obsidian or canonical storage. | Build one Now page and one Tasks DB. Optional graph custom block mapped to synced metadata. Export old pages once. |
| `notion-graph-block` | [Notion graph custom block (community pattern)](https://www.reddit.com/r/Notion/comments/1ymrirh/rebuilt_obsidian_graph_inside_notion_all_data/) | `bench` | Custom-block page mapped to a Notion database so graph and data stay in sync. | Derived graph view in Notion; each node opens the vault note. | Custom blocks are beta; author had not released code. Use only if you accept rebuilding it. |
| `notion-mail-clone` | [Notion Mail-inspired client (WIP)](https://www.reddit.com/r/Notion/comments/1ync289/build_my_own_notion_mail_inspired_mail_client/) | `bench` | Separate local React + Rust Mac mail client with mixed inboxes/IMAP; cross-platform planned. | Not part of the vault. If adopted later, decisions/tasks go to Notion; knowledge to 05 Inbox. | Unreleased work-in-progress; no roadmap. Don’t depend on it. |
| `notion-photoshop` | [Photoshop inside Notion (custom blocks)](https://www.reddit.com/r/Notion/comments/1ypeasw/i_built_a_working_photoshop_inside_notion/) | `skip` | Novelty custom-block image editor; impressive demo, not a workflow tool. | None; use PhotoCraft if you need image editing. | No install (not released). |
| `notion-cozy-room` | [Cozy music/room Notion widget](https://www.reddit.com/r/Notion/comments/1yqjiyq/what_yall_think/) | `bench` | Embedded iframe widget with a cute room and music player controls. | Home-page skin only; no data. | Optional aesthetic layer for the cockpit. |

## Layer 6 — Compute

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `slurm` | [Slurm](https://slurm.schedmd.com) | `burst` | Cluster scheduler: sbatch, srun, interactive --pty sessions. | Job IDs/logs → manifest; results fetched back. | Configure per cluster; never run heavy work on login nodes. |
| `tacc-launcher` | [TACC/launcher](https://github.com/TACC/launcher) | `burst` | Data-parallel / high-throughput job launcher for clusters, MPP systems, workgroups, personal machines. | Job arrays/logs → manifest. | Use on TACC when a parameter sweep needs many independent tasks; Python 2.7+ and hwloc. |
| `conda` | [conda + conda-forge](https://conda-forge.org) | `burst` | Environment manager for biomedical/HPC software that expects conda packages. | Project environment.yml; per-project envs on the host. | Installed locally but use uv as Mac default; conda on remote/HPC where needed. |
| `docker` | [Docker](https://www.docker.com) | `burst` | Reproducible containers where the host allows them. | Project container image; outputs + manifest returned. | Not installed on the MacBook; use on lab/cloud hosts where allowed. |
| `samba` | Samba / SMB mounts | `planned` | Mount institutional lab storage for approved data. | Raw data stays on SMB; vault stores pointer + hash only. | Mount shares manually; credentials in Keychain. Raw access details in local-only file. |
| `basil` | [ritua2/Basil](https://github.com/ritua2/Basil) | `bench` | Semi-automatic containerization, deployment, and execution of scientific apps on cloud/HPC. | Project container/workflow; results + manifest. | Only when a real HPC app needs containerizing. |
| `lab-chain` | [Misiere/lab-chain](https://github.com/Misiere/lab-chain) | `bench` | Lab-side proposal/chain bundle experiment (no README available). | Own repo; may inform gate-loop idea later. | No setup possible from README; inspect code before use. |

## Layer 7 — Pipelines and research bench

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `jupyter` | [Jupyter](https://jupyter.org) | `burst` | Exploratory analysis notebooks, usually remote. | Export report/figures to vault; notebook stays in project repo. | Use on HPC/lab host behind port-forwarding. |
| `pluto` | [JuliaPluto/Pluto.jl](https://github.com/JuliaPluto/Pluto.jl) | `burst` | Reactive Julia notebooks; changing a variable updates affected cells. | Project notebook; conclusions/figures exported to vault. | Project-specific; only when Julia is needed. |
| `kedro` | [kedro-org/kedro](https://github.com/kedro-org/kedro) | `burst` | Production-ready data engineering/DS pipelines; reproducible, modular. | Project repo; run manifest → vault. | Use in Deeprogress-type project repos, not the vault. |
| `cromwell` | [broadinstitute/cromwell](https://github.com/broadinstitute/cromwell) | `burst` | Open-source bioinformatics workflow management system for WDL. | Workflow repo; outputs + provenance manifest. | Use when a WDL pipeline is required; Google Life Sciences is retiring, migrate to GCP Batch. |
| `d2` | [d2lang/d2](https://github.com/d2lang/d2) | `bench` | Diagram scripting language that turns text into diagrams. | Export SVG → 40 Maps or 90 Assets. | Install via Homebrew when needed. |
| `repobar` | [steipete/RepoBar](https://github.com/steipete/RepoBar) | `bench` | Native macOS menu bar app for GitHub issues, PRs, CI, releases, local checkout state. | UI only; no vault integration. | Install via `brew install --cask repobar`; sign in to GitHub; requires macOS 15+. |

## Layer 8 — Creative and project lanes

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `deepmuse` | [musesum/DeepMuse](https://github.com/musesum/DeepMuse) | `separate` | Visual music synthesizer for iOS/iPadOS/visionOS and MIDI devices. | Creative project; no vault integration. | Only if you have a compatible device/MIDI setup; not a Mac note tool. |
| `photocraft` | [storytold/photocraft](https://github.com/storytold/photocraft) | `separate` | Offline, clean-room Photoshop reimplementation in pure Rust: layers, masks, PSD, vectors, brushes. | Finished image → project folder; link from vault if relevant. | Install when you need image editing; no knowledge-system integration. |
| `craft-anything` | [storytold/craft-anything](https://github.com/storytold/craft-anything) | `separate` | Clean-room engine to study how a website/app/game works and rebuild your own version. | Own repo; no vault integration. | Project-specific. |
| `opencut` | [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut) | `separate` | Free open-source video editor for web/desktop/mobile; being rewritten in Rust (MCP/headless planned). | Video project assets; final cut linked from vault. | Use OpenCut Classic for now; rewrite not finished. |
| `kodama` | [babianoo/kodama](https://github.com/babianoo/kodama) | `bench` | Desktop app for learning Japanese from video: select line → whisper.cpp → dictionary → Anki card with audio/screenshot. | Source sentence → vault if relevant; drill cards → Anki. | Only if Japanese is a current goal. |
| `translation-lens` | [cristaecooks/Translation-Lens-MacOS](https://github.com/cristaecooks/Translation-Lens-MacOS) | `bench` | Always-on-top window that reads text under a frame and shows pronunciation/definitions in 11 languages. | Ad hoc utility; no automatic capture. | Download DMG; Screen Recording permission; unsigned app requires Privacy & Security override. |
| `py3-pinterest` | [bstoilov/py3-pinterest](https://github.com/bstoilov/py3-pinterest) | `separate` | Unofficial Pinterest API client in Python. | Scrape project data dir; never mix with vault. | Isolated uv env; respect ToS/rate limits. |
| `grailed-scraper` | [KwhoaKai/Grailed-Scraper](https://github.com/KwhoaKai/Grailed-Scraper) | `separate` | Selenium image scraper for Grailed listings; saves designer metadata to CSV. | ML image dataset in project dir; not vault. | Requires Selenium + chromedriver; old project, check site compatibility. |
| `ma-core-public` | [MangoAutomation/ma-core-public](https://github.com/MangoAutomation/ma-core-public) | `separate` | Full-featured SCADA/HMI solution for data logging, control, monitoring. | Only relevant to an automation project. | Project-specific. |
| `lumaring` | [LumaRing](https://lumaring.app) | `bench` | Native macOS menu bar app: drag a file, hold Option, radial local tools for image/PDF/video actions. | Local file outputs; feed results into 05 Inbox/90 Assets if useful. | Paid $10 one-time; macOS 14+; pre-macOS 27.3 asks Accessibility permission; no free trial (14-day refund). |
| `gleanash` | [Gleanash](https://www.reddit.com/r/localfirst/comments/1yivqw1/gleanash_your_personal_reference_scrapbook_across/) | `bench` | Encrypted local-first art reference/mood-board scrapbook with P2P sync across devices. | Art reference library; not the study vault. | Windows-first; Mac only via web app (Gleanash Go); Apple native builds on the way. |
| `atlas-vtt` | [Atlas VTT (fun shelf)](https://community.obsidian.md/plugins/atlas-vtt) | `separate` | Game-system-agnostic TTRPG virtual tabletop inside Obsidian: maps, tokens, fog, dice, player view, dungeon generator, ambience. | Only for tabletop campaigns, in their own vault or campaign folder. | Desktop only; community plugin; optional paid Atlas Online service; 50k downloads. |
| `anki-3d-forest` | Anki 3D Forest (fun shelf) | `separate` | Fun gamified drill/forest layer alongside Anki; keep as a motivational extra, not a knowledge store. | Own app; no automatic vault writes. If a card is worth keeping, write the concept note in Obsidian. | Set up as a separate fun layer; no integration required. |
| `chiezuru-rice` | [chiezuru/chiezus-rice](https://github.com/chiezuru/chiezus-rice) | `reference` | Linux Hyprland/Quickshell desktop rice with pixel-room wallpaper and music panel. | Visual inspiration only. | Linux/Arch setup; not for macOS. |

## Layer 9 — Dev utilities, skips, references

| ID | Tool | Status | One job | Where output goes / boundary | Setup note |
|---|---|---|---|---|---|
| `appcontainer` | [p-x9/AppContainer](https://github.com/p-x9/AppContainer) | `skip` | Library for multiple app environments/accounts in one iOS app. | None for the knowledge system. | Developer library, skip unless building iOS apps. |
| `octotree` | [ovity/octotree](https://github.com/ovity/octotree) | `skip` | Browser extension for GitHub code review/exploration; repo only has old limited source. | None; use local clone/editor. | Proprietary product; skip. |
| `allchat` | [msveshnikov/allchat](https://github.com/msveshnikov/allchat) | `skip` | Multi-model AI chat app with files, code, function calls, image generation. | Would create another chat silo. | Skip; use one agent surface plus local oMLX. |
| `clip` | [rileytestut/Clip](https://github.com/rileytestut/Clip) | `skip` | iOS clipboard manager via AltStore with background monitoring. | None on MacBook-only. | Skip. |
| `opennotes` | [OpenNotes (iPad)](https://www.reddit.com/r/NoteTaking/comments/1yn6jd8/i_built_a_100_free_opensource_ipad_notes_pdf_app/) | `skip` | Free open-source iPad handwriting/PDF notes app with iCloud Drive sync. | None now; iPad-only. | Skip on a MacBook-only setup. |
| `nx18` | [NX18 / NativePortsOniOS](https://github.com/kencalx/NX18) | `skip` | Native iOS game port project (A20 devices / M3+ iPads). | None. | Skip. |
| `turnitout-humanizer` | [AhmadHassan-BTed/Turnitout-Humanizer](https://github.com/AhmadHassan-BTed/Turnitout-Humanizer) | `skip` | Plagiarism / AI-footprint removal engine. | None. | Do not install. |
| `moltenvk` | [KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK) | `bench` | Vulkan-on-Metal implementation; now deprecated by Khronos, community-maintained. | Only to run a specific Vulkan app/game. | Use KosmicKrisp on Apple Silicon instead; MoltenVK remains for Intel/iOS. |
| `awesome-cli-apps` | [agarrharr/awesome-cli-apps](https://github.com/agarrharr/awesome-cli-apps) | `reference` | Curated list of CLI apps (README unavailable at check). | Discovery only. | No install. |
| `coda-forge-status-monitor` | coda-forge-status-monitor | `bench` | Status/monitoring utility (no URL supplied). | Ops only. | Inspect before any install. |
| `hyprland-edgepad` | [Hyprland touchpad window switcher](https://www.reddit.com/r/hyprland/comments/1ymcczw/i_turned_the_bottom_5_of_my_touchpad_into_a/) | `skip` | Linux Hyprland Edgepad + Desktop Shell gesture demo; commenters flagged it as AI-generated and overcomplicated. | None. | Linux-only; skip. |
| `worldbuilding-vault` | [Worldbuilding vault (43 GB)](https://www.reddit.com/r/ObsidianMD/comments/1ymwhzd/my_vault_world_building/) | `reference` | 43 GB, 32M words, 66.5k links, 7k notes; tags per world, disambiguated filenames, graph groups. | Pattern for scale; not a tool. | Apply tags/disambiguated names to your atlas if it grows. |
| `web-clipper-alt-removed` | [Local Web Clipper alternative (removed post)](https://www.reddit.com/r/secondbrain/comments/1ylhyfa/i_no_longer_use_obsidian_web_clipper/) | `reference` | Post removed by Reddit filters; comments mention local/open-source, Safari support, video transcription. | None identifiable. | Use Obsidian Web Clipper until the actual tool name is recovered. |
| `plugins-thread` | [r/ObsidianMD plugins thread](https://www.reddit.com/r/ObsidianMD/comments/1ykpmx2/what_are_your_best_obsidian_plugins_that/) | `reference` | Community recommendations for plugins that transform Obsidian: Notebook Navigator, Bases, Templater, Excalidraw, Media Extended, SourceLayer, K-plex, Waypoint, Folder Notes, Atlas VTT. | Source for the Obsidian plugin shortlist. | Install only Notebook Navigator + Templater now; Bases is already core. |

## Reddit threads read

| Thread | What it actually contained | Decision |
|---|---|---|
| [r/ObsidianMD — best plugins](https://www.reddit.com/r/ObsidianMD/comments/1ykpmx2/what_are_your_best_obsidian_plugins_that/) | Notebook Navigator, Bases, Templater, Excalidraw, Media Extended, SourceLayer Import, K-plex, Waypoint, Folder Notes, Atlas VTT. | Install Notebook Navigator + Templater; Bases already core. Add video notes later. |
| [r/ObsidianMD — 43 GB worldbuilding vault](https://www.reddit.com/r/ObsidianMD/comments/1ymwhzd/my_vault_world_building/) | 7k notes, 66.5k links, per-world tags, disambiguated filenames, graph groups. | Copy the organization discipline, not the size. |
| [r/ObsidianMD — Obsidian 1.16](https://www.reddit.com/r/ObsidianMD/comments/1yrcm89/obsidian_116_native_ios_and_android_interface/) | Native mobile UI, drawing, scanning, Quick Capture, Voice Capture; mostly mobile. | Not core on a MacBook-only setup; update when convenient. |
| [r/Notion — graph inside Notion](https://www.reddit.com/r/Notion/comments/1ymrirh/rebuilt_obsidian_graph_inside_notion_all_data/) | Custom-block graph page mapped to a Notion database; custom blocks beta; no code release. | Use as derived cockpit view only. |
| [r/Notion — Notion Mail clone](https://www.reddit.com/r/Notion/comments/1ync289/build_my_own_notion_mail_inspired_mail_client/) | Separate local React + Rust Mac mail client; WIP; no roadmap; cross-platform planned. | Bench; don’t depend on it. |
| [r/Notion — Photoshop inside Notion](https://www.reddit.com/r/Notion/comments/1ypeasw/i_built_a_working_photoshop_inside_notion/) | Custom-block image editor; novelty; unreleased. | Skip. |
| [r/Notion — cozy room/music widget](https://www.reddit.com/r/Notion/comments/1yqjiyq/what_yall_think/) | Embedded iframe room + music player; decorative. | Optional cockpit skin. |
| [r/localfirst — Gleanash](https://www.reddit.com/r/localfirst/comments/1yivqw1/gleanash_your_personal_reference_scrapbook_across/) | Encrypted P2P art-reference scrapbook; Windows-first; Mac via web app; GPL v3. | Bench; use Canvas for Mac-native boards. |
| [r/secondbrain — local Web Clipper alternative](https://www.reddit.com/r/secondbrain/comments/1ylhyfa/i_no_longer_use_obsidian_web_clipper/) | Post removed by Reddit filters; comments mention local/open-source, Safari, video transcription. | Unidentified; stay with Obsidian Web Clipper. |
| [r/NoteTaking — OpenNotes](https://www.reddit.com/r/NoteTaking/comments/1yn6jd8/i_built_a_100_free_opensource_ipad_notes_pdf_app/) | Free open-source iPad notes/PDF app with iCloud Drive sync; no AI. | Skip on MacBook-only; revisit with an iPad. |
| [r/SideProject — LumaRing](https://www.reddit.com/r/SideProject/comments/1yqemcv/lumaring_drag_a_file_hold_option_and_100_local/) | Paid $10 local Mac Option-drag file actions (images/PDF/video); macOS 14+. | Optional pre-ingest tool. |
| [r/NativePortsOniOS — NX18](https://www.reddit.com/r/NativePortsOniOS/comments/1ymmry1/january_2027/) | Native iOS port of NX18; Windows future; mobile. | Skip. |
| [r/hyprland — touchpad edge switcher](https://www.reddit.com/r/hyprland/comments/1ymcczw/i_turned_the_bottom_5_of_my_touchpad_into_a/) | Edgepad + Desktop Shell on Linux; commenters flagged as AI-generated/overcomplicated. | Skip. |
| [r/LinuxPorn — first rice](https://www.reddit.com/r/LinuxPorn/comments/1ym6dl4/my_first_rice_what_do_u_think3/) | Hyprland/Quickshell pixel-room desktop with custom music panel; Arch Linux. | Visual inspiration only. |
| [Obsidian community — Atlas VTT](https://community.obsidian.md/plugins/atlas-vtt) | TTRPG virtual tabletop inside Obsidian: maps, tokens, fog, dice, player view; desktop only. | Bench; only for tabletop games. |

## Repos without a usable README

- `Misiere/lab-chain` — no README reachable; inspect code before use.
- `agarrharr/awesome-cli-apps` — README unavailable at check; treat as a discovery list.

