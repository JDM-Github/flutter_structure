# States Structure

This directory contains shared, in-memory application state used by multiple screens, layouts, controllers, or managers.

A state class owns the current value of one application concern and provides controlled ways to update and observe it. State classes do not own complete workflows, UI, API communication, or persistent storage.

## Directory Structure

```text
states/
├── authentication.state.dart
├── connectivity.state.dart
├── session.state.dart
├── theme.state.dart
└── other shared application states/
```

Keep the folder flat while the number of state files remains manageable. Create subfolders only when one state concern requires several closely related files.

Do not create a shared state file for every screen. State used only by one screen or layout belongs in its matching controller.

## Core Rules

1. Each state class owns one clear shared application concern.
2. Create shared state only when multiple consumers need the same current value.
3. Keep screen- and layout-specific state in their matching controllers.
4. State lives in memory unless another layer explicitly persists and restores it.
5. Expose state through read-only getters or immutable snapshots.
6. Change state only through controlled methods.
7. Notify listeners only when the effective state changes.
8. Keep API calls, storage access, business workflows, and UI out of state classes.
9. Maintain one source of truth for every value.
10. Do not duplicate state already owned by a controller or manager.

## Naming Convention

Use lowercase `snake_case` filenames:

```text
<concern>.state.dart
```

Examples:

```text
authentication.state.dart
connectivity.state.dart
session.state.dart
theme.state.dart
workspace.state.dart
```

Class names should match the concern:

```dart
class AuthenticationState extends ChangeNotifier {
  // ...
}

class SessionState extends ChangeNotifier {
  // ...
}

class ThemeState extends ChangeNotifier {
  // ...
}
```

Use singular `State`, not `States`, to match the filename convention.

Avoid vague names:

```text
state.dart
global.state.dart
common.state.dart
shared.state.dart
data.state.dart
app.state.dart
```

If `app.state.dart` is ever necessary, its responsibility must be narrowly and explicitly defined. It must not become a container for unrelated values.

## What Belongs in Shared State?

A value belongs in `states/` when it is current in-memory state shared by multiple independent consumers.

Good candidates include:

- authenticated user information used throughout the application;
- authentication status;
- the active workspace or organization;
- current connectivity status;
- a shared session value;
- an application-wide selection used by unrelated screens;
- shared reactive preferences after they have been loaded;
- a global process status observed by multiple consumers.

Examples:

| State | Responsibility |
| --- | --- |
| `AuthenticationState` | Current authentication status and authenticated user |
| `SessionState` | Current active session information |
| `ConnectivityState` | Current network connectivity status |
| `WorkspaceState` | Currently selected workspace shared across features |
| `ThemeState` | Current theme value when theme state is not already owned elsewhere |

## What Does Not Belong in Shared State?

Do not place a value in `states/` merely because it changes.

The following normally belong elsewhere:

- loading state used by only one screen;
- form field values and validation errors for one screen;
- a modal's open or closed state;
- one layout's sidebar state;
- temporary search and filter values used by one controller;
- API request implementation;
- database or storage operations;
- cache implementation;
- logging;
- parsing and formatting helpers;
- constants;
- complete business workflows;
- widgets, colors, padding, text styles, or other UI objects.

Example:

```dart
// Keep these in HomeScreenController when only Home uses them.
bool isLoading = false;
String searchQuery = '';
HomeViewMode selectedViewMode = HomeViewMode.grid;
```

Do not create `HomeState` simply to move these fields out of `HomeScreenController`. Extraction without shared ownership only adds another layer.

## State Versus Controller

A controller owns state and actions for one screen or layout. A shared state class owns one in-memory value used by multiple independent consumers.

```text
AuthenticationState
       ↑
       ├── ShellLayoutController
       ├── ProfileScreenController
       └── SettingsScreenController
```

Examples:

- `HomeScreenController.isLoading` belongs to the Home screen controller.
- `AuthenticationState.currentUser` may be shared by the Shell, Profile, and Settings controllers.

A controller may read shared state, listen for changes, and request controlled updates:

```dart
class ProfileScreenController extends ChangeNotifier {
  ProfileScreenController({
    required AuthenticationState authenticationState,
  }) : _authenticationState = authenticationState {
    _authenticationState.addListener(_handleAuthenticationChanged);
  }

  final AuthenticationState _authenticationState;

  User? get currentUser => _authenticationState.currentUser;

  void _handleAuthenticationChanged() {
    notifyListeners();
  }

  @override
  void dispose() {
    _authenticationState.removeListener(_handleAuthenticationChanged);
    super.dispose();
  }
}
```

Components still receive plain values and callbacks from their owning screen or layout. Components must not locate shared state by themselves.

## State Versus Manager

A state class owns the current value and controlled updates. A manager coordinates the reusable process around a concern.

