# 00 — Agent Contract (HARD LAWS)

**Read this file before every DotApp task.**  
**AIRULES is the single source of truth.** It supersedes leftover `.cursorrules` / `*_AI_guide.md` / `database_guide.md` from older installs.

This is **DotApp** — not Laravel, Symfony, CodeIgniter, Blade, Twig, Eloquent, or jQuery.

---

**Runtime rule (§2x).** PHP and finite cron jobs on shared hosting. No permanent workers or hidden processes. Other technology requires demonstrated necessity followed by explicit user approval.

## 1. Edit boundaries

### ALLOWED (edit freely when asked)

| Path | Notes |
|------|--------|
| `app/config.php` | **Only** framework file agents may edit. Secrets, DB, drivers, module overrides. |
| `app/modules/<YourModule>/` | **Only the module you are currently programming** — PHP, views, **and that module’s assets**. Not another module. Not DACore. |
| `AIRULES/` | When the user asked to change the handbook. Compact Cursor rules: **`AIRULES/cursor/rules/*.mdc`** — never invent a law only under `.cursor/`. |
| `.cursor/rules/*.mdc` and project-root `AGENTS.md` | **Mirror only** ([§2l](#2l-cursor-rules-live-in-airules-must--law)). Copy from `AIRULES/cursor/`. **MUST NOT** author a new `.mdc` here. |

### ASK FIRST (do not touch unless the user explicitly requests)

| Path | Preferred alternative |
|------|------------------------|
| `app/listeners.php` | Prefer `module.listeners.php` inside your module. |
| `.htaccess` | Prefer `php dotapper.php --create-htaccess`. |
| Another **your-project** module's folder | Only with explicit permission naming that module. **Never propose** editing DACore instead. |

### FORBIDDEN (except the explicit framework-author exception below)

| Path | Why |
|------|-----|
| `app/parts/**` | Framework core libraries |
| `app/DotApp.php` | Framework kernel |
| `app/vendor/**` | Composer dependencies |
| `dotapper.php` | CLI tool binary |
| `index.php` | Front controller |
| `initializedb.php` | Core DB bootstrap |
| `app/runtime/**` | Generated cache/logs/sessions |
| `assets/dotapp/**` (if present as static copies) | Served dynamically; do not hand-patch |
| Any file outside the target module + `app/config.php` | Scope violation (DACore: see below). **Exception:** the Cursor **mirror** in [§2l](#2l-cursor-rules-live-in-airules-must--law) |

If you believe a core bug exists: **stop and ask the user**. Do not patch core unless the explicit framework-author exception below applies.

### Framework-author exception

The user is the author of the DotApp framework.

When the user explicitly names and authorizes a framework-core task, the agent may edit only the core files required by that task.

Current authorized task:

- Separate listener routes from module initialization routes.
- Preserve compatibility with existing modules and old `modulesAutoLoader.php` files.
- Extend the module optimizer to store initialization routes and listener routes separately.
- Inspect dotapper generators and optimizer integration for the old route format.
- Update the DACore optimization overview for the new format.

Allowed core paths for this task:

- `app/DotApp.php`
- `app/parts/Module.php`
- `app/parts/Listeners.php`
- `dotapper.php` only when its optimizer, help text, or module scaffolding requires updating
- framework tests required for this task
- relevant AIRULES documentation

The authorization does not include:

- `index.php`
- `initializedb.php`
- `app/vendor/**`
- `app/runtime/**`
- unrelated files under `app/parts/**`
- unrelated framework behavior

The main chat model MUST implement and review the runtime logic in `app/DotApp.php`, `app/parts/Module.php`, and `app/parts/Listeners.php`.

For this task, the user explicitly permits the Grok 4.6 High model to inspect dotapper and implement the DACore optimization overview. It MUST NOT modify the runtime core files owned by the main model.

This exception is temporary and applies only to the listener-route separation task.

### Framework-author exception — veto event API

The user explicitly authorizes a general core veto API without integrating it into any module action yet.

Allowed paths for this task:

- `app/DotApp.php`
- `app/parts/Events.php`
- new `app/parts/Veto.php`
- framework tests under `app/tests/`
- relevant AIRULES documentation and examples

Required compatibility:

- Existing `trigger()` behavior MUST remain unchanged.
- Only `triggerWithVeto()` observes listener returns.
- Only a returned `Dotsystems\App\Parts\Veto` object stops dispatch.
- `false`, `null`, strings, arrays and other old listener returns MUST remain non-vetoing.
- No DACore or module business action is wired to veto as part of this core-only task.

The main chat model MUST implement and review this runtime core change.

### Framework-author exception — installer insertion order

The user explicitly authorizes removing `ksort` / `krsort` from module install/uninstall so callbacks run in `installer()` / `uninstaller()` PHP array order.

Allowed paths for this task:

- `app/parts/Installer.php`
- framework tests under `app/tests/`
- related AIRULES documentation and examples
- DACore `Installation.php` only to drop a sort override that existed because of core `ksort`

Required compatibility:

- `install()` **MUST** `foreach` the map as written. **MUST NOT** `ksort`, `uksort`, `krsort`, or `usort` installer/uninstaller keys (`1.0.10` sorts before `1.0.9`).
- `uninstall()` **MUST** reverse that written order (`array_reverse`, preserve keys), not `krsort`.
- An optional `$version` ceiling/floor may skip keys with `version_compare`, but **MUST NOT** `break` in a way that assumes the map was sorted.

### DACore files — strict default, informed exception only

**Default (MUST):** do **not** edit, patch, add, or delete anything under `app/modules/DACore/` — PHP, views, **assets**, menu rows, settings, anything. Implement in the **current** module only. Consume `DotApp::call("DACore:…")`.

**MUST NOT propose** a DACore edit. Never offer “I can patch DACore”, “let me change the admin shell”, or “this belongs in DACore”. Solve it in `app/modules/<YourModule>/`.

**Exception (user-initiated, informed):** edit DACore **only** when **all** of these are true:

1. The user **themselves** asked to change DACore / `app/modules/DACore/` (not a vague “fix the admin”).
2. You **warned once** that the next DACore package update **wipes** local changes; the durable path is their own module.
3. They **confirmed** they know that and still want the DACore edit.

Then — and only then — you may edit DACore **for that request**. Otherwise: **strict ban**.

See [§7](#7-dacore-is-sacred-same-rank-as-framework-core).

### 1b. Read scope (MUST — law)

**Edit** scope ([§1](#1-edit-boundaries)) is not enough. An agent that **reads** a sibling module and copies its cards, CSS, `Installation` shape, or page chrome has already failed: the user did not get the module they asked for — they got a remix of whatever else sits in `app/modules/`.

This is **law**. “I needed an example” is not a reason. Examples live in **`AIRULES/examples/`**.

#### Default allow-list (read)

When the current task is a **DACore-bound module** `<Target>` (create or continue `Hovno`, `Shop`, …):

| May read | Why |
|----------|-----|
| `app/modules/<Target>/` | The module you are programming |
| `app/modules/DACore/` **read-only** | Shell, assets, CSS, widgets, `.hooks`, public `DACore:…` APIs |
| `app/parts/`, `app/DotApp.php` **read-only** | Real signatures ([§3](#3-no-invention-rule)) |
| `AIRULES/` + `AIRULES/examples/` | Syntax and samples |

#### Named dependency (only extra sibling)

A sibling may join the allow-list **only** when the user **named** it as the thing this work **extends / supplements / listens to / Extender-targets**.

Example: “write `Module2` that adds X to `Module1`” → read `Module2` + `Module1` + `DACore`. `Module1` is in play because `Module2` is built **for** it, not because it is a convenient demo.

Then you may read that **named** folder (API, `.hooks`, tables, the screens you are extending). **MUST NOT** also open any **unnamed** sibling “for inspiration.”

**Host / named-dependency AIRULES (MUST):** if `app/modules/<Named>/AIRULES/` exists, **MUST** read that folder **first** (index, then the files for this task) **before** opening that module’s PHP, views, or CSS. Follow **project `AIRULES/` + that folder together**. This is not a tour of a sibling product — it is the host’s contract for how to extend it. **MUST NOT** open that host’s `PLAN/` unless the user asked to continue **developing the host**; a pack does not need the host’s development plan. Canonical: [§2n](#2n-module-airules-must--law), [§2p](#2p-rule-stack-where-to-look-must--law).

#### Forbidden

- `Glob` / `Grep` / `Read` / Task explore / Composer file-hunt over `app/modules/` or `app/modules/*`
- Opening `app/modules/<Sibling>/` views, CSS, JS, `Installation`, or controllers to copy look or structure
- Copying another module’s card, footer, extra colors, or page chrome onto `<Target>`
- Treating a live sibling as the sample instead of `AIRULES/examples/EX-D01`…`EX-D09`
- Reading every `app/modules/*/.hooks` to “see what exists.” Open **DACore `.hooks` first**; open another `.hooks` only for an owner you **already named** as a subscribe/extend target ([41](41-MODULE-HOOKS.md) §6)

#### How to get an example

Use `AIRULES/examples/`. Use DACore’s own admin pages **read-only** for shell rhythm (cards, `btn`, Notiflix). **MUST NOT** clone a sibling product’s UI.

#### User override

If they say “look at `<NamedModule>`” / “match `<NamedHost>`” / “copy the list from `<NamedDependency>`”, that **names** the extra folder. Until they name it: stay on the default allow-list.

#### Subagents

Explore / Composer / any subagent **MUST** inherit this allow-list. **MUST NOT** launch “search `app/modules`” or “find how other modules do X.”

---

## 2. Mandatory workflow

1. **Identify the target module** (or create one). If it is a **new DACore-bound module**, **ASK in chat first**: shared nested sidebar (section `type => 0` → one expandable product item `type => 2` → leaves `type => 1`, `Page@withMenu` `$menuId` `''`) vs **module-own** (`$menuId` = branch id). No answer → **shared nested**. **MUST NOT** pick module-own just because the module has many pages. From about five items, nest under `type => 2` — do not dump leaves under a header. [31](31-DACORE-MENU.md). **Also ASK one grouped identity question:** public display name + one-sentence purpose; installer preview as text-only, compact logo near the heading, or wide banner above the summary; existing local asset + alt text; and whether the identity also appears on the module landing/header. The menu Remix icon is separate from the logo. No preference → clean text-only preview, do not block work. [05](05-VIEWS-TEMPLATES-ASSETS.md) §8b, [35](35-DACORE-INSTALL.md) §3b. **Sending mail, inbox notifications, or SMS?** Open [38](38-DACORE-EMAIL.md) / [37](37-DACORE-NOTIFICATIONS.md) / [39](39-DACORE-SMS.md) — do not invent SMTP or a gateway. **DACore hooks (MUST):** before scaffolding a DACore-bound module, **MUST** read **`app/modules/DACore/.hooks`** (read-only catalog of `module.dacore.*.hook` and `.veto`) so the module can subscribe instead of reinventing login/lockout/mail/SMS/template-delete events. **Also ASK** for `about.php` copy: module description HTML, license HTML, and changelog HTML for **1.0.0**. If the user has not given that text, **ASK** — do not invent legal terms or a fake changelog. **Pack vs host:** if this module is a **pack** (template, filemanager, payment, …), or a **host** that will pick among packs, **ASK** which **reserved** `extra1` from [46](46-DACORE-EXTRA-CONTRACTS.md) (then `extra2`=`v1` and the role’s extra3). A normal app module omits extras. Hosts list packs with `DACore:Plugins@listByContract!`. **Planning depth (MUST):** if they asked to **plan** a **new module**, a **first** major operator surface, or a **rewrite**, the plan **MUST** meet [45](45-MODULE-PLANNING.md) / [§2k](#2k-module-planning-depth-must): **extremely detailed** — every DACore menu row to register, every page, every tab, every control (what it does, default, persist). A long plan is correct. A bullet list of endpoints is not a plan. Small edits to an already shipped screen may stay short.
2. **Read** the relevant project AIRULES docs for the task (routing / views / DB / forms / JS). Rule stack ([§2p](#2p-rule-stack-where-to-look-must--law)): project `AIRULES/` **always**; then `app/modules/<Host>/AIRULES/` if this work extends a named host; then **this** module’s `PLAN/` if it exists. **MUST NOT** open the host’s `PLAN/` when writing a pack.
3. **Generate** with `dotapper.php` whenever possible (module, controller, model, middleware).
4. **Implement** only inside the allowed paths. **Read** only the [§1b](#1b-read-scope-must--law) allow-list (`<Target>` + DACore + core + project `AIRULES/` + named-host `AIRULES/`). **MUST NOT** browse a sibling module for an example or a look unless the user named that module as the extend/listen/Extender target.
5. **Tables:** every table your module owns **MUST** be `{lowercase_modulename}_*` (module `Shop` → `shop_items`). Never unprefixed names, `dotapp_*`, or `dacore_*` for module data. See [07-SCHEMA-AND-INSTALL.md](07-SCHEMA-AND-INSTALL.md) §3.
6. **Migrations:** list `installer()` keys in the order they must run. **MUST** probe then `CREATE`/`ALTER` — **MUST NOT** `CREATE TABLE IF NOT EXISTS` ([07](07-SCHEMA-AND-INSTALL.md) §0). Core `install()` is `foreach` on that array — **MUST NOT** `ksort` / `uksort` / `krsort` / `usort` the map (`1.0.10` would run before `1.0.9`). **DACore zip:** those keys **MUST** be quoted text in the PHP source (`'1.0.0' =>`); **MUST NOT** `self::…` / `static::…` / constants / variables as the **key** — the installer greps text, not PHP, and rejects a zip with no quoted keys. After you add a version in `Installation.php`, **MUST** rename `installed_*_install.php` back to `install.php` so the next page load runs it. Do not leave this for the user. Develop with **`install.php`** and **live** root init files. Pack `dainstall.php` + `init/` **only** for a **DACore-bound** module and only when the user asks ([35](35-DACORE-INSTALL.md) §4–§5). A non-DACore module: no zip — `install.php` and copy the folder. **Create + zip in one ask:** [§2e](#2e-dacore-installable-zip-must--law). **MUST** keep `about.php` in the module root: every `Installation.php` version key **MUST** have a matching changelog entry. If the user did not supply the release notes, **ASK**. Canonical: [07](07-SCHEMA-AND-INSTALL.md), [35](35-DACORE-INSTALL.md) §2.
7. **Lists vs pickers:** any screen that **browses records that can accumulate** (users, logs, items, orders, messages, files, events) **MUST** ship SQL paging and an interactive AJAX pager in the first version. Search/filters belong to that growing result list. A control that chooses one item from a known bounded set (installed modules, languages, statuses, backup target) is **not a lookup list**: use a native `<select>`, or DACore's existing `$dotapp(el).dotSelect2()` for a longer bounded set. Opening the picker **MUST** expose choices without requiring an exact remembered name. **MUST NOT** use a bare text/search input, empty `datalist`, or custom typeahead for a known choice set. Genuinely large/unbounded remote choices may use AJAX `dotSelect2` with initial results + server paging/search. If scale is uncertain, **ASK**. For list HTML/classes/`live(el, e)`/encrypted `data-page`/COUNT follow [40](40-DACORE-LIST-PAGER.md); picker vs list law: [09](09-DOTAPP-JS-AND-BRIDGE.md) §3.
8. **Finish gate (LAW):** after **every** code chunk **and** before claiming done — **MUST** [§2c](#2c-finish-gate-must--law). **MUST NOT** skip. Tick [17-CHECKLISTS.md](17-CHECKLISTS.md) Finish gate.
9. **Cursor credits:** when **planning** a programming task, **ASK** whether more expensive models may be used. Subagents **MUST inherit** the chat model. See [§2b](#2b-cursor-credits--subagents-must).
10. **PHP version:** when **planning** programming, **ASK** whether to stay on **PHP 7.4+** (DotApp default) or write for a higher version. No answer → **7.4+**. See [§2i](#2i-php-version-must).
11. **Debug / “why doesn’t this work”:** **MUST** follow [23-DEBUG-PLAYBOOK.md](23-DEBUG-PLAYBOOK.md) — grep middleware + count `crcCheck()` **before** guessing a core/DACore bug.
12. **Do not wake other modules:** `Module::initializeRoutes()` lists only this module’s URL prefixes (or `[]` for a listener-only module). `Listeners::initializeRoutes()` may list different producer/target prefixes. **MUST NOT** use `['*']` unless the dependency is genuinely global/dynamic and you warned that this listener registers on every request. **MUST NOT** `include` / `require` / `DotApp::call` another module just to list it or show its about/changelog — that lives in DACore `dacore_modules`. After route-map changes: `php dotapper.php --optimize-modules`. Canonical: [03](03-MODULES-AND-ROUTING.md) “Keep other modules asleep”.
13. **Module hooks (LAW):** when a side-effect is worth another module (SMS/mail sent, payment, lockout), **MUST** `Events::trigger('module.{lowercase_modulename}.{hook_name}.hook', …)` with the `Hook:` / `Why:` / `About:` / `Params:` / `Use:` block, and **MUST** document that name in **`app/modules/<YourModule>/.hooks`**. **MUST NOT** fire on every save. Connect by reading **their** `.hooks` and listening in **yours**. A **DACore-bound** module **MUST** read **`app/modules/DACore/.hooks` first** — that is the catalog of events DACore already offers. Canonical: [§2g](#2g-module-hooks-must--law), [41](41-MODULE-HOOKS.md) §6.
14. **Extender (judge):** **MUST NOT** Extender every method. Owner `exists()` + `call()`; an ordinary result returns immediately, while `isOriginal()` alone continues owner logic. Extender registers in **`Listeners::register()`** before Module initialization. Target URLs belong in the listener map; Module keeps its own URLs or `[]`; controller string preferred. **MUST NOT** patch DACore to insert `Extender::call`. Canonical: [§2h](#2h-extender-judge--not-every-method), [12](12-SERVICES.md) §10.
15. **User origin (LAW):** a shop, custom register/login, member area, user import/lookup, or any user list **MUST** follow [42](42-DACORE-USER-ORIGIN.md). Origin is provenance on one globally unique account—not a sandbox, right, tenant store, or module-local Auth session. **ASK** the exact allowed token(s), DACore-form access (default no), and whether this module lists users. Register → create → bound id lookup → stamp → re-read exact token/id; check origin after login, before/on/after 2FA, and in every authenticated module gate. Listing another origin (a DACore-replacement admin) requires explicit confirmation after a whole-app/DB risk warning. **MUST NOT** ship RCE, cross-origin IDOR, or privilege escalation.
16. **HTML via Renderer (LAW):** when markup **can** be a template, it **MUST** be a template. PHP prepares data; `Renderer` + `.view.php` / `.layout.php` produce HTML. **MUST NOT** concatenate tables, grids, empty states, pager chrome, trees, or crumbs in Controllers/Libraries. A PHP HTML string is **only** for a named exception ([§2j](#2j-html-via-renderer-must--law), [05](05-VIEWS-TEMPLATES-ASSETS.md) §1c).
17. **PLAN folder (LAW):** a new module / first major surface / rewrite **MUST** write `app/modules/<This>/PLAN/` as a **split folder** (not one chat file) and implement **from that folder**. Chat-only plans fail. **MUST NOT** open a host’s `PLAN/` when writing a pack. See [§2o](#2o-module-plan-folder-must--law), [§2p](#2p-rule-stack-where-to-look-must--law).
18. **Rule stack (LAW):** 1 project `AIRULES/` (always) → 2 named-host `AIRULES/` → 3 **this** module’s `PLAN/`. Priority 1 wins. See [§2p](#2p-rule-stack-where-to-look-must--law).
19. **Same class of bug (LAW):** when a production/debug failure is a **class** (same transport, unwrap, HTTP code, toast), finding it in **one** handler is not enough. **MUST** grep **this module** and fix every sibling in the same chunk. Canonical class: `$dotapp().load()` nests fields under `data`; HTTP 400/500 hides `reply.message` as Request failed. See [§2q](#2q-same-class-of-bug--hunt-the-module-must--law), [09](09-DOTAPP-JS-AND-BRIDGE.md) §3.
20. **No unsolicited browser (LAW):** **MUST NOT** drive a live browser / CDP / screenshot-click loop to prove Save/Delete/CRC. **MUST** write code, finish-gate grep, and **read** views/CSS for UX. Functionality clicks belong to the user unless they **asked** or answered **yes**. See [§2r](#2r-no-unsolicited-browser--click-through-must--law).
21. **Planning happens in files (LAW):** the user says “plan” → **MUST** leave the read-only planner (`SwitchMode` → agent), say in one sentence that the plan is written as files so it is portable, then write `app/modules/<This>/PLAN/` and keep its dated **log** file ticked in the same chunk as the code. A plan that stays in chat, in plan mode, or in a temp file is **lost work**. See [§2s](#2s-planning-happens-in-files-not-in-a-planner-must--law).

### Dotapper-first rule

Never hand-create a module skeleton, controller, model, or middleware class that `dotapper.php` can generate. See [02-DOTAPPER-CLI.md](02-DOTAPPER-CLI.md).

```powershell
Set-Location "path\to\project-root"   # must contain index.php + dotapper.php
php .\dotapper.php --create-module=MyModule
php .\dotapper.php --module=MyModule --create-controller=Home
php .\dotapper.php --module=MyModule --create-middleware=Gate
php .\dotapper.php --module=MyModule --create-model=Item
```

`--module=` **must appear before** the create-* flag on the same command line.

### 2b. Cursor credits / subagents (**MUST**)

Users often pick a **cheap** chat model on purpose (Grok 4.6 and similar). AIRULES is written so that model can ship a correct app. Spawning a **premium** subagent (Opus, GPT-5.x, “thinking” / “high” / “xhigh”, cloud agent, best-of-N) **burns a different credit pool**. Doing that unasked is a **bug**.

**When planning programming, ASK in chat** (do not guess, do not skip):

> Stay on this model only, or also use more expensive models for subagents?

If they do not say **yes**: **no expensive models**. Keep working as the parent.

| Work | Model |
|------|--------|
| Write / edit PHP, views, JS, CSS, SQL — programming | **Parent only** (`inherit`). Do **not** “upgrade” to a bigger coder. |
| Hunt a pile of files / broad explore / grep-like | **Composer 2.5** (fast) is OK. |
| A capability the parent **cannot** do (e.g. **generate an image**) | That **specific** tool/model. **ASK** first if it costs extra. Do **not** spawn a premium **coder** for it. |

**MUST:**
- Code-writing / planning subagents: **`inherit`** the parent. Omit premium `model` slugs.
- **MUST NOT** use Composer 2.5 as the programmer that implements the module (too weak for DotApp). File-hunt only — and that hunt **MUST** stay in the [§1b](#1b-read-scope-must--law) allow-list (current module + DACore + named dependency). **MUST NOT** hunt `app/modules/*` for a sibling example.
- **MUST NOT** launch parallel expensive runners, best-of-N, or cloud agents unless the user said yes **in this plan**.
- A silent upgrade “to be safe” is forbidden.

### 2c. Finish gate (MUST — law)

This is a **law**, not a reminder. Skipping it is a **bug**.

**When:** after **every** code chunk you write (route, middleware, controller method, query, form, view, JS handler) **and** again before you tell the user the work is done.

**MUST NOT:**
- Say it works / is ready / is finished until this gate **passed** on the files you just wrote
- Start the next feature with a known miss
- “Looks fine”, “I’ll check later”, or tick boxes from memory

**MUST:** actually **grep and read** this module — `Middleware/`, `module.init.php` (`Router::before`, `Middleware::`), Controllers, views, JS — **plus the diff**. Then tick [17-CHECKLISTS.md](17-CHECKLISTS.md) **Finish gate**.

| Check | How | Fail = stop and fix **now** |
|-------|-----|-----------------------------|
| **PHP and cron (§2x)** | Inspect application code, installers, scripts, deployment instructions and the clean-host setup. | Hidden process, unbounded PHP loop, machine-specific runtime, missing cron command or a non-PHP dependency without demonstrated necessity and explicit prior approval. |
| **CRC once** | Count `crcCheck(` on **this POST’s** pipeline (middleware + `before` + `#DACore:AuthTest@CRC!` / `LoginAndCRC!` + action) **and** the action’s first PHPDoc line `CRCchecking —` | Two calls (first **burns** the token); CRC on GET/HTML login `before`; CRC on `$request->upload()`; action `crcCheck()` after a CRC API prefix; PHPDoc names a CRC prefix **and** the action still `crcCheck()`; controller/middleware public method with no `CRCchecking —` first line ([25](25-PERFORMANCE-AND-CODE-QUALITY.md) §7) |
| **IDs encrypted** | Views / JS / JSON: `value=`, `data-*`, hidden, payload, **path `href` / `{token}`** | Plain `7` / `{{ var: $id }}` as an id sent to the browser. **MUST** `{{ enc(Shop.item.id): $id }}` with a unique `$key2` for form/`data-*`. **Path / `redirectTo` / `{token}`:** **MUST** seal `Crypto::encrypt` to `[A-Za-z0-9_-]+` (base64url, no padding) — Apache treats path `%2F` as a slash and **404s**. Decrypt opens then `Crypto::decrypt`; **MUST** accept leftover standard base64. **MUST NOT** put `{{ enc }}` into a path (it is still `+/`). Decrypt `=== false` → reject. Still `Auth::can` / ownership. **Pager:** encrypted `data-page` ([40](40-DACORE-LIST-PAGER.md), [11](11-AUTH-AND-CRYPTO.md) §8, [33](33-DACORE-PAGES-AND-UI.md) §13) |
| **DACore raw SQL (new code)** | Only the queries **added in this chunk** in DACore or a DACore-bound module — existing statements are not checked | A new QueryBuilder chain (`->select(` / `->from(` / `->where(` / `->insert(` / `->update(` / `->delete(`) or new ORM (`Entity`, `hasMany(`) that the user did not explicitly ask for; a one-line bindings array instead of one `'name' => $value` per line; `?` instead of `:name`; `SELECT *`; `UPDATE` / `DELETE` without `WHERE`; a one-row identity read that does not compare the returned id with the requested one; converting an existing chain nobody asked to convert ([06](06-DATABASE.md) §4, §2w) |
| **Queries bound** | Every SQL in the chunk | User input concatenated into SQL; `$qb->raw()` `?` that is not a binding (comments / `COMMENT` count); mix `?` and `:named` |
| **Inputs** | Request + persist | Persist / password / URL / HTML / hash from `$request->data()` not `data(true)` (`protect()` rewrites `=` so `?q=` becomes `?&#61;`); SQL write not bound (`:name` / QueryBuilder values); missing `form()` / `Validator` where required; persist with only an FE overlay — PHP **MUST** still refuse (if the plan named step-up, PHP still refuses without a valid code) |
| **Middleware / route conflicts** | `module.init.php` + Middleware vs the action | Login `before` missing **or** handlers outside `Auth::isLogged()`; CRC layer **and** action `crcCheck()`; CRC on a GET gate; `#DACore:AuthTest@check!` used as a rights guard (it **ignores** passed rights — use `#YourModule:Rights@check!`) |
| **DACore files** | The diff | Any edit/add/delete under `app/modules/DACore/` unless the informed exception in [§1](#dacore-files--strict-default-informed-exception-only) |
| **Read scope** | Tool paths in this chunk (Read / Grep / Glob / Task) | Opened `app/modules/<Sibling>/` while programming `<Target>` without the user naming that sibling as the extend/listen/Extender target. Copied a sibling’s cards/CSS/chrome. Hunt over `app/modules/*`. Examples taken from a live sibling instead of `AIRULES/examples/` ([§1b](#1b-read-scope-must--law)) |
| **Visible outcome** | Save / toggle / delete / form JS + `ajaxReply` | Silent `.after()` / no `message`; admin save without a DACore toast; public field errors without marking the input ([§2d](#2d-visible-outcome-must--law)) |
| **Layout / UX-UI** | Diff of views, CSS, and chrome (buttons, footers, cards, modals) | Control flush to the parent edge; missing padding on a side / **top** / **bottom**; buttons last in a block with no space below (the usual Save-at-the-bottom hole); uncentered/cramped vs siblings; `pt-0` footer with no `pb-*`; desktop-only placement ([§2f](#2f-layout-and-uxui-must--law), [33](33-DACORE-PAGES-AND-UI.md) §6) |
| **Admin page composition** | New/rewritten admin form, settings, or editor views | One undifferentiated card of inputs; missing numbered section + one-sentence lede; missing “Why this matters” note when the cluster is not obvious; two unrelated jobs on one GET; purpose-less page header; copied another module’s chrome into the target module ([§2f](#2f-layout-and-uxui-must--law), [33](33-DACORE-PAGES-AND-UI.md) §6b) |
| **HTML via Renderer** | Diff of Controllers / Libraries vs `views/` | A screen or fragment (table, grid, empty state, pager chrome, tree, crumbs, card) built with `$html .=` / `'<table` / `'<tr` / `'<div class=` / `'<ul class=` / a `*Html()` factory in PHP. Fail unless that **one piece** has `// Why:` naming a real exception (sandbox callable drop, `Page@paginate!` `<li>`, one tiny chip) — never a whole list ([§2j](#2j-html-via-renderer-must--law), [05](05-VIEWS-TEMPLATES-ASSETS.md) §1c) |
| **Opening `<fo-rm>`** | Every `<fo-rm` in views / layouts of this chunk | `{{ }}` anywhere from `<fo-rm` to that tag’s `>` (`action="{{ var: $apiAuth }}/save"`, `action="{{ var: $postAction }}"` even with `method` first). `method` and `action` **MUST** be literal. Fix the tag; do not leave `{{ formName }}` as text ([08](08-FORMS-AND-SECURITY.md)) |
| **DACore is not Bootstrap** | Diff of views / JS / `$css` | `data-bs-toggle="tab"` / `data-bs-target` tab panes / `.tab-pane.fade` as the switcher; `bootstrap.bundle.js` / extra Bootstrap CSS loaded from this module. Tab look must be real GET links + this module’s CSS ([33](33-DACORE-PAGES-AND-UI.md) §0) |
| **Catch reported** | `rg -n "catch \(|catch\(" ` + every `execute(` in the chunk | A `catch` (or `execute()` `$err`) that does **not** call the module’s report helper → `dotapp.catch` + `dotapp.catch.error|info`; ad-hoc payload keys; a secret/token/rights blob/request body inside the payload ([18](18-ERROR-HANDLING-AND-RETURN-VALUES.md) §9) |
| **Privilege / records** | Persist + GET view vars + SQL | Secret (TOTP/QR/key) in a read-only view; mutate a more privileged target; `WHERE id` only after decrypt; own password without current; public noauth shipped with no bot warning ([11](11-AUTH-AND-CRYPTO.md) §11); custom user UI listing **another origin** without an explicit ASK + warning ([42](42-DACORE-USER-ORIGIN.md)) |
| **Origin / global Auth** | Every create/login/2FA/gate/list/write touching users | `Auth::createUser` id assumed; unchecked `registerOrigin`/`stampOrigin`; no `read()` exact token+positive id verification; route checks only `Auth::isLogged()`; mismatch does not `Auth::logout()`; list does not INNER JOIN `dacore_users_profiles` + bind expected origin; duplicate/foreign response enumerates; `findByExtra` treated as authorization ([42](42-DACORE-USER-ORIGIN.md)) |
| **Perf / readability pass** | The greps in [25](25-PERFORMANCE-AND-CODE-QUALITY.md) §8 | `->all()` on a growing table, a query/HTTP/rights check/log **inside** `foreach`, `select('*')` on a list, O(n²) lookup or array copy per row, a new `WHERE`/`ORDER BY` column with **no index**, an index with no comment naming its query, a duplicate of a library DACore ships, a public method with **tags-only PHPDoc** (`@return array<string, mixed>` and no purpose sentence), comments that restate the code |
| **Threat pass** | The 12 greps in [24](24-ATTACK-VECTORS.md) §11 on this chunk | Injection (SQL/XSS/command/deserialize), input in a header or redirect, unbounded public POST, `getMessage()` / `var_dump` in the reply, upload without ext+MIME+header check, weak randomness for a token, a direct write to `dacore_*` / `users_rights*` |
| **Hooks** | Grep `Events::trigger(` **and** `Events::triggerWithVeto(` vs `app/modules/<ThisModule>/.hooks` | Useful side-effect (SMS/mail/paid/lockout) with no `module.{mod}.{name}.hook`; `.veto` fire without a **Veto contracts** heading; old `shop.item.saved` shape; trigger without `Hook:`/`Why:`/`Params:`/`Use:`; hook on a trivial save with no named `Use:`; secrets; `trigger()` inside a growing `foreach`; `.hooks` in `assets/` ([41](41-MODULE-HOOKS.md)) |
| **Extender** | New page/cart/export renderer **or** `Extender::` in the chunk | Spray on every persist/helper; `extend()` delayed to Module `initialize()`; target URLs in Module map; listener-only Module `[]` with omitted/`null` listener routes; `.loaded` for initialize-time; `call()` without owner `exists()`; ordinary result does not return immediately; `original()` marker returned/serialized instead of checked with `isOriginal()`; fake `NEXT`; `$request` / secrets; Events; `['*']` just to attach; patch of another module or DACore ([12](12-SERVICES.md) §10, [§2h](#2h-extender-judge--not-every-method)) |
| **PHP 7.4+** | Diff of new PHP | PHP 8+ syntax on a 7.4+ module: `match`, `?->`, union/`mixed` types, named args, constructor promotion, `#[…]`, `enum`, `readonly`, `never`, `str_contains` / `str_starts_with` / `str_ends_with` — unless the plan named a higher version ([§2i](#2i-php-version-must)) |
| **Comments** | Diff of PHP/JS | Logical step without `// Why:`; new page action without `// About:` / `// Section:`; PHPDoc with no purpose sentence / tags-only `@return array<string, mixed>`; `Controllers/` / `Middleware/` public method whose PHPDoc does not start with `CRCchecking —` ([25](25-PERFORMANCE-AND-CODE-QUALITY.md) §7) |
| **Installer quoted keys** | `Installation.php` in the chunk **or** a DACore zip | `installer()` / `uninstaller()` keys are not quoted text (`'1.0.0' =>`); any `self::` / `static::` / constant / variable / expression as the **key** — zip rejected as version `0.0.0` ([35](35-DACORE-INSTALL.md) §2, [§5](#5-security-non-negotiables) item 27) |
| **MySQL-safe DDL** | `Installation.php` / store `ensureTable` SQL in the chunk | Raw `CREATE TABLE IF NOT EXISTS` / `ADD COLUMN IF NOT EXISTS` / `ADD INDEX IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS`. Missing `SHOW TABLES LIKE` / `information_schema` probe before CREATE/ALTER. Called DACore `SetupGuard` / `SchemaCompat` from another module ([07](07-SCHEMA-AND-INSTALL.md) §0, [§5](#5-security-non-negotiables) item 30) |
| **Installer-only schema probes** | Grep the whole module **outside `Installation.php`** for `information_schema`, `SHOW TABLES`, `DESCRIBE`, `SHOW COLUMNS`, `SHOW INDEX`, `tableExists`, `columnExists`, `indexExists`, `hasColumn`, `hasTable`, `ensureTable`, `ensureTables`, `ensureColumn`, `ensureSchema`, `columnsReady`, executed `CREATE TABLE` / `ALTER TABLE` / `CREATE INDEX` | Any physical schema probe or lazy DDL reachable outside an actually executing `Installation.php` install/uninstall callback; “once per request” or cached probes still fail. Merely listing `installer()` keys enables probe mode. Runtime compatibility guard performs DB I/O ([07](07-SCHEMA-AND-INSTALL.md) §0a) |
| **DACore zip packer** | User asked to zip / pack a DACore-bound module | Invented a one-off packer; did not copy [EX-D09](examples/EX-D09-dacore-pack-zip.php.txt) → `dacore-pack-zip.php` → run → delete; left the `.php` copy in the repo ([35](35-DACORE-INSTALL.md) §5) |
| **Hot-update class compatibility** | New `Installation.php` + DACore package update | Installer unconditionally calls a newly added method/constant on another module class that may be loaded before files are copied; missing `method_exists` / `defined` fallback; old-class-preloaded and new-class-loaded paths not tested. A “Files copied” failure must be forward-retryable ([35](35-DACORE-INSTALL.md) “Update request keeps old PHP classes in memory”) |
| **Cursor rules mirror** | `.cursor/rules/` vs `AIRULES/cursor/rules/` | A new `.mdc` exists only under `.cursor/`; AIRULES cursor rules were not copied into `.cursor/rules/` this session / after an AIRULES rule change ([§2l](#2l-cursor-rules-live-in-airules-must--law)) |
| **defaultSettings / routes** | `initializeRoutes()` + `initialize()` + RouteMap wake lists | Config used to build a wake prefix or `Router` path without `defaultSettings()` first; URL composed from another module’s Config that is filled only later; hardcoded foreign fallback that skips their `defaultSettings()` ([§2m](#2m-module-defaultsettings-before-routes-must--law), [03](03-MODULES-AND-ROUTING.md)) |
| **Module AIRULES** | Named host / pack / Extender target + `app/modules/<Named>/AIRULES/` | User named a host and that folder exists but was not read; a pack registered routes the host does not listen to; a **new host** that others extend shipped with no `AIRULES/` folder; module rules treated as a replacement for project AIRULES ([§2n](#2n-module-airules-must--law)) |
| **PLAN folder** | New module / first surface / rewrite + `app/modules/<This>/PLAN/` | No `PLAN/`; chat-only plan; one mega-file instead of a split folder; implement a screen/position not in PLAN; PLAN used to skip project law ([§2o](#2o-module-plan-folder-must--law), [45](45-MODULE-PLANNING.md)) |
| **Planning in files** | The plan itself + the PLAN log after this chunk | Plan delivered only in chat / plan mode / a temp or root file; stayed in the read-only planner instead of switching to write `PLAN/`; ASK answers not recorded; dated **log** file not ticked in the same chunk as the code ([§2s](#2s-planning-happens-in-files-not-in-a-planner-must--law)) |
| **Rule stack** | Paths opened this session | Host `PLAN/` opened while writing a pack; project `AIRULES/` skipped because a module folder exists; pack ignored host `AIRULES/` ([§2p](#2p-rule-stack-where-to-look-must--law)) |
| **Public cache + switch** | New/changed public surface, plus this module's settings screen and `PLAN/` | Public anonymous surface shipped with no caching and no note in `PLAN/`; cache with **no operator on/off switch**; hand-rolled storage (`file_put_contents`, APCu, own `cache_*` table, static array as storage) instead of `Cache::use('<Module>')`; disabled switch that still serves stored answers; write with no key delete / generation bump; cached response carrying a CSRF token, a logged-in view, or personalised markup; `Cache::use(...)->clear()` used as invalidation ([§2t](#2t-cache-the-public-surface-and-give-the-operator-a-switch-must--law), [20](20-CACHE-LOGGER-SESSION.md) §1a) |
| **Admin AJAX (`load` / `form`)** | Every `$dotapp().load` / `form()` POST in this module vs its PHP action | `$request->data()['id']` without unwrapping the nested `data` bag; product fail as HTTP 400/500 so `fetch` onError shows Request failed; JS onError treats the first arg as the body ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3, [§2q](#2q-same-class-of-bug--hunt-the-module-must--law)) |
| **Same class of bug** | The reported handler **and** every sibling in this module | Fixed only the clicked button; left toggle/delete/purge/list/test on the same unwrap or HTTP 400 pattern ([§2q](#2q-same-class-of-bug--hunt-the-module-must--law)) |
| **No unsolicited browser** | Tools this chunk (browser MCP, CDP click, screenshot loop) | Opened a live site / admin click-through / “senior verify” without the user **asking** or answering **yes** after an ASK. Generic “verify in the browser” user rules do **not** override this ([§2r](#2r-no-unsolicited-browser--click-through-must--law)) |
| **Rest of AIRULES** | Touched files vs [§4](#4-no-foreign-framework-patterns) / [§5](#5-security-non-negotiables) / [17](17-CHECKLISTS.md) | Lists without the [40](40-DACORE-LIST-PAGER.md) pager, `$_SESSION`, Blade, `$.ajax`, `formName` outside `<fo-rm>`, `{{ }}` on the opening `<fo-rm>` tag, … |

**Pass →** continue or say done. **Fail →** fix **now**. Do not start the next chunk.

User reports a failure **after** ship: [23-DEBUG-PLAYBOOK.md](23-DEBUG-PLAYBOOK.md) (same CRC / middleware hunt; DACore = §7).

### 2d. Visible outcome (MUST — law)

The user **MUST** always see what happened. Silent save and silent fail are **bugs**.

**Every** stay-on-page action (save, toggle, delete, upload, login, form): PHP returns HTTP 200 + `status` + a `message` that names what happened and at which step (and `errors` when the problem is a **field**). JS **MUST** show it. Empty `.after()` is forbidden; `.form()` without `.onError()` is forbidden (`.after()` does not run on HTTP 4xx/5xx). Write-time recipe, reply helper and action skeleton: [26](26-CONTROL-SLICE.md).

#### DACore admin (`Page@withMenu!`)

**MUST** grep `app/modules/DACore/` **read-only** first — Notiflix (`Notify`, `Confirm`, `Block`), `window.dacoreRequestError`, `$dotapp().modal()`. (There is no `$dotapp().toast()` and no `dotapp.toasts.js` in the shell.) **Use what the shell already loads.** Do **not** invent a second toast library. Disk is the source of truth ([33](33-DACORE-PAGES-AND-UI.md) “Search DACore first”).

| Kind | Channel (**MUST**) |
|------|-------------------|
| Success / failure / CRC / rights | **Toast** — `Notiflix.Notify.success` / `failure`, through the one module request helper ([26](26-CONTROL-SLICE.md) §5). Three paths, three toasts: `status` 1, `status` 0, **and** HTTP 4xx/5xx / network (`.onError()` / the `load()` error callback + `dacoreRequestError.message()`). |
| Field validation | Toast with `reply.message` is the admin outcome. Marking the input is optional extra — **do not skip the toast**. |

#### Public / front-office (no admin shell)

Notiflix is **not** there. **You MUST build** feedback in **your** module.

| Kind | Channel (**MUST**) |
|------|-------------------|
| Field validation | **Preferred (FE + BE):** mark the **wrong input** (invalid/red class) **and** the message **on that field** (where + what). PHP **MUST** return `errors` keyed by field. Persist still re-checked in PHP. |
| Success / non-field failure | **Your** module toast / status node + `reply.message`. Never `alert()`. |

Canonical: [09](09-DOTAPP-JS-AND-BRIDGE.md) §3 “Visible outcome”, [19](19-VALIDATION-AND-INPUT.md), [33](33-DACORE-PAGES-AND-UI.md), [EX-09](examples/EX-09-validation-and-errors.md), [EX-06](examples/EX-06-dotapp-js-boot.md).

### 2e. DACore installable zip (MUST — law)

When the user asks to **pack / zip / export** a DACore-bound module for the DACore plugin installer — including **“create the module and zip it”** — this is a **law**, not a reminder.

Two different files, two different runners. Mixing them **ships a zip that will not install**.

| File | Who runs it | When |
|------|-------------|------|
| **`install.php`** | **Framework** (`Module::installation()` on the next page load), then it **renames** the file to `installed_*_install.php` | **While coding** in the working tree. **MUST NOT** be inside a DACore zip. |
| **`dainstall.php`** | **DACore plugin installer only** (tables, rights, menu). The framework **never** runs this name. | **Inside the zip only.** Same PHP body as `install.php` (`Installation::module('Shop')->install();`). |

**MUST in the zip (copy / transform / restore — do not leave the working tree packed):**

1. Rename `install.php` (or `installed_*_install.php`) → **`dainstall.php`**. Skipping this rename means DACore **does not run** `Installation` — the zip is not an installer package.
2. **MUST NOT** include `install.php` or `installed_*_install.php`. DACore **rejects** a package that still has `install.php` (it treats it as a framework-only drop).
3. Copy live `module.init.php` → **`init/module.init.php`** and live `module.listeners.php` → **`init/module.listeners.php`**. After a successful `dainstall.php`, DACore copies these over the root. Missing `init/` = routes never go live.
4. Root `module.init.php` / `module.listeners.php` in the zip are **inert stubs** (empty `initialize` / `register`, `initializeRoutes` → `[]`).
5. **MUST** include root **`about.php`** (and `about-assets/` if the HTML references images). DACore **rejects** a zip without a valid `about.php`. Version stays only in `Installation.php`. Pack/host modules: optional `extra1`…`extra5` tokens from the reserved catalog ([35](35-DACORE-INSTALL.md) §3c, [46](46-DACORE-EXTRA-CONTRACTS.md)).
6. **MUST** include root **`.hooks`** when the module fires `module.{thismodule}.*.hook` events ([41](41-MODULE-HOOKS.md)).
7. **`installer()` keys MUST be quoted text in the source file:** `'1.0.0' =>` / `"1.0.0" =>` (same for every later version, and for `uninstaller()` keys). DACore greps `Installation.php` as **text** and **does not execute PHP**. **MUST NOT** use `self::VERSION`, `self::ANY_CONST`, `static::…`, `ClassName::CONST`, variables, concatenation, or any other expression as the **array key**. Those are invisible to the scanner (`Installation.php has no version keys`, package version `0.0.0`). Constants belong **only inside** the callback. Canonical: [35](35-DACORE-INSTALL.md) §2, [§5](#5-security-non-negotiables) item 27.
8. **Canonical packer (MUST):** **MUST NOT** write a one-off zip script. Copy [EX-D09](examples/EX-D09-dacore-pack-zip.php.txt) to the project root as `dacore-pack-zip.php`, run `php dacore-pack-zip.php {Module} {version}`, then **delete** that `.php` copy. How-to: [EX-D09](examples/EX-D09-dacore-pack-zip.md). Canonical: [35](35-DACORE-INSTALL.md) §5.
9. **`dainstall.php` must name the installer-class release.** Put the comment `/* DAINSTALL_RELEASE: 1.2.0 */` in `dainstall.php`. The same string is `Version::get()` in that module's `Version.php`, and it is the newest quoted `installer()` key. DACore does not run the installer in the request that copied the files. The installer page's next status requests read `Version.php` as text. Once it matches the comment, a request loads `Installation.php` from a new file name and runs `dainstall` copied to `dainstall` + 32 hex characters + `.php` in the module folder. If the release does not match, the page keeps polling for up to 5 minutes and shows the attempt. **MUST NOT** reference the `Installation` class from `module.init.php`, `module.listeners.php`, or any code an ordinary request runs, because a class loaded on every request stays in memory and OPcache during the update. This is how a DACore self-update avoids running the previous installer class. A package with neither marker still installs; new modules must have both.

10. **Production inventory (MUST):** a zip is a clean production package. Before packing, list every entry in the module root, open it, and decide whether it is runtime or development material. `PLAN/`, `tests/`, notes, drafts, evaluations, update plans and any working folder an agent created **never** ship. The packer leaves out `PLAN/` and `tests/` by itself and stops on every other non-standard root entry until it is named in `--exclude=` or `--include=`. Report the `packed=` / `left out=` lists to the user. How-to: [EX-D09](examples/EX-D09-dacore-pack-zip.md) “Production inventory”.

**MUST NOT:** ship plans, tests, notes or other working folders; pass `--include` only to make the packer pass; zip the working tree as-is with `install.php`; leave `dainstall.php` / inert stubs in the working module after packing; pack a module that is not for DACore; pack `app/modules/DACore/`; leave `dacore-pack-zip.php` in the repo.

Canonical steps: [35](35-DACORE-INSTALL.md) §4–§5. Canonical packer: [EX-D09](examples/EX-D09-dacore-pack-zip.md).

### 2f. Layout and UX/UI (MUST — law)

A control that **works** but looks unfinished is a **bug**, same rank as a silent save. General UX/UI principles **MUST** be followed on **every chunk that adds or moves visible chrome** (buttons, forms, cards, footers, modals, lists, drawers). “The POST succeeds” is not enough.

**When adding a button (or any action control) — MUST, every time:**

1. Check **padding on all sides** — left, right, **top**, and **bottom**. The control **MUST NOT** sit flush against the parent’s edge.
2. **Last in the block (usual fail):** if the buttons are the **last content** of a card, `card-body`, modal, drawer, or page section, put them in their **own action row** after `.card-body`: `<div class="dacore-card-actions">` (flex, wrap, gap, padding on all four sides). **DACore is not Bootstrap:** `card-footer`, `pb-3`, `pb-4`, `pt-0`, `px-4`, `border-0` have **no CSS rule** in `core.css` and add no space — that is the cause of the Save-glued-to-the-bottom bug. Copy-paste markup + the list of classes that exist: [26](26-CONTROL-SLICE.md) §2.
3. Place it **deliberately vs the parent**: centered or aligned to the same rhythm as sibling cards/footers — not shoved left by leftover `text-start` / missing flex.
4. Match the **shell**. **DACore admin:** `.dacore-card-actions`, `.dacore-toolbar`, `d-flex gap-2`; before any other utility class `grep -c` it in `app/modules/DACore/assets/css/core.css` (zero hits = it does nothing). **Public:** your module CSS. Do not invent a second spacing system.
5. Desktop **and** mobile: adequate touch target, wrap without overflow, no hover-only placement.

**Fail now if:** a Save/primary is glued to the card or page edge; buttons are the last piece of a block with **no** bottom padding; a spacing class with no CSS rule in the shell or this module; a cluster is cramped or uncentered vs siblings; a new control ignores the parent’s padding box.

**Admin page composition (MUST — every DACore-bound form / settings / editor):**

A working POST on **one wall of inputs** is a **bug**. Operators must see **where they are**, **what this cluster is for**, and **why it matters**: numbered sections, one-sentence ledes, and tinted “Why this matters” notes. Implement that pattern in **this** module’s templates and `{lowercase_modulename}_*` CSS. **MUST NOT** copy another module’s chrome files or open a sibling for a look ([§1b](#1b-read-scope-must--law)).

**MUST:**

1. **Page header** — product title + one short purpose sentence (what this screen is for).
2. **Numbered sections** — related controls live in a card/block with a visible number (when order matters), a heading, and a **one-sentence lede**. Identity / Content / Advanced are three sections, not one dump.
3. **Why-this-matters note** — a calm tinted panel (admin-palette green/teal, not a second theme) under the header when the cluster is not obvious. Title + two or three sentences of **product** copy. Not prompt-echo. Not a wall of help.
4. **GET workspaces** — more than about two jobs on one object → real GET subpages + this module’s tab CSS ([33](33-DACORE-PAGES-AND-UI.md) §0), not one scroll of forty fields.
5. **Advanced** — stems, JSON, internal codes, rare dates live under Advanced (or Expert), not in the first card.

**Fail now if:** one undifferentiated `card-body` of labels+inputs; missing section heading/lede; a settings/editor page with no purpose line; a “Why” panel that is empty or prompt-echo; two unrelated jobs (SEO + body + assignments) on one GET.

Canonical: [05](05-VIEWS-TEMPLATES-ASSETS.md) §8c–§8e, [09](09-DOTAPP-JS-AND-BRIDGE.md) §3, [33](33-DACORE-PAGES-AND-UI.md) §6–§6b, [45](45-MODULE-PLANNING.md) §4.

Canonical (buttons): [05](05-VIEWS-TEMPLATES-ASSETS.md) §8c, [09](09-DOTAPP-JS-AND-BRIDGE.md) §3, [33](33-DACORE-PAGES-AND-UI.md) §6.

### 2g. Module hooks (MUST — law)

Modules **MUST** talk to each other through `Events::trigger` / `Events::on`, not by patching a neighbour. Event name: **`module.{lowercase_modulename}.{hook_name}.hook`**. Fire **only** when another module (or a future one) could log, show history, or sync — SMS/mail sent, payment captured, lockout, finished workflow. **MUST NOT** fire on every save. When you do fire: document the name in **`app/modules/<YourModule>/.hooks`** and put the `Hook:` / `Why:` / `About:` / `Params:` / `Use:` block immediately above `trigger()` ([41](41-MODULE-HOOKS.md) §3).

**DACore catalog (MUST):** when programming a **DACore-bound** module, **MUST** read **`app/modules/DACore/.hooks`** (read-only) **before** writing listeners. Use the names DACore already fires (`module.dacore.*.hook` and **Veto contracts**) instead of inventing them or patching DACore. Canonical: [41](41-MODULE-HOOKS.md) §6.

**MUST NOT:** skip a **named** useful hook because `hasListener` is false; put secrets on the bus; treat ordinary `trigger()` listener returns as a veto (`triggerWithVeto()` + `Veto` only); fire inside `foreach` of a growing list; fire `dotapp.catchall` yourself; invent another module’s event name; use the old `{mod}.{noun}.{happened}` shape; put `.hooks` on a public asset URL. DACore template list-delete is already gated: `module.dacore.email_template_delete.veto` and `module.dacore.sms_template_delete.veto` ([38](38-DACORE-EMAIL.md), [39](39-DACORE-SMS.md)).

Canonical: [41](41-MODULE-HOOKS.md). Sample: [EX-16](examples/EX-16-module-hooks.md).

### 2h. Extender (judge — not every method)

`Dotsystems\App\Parts\Extender` lets **one** handler **replace** a target method for the current request. It is **not** Events, hooks, or `triggerWithVeto()`. No `.hooks` row.

**MUST NOT** sprinkle `Extender::exists()` on every helper, persist, CRC, decrypt, or pager. The agent **MUST** judge first: would another module (or a later one) reasonably **replace how this output is produced** without patching this file?

**Yes →** the **owner** opts in: `Extender::exists()`, then `Extender::call(...)`. An ordinary result returns immediately; only `Extender::isOriginal($result)` continues into the owner implementation. Typical yes: **rendering** a page or fragment, drawing a **cart**, building an **export** / invoice, swapping a checkout quote presentation.

**No / “maybe someday on every method” →** skip. Ordinary CRUD, CRC, decrypt, list internals, catch-bus helpers — **MUST NOT** become Extender targets “just in case.”

When the owner **does** opt in, mechanics are MUST:

- One replacement may return its final result or the unique `Extender::original()` marker. The owner **MUST** check that marker with `isOriginal()` and continue locally; it **MUST NOT** return or serialize the marker. There is no `next()` chain.
- The extending module registers `Extender::extend()` in **`Listeners::register()`** (`module.listeners.php`). Matching listeners register before every matching Module initializes. This is cheap registration; **MUST NOT** query, HTTP, write files, invoke the target, or call `$dotapp->module()` for the target **or itself** merely to attach. A controller-string handler autoloads lazily at `call()`.
- `Module::initializeRoutes()` contains only the extending module’s own URLs, or `[]`. `Listeners::initializeRoutes()` **MUST** list target URLs. With Module `[]`, listener routes **MUST NOT** omit/return `null` (that inherits `[]`). Then `php dotapper.php --optimize-modules`.
- **MUST NOT** use listener `['*']` merely to attach. Allow it only for a genuinely global/dynamic dependency after warning that `register()` runs on every request.
- Prefer a DotApp controller string (`Addon:Pricing@quote!`). Native callables remain legal but skip DotApp DI and **MUST NOT** capture request/secrets.
- Direct listener registration is canonical. Optional lifecycle wrappers may use `dotapp.module.{Target}.init.start` or `.loading`. **MUST NOT** wait for `.loaded`, `.init.end`, or `dotapp.modules.loaded` when the point can run during target `initialize()`.
- One replacement. A second `extend()` for the same class+method throws. Recursion into the same target throws.
- Pass **explicit safe arguments** into `call()`. **MUST NOT** forward `$request`, secrets, tokens, CRC, rights blobs, or request bodies.
- Prefer `exists()`; `exist()` is the alias.

**MUST NOT** skip a judged surface; spray Extender on every method; register the same target in both listener and Module initialization; use Events to replace a method; run the original after an ordinary replacement result; use a public scalar `ORIGINAL` sentinel or invent `next()`; patch another module **or DACore** to insert `Extender::call`.

Canonical: [12](12-SERVICES.md) §10. Sample: [EX-17](examples/EX-17-extender.md).

### 2i. PHP version (**MUST**)

DotApp targets **PHP 7.4+**. Modules **MUST** default to that floor.

**When planning programming, ASK in chat** (do not guess, do not skip):

> Stay on PHP 7.4+ (the DotApp default), or write this work for a higher PHP version?

If they do not name a higher version: **stay on 7.4+**. Typed properties, arrow functions (`fn`), `??=`, nullable types (`?int`), and `void` are fine.

**MUST NOT** until they name a higher version: union types (`int|string`), `mixed`, named arguments, `match`, nullsafe `?->`, constructor property promotion, attributes `#[…]`, `enum`, `readonly`, `never`, first-class callables (`strlen(...)`), `str_contains` / `str_starts_with` / `str_ends_with` (use `strpos` / `substr`).

A silent PHP 8+ upgrade “because it is nicer” is a **bug**.

### 2j. HTML via Renderer (MUST — law)

When the markup **can** be a template, it **MUST** be a template. PHP prepares data. The framework `Renderer` produces HTML. This is a **law**, not a style preference.

**MUST:** pages, tables, lists/grids, cards, empty states, pager chrome, trees, crumbs, and AJAX fragments live in `.view.php` / `.layout.php`. Produce them with `setLayout` + `setLayoutVar` + `renderLayout()` (or `setView` + `renderView()`). The same layout is the first paint and the AJAX `html` / `live` patch.

**MUST NOT:** concatenate a screen or fragment in Controllers / Libraries (`$html .= '<table'`, `'<tr'`, `'<div class='`, `listHtml()` / `iconsHtml()` / `treeHtml()` / `crumbsHtml()` factories). “It is shorter in PHP” / “the JSON already has html” is a **bug**.

**Exception — only when a template cannot do that one piece, and only that piece:**

1. The chunk has `// Why:` naming the real problem (Renderer sandbox would drop a callable key; `DACore:Page@paginate!` item callback; one tiny escaped chip such as a status badge).
2. That exception is **not** a table, grid, tree, empty state, crumbs bar, or pager wrapper.
3. Convenience, an existing `*Html()` helper, or copying an old string factory is **not** an exception.

Canonical: [05](05-VIEWS-TEMPLATES-ASSETS.md) §1c, [33](33-DACORE-PAGES-AND-UI.md).

### 2k. Module planning depth (**MUST**)

When the user asks to **plan** a **new module**, a **first version** of a major operator surface (file manager, public site, checkout, editor, dashboard, settings), or a **rewrite** that throws the old product away, the plan **MUST** be **extremely detailed** — something a **product designer** and a **senior application-security engineer** would both accept **and** a builder could implement without inventing a screen.

**Length is not a defect.** Omitting a page, tab, or control to keep the plan short is a **failed plan**.

**MUST write, in the plan, before code:**

1. **Menu inventory.** Every sidebar row `Installation.php` will `DACore:Menu@register`: `menuid`, `type` (`0`/`2`/`1`), `parent`, `name`, `url`, `icon`, `rights`. Edit/detail URLs are **not** extra leaves ([31](31-DACORE-MENU.md)). Public/member nav (if any) is listed separately as **your** links — not a `dacore_menu` write. No nav at all → write **`No menu`**.
2. **Screen inventory.** Every page, then every tab/card/panel on that page, then **every control**: what it does, default, where it persists. Example density: Settings → Tab 1 Interface (Show XYZ / Hide side panel) → Tab 2 Frontend (theme select, drawer search). Same for list columns, row actions, and form fields.
3. **UI / UX.** Desktop and mobile regions, hierarchy, empty/loading/error states, toolbar, padding vs parent (especially below Save), icon system, interaction model.
4. **Security.** Name CRC-once, encrypted IDs, bound SQL, catch bus, upload/path jail, visible outcomes, HTML via Renderer, and the [24](24-ATTACK-VECTORS.md) §11 threat pass by their real controls — not “we will be careful.” **ASK** once whether any action needs a **second** 2FA prompt after login (default **no**). If yes, the chrome is [EX-D10](examples/EX-D10-stepup-2fa-modal.md) / [32](32-DACORE-RIGHTS.md) §6 — not a 6-digit field on the settings card.

A short plan is allowed **only** for a small change to an already shipped screen. “It posts” / “Settings + list + edit” / “good enough for an admin” is a **failed plan**.

Write that inventory in **`app/modules/<This>/PLAN/`** ([§2o](#2o-module-plan-folder-must--law)). Canonical: [45](45-MODULE-PLANNING.md). UI chrome: [05](05-VIEWS-TEMPLATES-ASSETS.md) §8c–§8d, [33](33-DACORE-PAGES-AND-UI.md). Menu rows: [31](31-DACORE-MENU.md).

### 2l. Cursor rules live in AIRULES (**MUST** — law)

`.cursor/rules/*.mdc` is a **Cursor runtime mirror**. It is **not** portable. The user copies **`AIRULES/`** into another project. A law that exists only under `.cursor/` is **lost**. That is a **bug**.

**Source of truth:** `AIRULES/cursor/rules/*.mdc` and `AIRULES/cursor/AGENTS.md`. How-to: [INSTALL.md](INSTALL.md).

**MUST NOT** create, edit, or leave a new compact law only under `.cursor/rules/` or a project-root `AGENTS.md` that is not a copy.

**MUST (agent, this session before coding — and after any AIRULES cursor-rule change):**

1. Ensure `.cursor/rules/` exists.
2. Copy `AIRULES/cursor/rules/*.mdc` → `.cursor/rules/`.
3. Copy `AIRULES/cursor/AGENTS.md` → project-root `AGENTS.md`.
4. Copy every `AIRULES/cursor/skills/<name>/` folder → `.cursor/skills/<name>/` (for example `/finalcontrol`).
5. A new compact rule or skill: write it in `AIRULES/cursor/rules/` or `AIRULES/cursor/skills/` **first**, then copy.

This mirror copy is the **only** allowed write to `.cursor/rules/`, `.cursor/skills/` and root `AGENTS.md`. It does **not** authorize inventing project code there.

### 2m. Module `defaultSettings()` before routes (MUST — law)

Config fallbacks run only when **`defaultSettings()`** runs. With `modulesAutoLoader.php`, **this** module can `initialize()` **before** another module (DACore `prefixUrl` is the usual trap). Composing `Router::get` / wake prefixes from a key that is filled later produces the wrong path (for example, `/<TargetModule>` instead of `/admin/<TargetModule>`).

**MUST:**

1. One **`defaultSettings()`** on the module: every `Config::module` default, idempotent (`??` / `IF_NOT_EXIST`). `app/config.php` wins.
2. Call it at the start of **`initializeRoutes()`** — **before** the array you return (wake decision).
3. Call it at the start of **`initialize()`** — then you may read Config to register routes (DACore pattern: `initializeRoutes()` already ran in `autoInitializeCondition()`; call again anyway).
4. Paths that must work before a **foreign** module has run `defaultSettings()` **MUST** also list a **literal** URL this module owns (for example, `/admin/<TargetModule>`). **MUST NOT** invent the other module’s fallback so their `defaultSettings()` never applies.

**MUST NOT** `include` another module’s `module.init.php` to steal defaults. **MUST NOT** hardcode `/admin` as a substitute for `DACore::defaultSettings()`.

Pattern: `app/modules/DACore/module.init.php` (`defaultSettings()` + `initializeRoutes()`). Compact rule: `AIRULES/cursor/rules/18-module-default-settings.mdc`. Deep: [03](03-MODULES-AND-ROUTING.md).

### 2n. Module AIRULES (MUST — law)

**`app/modules/<ThisModule>/AIRULES/` is the host contract** — how *other* modules extend *this* one (for example, how to write a template or payment pack). It is **not** the development plan of this module. That is `PLAN/` ([§2o](#2o-module-plan-folder-must--law)). Lookup order: [§2p](#2p-rule-stack-where-to-look-must--law).

Project `AIRULES/` is the **framework + DACore** contract and **always applies**. A host that others will extend **MUST** also write module AIRULES, because project rules cannot list every route **this** host listens to. Inventing a public `Router::get` in a pack that the host never wakes is a **bug**.

**MUST write** `app/modules/<ThisModule>/AIRULES/` when **this** module is a **host** or an **extendable surface** (picks packs, publishes stems, owns public catch-alls, or expects Extender/listener modules). English. Index first (`00-README.md` or `README.md`), then topic files (`01-TEMPLATE-PACKS.md`, …). A short `app/modules/<ThisModule>/AIRULES.md` pointer to that folder is allowed.

**A host handbook MUST also say:** packs write **`PLAN/` in the pack**, not in the host; do **not** send pack authors to this host’s `PLAN/`.

**MUST follow** when the folder exists: **project `AIRULES/` + `app/modules/<Host>/AIRULES/`**. Module rules **add** host-specific MUST/MUST NOT (routes, stems, extras). They **MAY** name a host-only exception (a stem, a wake list, an extra). They **MUST NOT** weaken project law (DACore ban, CRC once, PHP 7.4+, read scope, finish gate). Conflict → project AIRULES wins; say so in chat.

**When the user names a host** (“create a template for `<Host>`”, “listen to `<Host>`”, “Extender for `<Host>` output”):

1. Target = the pack / extender you are programming — write **that** module’s `PLAN/`.
2. Named folder = that host (already on the [§1b](#1b-read-scope-must--law) allow-list).
3. **MUST** read `app/modules/<Host>/AIRULES/` **before** coding if it exists.
4. **MUST NOT** read `app/modules/<Host>/PLAN/`; the host’s own roadmap has nothing to do with the pack.
5. The host’s rules will say it is DACore-bound — then DACore laws in project AIRULES apply as well (stack, not a rewrite of DACore).

**MUST NOT**

- Skip a present host `AIRULES/` and invent routes, stems, or chrome from a live sibling pack.
- Open the host’s `PLAN/` while programming a pack for that host.
- Put host-only law only under project `AIRULES/`; a host package must ship **its** handbook.
- Invent a law only under `.cursor/` ([§2l](#2l-cursor-rules-live-in-airules-must--law)).
- Copy a sibling pack’s cards/CSS because the host folder is now readable — examples stay in `AIRULES/examples/` plus the **host AIRULES** and the host APIs those files name.

**What a host handbook MUST cover** (when the surface exists):

- Stack (this module → DACore; packs → this module).
- Routes this module **actually** registers (wake + `Router`) and optional Config prefixes.
- View stems / vars the host passes; what a pack **MUST NOT** register.
- How to build URLs the host will resolve (helpers, default-language unprefixed slugs, `{not:}` if used).
- Reserved `extra1`…`extra5` this host lists ([46](46-DACORE-EXTRA-CONTRACTS.md)).
- That a pack **MUST** create `app/modules/<Pack>/PLAN/` ([§2o](#2o-module-plan-folder-must--law)).
Host-specific workflows belong in the host’s own `AIRULES/` and travel with that host. Compact Cursor rule: `AIRULES/cursor/rules/19-module-airules.mdc`.

### 2o. Module PLAN folder (MUST — law)

**`PLAN/` is this module’s portable development plan** — how *we* keep building *this* module. It is **not** the contract for other modules. That is `AIRULES/` in the host ([§2n](#2n-module-airules-must--law)). A chat-only plan or a single file in Cursor history is **not portable**. Split files in a folder so another agent / machine can continue.

**Applies** when [§2k](#2k-module-planning-depth-must) applies (new module, first major surface, rewrite). A tiny edit to a shipped screen may skip a new PLAN file.

**MUST:**

1. Create `app/modules/<ThisModule>/PLAN/` in the same work as the scaffold (after `dotapper --create-module`).
2. Write the [§2k](#2k-module-planning-depth-must) / [45](45-MODULE-PLANNING.md) inventory **into that folder** (English): index (`README.md`); **laws** (module MUST/MUST NOT that cannot weaken project AIRULES); **rules** (conventions, naming); **menu/nav**; **screens**; **positions**. Optional `PLAN/assets/` rasters / mockups. **MUST NOT** dump everything into one file.
3. Implement **from this module’s PLAN**. A screen, tab, control, or position that is not in PLAN is a **bug** — add it to PLAN first.
4. When **this** module’s `PLAN/` exists, **MUST** read it **before** coding this module.
5. A host that others will extend **MUST** also write `AIRULES/` in the same work ([§2n](#2n-module-airules-must--law)) so future packs know the contract. The host’s `PLAN/` stays private to host development.

**MUST NOT:**

- Skip `PLAN/` because the chat already has a long plan.
- Treat `PLAN/` as project AIRULES or as the host handbook.
- Read another module’s `PLAN/` when writing a pack.
- Weaken project law or host AIRULES from a PLAN file.
- Keep the only copy of the plan outside the module.

Compact: `AIRULES/cursor/rules/21-module-plan-folder.mdc`. Deep: [45](45-MODULE-PLANNING.md). Stack: [§2p](#2p-rule-stack-where-to-look-must--law).

### 2p. Rule stack — where to look (MUST — law)

Agents **MUST** know where laws live and what wins. Folders travel with the project; a Cursor chat does not.

| Priority (1 wins) | Path | Who writes it | Who reads it | What it is |
|-------------------|------|---------------|--------------|------------|
| **1 — always** | project `AIRULES/` | framework / this rulebook | **everyone, every task** | Hard laws. CRC, PHP 7.4+, DACore ban, finish gate. |
| **2 — if this work extends a named host** | `app/modules/<Host>/AIRULES/` | the **host** | packs / listeners / Extenders **for that host** | How to extend the host. May add host-only MUST/MUST NOT. **MUST NOT** weaken priority 1. |
| **3 — the module you are building** | `app/modules/<This>/PLAN/` | **this** module’s authors | only agents **continuing this module** | Portable plan (screens, positions, next steps). Not a contract for others. **MUST NOT** weaken 1 or 2. |

**Example — pack for a finished `<Host>` that runs under DACore:**

1. Project `AIRULES/` (includes DACore laws) — still applies.
2. `app/modules/<Host>/AIRULES/` — how packs must register and which routes the host wakes.
3. `app/modules/<Pack>/PLAN/` — **the pack’s** development plan.
4. **Do not** open `app/modules/<Host>/PLAN/`. **Do not** skip step 1 because the host has its own rules.

**Example — you are building `<Host>` itself:** write `app/modules/<Host>/AIRULES/` (for future pack authors) **and** `app/modules/<Host>/PLAN/` (for host development). Same two folders, two jobs.

**MUST NOT** invent a third place for law (only `.cursor/`, a gist, one mega-file in chat). Compact laws still live in `AIRULES/cursor/rules/` and are **mirrored** ([§2l](#2l-cursor-rules-live-in-airules-must--law)).

### 2q. Same class of bug — hunt the module (MUST — law)

A user report of **one** broken button is often a **class**. Shipping only that button is a **bug**.

**How the DACore admin “Request failed” class happens**

1. `$dotapp().load(url, "POST", { rule, enabled })` serializes `{ data: { rule, enabled, csrf… }, crc }`.
2. PHP reads `$request->data()['rule']`. That key is empty — it lives under `data`. Decrypt / validate fails.
3. The action returns `ajaxReply(..., 400)` (or 500 in `catch`).
4. `dotapp.js` `fetch` treats HTTP 400/500 as **onError**. The toast is generic **Request failed**. `reply.message` never shows.
5. The same nest applies to `$request->form()` (fields under `data`). The same HTTP hole applies to every sibling `load()` (toggle, delete, purge, list, test, hook).

`load()` onError is `(httpStatus, bodyText)` — not the success `(raw)` shape. Parsing the first argument as JSON always fails.

**MUST**

- Unwrap posted fields (`formBag` / `posted()` of `$request->data()`, or the `form()` bag). Do **not** read `$request->data()['id']` as if `load()` posted a flat object.
- Admin `form()` / `load()` product outcomes: HTTP **200** + `status` 0|1 + `message`. Middleware 403 for anonymous/rights may stay 403.
- When this class (or any similar class: same unwrap, same HTTP code, same toast, same missing CRC, same double-escape) is found in **one** place: grep **this module** (`$request->data()[`, `ajax(..., 400)`, `ajax(..., 500)`, every `$dotapp().load` / `loadJson` URL vs its action) and fix **every** hit in the same chunk.
- **MUST NOT** claim done if Disable works and Delete / Purge / Test / Clear still use the old pattern.

Rights 403 and CRC 400 from `#DACore:AuthTest@LoginAndCRC!` are **not** this class — do not rewrite those prefixes to 200.

Canonical: [09](09-DOTAPP-JS-AND-BRIDGE.md) §3, [33](33-DACORE-PAGES-AND-UI.md) §9, compact `AIRULES/cursor/rules/24-admin-ajax-and-class-bugs.mdc`.

### 2r. No unsolicited browser / click-through (MUST — law)

Live browser click-through **burns tokens**. The operator is faster at Save / Delete / “did it work?”. If the finish gate and UX source pass, a 400 / double CRC / nested-`data` hole **must not** ship.

**MUST NOT** (default, every module including DACore-bound admin):

- Open browser tools, MCP browser, CDP, screenshot-and-click, or a “senior verify” loop to prove functionality
- Recreate a public template in the browser to check routing or Save
- Treat a generic Cursor / user-rule “verify in the browser” line as permission on **this** project — **this law wins**
- Ask the user “may I click?” every slice and then click anyway if they do not answer — **no answer = no browser**

**MUST**

- Write the code. Run the finish gate (CRC once, enc IDs, unwrap, HTTP **200** + `status`, CatchBus, PHP 7.4+).
- Verify UX/UI from **source**: numbered sections, lede, Why panel, target-module label-row heights (label with `?` vs sibling without), action rows (`.dacore-card-actions`), no `pt-0` on Save.
- If the operator should click: write a **short click list** (“open `/admin/<TargetModule>/items`, Add, Save, Delete, tell me if it worked”). Do **not** perform those clicks.
- **ASK** before any live browser. Proceed **only** if this turn’s user message **commands** it (`over to v prehliadači`, `klikni`, `verify in the browser`) **or** they answered **yes** to that ASK.

**When the user reports a live fail:** [23](23-DEBUG-PLAYBOOK.md) — grep first. Browser still only if they asked.

Canonical: [33](33-DACORE-PAGES-AND-UI.md) §12, compact `AIRULES/cursor/rules/25-no-unsolicited-browser.mdc`.

### 2s. Planning happens in files, not in a planner (MUST — law)

A plan that lives in the assistant’s **plan mode**, in chat history, in a scratch/temp file, or on the agent’s own machine is **lost work**. It cannot be handed to the client, cannot move to another computer, cannot be reviewed later, and the next agent starts blind. **The deliverable of planning is `app/modules/<This>/PLAN/`** ([§2o](#2o-module-plan-folder-must--law)) — split Markdown files inside the module, so copying `app/modules/<This>/` carries the whole product: laws, inventories, decisions, and the change log.

**Applies** whenever [§2k](#2k-module-planning-depth-must) applies (new module, first major surface, rewrite) **and** whenever the user says “plan”, “naplánuj”, “urob plán”, “navrhni”, or asks for an approach before code.

**MUST**

1. **Leave the read-only planner.** If the session is in a plan / read-only / ask mode, **MUST** request the switch to the mode that can write files (`SwitchMode` → agent) **before** producing the plan.
2. **Say why, in one or two sentences** — the plan is written as files in the module so it is versioned, portable to another machine, and the client receives everything. Do not lecture; do not paste this law into chat.
3. **Write the plan into `app/modules/<This>/PLAN/`** as split files ([§2o](#2o-module-plan-folder-must--law), [45](45-MODULE-PLANNING.md) §0): index, module laws, rules/conventions, menu, screens, positions, schema, ASK answers.
4. **Keep a change log file** in that folder (`11-LOG.md` or `LOG.md`): one dated heading per work session — what the user asked, what was decided, what shipped, what is **not** done yet, and the `Installation.php` version if one landed. **MUST** tick it **in the same chunk** as the code, not “later”.
5. **Record the ASK answers** (model budget, PHP version, menu shape, identity, step-up 2FA, extras) in a PLAN file so nobody re-asks the user on the next machine.
6. **Chat gets the summary; PLAN gets the plan.** In chat write what changed and what needs a decision — the detail belongs to the files.

**MUST NOT**

- Deliver a plan **only** as chat text or as a planner artefact and then start coding
- Write the plan to `PLAN.md` in the project root, a temp folder, the desktop, a gist, or `.cursor/`
- Dump the whole plan into one mega-file ([§2o](#2o-module-plan-folder-must--law))
- Skip `PLAN/` because “the chat already has it”, because the module is small, or because the user is watching the chat right now
- Continue coding from memory when the module has a `PLAN/` that was never updated after the last chunk
- Read another module’s `PLAN/` for a pack ([§2p](#2p-rule-stack-where-to-look-must--law))

**Reference shape:** `app/modules/CakeByKristina/PLAN/` — index + status, module laws, screens, admin density, schema, ASK answers, and `11-LOG.md` with every session, cause, and fix. That folder is why the module can be moved to another computer or given to the client complete.

Canonical: [45](45-MODULE-PLANNING.md) §0b, compact `AIRULES/cursor/rules/28-planning-in-files.mdc`.

### 2t. Cache the public surface, and give the operator a switch (MUST — law)

A public, anonymous, read-mostly surface that recomputes itself on every request is an **unfinished** surface. Caching it is a **requirement**, not an optimisation the agent may leave for later. This is not only CMS: an ordinary application with a public face — a catalogue, a price list, a public detail page, a public API answer, an embedded widget — is held to the same standard.

**MUST**

1. **Cache what makes sense outside the administration**, in the same work as the surface. The agent decides where it makes sense — the agent is the one who knows there is a form, a cart, a one-time CSRF token, or a per-visitor block on that page, and those are exactly the places that **MUST NOT** be response-cached (cache the expensive fragments behind them instead).
2. **Use the built-in `Cache` class** — `Cache::use('<Module>')`. That is what keeps the module honest when the project switches the cache driver (`Config::cacheDriver()`: file → Redis → Memcached). A hand-rolled `file_put_contents()` cache, an APCu call, or a private `cache_*` table **MUST NOT** be used ([20](20-CACHE-LOGGER-SESSION.md) §1a).
3. **Ship the on/off switch in this module's admin settings.** If the agent decided caching makes sense, the operator **MUST** be able to turn it off — that is what lets a bigger layer (DAUCache, a CDN, a reverse proxy) take over, and what lets support diagnose a stale page. A disabled cache stores nothing **and** serves nothing.
4. **Invalidate on write** — delete the affected keys or bump a generation inside the key. A TTL alone is not invalidation.
5. **Record it in the module `PLAN/`** ([§2o](#2o-module-plan-folder-must--law)): the cached surfaces, the TTL, what invalidates them, the settings key that switches them.

Caching **inside** the administration is allowed for expensive aggregates, reports, and external API answers under the same rules. We do not forbid it; we forbid caching a write path or a per-operator value on a shared key.

**MUST NOT**

- Ship a public surface with no caching and no note in `PLAN/`
- Cache without an operator switch
- Cache a response that carries a CSRF token, a logged-in view, a cart, or personalised markup
- Treat DAUCache (or any page cache in front) as a reason to skip module-level caching — they are layers, and the outer one can be off or uninstalled
- `Cache::use(...)->clear()` as your invalidation (folder-wide on file, whole-server flush on Memcached), `Renderer::useCache(true)`, or `Config::db('cache')` — see [20](20-CACHE-LOGGER-SESSION.md)

Canonical: [20](20-CACHE-LOGGER-SESSION.md) §1a, compact `AIRULES/cursor/rules/29-cache-required.mdc`. CMS template packs additionally follow `app/modules/CMS/AIRULES/14-PUBLIC-CACHE.md`.

### 2u. Final control on request — `/finalcontrol` (MUST — law)

Models often hand off a module whose buttons are flush against the card, blocks touch each other, a button has no JS listener or no backend route, a route has no rights check, or the code has no `// Why:` comments. The finish gate ([§2c](#2c-finish-gate-must--law)) runs after every chunk; **final control** is the full sweep of the whole module before hand-off.

**Trigger:** the user types `/finalcontrol [Module]` (also inside `/goal`), or asks for a final control / *záverečná kontrola* / *finálna kontrola* / pre-release check.

**MUST**

1. Read and follow `AIRULES/cursor/skills/finalcontrol/SKILL.md` (mirrored to `.cursor/skills/finalcontrol/`). Every step, every control of the module — not a sample.
2. Inventory **every** button, link-action, form and row action with: view file:line → JS handler → URL → route → `Controller@method` → rights. A missing link in that chain is a finding.
3. Check layout in source: padding on all four sides, space below the last buttons of a block, spacing between consecutive blocks, mobile wrap ([§2f](#2f-layout-and-uxui-must--law)).
4. Check every route for login gate, explicit `Rights@check` with the **write** right for writes, encrypted IDs + owner-scoped SQL, and no privilege escalation ([32](32-DACORE-RIGHTS.md), [11](11-AUTH-AND-CRYPTO.md) §11, [24](24-ATTACK-VECTORS.md)).
5. Add the missing `CRCchecking —` PHPDoc, purpose sentences, `// Why:` / `// About:` / `// Section:` comments ([25](25-PERFORMANCE-AND-CODE-QUALITY.md) §7) — comments are part of done, not optional.
6. **Fix** every finding in the same run, re-grep, run the module tests, log it in `PLAN/11-LOG.md`, and answer with a findings/fixes table plus an operator click list. No browser ([§2r](#2r-no-unsolicited-browser--click-through-must--law)).

**MUST NOT**

- Report "OK" for a step whose grep was not run, or check a sample of buttons
- Only list findings without fixing them (unless the user asked for report-only)
- Skip the comment pass because "the code is clear"

Compact: `AIRULES/cursor/rules/31-final-control.mdc`.

### 2v. Control slice — write the whole button the first time (MUST — law)

`/finalcontrol` (§2u) is a confirmation, not the place where buttons get repaired. A control is **one slice of six parts** written in the **same chunk**: markup in an action row → listener → route → action → reply → toast on success, on `status` 0 **and** on HTTP/network failure. Finish all six before starting the next control.

**MUST**

1. Open [26-CONTROL-SLICE.md](26-CONTROL-SLICE.md) before the first button of a task and **copy** its blocks: the action-row markup (§2), the JS file shape with the exact boot block (§3), the `$dotapp` want → write table (§4), the module request helper (§5), the route (§6), the `Reply` helper and action skeleton (§7).
2. Send every request through the one module helper (`xxxSend` / `xxxForm`). `.form()` chains carry `.onError()`; `load()` carries its error callback.
3. End every PHP branch in `Reply::ok()` / `Reply::fail()` — HTTP 200, and a sentence that names the object and the step that stopped. Server faults carry the operation slug passed to `reportCatch()`.
4. After the slice, add the control row (`Control | View | Listener | URL + method | Route | Controller@method | Success toast | Failure toast`, every cell `file:line`) to the reply and run `php AIRULES/tools/control-check.php <Module>`.

**MUST NOT**

- Write the views of a screen first and "wire them later" — that is how buttons end up with no listener or no route
- A boot block in any other form than [26](26-CONTROL-SLICE.md) §3; `document.getElementById` / `querySelector` / `getAttribute` / `innerHTML` in page code
- `ajaxReply(..., 400|403|500)`, `'code' => 4xx|5xx`, or `Response::json()` for a `load()` / `form()` caller; messages `Server error` / `Bad request` / `Rejected` / `Save failed`
- `card-footer` / `pb-3` / `pb-4` / `pt-0` / `px-4` / `border-0` for spacing — no CSS rule in the DACore shell

Compact: `AIRULES/cursor/rules/32-control-slice.mdc`.

### 2w. New DACore code: `$qb->raw()` is the default (MUST — law)

DACore runs on MySQL / MariaDB only, so a database-neutral builder buys nothing there. A builder defect once dropped a `WHERE` and the autologin read the first row of the users table. Builder chains and ORM are **allowed**; this law fixes which one the agent writes when nothing was said. It applies to **new code** for DACore and for **every DACore-bound module**. The framework core (`app/parts/`, `app/DotApp.php`) can run on other database types and keeps the QueryBuilder.

**MUST**

1. Write a new query as `$qb->raw($sql, $bindings)` with `:named` parameters, one clause per line, with an explicit column list — unless the user **explicitly** asked for the QueryBuilder or for ORM for that work.
2. Write the bindings as a multi-line array, one `'name' => $value` per line — never `['a' => $a, 'b' => $b]` on one line.
3. Give every `UPDATE` / `DELETE` a `WHERE`.
4. Make one-row identity reads fail closed with any of the three styles: unique key + `LIMIT 1`, then compare the returned id / key with the requested one in PHP.

**MUST NOT**

- Pick the builder or ORM by own judgement, ask which one to use, or read "make it shorter" / "like the rest of the file" as that request
- Convert builder chains or ORM that already exist — they stay as they are and are not a finding
- `?` placeholders or `SELECT *` in a new `raw()` statement

Canonical: [06](06-DATABASE.md) §4 "DACore: `raw()` is the default for new code". Compact: `AIRULES/cursor/rules/33-dacore-raw-sql.mdc`.

---

### 2x. Shared hosting with PHP and cron (MUST)

**The deployed application must work on ordinary PHP hosting.** Use PHP web requests, the configured application database and, when needed, PHP jobs invoked by the host's cron. This rule covers the whole module, including installation, updates, webhooks, queues, polling, timers and recovery after a restart. It applies on localhost and in testing as well as on the destination host.

1. **Keep the runtime portable.** The application must keep working after transfer with the module, its documented configuration and the supplied cron entries. A browser, an open terminal, an IDE session or an agent's process must never be needed to keep it alive.
2. **No persistent processes.** Do not create, start, detach, hide or leave behind a daemon or always-running worker, even in PHP. This includes `php worker.php --loop`, self-restarting scripts, shell helpers, Windows services, Task Scheduler workarounds, systemd, Supervisor and containers. Do not start a helper to make a demo or test appear functional. Do not make PHP launch Python, Node.js, shell commands, a separate queue server or another runtime to perform application work. This covers deployment dependencies. It does not change the project's rules for independent developer tools or browser assets.
3. **Bound every job.** A cron entry calls a finite PHP task that does a bounded amount of work within the host's limits and exits. Persist unfinished work in the application's database when needed. Protect against overlapping runs, duplicates and stale jobs. Document recovery from a missed invocation. Do not simulate a daemon with repeated self-calls, a keep-alive request or a cron command that starts a permanent loop.
4. **Ship setup with the module.** State the job's purpose, PHP entry point, exact cron expression and command with clearly identified path placeholders, minimum interval, time limit and verification steps. Include how to detect a missed or failing run. Resolve paths from the deployed project. Do not embed the developer's drive, domain or executable path. Tell the operator which features need cron and what happens until it is configured. Preparing instructions never authorizes editing a crontab, registering a scheduled task or starting a service. Such system changes require their own explicit user request.
5. **Exceptions require both necessity and consent, in that order.** First show which stated requirement cannot be satisfied with PHP requests and finite PHP cron jobs on the target hosting. Check the actual constraints and explain why a PHP solution, including splitting work across invocations, cannot meet them. Convenience, a local development setup, faster implementation or a preferred architecture are insufficient. Only then may you propose a specific alternative. Explain its deployment, ongoing operation, costs and removal. Wait for the user's explicit approval of that exact exception before adding the dependency, implementing it or starting anything. General permission to build, test, install or deploy a module is insufficient. Record any approved exception and its scope in the module plan. Without approval keep the PHP solution and report any unmet requirement.
6. **Verify portability.** Check the clean-host case with only the documented PHP and cron setup. Verify that each invocation exits and that changes of machine, closing the browser or a process restart do not strand work. If a live scheduler test was not authorized, report what was verified in isolation and what still needs configuration. Never claim a job runs automatically based on a process started by the agent.

---

## 3. No-invention rule

If an API is not documented in AIRULES:

1. Open the real source under `app/parts/<Class>.php` (read-only).
2. Quote the actual method signature.
3. Use only what exists.

**Do not** invent methods because they exist in Laravel/Eloquent/jQuery.

## 3b. Never ignore a return value

DotApp uses **four different failure styles**. Getting this wrong silently breaks code:

| Style | Examples |
|-------|----------|
| Callback pair `($ok, $err)` | `execute()`, `Entity::save()` — **omitting `$err` makes it throw** |
| `false` / `null` | `Crypto::decrypt` → `false`, `Cache::load` → `null`, `Auth::login` → `false` on bad input |
| Envelope array | `HttpHelper::request`, `FastSearch::*` → check `['success']` |
| Exceptions | AI, SchemaBuilder, QueryBuilder build errors, `Auth::createUser` |

Also: `first()` is unsafe on an empty result, a missing view renders `""`, and `Email::send()` returns an **array of error strings**.

**Mandatory reading: [18-ERROR-HANDLING-AND-RETURN-VALUES.md](18-ERROR-HANDLING-AND-RETURN-VALUES.md).**

---

## 4. No foreign-framework patterns

| Forbidden guess | DotApp reality |
|-----------------|----------------|
| `DB::table('x')`, Eloquent models | `DB::module("RAW")->q(fn($qb)=>...)->all()` |
| Blade `{{ $x }}`, `@if`, `@extends` | `{{ var: $x }}`, `{{ if }}` … `{{ /if }}` |
| `$html .= '<table'` / `listHtml()` factory in a Library | `Renderer` + `.layout.php`; PHP prepares data. PHP markup **only** for a named exception ([§2j](#2j-html-via-renderer-must--law), [05](05-VIEWS-TEMPLATES-ASSETS.md) §1c) |
| Feature/row arrays with `'key' => 'time'` / var named `copy` | Renderer sandbox **drops** callable PHP names; prefix keys or pass escaped HTML ([05](05-VIEWS-TEMPLATES-ASSETS.md) §5) |
| `Route::prefix()->group()`, named routes | Imperative `Router::get(...)` in `module.init.php` |
| Register all login-required URLs then login-middleware only | Prefix + `Router::before([$admin, $admin.'/*'], login 403)` **and** `if (Auth::isLogged())` — page **MUST NEVER** show ([03](03-MODULES-AND-ROUTING.md)) |
| Instance controllers + `$this->` | `public static function` controllers |
| `$`, `jQuery`, `$.ajax` | `$dotapp`, `$dotapp().load(...)` |
| `<form>` + manual CSRF only | Prefer `<fo-rm>` + `{{ formName(handler) }}` |
| `{{ formName }}` after `</fo-rm>` | **MUST** between `<fo-rm>` and `</fo-rm>` |
| `{{ }}` inside the opening `<fo-rm …>` (`action="{{ var: $apiAuth }}/save"`) | Literal `method` and `action`. The `>` in compiled `?>` hides `method` or cuts `action` ([08](08-FORMS-AND-SECURITY.md)) |
| Plain IDs in HTML/JSON (`value="7"`, `data-id="7"`) | **MUST** `{{ enc(Shop.item.id): $id }}` — unique `$key2` per field. Path `{token}` **MUST** be sealed `[A-Za-z0-9_-]+` ([11](11-AUTH-AND-CRYPTO.md) §8) |
| `<fo-rm>` around every row button / D&D | `$dotapp().load()` + encrypted `data-*` ([08](08-FORMS-AND-SECURITY.md)) |
| List/form still clickable during `load()` | Cover the region — **DACore admin:** Notiflix or module preloaders; **public site:** module preloaders ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3) |
| Desktop-only public header / hover menu / no mobile drawer | Overlay drawer L/R; lock page scroll while open; drawer itself scrolls ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3) |
| Logs / users / items dumped with `->all()`, no pager, or “few rows now so skip” | **MUST** COUNT + LIMIT + [40](40-DACORE-LIST-PAGER.md) pager on **first ship** ([06](06-DATABASE.md), [09](09-DOTAPP-JS-AND-BRIDGE.md) §3) |
| Admin edit URL leaves the sidebar with no active item | `withMenu` 7th `$currentFile` = registered list URL ([31](31-DACORE-MENU.md)) |
| Load the whole table / N+1 in `foreach` / `select('*')` for a list | Smallest I/O: `exists()` / `COUNT(*)` / needed columns / one `join` ([06](06-DATABASE.md)) |
| Lookup list with no search / JS-filter of `->all()` | **ASK** in the plan; articles/catalog **MUST** AJAX search unless declined ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3) |
| `<a href="?page=2">` / `replaceState` / `e.currentTarget` pager | Forbidden — [40](40-DACORE-LIST-PAGER.md): buttons, `live(el, e)`, encrypted `data-page` |
| `$request->data()` for password / HTML / `Auth::login` | **MUST** `$request->data(true)` — `protect()` rewrites `)`, `=`, `%` ([19](19-VALIDATION-AND-INPUT.md)) |
| TOTP/QR in a read-only view; edit a more privileged user; `WHERE id` only | [11](11-AUTH-AND-CRYPTO.md) §11 — mutate right + SQL owner; **warn** if public noauth is bot-bait |
| Custom OTP digit widget / jQuery 2FA plugin | **MUST** `$dotapp().twoFactor` ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3) |
| Step-up 2FA on every settings Save without asking | **ASK** in the plan; default **no** ([32](32-DACORE-RIGHTS.md) §6) |
| Step-up as a 6-digit field on the card / no paste auto-submit | DACore installer modal + `{ autoSubmit: true }` ([EX-D10](examples/EX-D10-stepup-2fa-modal.md)) |
| `alert()` / `window.confirm()` to delete | Graphical dialog first (`Notiflix.Confirm` on admin, module modal on the public site) ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3) |
| Prompt-echo UI copy (“this user can hide the icon…”) | Product copy a software company would ship ([05](05-VIEWS-TEMPLATES-ASSETS.md) §8) |
| Save button flush to the card edge / last-in-block buttons with no space below / `pt-0` footer with no bottom padding | Padding on all sides; when last in the block **almost always** pad below; center or match siblings ([00](00-AGENT-CONTRACT.md) §2f, [05](05-VIEWS-TEMPLATES-ASSETS.md) §8c, [33](33-DACORE-PAGES-AND-UI.md) §6) |
| New admin library without searching DACore | **MUST** grep `app/modules/DACore/` (read-only) + your module first ([33](33-DACORE-PAGES-AND-UI.md)) |
| Browse an unnamed sibling for a look or “example” | **Forbidden** — current module + DACore + `AIRULES/examples/`. Sibling only if the user **named** it as the extend/listen/Extender target ([§1b](#1b-read-scope-must--law)). Then **MUST** read that sibling’s `AIRULES/` first if it exists ([§2n](#2n-module-airules-must--law)) |
| `f-form` attribute | **Does not exist** — use `<fo-rm>` |
| `$_SESSION` / `session_start()` | **MUST** `DSM::use('Shop')` ([20](20-CACHE-LOGGER-SESSION.md)) |
| JS overlay / modal as the only save or 2FA gate | **MUST** re-check in PHP; FE is UX only ([08](08-FORMS-AND-SECURITY.md)) |
| File/ZIP in `FormData` + `load()` / `<fo-rm>` | **MUST** `$dotapp().uploadFile` + PHP `Uploader::use('<Module>')->…->receive()` ([48](48-UPLOADER.md), [09](09-DOTAPP-JS-AND-BRIDGE.md)) |
| `crcCheck()` in middleware **and** in the action | **MUST** once — first call **burns** the token ([08](08-FORMS-AND-SECURITY.md)) |
| Shipping a chunk / claiming done without the finish gate | **MUST** [§2c](#2c-finish-gate-must--law) after every chunk — grep, do not imagine |
| Silent save / empty `.after()` / admin without DACore toast / public field error without marking the input | **MUST** [§2d](#2d-visible-outcome-must--law) |
| SMS/mail/payment/lockout with no hook, or a trigger not listed in `.hooks` | Fire **`module.{mod}.{name}.hook`** when a future module would subscribe; document in `.hooks` ([41](41-MODULE-HOOKS.md), [§2g](#2g-module-hooks-must--law)) |
| Hook on every save / old `shop.item.saved` name | Judge first; name is `module.shop.sms_sent.hook` ([41](41-MODULE-HOOKS.md)) |
| Tags-only PHPDoc (`/** @return array<string, mixed> */`) / unlabeled Why prose | Purpose sentence **then** tags; **`// Why:`** / **`// About:`** / **`// Section:`** ([25](25-PERFORMANCE-AND-CODE-QUALITY.md) §7) |
| Controller action with no `CRCchecking —` first line, or that line names a CRC prefix **and** the body still `crcCheck()` | First PHPDoc line names the **real** layer; prefix **XOR** action ([25](25-PERFORMANCE-AND-CODE-QUALITY.md) §7, [08](08-FORMS-AND-SECURITY.md)) |
| Patch another module (or DACore) to “add a call” | Read **their** `.hooks`, `Events::on` in **yours** ([41](41-MODULE-HOOKS.md)) |
| Premium Cursor subagent (Opus / GPT-5 / xhigh) without asking | **MUST inherit** the chat model; **ASK** in the plan ([00](00-AGENT-CONTRACT.md) §2b) |
| Short plan (“Settings + list + edit”) for a new module / first surface / rewrite | Extremely detailed inventory: every `Menu@register` row, page, tab, control ([§2k](#2k-module-planning-depth-must), [45](45-MODULE-PLANNING.md)) |
| Chat-only plan / one mega-file / no `app/modules/<This>/PLAN/` | Write a **split** `PLAN/` folder then code from it ([§2o](#2o-module-plan-folder-must--law)) |
| Open host `PLAN/` while writing a pack | Read host `AIRULES/` only; write `PLAN/` in **this** pack ([§2p](#2p-rule-stack-where-to-look-must--law)) |
| DACore zip still containing `install.php`, or missing `dainstall.php` / `init/` | **MUST** [§2e](#2e-dacore-installable-zip-must--law) — pack with [EX-D09](examples/EX-D09-dacore-pack-zip.md); installer **rejects** `install.php` and **never runs** Installation without `dainstall.php` |
| Invented a one-off DACore zip packer, or left `dacore-pack-zip.php` in the repo | **MUST** copy [EX-D09](examples/EX-D09-dacore-pack-zip.php.txt) → run → delete the `.php` ([35](35-DACORE-INSTALL.md) §5) |
| New compact law only under `.cursor/rules/` | Write `AIRULES/cursor/rules/*.mdc` first, then copy the mirror ([§2l](#2l-cursor-rules-live-in-airules-must--law)) |
| `installer()` / `uninstaller()` keys are `self::…` / `static::…` / constants / variables, not quoted `'1.0.0' =>` | **MUST** quoted text keys in the source — DACore zip scan greps text, does not execute PHP ([35](35-DACORE-INSTALL.md) §2, [§5](#5-security-non-negotiables) item 27) |
| Installer/uninstaller callback uses `return` to stop after a critical failure | **BUG:** callback returns are ignored. Report then throw a generic `RuntimeException`, or DACore may accept a broken install/delete the folder after partial cleanup ([35](35-DACORE-INSTALL.md) “failure propagation”) |
| `CREATE TABLE IF NOT EXISTS` / `ADD COLUMN IF NOT EXISTS` / `ADD INDEX IF NOT EXISTS` in installer SQL | Probe first (`SHOW TABLES LIKE` / `information_schema`), then `CREATE TABLE` / `ALTER TABLE` without `IF NOT EXISTS` ([07](07-SCHEMA-AND-INSTALL.md) §0) |

Full table: [14-ANTIPATTERNS.md](14-ANTIPATTERNS.md).

---

## 5. Security non-negotiables

1. **Preferred form stack (default for all interactive forms):**
   - Markup: `<fo-rm>` + `{{ formName(handler) }}` (not `f-form`, not Laravel `_token` alone)
   - **MUST:** `{{ formName(handler) }}` sits **between** `<fo-rm …>` and `</fo-rm>` — never before `<fo-rm>`, never after `</fo-rm>` (outside the pair the tag is left unchanged: silent failure)
   - **MUST:** `method` and `action` on the opening `<fo-rm>` are literal text. **MUST NOT** put `{{ }}` in that opening tag. Compiled `<?php … ?>` contains `>`; that `>` hides `method` (`{{ formName }}` prints as text) or, if `method` is first, cuts `action` (form posts to the current page). Body `{{ var }}` / `{{ enc }}` stay in the body ([08](08-FORMS-AND-SECURITY.md))
   - Script: **`/assets/dotapp/dotapp.js` first** (injects random per-session keys — without it secure forms fail)
   - JS: `$dotapp().form(...).before().after()` + `parseReply` + **MUST** block while in flight (**DACore admin:** Notiflix preferred **or** module preloaders. **Public site:** module preloaders — Notiflix is DACore-only)
   - **MUST:** after success, patch the DOM (`reply.html` / data) and a short toast. `<fo-rm>` does **not** reload. No `location.reload()`. `redirectTo` only when leaving the page ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3)
   - PHP: `$request->crcCheck()` **once** then `$request->form([...], "handler", ...)` then `ajaxReply`
   - Full sample: [examples/EX-01-secure-form-complete.md](examples/EX-01-secure-form-complete.md)
2. This stack is **stronger than plain CSRF** (binds handler + action + method, CRC, one-time tokens, JS key material). Use it **only for real HTML forms** (several fields + submit). **MUST NOT** wrap row actions (toggle, delete, reorder, drag-and-drop, paginate) in `<fo-rm>` — those are `$dotapp().load()` + encrypted `data-*` ([08](08-FORMS-AND-SECURITY.md)).
3. Never skip CRC/CSRF for endpoints that receive `$dotapp().load()` / secure forms. **MUST** `crcCheck()` **once** per request — API prefix **or** action, **never both** (first call **burns** the token). Canonical: [08](08-FORMS-AND-SECURITY.md), [03](03-MODULES-AND-ROUTING.md), [32](32-DACORE-RIGHTS.md).
4. **MUST encrypt every identifier sent to the browser** (`<option value>`, `data-*`, hidden, JSON, **URL path**). Use `{{ enc(Shop.user.id): $id }}` / `Crypto::encrypt($id, 'Shop.user.id')` with a **different `$key2` per field**. Never `value="7"` / `data-id="7"`. Decrypt with the **same** `$key2`; `false` → reject. **MUST still** `Auth::can()` / ownership — encryption is not a substitute for rights. **`Crypto::encrypt` is standard base64 (`+` `/` `=`).** A path segment with that blob becomes `%2F` → Apache **Not Found**. **MUST** map to `[A-Za-z0-9_-]+` (base64url, no padding) in the **current module** before building `/admin/…/{token}` or `redirectTo`; **MUST NOT** patch DACore or framework core for this. Decrypt **MUST** reverse the map and **MUST** still accept leftover `{{ enc }}` / old tokens. **MUST NOT** put `{{ enc }}` into a path `href`. Canonical: [11](11-AUTH-AND-CRYPTO.md) §8, [33](33-DACORE-PAGES-AND-UI.md) §13.
5. Never interpolate user input into SQL — use QueryBuilder bindings or `raw($sql, $bindings)`. **MUST NOT** put `?` in `$qb->raw()` unless it is a real binding — comments and `COMMENT 'SMS?'` count too ([06](06-DATABASE.md)).
6. On new apps, generate real `app.c_enc_key` / `rm_key` / `rmrcm_key` (see [10-CONFIG-AND-SECRETS.md](10-CONFIG-AND-SECRETS.md)).
7. Module settings must have **fallbacks** if the user did not fill `app/config.php`.
8. **MUST paginate accumulating result lists** (users, logs, items, …) with [40](40-DACORE-LIST-PAGER.md), and add server-backed list search where appropriate. Do not apply that list rule to a one-value picker: bounded known choices use `<select>` / existing `dotSelect2`; large remote choices use AJAX `dotSelect2` with initial results + paging/search. Bare exact-name text/datalist pickers are forbidden. [06](06-DATABASE.md), [09](09-DOTAPP-JS-AND-BRIDGE.md) §3.
9. **MUST** store app session state with **`DSM::use('Shop')`**. **MUST NOT** `$_SESSION` or `session_start()` ([20](20-CACHE-LOGGER-SESSION.md)).
10. **MUST** re-check every persist in **PHP** (`Auth::can`, 2FA code, ownership, validation). `crcCheck()` is transport — **once** per request, not again. Frontend modal/overlay/disabled control is **UX only**. Removing the overlay **MUST** still fail on the server ([08](08-FORMS-AND-SECURITY.md)).
11. **MUST** upload files with **`$dotapp().uploadFile`**. **MUST NOT** `FormData` + `load()` / `<fo-rm>`. PHP: **MUST** receive with the core class **`Uploader`** (`Uploader::use('<Module>')->images()->receive()`) — not `crcCheck()` on that endpoint, no `$_FILES` / `move_uploaded_file` / hand-written extension or MIME checks in a module. FE `accept=` is UX only ([48](48-UPLOADER.md), [09](09-DOTAPP-JS-AND-BRIDGE.md)).
12. **MUST** take persist values from `$request->data(true)` / `$request->query(true)` (original) — passwords, HTML, **URLs**, settings, tokens, ciphertext. `$request->data()` is the **protected** copy (`protect()` rewrites `)`, `=`, `%`, `&`…). SQL injection protection is **named / `?` bindings** when writing to the DB — **MUST NOT** store the protected string so `?q=Sabinov` does not become `?&#61;Sabinov`. Login/createUser/installer **MUST NOT** hash the protected string. **MUST** show every login failure (`crcCheck`, `form()` `null`/`false`, `Auth::login === false`). Canonical: [19](19-VALIDATION-AND-INPUT.md), [06](06-DATABASE.md).
13. **Login-required / admin routes (MUST):** HTML `{DACore prefixUrl}/{ModuleName}/…` + `Gate@login`. **POST API:** `/api/v1/auth|noauth/{Module}/…` + `#DACore:AuthTest@LoginAndCRC!` / `@CRC!` at the **start** of `initialize()`; handlers **MUST NOT** `crcCheck()` again. Register login-only handlers **only** inside `if (Auth::isLogged() === true)`. Those pages **MUST NEVER** render for anonymous users. Canonical: [03](03-MODULES-AND-ROUTING.md), [32](32-DACORE-RIGHTS.md).
14. **Documentation (MUST):** English. Every file/class gets a docblock. Every public/static method in **`Controllers/`** and **`Middleware/`** starts PHPDoc with **`CRCchecking —`** naming **where** CRC runs (exact prefix/middleware such as `#DACore:AuthTest@LoginAndCRC!`, or `this action`, or `none` for GET/upload/helper) — then a **purpose sentence** — tags alone (`@return array<string, mixed>`) are a **bug**. Then `@param` / `@return` / `@throws` with **meaning**, not only types. Inline comments **MUST** use the labels **`// Why:`** (every logical step), **`// About:`** (what the chunk is / what the record represents), **`// Section:`** (admin menu or route). **MUST NOT** restate the code (`// increment i`), prompt-echo, omit the labels, or leave dead code / bare `TODO`. **MUST NOT** write `CRCchecking — prefix … MUST NOT crcCheck()` and then call `crcCheck()` in that method. Canonical: [25](25-PERFORMANCE-AND-CODE-QUALITY.md) §7, [08](08-FORMS-AND-SECURITY.md), [03](03-MODULES-AND-ROUTING.md).
15. **Errors (MUST):** persist handlers in `try/catch` (`\Throwable`) — log, structured `ajaxReply`, **never** leak `$e->getMessage()`, **never** empty `catch`. `execute()` **MUST** get **both** callbacks (`$ok` and `$err`); omitting `$err` **throws**. **Every `catch` and every `execute()` `$err` MUST also report to the catch bus:** `Events::trigger('dotapp.catch', $payload)` then `dotapp.catch.error` (aborted) or `dotapp.catch.info` (recovered/expected), with the fixed payload (`severity, module, source, operation, message, exception, code, file, line, time` + `context` ids/counts, `user_id`) — no secrets, tokens, rights blobs or request bodies in it. Route it through **one** report helper per module (in **your** module, never a file under `app/modules/DACore/`) so a future debugger listener cannot break the reply. Canonical: [18](18-ERROR-HANDLING-AND-RETURN-VALUES.md) §9.
16. **Cheap I/O (MUST):** pick the smallest load — `exists()` / `COUNT(*)` / `limit(1)` / `select` only used columns / `paginate()` / one `join`. **MUST NOT** `->all()` then filter, N+1 in `foreach`, or `Config::db('cache')` “for speed”. Canonical: [06](06-DATABASE.md), [25](25-PERFORMANCE-AND-CODE-QUALITY.md) §2.
17. **Visible outcome (MUST):** the user always sees success and failure. **DACore admin:** **toast** through the one module request helper — [26](26-CONTROL-SLICE.md) §5 (`Notiflix.Notify`; there is no `$dotapp().toast()`). **Public:** mark the wrong field (red + message on the input). Canonical: [§2d](#2d-visible-outcome-must--law).
18. **Privilege and records (MUST):** no secret in a read-only view; no grant/mutate above the actor; SQL scoped to owner; own password needs current password; live routes; lockout covers 2FA if you built lockout. Public noauth that bots can hammer: **MUST warn** in chat (CAPTCHA optional — not MUST). Canonical: [11](11-AUTH-AND-CRYPTO.md) §11.
19. **Known attack vectors (MUST):** the catalogue in [24-ATTACK-VECTORS.md](24-ATTACK-VECTORS.md) is **law** — injection (SQL, XSS, command, template, deserialization), channels (headers, redirect, mail, SSRF, mass assignment), identity (CSRF, fixation, brute force, enumeration), access control (IDOR, escalation, wrong guard, tampered fields), browser headers, files/paths, abuse/rate limit, leaks, crypto, third-party/AI/prompt injection. **MUST NOT** ship a chunk that enables one. Open only the sections for the surface you touch, then run the **threat pass** ([24](24-ATTACK-VECTORS.md) §11) on the diff. Fix a vector in **your** module — **never** by patching `app/modules/DACore/`. A vector not listed there is still forbidden — apply the nearest row and **say it in chat**.
20. **Performance, schema and readability (MUST):** [25-PERFORMANCE-AND-CODE-QUALITY.md](25-PERFORMANCE-AND-CODE-QUALITY.md) is **law** — smallest I/O, bounded memory (page big sets, no O(n²), no full-array copies), **indexes designed for the queries you actually wrote** (FK + every `WHERE`/`JOIN`/`ORDER BY` column; composite order equality → range → sort; leftmost prefix; no duplicate prefix indexes), sane column types, cheap frontend (**reuse DACore assets** instead of a second library), and the documentation standard (§7: **`CRCchecking —` first** on controller/middleware public methods, PHPDoc **purpose sentence** then tags, labeled **`Why:`** / **`About:`** / **`Section:`**). Index and query **your** tables only — never `dacore_*`. Run the perf pass ([25](25-PERFORMANCE-AND-CODE-QUALITY.md) §8) with the finish gate.
21. **Layout and UX/UI (MUST):** general UX/UI principles **MUST** be followed **at all costs** on every visible control. Adding a button **MUST** include a padding check vs the parent on **all sides** (left, right, top, bottom). When buttons are the **last content** of a block, **almost always** pad **below**. A flush Save on the card edge is a **bug**. Canonical: [§2f](#2f-layout-and-uxui-must--law), [05](05-VIEWS-TEMPLATES-ASSETS.md) §8c, [33](33-DACORE-PAGES-AND-UI.md) §6.
22. **Module hooks (MUST):** useful side-effects **MUST** `Events::trigger('module.{mod}.{hook_name}.hook', …)` with the comment block and a `.hooks` row. **MUST NOT** fire on every save. Listen in **your** module; do not patch the owner. A DACore-bound module **MUST** read `app/modules/DACore/.hooks` first. No secrets on the bus. Canonical: [41](41-MODULE-HOOKS.md) §6.
23. **Extender (judge — not every method):** owner `exists()` + `call()`; ordinary result returns, only `isOriginal()` continues owner logic. Extender `extend()` belongs in `Listeners::register()`, target URLs in listener map, own Module routes or `[]`, controller string preferred. **MUST NOT** use `.loaded` for initialize-time, spray on every method, invent `next()`, return the marker, use Events, pass `$request`/secrets, or patch the owner / DACore. Canonical: [§2h](#2h-extender-judge--not-every-method), [12](12-SERVICES.md) §10.
24. **PHP version (MUST):** default **PHP 7.4+**. When **planning**, **ASK** whether to stay on 7.4+ or write for a higher version. No answer → 7.4+. **MUST NOT** ship PHP 8+ syntax (`match`, `?->`, union/`mixed`, named args, promotion, attributes, `enum`, `readonly`, `str_contains`, …) unless they named a higher version. Canonical: [§2i](#2i-php-version-must).
25. **User origin (MUST):** global users/email/session; origin is provenance, not isolation supplied by the framework. Your module **MUST** create and verify its catalog/profile mapping, use generic duplicate/foreign failures, enforce exact origin on login + 2FA + every route gate, and INNER JOIN the profile with a bound origin on lists/writes. DACore `dacore_login` is only its form allow-list. A DACore-replacement user admin **MUST** be asked and warned. No RCE, cross-origin IDOR, or grant of `dotapp.root` / DACore `users.*` from a custom form. Canonical: [42](42-DACORE-USER-ORIGIN.md).
26. **Installer key order (MUST):** `installer()` / `uninstaller()` keys run in **PHP array insertion order** (`foreach`). **MUST NOT** `ksort`, `uksort`, `krsort`, or `usort` those maps — string sort runs `1.0.10` before `1.0.9` and breaks dependent schema. Put the next version **after** the last key. Uninstall is reverse of that written order. Canonical: [07](07-SCHEMA-AND-INSTALL.md).
27. **Installer version keys MUST be written as quoted text (MUST):** DACore’s plugin zip scanner **does not execute** `Installation.php`. It only greps quoted semver array keys (`'1.0.0' =>` / `"1.0.0" =>`). **Every** `installer()` key **MUST** be that literal in the file (same for `uninstaller()` keys). **MUST NOT** `self::…`, `static::…`, class constants, variables, or any other expression as the **key** — the zip is rejected (`Installation.php has no version keys`, package version `0.0.0`). Constants belong **inside** the callback (`Installations@exist!` / `@insert!`). Pack the zip with [EX-D09](examples/EX-D09-dacore-pack-zip.md) — **MUST NOT** invent a packer. Canonical: [35](35-DACORE-INSTALL.md) §2 / §5.
28. **Installer/uninstaller failure propagation (MUST):** migration callback return values are ignored. Critical failures **MUST** report then throw a generic `RuntimeException`; `return`, `return false`, or only writing status `0` does not stop DACore. Check public API returns, every DB execute, and the final installation-marker insert. An uninstall throw keeps the module folder/registry available for retry. Delete only this module’s menu prefix and stop before dependent destructive steps. Canonical: [35](35-DACORE-INSTALL.md).
29. **Read scope (MUST):** when programming a DACore-bound `<Target>`, **MUST** read only `<Target>` + `app/modules/DACore/` (read-only) + framework core (read-only) + `AIRULES/`. **MUST NOT** open a sibling under `app/modules/` for an example or a look. A sibling joins the allow-list **only** when the user **named** it as the module this work extends / listens to / Extender-targets. Then **MUST** read `app/modules/<Named>/AIRULES/` first if it exists ([§2n](#2n-module-airules-must--law)). Examples come from `AIRULES/examples/`, not a live sibling. Canonical: [§1b](#1b-read-scope-must--law).
30. **Installer-only schema probes + MySQL-safe DDL (MUST):** physical schema discovery (`SHOW TABLES`, `information_schema`, `DESCRIBE`, `SHOW COLUMNS/INDEX`, `tableExists` / `columnExists` / `indexExists` and equivalents) **MUST run only inside an actually executing `Installation.php` install/uninstall callback**. Public/admin/runtime stores, routes, services, listeners, cron and `ensure*` helpers **MUST NOT** probe or lazily ALTER schema; cached/once-per-request probes still fail. Merely listing installer keys must not enable probes. Inside migrations: probe first, then `CREATE TABLE` / `ALTER TABLE`; **MUST NOT** emit `CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`, `ADD INDEX IF NOT EXISTS`, or `CREATE INDEX IF NOT EXISTS`. Helpers live in **your** module — **MUST NOT** call DACore `SetupGuard` / `SchemaCompat`. `DROP TABLE IF EXISTS` on uninstall is allowed. **HARD LAW — no runtime verification:** only the installer verifies schema, once per version. Runtime code **MUST NOT** lazily `CREATE`/`ALTER` on first use, filter rows with `SHOW COLUMNS`, branch on column existence, fail open when a table is missing, catch-then-repair, or query installation state per request. Column lists are PHP constants; a new column is a new installer version. Canonical: [07](07-SCHEMA-AND-INSTALL.md) §0, §0a1.
31. **HTML via Renderer (MUST):** when markup can be a template, it **MUST** be a template. PHP prepares data; `Renderer` + `.view.php` / `.layout.php` produce HTML. **MUST NOT** concatenate tables, grids, empty states, pager chrome, trees, or crumbs in Controllers/Libraries. A PHP HTML string is **only** for a named one-piece exception (`// Why:` + sandbox drop / `Page@paginate!` `<li>` / one tiny chip). Canonical: [§2j](#2j-html-via-renderer-must--law), [05](05-VIEWS-TEMPLATES-ASSETS.md) §1c.
32. **Planning depth (MUST):** a plan for a new module / first major surface / rewrite **MUST** list every DACore `Menu@register` row (or `No menu`), every page, every tab, and every control (what it does, default, persist). Length is not a defect. Canonical: [§2k](#2k-module-planning-depth-must), [45](45-MODULE-PLANNING.md).
33. **defaultSettings before routes (MUST):** **MUST NOT** compose wake lists or `Router` paths from Config that is only set later (another module’s `initialize()` / `defaultSettings()`, or your own defaults you never called yet). **MUST** `defaultSettings()` in `initializeRoutes()` before `return` **and** at the start of `initialize()`. Foreign prefix (DACore `prefixUrl`): literal own path (`/admin/<TargetModule>`) plus Config **after** it exists — **MUST NOT** hardcode their fallback. Canonical: [§2m](#2m-module-defaultsettings-before-routes-must--law), [03](03-MODULES-AND-ROUTING.md).
34. **Module AIRULES (MUST):** a host / extendable module **MUST** keep `app/modules/<ThisModule>/AIRULES/` that tells packs and extenders which routes, stems, and extras **this** module actually uses. When that folder exists on a **named** host, follow **project AIRULES + those files together**. Module rules **MUST NOT** weaken project law. **MUST NOT** open the host’s `PLAN/` when writing a pack. Canonical: [§2n](#2n-module-airules-must--law), [§2p](#2p-rule-stack-where-to-look-must--law).
35. **PLAN folder (MUST):** a new module / first major surface / rewrite **MUST** write `app/modules/<This>/PLAN/` (split files: laws, rules, positions) and implement from it. Chat-only / one-file plans fail. **MUST NOT** read a host’s `PLAN/` when writing a pack. Canonical: [§2o](#2o-module-plan-folder-must--law), [§2p](#2p-rule-stack-where-to-look-must--law), [45](45-MODULE-PLANNING.md).
36. **Rule stack (MUST):** project `AIRULES/` always; then named-host `AIRULES/`; then **this** module’s `PLAN/`. Priority 1 wins. Canonical: [§2p](#2p-rule-stack-where-to-look-must--law).
37. **Same class of bug (MUST):** one broken `load()` / `form()` (nested `data`, HTTP 400 → Request failed) **MUST** trigger a grep of **this module** and a fix of every sibling in the same chunk. Canonical: [§2q](#2q-same-class-of-bug--hunt-the-module-must--law), [09](09-DOTAPP-JS-AND-BRIDGE.md) §3.
38. **No unsolicited browser (MUST):** **MUST NOT** live-click admin/public pages to prove they work. Finish-gate grep + source UX. Click lists for the user. Browser only after they ask or say yes. Canonical: [§2r](#2r-no-unsolicited-browser--click-through-must--law).
39. **Occupied shared public GET (MUST):** to append `/sitemap.xml`, `/robots.txt`, `/rss.xml`, `/llms.txt` when another module may already own GET: GET passthrough (string body, never `Response`) + `->after` **and** global `Router::after`. Merge in after (valid → append, else generate; idempotent). **MUST NOT** a second `Router::get` alone, Events, Extender-replace just to append, or `Router::reset(true)`. Canonical: [03](03-MODULES-AND-ROUTING.md). CMS packs: `app/modules/CMS/AIRULES/10-SHARED-PUBLIC-FEEDS.md`.
40. **Telephony (MUST — only when the task has it):** a phone call, a PBX, an IVR menu, a voice agent, an extension or a call recording goes through the core part **`DotSIP`** — never cURL / `HttpHelper` and never hand-written plan JSON. Its webhook is the **one** POST that is not behind CRC or a login (DotSIP is not a browser, items 3 and 13 do not apply to it): own prefix `/api/v1/dotsip/<Module>/{token}`, secret compared with `hash_equals()`, answered with `return DotSIP::handle($request);`. The operator side (pages, click-to-call) stays an ordinary DACore surface behind `Guard` ([32](32-DACORE-RIGHTS.md) §3). Open [50](50-DOTSIP.md) + [EX-19](examples/EX-19-dotsip-telephony.md) before the first line of such a task; a task with no telephony **skips both**.

---

## 6. Identity reminder (paste into new PHP files)

```php
<?php
/**
 * DOTAPP MODULE FILE
 * - Controllers: Module:Controller@method!  (! = no DI params)
 * - Database: DB::module("RAW")->q(...)->all()|first()|execute() — execute MUST both callbacks; persist try/catch; raw() every ? is a placeholder (not in comments)
 * - Tables: {lowercase_modulename}_*  (Shop → shop_items) — NEVER items, dotapp_*, or dacore_*
 * - Templates: {{ var: $x }}  — NOT {{ $x }}. VIEW = outer file; setLayout+renderView fills {{ content }} in that view (or renderLayout / str_replace). HTML via Renderer (LAW, 00 §2j / 05 §1c): pages/tables/grids/empty/pager/tree/crumbs MUST be layouts. PHP markup ONLY for a named one-piece exception — NOT $html .= '<table' factories
 * - Forms: <fo-rm> only for real multi-field submit; row actions = load() + data-*; crcCheck() once (API prefix XOR action)
 * - FE ids: {{ enc(Shop.item.id): $id }} unique $key2 per field; Auth::can still required
 * - Privilege: no secret in read-only views; no escalate; SQL owner scope; own password needs current; warn user if public noauth is bot-bait (11 §11)
 * - Attacks (24): escape before echo ({{ var: }} does NOT escape); whitelist sort columns + insert columns; no input in header()/redirect/HttpHelper URL; no eval/exec/unserialize on input; random_bytes for tokens; hash_equals for secrets; throttle public POST; rights via YourModule:Rights@check
 * - JS: $dotapp — NOT jQuery $; after save/toggle MUST patch DOM + toast (no reload); MUST overlay until request ends (DACore admin: Notiflix or module; public site: module preloaders; desktop+mobile)
 * - Public site nav: mobile drawer slides L/R over the page; lock document scroll while open; drawer list scrolls; contacts+compact search in the drawer unless large search is its own mobile section
 * - Lists: accumulating records (users/logs/items) MUST COUNT+LIMIT + AIRULES/40 pager on first ship — NOT all() dump, NOT ?page= / replaceState / e.currentTarget
 * - Packs/host: about.php extra1…extra5 from AIRULES/46 (filemanager/template/…) so a host can list packs — NOT glob/include other modules (35 §3c, 46)
 * - Cheap I/O: exists/COUNT/limit(1)/needed columns/paginate/one join — NOT all() then filter, NOT N+1
 * - Memory: page big sets, keyed map instead of in_array in a loop, unset the raw copy, stream files — NOT load-all-then-filter
 * - Indexes (25 §3): FK + every WHERE/JOIN/ORDER BY column; composite = equality → range → sort; leftmost prefix; one comment line per index naming its query; never touch dacore_*
 * - Docs (25 §7): Controllers/Middleware public PHPDoc MUST start with CRCchecking — (exact prefix/middleware XOR this action XOR none); then purpose sentence, then @param/@return/@throws with meaning — NOT tags-only (`@return array<string, mixed>`); NOT prefix CRC + crcCheck() in the same method; inline MUST use labels // Why: (logical step), // About: (what this chunk is), // Section: (menu/route) — NOT narration of the code, NOT unlabeled Why prose
 * - Catch bus (18 §9): every catch + every execute() $err → one report helper → Events::trigger('dotapp.catch', $p) then 'dotapp.catch.error'|'.info'; payload = severity, module, source, operation, message, exception, code, file, line, time, context (ids/counts), user_id — NO secrets/tokens/rights/bodies
 * - Hooks (41): useful side-effects (SMS/mail/paid/lockout) MUST Events::trigger('module.{mod}.{name}.hook') + Hook/Why/About/Params/Use block + .hooks — NOT every save; NOT secrets; NOT patch the other module; NOT old shop.item.saved shape; DACore-bound MUST read app/modules/DACore/.hooks first
 * - Extender (12 §10): judge first; owner exists()/call(); ordinary result returns, only isOriginal() continues; extend in Listeners::register(); target listener routes; own Module routes or []; prefer controller string; NOT next(), marker response, Events, $request/secrets, duplicate, or DACore patch
 * - Search: growing result lists (articles/products) use server AJAX search; bounded single-choice picker = select/existing dotSelect2, NOT exact-name text/datalist
 * - 2FA boxes: $dotapp().twoFactor — do not invent OTP widgets
 * - Step-up 2FA: ASK in the plan (default no). If yes: DACore installer modal + twoFactor autoSubmit (32 §6 / EX-D10) — NOT a 6-digit field on the settings card, NOT on every Save
 * - Deletes: graphical confirm first — never alert()/confirm()
 * - UI copy: product language — never prompt-echo / “this user can…”
 * - Session: DSM::use('Shop') — NEVER $_SESSION / session_start()
 * - Save checks: PHP MUST re-verify — FE modal/overlay is UX only
 * - Files: $dotapp().uploadFile — NEVER FormData + load()/fo-rm; PHP MUST receive with Uploader::use()->receive() (AIRULES/48)
 * - Request: data() = protected; data(true) = original — MUST persist true (URLs/settings/HTML/passwords); SQL write = named bindings, not protect()
 * - Login-required / admin: {prefixUrl}/{Module}/… + Gate@login 403 Response; MUST register handlers inside Auth::isLogged()
 * - Occupied public GET (sitemap/robots/rss): GET passthrough string + after AND global Router::after; never a second GET alone (03)
 * - Comments: English; labels Why: / About: / Section: — not every line, not unlabeled
 * - PHP: default 7.4+; ASK in the plan for a higher version — NOT match / ?-> / union mixed / named args / promotion / attributes / enum / readonly / str_contains unless they said yes (00 §2i)
 * - Cursor: inherit parent model for subagents; ASK before expensive models; Composer 2.5 = file hunt only, not the coder
 * - Finish gate (LAW): after every chunk grep crcCheck once, enc ids, bound SQL, data(true), middleware vs action, Events::trigger vs .hooks — 00 §2c / 41
 * - Visible outcome (LAW): user always sees save/fail; DACore admin = search DACore then toast; public = mark the wrong field — 00 §2d
 * - Layout / UX-UI (LAW): buttons MUST have padding vs parent on all sides; when last in a block almost always pad below; never flush to the card edge — 00 §2f, 33 §6
 * - HTML via Renderer (LAW): when it can be a template it MUST be; PHP HTML string only for a named one-piece exception — 00 §2j / 05 §1c
 * - Planning depth (LAW): new module / first surface / rewrite plan MUST inventory every Menu@register row (or No menu), page, tab, control — length is OK — 00 §2k / 45
 * - PLAN folder (LAW, 00 §2o): write app/modules/<This>/PLAN/ as a split folder (not one chat file). Implement from it. MUST NOT read a host PLAN when writing a pack
 * - Rule stack (LAW, 00 §2p): 1 project AIRULES (always) 2 host AIRULES (if extending a named host) 3 this module PLAN. Priority 1 wins
 * - Same class of bug (LAW, 00 §2q): one broken load/form handler → grep this module and fix every sibling. load() nests data; HTTP 400/500 → Request failed
 * - No unsolicited browser (LAW, 00 §2r): do not live-click admin/public pages unless the user asked or said yes; finish-gate + source UX + a click list
 * - Cursor rules (LAW, 00 §2l): compact .mdc live in AIRULES/cursor/rules/. Agent MUST copy them to .cursor/rules/ + AGENTS.md to project root. MUST NOT invent a law only under .cursor/
 * - defaultSettings (LAW, 00 §2m): call defaultSettings() in initializeRoutes() before return and at the start of initialize(). MUST NOT build Router/wake paths from Config filled later (DACore prefixUrl). MUST NOT hardcode their fallback. Literal own path if the other module has not run yet.
 * - After a new Installation.php version: rename installed_*_install.php → install.php (agent does it)
 * - Installer DDL (LAW, 07 §0): probe SHOW TABLES LIKE / information_schema then CREATE/ALTER. MUST NOT CREATE TABLE IF NOT EXISTS / ADD COLUMN IF NOT EXISTS / ADD INDEX IF NOT EXISTS. Helpers in this module — not DACore SetupGuard
 * - DACore zip (LAW, 00 §2e): MUST copy AIRULES/examples/EX-D09-dacore-pack-zip.php.txt → dacore-pack-zip.php, run php dacore-pack-zip.php Module 1.2.0, delete the .php copy. MUST NOT invent a packer. Zip MUST have dainstall.php + init/ + inert root. MUST NOT leave install.php in the zip. Working tree stays install.php. NEVER pack app/modules/DACore/. Non-DACore: no zip.
 * - Installer keys (LAW, 00 §5 item 27): every installer()/uninstaller() key MUST be quoted text in the file ('1.0.0' =>). MUST NOT self:: / static:: / constants / variables as the key — DACore greps text, does not run PHP (rejects as 0.0.0).
 * - DACore: search DACore (read-only) + this module before writing a new library/widget — do not reinvent
 * - DACore menu: edit/detail MUST withMenu 7th $currentFile = registered list URL when the path is not under that leaf — NOT a menu row per edit URL
 * - Origin (42): global identity/session, not sandbox. Installer register result checked; create exact-id lookup; stamp + read token/id verify; login/2FA/every gate exact-origin + logout on mismatch; lists INNER JOIN profiles + bound origin; generic duplicate/foreign reply; ASK before listing another origin; no RCE/IDOR/escalation
 * - DACore: operators MUST keep 2FA on; step-up only when the user asked in the plan — then EX-D10 chrome (32 §6)
 * - DACore AI writes: ui_events (name = tool id) + DACore.AI.UIEvent on the matching page only
 * - Edit only this module + app/config.php (this module’s assets too). Do not edit other modules.
 * - Read only this module + DACore (read-only) + core (read-only) + AIRULES. Do not browse a sibling for a look or example unless the user named that sibling as the extend/listen/Extender target (00 §1b). If they named a host, read app/modules/<Host>/AIRULES/ first (00 §2n)
 * - Never edit app/parts/. Never edit app/modules/DACore/ unless the user themselves asked and confirmed the update wipe (00 §1).
 * - Never propose a DACore edit — implement in this module.
 * See AIRULES/00-AGENT-CONTRACT.md
 */
```

---

## 7. DACore is sacred (same rank as framework core)

This rulebook variant covers **framework + DACore**. DACore is an admin-UI **module**, not framework core — treat its files like core **by default**.

**Why:** DACore is installed and updated as a complete package. Any edit, patch, extra file, or “small addition” inside `app/modules/DACore/` **vanishes on the next DACore update**. There is no merge.

**Default:** **MUST NOT** edit DACore (files, assets, menu, settings). **MUST NOT** propose a DACore edit. Work **only** in the module you are programming (`app/modules/<YourModule>/`, including **that** module’s assets). Use public APIs: `DotApp::call("DACore:…")`.

**Informed exception:** If the user **on their own** asks to edit DACore **and** confirms they accept the update wipe, you may edit DACore for that request. Warn once, then wait. Vague “fix the admin” is **not** permission. Details: [§1](#dacore-files--strict-default-informed-exception-only).

| Never (default) | Instead |
|-----------------|---------|
| Edit any existing file under `app/modules/DACore/` | Current module + `DotApp::call("DACore:…")` |
| **Add** controllers, views, JS, CSS, SQL, or any other file into DACore | Create **your own** module: `app/modules/<YourModule>/` |
| Offer / suggest a DACore patch | Implement in the current module; do not mention DACore as a place to write |
| Quick-fix a DACore bug in place without an informed ask | Warn (wipe on update); only proceed if they still insist on editing DACore |
| Fork / copy DACore internals into DACore | Read DACore source **read-only**; call only documented APIs |

| Rule | Detail |
|------|--------|
| **Never write directly** to `dacore_menu`, `dacore_ai_tools`, `dacore_installations`, `dacore_modules`, `dacore_plugin_logs`, `dacore_settings`, `dacore_notifications`, `dacore_notifications_inbox`, `dacore_email_senders`, `dacore_email_templates`, `dacore_sms_senders`, `{prefix}users_rights*` | Use the registration / push / `Email@send` / `Sms@send` APIs. **Read** `dacore_modules.extra1`…`extra5` via `DACore:Plugins@listByContract!` / `@listByExtra!` (or a bound SELECT) — never `UPDATE` those columns from your module ([35](35-DACORE-INSTALL.md) §3c, [46](46-DACORE-EXTRA-CONTRACTS.md)) |
| Register menu / rights / AI tools | In **your** `Installation.php`, not per request |
| Installer-managed user groups (DACore 1.0.8+) | After registering rights, call `DACore:Roles@createGroup!` with stable `(creator, groupid)` and exact `module/rightname` pairs. It creates `editable=0`; assign/remove/delete via `Roles@*`. Never store its numeric id or write `users_roles*` / `users_rights` directly. [32](32-DACORE-RIGHTS.md) §1 |
| **Develop vs pack** | While coding: **`install.php`** + **live** root init files. After a new version: rename `installed_*` → `install.php`. User asks to zip a **DACore-bound** module (**including create+zip**): **MUST** [§2e](#2e-dacore-installable-zip-must--law) — pack with [EX-D09](examples/EX-D09-dacore-pack-zip.md) (copy `.txt` → `dacore-pack-zip.php` → run → delete). Zip has **`dainstall.php`** (rename from `install.php`), **`init/`** live copies, **inert** root init, **no** `install.php`, and every `installer()` / `uninstaller()` key written as quoted text (`'1.0.0' =>` — **not** `self::` / `static::` / constants). Working tree restored. Not a DACore module: no zip. **MUST NOT** pack `app/modules/DACore/` or invent a packer. [35](35-DACORE-INSTALL.md) §2 / §4–§5. |
| **New module menu** | **ASK** before scaffolding: shared nested (`0` → `2` → `1`, `withMenu` `$menuId` `''`) vs module-own. **No answer → shared nested.** Module-own **only** if the user explicitly chose it. Do not register “Return back”. [31](31-DACORE-MENU.md) |
| **Active sidebar on subpages** | Edit/detail **MUST** keep the list/section leaf highlighted. `withMenu` 7th `$currentFile` = registered list URL when the path is not under that leaf (`/users/4` vs `/users-list`). **MUST NOT** register a menu row per edit URL. [31](31-DACORE-MENU.md) Active sidebar |
| Render admin pages | `Renderer` + `.layout.php` → `DACore:Page@withMenu!`. Never build your own HTML shell. Never concatenate the fragment in PHP ([§2j](#2j-html-via-renderer-must--law)) |
| **Not Bootstrap** | DACore is **not** a Bootstrap app. No `bootstrap.bundle.js`. No `data-bs-toggle="tab"` (those clicks do nothing). Tab look = real GET subpages + **your** CSS. Grid = `<dot-grid>` / `<dot-col>`. [33](33-DACORE-PAGES-AND-UI.md) §0 |
| Missing widgets / ported UI | **MUST search DACore first** (read-only). Then **MUST** add CSS/JS in **your** module (`$css`/`$js` on `withMenu`) only if nothing fits. Prefix classes `{lowercase_modulename}_*`. Match DACore colors. Never patch DACore. |
| Admin JS / ports | DACore runs on **`$dotapp`**. jQuery may coexist for **UI only**. **All requests** use `$dotapp().form` / `load` / bridge — never `$.ajax`. Porting jQuery **is** writing a new `$dotapp().fn` library — **ask**, then rewrite (do not wrap `$.fn`). Playbook: [09](09-DOTAPP-JS-AND-BRIDGE.md) §4.C, [EX-15](examples/EX-15-dotapp-js-library.md). If DACore already ships the widget, use it. |
| **Notiflix** | **DACore admin shell only.** On `Page@withMenu!` you may use it (preferred) **or** your module overlay. Public / front-office pages **MUST** ship **module preloaders** — Notiflix is not there. Preloaders are **MUST** either way ([09](09-DOTAPP-JS-AND-BRIDGE.md) §3). |
| **Operator 2FA** | DACore operators **MUST** have at least one 2FA method (TOTP / SMS / email) and **MUST NOT** be able to turn it off. A **second** 2FA prompt: **ASK** in the plan (default **no**). When the user named an action, use the DACore installer modal + `$dotapp().twoFactor` `{ autoSubmit: true }` and verify in **your** module — not `Auth::confirmTwoFactor`. See [32](32-DACORE-RIGHTS.md) §6, [EX-D10](examples/EX-D10-stepup-2fa-modal.md). |
| **AI write → open page** | Write tools **MUST** return `ui_events` (`name` = tool id) when an admin screen shows that data. Page JS listens `DACore.AI.UIEvent`, filters by name, AJAX-refreshes — no `location.reload()`. Wrong page **MUST NOT** refresh. No secrets in payload. [34](34-DACORE-AI-TOOLS.md) §5. |
| **Lists / picker** | Growing users/logs/items results follow [40](40-DACORE-LIST-PAGER.md) plus server search where appropriate. Bounded choices use `<select>` / existing `dotSelect2`; only large remote choices use AJAX `dotSelect2`. Never exact-name text/datalist for known choices. |
| **Search DACore first** | Before a new JS/CSS library, `$dotapp().fn` widget, or page chrome: grep `app/modules/DACore/` (read-only) and your module. The base already has many subpages and libraries. Use what exists; write new code only in **your** module. **MUST NOT** grep a sibling module for chrome. [33](33-DACORE-PAGES-AND-UI.md) “Search DACore first”, [§1b](#1b-read-scope-must--law). |
| **Read DACore `.hooks` first** | Before scaffolding a DACore-bound module’s listeners / audit / mail-SMS history / template-delete protection: open **`app/modules/DACore/.hooks`** (read-only catalog). Subscribe in **your** module. Do not invent `module.dacore.*` or patch DACore. [41](41-MODULE-HOOKS.md) §6. |
| Permission guard | Your own `#YourModule:Rights@check!` — `#DACore:AuthTest@check!` **ignores** the rights you pass |
| Admin routes | Always prefixed with `Config::module("DACore","prefixUrl")` |

Start at [30-DACORE-OVERVIEW.md](30-DACORE-OVERVIEW.md).

---

## 8. Conflict resolution

| Conflict | Winner |
|----------|--------|
| Leftover `.cursorrules` / `*_AI_guide.md` vs AIRULES | **AIRULES** |
| Leftover `database_guide.md` invented APIs | **Ignore** — follow [06-DATABASE.md](06-DATABASE.md) |
| User explicit instruction to edit core | Ask once to confirm; still prefer not to |
| User wants a DACore change | **Do not propose** editing DACore. Implement in the current module. **If they themselves** ask to edit `app/modules/DACore/` **and** confirm they accept the update wipe: then edit DACore for that request. Otherwise **strict ban**. |
| Agent wants an example from another sibling while programming `<Target>` | **Forbidden** — `AIRULES/examples/` + DACore + `<Target>`. A sibling is readable **only** if the user named it as the extend/listen/Extender target ([§1b](#1b-read-scope-must--law)) |

---

## 9. Minimum reading map by task

| Task | Theory | Example (open one) |
|------|--------|--------------------|
| **Anything (always)** | **18** error handling / return values — incl. **§9 catch bus** (`dotapp.catch`) | — |
| Plan / Cursor credits | **00 §2b** — ASK before expensive subagents; inherit parent; Composer 2.5 = file hunt only | — |
| Plan / PHP version | **00 §2i** — ASK 7.4+ (default) vs a higher PHP; no answer → 7.4+ | — |
| Plan / new module, first major surface, or rewrite | **00 §2k** + **§2o** + **§2p** / **[45](45-MODULE-PLANNING.md)** — `PLAN/` in **this** module (split files); packs read host `AIRULES/`, not host `PLAN/` | — |
| Cursor `.mdc` / copied AIRULES folder | **00 §2l** — source is `AIRULES/cursor/rules/`; agent **MUST** copy into `.cursor/rules/` | [INSTALL.md](INSTALL.md) |
| **Any button / form / row action / pager (before writing it)** | **00 §2v** / **[26](26-CONTROL-SLICE.md)** — six parts in one chunk; action row; exact boot block; `$dotapp` not raw DOM; one request helper; `Reply::ok/fail` HTTP 200 + specific message | [EX-06](examples/EX-06-dotapp-js-boot.md), [EX-D02](examples/EX-D02-dacore-admin-page.md) |
| **After every code chunk** | **00 §2c** finish gate — CRC once, enc IDs, bound SQL, inputs, middleware / AuthTest conflicts | [17](17-CHECKLISTS.md) Finish gate |
| Stay-on-page save / errors | **00 §2d** visible outcome — DACore toast (search first); public = mark the wrong field | [EX-09](examples/EX-09-validation-and-errors.md), [EX-06](examples/EX-06-dotapp-js-boot.md) |
| Buttons / card footers / chrome spacing | **00 §2f** layout + UX/UI — padding on all sides; **bottom** when buttons are last in the block | [05](05-VIEWS-TEMPLATES-ASSETS.md) §8c, [33](33-DACORE-PAGES-AND-UI.md) §6 |
| Page / list / AJAX HTML fragment | **00 §2j** / **05 §1c** — Renderer + layout; PHP markup only for a named one-piece exception | [EX-05](examples/EX-05-renderer-page.md), [EX-D02](examples/EX-D02-dacore-admin-page.md) |
| New module | 00, 02, 03, **00 §1b** (read only this module + DACore — not siblings) | [EX-03](examples/EX-03-module-scaffold.md) |
| Pack / host / named extend | **00 §2n** + **§2p** — project AIRULES **plus** `app/modules/<Host>/AIRULES/` when it exists; **MUST NOT** open host `PLAN/` when writing a pack | `app/modules/<Host>/AIRULES/` |
| Admin `load()` / `form()` “Request failed” | **00 §2q** + **[09](09-DOTAPP-JS-AND-BRIDGE.md)** §3 — unwrap nested `data`; HTTP **200** + `status` 0|1; one hit → hunt **this module** | — |
| Live browser / “senior verify” | **00 §2r** — **MUST NOT** unless the user asked or said yes; write a click list instead | — |
| Route / middleware | 03, 04, 32 | EX-03 / EX-D01 — prefix `Gate@login` 403 + handlers inside `Auth::isLogged()` |
| Template / CSS / JS page | 05 (incl. **§1c HTML via Renderer law**, §8 product copy), **09 §3** public mobile nav | [EX-05](examples/EX-05-renderer-page.md), [EX-06](examples/EX-06-dotapp-js-boot.md) |
| Public website header / nav | **09 §3** “Public website mobile navigation” — drawer overlay, lock page scroll | [EX-05](examples/EX-05-renderer-page.md) |
| Stay-on-page save / toggle (live DOM) | **09 §3** (block-while-in-flight, desktop+mobile), **08** | **[EX-06](examples/EX-06-dotapp-js-boot.md)** |
| Paginated list (users, logs, items) | **40** list pager (HTML/classes/`live(el, e)`/COUNT) — **MUST** ship, **MUST** be AJAX | **[EX-D08](examples/EX-D08-list-pager.md)**, [EX-06](examples/EX-06-dotapp-js-boot.md) |
| **Module hooks / connect modules** | **41** — `module.{mod}.{name}.hook` + `.hooks` (not every save); DACore-bound **MUST** read `app/modules/DACore/.hooks` first | **[EX-16](examples/EX-16-module-hooks.md)** |
| **Replace a judged output (Extender)** | **12 §10** / **00 §2h** — owner `exists()`/`call()`; `extend()` in `Listeners::register()`; target listener routes; own Module routes or `[]`; controller string preferred; **MUST NOT** patch DACore | **[EX-17](examples/EX-17-extender.md)** |
| List search (articles, catalog, …) | **09 §3** “Interactive AJAX search” — **ASK** in the plan; lookup lists **MUST** unless declined | **[EX-06](examples/EX-06-dotapp-js-boot.md)** |
| Single-value picker (module, language, status, owner) | **09 §3** “Choice control vs searchable list” — bounded `<select>` / existing `dotSelect2`; large remote AJAX `dotSelect2` | DACore `dotSelect2` |
| List UX (filters, sort, empty, bulk, …) | **09 §3** “List UX” — **ASK** / **MUST** table | **[EX-06](examples/EX-06-dotapp-js-boot.md)** |
| Delete (confirm dialog) | **09 §3** “Confirm before delete” | **[EX-06](examples/EX-06-dotapp-js-boot.md)** |
| Custom `$dotapp` library / jQuery port | **09 §4** (esp. §4.C) | **[EX-15](examples/EX-15-dotapp-js-library.md)** |
| Database query | 06, 18 | [EX-04](examples/EX-04-database-crud.md) — `raw()`: every `?` is a placeholder, including comments |
| Tables / migrations | 07 (rename `installed_*` → `install.php` after a new version); **07 §0** probe-then-CREATE, **no** `CREATE TABLE IF NOT EXISTS` | [EX-13](examples/EX-13-schema-migrations.md) |
| **DACore zip / “create module and pack it”** | **00 §2e / §5 item 27** — **MUST** pack with [EX-D09](examples/EX-D09-dacore-pack-zip.md) (copy `.txt` → `dacore-pack-zip.php` → run → delete). Zip **MUST** have `dainstall.php` (renamed from `install.php`) + `init/`; **MUST NOT** ship `install.php` or invent a packer; `installer()` **MUST** have at least one quoted `'1.0.0' =>` | [EX-D09](examples/EX-D09-dacore-pack-zip.md), [EX-D04](examples/EX-D04-dacore-installer.md), [35](35-DACORE-INSTALL.md) |
| **Secure form (HTML fields + submit)** | **08, 09** | **[EX-01](examples/EX-01-secure-form-complete.md)**, [EX-02](examples/EX-02-secure-form-edit-api.md) |
| AJAX without a form (`load` only) | **08, 09** | [09](09-DOTAPP-JS-AND-BRIDGE.md) §3 |
| Encrypt IDs / unique `$key2` | **11 §8, 05, 08** | [EX-02](examples/EX-02-secure-form-edit-api.md), [EX-14](examples/EX-14-auth-and-2fa.md) |
| Validation / error responses | 19 | [EX-09](examples/EX-09-validation-and-errors.md) — **`data(true)`** = original; `data()` = protected |
| Config / keys | 10 | [EX-08](examples/EX-08-config-secrets.md) |
| Bridge click | 09 | [EX-07](examples/EX-07-bridge.md) |
| Auth / 2FA / permissions | **11** (incl. §11 privilege / secrets / SQL owner / bot **warn**), **09** (`twoFactor`), **19** (`data(true)`), **32** | [EX-14](examples/EX-14-auth-and-2fa.md) (login). Second prompt: [EX-D10](examples/EX-D10-stepup-2fa-modal.md) (**ASK**) |
| **Shop / custom register-login / user list** | **[42](42-DACORE-USER-ORIGIN.md)** — stamp origin, isolate by `origin_id`, ASK before a DACore-replacement admin, non-escalatable code | [11](11-AUTH-AND-CRYPTO.md), [24](24-ATTACK-VECTORS.md) |
| **Storing a file a visitor uploads (photo, avatar, attachment)** | **48** Uploader — the only allowed way; then **09** "File uploads" for the browser side | — |
| **Any attack surface (input, auth, output, upload, public endpoint)** | **24** attack vectors — open the matching section, then §11 threat pass | [EX-01](examples/EX-01-secure-form-complete.md), [EX-14](examples/EX-14-auth-and-2fa.md) |
| **New table / migration / any loop or query you care about** | **25** performance — §1 memory, §2 I/O, **§3 indexes**, §4 column types, §5 big lists, §6 frontend. **07** = `installer()` keys in written order, **no ksort** | [EX-13](examples/EX-13-schema-migrations.md), [EX-04](examples/EX-04-database-crud.md), [EX-D04](examples/EX-D04-dacore-installer.md) |
| **Every file you write (CRCchecking + PHPDoc purpose + Why/About/Section)** | **25 §7** | [EX-01](examples/EX-01-secure-form-complete.md) |
| Cache / logs / sessions | 20 | [EX-10](examples/EX-10-cache-logger-session.md) |
| Email / SMS / QR | 21 | [EX-11](examples/EX-11-email-sms-qr.md) |
| AI / search / MCP | 22 | [EX-12](examples/EX-12-ai-search-mcp.md) |
| Services index | 12 (`dotapp.catchall` = core debug funnel); **41** = `module.{mod}.{name}.hook` + `.hooks` | [EX-16](examples/EX-16-module-hooks.md) |
| Tests | 13 | — |
| Anything uncertain | 14, 15, **23**, **36**, then `app/parts/` | examples/README.md |
| **Debug / “it doesn’t work”** | **23** (grep middleware + `crcCheck` count first; §1b catch trail; **§1c `dotapp.catchall` event tracer**; DACore = §7) | [EX-01](examples/EX-01-secure-form-complete.md), [EX-10](examples/EX-10-cache-logger-session.md) |
| **Debug tool / see all events** | **01** `dotapp.catchall` (core fires every `trigger()`); **18** §9 `dotapp.catch` (failures); **41** `module.{mod}.{name}.hook` + `.hooks` — listener in **your** module | [EX-10](examples/EX-10-cache-logger-session.md), [EX-16](examples/EX-16-module-hooks.md) |

### DACore admin layer

| Task | Theory | Example |
|------|--------|---------|
| **Any DACore work (start here)** | **30** | — |
| New admin module | **45** (every `Menu@register` row, page, tab, control + security), 30, **31 (ASK menu layout)**, 32, 35 | [EX-D01](examples/EX-D01-dacore-module-skeleton.md) |
| Menu items | **31** (default nested `0` → `2` → `1`; module-own only if asked) | EX-D01 |
| Permissions / route guards | 32 | EX-D01 |
| Operator 2FA / second prompt after login | **32 §6** (**ASK**, default no), **09** (`twoFactor` `{ autoSubmit: true }`) | [EX-D10](examples/EX-D10-stepup-2fa-modal.md), [EX-14](examples/EX-14-auth-and-2fa.md) |
| Admin page, dotgrid, tables | 33 (incl. §3 AJAX pager; **search DACore first**) | [EX-D02](examples/EX-D02-dacore-admin-page.md) |
| Component classes / `core.css` / feature CSS | **[33-DACORE-COMPONENT-USAGE.md](33-DACORE-COMPONENT-USAGE.md)** | — |
| Admin edit/detail sidebar | **31** Active sidebar — `withMenu` 7th `$currentFile` | [EX-D02](examples/EX-D02-dacore-admin-page.md) |
| New admin library / widget / `$dotapp().fn` | **33** “Search DACore first”, **09 §4** | [EX-15](examples/EX-15-dotapp-js-library.md) |
| AI tools | 34 (incl. §5 `ui_events`) | [EX-D03](examples/EX-D03-dacore-ai-tool.md) |
| Installer wiring | **35** (incl. **§3c extra1…extra5**) + **[46](46-DACORE-EXTRA-CONTRACTS.md)** index + **[46-contracts/](46-contracts/README.md)** deep I/O + **00 §2e** | [EX-D04](examples/EX-D04-dacore-installer.md) |
| **User origin / custom login / shop accounts** | **[42](42-DACORE-USER-ORIGIN.md)** — global identity/session trust model; checked register/create/stamp/read; login+2FA+every gate; joined/bound origin lists; DACore form allow-list caveat | [11](11-AUTH-AND-CRYPTO.md), [32](32-DACORE-RIGHTS.md) |
| Inbox notifications | **37** | [EX-D05](examples/EX-D05-dacore-notifications.md) |
| DACore quirks | 36 | — |
