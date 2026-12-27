# GIMP Agent Skill

![GIMP agent skill: Layers + Selections, Colors + Filters, Script-Fu + Python-Fu](.github/readme-banner.svg)

Gives Claude Code, Codex and other coding agents GIMP 3.2 references for image editing and automation: layers, selections, masks, paths, colors and filters, plus Script-Fu, Python-Fu and the Procedural Database (PDB), so they can find the right menu, tool or procedure name before they explain an edit or write a plug-in.

**Status: early draft.** The reference pages and one JPEG conversion script are in place; assets, more scripts and evaluations will be added over time.

## Install

### Quick install

This needs [Node.js](https://nodejs.org/en/download) 22.20 or newer and [Git](https://git-scm.com/downloads), and uses the open source [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add LevyBytes/AI-SKILL-gimp
```

It asks which of your agents should get the skill, and whether to install it for the current project or your whole account. The CLI sends anonymous usage data to [skills.sh](https://www.skills.sh/), such as the repository, the skill and the agents you chose, and asks it for the skill's security audit results. Setting `DISABLE_TELEMETRY=1` turns off both.

### One copy for every agent

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\gimp` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-gimp --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `gimp`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-gimp "$env:DEVSKILLS\gimp"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill gimp --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\gimp" -Target "$env:DEVSKILLS\gimp"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\gimp" -Target "$env:DEVSKILLS\gimp"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/gimp` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-gimp --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `gimp`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-gimp "$DEVSKILLS/gimp"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill gimp --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/gimp" ~/.claude/skills/gimp
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/gimp" ~/.agents/skills/gimp
```

</details>

## Supported agents

This is a standard [Agent Skills](https://agentskills.io/) folder. The shared copy above is linked into both folders in this table, so every agent listed can find it.

| Agent | Loads the skill from | Name for `npx skills add --agent` |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` | `claude-code` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` | `codex` |
| [Google Antigravity](https://antigravity.google/docs/skills) app and CLI | `~/.agents/skills` | `antigravity-cli` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` | `github-copilot` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` | `cursor` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` | `pi` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` | none of its own; installing for `codex` fills the folder it reads |

The standalone Antigravity IDE is not in the table, because the shared copy does not reach it: it loads skills for your whole account from `~/.gemini/config/skills`. To install it there, add `--agent antigravity --global` to the quick install command.

The skill is used with Claude Code and Codex. For the other agents, the folder comes from each agent's own documentation, and the skill has not been tried in them yet.

## Use

Ask your agent about GIMP as usual; it loads the skill when a task matches. You can also call it by name with `/gimp` in Claude Code or `$gimp` in Codex.

- "How do I apply explicit curves to a drawable with `gimp-drawable-curves-explicit`?"
- "How is a Python 3 plug-in registered with `Gimp.PlugIn` in GIMP 3?"
- "When should I use `script-fu-register-filter` instead of the classic `script-fu-register`?"
- "How do I run a Script-Fu command headless with `gimp-console-3.2`?"

## What's inside

Seventeen reference pages and one script.

| Area | Pages | Covers |
| --- | ---: | --- |
| Editing: [interface](references/interface-and-workflow.md), [tools](references/tools-overview.md), [layers and modes](references/layers-and-modes.md), [selections](references/selections.md), [masks and channels](references/masks-and-channels.md), [paths](references/paths.md), [colors](references/colors-and-adjustments.md), [filters](references/filters.md), [file formats](references/file-formats-and-export.md) | 9 | Windows and docks, tool shortcuts, layer groups and blend modes, selections, layer masks and Quick Mask, Bézier paths and SVG, levels, curves and ICC profiles, filter categories, XCF, PNG and JPEG export |
| Scripting: [overview](references/scripting-overview.md), [PDB reference](references/pdb-reference.md), [Script-Fu](references/script-fu.md), [Python-Fu](references/python-fu.md) | 4 | Choosing a language, installing plug-ins, consoles, headless batch runs, PDB names and types, Scheme registration, Python 3 plug-ins with GObject Introspection |
| PDB recipes: [images and layers](references/pdb-recipes-images-layers.md), [selections and paths](references/pdb-recipes-selections-paths.md), [colors and filters](references/pdb-recipes-color-filters.md), [file I/O and batch](references/pdb-recipes-io-batch.md) | 4 | Procedure calls for creating, resizing and flattening, selections and paths, tone and color adjustments, saving, exporting and batch processing |

| Script | What it does |
| --- | --- |
| [`scripts/convert_to_jpeg.py`](scripts/convert_to_jpeg.py) | Converts one image to a new JPEG through a headless GIMP 3.2: flattens onto white, never modifies the source and refuses an existing destination. Needs GIMP 3.2 with `gimp-console-3.2` and Python 3.8 or later to launch it. |

Match examples to the installed GIMP version and its procedures. Running an edit or a script needs a GIMP installation or a separately configured integration such as an MCP server; the skill does not bundle one.

## When agents load this skill

Use for GIMP 3.2 raster editing and generation; layers, blend modes, masks, channels, selections and Bezier paths; tools, filters, colors, levels, curves and ICC profiles; XCF, PNG and JPEG import/export; or Script-Fu, Python-Fu, Script-Fu Console and PDB automation, including GIMP MCP and headless/batch runs. Also use for .xcf files, gimp-* procedures, script-fu-register, gi.repository.Gimp and GObject-Introspection plug-ins without an explicit GIMP mention.

## The work behind the references

Manual and scripting material is reorganized around editing tasks and API use. Separate recipe references keep image/layer operations, selections, color processing and batch file handling together without burying their prerequisites in a single long document.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a PDB procedure name that changed in a GIMP release and the GIMP documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://docs.gimp.org/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
