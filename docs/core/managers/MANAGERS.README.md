# Managers Structure

This directory contains reusable manager classes that own and coordinate application-wide concerns.

A manager provides one controlled place for interacting with a concern such as logging, API communication, configuration, caching, or theme management. It may hold state, manage resources, coordinate several related operations, and expose a consistent API to the rest of the application.

A manager handles everything required by its own concern. It must not become a class that handles unrelated parts of the application.

## Directory Structure

```text
managers/
├── api.manager.dart
├── cache.manager.dart
├── config.manager.dart
├── log.manager.dart
├── theme.manager.dart
└── other reusable managers/
```

Keep the folder flat while the number of managers remains manageable. Create subfolders only when one concern grows into several closely related manager files.

## Core Rules

1. Each manager owns exactly one clear application concern.
2. Managers are reusable and must not be tied to one screen, layout, or component.
3. A manager may hold state, dependencies, resources, and lifecycle logic required by its concern.
4. Managers expose a small and consistent public API while hiding implementation details.
5. Controllers may use managers to perform reusable application operations.
6. UI components must not directly coordinate manager operations.
7. Do not create a manager for one small stateless transformation.
8. Do not place unrelated methods into an existing manager merely because it is already globally available.
9. Prefer dependency injection so managers can be replaced and tested.
10. Managers must not import screens, layouts, or UI components.

## Naming Convention

Use lowercase `snake_case` filenames:

```text
<concern>.manager.dart
```

Examples:

```text
log.manager.dart
api.manager.dart
config.manager.dart
cache.manager.dart
theme.manager.dart
session.manager.dart
connection.manager.dart
```

Class names should match the filename:

```dart
class LogManager {
  // ...
}

class ApiManager {
  // ...
}

class CacheManager {
  // ...
}
```

Avoid vague names:

```text
manager.dart
app.manager.dart
main.manager.dart
common.manager.dart
general.manager.dart
helper.manager.dart
```

The filename and class name must clearly identify the concern being managed.

## What Belongs in a Manager?

A class is worthy of being a manager when it owns a reusable concern that requires coordination or ongoing control.

Good manager responsibilities include:

- initializing and disposing resources;
- holding reusable application-level state;
- coordinating several related operations;
- enforcing one consistent workflow for a concern;
- wrapping and controlling an external package or platform API;
- managing queues, retries, batching, expiration, or synchronization;
- centralizing configuration for a reusable subsystem;
- notifying consumers when managed state changes;
- hiding implementation details behind a stable public interface.

Examples:

| Manager | Responsibility |
| --- | --- |
| `LogManager` | Formats, filters, records, and routes application logs |
| `ApiManager` | Configures and coordinates HTTP communication |
| `ConfigManager` | Loads, validates, and exposes application configuration |
| `CacheManager` | Reads, writes, expires, and clears cached data |
| `ThemeManager` | Owns the active theme and coordinates theme changes |

## Manager Versus Utility

A manager owns and coordinates a concern over time. A utility performs a small, focused, stateless operation when called.

```text
Manager
├── may hold state
├── may own dependencies or resources
├── may require initialization and disposal
├── coordinates related operations
└── exposes one managed subsystem

Utility
├── normally stateless
├── performs one focused transformation
├── has no lifecycle
└── returns a result directly
```

Examples:

- `LogManager` decides whether a message should be recorded, formats it, stores it, and sends it to configured outputs.
- `StringUtility` performs a focused string operation and returns the result.

Do not create a manager only to wrap one simple static method. Do not place long-lived state, resource ownership, or subsystem coordination in a utility.

The complete utility rules are defined in the utilities README.

## Manager Versus Controller

A controller owns the state and actions of one specific screen or layout. A manager owns a reusable concern that can be used by multiple controllers or other application layers.

```text
HomeScreen
    ↓
HomeScreenController
    ↓
ApiManager / CacheManager / LogManager
```

Examples:

- `HomeScreenController` loads and filters data for the Home screen.
- `ApiManager` performs reusable API communication for any controller that needs it.
- `LogManager` records activity from anywhere it is injected.

Do not place Home-screen state in `ApiManager`. Do not place reusable API configuration and request coordination directly in `HomeScreenController`.

## Scope and Responsibility

Every manager must have one sentence that defines its responsibility.

Good:

```text
LogManager manages application log creation, filtering, storage, and output.
CacheManager manages cached values, expiration, retrieval, and invalidation.
```

Too broad:

```text
AppManager manages logging, API calls, cache, theme, authentication, and files.
```

If a manager starts owning unrelated behavior, split it by concern.

```text
AppManager
├── logging methods       -> LogManager
├── request methods       -> ApiManager
├── cache methods         -> CacheManager
└── theme methods         -> ThemeManager
```

