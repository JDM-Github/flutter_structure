# Storages Structure

This directory contains reusable classes that read, write, update, and delete persistent application data.

The `storages/` folder contains Dart code for persistence. It is not an assets folder and must never contain images, fonts, icons, animations, bundled JSON, documents, or other static application files.

```text
storages/   -> Dart classes that persist application data
assets/     -> Bundled images, fonts, icons, JSON, and other static files
```

## Directory Structure

```text
storages/
├── database.storage.dart
├── file.storage.dart
├── secure.storage.dart
├── shared_preferences.storage.dart
└── other persistence adapters/
```

Keep the folder flat while the number of storage classes remains manageable. Create subfolders only when one persistence concern requires several closely related files, migrations, or adapters.

## Core Rules

1. Storage classes contain persistence code, not asset files.
2. Each storage class owns one clear persistence mechanism or stored-data concern.
3. Storage classes expose controlled read, write, update, remove, and clear operations.
4. Hide package-specific and platform-specific persistence details from consumers.
5. Keep UI, screen state, business workflows, and navigation out of storage classes.
6. Use secure storage for secrets and sensitive credentials.
7. Do not store sensitive data in shared preferences or plain files.
8. Keep serialization and deserialization consistent and validated.
9. Handle missing, invalid, corrupt, and older stored values safely.
10. Do not use storage as a replacement for in-memory reactive state.

## Naming Convention

Use lowercase `snake_case` filenames:

```text
<concern>.storage.dart
```

Examples:

```text
shared_preferences.storage.dart
secure.storage.dart
database.storage.dart
file.storage.dart
session.storage.dart
settings.storage.dart
```

Class names should match their responsibility:

```dart
class SharedPreferencesStorage {
  // ...
}

class SecureStorage {
  // ...
}

class DatabaseStorage {
  // ...
}

class SettingsStorage {
  // ...
}
```

Use singular `Storage`, not `Store` or `Storages`, to match the filename convention.

Avoid vague names:

```text
storage.dart
store.dart
local.storage.dart
common.storage.dart
general.storage.dart
data.storage.dart
helper.storage.dart
```

The name should reveal either the persistence mechanism or the stored-data concern.

## This Is Not an Assets Folder

Never place static files inside `storages/`.

Incorrect:

```text
storages/
├── logo.png
├── Inter-Regular.ttf
├── default_config.json
└── onboarding_animation.json
```

Correct:

```text
assets/
├── fonts/
│   └── Inter-Regular.ttf
├── icons/
├── images/
│   └── logo.png
└── data/
    └── default_config.json

storages/
├── shared_preferences.storage.dart
└── secure.storage.dart
```

An asset is packaged with the application and is normally read-only at runtime. Storage code manages data created, changed, or saved while the application runs.

Even when `FileStorage` writes files, the Dart class belongs in `storages/`; the runtime-generated files belong in the operating system's application-data directory, not in the project's `assets/` or source folders.

## What Belongs in Storage?

Storage classes handle persistent local data and the mechanics required to preserve it.

Good storage responsibilities include:

- shared-preferences reads and writes;
- secure key-value storage;
- local database operations;
- application-data file reads and writes;
- serialization and deserialization at the persistence boundary;
- storage key ownership;
- schema version checks and migrations;
- removing one stored value;
- clearing the values owned by one storage concern;
- validating stored representations before returning them;
- translating package-specific failures into consistent storage failures.

Examples:

| Storage | Responsibility |
| --- | --- |
| `SharedPreferencesStorage` | Persists small, non-sensitive primitive values |
| `SecureStorage` | Persists tokens, credentials, and other sensitive values securely |
| `DatabaseStorage` | Manages structured local database persistence |
| `FileStorage` | Reads and writes runtime-generated application files |
| `SettingsStorage` | Persists application settings through an injected adapter |

## What Does Not Belong in Storage?

Storage classes must not contain:

- images, fonts, icons, animations, or bundled files;
- screen or layout widgets;
- controller state;
- reactive UI notifications;
- API requests;
- remote synchronization workflows;
- business decisions;
- navigation;
- dialogs, snackbars, or toasts;
- feature-specific success and error messages;
- logging orchestration;
- theme application logic;
- arbitrary utility methods;
- unrelated persistence concerns grouped for convenience.

Storage reports persistence results. Controllers, managers, and other owning layers decide what those results mean to the application.

## Storage Versus State

Storage persists data across application restarts. State represents the current in-memory value used by the running application.

```text
Storage
   ↓ load
Manager or controller
   ↓ update
State
   ↓ notify
UI
```

Example:

- `SettingsStorage` saves the selected theme.
- `ThemeState` holds the theme currently used by the running application.
- `ThemeManager` loads the stored value and coordinates changes.

Do not make a storage class extend `ChangeNotifier` merely to update UI. Do not make a state class read shared preferences or secure storage directly.

## Storage Versus Manager

Storage performs persistence operations. A manager coordinates the process around those operations.

```text
ThemeManager
├── asks SettingsStorage to load the saved mode
├── updates ThemeState
├── applies the theme
└── asks SettingsStorage to save changes

SettingsStorage
├── reads the stored mode
├── writes the stored mode
└── removes the stored mode
```

Storage should not decide when the application changes theme, whether the user may change it, or how UI reacts. It only persists and retrieves the value.

## Storage Versus Cache

Persistent storage and cache are not automatically the same thing.

| Persistent storage | Cache |
| --- | --- |
| Intended to survive restarts | May be safely discarded |
| Represents saved application or user data | Represents a performance optimization |
| Requires deliberate migration and compatibility | Usually supports expiration and invalidation |
| Missing data may affect application behavior | Missing data should trigger recomputation or refetching |

A cache may use a storage adapter internally, but cached data must remain disposable. Do not call important user data a cache if losing it would be destructive.

## Shared Preferences Storage

Shared preferences are appropriate for small, non-sensitive primitive values such as booleans, strings, integers, and simple lists.

```dart
class SharedPreferencesStorage {
  SharedPreferencesStorage({
    required SharedPreferences preferences,
  }) : _preferences = preferences;

  final SharedPreferences _preferences;

  Future<void> writeString(String key, String value) async {
    final saved = await _preferences.setString(key, value);

    if (!saved) {
      throw StorageWriteFailure(key: key);
    }
  }

  String? readString(String key) {
    return _preferences.getString(key);
  }

  Future<void> remove(String key) async {
    final removed = await _preferences.remove(key);

    if (!removed) {
      throw StorageRemoveFailure(key: key);
    }
  }
}
```

Do not use shared preferences for:

- passwords;
- access or refresh tokens;
- private encryption keys;
- payment information;
- large documents or binary files;
- large structured datasets;
- data requiring relational queries or transactions.

## Secure Storage

Use secure platform-backed storage for secrets and credentials.

```dart
class SecureStorage {
  SecureStorage({
    required FlutterSecureStorage storage,
  }) : _storage = storage;

  final FlutterSecureStorage _storage;

  Future<void> writeToken(String token) {
    return _storage.write(
      key: _accessTokenKey,
      value: token,
    );
  }

  Future<String?> readToken() {
    return _storage.read(key: _accessTokenKey);
  }

  Future<void> removeToken() {
    return _storage.delete(key: _accessTokenKey);
  }

  static const String _accessTokenKey = 'access_token';
}
```

Keep storage keys private when they are implementation details of one class. Do not expose tokens or secrets through logs, exception messages, analytics, or debug output.

Secure storage reduces risk but does not make every stored value safe automatically. Store only what the application genuinely needs and remove sensitive values when the session ends.

## Typed Storage APIs

Prefer intention-revealing typed methods at the layer consumed by managers or controllers.

