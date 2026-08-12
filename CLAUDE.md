# CLAUDE.md

Guidance for working in this repository.

`flutter_structure` is a Flutter app organised by **layer ownership**: screens and layouts render, controllers think, services run feature processes, managers own infrastructure, states hold shared values, storages persist.

- **Flutter** 3.44.6 · **Dart** 3.12.2
- **State management**: `ChangeNotifier` + `ListenableBuilder`. No state-management package — do not add one.
- **Status**: structure and documentation complete; implementation files are intentionally empty placeholders.

## Commands

```sh
flutter pub get
flutter run
flutter analyze            # must report "No issues found!"
flutter test
flutter test --coverage    # new and changed lines must be covered
```

## Working agreement

- Make a to-do list for anything multi-step. Run **major** changes past the user before writing them.
- Do not re-read a file you wrote or edited earlier in the session. Assume it is unchanged.
- Prefer the smallest change that works. Flag over-engineering and oversized files instead of adding to them.
- Never rewrite a function that already exists. Logic reaching a **third** copy moves to `core/utilities/` once and is imported.
- Comments are one line, one sentence, and say *why*. No emoji or decorative characters in code.
- Match the surrounding style. A file that reads as foreign to its siblings is a defect, even when it works.
- Expose nothing that does not need exposing — least privilege applies to fields, getters, and whole classes.
- Keep replies direct. No preamble, no restating the request.

**Coverage** — every new or changed line ships tested. Cover *what this change touched*, not the whole repo; a passing suite elsewhere is not this change's evidence. Platform-channel screens (camera, QR scanner) are the only exemption.

**Version control** — commit after a significant change, atomic and clearly messaged. Never push a branch. Never commit `docs/` or the activity log unless asked; the user decides when documentation lands.

**Activity log** — when a change is complete, append one line to `docs/activity-log.md`: the date and a ten-word summary. Read it first when you have lost context on what was done and why.

## Reading protocol — read this before opening any doc

Documentation lives in `docs/`. The layer READMEs total **~4,900 lines**, so opening one you do not need wastes context and makes you slower.

```text
1. This file                  already in context
2. docs/SUMMARY.md            the map — naming, placement, recipes    (~230 lines)
3. ONE layer README           only when the table below says to
4. an existing sibling file   the cheapest, most reliable pattern
```

**Never read all the docs.** For most tasks, `docs/SUMMARY.md` plus an existing sibling file is enough.

`docs/INSTRUCTIONS.md` (~180 lines) holds the task workflow, conventions, and definition of done. Read it for multi-layer work, or when you need the neighbour-disambiguation table.

### Routing table

| Task | Read |
| --- | --- |
| Not sure which doc section covers X | `graphify query "X"` — it returns the section and line |
| Rename, move, reformat, edit a string or comment | nothing — just do it |
| Edit an existing file without changing its responsibility | the file, plus a sibling if unsure |
| Anything that creates a file | `SUMMARY.md` |
| Add or change a screen or layout | `SUMMARY.md` → `core/controllers/CONTROLLERS.README.md` |
| Add or change a component | `SUMMARY.md` → `components/COMPONENTS.README.md` |
| Add or change an API call or model | `SUMMARY.md` → `apis/APIS.README.md` |
| Add a feature process (two or more controllers need it) | `SUMMARY.md` → `core/services/SERVICES.README.md` |
| Add infrastructure (logging, HTTP, cache, config, theme) | `SUMMARY.md` → `core/managers/MANAGERS.README.md` |
| Add shared in-memory state | `SUMMARY.md` → `core/states/STATES.README.md` |
| Add persistence | `SUMMARY.md` → `core/storages/STORAGES.README.md` |
| Add a helper function | `SUMMARY.md` → `core/utilities/UTILITIES.README.md` |
| Add a constant or enum | `SUMMARY.md` → `core/constants/` or `core/enums/` README |
| Unsure which layer owns the code | `SUMMARY.md` "Where does this code go?" table |
| Torn between two adjacent layers | `INSTRUCTIONS.md` "Neighbour disambiguation" |
| Multi-layer feature, or finishing a change | `INSTRUCTIONS.md` |
| Lost track of what was already done | `docs/activity-log.md` |

All layer paths are relative to `docs/`.

## Tooling — ask before you read

Two tools answer questions for less than reading the file would cost. This project is unusually well suited to both: the docs are large, and the naming grammar makes every symbol predictable.

### graphify — the doc router

`docs/` is indexed at **section level with line numbers**, so a query names the exact section instead of the whole README:

```sh
graphify query "where does token storage belong"
#  NODE What Belongs in Storage?  [src=docs/core/storages/STORAGES.README.md loc=L128]
#  NODE Storages Structure        [src=docs/core/storages/STORAGES.README.md loc=L1]
graphify explain "API Manager Boundary"    # one node, its neighbours, its source line
```

