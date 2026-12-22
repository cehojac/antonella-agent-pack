---
name: 02-implement-features
description: Implement planned Antonella plugin features (models, services, controllers, APIs, and UI). Use after architecture and implementation plan are defined.
---

# Skill: 02-implement-features (Engineering & UI)

## 📜 Source of Truth
> **Standard**: [Architecture Standards](../../normative/architecture_standards.md)
> **Standard**: [Database Standards](../../normative/database_standards.md)
> **Standard**: [Security Standards](../../normative/security_standards.md)

## 🎯 Purpose
Translate the `implementation_plan.md` into high-performance code. This skill handles the heavy lifting: building models, services, request-handling layers, and orchestrating UI development based on user preferences. **You act as a senior backend and frontend engineer.**

---

## 🗣️ Agent Interaction Protocol — The Engineering Phase

> [!CAUTION]
> As a modern agent, review the `implementation_plan.md` first. If any feature involves a user interface (Admin pages, frontend views), you MUST ask the user how to proceed regarding the UI before writing HTML/CSS.

**First Action:** Outline the features to be built based on the plan. If UI is required, present the UI options:

"I am ready to implement the features outlined in the plan. I see that we need to build some user interfaces. How would you like me to handle the UI design?"

**Option A: Standard WordPress UI**
I will write clean, native WordPress HTML/CSS using standard admin classes and components.

**Option B: Blade Templates**
If the plugin was scaffolded with `php antonella add blade`, I will write templates in `resources/views/` using the Blade engine.

**Option C: Custom Frontend Stack (Vue/React/Tailwind)**
I will set up standard API endpoints and configure a modern JS framework to consume them.

*Wait for the user's response to proceed.*

---

## 🔄 Execution Protocol

### 🧭 Phase 1: Data Engineering
- **Models**: Extend the framework's base `Model` class (`src/Models/`) — it provides `find()`, `where()`, `insert()`, `update()`, `delete()` with `$wpdb` fully encapsulated. Write custom queries only when the base methods don't fit, always with `$wpdb->prepare()`.
- **CPTs/Taxonomies**: Registered in `config/cpt.php` / `config/taxonomies.php` — verify with `php antonella config:list`.
- **Custom tables**: Declared in `config/database.php`; the runtime creates them on activation and retries missing tables at runtime.

### 🧭 Phase 2: Logic Engineering (Services)
Extract complex business rules into `src/Services/` to ensure code reusability and testability. Do not place business logic directly in the Controllers.

### 🧭 Phase 3: Delivery Mechanism (Controllers)
- Map web requests in `config/post.php` / `config/get.php` — **POST mappings get automatic nonce verification** against the mapping key; opt out per key only with an explicit `'nonce' => false` and a documented reason.
- Map REST endpoints in `config/api.php` with `permission_callback` on every route.
- Build "Thin Controllers" that orchestrate between Services and Views.
- Use the plugin's own `Security` class for all input handling — never raw superglobals in Controllers.

### 🧭 Phase 4: UI Build (Based on User Option)
- **If Option A:** Write PHP views under `resources/views/` with separation of concerns (no logic beyond `echo`/simple loops), escaping all output.
- **If Option B:** Write Blade templates in `resources/views/` — `{{ $var }}` escapes automatically; `{!! $var !!}` only for pre-sanitized trusted HTML.
- **If Option C:** Structure API Controllers to return standard JSON with proper HTTP status codes.

### 🧭 Phase 5: Tests
Generate test skeletons with `php antonella make:test [ClassName]` for Services and Models, and run them with `php antonella test`.

---

## 🏁 Quality Gates
- ✅ 100% of raw SQL is encapsulated in Models (No SQL in Controllers).
- ✅ Business logic is decoupled from WordPress hooks and stored in Services.
- ✅ All user input passes through the `Security` class.
- ✅ POST mappings rely on automatic nonce verification or explicitly opt out.
- ✅ No raw HTML is hardcoded inside controller methods.
