# WordPress OOP Theme: Agent Skill

An Agent Skill that teaches an AI coding agent to build and extend **classic WordPress themes** with a namespaced, class-per-responsibility architecture. The skill enforces stronger security and performance rules than typical theme code.

It follows the open Agent Skills format, so it works with any agent that supports it: Claude Code, Google Antigravity, Cursor, Codex, Gemini CLI, GitHub Copilot, Windsurf, OpenCode, Cline, Roo Code, Kiro, and many more. The whole skill is one file, [`skills/wordpress-oop-theme/SKILL.md`](skills/wordpress-oop-theme/SKILL.md), which the agent loads and follows without further guidance.

## What the skill does

When an agent works on a WordPress theme, the skill gives it:

- **An exact folder layout.** `app/Core`, `app/Pages`, `app/PostTypes`, `app/Classes` (each with an `Init.php` registry), `app/Traits`, `app/Helpers`, `template-parts/`, `_partials/`, `inc/`, `acf-json/`, and `assets/{dist,scripts,images,fonts,vendor}`.
- **One class pattern.** A shared `Singleton` trait, PSR-4 autoloading through Composer with a fallback when `vendor/` is missing, constructors that only register hooks, and data getters that return raw data for templates to escape.
- **Security rules:**
  - context-specific late escaping;
  - unslash → sanitize → allowlist for all input;
  - a nonce plus capability check on every state change;
  - REST routes with real `permission_callback`s and typed argument schemas;
  - prepared SQL;
  - sanitized Customizer settings.
- **Performance rules:**
  - no page-data queries in header or footer;
  - bounded `WP_Query` calls with no N+1 term lookups;
  - core query caching used correctly;
  - no database writes on GET requests;
  - assets enqueued per page with `defer` and script modules;
  - responsive images through `wp_get_attachment_image()` with an LCP hero that is not lazy-loaded;
  - self-hosted, pinned fonts and libraries.
- **Playbooks** for a new theme, a page template, a custom post type, an endpoint, a Customizer setting, and a refactor.
- **A table of weak patterns and their fixes**, plus a **pre-finish checklist** the agent runs before it reports a task as done.

It targets WordPress 6.7+ and PHP 7.4+. ACF is optional.

## Repository layout

```
.
├── README.md
├── LICENSE
├── .github/workflows/release.yml    # Attaches a packaged zip to each tagged release
└── skills/
    └── wordpress-oop-theme/
        └── SKILL.md                 # The skill: the only file an agent needs
```

---

## Install

Installing a skill means putting the `wordpress-oop-theme/` folder, with its `SKILL.md`, into your agent's **skills directory**. You can do that with `npx` (option 1) or by downloading the release files (option 2).

> Replace `abbeymaniak` below with the GitHub account or organization that hosts this repository.

### Where each agent looks for skills

Each agent can load skills from the current project or from a global folder that every project sees.

| Agent | `-a` ID for npx | Project folder | Global folder |
|---|---|---|---|
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| Google Antigravity (App and IDE) | `antigravity` | `.agents/skills/` | `~/.gemini/config/skills/` |
| Google Antigravity CLI | `antigravity-cli` | `.agents/skills/` | `~/.gemini/config/skills/` |
| Cursor | `cursor` | `.agents/skills/` | `~/.cursor/skills/` |
| OpenAI Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `gemini-cli` | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `~/.copilot/skills/` |
| Windsurf | `windsurf` | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |
| Cline | `cline` | `.agents/skills/` | `~/.agents/skills/` |
| Roo Code | `roo` | `.roo/skills/` | `~/.roo/skills/` |
| Kiro CLI | `kiro-cli` | `.kiro/skills/` | `~/.kiro/skills/` |
| Continue | `continue` | `.continue/skills/` | `~/.continue/skills/` |
| Junie | `junie` | `.junie/skills/` | `~/.junie/skills/` |
| Trae | `trae` | `.trae/skills/` | `~/.trae/skills/` |
| Amp | `amp` | `.agents/skills/` | `~/.config/agents/skills/` |

