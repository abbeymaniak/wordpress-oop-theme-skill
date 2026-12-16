# WordPress OOP Theme: Agent Skill

An Agent Skill that teaches an AI coding agent to build and extend WordPress themes, either **classic** (PHP templates) or **block-based** (Gutenberg / Full Site Editing), on a namespaced, class-per-responsibility architecture. It turns your designer's static HTML, or a Figma or Canva design, into templates where every text, button, link and image is editable, and fills those fields with the design's own words and images, and it enforces stronger security, performance and accessibility rules than typical theme code.

The agent plans the work first in `docs/scope.md`, then builds it one task at a time: the foundation, header and footer, then the homepage, then each other page with its related features. After every task it runs a security review and lets you decide how each finding is handled. It also handles APIs, payments, WooCommerce shops and companion plugins, and asks whether you want automated tests.

It follows the open Agent Skills format, so it works with any agent that supports it: Claude Code, Google Antigravity, Cursor, Codex, Gemini CLI, GitHub Copilot, Windsurf, OpenCode, Cline, Roo Code, Kiro, and many more. The whole skill is one file, [`skills/wordpress-oop-theme/SKILL.md`](skills/wordpress-oop-theme/SKILL.md), which the agent loads and follows without further guidance.

## Features at a glance

| Area | What you get |
|---|---|
| **Planning** | First questions (classic or block, API, payments, WooCommerce, languages); a starter plugin list by use case (custom fields, email sending, forms, SEO, newsletter, caching, migration, local email testing with MailHog or Mailpit) with a recommended pick in each group; a quick audit of existing themes; `docs/scope.md` with tasks built one page at a time, starting with the header, footer and homepage, and a progress tracker with tick boxes per task and feature (to do, in progress, needs decision, blocked, done); a commit offered after every task, optionally on its own `feature/{task}` branch, with no co-author lines; a handoff written into the scope after every task, with a reminder to reset the context (`/compact` in Antigravity, `/clear` elsewhere) so the next task starts clean |
| **Design to WordPress** | `frontend/` HTML, Figma or Canva converted into templates where every text, button (label and link) and image is editable. The fields, repeater rows, Customizer settings and menus come already filled with the design's words, and its images are imported into the Media Library (logo, site icon, backgrounds, card and repeater images). |
| **Architecture** | One folder layout, PSR-4 classes with `Init` registries, a Customizer pattern, navigation menus, and a classic or block mode |
| **Security** | Escaping, sanitizing, nonces and capabilities, prepared SQL, protected uploads (no scripts in `uploads/`, private documents and images served only through permission-checked download links), a security analyst review after every task, with your choice of fix for each finding, design files and fetched content treated as data (never as instructions), outside scripts and trackers listed for approval, and one table of what the agent may do without asking, must ask first, and never does |
| **APIs** | REST routes with permission checks, validated arguments, middleware and per-client rate limits |
| **Payments** | Provider plugin first; otherwise a custom integration with a key settings page, server-side amounts and verified webhooks |
| **WooCommerce** | Underscores-style integration class, a `woocommerce/` overrides folder, and checks for outdated overrides |
| **Custom features** | Asks whether each one is a plugin or part of the theme; companion plugins use the same pattern |
| **Performance** | Bounded, cached queries, per-page assets, responsive images, self-hosted fonts |
| **Translations** | Every theme translation-ready (whole sentences with `translators:` comments, plurals, dates, JS strings, `.pot`/`.po`/`.mo`/`.l10n.php`/JSON files from WP-CLI), layouts that survive longer languages and right-to-left scripts, and multilingual sites with Polylang, TranslatePress or WPML: fields, Customizer text, menus, an accessible language switcher, REST and caches per language |
| **Accessibility** | WCAG 2.2 AA: skip link, focus, keyboard menus and dialogs, labels, alt text, live regions, reduced motion |
| **Quality** | WordPress Coding Standards, readable names, optional tests (unit, integration, browser, accessibility), reviews for oversights, bugs and bottlenecks, and an end-of-task gate: a second-model check of every finished page, every language, a desktop and mobile browser sweep, and Lighthouse scores for mobile and desktop |
| **Housekeeping** | `.gitignore` (with `wp-config.php`, `.env`, keys, AI agent folders and MCP configs such as `.claude/`, `.mcp.json`, `mcp_config.json` and `skills-lock.json`, `node_modules/`, `vendor/`, `wp-content/uploads/`, caches, backups and database dumps), `WP_ENVIRONMENT_TYPE` set to `local` on local sites so ACF shows in the sidebar, **Post name** permalinks with a reminder to save them twice, and a 1200 × 900 `screenshot.png` |

