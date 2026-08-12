# Instructions

How to work in this project. [SUMMARY.md](SUMMARY.md) says *where things go*; this file says *how to proceed*.

## Reading protocol

The layer READMEs total ~4,900 lines. Reading all of them for one task wastes most of your context and makes you slower, not more accurate. Read in this order and stop as soon as you can act.

```text
1. CLAUDE.md        already in context — rules and the routing table
2. docs/SUMMARY.md  the map: naming, placement, recipes          (~230 lines)
3. one layer README only when the recipe names it
4. the existing sibling file, as the pattern to copy
```

Step 4 is the cheapest and most reliable step. If `home.screen.controller.dart` already exists and you are adding `schedule.screen.controller.dart`, the existing file settles style, imports, and structure faster than any document.

### When to open a layer README

Open it when:

- you are creating the **first** file of that type in the project;
- the recipe in SUMMARY explicitly names it;
- you must decide between two neighbouring layers (service vs manager, state vs storage);
- you are about to break a rule and want to know whether the rule has an exception;
- you are reviewing work against that layer's checklist.

Do **not** open it when:

- you are editing an existing file without changing its responsibility;
- a sibling file already demonstrates the pattern;
- the change is a rename, a copy, a string edit, or a formatting fix;
- SUMMARY already answered the question.

### Neighbour disambiguation

Confusing two adjacent layers is the most common structural mistake. Each pair has one deciding question:

| Confusion | Deciding question | Doc |
| --- | --- | --- |
| service vs manager | "What does this feature do?" → service. "How do we talk to X?" → manager. | SERVICES |
| service vs controller | Needed by two or more controllers? → service. One screen? → controller. | SERVICES |
| state vs controller | Read by two or more independent consumers? → state. One screen? → controller. | STATES |
| state vs storage | Needed after restart? → storage. Only while running? → state. | STORAGES |
| state vs manager | Is it the value itself? → state. Is it the process around it? → manager. | STATES |
| manager vs utility | Holds state or resources? → manager. Pure function? → utility. | UTILITIES |
| service vs endpoint | One HTTP call? → endpoint. Several steps? → service. | APIS |
| shared vs owned component | Used by two or more owners? → `shared/`. One owner? → that owner's folder. | COMPONENTS |
| constant vs enum | A value? → constant. A closed set of options? → enum. | ENUMS |

When still unsure, choose the **narrowest** option — the controller that needs it. Promoting later is easy; un-tangling a premature abstraction is not.

## Task workflow

### 1. Locate

Identify which layers the task touches, using the SUMMARY recipes. State them before writing code. If a task touches more than four layers, it is probably two tasks.

### 2. Check what exists

```sh
ls lib/core/controllers/screens/     # is there already a sibling?
grep -rn "ClassName" lib             # is this already implemented?
```

Never create a second class that does what an existing one already does. Extend or reuse it.

### 3. Build bottom-up

Create in dependency order so each file compiles against something real:

```text
model → endpoint → storage / state → manager / service → controller → screen → components
```

Building top-down produces placeholders you have to revisit.

### 4. Wire in bootstrap

Everything is constructed once in `bootstrap.dart` and injected. No class constructs its own dependencies, and nothing reaches for a global.

```dart
final apiManager = ApiManager(...);
final usersService = UsersService(getAllUsersApi: GetAllUsersApi(apiManager: apiManager));
final homeController = HomeScreenController(usersService: usersService);
```

If a new class cannot be constructed in `bootstrap.dart` without a circular dependency, the design is wrong — fix the direction rather than working around it.

### 5. Verify

```sh
flutter analyze     # must report no issues
flutter test        # must pass
```

Then run the review checklist of every layer README you touched.

## Conventions

### Files

