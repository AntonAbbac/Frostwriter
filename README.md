<h1 align="center">
  <img src="./.github/assets/Frostwriter.png" width="500px" />
<br><br>
Frostwriter
<br>
<img src="./.github/assets/Pallet.png" width="500px" />
</h1>

<div align="center">

<br>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

<br>

<h3>
<em>“When you depict sad or unlucky people and want to touch the reader's heart,<br>
try to be colder — it gives their grief as it were a background,<br>
against which it stands out in greater relief.”</em>
</h3>

**— ANTON CHEKHOV**

<br>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

<br><br>

<a href="https://obsidian.md" target="_blank">
<img src="https://img.shields.io/badge/Obsidian-%23483699.svg?style=for-the-badge&logo=obsidian&logoColor=white" />
</a>
<a href="https://github.com/AntonAbbac/Frostwriter/releases">
<img src="https://img.shields.io/github/v/release/AntonAbbac/Frostwriter?style=for-the-badge&color=5B7C99" />
</a>
<a href="https://github.com/AntonAbbac/Frostwriter/blob/main/LICENSE">
<img src="https://img.shields.io/badge/License-MIT-98971A?style=for-the-badge"/>
</a>

</div>

<p align="center">
<img src="./.github/assets/Vaultshot.png" />
</p>

<p align="center">
Screenshot from 2026-10-19
</p>

Frostwriter is the Obsidian vault I actually use, cleaned up enough to hand to someone else.

I wanted one place to write long things, keep a journal, jot down ideas and track what I'm working on, without spending half the day deciding where a note should go. This is what that turned into.

It's built around a few habits:

- Long-form writing: manuscripts and anything that needs more than one sitting
- Journaling: a daily, weekly and quarterly note that take a couple of minutes each
- Atomic notes for ideas you want to keep and connect later
- Plans and decisions, so "what am I doing" and "why did I choose that" don't live only in your head
- Reading: books and references live in the vault too, with an ebook reader built in

If you already know Obsidian you'll feel at home quickly. If you don't, it's still a decent place to learn, just expect to poke around a bit.

## Layout

The vault itself lives in the `Vault/` folder of this repo. Inside, numbered folders so they sort in a sensible order:

| Folder               | Contents                                                    |
| -------------------- | ----------------------------------------------------------- |
| `00 System`          | Templates, bases, dashboards, attachments and archives      |
| `10 Brain`           | `Atomic`, `Ideas`, `Research`, `References` and `Books`     |
| `20 Routine & Tasks` | Work logs and day-to-day stuff                              |
| `30 Projects`        | Plans and projects                                          |
| `40 Writing`         | The actual writing, plus the sources you lean on            |
| `50 AI`              | Agent and prompt files                                      |
| `60 Life & People`   | `Periodic` (daily/weekly/quarterly notes), events, `People` |
| `70 Finance`         | Money stuff                                                 |
| `Word-Smith`         | Folder for the Word-Smith plugin                            |

### What's in `00 System`

- **Templates** (11): Atomic, Daily, Decision, Event, Plan, Profile, Quarterly, Reference, Research, Weekly and Work notes.
- **Bases** (8): Atomic, Inbox, Profiles, Projects, Recents, Research, Review and Surveillance. These power the dashboards.
- **Dashboards** (2): Main Dashboard and Intelligence Dashboard.

Most notes are created from templates through QuickAdd, so you rarely have to make a file by hand.

## Theme

The vault uses a custom theme, `unsent-letters`, plus a small `multi-column` CSS snippet that the dashboards rely on. The accent colour is `#8A5CF5`. Both are in `Vault/.obsidian`, so there's nothing to install.

## Plugins

### Core

Only the ones I leave on: Quick switcher, Backlinks, Outgoing links, Command palette, Editor status, Outline, Word count, Workspaces and Bases.

### Community