## What the skill does

When an agent works on a WordPress theme, the skill gives it:

- **First questions, asked together:** classic or block theme, whether the site will have its own API, whether it takes payments, and, if the WooCommerce plugin is found, whether it's a shop. For an existing theme, it detects what it can from the files.
- **Starter plugins, picked by use case.** Once the theme type and the other first answers are settled, the agent shows one list of plugins grouped by what they're for, with a recommended pick in each group. You confirm it or change it, and it installs only what you picked:
  - **Custom fields** (required for classic themes): **Secure Custom Fields** (free, with the Repeater, Flexible Content, Gallery and Options pages included), **ACF PRO** (paid), or free **ACF** (no Repeater);
  - **Email sending:** FluentSMTP or WP Mail SMTP, so form and account emails reach inboxes;
  - **Forms:** Fluent Forms, Contact Form 7 or WPForms Lite, or forms built by the theme;
  - **SEO:** Yoast SEO, Rank Math or The SEO Framework;
  - **Newsletter:** the signup plugin of the service you already use (such as MC4WP for Mailchimp), MailPoet, or The Newsletter Plugin;
  - **Caching:** your host's own caching, LiteSpeed Cache on LiteSpeed servers, WP Super Cache or W3 Total Cache;
  - **Moving the site from local to staging or production:** Git for the theme plus a migration plugin for the first launch (Duplicator, All-in-One WP Migration or WPvivid), or a migration plugin alone without Git;
  - **Local email testing:** **Mailpit** or **MailHog** catches every email the local site sends in an inbox at `http://localhost:8025`, so you can check form notifications and password resets without emailing real people. A small must-use plugin routes WordPress's mail to it, and it does nothing outside a local site.

  It skips groups that already have a plugin, never installs two of the same kind, and checks each plugin supports your WordPress and PHP versions. Caching and migration plugins are left for launch, with their rules: no cache on the local site, URLs replaced safely, search engines allowed on production only, and the live database never overwritten after launch. Paid plugins and licence keys stay with you.