Many agents share the project folder `.agents/skills/`. One copy there serves all of them. For agents not listed here, see the [full agent list of the `skills` CLI](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

### Option 1: install with `npx`

You need Node.js 18 or newer. Open a terminal in the project where you want the skill. This is usually the WordPress install or the theme's repository.

**Interactive (simplest).** The CLI detects which agents you have installed and asks where to put the skill:

```bash
npx skills@latest add abbeymaniak/wordpress-oop-theme-skill
```

**For one specific agent,** pass its ID from the table:

```bash
# Claude Code
npx skills@latest add abbeymaniak/wordpress-oop-theme-skill -a claude-code

# Google Antigravity
npx skills@latest add abbeymaniak/wordpress-oop-theme-skill -a antigravity

# Cursor
npx skills@latest add abbeymaniak/wordpress-oop-theme-skill -a cursor

# Codex
npx skills@latest add abbeymaniak/wordpress-oop-theme-skill -a codex
```

**For several agents at once,** repeat `-a`:

```bash
npx skills@latest add abbeymaniak/wordpress-oop-theme-skill -a claude-code -a antigravity -a cursor
```

**Useful flags:**

| Flag | What it does |
|---|---|
| `-g`, `--global` | Install into the agent's global folder (every project) instead of the current project |
| `-y`, `--yes` | Skip confirmation prompts (for scripts and CI) |
| `--copy` | Copy the files instead of symlinking them into each agent's folder |
| `-s wordpress-oop-theme` | Install only this skill by name |

For example, a global install for Antigravity with no prompts:

```bash
npx skills@latest add abbeymaniak/wordpress-oop-theme-skill -a antigravity -g -y
```

**Before the repository is on GitHub,** you can install from a local copy:

```bash
npx skills@latest add ./wordpress-oop-theme-skill -a claude-code
```

### Option 2: download the release files

1. Open the repository's **Releases** page: `https://github.com/abbeymaniak/wordpress-oop-theme-skill/releases`.
2. Under the latest release, download **`wordpress-oop-theme.zip`**. (If a release has no zip attached, download **Source code (zip)** instead and use the `skills/wordpress-oop-theme/` folder inside it.)
3. Unzip it. You get a folder named `wordpress-oop-theme/` containing `SKILL.md`.
4. Move that folder into your agent's skills folder from the [table above](#where-each-agent-looks-for-skills). The final path must be `…/skills/wordpress-oop-theme/SKILL.md`. Examples:

   | Agent | Project install | Global install |
   |---|---|---|
   | Claude Code | `<project>/.claude/skills/wordpress-oop-theme/` | `~/.claude/skills/wordpress-oop-theme/` |
   | Antigravity | `<project>/.agents/skills/wordpress-oop-theme/` | `~/.gemini/config/skills/wordpress-oop-theme/` |
   | Cursor | `<project>/.agents/skills/wordpress-oop-theme/` | `~/.cursor/skills/wordpress-oop-theme/` |
   | Codex | `<project>/.agents/skills/wordpress-oop-theme/` | `~/.agents/skills/wordpress-oop-theme/` |

5. Reload the agent (see [Check that it installed](#check-that-it-installed)).

The same steps from a terminal (macOS or Linux). First download and unzip:

```bash
curl -L -o wordpress-oop-theme.zip \
  https://github.com/abbeymaniak/wordpress-oop-theme-skill/releases/latest/download/wordpress-oop-theme.zip
```

Then unzip into the folder for your agent:

```bash
# Claude Code (project)
mkdir -p .claude/skills && unzip -o wordpress-oop-theme.zip -d .claude/skills

# Antigravity, Cursor, Codex, Gemini CLI, Copilot, OpenCode, Cline (shared project folder)
mkdir -p .agents/skills && unzip -o wordpress-oop-theme.zip -d .agents/skills

# Antigravity (global, every workspace)
mkdir -p ~/.gemini/config/skills && unzip -o wordpress-oop-theme.zip -d ~/.gemini/config/skills
```

Finally, remove the zip:

```bash
rm wordpress-oop-theme.zip
```

On Windows, unzip with Explorer and move the folder into the same locations. `~` is your user folder, for example `C:\Users\you\.gemini\config\skills\`.

### Check that it installed

| Agent | How to reload | How to confirm |
|---|---|---|
| Claude Code | Restart Claude Code (in VS Code: **Developer: Reload Window**) | Type `/`. `wordpress-oop-theme` appears in the list. |
| Antigravity App or IDE | Start a new conversation, or reload the window | Open the **Customizations** menu in the agent side panel. The skill is listed under active skills. |
| Antigravity CLI | Run `/skills reload`, or start a new conversation | Type `/`. The skill appears as a slash command. |
| Cursor, Codex, Gemini CLI, Copilot, others | Restart the agent or start a new chat | Ask: *"Which skills do you have available?"* |

---

## Use

You don't need special syntax. Every agent reads the skill's description and loads the skill automatically when your request matches, for example when you work on a WordPress theme. Agents that expose skills as slash commands (Claude Code, the Antigravity CLI, and others) also let you call it directly:

```
/wordpress-oop-theme Add an "Events" page template with filters by industry and location.
```

In agents without slash commands, name the skill in your request:

```
Use the wordpress-oop-theme skill to add an "Events" page template with filters by industry and location.
```

Example requests:

- "Scaffold a new classic theme called `acme` using the WordPress OOP theme skill."
- "Add a `job` custom post type with an archive and a single template."
- "Add a public REST endpoint that returns paginated events for the filter UI."
- "Add a contact email and secondary logo to the Customizer."
- "Review `wp-content/themes/acme` against the skill and fix the security issues in `header.php`."

Before writing code, the agent reads your theme's slug, namespace, prefix and ACF usage from the repository. Rules in your project's `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` take precedence over the skill's defaults.

## Update

- **npx:** run the same `npx skills@latest add …` command again.
- **Manual:** download the newer zip and replace the `wordpress-oop-theme/` folder.

## Uninstall

Delete the `wordpress-oop-theme/` folder from each skills folder you installed it into, then reload the agent.

---

## Publishing a release (maintainers)

1. Commit your changes to `skills/wordpress-oop-theme/SKILL.md`, and bump `metadata.version` in its front matter.
2. Tag and push:

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

3. The **Release** workflow zips `skills/wordpress-oop-theme/` into `wordpress-oop-theme.zip` and attaches it to a GitHub release for that tag, creating the release if needed. The `releases/latest/download/…` link in the install steps always points to the newest zip.

## License

[MIT](LICENSE)
