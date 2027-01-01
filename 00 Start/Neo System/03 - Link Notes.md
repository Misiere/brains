# Neo System — Link Notes

What the saved links actually contained. This file exists so the specific repo/tool/setup details are not lost when the chat scrolls away.

Sources read:
- 14 Reddit threads (one was removed by Reddit filters)
- 1 Obsidian community plugin page (`atlas-vtt`)
- 30 of 32 GitHub READMEs; 2 had no reachable README (`Misiere/lab-chain`, `agarrharr/awesome-cli-apps`)

Machine-readable status and setup live in `registry.json` / `01 - Tool Registry.md`. This page keeps the “what it actually is” detail.

---

## 1. Reddit threads and community page

### 1.1 r/ObsidianMD — “best Obsidian plugins that fundamentally change the app”
https://www.reddit.com/r/ObsidianMD/comments/1ykpmx2/what_are_your_best_obsidian_plugins_that/

The OP asks for plugins that change the interface or turn Obsidian into a different tool. Top comments recommend:
- **Notebook Navigator** — navigation/home, daily notes, file browsing, tags; repeatedly called indispensable. Pairs with **Banners Reloaded**.
- **Atlas VTT** — turns Obsidian into a virtual tabletop (TTRPG maps/tokens/fog/dice).
- **Bases** — database views; several people say it replaced Dataview and powers dashboards.
- **Templater** — fast intake and template automation.
- **Media Extended** — play video inside the vault and drop timestamp links.
- **SourceLayer Import** — imports a YouTube video’s key ideas mapped to timestamps; checking claims against papers is planned.
- **Excalidraw** — hand-drawn diagrams inside Obsidian.
- **K-plex** — enhanced local graph view.
- **Waypoint + Folder Notes** — folder tables of contents/landmarks.
- **StoryLine** — writing/scene cards, tracks characters; novel-writing tool.
- **TaskNotes / Tasks** — task management inside Obsidian.
- **RSS Dashboard**, **Image Converter**, **Auto Note Mover**, **Note Toolbar**, **Style Manager**, **Flexplorer**, **Hider**, **Lorebase**, **5e Character Sheet**, **Budget Vault**.

**Decision for us:** install Notebook Navigator + Templater; Bases is already core. Add Media Extended + SourceLayer only if studying from video. Atlas VTT is for tabletop games, not study. Don’t install the long tail until a real workflow needs it.

### 1.2 r/ObsidianMD — “My Vault — World Building”
https://www.reddit.com/r/ObsidianMD/comments/1ymwhzd/my_vault_world_building/

- 43 GB vault, 32M words (~400 novels), 66,500 wiki links, 7,000 notes, 10 universes, ~1,900 characters.
- Organization tips from OP: tag by world/universe; disambiguate duplicate names with prefixes/suffixes; when linking duplicate names use `[[relative path/file name|display label]]`; graph groups per world; folders per universe.
- Maps made with Wonderdraft or Inkarnate (commenters’ guess).
- Main pain point: name conflicts and unrelated autocomplete. Tags + disambiguated filenames are the answer.

**Decision:** copy the discipline (subject/world tags, disambiguated filenames, graph groups), not the 43 GB scale. Don’t reorganize our existing atlas.

### 1.3 r/ObsidianMD — Obsidian 1.16 release
https://www.reddit.com/r/ObsidianMD/comments/1yrcm89/obsidian_116_native_ios_and_android_interface/

- Native iOS/Android interface (native buttons, menus, sheets); swipe navigation bar to switch tabs.
- Markdown Gamepad with D-pad, selection, cut/paste, move/indent, insert callouts/code/math/tables; table mode.
- Draw with pen/marker/eraser; scan pages as PDF/images; insert photos; `#invert` for dark mode.
- Quick Capture on Android (home widget/tiles) and iOS (widgets); Voice Capture on Android 13+ and iOS widgets; 22 more languages.
- iPhone Duo support; desktop date/time pickers.

**Decision:** most of this is mobile capture; on a MacBook-only setup it is a reference, not a core install. Update when convenient.

### 1.4 r/Notion — “Rebuilt Obsidian graph inside Notion (all data fully in sync)”
https://www.reddit.com/r/Notion/comments/1ymrirh/rebuilt_obsidian_graph_inside_notion_all_data/

- OP built it as a **custom page/block** and mapped the data to a Notion database so everything stays in sync.
- Custom blocks are still beta. OP planned to share when sharing exists; pointed people to a free guide at `desbyseb.co/custom-blocks` for the prompt/assets; no GitHub code release at the time.
- Comments ask how; answer is custom block + database mapping.