Then read **only the cited lines**. That is a cheaper front end to the routing table above — 30 lines of the right section beats 778 lines of `APIS.README.md`. Use it for placement and boundary questions, and to find which doc already answers something before writing a new rule.

Keep it honest after editing code:

```sh
graphify update .          # AST only, no API cost, seconds
```

### serena — every symbol question

The naming grammar makes lookup deterministic: `home.screen.controller.dart` **is** `HomeScreenController`. `find_symbol` therefore hits on the first attempt, so `grep` is never the right way to find a declaration.

`get_symbols_overview` on a sibling file replaces reading it — enough to copy the pattern at a fraction of the tokens. Use `rename_symbol` and `replace_symbol_body` for edits rather than hand-patching call sites, then run `graphify update .`.

### Turning the rules into checks

`find_referencing_symbols` makes the rules above testable. Each has a small, known set of legitimate referrers, so anything outside it is the violation:

| Rule | Ask for references to | Violation is a referrer in |
| --- | --- | --- |
| 1 — components stay dumb | a controller, service, manager, or endpoint | `components/` |
| 2 — nothing below a controller touches UI | a screen, layout, or component | `core/`, `apis/` |
| 3 — no sibling coupling | `<X>ScreenController` | another `*.screen.controller.dart` |
| 4 — everything injected | any manager or service | anywhere but `bootstrap.dart` and its owner |
| 7 — one controller per screen | `<X>ScreenController` | a second screen |

Rule 8 is a package question, not a symbol one, so it is the one place a literal grep is correct: `grep -rn "package:dio" lib` must match only `core/managers/api.manager.dart`.

Run these after a change, not before. One call each, and they catch the errors review usually misses.

## Structure

```text
lib/
├── main.dart · bootstrap.dart      entry point · composition root
├── screens/ · layouts/             <name>.screen.dart · <name>.layout.dart
├── components/                     screens/<screen>/ · layouts/<layout>/ · shared/ · widgets/
├── apis/                           endpoint/<resource>/<method>/ · models/
└── core/
    ├── controllers/screens/ · controllers/layouts/
    ├── services/ · managers/ · states/ · storages/ · utilities/
    └── constants/ · enums/
```

Every file is `<name>.<type>.dart` in lowercase `snake_case`, and the class name matches: `home.screen.controller.dart` → `HomeScreenController`. Full naming table in `SUMMARY.md`.

## Rules that always apply

Enough for most edits without opening another file.

**Dependency direction**

```text
screen/layout → controller → service → endpoint/manager/storage/state/utility → package
```

1. A **component never imports** a controller, service, manager, or endpoint. It receives values and callbacks from its owning screen or layout.
2. **Nothing below a controller** imports a screen, layout, or component, uses `BuildContext`, or returns a widget.
3. **No two same-layer siblings** import each other. Two screen controllers never depend on each other — extract a service.
4. Everything is constructed in `bootstrap.dart` and **injected**. No class builds its own dependencies; no globals.

**Ownership**

5. One file, one concern. A class that needs "and" in its description belongs in two files.
6. Every shared value has **exactly one** owning layer. Never store the same value in two places.
7. A controller belongs to exactly one screen or layout, connected only by that screen or layout.
8. Only a package's owning layer imports it — see "Dependency owners" in `SUMMARY.md`.

**Correctness**

9. Private fields with public getters on anything listenable; mutate only through methods.
10. `notifyListeners()` only after a value actually changed, once per atomic update.
11. Validate external data before trusting it. Never cast raw JSON blindly.
12. Dispose what you create: listeners, controllers, subscriptions, timers.

**Security** — no exceptions

13. Never log or expose passwords, tokens, authorization headers, API keys, or payment data.
14. Tokens and secrets go in secure storage, never `shared_preferences`.
15. `toString()` on a model must not expose personal data.

**Scope**

16. Preserve existing behavior unless a change was explicitly requested.
17. Do not invent a new folder or file type. If nothing fits, say so rather than improvising.
18. Do not add a dependency without naming its owning layer.

## Placement quick answer

Stop at the first yes.

| Question | Then |
| --- | --- |
| Renders pixels? | component / screen / layout |
| Pure function, no state? | `core/utilities/` |
| Fixed value? | `core/constants/` |
| Closed set of options? | `core/enums/` |
| Survives restart? | `core/storages/` |
| Read *now* by two or more consumers? | `core/states/` |
| One HTTP operation? | `apis/endpoint/` |
| Answers "how do we talk to X?" | `core/managers/` |
| Feature process for two or more controllers? | `core/services/` |
| Belongs to one screen or layout? | its controller |

Unsure? Put it in the controller that needs it and promote later. Premature promotion is the main way this structure rots.

## Current state

Placeholder files are empty by design — the structure is defined before it is filled.

- `lib/main.dart` still contains the default Flutter counter app. Replace it when `bootstrap.dart` is implemented.
- `apis/endpoint/users/` is the reference example and deliberately shows all five HTTP method folders. Every other resource starts with only the methods it uses.