| Plugin              | Used for                                                                              | Repo                                                                                                |
| ------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| QuickAdd            | Notes from templates and quick capture. This is what holds the workflow together.     | [chhoumann/quickadd](https://github.com/chhoumann/quickadd)                                         |
| Workspaces Plus     | Switching layouts, pairs with the core Workspaces plugin                              | [nothingislost/obsidian-workspaces-plus](https://github.com/nothingislost/obsidian-workspaces-plus) |
| Notebook Navigator  | A nicer file browser                                                                  | [johansan/notebook-navigator](https://github.com/johansan/notebook-navigator)                       |
| Commander           | Custom commands in toolbars and menus                                                 | [phibr0/obsidian-commander](https://github.com/phibr0/obsidian-commander)                           |
| StoryLine           | Planning and organizing long-form projects                                            | [pixerojan/obsidian-storyline](https://github.com/pixerojan/obsidian-storyline)                     |
| Word-Smith          | Writing modes (zen, typewriter), word goals, export                                   | [Obsidian directory](https://community.obsidian.md/plugins/word-smith)                              |
| LanguageTool        | Grammar and spelling checks                                                           | [Clemens-E/obsidian-languagetool-plugin](https://github.com/Clemens-E/obsidian-languagetool-plugin) |
| Linter              | Keeps formatting and frontmatter consistent                                           | [platers/obsidian-linter](https://github.com/platers/obsidian-linter)                               |
| BeautyTasks         | Tasks that don't look like a spreadsheet                                              | [avnibilgin/BeautyTasks](https://github.com/avnibilgin/BeautyTasks)                                 |
| Pretty Properties   | Side images, banners, colored list properties, hiding specific properties             | [anareaty/pretty-properties](https://github.com/anareaty/pretty-properties)                         |
| Book Reader         | Reading EPUB, FB2 and PDF books inside the vault, with highlights, notes and progress | [eltonlabs.org](https://eltonlabs.org/en/book-reader)                                               |
| Advanced Note Mover | Moving notes into folders automatically with rules (tags, properties, dates...)       | by bueckerlars, in the Obsidian directory                                                           |
| Style Manager       | Theme and CSS snippet tweaks from a settings pane                                     | [emarpiee/obsidian-style-manager](https://github.com/emarpiee/obsidian-style-manager)               |
| Penny Wallet        | Expenses and income in plain Markdown                                                 | [twrusstw/penny-wallet](https://github.com/twrusstw/penny-wallet)                                   |
| Smart Second Brain  | Chatting with your notes. Optional, needs Ollama or an OpenAI key.                    | [your-papa/obsidian-Smart2Brain](https://github.com/your-papa/obsidian-Smart2Brain)                 |

Privacy: LanguageTool sends your text to its server by default, so point it at a self-hosted one if that bothers you. Smart Second Brain only stays on your machine if you run it with Ollama.

## Install

You need [Obsidian](https://obsidian.md/download). Git is optional.

**Without Git:** grab the latest `Frostwriter-vX.Y.Z.zip` from [Releases](https://github.com/AntonAbbac/Frostwriter/releases), unzip it and open the result as a vault in Obsidian. The zip is just the contents of `Vault/`.

**With Git** (to get updates with `git pull`):

```bash
git clone https://github.com/AntonAbbac/Frostwriter.git
```

Then in Obsidian choose "Open folder as vault" and pick the **`Vault`** folder inside the clone, not the repo root.

Either way, go to Settings → Community plugins, turn off Restricted mode, enable the plugins you want and reload.

A few things to know:

- Plugin settings stored in `data.json` are not tracked by the repo, so your own settings stay yours and `git pull` won't overwrite them. It also means you may need to set up some plugins yourself. QuickAdd's commands are the main one: point your template folder at `00 System/Templates` and add a command per template.
- If the QuickAdd menus are empty, that template folder setting is the first thing to check.
- If you've edited files I've also changed, Git will make you sort that out before pulling.

Before you start, skim the docs inside the vault. The home note links to all of them and explains how the pieces fit together.

> [!NOTE]
> This is my personal setup, not a polished product. Change whatever doesn't fit you, and look over the settings before you rely on any of it.

## Versions

Releases are automated with [release-please](https://github.com/googleapis/release-please) from conventional commits. The history is in [CHANGELOG.md](./CHANGELOG.md), and every release has a clean vault zip attached.

## License

MIT. See [LICENSE](./LICENSE).