**Decision:** this is the right pattern for a Notion cockpit graph — a derived view from synced metadata, not a second editable note store. Optional because custom blocks are beta.

### 1.5 r/Notion — “Build my own Notion Mail inspired mail client”
https://www.reddit.com/r/Notion/comments/1ync289/build_my_own_notion_mail_inspired_mail_client/

- Separate Mac client, not a Notion plugin. React + Rust, runs locally, 170–400 MB RAM.
- Gmail + IMAP supported locally on desktop; mixed mail inboxes; cross-platform planned; mobile later (would need a server for notifications).
- No roadmap; work-in-progress; OP may open-source.
- Comments ask for Linux/Windows testers.

**Decision:** bench only; unreleased and not needed. Don’t put email into the knowledge flow.

### 1.6 r/Notion — “I built a working Photoshop inside Notion”
https://www.reddit.com/r/Notion/comments/1ypeasw/i_built_a_working_photoshop_inside_notion/

- Custom-block image editor; built after seeing someone make an icon tool.
- Commenters joke about a Notion OS and “Notion inside Notion”; no release/code.
- Not a serious editing workflow; layer state/performance concerns mentioned.

**Decision:** skip. Use PhotoCraft for real image editing.

### 1.7 r/Notion — “What yall think” (cozy room/music widget)
https://www.reddit.com/r/Notion/comments/1yqjiyq/what_yall_think/

- Embedded **iframe widget** in a Notion template: cozy isometric room, music player connected to YouTube/Spotify/SoundCloud.
- OP says it’s a website embedded in Notion, not a native feature; not affiliated with Notion; novelty/aesthetic.

**Decision:** optional home-page skin for the cockpit. No data, no storage.

### 1.8 r/localfirst — “Gleanash: your personal reference scrapbook across PC, phone and tablet”
https://www.reddit.com/r/localfirst/comments/1yivqw1/gleanash_your_personal_reference_scrapbook_across/

- Private, local-first **art reference scrapbook** for digital artists (alternative to Pinterest/PureRef).
- Scrapbook encrypted on your devices; small Cloudflare relay helps paired devices establish P2P; mesh sync; conflict rules for art references; later edit generally wins; delete/edit conflict restores earlier edit; duplicate auto-merge.
- Windows + web free; GPL v3. Mac only via web app; Windows PC required to create the full local copy; Apple native builds on the way.

**Decision:** bench/separate. If you want reference boards on Mac now, use Obsidian Canvas or a folder.

### 1.9 r/secondbrain — “I no longer use Obsidian Web Clipper”
https://www.reddit.com/r/secondbrain/comments/1ylhyfa/i_no_longer_use_obsidian_web_clipper/

- Post was **removed by Reddit filters**; title and comments remain. The tool name is not visible.
- Comments mention: local + open source, Safari support, transcribing videos into other languages, looks amazing.

**Decision:** cannot identify or adopt an unnamed tool. Stay with Obsidian Web Clipper until the name is recovered.

### 1.10 r/NoteTaking — OpenNotes (iPad notes & PDF app)
https://www.reddit.com/r/NoteTaking/comments/1yn6jd8/i_built_a_100_free_opensource_ipad_notes_pdf_app/

- Free open-source iPad notes/PDF app, no analytics, no AI; 15.4K downloads, 4.5★ after early bugs.
- Files/iCloud Drive sync; sharp vector PDF export. Comments ask for handwriting/PDF search, selection UX.
- OP is not adding AI features.

**Decision:** skip on MacBook-only; revisit only if an iPad becomes a capture device.

### 1.11 r/SideProject — LumaRing
https://www.reddit.com/r/SideProject/comments/1yqemcv/lumaring_drag_a_file_hold_option_and_100_local/

- Native macOS menu bar app (macOS 14+): drag a file in Finder, hold **Option**, radial ring of local tools opens at cursor.
- Images: convert, compress, resize, crop, background removal. PDFs: merge, split, sign/fill, compress. Video: trim, compress, GIF. All local.
- Paid one-time $10; no free trial, 14-day refund. Pre-macOS 27.3 asks Accessibility permission; later no permission.
- Option is also Finder’s copy-drag gesture; ring key can be changed in Settings; releasing outside tools does normal Option-drag copy.

**Decision:** optional bench/pre-ingest utility. Not a knowledge store. (The earlier typo “Lumaring” was this app.)