One manager may coordinate multiple internal classes when they all belong to the same concern. For example, `LogManager` may coordinate a formatter, file writer, console output, and remote log sink because all of them are part of logging.

## Log Manager Example

`LogManager` is the single controlled entry point for application logging.

```dart
class LogManager {
  LogManager({
    required LogWriter writer,
    required LogFormatter formatter,
  })  : _writer = writer,
        _formatter = formatter;

  final LogWriter _writer;
  final LogFormatter _formatter;

  Future<void> info(
    String message, {
    Map<String, Object?> context = const {},
  }) async {
    final entry = _formatter.format(
      level: LogLevel.info,
      message: message,
      context: context,
    );

    await _writer.write(entry);
  }

  Future<void> error(
    String message, {
    Object? error,
    StackTrace? stackTrace,
  }) async {
    final entry = _formatter.format(
      level: LogLevel.error,
      message: message,
      error: error,
      stackTrace: stackTrace,
    );

    await _writer.write(entry);
  }

  Future<void> clear() => _writer.clear();
}
```

Consumers do not need to know how logs are formatted, stored, or routed. They use the manager's public API:

```dart
await logManager.info(
  'Project loaded',
  context: {'projectId': projectId},
);
```

The manager owns the logging process. Callers only provide the event information.

Never record passwords, authentication tokens, secret keys, payment data, or other sensitive values in logs.

## API Manager Example

`ApiManager` coordinates shared API behavior such as base configuration, headers, authentication, timeout handling, response decoding, and error normalization.

```dart
class ApiManager {
  ApiManager({
    required HttpClient client,
    required ConfigManager configManager,
    required LogManager logManager,
  })  : _client = client,
        _configManager = configManager,
        _logManager = logManager;

  final HttpClient _client;
  final ConfigManager _configManager;
  final LogManager _logManager;

  Future<ApiResponse<T>> get<T>(
    String path, {
    required T Function(Object? data) decode,
  }) async {
    // Coordinate the request, decoding, logging, and error normalization.
    throw UnimplementedError();
  }
}
```

Keep feature-specific decisions outside `ApiManager`. It may manage how requests are made, but it should not decide what the Home screen does after a project request succeeds.

If endpoint-specific behavior becomes large, split it into appropriate services that use `ApiManager` rather than adding every endpoint and business operation to one enormous class.

## Cache Manager Example

`CacheManager` controls cached data and its lifetime.

```dart
class CacheManager {
  final Map<String, CacheEntry<Object?>> _entries = {};

  T? read<T>(String key) {
    final entry = _entries[key];

    if (entry == null || entry.isExpired) {
      _entries.remove(key);
      return null;
    }

    return entry.value as T?;
  }

  void write<T>(
    String key,
    T value, {
    required Duration lifetime,
  }) {
    _entries[key] = CacheEntry<T>(
      value: value,
      expiresAt: DateTime.now().add(lifetime),
    );
  }

  void remove(String key) => _entries.remove(key);

  void clear() => _entries.clear();
}
```

The cache manager owns retrieval, expiration, invalidation, and clearing behavior. Callers should not reproduce cache-expiration logic themselves.

## Lifecycle

Managers that own resources must provide explicit lifecycle methods when needed.

```dart
class ConnectionManager {
  Future<void> initialize() async {
    // Open or configure resources.
  }

  Future<void> dispose() async {
    // Close streams, timers, sockets, and subscriptions.
  }
}
```

Examples of owned resources include:

- streams and subscriptions;
- timers;
- files and database connections;
- sockets;
- HTTP clients;
- listeners;
- background workers;
- platform channels.

The application layer that creates the manager is responsible for calling its lifecycle methods. Do not leave resources open or rely on accidental cleanup.

## State and Notifications

A manager may hold reusable state when that state belongs to the managed concern.

```dart
class ThemeManager extends ChangeNotifier {
  ThemeMode _mode = ThemeMode.system;

  ThemeMode get mode => _mode;

  Future<void> changeMode(ThemeMode mode) async {
    if (_mode == mode) return;

    _mode = mode;
    notifyListeners();

    // Persist the managed theme selection.
  }
}
```

Do not move screen-specific state into a manager simply to share access. Manager state must belong to the reusable concern itself.

## Construction and Dependency Injection

Prefer creating managers at the application composition root and injecting them where needed.

```dart
final logManager = LogManager(
  writer: FileLogWriter(),
  formatter: StandardLogFormatter(),
);

final apiManager = ApiManager(
  client: HttpClient(),
  configManager: configManager,
  logManager: logManager,
);

final homeController = HomeScreenController(
  apiManager: apiManager,
  logManager: logManager,
);
```

Benefits include:

- dependencies remain visible;
- tests can provide fake managers;
- manager lifetimes can be controlled;
- implementations can be replaced without changing consumers;
- hidden global state is reduced.

