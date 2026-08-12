# Summary

The single map of this project. **Read this file first, and read a layer README only when this file tells you to.**

Most tasks are fully answered here. The layer READMEs exist for the hard cases: exact rules, edge cases, and review checklists. They total ~4,900 lines, so opening one you do not need is pure waste.

- Working protocol and definition of done: [INSTRUCTIONS.md](INSTRUCTIONS.md)
- State management: `ChangeNotifier` + `ListenableBuilder`. No state-management package.

## Directory map

```text
lib/
├── main.dart                     entry point only
├── bootstrap.dart                composition root: build and inject everything
│
├── screens/                      <name>.screen.dart          full pages
├── layouts/                      <name>.layout.dart          shells wrapping screens
│
├── components/                   UI pieces, never own logic
│   ├── screens/<screen>/         cards/ modals/ sections/     owned by one screen
│   ├── layouts/<layout>/         cards/ modals/ sections/     owned by one layout
│   ├── shared/                   buttons/ cards/ forms/ lists/ modals/ overlays/ pickers/
│   └── widgets/                  <name>.widget.dart          app-wide primitives
│
├── apis/                         the network boundary
│   ├── endpoint/<resource>/<method>/<operation>.<resource>.api.dart
│   └── models/<resource>.model.dart
│
└── core/
    ├── controllers/screens/      <name>.screen.controller.dart
    ├── controllers/layouts/      <name>.layout.controller.dart
    ├── services/                 <process>.service.dart      reusable feature processes
    ├── managers/                 <concern>.manager.dart      reusable infrastructure
    ├── states/                   <concern>.state.dart        shared in-memory values
    ├── storages/                 <name>.storage.dart         persistence
    ├── utilities/                <name>.utility.dart         pure functions
    ├── constants/                global.constant.dart + screens/ layouts/
    └── enums/                    global.enum.dart + screens/ layouts/
```

## Naming grammar

Every file is `<name>.<type>.dart`, lowercase `snake_case`, and the class name matches.

| Suffix | Lives in | Class example |
| --- | --- | --- |
| `.screen.dart` | `screens/` | `HomeScreen` |
| `.layout.dart` | `layouts/` | `ShellLayout` |
| `.screen.controller.dart` | `core/controllers/screens/` | `HomeScreenController` |
| `.layout.controller.dart` | `core/controllers/layouts/` | `ShellLayoutController` |
| `.service.dart` | `core/services/` | `AuthenticationService` |
| `.manager.dart` | `core/managers/` | `ApiManager` |
| `.state.dart` | `core/states/` | `AuthenticationState` |
| `.storage.dart` | `core/storages/` | `SecureStorage` |
| `.utility.dart` | `core/utilities/` | `DateUtility` |
| `.constant.dart` | `core/constants/` | `HomeConstant` |
| `.enum.dart` | `core/enums/` | `HomeViewMode` |
| `.widget.dart` | `components/widgets/` | `ToastWidget` |
| `.api.dart` | `apis/endpoint/<resource>/<method>/` | `GetAllUsersApi` |
| `.model.dart` | `apis/models/` | `UserModel` |

Endpoint operations use `kebab-case`: `get-all-users.users.api.dart`. Resource names are plural: `users.model.dart`.

Component files inside `components/` are named for what they are — `project.card.dart`, `create-project.modal.dart` — see COMPONENTS for the exact rules.

## Layer responsibilities

| Layer | Owns | Never | Full doc |
| --- | --- | --- | --- |
| **screen / layout** | Widget composition, connecting one controller | Logic, API calls, validation | COMPONENTS (369) |
| **component** | Rendering values it was given | Importing a controller or calling a service | COMPONENTS (369) |
| **controller** | State + actions for **one** screen or layout | Widgets, `BuildContext`, transport config | CONTROLLERS (421) |
| **service** | A reusable **feature process** | Screen state, UI, HTTP config | SERVICES (366) |
| **manager** | A reusable **infrastructure concern** | Feature decisions, UI | MANAGERS (541) |
| **state** | One shared in-memory value + notifications | API, storage, workflows, UI | STATES (551) |
| **storage** | Persistence across restarts | Business rules, UI | STORAGES (579) |
| **utility** | One pure, stateless transformation | State, resources, lifecycle | UTILITIES (539) |
| **api endpoint** | One HTTP operation | Shared headers, auth, retry, storage | APIS (778) |
| **api model** | The wire contract | UI, controller state, navigation | APIS (778) |
| **constant** | Fixed values | Logic, mutable state | CONSTANTS (384) |
| **enum** | A closed set of named options | Logic beyond simple mapping | ENUMS (412) |

## Dependency direction

```text
screen / layout
      ↓ values and callbacks
components
      ↑
      │  (screen/layout reads its controller)
controller
      ↓
service
      ↓
endpoint / manager / storage / state / utility
      ↓
package or platform
```

Three rules that catch almost every violation:

1. **A component never imports a controller, service, manager, or endpoint.** It receives values and callbacks.
2. **Nothing below a controller imports anything above it.** No service, manager, state, storage, utility, endpoint, or model may import a screen, layout, or component.
3. **No two same-layer siblings depend on each other in both directions.** Two screen controllers never import each other — extract a service instead.

## Recipes

Each recipe lists every file the task touches. Read only the docs named.

### Add a screen

```text
1. screens/<name>.screen.dart                              the page
2. core/controllers/screens/<name>.screen.controller.dart   if it has state or actions
3. components/screens/<name>/{cards,modals,sections}/       its own components
4. core/constants/screens/<name>.constant.dart              if it has fixed values
5. core/enums/screens/<name>.enum.dart                      if it has a closed option set
6. register the route with RedirectorManager
```

Read: **CONTROLLERS**. Add **COMPONENTS** if you create components, **CONSTANTS**/**ENUMS** if you create those.

A static screen with no state needs no controller. Do not create an empty one.

### Add a layout

Same as a screen, using `layouts/` and `core/controllers/layouts/`. A layout controller owns only what persists across its child screens.

Read: **CONTROLLERS**.

### Add an API call

```text
1. apis/endpoint/<resource>/<method>/<operation>.<resource>.api.dart
2. apis/models/<resource>.model.dart      request and/or response models
3. inject the endpoint in bootstrap.dart
```

Read: **APIS**.

One operation per file. `ApiManager` already owns base URL, headers, auth, timeout, retry, logging, and error normalization — never repeat those.

### Add a feature process used by two or more controllers

```text
1. core/services/<process>.service.dart
2. inject it in bootstrap.dart
3. remove the duplicated logic from both controllers
```

Read: **SERVICES**.

If only one controller needs it, leave it in that controller.

### Add shared state

```text
1. core/states/<concern>.state.dart        ChangeNotifier, private fields, controlled methods
2. create it in bootstrap.dart
3. inject it into the services or controllers that need it
```

Read: **STATES**.

Only if **two or more independent consumers** need the same current value. One screen's loading flag stays in its controller.

### Add persistence

```text
1. core/storages/<name>.storage.dart
2. inject it into the owning manager or service
```

Read: **STORAGES**. Tokens and secrets go to secure storage, never preferences.

### Add a reusable infrastructure concern

```text
1. core/managers/<concern>.manager.dart
2. create and initialize it in bootstrap.dart
```

Read: **MANAGERS**.

Ask first: "how do we talk to X?" → manager. "what does this feature do?" → service.

### Add a helper function

```text
1. core/utilities/<name>.utility.dart
```

Read: **UTILITIES**. Stateless and lifecycle-free, or it is a manager instead.

### Add a shared component

```text
1. components/shared/<category>/<name>.<kind>.dart
```

Read: **COMPONENTS**. Used by two or more owners; otherwise it belongs under `components/screens/<screen>/`.

## Where does this code go?

Answer in order and stop at the first yes.

| Question | Then |
| --- | --- |
| Does it render pixels? | component, screen, or layout |
| Is it a pure input→output function with no state? | `utilities/` |
| Is it a fixed value that never changes at runtime? | `constants/` |
| Is it a closed set of named options? | `enums/` |
| Does it survive app restart? | `storages/` |
| Is it a value two or more consumers read *now*? | `states/` |
| Is it one HTTP operation? | `apis/endpoint/` |
| Does it answer "how do we talk to X?" | `managers/` |
| Is it a feature process two or more controllers need? | `services/` |
| Does it belong to exactly one screen or layout? | its controller |

Unsure? Put it in the controller that needs it. Promote it later when a second consumer appears. Premature promotion is the main way this structure rots.

## Dependency owners

Every package has exactly one owning layer. A package with no owner does not belong in `pubspec.yaml`.

| Package | Owner |
| --- | --- |
| `go_router` | `RedirectorManager` |
| `dio` | `ApiManager` |
| `connectivity_plus` | `ConnectionManager` / `ConnectivityState` |
| `shared_preferences` | `PreferencesStorage` |
| `flutter_secure_storage` | `SecureStorage` |
| `logger` | `LogManager` |
| `intl` | date and number utilities |
| `cupertino_icons` | components |

Only the owner imports its package. Everything else goes through the owner, so swapping `dio` touches one file.

## Always true

These apply to every file and need no further reading.

- One file, one concern, one clear responsibility.
- Filename and class name match, following the naming grammar above.
- Private fields with getters in anything listenable; mutate only through methods.
- `notifyListeners()` only after a value actually changed, once per atomic update.
- Never log or expose passwords, tokens, authorization headers, or secrets.
- Validate external data before trusting it — never cast raw JSON blindly.
- Dispose what you create: listeners, controllers, subscriptions, timers.
- No layer below a controller imports UI or returns a widget.
- Preserve existing behavior unless a change was explicitly requested.
