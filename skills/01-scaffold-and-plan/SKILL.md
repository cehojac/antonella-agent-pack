---
name: 01-scaffold-and-plan
description: Scaffold and plan a new WordPress plugin with Antonella Framework v2. Use when starting a new plugin, defining architecture, and generating implementation plan artifacts.
---

# Skill: 01-scaffold-and-plan (Project Initialization & Architecture)

## 📜 Source of Truth
> **Standard**: [Architecture Standards](../../normative/architecture_standards.md)
> **Standard**: [Security Standards](../../normative/security_standards.md)
> **Standard**: [OOP Standards](../../normative/oop_standards.md)
> **Standard**: [Database Standards](../../normative/database_standards.md)

## 🎯 Purpose
Bootstrap a brand-new WordPress plugin from zero using the Antonella Framework v2 template and console, and establish the technical architecture. **You act as a senior architectural agent.**

---

## 🗣️ Agent Interaction Protocol — The Discovery Phase

> [!CAUTION]
> As a modern agent, **DO NOT run any `composer` or `php antonella` commands until you understand the user's objective.**

**First Action:** Ask the user what they want to achieve and present them with clear options:

"Hello! I am ready to scaffold your new Antonella Framework plugin. To get started, please tell me a bit about the plugin or choose from the options below:"

**Option A: Standard MVC Plugin**
Create a standard plugin with Admin UI and REST API support.

**Option B: Headless API Plugin**
Create a plugin focused entirely on REST endpoints with no Admin UI.

**Option C: Custom Setup**
I will ask you for specific details (Name, Slug, Tables, etc.).

*Wait for the user's response to proceed.*

### Once the goal is understood, gather the required configuration:

Confirm the following details with the user (suggest logical defaults if they chose Option A or B):
1. **Plugin Name:** (e.g., "My Awesome Plugin")
2. **Plugin Slug:** (e.g., `my-awesome-plugin`)
3. **Namespace suffix:** Antonella v2 namespaces look like `Antonella\[SUFFIX]` — confirm the suffix (e.g., `AWESOME` produces `Antonella\AWESOME`). **Each plugin must have a unique suffix** so multiple Antonella plugins can coexist.
4. **Data Strategy:** How will data be stored? (Options: `Custom Post Types`, `wp_options`, `Custom Tables` in `config/database.php`)
5. **Optional modules:** Blade templating (`php antonella add blade`), Eloquent-style models (`php antonella add model`), dump helper (`php antonella add dd`).

Present a summary and ask for **final confirmation** before running the setup commands.

---

## 🔄 Execution Protocol

Only proceed here **AFTER** the user has confirmed the configuration.

### 🧭 Phase 1: Clone the Antonella v2 Template

```bash
# Replace [plugin-slug] with the confirmed slug
composer create-project cehojac/antonella-framework-for-wp [plugin-slug]
cd [plugin-slug]
```

*(If Composer fails, clone manually `git clone https://github.com/cehojac/antonella-framework-for-wp [plugin-slug]` and run `composer install`)*

> [!NOTE]
> The template is a **project skeleton**: every plugin embeds its own copy of the framework runtime in `src/`. There is no shared package — updates to the engine are pulled per-plugin with `php antonella update:runtime`.

### 🧭 Phase 2: Configure Plugin Identity

Inside the `[plugin-slug]` directory:

1. Edit the plugin header in `antonella-framework.php` (name, slug, description, author, text domain). Rename the file itself to `[plugin-slug].php` if desired — the framework does not depend on the file name.

2. Apply the namespace — this rewrites the embedded runtime AND the template examples to the plugin's unique namespace:

```bash
# Replace [SUFFIX] with the confirmed suffix (PascalCase or ALLCAPS)
php antonella namespace [SUFFIX]
# Produces namespace Antonella\[SUFFIX] across ~30 files
```

> [!WARNING]
> Never skip the namespace step. Two plugins sharing the default namespace will collide fatally when active at the same time.

### 🧭 Phase 3: Generate Scaffolded Components

Generate components with the v2 console. All `make:*` commands accept `-e` / `--enque` to also register the artifact in `config/*.php` in one step:

* Controllers: `php antonella make:controller [Name]`
* Custom Post Types: `php antonella make:cpt [PostType] -e`
* Taxonomies: `php antonella make:taxonomy [Singular] --post-type=[cpt]`
* Services: `php antonella make:service [Name]`
* Models: `php antonella make:model [Name]`
* Options: `php antonella make:option [key] ["default value"]`
* Shortcodes: `php antonella make:shortcode [tag]:[Controller]@[method] -e`
* Widgets: `php antonella make:widget [Name] -e`
* Gutenberg blocks: `php antonella make:block [namespace/name] -e`
* WP-CLI commands: `php antonella make:command [Name] [short-code]`
* Hooks: `php antonella add:action [hook] [Controller@method] -e` / `add:filter` likewise

Install optional modules if requested:
* `php antonella add blade` / `add model` / `add dd`

Custom tables have no generator — write them by hand in `config/database.php` (see `database_standards.md`).

### 🧭 Phase 4: Create the Implementation Plan

Review the established configuration with `php antonella config:list` and generate an `implementation_plan.md` in the project root outlining the architecture mappings (Controllers to be built, Services needed, Data models). Save this file.

---

## 🏁 Quality Gates

- ✅ Agent asked for confirmation via options before executing commands.
- ✅ `php antonella namespace [SUFFIX]` executed successfully — namespace is unique per plugin.
- ✅ Artifacts registered in modular `config/*.php` (visible via `php antonella config:list`).
- ✅ `implementation_plan.md` generated.