- lowercase `snake_case` filenames, `<name>.<type>.dart`
- endpoint operations in `kebab-case`: `get-user-by-id.users.api.dart`
- resources plural: `users.model.dart`, `apis/endpoint/users/`
- one public class per file; the class name matches the filename
- no `index.dart` barrel files — import the exact file
- new markdown uses `kebab-case`: `activity-log.md`, `some-description-changes.md`

The layer READMEs (`APIS.README.md`) and the two top-level docs (`SUMMARY.md`, `INSTRUCTIONS.md`) keep their current names. The routing table in `CLAUDE.md` addresses them by name, so renaming them would break every reference for no gain.

### Code

- constructors first, then fields, then public methods, then private methods
- named parameters for anything with more than one argument
- `required` over defaulted-and-hoped-for
- private fields with public getters on anything listenable
- `const` constructors on every stateless component
- no `dynamic` where a validated type is possible

### Comments

Explain **why**, not what. The code says what it does; a comment earns its place by recording a decision, a constraint, or a trap.

```dart
// Written last so a crash mid-write leaves the old token usable.
await _secureStorage.writeRefreshToken(token);
```

Do not narrate:

```dart
// Write the refresh token.
await _secureStorage.writeRefreshToken(token);
```

### Security

Applies everywhere, no exceptions:

- never log or include in an error: passwords, access or refresh tokens, authorization headers, API keys, payment data, or full private payloads;
- tokens and secrets go in secure storage, never `shared_preferences`;
- validate every external response before trusting it;
- `toString()` on a model must not expose personal data — it ends up in crash reports.

## Definition of done

A change is finished when all of these hold:

- [ ] Each new file sits in the layer that owns its responsibility.
- [ ] Filenames and class names follow the naming grammar.
- [ ] No component imports a controller, service, manager, or endpoint.
- [ ] No layer below a controller imports UI or returns a widget.
- [ ] Dependencies are injected from `bootstrap.dart`, not constructed internally.
- [ ] Shared values have exactly one owning layer.
- [ ] Listeners, controllers, subscriptions, and timers are disposed.
- [ ] No secret is logged, stored unencrypted, or exposed in an error.
- [ ] `flutter analyze` reports no issues.
- [ ] `flutter test` passes, and `flutter test --coverage` shows every changed line covered.
- [ ] No logic exists in a third copy — the third occurrence became a utility.
- [ ] The checklist of every touched layer README passes.
- [ ] Behavior outside the requested change is unaltered.
- [ ] `docs/activity-log.md` has one new line: the date and a ten-word summary.

## Testing

Test the layers that hold decisions. In value order:

1. **utilities** — pure functions, cheapest possible tests
2. **api models** — parsing, missing fields, wrong types, malformed payloads
3. **services** — the process, with fake endpoints and storages
4. **states** — transitions and notification counts
5. **controllers** — state changes and actions, with fake services
6. **components** — rendering, with literal values

Tests must not call a real API, touch real storage, or need credentials. Every collaborator is injected, which is what makes this possible.

### Coverage

Every line you add or change ships covered, verified with `flutter test --coverage` on the change itself.

Two rules that sound opposed but are not:

- **cover all of it** — 100% of the new and changed lines, not "the happy path";
- **only what you touched** — do not write tests for code this change did not affect. A green suite elsewhere is not evidence for this change, and speculative tests for untouched code are noise a reviewer has to read.

Platform-channel screens — camera, QR scanner, anything whose behavior lives on the native side — are the only exemption, because a test can only assert against a fake channel and proves nothing about the device.

Mirror the source path:

```text
lib/core/services/users.service.dart
test/core/services/users.service.test.dart
```

## When a rule blocks you

The rules exist to keep the structure legible. If one genuinely prevents correct work:

1. re-read that layer's README — most conflicts are a misread boundary;
2. check whether the code belongs in a different layer;
3. if the rule is genuinely wrong, say so and propose the doc change explicitly.

Do not silently break a rule, and do not invent a new folder or file type. Both make the structure unpredictable, which is the only thing this structure exists to prevent.