```dart
class SettingsStorage {
  SettingsStorage({
    required SharedPreferencesStorage preferencesStorage,
  }) : _preferencesStorage = preferencesStorage;

  final SharedPreferencesStorage _preferencesStorage;

  ThemeMode? readThemeMode() {
    final value = _preferencesStorage.readString(_themeModeKey);
    if (value == null) return null;

    return ThemeMode.values.where((mode) => mode.name == value).firstOrNull;
  }

  Future<void> writeThemeMode(ThemeMode mode) {
    return _preferencesStorage.writeString(_themeModeKey, mode.name);
  }

  static const String _themeModeKey = 'theme_mode';
}
```

Typed storage methods centralize keys, serialization, validation, and compatibility. Avoid scattering raw storage keys and decoding logic throughout controllers and managers.

If `firstOrNull` is not available in the project, use an explicit safe lookup rather than adding a dependency solely for this example.

## Keys and Ownership

Storage keys must have one clear owner.

Good:

```dart
class SettingsStorage {
  static const String _themeModeKey = 'theme_mode';
}
```

Avoid repeating raw keys throughout the application:

```dart
preferences.getString('theme_mode');
preferences.setString('theme_mode', value);
preferences.remove('theme_mode');
```

Keep private keys inside the storage class that owns them. Share a key definition only when several storage adapters genuinely need the same persisted identifier.

Changing a key can make existing data unreachable. Treat key changes as storage migrations, not simple renames.

## Serialization and Validation

Stored values must be validated before the application trusts them.

```dart
Project? readProject(String encoded) {
  try {
    final decoded = jsonDecode(encoded);
    if (decoded is! Map<String, Object?>) return null;

    return Project.fromJson(decoded);
  } on FormatException {
    return null;
  }
}
```

Storage code must safely handle:

- missing values;
- empty values;
- invalid types;
- malformed JSON;
- unsupported enum codes;
- corrupt database rows;
- old schema versions;
- partial writes;
- platform storage failures.

Do not return a fabricated valid-looking object when stored data is corrupt. Return a defined absence or failure so the owning layer can recover appropriately.

## Migrations and Compatibility

Persistent data may outlive many application versions. Storage changes must preserve compatibility or provide an explicit migration.

Migration may be required when:

- a storage key changes;
- a field is renamed or removed;
- an enum code changes;
- a JSON structure changes;
- a database table or column changes;
- encryption or encoding changes;
- stored data moves between persistence mechanisms.

Never assume deleting old user data is an acceptable migration unless data loss is explicitly intended and approved.

Migrations should be:

- versioned;
- deterministic;
- testable;
- safe to retry when possible;
- performed before consumers read the new representation;
- logged without exposing sensitive values.

## Initialization and Lifecycle

Some storage adapters require asynchronous initialization or cleanup.

```dart
class DatabaseStorage {
  Future<void> initialize() async {
    // Open the database and run migrations.
  }

  Future<void> dispose() async {
    // Close database connections and resources.
  }
}
```

The application bootstrap or owning manager must initialize storage before use and dispose owned resources when their scope ends.

Do not initialize storage packages repeatedly inside every read or write method when the underlying resource is designed to be reused.

## Error Handling

Storage classes should translate package-specific failures into consistent storage failures when doing so improves the public API.

```dart
sealed class StorageFailure implements Exception {
  const StorageFailure(this.message);

  final String message;
}

final class StorageReadFailure extends StorageFailure {
  const StorageReadFailure({required String key})
      : super('Unable to read the requested stored value.');
}
```

Do not include secret values in errors. Include only the safe context needed to diagnose the operation.

Storage classes must not display errors. They return `null` when absence is expected or throw/return a consistent failure when an operation genuinely fails. The owning manager or controller decides how the application responds.

## Clearing Data

Clear only the data owned by the storage concern.

Prefer:

```dart
Future<void> clearSession() async {
  await removeToken();
  await removeRefreshToken();
}
```

