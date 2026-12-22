# Architecture Standards

> **Version**: 2.0.0
> **Context**: Antonella Framework v2 — WordPress Plugin Architecture (MVC & PSR-4)

The Antonella Framework enforces a professional architecture used in modern PHP development to ensure that any WordPress project—regardless of size—remains maintainable and scalable.

## 1. Directory Structure (The v2 Standard)

All projects must follow this layout. The framework runtime ships embedded inside the plugin — everything under `src/` is namespaced uniquely per plugin (`Antonella\[SUFFIX]`).

```text
/
├── [plugin-slug].php     # Plugin bootstrap (headers + runtime init)
├── uninstall.php         # Uninstall entry point
├── src/
│   ├── Controllers/      # Request orchestration (Web, API).
│   ├── Models/           # Data persistence — base Model encapsulates $wpdb
│   ├── Services/         # Reusable business logic (The "Core" of your app)
│   ├── Widgets/          # WP Widgets
│   ├── Helpers/          # Utility functions and stateless logic
│   └── …                 # Embedded runtime (Install, Hooks, Security, …)
├── config/               # Modular registry — one file per concern
│   ├── actions.php       # add_action registry
│   ├── filters.php       # add_filter registry
│   ├── post.php          # POST mappings (automatic nonce verification)
│   ├── get.php           # GET mappings
│   ├── api.php           # REST routes
│   ├── cpt.php           # Custom Post Types
│   ├── taxonomies.php    # Taxonomies
│   ├── shortcodes.php    # Shortcodes
│   ├── menu.php          # Admin menu
│   ├── widgets.php       # Widgets
│   ├── blocks.php        # Gutenberg blocks
│   ├── options.php       # Plugin options (created on activation)
│   ├── database.php      # Custom tables + uninstall behavior
│   └── …
├── resources/
│   └── views/            # UI templates (Blade or PHP)
├── assets/               # Public-facing assets (JS, CSS, Images)
├── dev/                  # Local automation (batch.php) — never shipped
└── tests/                # PHPUnit — never shipped
```

## 2. Configuration Is Data, Not Code

v2 replaced the monolithic `Config.php` class with **plain PHP files returning arrays** in `config/`. Rules:

- Config files contain **data only** — no logic, no side effects.
- Callbacks reference classes IDE-navigably: `[Controllers\MyController::class, 'method']` — never concatenated strings.
- Register artifacts with the console (`make:* -e`) or edit the files by hand; both are equivalent.
- Inspect the active registry any time with `php antonella config:list`.

## 3. Standards & Compliance

- **Autoloading**: PSR-4 compliant (via Composer). No manual `include` for classes.
- **Coding Style**: PSR-12 (Extended Coding Style).
- **Namespacing**: Mandatory and **unique per plugin**. Prevents collisions — multiple Antonella plugins can coexist in one WordPress precisely because each embeds its runtime under its own namespace.
- **Guards**: Every PHP file in `src/` starts with `defined('ABSPATH') or exit;` after the namespace, except code the console must load outside WordPress (`src/Commands/`).

## 4. Separation of Concerns (SoC)

- **Thin Controllers**: Controllers only handle the "Delivery Mechanism" (HTTP, CLI).
- **Service Layer**: All business rules (calculating prices, sending emails, processing requests) live in Services.
- **Model Layer**: Models are the only ones allowed to talk to the Database.
