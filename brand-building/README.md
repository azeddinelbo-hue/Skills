# Brand Building Plugin — v1.0.0

A skills-only portable Agent Plugins package for ChatGPT and Codex, with reusable Agent Skills for Claude Code, Cursor, Gemini CLI and other compatible agents. English skill instructions, with output language matched to user requests. No external server, credentials, hooks or computer access required by the package itself.

## Installation

Choose **one installation method per agent and scope** to avoid duplicate skill names. This package contains 24 portable Agent Skills with their reference files; the individual skills do not require an MCP server, additional API credentials, or an executable installer. Your chosen agent must already be installed, signed in where required, and support skills. Review the source before installing it.

### Option A — Multi-agent terminal installer (recommended)

Requires Git and Node.js/npm (`npx`). Run these commands from your intended project directory (or use a separate download directory for a global install). The third-party [skills CLI](https://github.com/vercel-labs/skills) supports multiple agents. Clone only once:

```sh
git clone https://github.com/azeddinelbo-hue/Skills.git brand-building-source
```

Preview the 24 skills:

```sh
npx skills add ./brand-building-source/brand-building/skills --list
```

Install all 24 for the current project, interactively selecting your agent(s):

```sh
npx skills add ./brand-building-source/brand-building/skills
```

Select all 24 in the skill picker, and select your desired agents. For an explicit global installation, choose the command for your agent:

```sh
# Codex
npx skills add ./brand-building-source/brand-building/skills --skill "*" -a codex -g

# Claude Code
npx skills add ./brand-building-source/brand-building/skills --skill "*" -a claude-code -g

# Cursor
npx skills add ./brand-building-source/brand-building/skills --skill "*" -a cursor -g

# Gemini CLI
npx skills add ./brand-building-source/brand-building/skills --skill "*" -a gemini-cli -g
```

Remove `-g` for project scope. Choose one or more agents when prompted, review the destination and approve the installation. These commands target the branding skill directory, not the repository root, so unrelated repository skills are excluded. To install a single skill directly from GitHub without cloning the full repository:

```sh
npx skills add https://github.com/azeddinelbo-hue/Skills/tree/main/brand-building/skills/brand-positioning -a codex
```

Replace `codex` with another supported agent and the last URL segment with the skill name. Use `npx skills --help` for current flags and `npx skills list` (or `npx skills list -g` for global skills) to inspect installations. If the installer offers copy vs symlink, select copy for a self-contained installation or keep the linked source directory available.

### Option B — Manual installation (no Node.js needed)

Download the repository using GitHub's [Code → Download ZIP](https://github.com/azeddinelbo-hue/Skills) button, extract it, and locate `brand-building/skills/`. Copy all 24 individual skill folders, including their `references/` subfolders, into the destination for your agent. To install just one skill, copy only its entire folder. Do not copy only SKILL.md, the outer plugin directory, or unrelated repository skills.

| Agent | Personal (all projects) | Project (current repository) |
|---|---|---|
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |

On Windows, `~` corresponds to your user home folder (`$HOME` in PowerShell). Enable display of hidden folders if needed. The final layout should be, for example, `.agents/skills/brand-project/SKILL.md` with its references next to it, not `.agents/skills/brand-building/skills/brand-project/SKILL.md`.

#### macOS / Linux / Git Bash

After cloning as in Option A, run from the directory containing `brand-building-source`. Choose one destination. The following example skips existing same-name folders rather than overwriting customized skills:

```bash
dest="$HOME/.agents/skills"       # Codex global
# dest="$HOME/.claude/skills"     # Claude Code global
# dest="$HOME/.gemini/skills"     # Gemini CLI global
# dest="./.agents/skills"        # Codex project (run from project root)
# dest="./.claude/skills"         # Claude Code project
# dest="./.gemini/skills"         # Gemini CLI project
mkdir -p "$dest"
for skill in ./brand-building-source/brand-building/skills/*/; do
  name=$(basename "$skill")
  if [ -e "$dest/$name" ] || [ -L "$dest/$name" ]; then
    printf 'Skipped existing skill: %s\n' "$name"
  else
    cp -R "$skill" "$dest/$name"
  fi
done
```

#### Windows PowerShell

After cloning as in Option A, run from the directory containing `brand-building-source`. Choose one destination:

```powershell
$dest = Join-Path $HOME ".agents/skills"       # Codex global
# $dest = Join-Path $HOME ".claude/skills"    # Claude Code global
# $dest = Join-Path $HOME ".gemini/skills"    # Gemini CLI global
# $dest = ".agents/skills"                   # Codex project
# $dest = ".claude/skills"                   # Claude Code project
# $dest = ".gemini/skills"                   # Gemini CLI project
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Get-ChildItem "./brand-building-source/brand-building/skills" -Directory | ForEach-Object {
    $target = Join-Path $dest $_.Name
    if (Test-Path -LiteralPath $target) {
        Write-Host "Skipped existing skill: $($_.Name)"
    } else {
        Copy-Item -LiteralPath $_.FullName -Destination $target -Recurse
    }
}
```

For project scope, run from the project root. Inspect any skipped folders before updating them. Open a new agent session after copying.

### Option C — Codex native plugin (desktop / local marketplace)

The root `plugin.json` is a portable Agent Plugins manifest. This repository does not currently publish a native marketplace catalog, so the following method creates a **local catalog in your own checkout**.

1. Clone the repository as in Option A.
2. Create `brand-building-source/.agents/plugins/marketplace.json` (if a catalog already exists, merge the entry instead of replacing it).
3. Add the following JSON. The path is relative to the marketplace root (the checkout root), not to the JSON file:

```json
{
  "name": "branding-local",
  "interface": {
    "displayName": "Branding Skills"
  },
  "plugins": [
    {
      "name": "brand-building",
      "source": {
        "source": "local",
        "path": "./brand-building"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
```

4. With a current Codex CLI installed, run from the directory containing the checkout:

```sh
codex plugin marketplace add ./brand-building-source
codex plugin marketplace list
```

5. Restart the ChatGPT desktop app, open the Plugins Directory, select **Branding Skills**, and install/enable **brand-building**. Start a new Codex session and look for the plugin's skills. Keep the local checkout available. If your client does not support custom marketplaces, use Options A or B instead.

In a compatible Codex CLI session, use `/plugins` to browse the available catalog and manage installation where supported. The marketplace command registers a catalog; it is not itself a plugin installation. The plugin is not listed in the universal public directory merely because its files are public on GitHub.

See [OpenAI's plugin packaging and marketplace documentation](https://developers.openai.com/plugins/build/plugins) and [manual skill locations](https://developers.openai.com/api/reference/cli).

### Option D — Claude Code native plugin (single session)

After cloning, run from the directory containing the checkout:

```sh
claude --plugin-dir ./brand-building-source/brand-building
```

Claude Code supports loading a local plugin's `skills/` directory without a separate Claude manifest and derives the name from the directory. Inside that session, invoke:

```text
/brand-building:brand-project
/brand-building:brand-positioning
```

The flag loads the plugin for this session only. For persistent standalone skills, prefer Options A or B and then use `/brand-project` or `/brand-positioning` in Claude Code. Use a current Claude Code version and check `/plugin` for loading errors. Do not combine the standalone and plugin installations unless you deliberately want both versions.

For Claude cloud sessions or Cowork, local home-directory skills are not automatically carried into the cloud environment. Use account-enabled skills where supported, or commit the complete folders under the target project's `.claude/skills/` for supported repository-based cloud sessions.

See [Claude Code skills](https://code.claude.com/docs/en/skills) and [local plugin loading](https://code.claude.com/docs/en/plugins/create).

### Option E — Other agents or custom runtimes

- **Cursor:** use Option A with `-a cursor`, restart/reopen the project, and request `brand-project` or a specialist skill. See [Cursor skills documentation](https://cursor.com/docs/skills).
- **Gemini CLI:** use Option A with `-a gemini-cli` or Option B. Start `gemini`, check available skills with `/skills list`, and ask for a specific brand skill. Approve activation when prompted. See [Gemini CLI skills](https://geminicli.com/docs/cli/skills/).
- **Other Agent Skills-compatible agents:** inspect supported agent identifiers with `npx skills add --help`, or copy full skill folders to the agent's documented skill directory. Follow the [Agent Skills specification](https://agentskills.io/specification) and the host's own installation/discovery rules. The universal skill format does not guarantee that every agent supports native plugin packaging.
- **Cloud/custom agent without a skill installer:** upload or mount the skill directories into the agent's permitted runtime filesystem and configure its skill discovery mechanism. If it has no discovery mechanism, provide the selected SKILL.md and referenced files as task context. This is manual guidance, not native installation.

### Verify the installation

Start a new session. For Codex, run `codex` and try `$brand-project` (or select it from the skill picker). For Claude Code standalone skills, run `claude` and use `/brand-project`; for native plugin mode use `/brand-building:brand-project`. For other agents, explicitly ask the agent to use the skill by name.

Try this smoke-test prompt:

> Use brand-positioning for a small coffee brand with an incomplete brief. Produce a provisional positioning framework, identify the decisive evidence gaps, and do not invent research or begin visual identity design.

A successful smoke test uses the requested skill's workflow, labels assumptions, and returns the intended deliverable without jumping into unrelated stages. Check that `brand-project` can access its bundled workflow and project-state templates. If not, inspect the installation path, nested folders, references, host version and skill discovery settings.

### Update or uninstall

For a Git clone, run `git -C brand-building-source pull --ff-only` from the original download directory, review changes, and reinstall/re-copy only the intended skill folders. For native local plugins, refresh/restart the host and verify its installed version. For CLI-managed installations, use `npx skills list` and `npx skills --help` to select the applicable update or remove operation; local-path installs may need to be reinstalled from the updated checkout. For manual removal, delete only the corresponding `brand-*` folders you installed after confirming their names; retain unrelated skills and back up local customizations. Do not remove the entire skills directory.

These installation routes are based on the linked vendor documentation. They have not been executed or smoke-tested on your machine or in each target agent. Review the output and compatibility of your installed version.

## Usage
- Full project: invoke `brand-project` with the brief and constraints.
- Complete phase: invoke `brand-strategy`, `brand-development` or `brand-rollout`.
- Independent task: invoke the relevant specialist skill (e.g. `brand-positioning`, `brand-verbal-identity`, `brand-touchpoints`).
- Review: invoke `brand-review` with the artifact and gate (G1–G4).

Skills are instruction bundles, not autonomous background agents. Host-dependent skill discovery and tool access determine what can be executed. The plugin does not automatically persist project state, publish, produce print-ready artwork, or approve work. Use authorized tools and verify outputs. For a multi-skill workflow, use the coordinator; if direct skill invocation is unavailable, follow the specialist instructions where accessible.

## Skill inventory

| Skill | Purpose |
|---|---|
| `brand-project` | Coordinate a complete branding or rebranding project, choose phases, scope deliverables, track approvals and resume work. Use for full projects or ambiguous multi-stage branding requests. |
| `brand-strategy` | Lead the complete brand strategy phase: discovery, research, positioning and brand model; consolidate a strategy for approval. |
| `brand-discovery` | Discover and research a business, market, competitors, audience and existing brand; conduct stakeholder intake or brand audit. |
| `brand-positioning` | Define or evaluate brand positioning, target audience, market category, value proposition, differentiation and reasons to believe. |
| `brand-model` | Define the strategic brand model: purpose, mission, vision, values, promise, personality, essence and attributes. |
| `brand-development` | Lead the complete development phase, translating approved strategy into verbal and visual identity, systems, applications and handover. |
| `brand-creative-direction` | Translate strategy into a creative concept, creative territories, moodboard brief and art-direction principles. |
| `brand-verbal-identity` | Develop the brand’s name when in scope, story, narrative, voice, tone, language strategy, messaging, tagline, pitch and copy guidelines. |
| `brand-visual-identity` | Coordinate visual identity creation or review, from visual core elements through composition, look and feel, assets and design rules. |
| `brand-core-elements` | Design or specify the visual core elements of a brand: logo system, color, typography, graphics, imagery, patterns, iconography and motion when needed. |
| `brand-assets` | Organize, export and validate the reusable brand asset library, including logos, color libraries, typography references, graphics, imagery and motion assets. |
| `brand-composition` | Develop visual composition and recognizable brand look and feel: layout, grids, hierarchy, spacing, typography, color and imagery relationships. |
| `brand-design-system` | Build a reusable brand identity design system with visual and verbal rules, components, adaptation rules and quality checks. |
| `brand-touchpoints` | Map, prioritize and specify brand touchpoints across the customer journey and internal, digital, retail, product and marketing channels. |
| `brand-applications` | Design or review specific brand applications across approved touchpoints, including digital, print, packaging, social, corporate and environmental collateral. |
| `brand-master-artworks` | Convert approved applications into reusable editable master artworks, templates and production-ready exports for client use. |
| `brand-guidelines` | Write a practical brand guidelines manual covering strategy, verbal identity, visual rules, assets, design system and application examples. |
| `brand-handover` | Package and quality-check the final branding deliverables, assets, master artworks, guidelines, training and delivery acceptance. |
| `brand-rollout` | Lead the complete brand rollout phase, planning launch, preparing touchpoints, activating the brand and reviewing performance. |
| `brand-rollout-plan` | Plan brand launch or rebrand migration: objectives, audience, messaging, channels, timeline, resources, dependencies, risks and success metrics. |
| `brand-prelaunch` | Prepare a brand for launch: internal alignment, channel setup, content, production, quality control, scheduling and readiness review. |
| `brand-launch` | Coordinate launch-day activation, announcements, content publication, channel migration, customer communication and issue tracking. |
| `brand-postlaunch` | Evaluate brand launch performance, collect feedback, audit consistency, optimize touchpoints and establish ongoing brand governance. |
| `brand-review` | Review branding work at strategy, identity, delivery and launch approval gates, or independently audit a deliverable against defined acceptance criteria. |

## Packaging and validation

The `brand-building/` directory contains the portable `plugin.json`, `skills/<name>/SKILL.md`, and bundled reference templates. If creating a plugin ZIP, package the contents of this directory rather than the entire repository. Import using a host that supports portable Agent Plugins packages. For host-specific setup, see https://developers.openai.com/plugins/build/plugins and https://developers.openai.com/plugins/deploy/submission . No installation or runtime execution has been performed. Local structural validation checks manifests, skill metadata, references, and ZIP integrity. Runtime skill selection and behavior still need testing in the target host.

## Suggested smoke tests
1. Full project: ask for a new brand from a short business brief. Expect project scope, discovery and explicit assumptions rather than invented research or immediate final logo.
2. Standalone: ask for positioning using supplied facts. Expect a positioning framework, credible proof boundaries, and no unrelated identity work.
3. Design: request a complete visual system without providing design files. Expect transparent specifications or actual generated artifacts only when possible; no claims of editable master files that do not exist.
4. Gate: request launch approval with unresolved P1 blockers. Expect a fail/conditional recommendation and pending stakeholder decision, not automatic approval.
5. Rollout: request a launch plan with no verified channel access. Expect actionable plan, no claims of publication.
6. Rebrand: provide approved positioning and ask to revise packaging. Expect reuse of approved strategy, relevant touchpoint and technical checks only.
