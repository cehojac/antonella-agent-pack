# Deployment Standards

> **Version**: 2.0.0
> **Context**: Production Builds & Distribution

The goal of deployment is to deliver a minimal, secure, and optimized version of the plugin to the production environment.

## The Production Artifact

A production-ready plugin must not contain development tools, tests, or sensitive environment configurations.

### The `build` Command
Antonella v2 provides the build engine:

```bash
php antonella build
```

**Automated Build Pipeline:**
1. **Dependency Optimization**: Runs `composer install --no-dev --optimize-autoloader` inside the packaged copy (your working tree is never mutated).
2. **Exclusion Sanitization**: Applies `.antonellaignore` — a gitignore-style manifest listing everything dev-only (`tests/`, `docker/`, `dev/`, `.env`, composer/npm metadata…). Generate the default with `php antonella ignore:init` and extend it per project.
3. **Artifact Compression**: Packages into `dist/[slug]-[version].zip` with the correct top-level plugin folder, ready to upload to any WordPress.

> [!WARNING]
> Never edit the zip by hand and never delete dev files from your working tree "for release" — the build pipeline does it reproducibly. If something dev-only ends up in the zip, the fix is a line in `.antonellaignore`, not manual surgery.

## Environment Parity (Docker)

To avoid "it works on my machine" bugs, develop and verify within the bundled Docker environment (`docker-compose.yaml` ships in the template).

- **PHP Version**: Must match the target production server (8.0+ required).
- **Verification loop**: build the zip, install it in the Docker WordPress with `wp plugin install --activate`, and confirm activation creates tables and registers the CPT/options before shipping.

## Pre-Flight Checklist

Before running `build` and shipping the ZIP:
- [ ] **Audit**: `php antonella doctor` (ideally `--plugin-check` in Docker) — zero unresolved High findings.
- [ ] **Tests**: `php antonella test` — green.
- [ ] **Versioning**: Update version in the main plugin file header and `readme.txt`.
- [ ] **Assets**: Run your build tool (npm/vite) to generate minified CSS/JS if applicable.
- [ ] **Zip inspection**: Open the artifact — no `tests/`, no `.env`, no dev dependencies in `vendor/`.
- [ ] **Clean install**: Activate on a fresh WordPress and uninstall once — confirm options are cleaned and tables behave per `drop_tables_on_uninstall`.

## Updating Existing Installations

Plugins embed their own copy of the framework runtime. When the framework publishes engine fixes, update already-generated plugins in place:

```bash
php antonella update:runtime        # pull canonical runtime, keep plugin namespace
php antonella update:runtime --dry-run   # preview first
```

Then rebuild and ship normally.