### 1.12 r/NativePortsOniOS — “January 2027” (NX18)
https://www.reddit.com/r/NativePortsOniOS/comments/1ymmry1/january_2027/

- Link post to `github.com/kencalx/NX18`; native iOS port project built for A20-chip devices, M3+ iPads/M1+ Macs; Windows version discussed.
- Comments compare to NX2Apple.

**Decision:** skip; mobile ports aren’t part of this system.

### 1.13 r/hyprland — touchpad edge window switcher
https://www.reddit.com/r/hyprland/comments/1ymcczw/i_turned_the_bottom_5_of_my_touchpad_into_a/

- Linux Hyprland: Edgepad gestures + Desktop Shell window switcher on bottom 5% of touchpad.
- Comments heavily criticize it as AI-generated/overcomplicated: 20k–50k lines for something Hyprland gestures can do in config; generic AI wallpaper.

**Decision:** skip; Linux-only and overbuilt.

### 1.14 r/LinuxPorn — “my first rice”
https://www.reddit.com/r/LinuxPorn/comments/1ym6dl4/my_first_rice_what_do_u_think3/

- Arch Linux, Hyprland 0.57 (Lua config), Quickshell 0.3 from scratch, kitty, custom file manager “burrow”.
- Animated pixel-room wallpaper from wallsflow with shader that follows real sun/weather; custom music panel controlling MPRIS; Kirby lock screen.
- Repo: `github.com/chiezuru/chiezus-rice`.

**Decision:** visual inspiration only; Linux/Arch, not macOS. It confirms aesthetics/vibe matter to you — that belongs in the Notion cockpit skin, not in the data layer.

### 1.15 Obsidian community — Atlas VTT
https://community.obsidian.md/plugins/atlas-vtt

- Game-system-agnostic virtual tabletop inside Obsidian: maps/grids up to 2 GB, tokens/statblocks, fog of war/player window, pin notes to map, drawing/measuring, 3D dice/initiative, weather, dynamic lighting, music/ambience, dungeon generator.
- Desktop only; 50k downloads; open source; optional paid Atlas Online service for playing over internet.
- All maps/tokens/worlds are files in your own vault.

**Decision:** bench only if you run TTRPGs. Not a study-atlas tool despite the name.

---

## 2. GitHub repos and tools (32 from the list)

### Creative / local-native tools
- **musesum/DeepMuse** — visual music synthesizer for iOS/iPadOS/visionOS and MIDI; packages MuAudio, MuPlato, MuFlo, MuHands, MuVision, MuMenu, MuPeers, MuSky. Not a PKM tool.
- **storytold/photocraft** — offline, clean-room Photoshop reimplementation in pure Rust: layers, masks, adjustment layers, layer styles, type, vectors, brushes, real PSD.
- **storytold/craft-anything** — clean-room engine to see how a website/app/game works, then have AI build your own version.
- **OpenCut-app/OpenCut** — free open-source video editor; rewrite in Rust with Editor API, plugins, MCP server, headless mode, scripting tab planned. Use OpenCut Classic now.
- **babianoo/kodama** — desktop app for learning Japanese from video: capture last few seconds, select line, whisper.cpp transcription, dictionary lookup, add Anki card with sentence/audio/screenshot.
- **cristaecooks/Translation-Lens-MacOS** — always-on-top reading window; frame text, get pronunciation + dictionary definitions; 11 languages; macOS 12+, Apple silicon; unsigned; needs Screen Recording.
- **LumaRing** — see §1.11.
- **Gleanash** — see §1.8.

### Data collection / separate projects
- **bstoilov/py3-pinterest** — unofficial Pinterest API client for Python.
- **KwhoaKai/Grailed-Scraper** — Selenium scraper for Grailed listing images; designer metadata CSV; built for an ML image dataset; old (2019 references).
- **MangoAutomation/ma-core-public** — full SCADA/HMI solution: data logging, control, monitoring, browser UI, protocol gateway.
- **chiezuru/chiezus-rice** — Linux Hyprland/Quickshell desktop rice; visual inspiration only.

