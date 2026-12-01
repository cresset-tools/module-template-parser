# Changelog

Notable changes to `mage-os/module-template-parser`. Releases up to 0.3.0 were published as
`cresset/module-template-parser`, and 0.1.0 as `cresset-tools/module-template-parser`.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[semantic versioning](https://semver.org/spec/v2.0.0.html). Pre-1.0, so the public API may
still move between minor versions.

Entries say what changed and why it mattered. A line that only names a file has been left out.

## [0.4.0] - 2026-12-01

The move to [Mage-OS Lab](https://github.com/mage-os-lab/module-template-parser), under the
lab's naming, the fixes from a whole-project review before the donation, and Mage-OS 3.6.0.
Verified on Mage-OS 4.0.0, which ships 3.6.0's filter unchanged: with compiled DI, Parser mode
rendered a store's emails, CMS blocks and pages, and addresses byte for byte as Magento's
filter did, and Shadow mode recorded no divergence.

### Added

- **Mage-OS 3.6.0.** Compatible mode matches 3.6.0's deferral and neutralizer behaviour as well
  as 3.5.0's. 3.6.0 resolves a directive an included template defers - `{{inlinecss}}` - at the
  root template through `Template\DeferredDirectiveRegistry`, where 3.5.0 resolved it in the
  innermost `{{if}}`, `{{else}}` or `{{depend}}` body of the root around the include and so
  inlined the stylesheet over that body alone. The neutralizer now always encodes, which this
  engine's always did. Recorded against both releases, the corpus differs only in that
  placement. The Magento layer reads which the store runs - `HostDeferral` looks for the
  registry among the framework filter's constructor arguments - and on 3.5.0 declines a render
  whose include asks for a stylesheet from inside a body, so Parser mode hands it to the
  filter. Outside a store, `Options::withDeferralResolvedAtRoot(false)` targets 3.5.0.
- **A parity corpus per target release**: `tests/fixtures/legacy/cases-3.5.0.json` (was
  `cases.json`) and `cases-3.6.0.json`, each replayed with the options a store on that release
  gets. A deferral pass renders `{{inlinecss}}` through included child templates, which the
  corpus never reached before, and `DeferralParityTest` replays those cases with their
  includes. The recorder reads the target off the tree, and the "Fixtures vs current Mage-OS"
  job re-records the 3.6.0 file only.
- **A deliberate difference on filters from before Mage-OS 3.5.0.** A filter without
  `Template\DirectiveOutputNeutralizer` prints a value's `{{` as written or re-parses it as a
  directive; this engine encodes it on every host and never re-parses a value. On a Mage-OS
  3.4.0 store every address render with `{{` in a value differed for that reason alone - in
  the one-line format a street of `Hoofdstraat 1 {{var city}}` came out as
  `Hoofdstraat 1 Utrecht`.
  The module's output stays as it is and is no longer reported as a divergence:
  `HostOutputNeutralizer` reads whether the framework filter takes the neutralizer, and on
  one that does not, a render that differs is rendered again with the neutralizer marking
  instead of encoding. If that shows the difference is only where a value's own `{{...}}`
  construct stands (`DeliberateDifference`), Shadow and Parser record it in a new
  `deliberate` counter of the Shadow table, which counts as clean; Parser serves its own
  output for it, and does not fall back. Any other difference in the same render is still a
  divergence, and a filter that cannot be read counts as the current one.
  `template:shadow:report` lists those templates under `DELIBERATE` with the reason, and
  `template:diff` lists them as `deliberate` - not counted by `--fail-on-divergence`, and in
  JSON under `deliberate` and `deliberate_differences`, apart from `divergences`.
  `tests/fixtures/legacy/address-formats-3.4.0.json` records 3.4.0's own address renders,
  and every one agrees or differs only this way. `setup:upgrade` adds the column.

### Changed

- **Renamed** to the lab convention:

  | | was | now |
  |---|---|---|
  | Composer package | `cresset/module-template-parser` | `mage-os/module-template-parser` |
  | PHP namespace | `Cresset\TemplateParser` | `MageOS\TemplateParser` |
  | Magento module | `Cresset_TemplateParser` | `MageOS_TemplateParser` |
  | Shadow table | `cresset_template_shadow` | `mageos_template_parser_shadow` |

  The configuration paths (`system/template_engine/mode`, `parser_shadow_rate`), the
  `bin/magento template:*` commands and `vendor/bin/template-parser` keep their names. Code
  that referenced the engine's classes directly - a custom port, a `di.xml` argument - needs
  the new namespace, and a project `di.xml` that named one of this module's plugins
  (`cresset_template_parser*`) should use `mageos_template_parser*`.
- **Shadow's history carries over.** A schema patch moves every row of
  `cresset_template_shadow` into the new table and drops the old one, so "clean since" and the
  renders since the last divergence survive the upgrade. A row the store recorded under the new
  name before the patch ran - `setup:upgrade` creates the table and enables the module first,
  and cron does not wait - is merged with the old one rather than replacing it: counters add
  up, the earliest first comparison and the latest divergence stand. Refusals and crashes
  recorded under `Cresset\TemplateParser\...` class names are renamed, so the report's advice
  still recognises them. A data patch could not do it: data patches run in a transaction,
  where Magento refuses the `DROP TABLE`. Magento's `migrateDataFromAnotherTable` could not
  either: it fails a fresh install, which has no old table.
- **`composer.json` conflicts with `cresset/module-template-parser`**, so the two cannot be
  installed side by side - two plugins on every filter, and the old module recreating the
  table the patch drops. The unused `symfony/string` requirement is gone.

### Fixed

- **The module no longer breaks every render on Magento Open Source 2.4.x and Mage-OS 3.4.0
  and earlier.** `LayoutBlockRenderer`'s constructor was typed against
  `Magento\Email\Model\Template\Filter\BlockDirectivePolicy`, which only Mage-OS trees
  hardened since 2026-09-08 have. Magento's DI reflects constructor types before it builds
  anything, so on every other host the plugin on every template filter could not be built -
  every CMS page, email and address format failed, Legacy mode included, and
  `setup:di:compile` failed in production mode. The policy is now reached through the
  module's own `BlockClassPolicy` port, which looks it up by name and restricts nothing
  where the host has none. A project `di.xml` that set the `blockDirectivePolicy` argument
  should drop it.
- **Shadow and Parser work on a store without compiled DI.** In developer mode, or default
  mode without `setup:di:compile`, Magento's generated Interceptors redeclare every public
  method, and the plugin read each redeclared `*Directive()` as one a module had plugged. Every
  render with a directive in it was declined: Shadow recorded refusals, which count as clean,
  so `template:shadow:report` said "No divergences" over zero comparisons. The plugin now asks
  the plugin list whether a directive method really has a plugin.
- **`template:check` reports a plugged directive as a plugin, and stops reporting stock
  ones.** It read a directive method as a module's whenever a non-Magento class declared it,
  so over a module's preference subclass - whose generated `Vendor\...\Interceptor`
  redeclares every inherited method - each stock directive was a warning (about 1,300 on one
  store), while a real plugin such as Page Builder's `afterCustomvarDirective` went
  unreported. It now uses the plugin's own rule: a generated Interceptor's method counts as
  the one it stands in for, and a stock directive counts only when the plugin list has a
  plugin on it, named in the warning.
- **Other modules' plugins on `filter()` apply to a Parser render whichever side of this
  module's plugin Magento sorts them.** A plugin sorted inside this one ran only inside
  `$proceed` - on legacy's render, never on this engine's - so Parser served without it and
  Shadow compared a render with it against one without. Which side Page Builder's
  `afterFilter` lands on is not up to either module: it has no `sortOrder`, and Magento's sort
  compares a missing `sortOrder` with an overflowing subtraction, so the order follows module
  load order. The `before` and `after` plugins inside this one now run on this engine's
  render as the Interceptor runs them on the filter's; a filter with an `around` plugin
  inside is left to the filter.
- **Shadow does not compare a legacy render that left a `:deferred:` placeholder.** The
  filter's depth meter stays a level deep after any render that raised (see the
  `template:diff` entry below), and on a store that holds for the rest of the PHP process -
  a cron or queue consumer sending many emails - so each later email whose include defers
  `{{inlinecss}}` is rendered as a child and keeps the placeholder. That is what the store
  sends, under Legacy too, but compared it was recorded as this engine diverging. Such a
  render is now not recorded in Shadow, and not compared in a sampled Parser render. Parser
  itself does not use the meter, and serves those emails resolved.
- **The plugin chain is read the way Magento's `PluginList` returns it.** `getNext()` keys its
  answer by `DefinitionInterface::LISTENER_BEFORE`, `LISTENER_AROUND` and `LISTENER_AFTER`
  (1, 2 and 4), and the two entries above read `'before'`, `'around'` and `'after'` - the
  keys of the test suite's fake plugin lists. On a store, then, no plugin inside this one
  ran on a Parser render, an `around` plugin inside was not detected and so not left to the
  filter, `template:diff`'s candidate got only the plugins outside this one, and
  `template:check` named no plugin on a plugged directive (it still found the directive).
  Every fake list now uses the constants, and `RealPluginListTest` checks the reading against
  Magento's own `PluginListGenerator` and Interceptor trait when `MAGENTO_ROOT` names an
  install.
- **A directive only the store's filter renders is declined inside `{{template}}` includes
  too.** A module's `{{coupon}}`, or a plugged stock directive, was handed to the filter at the
  top level but served as escaped text when it appeared in an included header or footer.
- **Protected, private and static `*Directive()` methods count.** Legacy dispatches through
  `ReflectionClass::getMethod()->invokeArgs()`, which reaches all of them; the plugin and
  `template:check` only looked at public ones. `template:check` also now recognises
  `{{coupon2}}` and `{{coupon_x}}` as `{{coupon}}`, as the store does.
- **Parser mode no longer serves output the store would not render.**
  - `{{customvar}}` reads the rendering filter's store, or the current one, where it read the
    default-scope value for every store view.
  - A `{{template}}` include in a plain-text email has its tags stripped and is trimmed, as
    `AbstractTemplate::getTemplateContent()` does; the text/plain body carried the header's
    `<!DOCTYPE html>` and tables.
  - `{{template}}` on a filter no template model drives - CMS, Widget, catalog - is left to the
    filter, which prints `{Error in template processing}`; it was served the email footer.
  - `{{widget}}` is left to the filter everywhere but the Widget filter, which is the only one
    with a `widgetDirective()`; on the transactional Email filter legacy prints it as text.
  - A widget type no `widget.xml` declares renders nothing, as `generateWidget` does.
  - `{{media}}` entity-decodes its parameters like every legacy `mediaDirective`, so images
    the WYSIWYG editor saved as `{{media url=&quot;...&quot;}}` render instead of being
    refused.
  - `{{inlinecss file=$var}}` resolves the variable.
  - `{{store _query="..."}}` keeps the written query string.
  - `{{trans}}` translates with Translate Inline suspended, as `transDirective` does, so no
    `{{{...}}}` editing markers reach a page or an email.
  - A custom directive's modifiers count only right against its `}}`, as `SimpleDirective`
    reads them, and a ProcessorPool entry named like a stock directive no longer replaces it.
  - The custom-directive `FilterPool` is wired, so a custom directive with modifiers or
    default filters renders on a store instead of being refused.
- **A port's refusal is a declined directive, never an error.** `{{store}}` through the
  backend URL model, and the same from `{{media}}`, `{{view}}`, `{{customvar}}` and
  `{{protocol}}`, escaped the render and became "Error filtering template".
- **A numeric parameter name (`1="x"`) is no longer a TypeError.**
- **No method on a template variable is ever called, in any posture.** Strict and lenient
  fell back to any public argument-less `get*`/`has*`/`is*` method and to public properties,
  chaining through what each returned, so template text could walk from the email model to
  whatever its accessors reach - running each one. Every posture now reaches objects only
  through `getData()`, as Magento's `StrictResolver` does: `a.getB()` reads `getData('b')`,
  and the one real call is the host's `this.getUrl()`. Library code that relied on getters in
  strict or lenient mode should put the values in the data bag or the variables. Compatible
  mode also reads `getData()` without asking `hasData()` first, as the filter does, so a value
  a model computes in an overridden `getData()` renders.
- **`--mode` and the REPL's `:mode` are gone**, as 0.3.0 announced; use `--posture` and
  `:posture`.
- **The `bin/magento` command items in `di.xml` are named `mageos_template_parser_*`**
  throughout; four of the six had lost the `_parser`. A project `di.xml` that removed or
  replaced one by name should use the new name.
- **`entity_id` in the Shadow table is a `bigint`.** Every upsert reserves an id whether or not
  it inserts a row, so a busy Parser store used up an `int`'s ids long before it had that many
  rows - after which MySQL updates the wrong template's row and MariaDB rejects every write.
- **A Shadow table that cannot be written is warned about once per PHP process**, not once per
  request, which with a DI-shared recorder was once per page view.
- **The rollout gate (`template:shadow:report`) no longer passes on no evidence.**
  - `--since=-24h`, `-7d`, `-30m` and `-1w` count back from now; PHP read them as UTC
    offsets, landing hours in the future, so every divergence predated them and the gate
    passed for ever. A `--since` that parses as the future ("7 days", "tomorrow") is refused.
  - Exit 2 ("nothing recorded") now means no comparisons in scope, not no rows: a store view
    in Parser that only served, or a `--since` window no template was compared in, exited 0.
  - Renders recorded against admin (store 0) - emails sent with no store view - are reported
    and gated instead of being filed under deleted store views.
- **`--store` takes a store view code as well as an id, and refuses anything else.** It was
  cast with `(int)`, so `--store=nl` was store 0 - and `template:shadow:clear --store=nl`
  deleted the admin store's rows and reported success.
- **`template:diff` compares against the filter's own render, in the store asked for.** The
  "today" side went through the store's filter, which carries this module's plugin: on a store
  view in Parser it was this engine, compared with itself, and in Shadow every CLI render was
  recorded into the live table. And `getProcessedTemplate()` stopped the store emulation
  before the comparison ran, so `--store=2` compared the CLI's own store.
- **`template:diff`'s candidate gets the store's other plugins on `filter()`.** The "today"
  side went through the filter, so every module's `afterFilter` ran on it - Page Builder's,
  which decodes its HTML Code elements, among them - and the candidate was this engine's bare
  output: 427 of 578 CMS items on one store differed for that alone. The candidate is now
  handed back into the same filter and served where a Parser render is, so it gets exactly
  the plugins a Parser render gets. Emails included.
- **`template:diff` renders each CMS item for its own store view.** The CMS page filter is
  one shared instance that remembers the first store it was asked about, so in a run over
  several store views every view after the first rendered `{{config}}` and `{{customvar}}`
  for the first - false phone number and address differences.
- **`template:diff` counts the filter's error message as legacy failing.** The Email filter
  catches what a render raised and prints `Error filtering template: ...` (developer mode)
  or "We're sorry, an error has occurred while generating this content." in place of the
  template. Taken as a render, a template neither engine could render - a theme `.phtml` the
  CLI cannot find, a warning under the store's error handler - was reported as "renders
  today, refused here"; it is now agreement, as both failing always was.
- **`template:diff` no longer corrupts the rest of a run after the first legacy failure.**
  `Framework\Filter\Template::filter()` steps the shared `FilteringDepthMeter` down on entry
  and back up only when it returns - no `finally`, on 2.4.x and Mage-OS 3.5.0 and 3.6.0
  alike - and the filter takes a render to be the root by that depth. A render that raised
  (the Email filter catches it, and under the store's error handler a warning raises) left
  the meter a level deep, so every later render acted as a child and left its includes'
  deferred directives unresolved: 112 templates on one 2.4.5 store differed only for that,
  with a `:deferred:` placeholder in the "today" output. Each legacy render, and each call
  back into the filter for the candidate, now restores the meter to the depth it found.
- **A CMS Page Link widget no longer counts as a divergence.** Without a template it renders
  through `Html\Link::_toHtml()`, which gives the link a random `id="idXXXXXXXX"` per render,
  so Shadow and `template:diff` counted every page with one. The comparisons look past that
  one id; what is served is unchanged.
- **`diff --format=json` no longer prints an empty line** when an excerpt cut a multibyte
  character; every console JSON output substitutes invalid UTF-8 and fails loudly otherwise.
- **`template:check` and `template:diff` no longer leave out a source without saying so.**
  With the store's database down, `diff --source=all` compared the codebase files alone and
  exited 0, and `check` named the skip only under `-v`. The database sources did not even
  count as unavailable: `ResourceConnection` builds without a database, and the failed query
  was taken for a missing table, so each read as empty. The database is now asked (`SELECT 1`),
  a read that fails partway is a failure rather than an empty table, and every skipped source
  is named on stderr with the reason (and under `skipped` in the JSON report). Both commands
  exit **3** when a source could not be read while a store is there, or when it was asked for
  by name; an error in what was read still exits 1.
- **`template:check` exits 2 when there was nothing to check**, and the codebase source judges
  paths below its root, so a checkout under a `tests/` directory is no longer empty.
- **The report's advice fits the refusal.** A construct the filter reads differently points at
  `diff`, which shows both readings, not `check`; a CMS block by id says nothing needs
  changing; and a product, category or address template is no longer sent to
  `--source=all`, which holds none of them.
- **The test suite fails on any PHP warning, notice or deprecation**, and raises a
  `memory_limit` below 512M so `php vendor/bin/phpunit` runs on a stock php-cli.
- **CI:** `setup-bougie` runs with telemetry off; the parity-drift job resolves dependencies
  before `tools/document-language.php` needs them, and runs on changes to `src/` and
  `docs/directives.md` too.
- **Compatible mode answers as a store does when legacy warns.** Every store installs
  Magento's error handler, which turns a PHP warning into an exception, and the Email filter
  renders that as its error message in place of the whole template. The parity corpus was
  recorded with warnings swallowed, so it pinned output no store sends: `{{var a}}` of an
  array as `Array`, `{{var a.b}}` on an array without `b` as nothing. Both are now refused in
  compatible mode, so Parser falls back and the customer gets what they get today; an array
  argument to `{{trans}}` renders `Phrase`'s raw text, as the store does. The corpus is
  re-recorded under the store's handler (`tools/record-legacy.php` records such a case as
  outcome `error`), and so are `docs/directives.md`, `tools/parity.php` and the "today" side
  of `template:diff`.
- **An apostrophe no longer ends a single-quoted value.** `{{trans 'Don't forget'}}` read
  `n't` as the closing quote, and the "quote" opened at the real one swallowed the template
  out to the next apostrophe - three paragraphs became `<p>.</p>`, in every posture and with
  no error. A quote now opens a value only where one starts (after `=`, or first after the
  directive's name) and closes it only where it ends a word, as the filter's trans pattern
  reads it. `LegacyReading` uses the lexer's own rule, so what the Magento layer declines is
  exactly what the lexer reads differently; a stock template like the order-cancellation email
  is no longer declined for its apostrophes.
- **Lexing and parsing are linear.** A chain of broken openers, unterminated quotes, many
  unknown paired directives, a long `{{if}}` or `{{for}}` body and unclosed custom directives
  were each quadratic - 100 KB of crafted CMS content cost seconds on every Shadow render. A
  run-on is now seen however far away the next `{{` is (it was missed beyond 64 bytes, and
  both branches of an `{{if}}` rendered), and harmless run-ons no longer fill the list that
  hid a fatal one after sixteen of them.
- **`{{layout}}` drops `template`, `module_name` and `area` however they are spelled.**
  `setDataUsingMethod()` resolves `Template=` and `tem_plate=` to `setTemplate()` just as it
  does `template=`, so dropping only the lowercase keys let template text choose an admin
  `.phtml` for every block in an allowed handle.
- **`{{widget}}` never forwards a non-frontend `area`**, which let template text render an
  admin `.phtml` through a widget's `template`, as `{{block}}` already prevented.
- **An `{{inlinecss}}` inside an `{{if}}`, `{{else}}` or `{{depend}}` is declined in
  compatible mode.** The filter inlines that stylesheet over the body it sits in, on every
  version; this engine handed it to the host for the whole email, so Parser mode served
  different markup without saying so. It is now a policy violation, and Parser mode hands the
  render to the filter. The stock templates name their one stylesheet in the header include,
  at the top level, and are unaffected.
- **The recording tools work against Mage-OS 3.6.0.** Its filter resolves
  `DeferredDirectiveRegistry` through the global ObjectManager, which the tools' harness could
  not serve, so every case recorded as a legacy fatal - the 23k-line drift the "Fixtures vs
  current Mage-OS" job reported. With the registry handed in, 3.6.0 records the old corpus
  byte for byte as 3.5.0 did.

### Upgrading from cresset/module-template-parser 0.3

On a store that runs the old module, in this order:

1. `bin/magento module:disable Cresset_TemplateParser`, while the old code is still
   installed. It clears the generated classes and the cache, which still name the old
   classes; without this, step 3 cannot boot (`Class "Cresset\TemplateParser\..." not found`).
   Do not run `setup:upgrade` between this step and the next: with the old module disabled
   but installed, the declarative schema drops `cresset_template_shadow` before anything can
   move its rows.
2. `composer remove cresset/module-template-parser && composer require mage-os/module-template-parser`
   - both, in one go. The packages conflict, so `composer require` alone refuses.
3. `bin/magento setup:upgrade` - enables `MageOS_TemplateParser`, drops the stale entry from
   `app/etc/config.php`, creates the new table and moves the rows across.
4. In production mode, `setup:di:compile` and the static content deploy, as after any module
   change.

The engine setting is unchanged, so each store view stays on the stage it was on. A
`Cresset_TemplateParser` row stays behind in `setup_module`; it is harmless, and can be deleted.

A build-and-deploy pipeline that keeps `app/etc/config.php` in version control can skip step
1: change the package, replace `Cresset_TemplateParser` with `MageOS_TemplateParser` in
`config.php` in the same commit, and let the build compile from scratch. The deploy's
`setup:upgrade` moves the rows.

## [0.3.0] - 2026-10-13

The rollout release: the engine is chosen per store view in configuration — Legacy, Shadow,
Parser — and operated from `bin/magento`. Closes #1, #2 and #7.

### Upgrading from 0.2

- **The plugin is wired by the module.** Installing 0.3.0 and running `setup:upgrade` changes
  no rendering, because every store view starts in Legacy. A project module that declared
  `TemplateFilterPlugin` itself should drop that declaration, or every render is intercepted
  twice.
- **`ShadowComparator`'s `enabled` argument is gone.** A project module that set it in
  `di.xml` should remove that entry and set the stage instead:
  `bin/magento config:set --scope=stores --scope-code=<code> system/template_engine/mode shadow`.
- **`setup:upgrade` creates the `cresset_template_shadow` table**, and adds Magento_Newsletter
  and Magento_Customer to the modules this one loads after.
- **The plugin is declared on `Magento\Framework\Filter\Template`**, not the Email filter, so
  that it reaches address formats. A project module that re-declared `cresset_template_parser`
  on the Email filter should drop it; the Email filter's own setters are captured by a second
  plugin, `cresset_template_parser_state`.
- **Shadow no longer writes to `system.log`.** Read `bin/magento template:shadow:report`.
- **`--mode` is `--posture`.** `--mode` still works for this release, with a warning.
  `--posture=legacy` does not: use `compatible`.
- **The magerun module is gone.** Drop `~/.n98-magerun2/modules/template-parser` or any
  project yaml naming `Cresset\TemplateParser\Console\Magerun\*`; with the module enabled,
  magerun runs `template:*` like any `bin/magento` command.

### Added

- A per-store-view setting chooses the engine: **Stores › Configuration › Advanced › System ›
  Template Engine** (`system/template_engine/mode`), with **Legacy**, the default, and
  **Shadow**. Rolling out is now a configuration change per store view instead of two `di.xml`
  entries in a project module, and a Shadow run is evidence for the store view it ran in.

- **Parser** mode serves this engine's output, and hands any render it declines — a refusal,
  a render the policy cut short, an exception from the host, a crash — to the legacy filter, so
  a fallback is byte for byte what Legacy serves. `system/template_engine/parser_shadow_rate` (1% by default) also renders
  that share of Parser's renders through the filter and compares them, so a divergence after
  the switch still fails `template:shadow:report`. The Shadow table counts what Parser served
  and what fell back, and `template:status` shows a Parser store view's sample rate. (#2)

- Shadow records every comparison in a `cresset_template_shadow` table, one row per store view
  and template, counting agreements, divergences, refusals and crashes, with when the template
  last diverged and how many renders have been clean since. The template is named by where it
  came from — `email:sales_email_order_template`, `cms_block:7` — by plugins on the email and
  CMS models, so a report can say which template to open. Agreements are counted too, so "no
  divergences" can be told apart from "nothing rendered". This is what the Shadow report in #1
  reads.

- `bin/magento template:check`, `template:diff` and `template:repl`: the commands are
  registered with Magento's `CommandList`, so a store runs them without the standalone binary
  or magerun. They take the ObjectManager bin/magento already booted, and building them does
  nothing else, because bin/magento builds every registered command on every run.

- `shadow:report` (`template:shadow:report` under bin/magento and magerun) reads the Shadow
  table and says, per store view, how many templates and renders were compared, how many
  diverged, were refused or crashed, and since when the store view has been clean. Each
  divergence comes with its causes and the `diff` command that reproduces it. The exit code is
  the rollout gate: 0 clean, 1 something diverged or crashed, and 2 when nothing in scope was
  compared at all — so an empty table is never reported as a clean one. `--since` counts only
  divergences after a fix; `--template` takes `*` patterns such as `cms_block:*`.

- `shadow:clear` forgets recorded results for a store view or template, so what is measured
  next starts over. It refuses to run without `--store`, `--template` or an explicit `--all`.

- `status` (`template:status`) lists every website and store view
  with the stage renders use, whether it was set at default, website or store view level, when
  it was set, and one line of Shadow results. Where the value saved in the database is not the
  one in effect — a stale config cache, or an override in `app/etc` — it says so.

- `shadow:report` tells an operator what to do about each refused template in their terms —
  change the template, have a developer allow a layout handle or block in `di.xml`, or read
  `var/log/exception.log` — with the `check` command to run, and that customers are not
  affected. The engine's own hint, which names its PHP options, is shown with `-v`; the JSON
  carries both, as `advice` and in `last_refusal`.

- Newsletter subjects are named `newsletter:<id>/subject`, and a queued send
  `newsletter_queue:<id>` (and `/subject`): the queue hands its copied text to an email model
  with no id, so the send that reaches every subscriber was recorded as `email:unsaved`, like
  an admin preview. An unsaved name no longer replaces a real one for the same text.

- Product and category attributes are named `product:<id>/<attribute>` and
  `category:<id>/<attribute>`. A WYSIWYG description holding a directive goes through the
  Widget filter, so every one of them was `unidentified`. Only text holding a directive is
  remembered, to keep the bounded identity memory for what is actually filtered.

- `check` warns about directives a module added as `fooDirective()` methods on a template
  filter. The legacy filter dispatches those by reflection and this engine never does, so in
  compatible mode such a directive renders as its own text — silently, until now. Found
  without calling anything: the store's filter classes are resolved through the ObjectManager,
  and a method counts when a non-Magento class declares it, which catches overrides of stock
  directives too.

- **Address formats** are covered. Customer address formats (`html`, `text`, `oneline`,
  `pdf`) and the store's address render through the plain `Framework\Filter\Template` that
  `FilterManager::template()` builds, which the plugin never reached — and it is where values a
  customer typed meet directive processing. The plugin is now declared on that class and
  renders the plain filter through an adapter of its own (`Options::$plainFilter`): `{{var}}`
  unescaped, no `{{trans}}`, `{{store}}` or `{{block}}`, and a `{{var}}` modifier,
  `{{template}}` or `{{for}}` declined so Parser hands the render to the filter. Renders are
  named `address:<format>` and `store_address`. Recorded against Mage-OS 3.5.0, the stock
  formats with directive-shaped values in every customer field — 316 cases — render byte for
  byte as the filter does, and none of the values is parsed. Any other subclass of the
  framework filter is left to the filter in every stage. (#7)

### Changed

- `--mode` is now `--posture` on `check`, `diff` and `repl` (`-p`; `:posture` in the REPL),
  and the output says posture. "Mode" is the rollout stage — Legacy, Shadow, Parser — and the two
  appear side by side under bin/magento. `--mode` and `-m` still work for this release, with a
  warning on stderr, and are removed in the next. `--posture=legacy` is refused with a pointer
  to `compatible`: "Legacy" is the stage that does not run this engine, so as a posture it said
  the opposite of what it did. The deprecated `--mode` and `:mode` still accept it, as 0.2 did.
  `diff --store=N` is described as what it now
  answers: what switching that store view to Parser would change.

- The module wires `TemplateFilterPlugin` on `Magento\Email\Model\Template\Filter` itself,
  which covers the CMS, Widget and Newsletter filters too. Installing it still changes no
  rendering: under Legacy the plugin reads the setting and returns. It finds the render's
  store without calling the filter's `getStoreId()`, which fills an unset store from the
  current one and keeps it — on the shared CMS filters that would have pinned every later
  render to the first store that rendered.

- The plugin is an `around` plugin on `filter()`, because Parser has to be able not to run the
  filter. Each invocation keeps its scope in its own call, which replaces the stack of frames
  a before/after pair needed for re-entrant renders.

- What the plugin captures from `setVariables()`, `setPlainTemplateMode()` and
  `setDesignParams()` is kept per filter instance, and variables are merged as the filter
  merges them. The plugin is shared by every filter, so with one slot a CMS block rendered
  inside an email was rendered with the email's variables.

- The module allows the five layout handles the stock sales emails build their item tables
  and tracking with (`AllowlistedLayoutRenderer::STOCK_EMAIL_HANDLES`, also what the CLI's
  `stock-email` means). Each is reachable from a template the store ships, so this grants
  nothing a stock store does not already do. With none allowed, a real store in Parser mode
  served every order, invoice, shipment and credit memo email without its item table.

- A layout handle the allowlist refuses is recorded as a policy violation (`RefusedByPort`)
  instead of rendering an unexplained nothing, and a render with a policy violation is declined
  rather than compared: Shadow records it as refused, Parser falls back to the filter, and
  `check` says which handle to allow.

- Every place this engine rendered less than the filter would, silently, now records a policy
  violation instead, so Parser falls back and Shadow reports it as a refusal: stricter guards on
  `{{store}}`, `{{media}}`, `{{view}}`, `{{protocol}}`, `{{css}}`, `{{customvar}}` and
  `{{template}}`; `{{block id=}}` and `{{widget id=}}`; disallowed block output methods,
  non-block classes, layout areas and handles, and integrator allowlists; includes the loader
  cannot produce, unnamed countries and regions, stylesheets that cannot be built, failing
  ProcessorPool directives; unwired ports; and directives only the filter renders (module
  methods, plugged stock directives, the CMS filter's filesystem `{{media}}`). Ports signal it
  by throwing `Port\RefusedByPort`. Port tapes keep a refusal's kind and name and replay it as one.

- Known differences from Mage-OS 3.5.0 are matched or declined, never served. `{{widget}}`
  hands the block `type`, the filter's store as `store_id` and `name` as its layout name, as
  `generateWidget` does. `{{store}}` builds with the rendering filter's own URL model
  (`RenderScope`), and declines through the backend one, whose route persists between calls.
  `{{protocol store=}}` answers for that store (`Port\StoreAwareUrlBuilder`), and declines a
  store that does not exist. `{{widget}}` in the newsletter filter, which emulates the frontend
  area per widget, is declined. And the constructs README lists under "Quirks it does not
  reproduce" - `{{for}}`, a different `}}`, an open quote, `{{iframe}}` read as `{{if}}` - are
  detected on the source (`LegacyReading`) and declined, top-level and in includes; over the
  corpus that flags every case where compatible mode renders differently from the filter.

- `tools/render-store.php` renders a store's emails, CMS blocks and pages through the paths
  Magento takes, for comparing stages byte for byte. Its header records the two things that
  vary between runs on their own: admin secret keys, and CatalogWidget's area-blind block
  cache, which serves an admin-rendered product list on the storefront - in legacy as here.

### Fixed

- **A `{{depend}}` or `{{if}}` body is part of the render it is in.** The filter renders a
  body by calling `filter()` on itself, mid-render, and the plugin took each call for a
  template of its own. Shadow recorded every body separately — 20 of the first 119 renders on
  the demo store, all `unidentified` — and Parser served this engine's render of the body
  inside a sampled or fallback render, which is promised to be exactly legacy's. A call on
  a filter instance that legacy is already rendering now goes to the filter, unrecorded.

- `{{layout area="adminhtml"}}` reached the layout port, where Mage-OS 3.5.0 refuses it. It is
  now refused before the port, as legacy does, and renders nothing.

- `{{store}}` URLs were built with whatever scope the shared URL model last had, and with the
  area's preferred URL model - the backend one in adminhtml. On a real store, 9 of 18 order
  emails rendered in the admin linked the customer to a backend URL carrying an admin secret
  key. `StoreUrlBuilder` now sets the scope on every call, as `storeDirective` does, and is
  given `Magento\Framework\Url`, the model `Magento\Email\Model\Template` gives its filter.

- The adapter reported the wrong render when re-entered. A `{{block}}` that renders a CMS block
  reaches that block's filter, which renders it through the same shared adapter mid-render;
  afterwards `deferred()`, `violations()` and `incompatibilities()` described the inner render.
  Each render's context is now published when it ends, so the caller reads its own.
  `lastError()` is also reset per render rather than kept from the first host exception.

### Removed

- The n98-magerun2 module (`n98-magerun2.yaml` and `Console\Magerun\*`). With the module
  installed, magerun lists Magento's own commands, so it showed every command twice — as
  `template:*` and, without descriptions, as `template-parser:*`. magerun now runs the
  `bin/magento` commands; a store without the module installed uses `vendor/bin/template-parser`.

- Shadow's `info` lines in `system.log` (`template-parser shadow: divergence` and
  `... engine raised`), and the SHA-256 of the template they carried. A hash could not be traced
  back to a template, and a general-purpose log could not be reported on per store view; the
  table replaces both. `ShadowComparator::compare()` now returns a `ShadowOutcome` instead of
  the legacy string, and no longer takes a logger.

- `ShadowComparator`'s `enabled` argument. Whether a render is compared is the setting's to
  decide, per store view; a project module that set `enabled` should drop that entry and set
  the stage instead. A project module that declared the plugin itself should drop that too, or
  every render is intercepted twice.

## [0.2.0] - 2026-09-29

### Changed

- The Composer package is `cresset/module-template-parser`, matching the other Cresset
  packages, and it is on Packagist. 0.1.0 was published as `cresset-tools/module-template-parser`
  and is not renamed; require the new name from 0.2.0. The GitHub repository and the
  `Cresset\TemplateParser` namespace are unchanged.
- Compatible mode renders an unknown paired construction verbatim, as the legacy filter does,
  instead of refusing it. `{{foo}}x{{/foo}}` is one construction to CONSTRUCTION_PATTERN and an
  unknown one comes back as written, in any letter case and with a mismatched-case closer —
  124 recorded cases, all verbatim. A body holding one of our directives is still refused:
  legacy resolves an inner `{{var}}` there but not an inner `{{if}}`, and guessing which is
  which would risk rendering something the filter does not. The deliberate over-refusals go
  from 17 spellings to 13.

## [0.1.0] - 2026-09-13

First release.

### Added

- A parse-to-AST template engine for the `{{…}}` language, replacing
  `Magento\Framework\Filter\Template`'s regex passes. The whole stock directive surface is
  implemented — `var`, `if`, `depend`, `for`, `else`, `trans`, `template`, `inlinecss`, `css`,
  `block`, `widget`, `layout`, `media`, `store`, `view`, `protocol`, `config`, `customvar` —
  with the guards in the directive handlers rather than in each host adapter, so a host cannot
  forget one.
- Three modes. `compatible` reproduces the legacy filter, including quirks that are defects;
  `strict` and `lenient` exist so a host that does not need a rollback path is not stuck with
  them.
- `RenderPolicy`, a per-render capability bound. Capability belongs to the template, not the
  application: a stock transactional email and a merchant-edited CMS block reach the same
  filter and need different trust levels. Class-instantiating directives are denied by
  default.
- Host ports (`UrlBuilder`, `BlockRenderer`, `WidgetRenderer`, `LayoutRenderer`,
  `TemplateLoader`, `StylesheetLoader`, `ConfigReader`, `CustomVariableReader`,
  `Translator`, `TemplateUrlBuilder`, `CustomDirectiveRenderer`) with Magento adapters for
  each. The engine itself has no Magento dependency.
- A Magento integration that does not require a DI preference: emails, CMS and newsletter all
  render through concrete subclasses DI instantiates directly, so the adoption path is a
  plugin plus `ShadowComparator`, which compares both engines in production and returns the
  legacy result until you say otherwise.
- The `template-parser` CLI: `check` validates templates and says what to fix, `diff` renders
  every template in a store through both engines and reports where they differ, `repl` tries
  directives interactively. An n98-magerun2 bridge for the same commands.
- `{{mydir}}` — a directive a module registers through `SimpleDirective\ProcessorPool` —
  renders, through a `CustomDirectiveRenderer` port. It needed a third directive kind:
  Magento's pattern makes the body optional, so one registration gives a template both
  `{{mydir "v"}}` and `{{mydir}}body{{/mydir}}`. Nesting one in itself is refused, because the
  filter's lazy body strands the outer closing tag and raises.
- `check` and `diff` ask the store what its `SimpleDirective\ProcessorPool` and `FilterPool`
  hold, and say so when a template uses one. A registration this engine has no handler for is
  otherwise invisible: an unknown directive comes back as its own text and an unknown modifier
  is skipped, which is exactly what the filter does on a store without that extension.
- `docs/directives.md`, generated from a live legacy filter rather than written by hand. The
  generator refuses to write the file when an example disagrees with the filter and the
  disagreement has not been declared.
- A recorded corpus — 4788 cases, 804 of them constructs the legacy
  filter cannot render at all — replayed by the test suite, so parity is measured against
  recorded behaviour rather than asserted. Plus a benchmark against the legacy filter and
  mutation tripwires for the guards.

### Changed

- `{{layout}}` requires a handle allowlist. A layout handle decides which blocks get built,
  and template text is not a trustworthy source for one.
- `{{layout}}` drops `template` and `module_name`, which `setDataUsingMethod` would turn into
  `setTemplate()` on every block in the handle — arbitrary `.phtml` execution chosen by
  template text. The legacy filter forwards them.
- `{{block}}` drops an `area` that is not `frontend`, and reuses the store's own
  `BlockDirectivePolicy` deny list rather than reimplementing it, so a rule added to
  `Magento_Email`'s `di.xml` applies here too.
- A quoted parameter may contain `{{` and `}}`. The legacy filter cannot express that; a
  lexer has no reason to inherit the limitation. This and the `{{for}}` body are the two
  places the engine does *more* rather than less, and both directions of this one are recorded
  as corpus cases with the equality declared rather than kept out of the corpus.
- One missing brace at top level reads as text followed by the intact directive, rather than
  as the regex's single run-on construct. Where that costs the filter a *paired* directive it
  raises instead of rendering, and those are refused here rather than rendered.
- Plain-text mode is honoured: `{{customvar}}` reads a variable's text value, `{{css}}` and
  `{{inlinecss}}` render nothing, as the filter does.

### Fixed

- `{{layout}}` discarded every parameter it was given. Every stock order, invoice, shipment
  and credit-memo email ends in a `{{layout}}` — `{{layout handle="sales_email_order_items"
  order_id=$order_id}}` and its invoice, shipment and credit-memo counterparts — so the item
  table was being built for no order at all — and without registering the root
  block for output, `getOutput()` returned nothing for any handle whose XML lacks
  `output="1"`.
- `{{protocol http= https=}}` was guarded as though it took relative paths, so every value the
  store accepts rendered empty. `{{protocol}}` with neither parameter returned empty rather
  than the scheme, which is the form `{{protocol}}://{{store url=''}}` needs.
- `{{config}}` returned a country *code* and a numeric region id where the filter renders
  their names.
- `{{customvar}}` held its code to an identifier shape, refusing any code a merchant had
  namespaced with a separator — Magento validates a variable code for uniqueness and nothing
  else.
- `{{media}}` and `{{view}}` refused an absent path instead of rendering the base URL, which
  `{{media url=$p}}` with `$p` unset reaches by typo.
- A `{{` inside a quoted parameter whose closer happened to fall outside the quotes was
  re-scanned from the inner brace, producing a refusal that claimed a crash the filter does
  not have.
- Refusal messages claimed a legacy `TypeError` in 154 cases where the filter renders
  perfectly well.
- The parser allocated a match table for the whole source to report a single refusal: 4 MB of
  input cost 527 MB, a fatal at Magento's usual limit, from a template a merchant can paste
  into a CMS block. Nesting cost `O(depth²)`.
- `bin/template-parser diff` reported differences that were the tool's own: it never set
  `setUseAbsoluteLinks`, never applied store emulation, and replaced an empty variable
  read-back with the caller's set — so its "today" column matched no pipeline the store runs.
- The documented adoption path did not work. Following the README produced an adapter with
  **no host ports wired at all** — every Magento adapter was written, tested and connected to
  nothing — so `{{css}}`, `{{template}}` and the rest raised "No handler registered", and the
  adapter defaulted to strict rather than compatible mode, so an unknown variable raised where
  the filter renders empty. Shadow mode over the 48 stock email templates failed 203 times
  before this and reports zero now.
- `TemplateFilterPlugin` kept a single slot of captured state, and `filter()` is re-entrant: a
  `{{template}}` include's child model overwrote the parent's variables before the parent's
  comparison ran, so the parent was compared against the child's scope.
- `{{filter}}` was listed as a stock directive and is not one. Magento's two extension points
  are easy to confuse: `SimpleDirective\ProcessorPool` registers arbitrary *named* directives
  (`mydir` → `{{mydir}}`), and `DirectiveProcessor\Filter\FilterPool` registers *modifiers*
  (`foofilter` → `{{var x|foofilter}}`). Neither produces a `{{filter}}`. Listing it made
  `knownNames()` — which `diff`'s notes and the render policy are built from — claim a
  directive nobody can write.
- Every legacy-fatal refusal fired inside a `{{for}}` body, where none of them is true.
  `ForDirective` never renders its body — it substitutes each construct with the variable
  resolution of that construct's parameter text — so nothing there reaches a directive
  processor and nothing there can crash. `{{}}`, `{{/if}}`, `{{var.a}}` and `{{var1 x}}` all
  render on the filter and were refused here with a message asserting a `TypeError` that
  cannot happen in that position. The one real exception — a nested loop, which strands the
  outer `{{/for}}` and does raise — was then tested by name prefix, so `{{for2 a}}` was
  refused too. `LOOP_PATTERN` is matched now: `{{format x in rows}}` opens a loop to the
  filter and `{{for2 a}}` does not.
- `{{css}}` resolved its design at render time where the filter carries a snapshot, so the
  same template got a different stylesheet depending on who rendered it and when. The design
  is passed now — `Port\StylesheetLoader::load()` takes it, `Context` carries it, and the
  plugin captures `setDesignParams()` the way it captures the variables.
- `check` and `diff` no longer warn about `FilterPool` modifiers. It was a false positive: a
  registered modifier never reaches `{{var}}` on any surface this package replaces, because
  `Email\Model\Template\Filter::varDirective` uses its own modifier map, so both engines skip
  it identically.

### Security

Nothing here has been released, so none of this reached a deployed store.

- `PathGuard` required the trailing semicolon on an HTML character reference; browsers do not,
  for numeric ones. A value carrying `&#58` — no semicolon — passed as a relative path and
  arrived at the browser as a scheme, so `{{protocol}}` could emit a working `javascript:`
  URI under the default restricted policy, in every mode, recording no violation. Traversal
  and protocol-relative forms rode the same gap.
- Route parameters were guarded by a list of three names, while `Url::_getRoutePath()`
  appends *every* one to the path as `$key . '/' . $value . '/'` — the key included.
  `{{view}}` was worse: `area`, `theme` and `locale` are concatenated into the static URL with
  nothing checked, and none of them was on that list.
- `_escape_params` was forwarded from the template. `storeDirective` overwrites it with the
  store code, and `Url` escapes route parameters only while it is truthy, so a template could
  turn the escaping off for every route parameter beside it.
- `{{block}}` had no deny concept at all — only an allowlist that neither `di.xml` nor the CLI
  ever set — which made this engine strictly *more* permissive than the filter it replaces:
  of the 919 block classes a stock store denies, it rendered real admin HTML for 11. The
  `area` parameter let template text resolve a block's template out of the adminhtml theme.
- The `{{block}}` allowlist matched case-sensitively, and PHP class names do not.
- `TemplateFilterAdapter` let host exceptions escape, where
  `Email\Model\Template\Filter::filter()` catches them and substitutes an error string —
  turning a degraded email into a 500. The engine's own diagnostics are re-thrown rather than
  swallowed, being the product.