Avoid creating a new manager repeatedly inside methods:

```dart
// Avoid.
Future<void> loadProjects() async {
  final apiManager = ApiManager(...);
  // ...
}
```

Also avoid uncontrolled singleton access from every UI component. If the project intentionally uses a service locator or singleton pattern, keep access at controller or application boundaries and preserve testability.

## Public API

Keep a manager's public API small and intention-revealing.

Good:

```dart
await cacheManager.write(
  projectCacheKey,
  projects,
  lifetime: cacheLifetime,
);

final projects = cacheManager.read<List<Project>>(projectCacheKey);
```

Avoid exposing internal collections or dependencies:

```dart
// Avoid.
cacheManager.entries[projectCacheKey] = rawEntry;
apiManager.client.interceptors.clear();
```

Expose operations through methods so the manager can enforce validation, consistency, logging, and cleanup.

## Error Handling

Managers should handle errors at the level of their concern.

Examples:

- `ApiManager` converts transport failures into consistent API failures;
- `CacheManager` handles corrupt or expired cache entries;
- `ConfigManager` reports missing or invalid configuration;
- `LogManager` prevents logging failures from unexpectedly crashing unrelated work when safe to do so.

Do not silently hide failures that consumers must act upon. Return or throw a consistent error type and allow the controller or caller to decide the feature-specific result.

Managers must not display dialogs, snackbars, toasts, or other UI. They report outcomes; the owning controller and UI decide how those outcomes are presented.

## Dependency Rules

Dependencies should generally flow in this direction:

```text
screen/layout -> controller -> manager -> package/platform/data dependency
```

Allowed:

- controllers use managers through injected dependencies;
- application bootstrap creates and initializes managers;
- managers depend on packages, platform APIs, storage adapters, or focused lower-level abstractions;
- one manager depends on another manager when the dependency is necessary and unidirectional;
- services use managers when the manager provides shared infrastructure.

Not allowed:

- managers import screens, layouts, cards, modals, sections, or other UI components;
- managers depend on screen- or layout-specific controllers;
- components instantiate or coordinate managers directly;
- managers use `BuildContext` to display UI;
- managers return Flutter widgets;
- two managers depend on each other;
- one manager collects unrelated application responsibilities;
- consumers directly mutate a manager's internal state or resources.

Avoid manager-to-manager dependency chains when a simpler focused dependency can be injected. Circular manager dependencies are never allowed.

## Testing Requirements

Managers should be testable without rendering UI.

Tests should cover the behavior owned by the manager, including:

- initialization and disposal;
- successful operations;
- failure handling;
- state changes and notifications;
- retries and timeouts when applicable;
- cache expiration and invalidation;
- configuration validation;
- sensitive-data filtering in logs;
- behavior with fake or mocked dependencies.

Do not require a real API, file system, or platform service for every unit test. Inject replaceable dependencies where practical.

## Agent Requirements

When creating or modifying code, all coding agents must:

1. Confirm that the class manages one reusable concern rather than one small operation.
2. Give the manager one clear responsibility and a matching filename.
3. Keep screen-, layout-, and feature-specific UI behavior out of managers.
4. Keep unrelated concerns in separate managers.
5. Hide internal dependencies and mutable state behind a controlled public API.
6. Inject managers into controllers or other approved application layers.
7. Avoid instantiating managers inside components or repeatedly inside methods.
8. Add initialization and disposal when the manager owns resources.
9. Keep manager dependencies visible and testable.
10. Prevent circular dependencies between managers.
11. Return or throw consistent outcomes without presenting UI.
12. Keep sensitive values out of logs and exposed errors.
13. Split a manager when it grows beyond one concern.
14. Remove duplicated coordination logic after introducing a manager.
15. Preserve existing behavior unless a behavior change is explicitly requested.

If responsibility is unclear, do not place the code in an existing manager by default. Determine which concern owns it or keep it in its current layer until ownership is clear.

## Review Checklist

Before completing work, verify that:

- [ ] The manager owns one clear reusable concern.
- [ ] The filename and class name follow the required convention.
- [ ] The manager is not tied to one screen, layout, or component.
- [ ] The public API is small and intention-revealing.
- [ ] Internal state and dependencies are not exposed for direct mutation.
- [ ] Managers are injected rather than repeatedly created by consumers.
- [ ] Required resources are initialized and disposed correctly.
- [ ] Manager state belongs to the managed concern.
- [ ] Errors are normalized or reported consistently.
- [ ] No manager presents UI or returns widgets.
- [ ] No manager contains unrelated responsibilities.
- [ ] No circular manager dependency exists.
- [ ] Sensitive information is not logged or exposed.
- [ ] The manager can be tested with replaceable dependencies.
- [ ] Duplicate coordination logic was removed.
- [ ] Imports are valid and dependency direction remains correct.