Example separation:

```text
ThemeManager
├── loads saved theme
├── persists theme changes
└── coordinates platform behavior

ThemeState
├── holds the current theme
└── notifies listeners when it changes
```

This separation is optional, not mandatory.

If `ThemeManager` already owns the active theme and notifies consumers, do not create a second `ThemeState` containing the same value. That would create two sources of truth.

Create both only when their responsibilities are genuinely separated:

- the manager owns loading, persistence, synchronization, or platform coordination;
- the state owns the shared in-memory value and notifications;
- all changes follow one controlled direction;
- the same value is never independently stored and mutated in both classes.

## State Versus Storage

State is in-memory data used by the running application. Storage preserves data across application restarts.

```text
Storage
   ↓ restore
Manager or controller
   ↓ update
Shared state
   ↓ notify
Controllers and UI
```

Examples:

- `ThemeState.mode` is the currently active in-memory theme.
- shared preferences may store the selected theme for the next launch.
- a manager loads the stored value and updates `ThemeState`.

State classes must not read or write shared preferences, secure storage, files, or databases directly. Persistence belongs to the appropriate storage or manager layer.

## Controlled Mutation

Expose values through getters and keep mutable fields private.

```dart
class WorkspaceState extends ChangeNotifier {
  Workspace? _selectedWorkspace;

  Workspace? get selectedWorkspace => _selectedWorkspace;

  void selectWorkspace(Workspace workspace) {
    if (_selectedWorkspace?.id == workspace.id) return;

    _selectedWorkspace = workspace;
    notifyListeners();
  }

  void clearWorkspace() {
    if (_selectedWorkspace == null) return;

    _selectedWorkspace = null;
    notifyListeners();
  }
}
```

Avoid public mutable fields:

```dart
class WorkspaceState extends ChangeNotifier {
  // Avoid: any caller can change this without notification or validation.
  Workspace? selectedWorkspace;
}
```

Avoid exposing mutable collections directly:

```dart
class SelectionState extends ChangeNotifier {
  final List<String> _selectedIds = [];

  List<String> get selectedIds => List.unmodifiable(_selectedIds);
}
```

Consumers must not be able to change internal state without using the state class's controlled methods.

## Notification Rules

Notify consumers only after a real state change.

```dart
void setConnected(bool value) {
  if (_isConnected == value) return;

  _isConnected = value;
  notifyListeners();
}
```

Do not notify:

- before the state has changed;
- when the new value is equivalent to the old value;
- several times for one atomic update without a reason;
- from a getter;
- after the state object has been disposed.

When several related fields must change together, update them first and notify once so consumers do not observe an incomplete intermediate state.

## Authentication State Example

```dart
enum AuthenticationStatus {
  unknown,
  authenticated,
  unauthenticated,
}

class AuthenticationState extends ChangeNotifier {
  AuthenticationStatus _status = AuthenticationStatus.unknown;
  User? _currentUser;

  AuthenticationStatus get status => _status;
  User? get currentUser => _currentUser;
  bool get isAuthenticated => _status == AuthenticationStatus.authenticated;

  void setAuthenticated(User user) {
    _currentUser = user;
    _status = AuthenticationStatus.authenticated;
    notifyListeners();
  }

  void setUnauthenticated() {
    if (_status == AuthenticationStatus.unauthenticated &&
        _currentUser == null) {
      return;
    }

    _currentUser = null;
    _status = AuthenticationStatus.unauthenticated;
    notifyListeners();
  }
}
```

The state class owns the current authentication value. It does not call the login API, save tokens, navigate to a screen, or display an error.

A manager or controller performs the process and updates the state:

```dart
class AuthenticationManager {
  AuthenticationManager({
    required AuthenticationService authenticationService,
    required AuthenticationState authenticationState,
  })  : _authenticationService = authenticationService,
        _authenticationState = authenticationState;

  final AuthenticationService _authenticationService;
  final AuthenticationState _authenticationState;

  Future<void> signIn({
    required String email,
    required String password,
  }) async {
    final user = await _authenticationService.signIn(
      email: email,
      password: password,
    );

    _authenticationState.setAuthenticated(user);
  }
}
```

## Derived Values

Simple synchronous getters derived only from the current state are allowed:

```dart
bool get isAuthenticated =>
    _status == AuthenticationStatus.authenticated;

int get selectedCount => _selectedIds.length;
```

Keep derived getters cheap, deterministic, and free of side effects.

Do not place the following in a derived getter:

- API or database calls;
- storage access;
- logging;
- mutation;
- expensive repeated processing;
- UI navigation or presentation;
- asynchronous work.

Complex feature computation belongs in the appropriate controller, manager, or service.

## Initialization and Restoration

State classes may define safe initial in-memory values:

```dart
AuthenticationStatus _status = AuthenticationStatus.unknown;
```

Loading stored or remote values is a process and belongs outside the state class.

```dart
final savedMode = await themeStorage.readMode();
themeState.setMode(savedMode);
```

Do not start asynchronous loading inside a state constructor. The application bootstrap, manager, or controller should explicitly perform initialization so timing, errors, and dependencies remain visible.

## Source of Truth

Every shared value must have exactly one authoritative owner.

Incorrect:

```text
ThemeManager.mode
ThemeState.mode
SettingsScreenController.mode
```

when all three values can be changed independently.

Correct:

```text
ThemeState.mode                  authoritative value
ThemeManager.changeTheme()      process that updates ThemeState
SettingsScreenController.mode   reads ThemeState
```

or:

```text
ThemeManager.mode               authoritative value and notifier
SettingsScreenController.mode   reads ThemeManager
```

Choose one design and keep every consumer synchronized through the same owner.

## Creation and Lifetime

Create shared state at the application composition root or another scope that matches its required lifetime.

```dart
final authenticationState = AuthenticationState();
final workspaceState = WorkspaceState();
```

Do not create a new shared-state instance inside every screen. Multiple instances would hold different values and defeat shared ownership.

The layer that creates a listenable state object is responsible for disposing it when its scope ends.

## Dependency Rules

Dependencies should generally flow in this direction:

```text
application bootstrap
        ↓
shared state
        ↑
managers/controllers
        ↓ values and callbacks
screens/layouts/components
```

Allowed:

- application bootstrap creates shared state;
- managers and controllers receive shared state through injection;
- managers and controllers read and update state through its public API;
- controllers listen to shared state and expose required values to UI;
- state classes depend on plain models and enums needed to represent their values;
- simple derived getters read current internal fields.

Not allowed:

- state classes import screens, layouts, cards, modals, sections, or other components;
- components locate or mutate shared state directly;
- state classes call APIs, databases, shared preferences, or managers;
- state classes navigate or display UI;
- state classes return widgets;
- public mutable fields or collections expose uncontrolled mutation;
- multiple classes independently own the same authoritative value;
- circular dependencies exist between states, managers, and controllers.

Avoid making one shared state depend directly on another shared state. If several states must be coordinated, use a manager or controller to coordinate them without creating circular ownership.

## Testing Requirements

Shared state should be testable without rendering UI, calling an API, or opening storage.

Tests should verify:

- safe initial values;
- controlled state updates;
- no notification when a value does not change;
- exactly one notification for an atomic update;
- derived getters;
- reset and clear behavior;
- immutable exposure of internal collections;
- disposal and listener cleanup where applicable;
- invalid transitions when the concern defines them.

State tests should focus on values and notifications. Workflow, persistence, and API behavior belong in tests for the layers that own those processes.

## Agent Requirements

When creating or modifying code, all coding agents must:

1. Confirm that the state is shared by multiple independent consumers.
2. Keep state used by only one screen or layout in its matching controller.
3. Give every state class one clear concern and a matching filename.
4. Keep mutable fields private and expose read-only getters.
5. Mutate state only through explicit methods.
6. Notify listeners only after an effective state change.
7. Protect internal mutable collections from external mutation.
8. Keep APIs, storage, logging, navigation, UI, and workflows out of state classes.
9. Use managers or controllers to load, persist, or coordinate state.
10. Maintain exactly one source of truth for every value.
11. Do not duplicate state already owned and notified by a manager or controller.
12. Inject shared state instead of repeatedly creating it in consumers.
13. Keep derived getters synchronous, cheap, and side-effect free.
14. Remove obsolete duplicated fields and listeners after introducing shared state.
15. Preserve existing behavior unless a behavior change is explicitly requested.

If ownership is unclear, keep the value in the narrowest existing controller. Promote it to shared state only after a genuine multi-consumer requirement exists.

## Review Checklist

Before completing work, verify that:

- [ ] The value is genuinely shared by multiple consumers.
- [ ] The state class owns one clear concern.
- [ ] The filename and class name follow the required convention.
- [ ] Mutable fields are private.
- [ ] Collections cannot be mutated externally.
- [ ] Updates occur only through controlled methods.
- [ ] Notifications occur only after effective changes.
- [ ] Atomic updates notify once.
- [ ] No API, database, storage, logging, navigation, or UI exists in the state class.
- [ ] Screen- or layout-specific state remains in its controller.
- [ ] There is exactly one source of truth for every shared value.
- [ ] State is injected at the correct application scope.
- [ ] Derived getters are cheap and side-effect free.
- [ ] Listeners and state objects are disposed correctly.
- [ ] Focused state tests cover values and notifications.
- [ ] Imports are valid and no circular dependency was introduced.
