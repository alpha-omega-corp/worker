# Graph Report - src  (2026-11-15)

## Corpus Check
- 65 files · ~28,406 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 12 file(s) not represented in the graph (top: (none) 6, .example 1, .neon 1)

## Summary
- 494 nodes · 806 edges · 45 communities (18 shown, 27 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 77 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- UiKit
- Pages
- UiLayoutTest.php
- package.json
- UiKitTest.php
- Pages.php
- AppServiceProvider.php
- Illuminate\Database\Schema\Blueprint
- ServingTest.php
- require-dev
- scripts
- composer.json
- Mockups
- UiKit.php
- require
- config
- repositories
- Project
- psr-4
- extra
- board.blade.php
- carte.blade.php
- console.blade.php
- focus.blade.php
- journal.blade.php
- marketing.blade.php
- poster.blade.php
- split.blade.php
- stacked.blade.php
- workspace.blade.php
- Controller.php

## God Nodes (most connected - your core abstractions)
1. `Pages` - 51 edges
2. `UiKit` - 40 edges
3. `kit()` - 20 edges
4. `aMockup()` - 20 edges
5. `aPage()` - 14 edges
6. `Mockups` - 13 edges
7. `require-dev` - 13 edges
8. `scripts` - 13 edges
9. `servePages()` - 13 edges
10. `User` - 10 edges

## Surprising Connections (you probably didn't know these)
- `{closure#7}()` --calls--> `UiKit`  [EXTRACTED]
  tests/Feature/FieldTest.php → app/Support/UiKit.php
- `{closure#19}()` --references_constant--> `Pages`  [EXTRACTED]
  tests/Feature/PagesTest.php → app/Support/Pages.php
- `{closure#20}()` --references_constant--> `Pages`  [EXTRACTED]
  tests/Feature/PagesTest.php → app/Support/Pages.php
- `{closure#22}()` --references_constant--> `Pages`  [EXTRACTED]
  tests/Feature/PagesTest.php → app/Support/Pages.php
- `{closure#23}()` --references_constant--> `Pages`  [EXTRACTED]
  tests/Feature/PagesTest.php → app/Support/Pages.php

## Import Cycles
- None detected.

## Communities (45 total, 27 thin omitted)

### Community 0 - "UiKit"
Cohesion: 0.08
Nodes (9): {closure#1}(), UiImportCommand, UiLayoutCommand, {closure#1}(), UiListCommand, UiPageCommand, UiPagesCommand, UiThemeCommand (+1 more)

### Community 1 - "Pages"
Cohesion: 0.10
Nodes (23): {closure#1}(), {closure#1}(), Pages, aPage(), {closure#10}(), {closure#11}(), {closure#13}(), {closure#15}() (+15 more)

### Community 2 - "UiLayoutTest.php"
Cohesion: 0.08
Nodes (29): {closure#1}(), {closure#1}(), {closure#10}(), {closure#11}(), {closure#12}(), {closure#13}(), {closure#16}(), {closure#17}() (+21 more)

### Community 3 - "package.json"
Cohesion: 0.06
Nodes (33): dependencies, concurrently, laravel-vite-plugin, tailwindcss, @tailwindcss/vite, vite, vite-plus, optionalDependencies (+25 more)

### Community 4 - "UiKitTest.php"
Cohesion: 0.09
Nodes (23): {closure#1}(), {closure#10}(), {closure#11}(), {closure#12}(), {closure#13}(), {closure#14}(), {closure#15}(), {closure#16}() (+15 more)

### Community 6 - "AppServiceProvider.php"
Cohesion: 0.07
Nodes (6): AppServiceProvider, {closure#1}(), {closure#3}(), {closure#4}(), Field, {closure#7}()

### Community 7 - "Illuminate\Database\Schema\Blueprint"
Cohesion: 0.13
Nodes (9): {closure#1}(), {closure#2}(), {closure#3}(), {closure#1}(), {closure#2}(), {closure#1}(), {closure#2}(), {closure#3}() (+1 more)

### Community 8 - "ServingTest.php"
Cohesion: 0.14
Nodes (7): {closure#1}(), {closure#2}(), {closure#3}(), {closure#2}(), {closure#3}(), {closure#4}(), served()

### Community 9 - "require-dev"
Cohesion: 0.15
Nodes (13): require-dev, alpha-omega-corp/ui-kit, fakerphp/faker, larastan/larastan, laravel/boost, laravel/pail, laravel/pao, laravel/pint (+5 more)

### Community 10 - "scripts"
Cohesion: 0.15
Nodes (13): scripts, ci:check, dev, lint, lint:check, post-autoload-dump, post-create-project-cmd, post-root-package-install (+5 more)

### Community 11 - "composer.json"
Cohesion: 0.17
Nodes (11): autoload-dev, psr-4, description, keywords, license, minimum-stability, name, prefer-stable (+3 more)

### Community 12 - "Mockups"
Cohesion: 0.27
Nodes (3): Mockups, {closure#8}(), {closure#9}()

### Community 14 - "require"
Cohesion: 0.25
Nodes (8): require, alpha-omega-corp/site, laravel/framework, laravel/tinker, livewire/blaze, livewire/livewire, mallardduck/blade-lucide-icons, php

### Community 15 - "config"
Cohesion: 0.29
Nodes (7): pestphp/pest-plugin, php-http/discovery, config, allow-plugins, optimize-autoloader, preferred-install, sort-packages

### Community 16 - "repositories"
Cohesion: 0.29
Nodes (7): repositories, site, ui-kit, type, url, type, url

### Community 17 - "Project"
Cohesion: 0.33
Nodes (5): Building a page, Pages, Project, The look, uikit

### Community 18 - "psr-4"
Cohesion: 0.40
Nodes (5): autoload, psr-4, App\\, Database\\Factories\\, Database\\Seeders\\

### Community 21 - "extra"
Cohesion: 0.67
Nodes (3): extra, laravel, dont-discover

## Knowledge Gaps
- **27 isolated node(s):** `concurrently`, `tailwindcss`, `vite`, `@laravel/multiplex`, `@rollup/rollup-linux-x64-gnu` (+22 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 209 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Pages` connect `Pages` to `UiKit`, `UiLayoutTest.php`, `Pages.php`, `AppServiceProvider.php`?**
  _High betweenness centrality (0.178) - this node is a cross-community bridge._
- **Are the 19 inferred relationships involving `aMockup()` (e.g. with `{closure#10}()` and `{closure#11}()`) actually correct?**
  _`aMockup()` has 19 INFERRED edges - model-reasoned connections that need verification._
- **What connects `concurrently`, `tailwindcss`, `vite` to the rest of the system?**
  _27 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `UiKit` be split into smaller, more focused modules?**
  _Cohesion score 0.07548076923076923 - nodes in this community are weakly interconnected._
- **Why does `UiKit` connect `UiKit` to `Pages`, `UiLayoutTest.php`, `UiKitTest.php`, `AppServiceProvider.php`, `UiKit.php`?**
  _High betweenness centrality (0.140) - this node is a cross-community bridge._
- **Should `Pages` be split into smaller, more focused modules?**
  _Cohesion score 0.09803921568627451 - nodes in this community are weakly interconnected._
- **Why does `User` connect `Pages.php` to `Illuminate\Database\Schema\Blueprint`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._