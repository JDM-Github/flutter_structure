# Services Structure

This directory contains services that coordinate a reusable feature process on behalf of controllers.

A service owns one business or data process that more than one controller needs, or that is too large to sit inside a single controller. It composes endpoints, managers, storages, and states into one meaningful operation and returns a result.

Services exist so that two controllers never depend on each other, and so `ApiManager` never grows into a class that knows every feature.

## Directory Structure

```text
services/
├── authentication.service.dart
├── users.service.dart
└── other reusable feature services/
```

Keep the folder flat while the number of services remains manageable. Create subfolders only when one process grows into several closely related service files.

Do not create a service for a process used by exactly one controller and unlikely to be reused. That logic belongs in the controller until a second consumer appears.

## Core Rules

1. Each service owns one clear feature process.
2. Create a service when two or more controllers need the same process, or when one controller's process becomes too large to read.
3. Services compose endpoints, managers, storages, and states; they do not replace them.
4. Services return results or throw failures. They never present UI.
5. Services must not import screens, layouts, or components.
6. Services must not hold screen state.
7. A service may update shared state when the process owns that state transition.
8. Keep transport configuration in `ApiManager` and single-request detail in endpoint classes.
9. Prefer dependency injection so services can be replaced and tested.
10. Two services must not depend on each other in both directions.

## Naming Convention

Use lowercase `snake_case` filenames:

```text
<process>.service.dart
```

Examples:

```text
authentication.service.dart
users.service.dart
projects.service.dart
synchronization.service.dart
```

Class names should match the filename:

```dart
class AuthenticationService {
  // ...
}

class UsersService {
  // ...
}
```

Avoid vague names:

```text
service.dart
app.service.dart
data.service.dart
main.service.dart
helper.service.dart
common.service.dart
```

## What Belongs in a Service?

A process belongs in a service when it is reusable feature behavior that combines more than one collaborator.

Good service responsibilities include:

- combining several endpoint calls into one meaningful operation;
- mapping API models into the shape the application uses;
- deciding when to read from cache and when to call the network;
- persisting a result through storage after a successful call;
- updating shared state after a process completes;
- applying business rules that are not specific to one screen;
- coordinating retries or fallbacks that belong to the process rather than the transport.

Examples:

| Service | Responsibility |
| --- | --- |
| `AuthenticationService` | Signs in, stores tokens, updates `AuthenticationState` |
| `UsersService` | Retrieves, caches, and maps user data for any consumer |
| `ProjectsService` | Loads and mutates projects shared by several screens |

## What Does Not Belong in a Service?

- widgets, `BuildContext`, colors, padding, or text styles;
- navigation;
- dialogs, snackbars, or toasts;
- screen loading flags, form field values, or scroll positions;
- HTTP client configuration, base URLs, or shared headers;
- a single endpoint call with no additional work;
- unrelated processes grouped together for convenience.

A service that only forwards one call to one endpoint adds a layer without adding meaning. Inject the endpoint into the controller instead.

## Service Versus Controller

A controller owns one screen or layout. A service owns a process that is independent of any screen.

```text
HomeScreenController ──┐
                       ├── ProjectsService ── endpoints / managers / storages
ScheduleScreenController ┘
```

- `HomeScreenController.isLoading` belongs to the Home screen.
- `ProjectsService.loadProjects()` belongs to any consumer that needs projects.

When two controllers need the same process, extract a service. Never let one screen controller import another screen controller.

## Service Versus Manager

A manager owns a reusable **infrastructure** concern. A service owns a reusable **feature** process.

```text
Manager                          Service
├── logging                      ├── sign in
├── HTTP transport               ├── load and cache projects
├── caching mechanism            ├── synchronize a workspace
├── configuration                └── register and verify an account
└── theme
```

`ApiManager` knows how to make a request. `UsersService` knows what retrieving a user means.

If a class would answer "how do we talk to X?", it is a manager. If it answers "what does this feature do?", it is a service.

## Service Versus Endpoint

An endpoint class represents one HTTP operation. A service represents a process that may use several endpoints plus other collaborators.

```text
AuthenticationService.signIn()
├── SignInUsersApi()          one HTTP operation
├── SecureStorage.writeToken()  persistence
└── AuthenticationState.setAuthenticated()  shared state
```

Do not put token storage or state updates inside the endpoint class. Do not put base URLs or headers inside the service.

## Authentication Service Example

```dart
class AuthenticationService {
  const AuthenticationService({
    required SignInUsersApi signInUsersApi,
    required SecureStorage secureStorage,
    required AuthenticationState authenticationState,
    required LogManager logManager,
  })  : _signInUsersApi = signInUsersApi,
        _secureStorage = secureStorage,
        _authenticationState = authenticationState,
        _logManager = logManager;

  final SignInUsersApi _signInUsersApi;
  final SecureStorage _secureStorage;
  final AuthenticationState _authenticationState;
  final LogManager _logManager;

  Future<void> signIn({
    required String email,
    required String password,
  }) async {
    final result = await _signInUsersApi(
      SignInRequestModel(email: email, password: password),
    );

    await _secureStorage.writeAccessToken(result.accessToken);
    _authenticationState.setAuthenticated(result.user);

    await _logManager.info('Signed in', context: {'userId': result.user.id});
  }

  Future<void> signOut() async {
    await _secureStorage.clearTokens();
    _authenticationState.setUnauthenticated();
  }
}
```

