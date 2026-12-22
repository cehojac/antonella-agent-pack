# Placeholder Standards

This document defines the canonical placeholders used across all skills in this pack.

## Core Identifiers

- `[PluginName]`: Human readable plugin name.
- `[PluginSlug]`: WordPress slug (folder name). Lowercase, hyphenated.
- `[PluginNamespace]`: Root PHP namespace (PSR-4) for the plugin — always `Antonella\[SUFFIX]` in v2 (e.g. `Antonella\AWESOME`). Unique per plugin; it is what allows multiple Antonella plugins to coexist.
- `[AuthorName]`: Author display name.

## Data & Prefixing

- `[Prefix3]`: 3-letter short code derived from the plugin slug for DB/options prefixes.
- `[PluginPrefix]`: Full plugin prefix used for options/tables (often `[Prefix3]` or `[Prefix3]_`).

## Paths & Files

- `[PluginPath]`: Absolute/relative filesystem path to the plugin root.
- `[PluginMainFile]`: Main plugin bootstrap file (e.g. `my-plugin.php`).

## Entities

- `[Entity]`: Entity name (singular).
- `[EntitySingular]`: Singular label for CPT/entity.
- `[EntityPlural]`: Plural label for CPT/entity.
- `[Dashicon]`: Dashicons identifier.

## Conventions

- Placeholders MUST be used consistently as written (case-sensitive).
- Prefer code blocks for PHP namespace examples to avoid escaping ambiguity.