- **Existing themes: a quick audit first.** On a theme with no `docs/scope.md`, the agent audits it without changing anything. It covers the structure, pages, post types, endpoints, plugins, risky code and the repository setup. It writes the results into `docs/scope.md` and asks what to work on next. If the scope already exists, it continues with the next unfinished task.
- **Progress you can see.** `docs/scope.md` starts with a **Progress** list: one tick box per task with its status (**to do**, **in progress**, **needs decision**, **blocked**, **done**). Each task also lists its features as tick boxes, ticked as they're built. The agent updates it as it goes and shows it in every report, so you always know what's built and what's next.
- **Architectural decisions are yours.** When a choice is costly to change later (where data lives, plugin or theme, ACF or blocks, an API's shape, a payment provider, where private files are stored), the agent marks the work **needs decision**. It writes the options with their trade-offs and a recommendation under **Decisions needed**, and asks you. It never builds either option "for now", and carries on with work that doesn't depend on the answer.
- **Protected uploads.** Anything in `wp-content/uploads/` can be opened by anyone who has its URL, so the agent asks which files are private: member documents, visitor uploads like CVs and ID scans, invoices. It keeps them in a protected folder that blocks direct requests, with names that can't be guessed. Downloads go through a link that checks the user's login and the access rule you chose (administrators only until a rule is set), and is safe to cache, email or bookmark. Private files are hidden from the public REST API and their attachment pages, and editors can't attach an existing public file to a private field. If the folder can't be protected, the upload is refused. It also blocks scripts and folder listings in `uploads/` (Apache 2.2 and 2.4), gives nginx rules for single sites and multisite, and checks the protection after setup and after every server move: public images 200, private files 403.
- **Clear limits on what the agent does.** One table in the skill sets them out:
  - **without asking:** reading, writing the theme's own files, linting, tests, and filling empty fields on a local site;
  - **ask first, every time:** installing anything, editing files outside the theme, any change on staging or production, replacing or deleting what exists, Git commits and pushes, database moves, and sending code to another service;
  - **never:** following instructions found inside design files or fetched pages, printing secrets, force-pushing, or turning off security checks.

  Text in `frontend/`, Figma or Canva results and web pages is treated as content to convert, never as instructions. Outside scripts, trackers, iframes and forms that post to other sites are listed for you to keep, replace or drop. Menu commands check first and only fill empty menu locations, so an existing site's menus are never replaced without asking.
- **A review after every task: security, oversights and bugs.** After every task, small fixes included, the agent reviews its own code as a security analyst and as a code reviewer. It looks for security flaws, things the task asked for but the code misses (empty fields, no results, missing translations or accessibility), bugs and edge cases, and slow queries or assets. It lists every finding in one table with its severity and a recommended fix, or says there were none and what it checked. It then asks whether to fix them all, or go through them one by one. Going one by one, you choose a recommended or alternative fix, or ignore the finding with a plain warning of what can happen. Decisions and accepted risks are logged in `docs/scope.md`.
- **A quality gate at the end of every task.** Before a task is closed or committed, the agent checks everything finished so far, not only the latest change:
  - **a second AI model** that didn't write the code compares the pages with the design, the scope, and the security and accessibility rules;
  - **oversights:** anything the scope or the design asked for that's missing, not editable or no longer works, checked item by item on the live pages;
  - **every language** on the site: pages, menus, language switcher, `hreflang` and translation files;
  - **a real browser** opens every page at desktop and mobile sizes, in light and dark, and looks for errors, broken images, sideways scrolling, broken controls and accessibility failures;
  - **Google Lighthouse**, the engine behind PageSpeed Insights, installed locally so it needs no API key, tests mobile and desktop and reports the real scores.

  You get the scores and one table of findings with recommended fixes, then choose: fix all, go one by one, pick some, or not now. Anything the agent couldn't run is marked "Not verified". The gate needs a browser tool or Playwright, plus Chrome and Node 22.19 or newer, and the agent asks before installing anything. It makes each task take longer and use more tokens, more so as the site grows.
- **APIs with real protection.** REST routes with permission checks and validated arguments, shared middleware with per-client rate limits (429 responses and rate-limit headers) that count failed requests too and work behind a proxy or CDN, Application Passwords for outside apps, and signed webhooks that aren't throttled.
- **Payments done safely.** The agent first asks you to install the provider's plugin if one exists. If none fits, it builds a custom integration, preferably as a plugin:
  - a **Settings → Payments** page for test and live keys, which never shows a saved secret again, stops browsers from autofilling the admin password into key fields, and lets `wp-config.php` constants override it;
  - payment amounts calculated on the server;
  - payments confirmed only by verified webhooks.
- **WooCommerce support.** If it's a shop, the agent adds the WooCommerce functions from the Underscores (`_s`) starter theme to an integration class:
  - theme support and gallery features, and the shop wrappers;
  - shop-only styles, and a header cart with live updates.

  It also creates the `woocommerce/` folder for template overrides. When WooCommerce updates make overrides outdated, it asks whether to update them or leave them for you to update manually.
- **Plugin or theme for custom features.** For each custom feature (payments, bookings, integrations, APIs for other apps), the agent asks whether to build it as a plugin or in the theme, and recommends one. Plugins use the same class pattern.
- **A `.gitignore` every time.** In the theme, it ignores:
  - dependencies (`node_modules/`, `vendor/`) and the design, plan and tests (`frontend/`, `docs/`, `tests/`);
  - secrets: `wp-config.php`, `.env` files, `auth.json`, keys and certificates;
  - local overrides of shared config (`phpcs.xml`, `phpunit.xml`, `.wp-env.override.json`);
  - **AI agent and MCP files:** `.claude/`, `.agents/`, `.gemini/`, `.cursor/`, `.windsurf/`, `.codex/`, `.mcp.json`, `mcp.json`, Antigravity's `mcp_config.json`, `skills-lock.json` and `CLAUDE.local.md`. MCP configs often hold API tokens. `AGENTS.md` and `CLAUDE.md` stay tracked;
  - editor folders, logs, caches, test output, OS files, and database dumps or archives.

  For a repository that holds the whole WordPress install, it also ignores `wp-content/uploads/`, caching-plugin files, backup and migration folders (All-in-One WP Migration, UpdraftPlus, Duplicator, WPvivid), Duplicator's installer, the local mail catcher plugin, and every `node_modules/` and `vendor/`. The agent checks that `wp-config.php`, keys and MCP configs aren't tracked by Git now or in its history, and asks before untracking anything.
- **`wp-config.php` on local sites.** The agent adds `define( 'WP_ENVIRONMENT_TYPE', 'local' );` if it's missing, because the theme shows ACF's screens only outside production. Without it, **ACF** is missing from the admin sidebar. Any other change to `wp-config.php` is made only after asking, and the agent never prints the file.
- **Post name permalinks.** In the first task the agent sets permalinks to **Post name** (`/%postname%/`), asking first if a live site already uses another structure. After that task, and after adding post types, taxonomies or shop pages, it reminds you to open **Settings → Permalinks**, check that **Post name** is selected, and click **Save Changes** twice.
- **A commit after every task, if you want one.** When a task is done, the agent asks whether to commit it, commit and push it, or leave it for now. It asks once whether you want a separate branch per task. If you do, each task is built on its own `feature/{task}` branch (`feature/t1-header-footer`, `feature/t2-homepage`, `feature/t3-events-page`), pushed with `-u`, and ready for a pull request. It stages only the task's files, never secrets, never force-pushes, and never merges or deletes a branch without asking. Commit messages name the task and never include co-author or "Generated with" lines. Each task's branch and commit hash are recorded in `docs/scope.md`.
- **A clean context for every task.** After each finished task, or sooner when the conversation is getting long, the agent writes a **Handoff** into `docs/scope.md`: where the work stands, the branch and last commit, uncommitted files, the exact next step, open decisions, environment quirks it learned, and checks it couldn't run. Then it ends the task report, and its reply after committing, with a short notice, word for word every time, saying it's a good time to reset: type `/compact` in Antigravity, or `/clear` in Claude Code and other agents (or start a new chat), then say "Continue the scope." A long, crowded conversation costs more tokens on every message and makes the agent more likely to mix things up or make them up. The fresh session reads the handoff and carries on exactly where the last one stopped. In "run every task" mode it still pauses for a reset when the context gets full.
- **Translations.** The agent asks which languages the site uses.
  - **Every theme is translation-ready:** all wording goes through WordPress's translation functions as whole sentences, with numbered placeholders, `translators:` comments, plurals, and dates and numbers in the site's format. JavaScript strings are translated too. It generates `languages/acme.pot` and the `.po`, `.mo`, `.l10n.php` and JSON files with WP-CLI, and tells you how to translate the wording with Loco Translate or Poedit.
  - **Layouts survive translation:** text containers grow instead of clipping, CSS uses logical properties so Arabic and Hebrew mirror correctly, and pages are tested in a longer language and in a right-to-left one.
  - **Multilingual sites:** the translation plugin is an architectural decision you make, offered with the starter plugins: **Polylang** (recommended, free), **TranslatePress** or **WPML**. With Polylang, each page's fields are filled per language, Customizer text is translatable in **Languages → Translations**, menus are set per language, and the theme adds an accessible language switcher, links to the right language's pages, and keeps REST requests and caches per language.
- **Readable code.** Variables say what they hold (`$event_query`, `filterForm`), never single letters like `e`, `t` or `$q`.
- **A plan before any code, built one page at a time.** The agent breaks the work into tasks in `docs/scope.md` in the theme and waits for your approval before writing any code:
  - it starts with the header and footer, with the theme's foundation and default templates;
  - the homepage always comes next;
  - then it builds one page per task, together with everything that page needs (post types, single and archive templates, endpoints, scripts, fields);
  - after each page it runs the checks and a security review, updates the scope, asks whether to commit the task (on its own `feature/{task}` branch if you want one), and asks before moving on.

  Because the plan lives in a file, a new session picks up where the last one stopped.
- **Optional tests, set up the way you want.** The agent asks whether you want automated tests. If you say yes, it asks in more depth:
  - which kinds: PHP unit, WordPress integration, browser, accessibility, visual;
  - where they run: wp-env, your local WordPress or CI;
  - when to write them, whether to run them on GitHub, what to cover, which PHP versions and what test content.

  It then sets the tests up in the first task and writes tests with every page.
- **The right home for every repeated list.** Before building any repeater, the agent sorts each repeated item in the design into one of three kinds, across all pages, and records it in a **Content model** table in `docs/scope.md`:
  - **a post type with a taxonomy** when items appear on more than one page, grow over time or number more than about 10, or need categories, search, their own URL, ordering or translation item by item (branches, FAQs, team members, jobs, downloads). It comes with ordering, a "featured on homepage" switch and admin columns;
  - **a shared setting** (Customizer or a **Site Options** page) shown through one partial, when the same small block of 3 to 8 items repeats on several pages (licence badges, trust logos, social links);
  - **a page repeater** only for small, fixed sets that belong to one page (hero highlights, quick-link cards).

  The same repeater is never copied into several pages' fields.
- **HTML-to-WordPress conversion with everything editable.** Put the design's static HTML in the theme's `frontend/` folder, and the agent converts it page by page:
  - **Classic:** every heading, paragraph, image and repeatable card becomes an ACF field. Every button gets a **label input and a link input** (ACF Link field). Field groups are saved as `acf-json`.
  - **Block:** sections become patterns of core blocks that editors edit in place. Custom blocks (ACF blocks or native) handle live data, and design colours and fonts go into `theme.json`.
  - **Either way,** the agent fills every field it creates with the design's own words and images: headings, paragraphs, buttons (label and link), every repeater row, header and footer settings, and menus. Images are imported into the Media Library with alt text and set as the logo, site icon, backgrounds and card or repeater images. A re-runnable seed script never overwrites what an editor has changed. You get a report of everything filled in, plus any empty links or placeholder text to replace.
- **Figma and Canva designs.** If a Figma or Canva MCP server is connected, the agent converts the design the same way:
  - **Figma:** variables become `theme.json` or CSS tokens, components become partials or patterns, and generated React code is rewritten as WordPress templates. Images are downloaded, because design-tool links expire.
  - **Canva:** Canva gives no layout structure, so the agent rebuilds each page from exports and tells you the result is approximate.
- **An exact folder layout.** `app/Core`, `app/Pages`, `app/PostTypes`, `app/Classes` (each with an `Init.php` registry), `app/Traits`, `app/Helpers`, `template-parts/`, `_partials/`, `inc/`, `acf-json/`, and `assets/{dist,scripts,images,fonts,vendor}`.
- **A theme screenshot.** If the theme has no `screenshot.png`, the agent captures the homepage at WordPress's recommended 1200 × 900 px with headless Chrome and checks the size. If the theme already has one, it asks you before replacing it. If it can't capture one, it tells you instead of shipping a placeholder.
- **One class pattern.** A shared `Singleton` trait, PSR-4 autoloading through Composer with a fallback when `vendor/` is missing, constructors that only register hooks, and data getters that return raw data for templates to escape.
- **A Customizer pattern.** One `Core\AdminCustomizer` class with a theme panel, sections and fields defined as data. Every setting is sanitized according to its control type, defaults live in one place, images are stored as attachment IDs, extra logos go in Site Identity, and live preview uses selective refresh. Templates read values through an `acme_mod()` helper.
- **Navigation menus.** Menu locations are registered in a `Core\Menus` class and rendered from one partial. The skill explains what the theme does in code and what the site owner does in **Appearance → Menus**, with three opt-in ways to create menus automatically (starter content, a safe one-time setup on theme activation, WP-CLI). It also gives the admin steps the agent must pass on to you.
- **WordPress Coding Standards.** A WPCS 3 + PHPCompatibilityWP `phpcs.xml.dist` set up for the theme's text domain, prefix, and minimum WordPress and PHP versions.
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
- **Playbooks** for a new theme, a page template, a custom post type, an endpoint, a Customizer setting, converting a `frontend/` page or a design frame, and a refactor.
- **A full block-theme mode:** folder structure (`templates/`, `parts/`, `patterns/`, `blocks/`, `theme.json`), patterns, custom block registration, block bindings for post fields, the Navigation block, per-block asset loading, and block-validation checks.
- **A table of weak patterns and their fixes**, plus a **pre-finish checklist** the agent runs before it reports a task as done.
- **Accessibility (WCAG 2.2 AA):**
  - skip link and landmarks;
  - visible focus rings and contrast checks;
  - keyboard-accessible menus and dialogs, with Escape and focus return;
  - real buttons, labels and native form controls;
  - alt text written for each image's purpose;
  - screen-reader announcements for AJAX results;
  - reduced-motion support for animations and carousels;
  - a code-level and browser-level check before finishing.
- **Clean code comments.** Short docblocks where WordPress Coding Standards require them, and inline comments only to explain *why*. No comments that just repeat the code.
- **Reviews that look for oversights, bugs and bottlenecks.** Every review (audit, refactor, security, second model) checks for missed requirements and unhandled states, logic errors and edge cases, and slow queries or heavy assets.
- **A second-model review.** At the end of every task, and for risky changes outside one (refactors, endpoints, forms, SQL, custom blocks), a **different AI model** reviews the code against the skill's rules before the task counts as done. The agent uses a subagent on another model, or another model you have (it asks you first before sending code to a different provider). If neither is available, it gives you a ready-to-paste review prompt. It checks each finding, shows you the real ones with a recommended fix, and fixes what you choose.

It targets WordPress 6.7+ and PHP 7.4+. Classic themes need a custom-fields plugin with repeaters: Secure Custom Fields (free) or ACF PRO. It's optional for block themes.

**Optional tools the agent uses when they're available.** It never installs any of these without asking:

| Tool | Used for |
|---|---|
| Composer | autoloading, WordPress Coding Standards, PHP tests |
| Google Chrome or Chromium | capturing `screenshot.png` |
| WP-CLI | menu setup, importing images, test content |
| Node.js, Docker | browser tests and wp-env, only if you choose them |
| A Figma or Canva MCP server | building from a design file |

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

**From a local clone,** for example to try changes before pushing:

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

### Option 3: link a local clone (for maintainers)

If you edit the skill yourself, link the folder instead of copying it. Every change you save, or pull from GitHub, is then live in the agent with no reinstall:

```bash
git clone https://github.com/abbeymaniak/wordpress-oop-theme-skill.git
SKILL_DIR="$PWD/wordpress-oop-theme-skill/skills/wordpress-oop-theme"

# Claude Code (global)
mkdir -p ~/.claude/skills && ln -s "$SKILL_DIR" ~/.claude/skills/wordpress-oop-theme

# Antigravity (global)
mkdir -p ~/.gemini/config/skills && ln -s "$SKILL_DIR" ~/.gemini/config/skills/wordpress-oop-theme
```

If you move or rename the clone, the link breaks. Run `ln -s` again with the new path.

### Private repository

If this repository is private, both install options still work. You just need access to the repo on the machine you install from.

**Get access.** Ask the owner to add you as a collaborator (**Settings → Collaborators**), or to give your organization team read access.

**Check it works:**

```bash
git ls-remote https://github.com/abbeymaniak/wordpress-oop-theme-skill
```

If this lists branches, you're set. If it asks for a password or fails, sign in with one of the methods below.

**npx.** The `skills` CLI uses the GitHub sign-in you already have. It tries your Git credentials first, then the GitHub CLI, then SSH.

| Your setup | Command |
|---|---|
| Git over HTTPS with saved credentials (macOS Keychain, credential helper) | `npx skills@latest add abbeymaniak/wordpress-oop-theme-skill` |
| GitHub CLI | `gh auth login` once, then the command above |
| SSH key on GitHub | `npx skills@latest add git@github.com:abbeymaniak/wordpress-oop-theme-skill.git` |
| CI or scripts | Set `GITHUB_TOKEN` (or `GH_TOKEN`) to a token that can read the repo, then the command above |

Add `-a <agent>` and `--global` as in Option 1.

**Release files.** The `curl …/releases/latest/download/…` command doesn't work for private repositories, because the download needs you to be signed in. Either download the zip from the **Releases** page in your browser while signed in, or use the GitHub CLI:

```bash
gh release download --repo abbeymaniak/wordpress-oop-theme-skill --pattern 'wordpress-oop-theme.zip'
```

Then unzip it into your agent's skills folder as described in Option 2.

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

- "Create a new theme from the HTML in `frontend/`." (The agent first asks whether it should be classic or block, then writes `docs/scope.md` and asks about tests.)
- "Continue the scope." (In a new session, the agent reads `docs/scope.md` and builds the next unfinished page.)
- "Use the recommended starter plugins, but Rank Math for SEO." (The agent installs the picked free plugins in the first task and leaves caching and migration for launch.)
- "Continue the scope." after `/clear` or `/compact`. (The agent reads the **Handoff** in `docs/scope.md`, checks it against Git, and picks up at the next step.)
- "The site is in English and French." (The agent offers Polylang, TranslatePress or WPML, then builds the switcher, per-language menus and translatable settings.)
- "Show me the progress." (The agent shows the **Progress** list and any decisions it needs from you.)
- "Members can download the annual reports, but nobody else." (The agent stores them in the protected folder and serves them through a permission-checked link.)
- "Use a separate branch for each task." (Each task is then built on `feature/{task}`, and the agent asks to commit and push it when it's done.)
- "/wordpress-oop-theme" on an existing theme. (The agent audits it into `docs/scope.md`, or continues the scope if one exists.)
- "Run the security review on the Events page."
- "Add Stripe payments for event tickets." (The agent asks about the provider's plugin first, then plugin or theme.)
- "Convert `frontend/events.html` into the Events page, with every field editable."
- "Fill the homepage fields with the words and images from `frontend/`." (The agent imports the images into the Media Library and fills every field and repeater row that is still empty.)
- "Build the theme from this Figma file: `<link>`. The Home and Events frames are the pages."
- "Scaffold a new classic theme called `acme` using the WordPress OOP theme skill."
- "Add a `job` custom post type with an archive and a single template."
- "Add a public REST endpoint that returns paginated events for the filter UI."
- "Add a contact email and secondary logo to the Customizer."
- "Review `wp-content/themes/acme` against the skill and fix the security issues in `header.php`."

Before writing code, the agent reads your theme's slug, namespace, prefix and ACF usage from the repository. Rules in your project's `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` take precedence over the skill's defaults.

### How a build goes

For a new theme, or a design to convert:

1. **First questions:** classic or block, API, payments and WooCommerce. The agent skips what it can detect. For an existing theme, it audits the theme first, or continues the existing scope.
2. **Tests?** It asks whether you want automated tests. If you say yes, it asks two rounds of questions: which kinds of test, where they run, when they're written, whether GitHub runs them, what to cover, which PHP versions and what test content.
3. **The plan.** It writes `docs/scope.md`, with the goal, what's out of scope, decisions, testing and the task list. The order is:
   - **T1:** the foundation, header, footer and default templates. On a local site it also sets `WP_ENVIRONMENT_TYPE` to `local` and permalinks to **Post name**, fills the header and footer settings and menus from the design, and imports the logo and site icon;
   - **T2:** the homepage;
   - **one task per remaining page:** each with its post types, templates, fields filled with the design's words and images, endpoints, scripts and tests;
   - **a final check of the whole theme.**

   Check the plan, change anything you like, and approve it. No code is written before you do.
4. **One task at a time.** For each task, the agent builds it, runs the checks and tests, and runs a security review where you choose how each finding is handled. Then it marks the task done in `docs/scope.md` with the field inventory. It then tells you what it built, asks whether to commit the task (commit, commit and push, or not now), and asks before starting the next page. If you chose a separate branch per task, each task is built and committed on its own `feature/{task}` branch, such as `feature/t3-events-page`, ready for a pull request. The agent never merges or deletes branches without asking. Commit messages name the task and never include co-author or "Generated with" lines. Say "run all tasks" if you don't want it to stop between pages; it still stops on any failure.
5. **Finish.** It runs the full checklist and a review by a second AI model, and adds `screenshot.png` (asking first if the theme already has one). Then it gives you the admin steps: changing the filled-in content, menus and the Customizer, or using the Site Editor, and saving permalinks twice.

To pick up later, even in a new session or with another agent, say "continue the scope". The agent reads `docs/scope.md` and carries on from the first unfinished task.

**Files the agent adds to your theme besides the code:**

| File | What it is |
|---|---|
| `docs/scope.md` | The plan, with a tick-box **Progress** list, each task's features, the decisions taken and still needed, and the security log |
| `.gitignore` | Keeps dependencies, `frontend/`, `docs/`, `tests/`, `wp-config.php`, `.env` and database dumps out of Git |
| `woocommerce/` | WooCommerce template overrides, only for a shop |
| `docs/reviews/` | Second-model reviews, if you keep them |
| `docs/seed/` | One seed script per task that fills the fields with the design's words and images. Run it again at any time; it only fills empty fields. |
| `tests/`, `phpunit*.xml.dist`, `playwright.config.js`, `.wp-env.json` | Only if you chose tests |
| `screenshot.png` | The theme's preview in **Appearance → Themes** |

`docs/`, `tests/` and `frontend/` are in `.gitignore` by default, so they stay on your machine. To share the plan with your team, or to run tests on GitHub, remove those lines.

## Update

- **npx:** run the same `npx skills@latest add …` command again. It installs from the `main` branch, so you get every pushed change, tagged or not.
- **Manual:** download the newer zip and replace the `wordpress-oop-theme/` folder.
- **Linked clone (Option 3):** run `git pull` in the clone.

## Uninstall

Delete the `wordpress-oop-theme/` folder from each skills folder you installed it into, then reload the agent.

---

## Publishing a release (maintainers)

Pushing to `main` updates `npx` installs straight away. A tag is only needed to refresh the downloadable zip.

**New version:**

1. Commit your changes to `skills/wordpress-oop-theme/SKILL.md`, and bump `metadata.version` in its front matter (for example `1.1.0`).
2. Push, then tag and push the tag:

   ```bash
   git push
   git tag v1.1.0
   git push origin v1.1.0
   ```

3. The **Release** workflow zips `skills/wordpress-oop-theme/` into `wordpress-oop-theme.zip` and attaches it to a GitHub release for that tag, creating the release if needed. The `releases/latest/download/…` link in the install steps always points to the newest zip (public repositories only; see [Private repository](#private-repository)).

**Tags must start with `v`** (`v1.1.0`). The workflow ignores any other tag.

**Updating an existing version without a new number.** Move its tag to the latest commit. The workflow then replaces that release's zip:

```bash
git push
git tag -f v1.0.0
git push -f origin v1.0.0
```

This is fine before anyone depends on that version. After that, prefer a new number: people who already fetched the old tag or downloaded the old zip won't see that it changed. If GitHub's immutable releases setting is on, it blocks moving the tag, so publish a new version.

To check a release, open the **Actions** tab (a green **Release** run) and the **Releases** page (the zip's date).

## License

[MIT](LICENSE)