The service owns the whole sign-in process. The endpoint owns the request. Storage owns persistence. State owns the current value. No layer does another layer's work.

Never log passwords, tokens, or other sensitive values.

## Cache-Aware Service Example

```dart
class UsersService {
  const UsersService({
    required GetAllUsersApi getAllUsersApi,
    required CacheManager cacheManager,
  })  : _getAllUsersApi = getAllUsersApi,
        _cacheManager = cacheManager;

  static const String _cacheKey = 'users.all';

  final GetAllUsersApi _getAllUsersApi;
  final CacheManager _cacheManager;

  Future<List<UserModel>> loadUsers({bool forceRefresh = false}) async {
    if (!forceRefresh) {
      final cached = _cacheManager.read<List<UserModel>>(_cacheKey);
      if (cached != null) return cached;
    }

    final users = await _getAllUsersApi();

    _cacheManager.write(
      _cacheKey,
      users,
      lifetime: const Duration(minutes: 5),
    );

    return users;
  }
}
```

The decision of *when* to use the cache is a process decision and belongs here. The cache mechanism itself belongs to `CacheManager`.

## Error Handling

Services propagate a consistent failure contract.

- Let normalized API failures from `ApiManager` pass through unless the process can genuinely recover.
- Add a process-specific failure when the service itself detects an invalid situation.
- Do not convert every failure into `null`. A missing optional value and a failed request are different outcomes.
- Do not swallow a failure the controller must react to.

Services must not display errors. They return or throw; the controller decides what the user sees.

## State Updates

A service may update shared state when the state transition is part of the process it owns.

```dart
_authenticationState.setAuthenticated(user);
```

Rules:

- only the service that owns the process performs the transition;
- the service must not also cache a second copy of the value;
- the service must not read shared state to decide screen behavior — that is the controller's job.

If two services can both change the same shared value, the ownership is wrong. Give the transition to one of them.

## Construction and Dependency Injection

Create services at the application composition root and inject them into controllers.

```dart
final authenticationService = AuthenticationService(
  signInUsersApi: signInUsersApi,
  secureStorage: secureStorage,
  authenticationState: authenticationState,
  logManager: logManager,
);

final loginController = LoginScreenController(
  authenticationService: authenticationService,
);
```

Do not construct a service inside a controller method, and never inside a component.

## Dependency Rules

Dependencies should flow in this direction:

```text
screen/layout
      ↓
controller
      ↓
service
      ↓
endpoint / manager / storage / state
      ↓
package or platform
```

Allowed:

- controllers receive services through injection;
- services depend on endpoints, managers, storages, shared states, utilities, models, and enums;
- one service depends on another service when the dependency is necessary and unidirectional;
- application bootstrap creates services.

Not allowed:

- services import screens, layouts, cards, modals, sections, or other components;
- services import controllers;
- services use `BuildContext` or return widgets;
- services navigate or present UI;
- components create or call services directly;
- services configure the HTTP client, base URL, or shared headers;
- two services depend on each other in both directions;
- one service collects unrelated processes.

## Testing Requirements

Services should be testable with fake endpoints, managers, storages, and states, without HTTP or platform access.

Tests should cover:

- the successful path end to end;
- failure propagation from endpoints;
- cache hit, cache miss, and forced refresh;
- persistence being written exactly once on success;
- persistence not being written on failure;
- shared state transitions;
- sensitive values absent from logs;
- process-specific validation.

## Agent Requirements

When creating or modifying services, all coding agents must:

1. Confirm the process is reusable or too large for one controller before creating a service.
2. Give the service one clear process and a matching filename.
3. Compose endpoints, managers, storages, and states rather than reimplementing them.
4. Keep transport configuration in `ApiManager` and request detail in endpoint classes.
5. Keep screen state, navigation, and UI out of services.
6. Return or throw a consistent failure contract without presenting UI.
7. Update shared state only when the service owns that transition.
8. Inject services into controllers at the composition root.
9. Never construct services inside controllers, methods, or components.
10. Keep sensitive values out of logs and errors.
11. Split a service when it grows beyond one process.
12. Avoid circular dependencies between services.
13. Add or update service tests with fake collaborators.
14. Preserve existing behavior unless a behavior change is explicitly requested.

If ownership is unclear, keep the process in the controller. Promote it to a service only after a second consumer exists or the controller becomes hard to read.

## Review Checklist

Before completing work, verify that:

- [ ] The service owns one clear reusable process.
- [ ] The filename and class name follow the required convention.
- [ ] The service is not a thin wrapper around one endpoint call.
- [ ] Transport configuration remains in `ApiManager`.
- [ ] Request detail remains in endpoint classes.
- [ ] No screen state, navigation, or UI exists in the service.
- [ ] Failures follow the consistent contract and are not swallowed.
- [ ] Shared state transitions have exactly one owning service.
- [ ] The service is injected, not constructed by consumers.
- [ ] Sensitive information is not logged or exposed.
- [ ] No circular dependency between services exists.
- [ ] Tests cover success, failure, and cache behavior with fakes.
- [ ] Imports are valid and dependency direction remains correct.