### Research / compute / pipelines
- **TACC/launcher** — utility for data-parallel, high-throughput workflows on clusters/MPP/workgroups/personal machines; no compile; Python 2.7+ and hwloc.
- **Misiere/lab-chain** — README unreachable; no assumptions; inspect code before use.
- **ritua2/Basil** — semi-automatic containerization, deployment, execution of scientific apps on cloud/HPC; Docker/Singularity.
- **broadinstitute/cromwell** — workflow management system for bioinformatics (WDL); Google Life Sciences retiring, migrate to GCP Batch.
- **kedro-org/kedro** — production-ready data engineering/DS pipelines; modular/reproducible; LF AI & Data; install via uv or conda.
- **JuliaPluto/Pluto.jl** — reactive Julia notebooks; lightweight; pure Julia.
- **d2lang/d2** — modern diagram scripting language; text → diagrams; sketch/dark/ANSI/terminal.
- **chidiwilliams/buzz** — offline audio/video/YouTube transcription & translation; live transcription; speaker ID; Apple Silicon, CUDA, Vulkan backends.
- **cjpais/Handy** — offline speech-to-text app; press shortcut, speak, text appears in any field; cross-platform; privacy-focused.
- **jundot/omlx** — Mac-optimized LLM inference: continuous batching, tiered KV cache, menu-bar management.
- **opendatalab/MinerU** — complex PDF/OFD/Office/EPUB → Markdown/JSON; OCR; tables, formulas, figures; page/block citations.
- **microsoft/markitdown** — lightweight document → Markdown for LLMs; preserves structure; I/O uses process privileges, sanitize inputs.
- **jmiao24/Paper2Agent** — multi-agent system turning research papers + code into reliable MCP servers/skills; install as coding-agent skill.
- **Graphify-Labs/graphify** — Claude Code skill; `/graphify` reads code/PDF/Markdown/screenshots/diagrams and builds a multimodal knowledge graph; outputs `graphify-out/graph.html` and obsidian export; project-scoped.
- **steipete/RepoBar** — macOS menu bar app for GitHub issues/PRs/CI/releases/rate limits/local checkout; Homebrew cask; macOS 15+.
- **astral-sh/uv** — fast Python package/project manager in Rust; replaces pip, pip-tools, pipx, poetry, pyenv, twine, virtualenv.

### Platform / protocol / infra
- **conda + conda-forge** — environment manager + package channel for biomedical/HPC software; not the Mac default.
- **Docker** — containers where host allows; not on Slurm by default.
- **Slurm** — cluster scheduler (`sbatch`, `srun`, `--pty`); never heavy work on login nodes.
- **Jupyter** — exploratory notebooks, usually remote; export reports/figures.
- **Samba** — mount lab storage; raw data stays there; pointer + hash in vault.
- **git / ssh / tmux / uv** — version, access, durable sessions, local Python.
- **coda-forge-status-monitor** — user-listed status utility, no URL supplied; inspect before installing.

### Bench / skip / reference repos
- **KhronosGroup/MoltenVK** — Vulkan-on-Metal; Khronos deprecated it; KosmicKrisp recommended on Apple Silicon; MoltenVK remains for Intel/iOS.
- **rileytestut/Clip** — iOS clipboard manager via AltStore; background monitoring hacks; skip.
- **p-x9/AppContainer** — Swift library for multiple app environments/accounts in one iOS app; developer library, skip.
- **ovity/octotree** — browser extension for GitHub code review; repo only contains old limited source; product proprietary; skip.
- **msveshnikov/allchat** — multi-model AI assistant (Claude 3 Sonnet-written) with files, images, code, function calls; another chat silo; skip.
- **AhmadHassan-BTed/Turnitout-Humanizer** — plagiarism/AI-footprint removal engine; academic-integrity risk; skip.
- **agarrharr/awesome-cli-apps** — curated CLI apps list; README unavailable; discovery only.

---

## 3. What this means (the actual design signal)

1. **You like an operating-system feel.** Obsidian plugins, Notion custom blocks/widgets, Linux rice, pixel-room music panels — the vibe matters. Put that energy into the **Notion cockpit** and Obsidian navigation, not into extra data stores.
2. **You want local-first and tactile.** LumaRing, Handy, Buzz, Gleanash, local Web Clipper, oMLX, local models. Keep private material local; use cloud only for public/course material.
3. **You collect capabilities, not just apps.** Creative tools, research pipelines, scrapers, local AI, HPC, note systems. The registry gives each one a lane so none get lost and none get force-integrated.
4. **The knowledge core should stay boring.** Plain Markdown, git, templates, source links, a small inbox. Everything exciting sits around it.
5. **Notion is a first-class surface, not a task list.** It can be the Now page, graph view, tasks, and aesthetic home — as long as it reads from the vault and doesn’t become a second editable copy of every note.