Use broad `clear()` operations carefully. Clearing an entire shared-preferences or secure-storage container may delete values owned by unrelated features.

Before adding a broad clear method, define exactly which data it removes and confirm that deletion is intentional.

## Dependency Rules

Dependencies should generally flow in this direction:

```text
screen/layout
      ↓
controller
      ↓
manager or service
      ↓
storage
      ↓
persistence package / platform
```

Allowed:

- application bootstrap creates and initializes storage adapters;
- managers and services receive storage through dependency injection;
- controllers use storage through an owning manager or service;
- storage classes depend on persistence packages and plain models needed for serialization;
- one typed storage class wraps a lower-level storage adapter;
- storage uses focused utilities for safe parsing or encoding.

Not allowed:

- storage classes import screens, layouts, components, or controllers;
- storage classes display UI or navigate;
- components access shared preferences, secure storage, files, or databases directly;
- state classes read or write storage directly;
- storage calls APIs or performs remote synchronization;
- storage contains feature workflow decisions;
- storage keys and decoding logic are scattered throughout UI and controllers;
- circular dependencies exist between storage, managers, services, and state.

Storage classes should remain independent of Flutter UI types such as `Widget`, `BuildContext`, colors, padding, and text styles.

## Testing Requirements

Storage tests should cover:

- successful reads and writes;
- missing values;
- removal and clearing;
- invalid and corrupt stored data;
- wrong stored types;
- serialization round trips;
- stable enum codes;
- schema and key migrations;
- package or platform failures;
- secure-value deletion during sign-out;
- behavior across application versions;
- ownership boundaries for broad clear operations.

Use in-memory, temporary, or fake adapters for tests when possible. Tests must not depend on a developer's real preferences, secure storage, database, or personal files.

## Agent Requirements

When creating or modifying code, all coding agents must:

1. Keep `storages/` limited to Dart persistence classes.
2. Never place images, fonts, icons, JSON assets, animations, or documents in `storages/`.
3. Give each storage class one clear persistence responsibility and a matching filename.
4. Hide package-specific persistence details behind a controlled API.
5. Use secure storage for secrets and credentials.
6. Never store sensitive data in shared preferences or plain files.
7. Centralize storage keys, serialization, and validation in the owning storage class.
8. Handle missing, invalid, corrupt, and old stored values safely.
9. Treat key and schema changes as migrations.
10. Keep UI, navigation, state notification, API calls, and business workflows out of storage classes.
11. Inject storage into managers, services, or other approved application layers.
12. Initialize and dispose reusable storage resources correctly.
13. Avoid broad clear operations that delete unrelated data.
14. Keep secrets out of logs and exceptions.
15. Add or update focused persistence and migration tests.
16. Remove duplicated raw storage access after introducing a storage class.
17. Preserve existing stored data unless migration or deletion is explicitly required.

If responsibility is unclear, do not place the value in a general storage class by default. Determine which persistence mechanism and data concern owns it before adding code.

## Review Checklist

Before completing work, verify that:

- [ ] `storages/` contains Dart persistence code only.
- [ ] No asset file was placed in `storages/`.
- [ ] The storage class owns one clear persistence concern.
- [ ] The filename and class name follow the required convention.
- [ ] Package-specific details are hidden from consumers.
- [ ] Storage keys have one clear owner.
- [ ] Sensitive data uses secure storage.
- [ ] Secrets are absent from logs and errors.
- [ ] Missing, invalid, corrupt, and older values are handled safely.
- [ ] Serialization and deserialization are consistent.
- [ ] Key and schema changes include safe migrations.
- [ ] UI, state notification, APIs, and business workflows remain outside storage.
- [ ] Storage resources are initialized and disposed correctly.
- [ ] Clear operations remove only intentionally owned data.
- [ ] Focused storage and migration tests exist.
- [ ] Imports are valid and no circular dependency was introduced.
