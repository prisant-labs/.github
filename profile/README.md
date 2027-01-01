<a id="readme-top"></a>

<div align="center">

# Prisant Labs

**Tailored tools for people who tinker or live in their editors, agents, and file systems.**

<p>
  <img src="https://img.shields.io/badge/maintainer-%40jprisant-orange?style=flat-square" alt="Maintainer: @jprisant">
</p>

</div>

Prisant Labs is where [@jprisant](https://github.com/jprisant) tinkers, experiments, and publishes tools built first for personal daily use, then hardened for everyone else. Most of it is local-first, runs natively on Windows, and is built to leave your files alone unless you tell it otherwise. Tools for product managers live in the sibling org, [Product on Purpose](https://github.com/product-on-purpose).

Version badges on this page update themselves. Everything else is written by hand, including a plain status line for each project.

**Status**

- 🟢 **Stable:** 1.0 or later, or a live service
- 🟡 **Beta:** released, but not yet 1.0
- 🟠 **Pre-release:** no release yet, so you build from source
- 🟤 **Maintenance:** works, but no longer developed

**Tags**

- 🚀 **Start here:** the best first project in its category
- 🆕 **New:** public for under 30 days
- 🧪 **Experimental:** likely to change, and its status line says how

## At a glance

### Agent tooling

- 🔧 **[prisant-powertools](#-prisant-powertools)** · 🟡 Beta · 🚀 Start here<br>Eighteen agent skills for session continuity, decision briefs, peer review, specs, usage audits, shipping, documentation, and profile READMEs

- 📚 **[nonfiction-studio](#-nonfiction-studio)** · 🟡 Beta<br>A Claude Code plugin that takes a non-fiction book from intake interview to fact-checked manuscript

- 🚚 **[agent-workspace-tools](#-agent-workspace-tools)** · 🟠 Pre-release<br>`awt`, an offline CLI that moves a project and its Claude Code history together

- 🧩 **[agent-plugins](#-agent-plugins)** · 🟢 Stable<br>The plugin marketplace to install from

- 📊 **[agent-resource-monitor](#-agent-resource-monitor)** · 🟡 Beta · 🆕 New<br>See which AI coding agent session, helper process, or leftover is filling your Windows PC, and stop just that one

- 🎯 **[agent-confidence-and-evidence](#-agent-confidence-and-evidence)** · 🟠 Pre-release · 🆕 New<br>See which claims in an AI's answer you should check before you rely on it, and why


### Knowledge and writing tools

- 🔖 **[obsidian-tag-visibility](#-obsidian-tag-visibility)** · 🟢 Stable · 🚀 Start here<br>Hide and flag noisy tags across a vault without editing notes

- 📦 **[obsidian-vault-collection](#-obsidian-vault-collection)** · 🟢 Stable<br>Answer-keyed test vaults and starter vaults for PKM methods and roles

- 📑 **[typora-plugin-outline-view](#-typora-plugin-outline-view)** · 🟡 Beta · 🚀 Start here<br>A synchronized outline in Typora's right dock

- ⭐ **[typora-plugin-favorite-folders-files](#-typora-plugin-favorite-folders-files)** · 🟡 Beta<br>Favorite folders and Markdown files one click away in Typora


### Desktop utilities

- 🔄 **[repo-sync-tool](#-repo-sync-tool)** · 🟡 Beta<br>A tray app that keeps cloned repos fresh without touching your work

- 📌 **[windows-explorer-powerpane](#-windows-explorer-powerpane)** · 🟢 Stable · 🚀 Start here<br>A fork of QuickPane, renamed Explorer PowerPane, that puts pinned folders inside every File Explorer window

- 🎧 **[audiobook-organizer](#-audiobook-organizer)** · 🟠 Pre-release<br>Scan an audiobook library and rehearse a tidy-up before anything moves


### Web and site tools

- 🎨 **[starlight-visual-customizer](#-starlight-visual-customizer)** · 🟡 Beta · 🚀 Start here<br>Design a Starlight docs theme visually, then export one CSS file

- 📖 **[repo-pages](#-repo-pages)** · 🟢 Stable<br>Publish any git repository as a static website where every file is readable


### 3D print models

- 🔌 **[3d-cable-box-parametric-openscad](#-3d-cable-box-parametric-openscad)** · 🟢 Stable · 🚀 Start here<br>A parametric cable box with bed slicing and snap-fit seams

- 📐 **[3d-printable-models](#-3d-printable-models)** · 🟠 Pre-release<br>Parametric ground stakes and a pool skimmer basket that you size in OpenSCAD's Customizer


### Tabletop games

- 🧭 **[ttrpg-five-foot-step](#-ttrpg-five-foot-step)** · 🟡 Beta · 🚀 Start here · 🆕 New<br>A battle map editor for game masters that lets you walk the map at eye level

- 🏰 **[ttrpg-living-maps](#-ttrpg-living-maps)** · 🟠 Pre-release · 🆕 New<br>An early project to turn a written brief into a 2D map and an explorable 3D scene from one editable place


### Design and visual reference

- 🖼 **[design-style-library](#-design-style-library)** · 🟠 Pre-release · 🚀 Start here · 🆕 New<br>Browse 213 illustrated design guides and a 6,030-term research index, then compare, mix, and export your own designs


### Messaging tools

- 📨 **[message-export-archive-for-slack](#-message-export-archive-for-slack)** · 🟡 Beta · 🚀 Start here · 🆕 New<br>Keep your own offline, readable copy of the Slack conversations you choose


---

## 🤖 Agent tooling

For people who work with Claude Code or Codex every day. New here? Start with [prisant-powertools](#-prisant-powertools).

### 🔧 [prisant-powertools](https://github.com/prisant-labs/prisant-powertools)

*🟡 Beta · 🚀 Start here · Claude Code and Codex*

![release](https://img.shields.io/github/v/release/prisant-labs/prisant-powertools?display_name=tag&style=flat-square) ![marketplace pin](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/prisant-labs/agent-plugins/main/.claude-plugin/marketplace.json&query=%24.plugins%5B1%5D.version&label=marketplace&prefix=v&color=blue&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/prisant-powertools?style=flat-square)

```
/plugin marketplace add prisant-labs/agent-plugins
/plugin install prisant-powertools@prisant-labs
```

Pick up tomorrow exactly where today's agent session stopped. These skills cover the work around the work. They close a session cleanly, turn raw thinking into a decision, and carry a feature from spec to a taggable release. The plugin was renamed from prisant-utilities to prisant-powertools; GitHub redirects the old links.

**What's inside:** eighteen skills, all prefixed `plab-`, for Claude Code and Codex.

- `plab-wrap-session` and `plab-continue-session`: a matched pair that writes a structured session log, then resumes from it
- `plab-strategy-brief` and `plab-guide`: turn a brain dump into a decision-ready analysis, or build a guide bundle (Markdown, an ADHD-formatted variant, a quick-reference HTML page, and a short PDF)
- `plab-ai-review`: runs a structured peer review of a document with a second model
- `plab-spec` and `plab-release-plan`: numbered, source-cited acceptance criteria, then a release plan that gates the tag (the release plan is manual invocation only)
- `plab-resolve-open-items`: walks through a session's open questions and decisions, and writes each answer back to its home document
- `plab-init-project`, `plab-audit`, `plab-current-status`, `plab-docs-plan`, `plab-docs-write`, and `plab-docs-refresh`: scaffold agent infrastructure into a repo, audit one into a five-file bundle with a ranked roadmap, write a dated status snapshot, and plan, write, and correct a repository's documentation (all manual invocation only)
- `plab-usage-audit`, `plab-project-pulse`, `plab-ship`, and `plab-org-profile-readme`: audit a week of your Claude Code usage, roll your repos into a weekly pulse, document, verify, and merge finished branches, or keep an organization's profile README current (all manual invocation only)

**Recent releases:**

- [v0.20.0](https://github.com/prisant-labs/prisant-powertools/releases/tag/v0.20.0) (Jan 2027): The documentation map that the docs skills read moves to `docs/internal/docs-map.md`, and a mistake in it is now reported instead of silently ignored. A new guide shows how to write, check, and move one.
- [v0.19.2](https://github.com/prisant-labs/prisant-powertools/releases/tag/v0.19.2) (Dec 2026): `plab-wrap-session` now starts only when you ask for it, and its instructions are shortened so they survive a long session. `plab-continue-session` resumes correctly after a branch is merged and deleted, and `plab-usage-audit` prices the current models.
- [v0.19.0](https://github.com/prisant-labs/prisant-powertools/releases/tag/v0.19.0) (Dec 2026): `plab-init-project` is rebuilt to ask its questions first, write finished files, and show every change to an existing file before making it. `plab-docs-refresh` now also catches a code block that never closes.

**Status:** actively released, with frequent point releases. The marketplace sometimes pins one release behind the latest.

---

### 📚 [nonfiction-studio](https://github.com/prisant-labs/nonfiction-studio)

*🟡 Beta · Claude Code*

![release](https://img.shields.io/github/v/release/prisant-labs/nonfiction-studio?display_name=tag&style=flat-square) ![marketplace pin](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/prisant-labs/agent-plugins/main/.claude-plugin/marketplace.json&query=%24.plugins%5B0%5D.version&label=marketplace&prefix=v&color=blue&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/nonfiction-studio?style=flat-square)

```
/plugin marketplace add prisant-labs/agent-plugins
/plugin install nonfiction-studio@prisant-labs
```

Write a non-fiction book with Claude without losing track of what is true. Specialist subagents draft, every factual claim is tied to a source or marked unverified, and a quality gate decides when a chapter is done.

**What's inside:** a Claude Code plugin with 19 skills, 11 subagents, and 9 command-line engines.

- An intake interview that captures your book's thesis, audience, and voice, with the voice measured from your own writing
- Research that builds an evidence ledger, and drafting that anchors every factual claim to it or tags it `[UNVERIFIED]`
- An adversarial fact-check pass, and a seven-check quality gate you can also run by hand
- Endnotes, a bibliography, and index candidates generated from the evidence ledger
- An AI-use disclosure log that records which agent wrote what
- Adopt a manuscript you already started, one element at a time, without ever changing a file you wrote

**Recent releases:**

- [v0.9.0](https://github.com/prisant-labs/nonfiction-studio/releases/tag/v0.9.0) (Dec 2026): A pre-publication checklist skill reports the AI-use disclosure, the permissions log, the sensitivity review, and the human final pass, and records a sign-off only after you say yes to it. An evidence entry can now note who set its risk.
- [v0.8.0](https://github.com/prisant-labs/nonfiction-studio/releases/tag/v0.8.0) (Dec 2026): You can mark how risky each claim is and let routine gaps warn instead of block, and keep a log of material that may need a rights holder's permission. Typed sign-offs mean only a final-pass sign-off makes a chapter final.
- [v0.7.0](https://github.com/prisant-labs/nonfiction-studio/releases/tag/v0.7.0) (Dec 2026): The plugin now measures who wrote each paragraph of your book, can track the promises your book makes to its reader, and can draw its records as pages you open in a browser.

**Status:** the core authoring workflow is complete and is tested end to end in the Claude Code CLI on Ubuntu and Windows. Cowork and claude.ai chat cannot install the plugin as shipped, because it keeps its command-line tools in a top-level `bin/` folder; moving them is an open decision. Needs Node 22.12 or later.

---

### 🚚 [agent-workspace-tools](https://github.com/prisant-labs/agent-workspace-tools)

*🟠 Pre-release · Windows*

![version on main](https://img.shields.io/badge/dynamic/toml?url=https://raw.githubusercontent.com/prisant-labs/agent-workspace-tools/main/Cargo.toml&query=%24.workspace.package.version&label=main&prefix=v&color=orange&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/agent-workspace-tools?style=flat-square)

```bash
git clone https://github.com/prisant-labs/agent-workspace-tools.git
cd agent-workspace-tools
cargo install --path crates/awt-cli
```

Move a project folder without orphaning its Claude Code history. Claude Code keys session state to a project's path, so a plain move loses it. `awt` plans the move, applies it, verifies it, and can roll it back. It is deterministic and offline, with no LLM and no network.

**What's inside:** a Rust CLI with `doctor`, `scan`, `plan`, `apply`, `verify`, `rollback`, `list`, `archive`, `associate`, and `repair`.

**Recent changes (unreleased):**

- [v1.0.0, unreleased](https://github.com/prisant-labs/agent-workspace-tools/blob/main/CHANGELOG.md#100---unreleased): A move carries a project's transcripts, history, and plugin state, and rolls back automatically if verification fails. New archive, associate, and repair commands preserve old history, fix a corrupted drive letter, and block symlinks or junctions from leaking outside content.
- [v0.1.0, never tagged](https://github.com/prisant-labs/agent-workspace-tools/blob/main/CHANGELOG.md#010---internal-milestone-not-tagged): `doctor` finds stale path references across your Claude Code install, and `scan` shows everything stored for one project. Both only read, and neither writes.

**Status:** in active development. v1.0 is feature-complete but not yet tagged, so for now you build it from source with Rust. Windows only.

---

### 🧩 [agent-plugins](https://github.com/prisant-labs/agent-plugins)

*🟢 Stable · Marketplace · Claude Code*

![plugins listed](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/prisant-labs/agent-plugins/main/.claude-plugin/marketplace.json&query=%24.plugins.length&label=plugins%20listed&color=blue&style=flat-square) ![last commit](https://img.shields.io/github/last-commit/prisant-labs/agent-plugins?style=flat-square)

```
/plugin marketplace add prisant-labs/agent-plugins
```

Add one marketplace, and every Prisant Labs plugin becomes a one-line install, including future ones.

**What's inside:** only the catalog. There's a single `marketplace.json`, and each plugin keeps its own repository, versions, and issues.

**Recent catalog changes:**

- [Jan 1, 2027](https://github.com/prisant-labs/agent-plugins/blob/main/CHANGELOG.md#2027-01-01): `prisant-powertools` is repinned to v0.20.0. The documentation map its docs skills read moves to `docs/internal/docs-map.md`, and a mistake in it is now reported instead of ignored.
- [Dec 27, 2026](https://github.com/prisant-labs/agent-plugins/blob/main/CHANGELOG.md#2026-12-27): `prisant-powertools` is repinned to v0.19.2. `plab-wrap-session` starts only when asked, `plab-continue-session` resumes after a branch is merged and deleted, and `plab-usage-audit` prices the current models.
- [Dec 25, 2026](https://github.com/prisant-labs/agent-plugins/blob/main/CHANGELOG.md#2026-12-25): `nonfiction-studio` is repinned to v0.9.1 and `prisant-powertools` to v0.19.1. Both drop their quality-tier badge as `agent-skills-toolkit` retires tiers, with no change to either plugin's skills or agents.

**Status:** live. Both listed plugins, prisant-powertools and nonfiction-studio, install now.

---

### 📊 [agent-resource-monitor](https://github.com/prisant-labs/agent-resource-monitor)

*🟡 Beta · 🆕 New · Windows*

![release](https://img.shields.io/github/v/release/prisant-labs/agent-resource-monitor?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/agent-resource-monitor?style=flat-square)

**[Try the demo](https://projects.prisantlabs.com/agent-resource-monitor/demo/)** in your browser, on an invented PC where nothing real is stopped. To run your own copy:

```powershell
git clone https://github.com/prisant-labs/agent-resource-monitor
cd agent-resource-monitor
python -m pip install psutil pywin32
python -m agent_resource_monitor collect
python -m agent_resource_monitor screen
```

See which AI coding agent session, helper process, or leftover is filling a Windows PC's memory, and stop just that one. Windows cannot tell dozens of identical `node.exe` and `claude.exe` processes apart.

**What's inside:**

- Each Claude session, Codex, browser, and other program as one row, with everything it started, and a row of its own for a leftover whose starting program has exited
- A Stop button beside nearly every row, with a second yes needed wherever work could be lost, and a never-stop list that protects the monitor, Windows' own programs, and programs of other users
- A recorder that samples memory, processor, and GPU every five minutes and keeps the peak and up to three causes of a slowdown
- A Windows notification when 85 percent of memory is committed
- A tray program that opens the page in your default or chosen browser, with switches for recording and for starting with Windows
- A row of its own for a browser a script controls, such as "Google Chrome, run by a script," so it does not count as yours

**Recent releases:**

- [v0.7.0](https://github.com/prisant-labs/agent-resource-monitor/releases/tag/v0.7.0) (Jan 2027): A new start page sorts everything by what a stop could cost, with ChatGPT and Codex totals in one place. Upgrading rewrites the history file, so back up `~/.agent-resource-monitor` first if you may want to roll back.
- [v0.6.0](https://github.com/prisant-labs/agent-resource-monitor/releases/tag/v0.6.0) (Dec 2026): The History tab now ranks which programs caused the worst slowdowns of the last day, week, or 90 days. A program an agent starts through Git Bash is now grouped under its session instead of appearing as a stray leftover.
- [v0.5.0](https://github.com/prisant-labs/agent-resource-monitor/releases/tag/v0.5.0) (Dec 2026): A safety review fixed ten stopping faults, including a leftover console window that could end every program inside it and a browser tab that could close without warning about unsaved work.

**Status:** a new, actively released tool. There is no installer yet; the tray program is built on your own PC. Windows only.

---

### 🎯 [agent-confidence-and-evidence](https://github.com/prisant-labs/agent-confidence-and-evidence)

*🟠 Pre-release · 🆕 New · Claude Code and Codex*

![last commit](https://img.shields.io/github/last-commit/prisant-labs/agent-confidence-and-evidence?style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/agent-confidence-and-evidence?style=flat-square)

```bash
git clone https://github.com/prisant-labs/agent-confidence-and-evidence.git
claude --plugin-dir "PATH"
```

See which claims in an AI's answer deserve a second look before you rely on them, and why. This plugin tells the agent to go back to the evidence, claim by claim, and report what it found and what is missing.

**What's inside:** three agent skills for Claude Code, tried once each in Codex.

- `check` rates the important claims in a file, a pasted text, or the agent's last answer, worst claim first
- `investigate` looks for evidence for and against one claim, or plans how to settle it with `--plan`
- `annotate` writes a copy of a Markdown document with a mark beside each rated claim and the evidence at the end
- Every status comes from the same fixed rules, covering Confirmed, Disproved, High, Medium, Low, Judgment, Source unavailable, and Check failed
- The web is on by default for checking claims; `--no-web` keeps the agent to your files and the conversation
- `--fresh` hands the rating to a new agent that has not seen the conversation, instead of letting the agent that wrote the text rate it too

**Recent changes (unreleased):**

- [Unreleased](https://github.com/prisant-labs/agent-confidence-and-evidence/blob/main/CHANGELOG.md#unreleased): The first version adds three skills, `check`, `investigate`, and `annotate`, that rate an agent's claims against the evidence. It also adds guides for a first check, daily use, and how the ratings are tested.

**Status:** an early, untested version. The three skills run, but nobody yet knows how often a rating is right, and a first small test is under way.

---

## 📝 Knowledge and writing tools

For Obsidian and Typora users. New here? Obsidian users can start with [obsidian-tag-visibility](#-obsidian-tag-visibility), and Typora users with [Outline View](#-typora-plugin-outline-view).

### 🔖 [obsidian-tag-visibility](https://github.com/prisant-labs/obsidian-tag-visibility)

*🟢 Stable · 🚀 Start here · Obsidian desktop and mobile*

![release](https://img.shields.io/github/v/release/prisant-labs/obsidian-tag-visibility?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/obsidian-tag-visibility?style=flat-square)

**Get it:** install the BRAT plugin, choose **Add Beta Plugin**, and enter `https://github.com/prisant-labs/obsidian-tag-visibility`.

Hide, flag, and surface noisy tags across your whole vault without modifying a single note.

**What's inside:**

- A dockable Tag Visibility panel that can open beside the tag pane
- Four scopes you switch on separately: tag pane, Notebook Navigator, Properties, and autocomplete
- Per-tag always-show and always-hide overrides
- Five built-in presets, plus custom regex, frequency, and list rules
- A panic command that turns everything off at once

**Recent releases:**

- [1.0.2](https://github.com/prisant-labs/obsidian-tag-visibility/releases/tag/1.0.2) (Jul 2026): Release files now carry GitHub attestations, so you can verify that a download was built from this repository. Numeric tags in frontmatter are now indexed like any other tag.
- [1.0.0](https://github.com/prisant-labs/obsidian-tag-visibility/releases/tag/1.0.0) (Jul 2026): The first stable release adds reviewed marks and an Unreviewed filter, so you can work down a large tag set like an inbox. Hiding is display-only, so Dataview, Tasks, and Bases still see every tag.

**Status:** v1.0 has shipped, with v1.1 and v1.2 planned. It isn't in Obsidian's plugin directory yet, so for now you install it with BRAT or manually. Works on desktop and on mobile.

---

### 📦 [obsidian-vault-collection](https://github.com/prisant-labs/obsidian-vault-collection)

*🟢 Stable · Obsidian 1.9.10 or later*

![release](https://img.shields.io/github/v/release/prisant-labs/obsidian-vault-collection?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/obsidian-vault-collection?style=flat-square)

**Get it:** download any vault as a zip from the [latest release](https://github.com/prisant-labs/obsidian-vault-collection/releases/latest), then open the unzipped folder as a vault in Obsidian.

Try a note-taking method before you commit to it, or test a plugin against a vault whose right answers are known in advance.

**What's inside:** twelve vaults in three families.

- **Testing vaults:** four deterministic vaults of 20, 200, 2,000, and 20,000 notes. Each has an answer key, so a plugin's output can be checked against known truth.
- **Method vaults:** hand-authored starters for PARA, Zettelkasten, Maps of Content, and GTD.
- **Role vaults:** starters for a student, a writer, a researcher, and a software developer.

**Recent releases:**

- [v1.0.0](https://github.com/prisant-labs/obsidian-vault-collection/releases/tag/v1.0.0) (Jul 2026): The vault layout and download paths are now stable under semantic versioning. Folder names gained a `-vaults` suffix, so update any older `degit` commands.
- [v0.3.0](https://github.com/prisant-labs/obsidian-vault-collection/releases/tag/v0.3.0) (Jul 2026): Four role starter vaults arrived, for a student, a writer, a researcher, and a software developer. Each includes a saved Bases view for a query that role runs.
- [v0.2.0](https://github.com/prisant-labs/obsidian-vault-collection/releases/tag/v0.2.0) (Jul 2026): Four method starter vaults arrived, for PARA, Zettelkasten, Maps of Content, and GTD. Each has a start-here note, worked examples, templates, and a cited source.

**Status:** stable since 1.0.0, and still adding vaults.

---

### 📑 [typora-plugin-outline-view](https://github.com/prisant-labs/typora-plugin-outline-view)

*🟡 Beta · 🚀 Start here · Typora on Windows and macOS*

![release](https://img.shields.io/github/v/release/prisant-labs/typora-plugin-outline-view?display_name=tag&style=flat-square) ![version on main](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/prisant-labs/typora-plugin-outline-view/main/src/manifest.json&query=%24.version&label=main&prefix=v&color=orange&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/typora-plugin-outline-view?style=flat-square)

**Get it:** in Community Plugin settings, open **Marketplace** and search for **Outline View**.

Keep the Files panel open and still navigate by heading. Outline View puts a synchronized heading outline in Typora's right dock.

**What's inside:**

- A live H1 to H6 outline with click navigation, which follows the heading you're on
- Heading-range selection by drag, click, or keyboard
- A choice of selector styles, plus styling for each heading level
- Commands to toggle, refresh, expand all, and collapse all

**Recent releases:**

- [0.4.2](https://github.com/prisant-labs/typora-plugin-outline-view/releases/tag/0.4.2) (Dec 2026): Settings now save without the "Allow Typora to run this shell command?" dialog on macOS. Settings are stored on your computer only, so they no longer travel with a synced `.typora` folder.
- [0.4.1](https://github.com/prisant-labs/typora-plugin-outline-view/releases/tag/0.4.1) (Oct 2026): Fixes a thick line on the left edge of the outline dock, most visible with Windows in dark mode and a light Typora theme.
- [0.4.0](https://github.com/prisant-labs/typora-plugin-outline-view/releases/tag/0.4.0) (Oct 2026): Outline View can now tell you when a newer version is available and update itself without leaving the outline, through a small update pill.

**Status:** listed in Typora's Community Plugin marketplace. Supports Windows and macOS, and needs Community Plugin 2.10.21 or later.

---

### ⭐ [typora-plugin-favorite-folders-files](https://github.com/prisant-labs/typora-plugin-favorite-folders-files)

*🟡 Beta · Typora on Windows and macOS*

![release](https://img.shields.io/github/v/release/prisant-labs/typora-plugin-favorite-folders-files?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/typora-plugin-favorite-folders-files?style=flat-square)

**Get it:** in Typora's **Plugin Marketplace**, search for **Favorites**, install it, and enable it under **Installed Plugins**.

Reach your favorite folders and Markdown files in one click. Favorites adds a Typora sidebar panel for them, alongside Typora's own Recent list.

**What's inside:**

- Favorites for any Markdown file or folder, organized into groups, with Undo when you remove one
- A live, read-only view of Typora's Recent list, split into Files and Folders tabs
- Tabbed or stacked layouts, custom, A to Z, or recently opened sorting, and search across names and paths
- Click to open, Ctrl+click for a new window, and reveal in Explorer or Finder
- Nothing on disk is ever moved, renamed, or deleted, and nothing is sent over the network

**Recent releases:**

- [0.5.2](https://github.com/prisant-labs/typora-plugin-favorite-folders-files/releases/tag/0.5.2) (Dec 2026): Returning to Typora on macOS no longer starts a second Browse listing for a folder that is still loading, which could raise a second **Run Command** prompt.
- [0.5.1](https://github.com/prisant-labs/typora-plugin-favorite-folders-files/releases/tag/0.5.1) (Dec 2026): Keeps names with `#`, `?`, or `%` whole when chosen on a Mac, and gives Browse up to a minute to list a folder there instead of ten seconds.
- [0.5.0](https://github.com/prisant-labs/typora-plugin-favorite-folders-files/releases/tag/0.5.0) (Nov 2026): You can create a new group while you add a Favorite, and move a Favorite to another group by dragging it.

**Status:** an early release. Windows is the development platform, where it has been installed and used, though its full native test checklist is still in progress. macOS is supported but less tested natively: Recent now works on both platforms, but Browse's macOS behavior is unconfirmed in Typora. Needs Community Plugin 2.10.21 or later.

---

## 💻 Desktop utilities

Local-first Windows desktop apps. New here? Start with [windows-explorer-powerpane](#-windows-explorer-powerpane).

### 🔄 [repo-sync-tool](https://github.com/prisant-labs/repo-sync-tool)

*🟡 Beta · Windows*

![release](https://img.shields.io/github/v/release/prisant-labs/repo-sync-tool?display_name=tag&include_prereleases&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/repo-sync-tool?style=flat-square)

**Get it:** download the Windows installer from the [Releases page](https://github.com/prisant-labs/repo-sync-tool/releases). Expect a SmartScreen warning, because the installer is unsigned.

Keep a whole library of cloned repos fresh without risking your work. RepoSync is a system tray app that updates a repo only when it can do so without losing anything. It is deliberately not a Git client.

**What's inside:**

- Add repos one at a time, or scan a parent folder for them
- Per-repo state: branch, dirty or clean, and how far ahead or behind the remote it is
- Scheduled checks, with quiet hours
- Updates that are either fetch-only or a fast-forward-only pull
- Repos that fail three times in a row are paused, not retried forever
- Colored labels, an activity log, and GitHub release and pull request counts

**Recent releases:**

- [v0.9.0](https://github.com/prisant-labs/repo-sync-tool/releases/tag/v0.9.0) (Jul 2026): The first release adds a tray menu that checks every repo at once, pauses all scheduled checks, and reopens recent repos. It also opens any repo's folder, terminal, editor, or GitHub page.

**Status:** public beta. The current build is a pre-release with an unsigned Windows installer. Windows is supported and used daily. macOS is experimental and unsupported.

---

### 📌 [windows-explorer-powerpane](https://github.com/prisant-labs/windows-explorer-powerpane)

*🟢 Stable · 🚀 Start here · Windows 10 and 11*

![release](https://img.shields.io/github/v/release/prisant-labs/windows-explorer-powerpane?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/windows-explorer-powerpane?style=flat-square)

**Get it:** download the per-user installer from the [Releases page](https://github.com/prisant-labs/windows-explorer-powerpane/releases). It needs no administrator rights. Expect a SmartScreen warning, because the files are not code-signed.

Keep your folders one click away inside File Explorer itself. This project began as a fork of [lso2/QuickPane](https://github.com/lso2/QuickPane) and was renamed Explorer PowerPane after becoming a separate product with its own releases, tests, and CI.

**What's inside:**

- A pane of pinned folder groups and tabs, embedded in each Explorer window, floating beside it, or docked to a screen edge
- Recent folders, drives, network shares, and WSL distros in the same pane
- Support for Open and Save dialogs, including a starting folder for each app
- Quick actions and custom commands, such as copying a path or opening a terminal, plus optional keyboard shortcuts for up to nine pinned folders
- From this fork: Windows 11 tab support, a redesigned Settings window, and an update notice
- Local storage only: groups are folders of shortcuts, settings are a JSON file, and no code is injected into Explorer

**Recent releases:**

- [v4.11.0](https://github.com/prisant-labs/windows-explorer-powerpane/releases/tag/v4.11.0) (Dec 2026): A Hide tab option removes a tab without deleting it, and Duplicate tab or group copies it with its settings. Reordering groups no longer expands collapsed groups below them or resets a multi-tab group to its first tab.
- [v4.10.2](https://github.com/prisant-labs/windows-explorer-powerpane/releases/tag/v4.10.2) (Dec 2026): PowerPane now reads a settings file that starts with a byte-order mark instead of resetting to defaults. An unreadable settings file is now kept as a backup, and one hung Explorer window no longer freezes every pane.
- [v4.10.1](https://github.com/prisant-labs/windows-explorer-powerpane/releases/tag/v4.10.1) (Dec 2026): Duplicating a profile or copying a group to another profile no longer drops groups and tabs stored in a cloud-synced folder. A restored snapshot's old groups now save before they go to the Recycle Bin.

**Status:** actively released. Recent changes were checked in Windows Sandbox and by unit tests, and a few issues stay open, such as importing Quick Access pins and an occasional busy cursor in Explorer. Each release carries checksums and a build provenance attestation.

---

### 🎧 [audiobook-organizer](https://github.com/prisant-labs/audiobook-organizer)

*🟠 Pre-release · Windows*

![last commit](https://img.shields.io/github/last-commit/prisant-labs/audiobook-organizer?style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/audiobook-organizer?style=flat-square)

```bash
git clone https://github.com/prisant-labs/audiobook-organizer.git
cd audiobook-organizer
pnpm install
pnpm tauri dev
```

See what is wrong with a messy audiobook library, and rehearse the tidy-up before anything moves. It works alongside Audiobookshelf rather than replacing it.

**What's inside:**

- A library scan that sorts items into tidy books, loose files, messy names, box sets, bundles, duplicates, and empty folders
- A dry-run plan you can review, rehearsed in memory before anything touches the disk
- A self-contained HTML report you can export and share

**Recent changes (unreleased):**

- [v0.6.0, unreleased](https://github.com/prisant-labs/audiobook-organizer/blob/main/CHANGELOG.md#060---unreleased): A Duplicates screen compares copies byte by byte and lets you resolve duplicates into real, undoable changes. It also finds copies when a book is split across many files.
- [v0.5.0, unreleased](https://github.com/prisant-labs/audiobook-organizer/blob/main/CHANGELOG.md#050---unreleased): The engine behind real changes arrived. It journals every change before acting, can undo a run fully or partly, and never deletes an audio file.
- [v0.4.0, unreleased](https://github.com/prisant-labs/audiobook-organizer/blob/main/CHANGELOG.md#040---unreleased): The app gained its main screens, including a library home with covers and a plan preview that explains each change. You approve, reject, or defer each group of changes.

**Status:** an alpha, not a finished tool. Scanning and rehearsing work today. Applying real changes isn't a complete loop yet. There are no releases or installers, so build it from source on Windows, following [RUNNING.md](https://github.com/prisant-labs/audiobook-organizer/blob/main/RUNNING.md) for the prerequisites.

---

## 🌐 Web and site tools

Tools for publishing on the web: a visual theme editor for Starlight documentation sites, and a static website for any git repository. New here? Start with [Starlight Visual Customizer](#-starlight-visual-customizer).

### 🎨 [starlight-visual-customizer](https://github.com/prisant-labs/starlight-visual-customizer)

*🟡 Beta · 🚀 Start here · Browser, no install*

![release](https://img.shields.io/github/v/release/prisant-labs/starlight-visual-customizer?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/starlight-visual-customizer?style=flat-square)

**Get it:** open [the studio](https://projects.prisantlabs.com/starlight-visual-customizer/studio/) in your browser. Nothing to install.

Give a [Starlight](https://starlight.astro.build/) documentation site its own look without hand-writing CSS. The studio previews every change on real Starlight pages, in both light and dark mode, and exports one stylesheet you add to your project.

**What's inside:**

- Nine presets covering typography, layout, and every major component, each one fully editable
- A live preview on real Starlight pages: a style guide, a long document, a landing page, and the 404 page
- Split view comparing light and dark mode side by side, with a WCAG contrast check
- An Inspect mode that opens the right controls for whatever element you click
- One-click export: copy a message for your coding agent, or download `theme.css` and the setup steps
- No account and no backend; your theme stays in your browser until you export or share it

**Recent releases:**

- [v0.1.1](https://github.com/prisant-labs/starlight-visual-customizer/releases/tag/v0.1.1) (Oct 2026): The preview now targets Starlight 0.42.6. Every export from v0.1.0 still applies; export again only to name the newer version.
- [v0.1.0](https://github.com/prisant-labs/starlight-visual-customizer/releases/tag/v0.1.0) (Oct 2026): The first release lets you design a Starlight theme on real pages and export it as one CSS file, with nine presets and a WCAG contrast check.

**Status:** a working beta built for Starlight 0.42.6; a later Starlight release could change markup some styles rely on. Tested across Chromium, Firefox, and WebKit, though Safari itself is untested. Needs Node 22 to run locally.

---

### 📖 [repo-pages](https://github.com/prisant-labs/repo-pages)

*🟢 Stable · GitHub Actions and GitHub Pages*

![release](https://img.shields.io/github/v/release/prisant-labs/repo-pages?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/repo-pages?style=flat-square)

**Get it:** try the [live demo](https://projects.prisantlabs.com/repo-pages/), then publish a repository with the [four commands in the README](https://github.com/prisant-labs/repo-pages#publish-in-four-commands) or its [coding-agent prompt](https://github.com/prisant-labs/repo-pages#publish-with-a-coding-agent).

Give any git repository a website without running a server or a frontend build. Every tracked file becomes readable, and the site rebuilds on every push.

**What's inside:**

- A GitHub Action that builds a repository with its full history and deploys it to GitHub Pages
- A single-file viewer for Markdown, HTML, CSV, JSON, YAML, code, images, and PDF, with keyboard and screen-reader support
- A folder tree, a repository map, and New, Updated, Authors, and History tabs built from your commits
- Search across file names, headings, and Markdown text, charts for CSV files, and Mermaid diagrams
- A generator that is one Python script, using only the standard library
- Checks that refuse a private repository unless you allow it, plus a list of what each run published
- Reader settings for theme, text size, row density, and tree sorting

**Recent releases:**

- [v1.7.2](https://github.com/prisant-labs/repo-pages/releases/tag/v1.7.2) (Dec 2026): Updates the bundled Markdown library and fixes a Firefox keyboard problem in the Settings panel. The action now stops with a clear message if it runs on a Python older than 3.10.
- [v1.7.1](https://github.com/prisant-labs/repo-pages/releases/tag/v1.7.1) (Dec 2026): Updates the bundled Markdown library, fixing twelve parsing edge cases and four other problems. No site needs any change to pick it up.
- [v1.7.0](https://github.com/prisant-labs/repo-pages/releases/tag/v1.7.0) (Dec 2026): Settings now docks beside the file panel on wide screens, with three tabs, a changed-setting indicator, and one-click Quick look presets. A rendered document can no longer disturb the sidebar's tabs or take over the footer.

**Status:** active, and the action, viewer, and generator all run the live demo. repo-pages publishes nearly every tracked file. A GitHub Pages site can be public even when its repository is private, so read the [FAQ](https://github.com/prisant-labs/repo-pages#-faq) before you deploy.

---

## 🧱 3D print models

Parametric models you can print as they are or reshape in OpenSCAD. New here? Start with the [cable box](#-3d-cable-box-parametric-openscad).

### 🔌 [3d-cable-box-parametric-openscad](https://github.com/prisant-labs/3d-cable-box-parametric-openscad)

*🟢 Stable · 🚀 Start here · OpenSCAD with BOSL2*

![release](https://img.shields.io/github/v/release/prisant-labs/3d-cable-box-parametric-openscad?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/3d-cable-box-parametric-openscad?style=flat-square)

**Get it:** download a preset STL from the [`library/` folder](https://github.com/prisant-labs/3d-cable-box-parametric-openscad/tree/main/library) or the [Releases page](https://github.com/prisant-labs/3d-cable-box-parametric-openscad/releases). You need nothing beyond your slicer.

Hide a desk's cable clutter in a box sized to your own setup. Print a preset as it is, or open it in OpenSCAD and shape it to your desk.

**What's inside:**

- Configurable openings on each wall, an optional wrap post, interior stabilizer fins, and floor cutouts
- Optional Gridfinity interfaces
- Rounded bottom edges, chamfered top edges, lid removal relief, and optional magnetic lid retention
- A slicing mode that splits the box to fit your print bed, then joins the pieces with tab or snap-fit seams
- Nine ready-made presets with STLs, and a validation suite covering 132 scenarios

**Recent releases:**

- [v2.0.0](https://github.com/prisant-labs/3d-cable-box-parametric-openscad/releases/tag/v2.0.0) (Nov 2026): The first stable v2 adds edge treatment, lid removal relief, magnetic lid retention, and a choice of plug or skirt lids. Several defaults changed, so the same settings can render different geometry than in v1.
- [v2.0.0-rc.6](https://github.com/prisant-labs/3d-cable-box-parametric-openscad/releases/tag/v2.0.0-rc.6) (Oct 2026, release candidate): The Gridfinity base now fits a standard baseplate with solid, support-free feet, and sliced seams interlock with a sawtooth joint so the halves stay level.
- [v2.0.0-rc.5](https://github.com/prisant-labs/3d-cable-box-parametric-openscad/releases/tag/v2.0.0-rc.5) (Oct 2026, release candidate): The lid now actually fits the box, fixing a fault present in every version back to v1.0.0, and sliced pieces sit flat on the bed instead of hanging on their floor clips.

**Status:** v2 is the stable release. Some of it has not been printed yet, including a Gridfinity base seated in a standard baseplate, the reworked lid top, and the sawtooth seams. To customize a box, you need OpenSCAD 2021.01 or later with the BOSL2 library, or the standalone bundle attached to each release.

---

### 📐 [3d-printable-models](https://github.com/prisant-labs/3d-printable-models)

*🟠 Pre-release · OpenSCAD 2021.01 or later*

![last commit](https://img.shields.io/github/last-commit/prisant-labs/3d-printable-models?style=flat-square) ![license](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey?style=flat-square)

**Get it:** open a model's `.scad` file from its folder in [`models/`](https://github.com/prisant-labs/3d-printable-models/tree/main/models) in OpenSCAD, set it up in the Customizer, and export your own STL.

Print a part sized to the thing it has to fit, instead of hunting for one that almost fits. Each model in this collection opens in OpenSCAD's Customizer, where every size and option is a setting.

**What's inside:**

- A ground stake that prints standing up and plugs into a square post or a round tube, such as the stem of a solar path light, with five presets
- A ground stake that prints lying on its side, so the spike's length runs along the layers, with three presets
- A replacement basket for an in-ground pool skimmer, with a detachable end so every part prints flat
- Three short fit tests for the skimmer basket, to check its fits before a whole basket prints
- A script for each model that renders it and measures the result

**Recent changes (unreleased):**

- [Horizontal ground stake v1, unreleased](https://github.com/prisant-labs/3d-printable-models/blob/main/models/ground-stake-print-horizontal/README.md#v1-unreleased): The first version prints lying on its side with no face past 40 degrees. Its solar path light preset has fitted a real pole.
- [Vertical ground stake v5, unreleased](https://github.com/prisant-labs/3d-printable-models/blob/main/models/ground-stake-print-vertical/README.md#v5-unreleased): A support-free mode leaves no face steeper than 45 degrees, so the stake prints standing up without supports. Five saved presets load automatically in OpenSCAD.
- [Pool skimmer basket v1.5, unreleased](https://github.com/prisant-labs/3d-printable-models/blob/main/models/pool-skimmer-basket/README.md#v15-unreleased): One dropdown picks the part to print, and three fit tests check the fits first. Renders run about twice as fast.

**Status:** no model has a tagged release yet, so you export your own STL from its `.scad` file. Both ground stakes have fitted a real part in a test print, and the skimmer basket's current version has not been printed. The vertical stake also needs the BOSL2 library; the other two need no libraries.

---

## 🎲 Tabletop games

Tools for game masters who run tabletop roleplaying games. New here? Start with [Five Foot Step](#-ttrpg-five-foot-step).

### 🧭 [ttrpg-five-foot-step](https://github.com/prisant-labs/ttrpg-five-foot-step)

*🟡 Beta · 🚀 Start here · 🆕 New · Desktop browser, no install*

![release](https://img.shields.io/github/v/release/prisant-labs/ttrpg-five-foot-step?display_name=tag&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/ttrpg-five-foot-step?style=flat-square) ![website](https://img.shields.io/website?url=https%3A%2F%2Fprojects.prisantlabs.com%2Fttrpg-five-foot-step%2F&label=site&style=flat-square)

**Get it:** open [the editor](https://projects.prisantlabs.com/ttrpg-five-foot-step/) in a desktop browser. Nothing to install.

Draw a battle map for your table, then walk through it at eye level to see what your players will see. All art is generated in code, and the editor makes no network requests.

**What's inside:**

- A 2D grid editor with tools for rooms, walls, doors, objects, prebuilt rooms, and set dressing in twelve themes
- A first-person walkthrough, where doors and stairs work as you move
- More than 40 settings, 25 floors, and more than 270 objects, including creature tokens
- More than 70 prebuilt rooms and scenes, a seeded layout generator, and 15 sample maps
- A Bird's-eye 3D view of the current map that you can orbit, cut away, or walk through
- Print a map at one inch a square across tiled pages, or show it full screen in TV mode to the same scale

**Recent releases:**

- [v0.11.0](https://github.com/prisant-labs/ttrpg-five-foot-step/releases/tag/v0.11.0) (Dec 2026): Bird's-eye gets a visual overhaul: surfaces now show edges and grain, and lights get a soft glow. Furniture no longer blocks the only way into a room on a new Dungeon map.
- [v0.10.1](https://github.com/prisant-labs/ttrpg-five-foot-step/releases/tag/v0.10.1) (Dec 2026): Walk and Bird's-eye work better on a phone, and cobbles, stone slabs, and wood planks show their pattern again in Bird's-eye. The website gained a history page that tells how Five Foot Step was built, release by release.
- [v0.10.0](https://github.com/prisant-labs/ttrpg-five-foot-step/releases/tag/v0.10.0) (Dec 2026): Any map can now be shared as a link, either a player copy that hides secrets or a full copy for another game master. Twelve dungeon shapes and four new object packs, sewer, desert ruins, deep cave, and winter, were added.

**Status:** an early beta that has not been play-tested at a real table. The source is now public, under the AGPL-3.0 license.

---

### 🏰 [ttrpg-living-maps](https://github.com/prisant-labs/ttrpg-living-maps)

*🟠 Pre-release · 🆕 New · Desktop browser, or Node.js to build it*

![last commit](https://img.shields.io/github/last-commit/prisant-labs/ttrpg-living-maps?style=flat-square)

**Get it:** try [Three Crossings](https://projects.prisantlabs.com/ttrpg-living-maps/labs/waves/crossings/) in a desktop browser, or clone the repository and run `npm ci && npm run check` to build it yourself.

Turn a written brief or a drawing into an illustrated 2D map and a 3D scene you can explore from one editable place, so moving a piece once moves it in both views.

**What's inside:**

- `engine/`: shared geography, generation, 2D and 3D rendering, and animation
- `studio/`: visual editing and preview
- `plugins/`: separate Claude Code and Codex integrations, still planned
- `assets/` and `examples/`: reusable art and small public examples, including an original crossing example
- `experiments/` and `benchmarks/`: visual studies and repeatable measurements
- `tests/` and `docs/ARCHITECTURE.md`: automated checks and the project's architecture and boundaries

**Recent changes (unreleased):**

- [Unreleased](https://github.com/prisant-labs/ttrpg-living-maps/blob/main/CHANGELOG.md#unreleased): Three Crossings, the first playable editor built on the shared engine, generates three settlement types from a seed and lets you edit two landmarks per town in a synced 2D map and 3D walk. The Quench Cut and Riverlands studies add weathered materials, working lifts, and an editable roof and courtyard.

**Status:** an early project with a first playable editor, Three Crossings, built on the shared engine. Input from sketches or written briefs, and installable Claude Code and Codex plugins, are still future work.

---

## 🗃 Design and visual reference

A browser-based library of illustrated design guides and museum-backed visual references. New here? Start with [design-style-library](#-design-style-library).

### 🖼 [design-style-library](https://github.com/prisant-labs/design-style-library)

*🟠 Pre-release · 🚀 Start here · 🆕 New · Browser, no install*

![last commit](https://img.shields.io/github/last-commit/prisant-labs/design-style-library?style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/design-style-library?style=flat-square)

**Get it:** open [the library](https://projects.prisantlabs.com/design-style-library/) in your browser, or download the offline ZIP from its GitHub page. Nothing to install.

Find a design direction for your own content, starting from a feeling, a picture, or a museum object. That beats guessing at a style from scratch.

**What's inside:**

- 213 illustrated style guides, including 60 close studies of museum objects and 69 original vector illustrations
- Explore, Directory, Moodboard, and Catalog views that filter, search, and compare the same 601 open-access works
- Interfaces, which compares up to seventeen real design systems, such as Linear, Notion, Stripe, Vercel Geist, Slack, and Figma, side by side or offline
- Mixer, which assigns typography, material, structure, and a palette, then exports CSS, a Markdown brief, JSON, or a working HTML prototype
- Four short hands-on projects covering a poster, a room, a bottle, and a painting
- A 6,030-term research index that links guides to specific museum works

**Recent changes (unreleased):**

- [Unreleased](https://github.com/prisant-labs/design-style-library/blob/main/CHANGELOG.md#unreleased): Interfaces now compares up to seventeen real design systems side by side, such as Linear, Notion, Stripe, and Figma. Recent polish keeps keyboard focus on the visible filters and keeps the navigation underline aligned with its label.

**Status:** an early, actively updated library with no tagged release yet, so use the hosted version or download the offline ZIP.

---

## 💬 Messaging tools

Tools for keeping your own, readable copy of conversations you are part of. New here? Start with [message-export-archive-for-slack](#-message-export-archive-for-slack).

### 📨 [message-export-archive-for-slack](https://github.com/prisant-labs/message-export-archive-for-slack)

*🟡 Beta · 🚀 Start here · 🆕 New · Chrome or another Chromium browser, and Python 3*

![release](https://img.shields.io/github/v/release/prisant-labs/message-export-archive-for-slack?display_name=tag&include_prereleases&style=flat-square) ![license](https://img.shields.io/github/license/prisant-labs/message-export-archive-for-slack?style=flat-square)

**Get it:** download the extension from its GitHub page, load it unpacked in Chrome, and install Python 3 to merge and read your exports.

Keep your own offline, readable copy of the Slack conversations you choose, without Slack's own export tools or a token to create.

**What's inside:**

- A capture panel for `app.slack.com` that saves a channel, DM, group DM, or thread, with thread replies and an attachments zip
- `merge.py`, which folds every capture into one archive, with a local merge page and, on macOS, automatic merging
- `archive/viewer.html`, an offline, chat-style reader with threads, emoji, file cards, and activity charts
- Share options from the viewer: a copy to paste, Markdown, PDF, a web page, CSV, or JSON
- Two files written for AI assistants on every merge: the whole archive and the last 30 days, in Markdown
- A mock Slack server and a fictional test workspace, so you can try the tool before pointing it at a real one

**Recent releases:**

- [v1.8.0](https://github.com/prisant-labs/message-export-archive-for-slack/releases/tag/v1.8.0) (Dec 2026, pre-release): Sharing from the viewer now works, app messages and link previews are shown, and a damaged archive can repair itself.
- [v1.7.0](https://github.com/prisant-labs/message-export-archive-for-slack/releases/tag/v1.7.0) (Dec 2026, pre-release): The panel now asks permission before its first use, and needs no standing access to Slack between sessions. It also keeps itself out of reach of the page's own code.

**Status:** a pre-release tested only against a fake Slack; earlier versions were tried on one real workspace, for part of what the tool does. Not affiliated with or endorsed by Slack.

---

Each project carries its own license: MIT for most, Apache-2.0 for obsidian-tag-visibility, and CC0 for the vault content in obsidian-vault-collection, whose code is MIT. The models in 3d-printable-models are CC BY-NC 4.0, and its shared scripts are MIT. Five Foot Step is AGPL-3.0. Living Maps has no license yet, so all rights are reserved. Design Style Library's own code is MIT. Its museum and Getty source material is CC0, and its bundled fonts keep their own SIL Open Font Licenses. Issues and pull requests are welcome in each project's own repository.

<div align="center">

Built and maintained by **Jonathan Prisant**, a product leader in church technology who gets unreasonably excited about solving problems, serving people, and designing elegant systems.

[@jprisant](https://github.com/jprisant) · Sibling org: [Product on Purpose](https://github.com/product-on-purpose), open-source tools for product managers and the AI agents working alongside them

</div>

<div align="right"><a href="#readme-top">Back to top ↑</a></div>
