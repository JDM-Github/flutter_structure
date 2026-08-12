# Utilities Structure

This directory contains small, reusable, stateless operations used throughout the application.

A utility receives input, performs one focused operation, and returns a result. Utilities reduce duplicated transformations and checks without owning application state, resources, dependencies, or workflows.

## Directory Structure

```text
utilities/
├── collection.utility.dart
├── date.utility.dart
├── number.utility.dart
├── path.utility.dart
├── string.utility.dart
├── validation.utility.dart
└── other focused utilities/
```

Keep the folder flat while the number of utilities remains manageable. Create subfolders only when one utility concern grows into several closely related files.

## Core Rules

1. Each utility handles one clear type of operation or data concern.
2. Utility methods should be stateless and side-effect free whenever possible.
3. A utility receives everything it needs through method arguments.
4. A utility returns a value instead of modifying hidden application state.
5. Utility classes must not require initialization or disposal.
6. Utility classes must not own services, managers, controllers, streams, subscriptions, or mutable resources.
7. Do not create a utility for logic used only once unless extracting it materially improves clarity or the operation is expected to be reused.
8. Do not duplicate functionality already provided clearly by Dart, Flutter, or an existing project utility.
9. Keep business workflows and feature-specific decisions out of utilities.
10. Avoid catch-all utility files such as `common.utility.dart` or `helper.utility.dart`.

## Naming Convention

Use lowercase `snake_case` filenames:

```text
<concern>.utility.dart
```

Examples:

```text
string.utility.dart
date.utility.dart
number.utility.dart
collection.utility.dart
validation.utility.dart
path.utility.dart
```

Class names should match their concern:

```dart
abstract final class StringUtility {
  // ...
}

abstract final class DateUtility {
  // ...
}

abstract final class ValidationUtility {
  // ...
}
```

Use singular `Utility`, not `Utilities`, to match the filename convention.

Avoid vague names:

```text
utility.dart
utils.dart
helper.dart
common.utility.dart
general.utility.dart
misc.utility.dart
app.utility.dart
```

Method names should clearly describe the operation:

```dart
StringUtility.capitalizeWords(value)
DateUtility.isSameDay(first, second)
NumberUtility.clampPercentage(value)
ValidationUtility.isValidEmail(value)
```

## What Belongs in a Utility?

A method belongs in a utility when it performs a focused, reusable operation using only the supplied inputs.

Good utility responsibilities include:

- formatting and normalizing strings;
- comparing or transforming dates supplied by the caller;
- clamping, rounding, or formatting numbers;
- generic collection operations;
- generic validation and pattern checks;
- path or filename normalization;
- safe parsing;
- small deterministic conversions;
- reusable calculations with no application state;
- sanitizing a value before display or processing.

Examples:

| Utility | Responsibility |
| --- | --- |
| `StringUtility` | Normalizes, truncates, capitalizes, or sanitizes strings |
| `DateUtility` | Compares and transforms caller-supplied dates |
| `NumberUtility` | Formats, rounds, clamps, and safely parses numbers |
| `CollectionUtility` | Performs generic collection transformations |
| `ValidationUtility` | Performs generic, context-independent validation checks |
| `PathUtility` | Normalizes and inspects path or filename values |

## What Does Not Belong in a Utility?

Do not place code in a utility when it owns or coordinates an application concern.

Utilities must not:

- hold mutable application state;
- call APIs or databases;
- read or write persistent storage;
- manage a cache;
- manage logs;
- manage configuration;
- change the application theme;
- open files, sockets, streams, or subscriptions;
- start timers or background workers;
- depend on a screen or layout controller;
- display dialogs, snackbars, toasts, or other UI;
- use `BuildContext` to find application dependencies;
- coordinate a multi-step business workflow;
- decide feature-specific outcomes;
- require initialization or cleanup.

Incorrect:

```dart
abstract final class ApiUtility {
  static Future<List<Project>> loadProjects() async {
    // Performs network communication.
  }
}
```

Incorrect:

```dart
abstract final class CacheUtility {
  static final Map<String, Object?> _cache = {};

  static void write(String key, Object? value) {
    _cache[key] = value;
  }
}
```

These classes own reusable processes or state and should not be utilities.

## Utility Versus Manager

A utility performs a focused operation. A manager owns and coordinates a reusable concern over time.

| Utility | Manager |
| --- | --- |
| Stateless | May own state |
| No lifecycle | May initialize and dispose resources |
| No hidden dependencies | May coordinate injected dependencies |
| One input-to-output operation | Manages a subsystem or ongoing process |
| Normally static methods | Normally an injected instance |
| No side effects when practical | May intentionally perform controlled side effects |

Examples:

```dart
final normalized = StringUtility.normalizeWhitespace(message);
await logManager.info(normalized);
```

`StringUtility` transforms the string. `LogManager` owns the process of formatting, filtering, storing, and routing logs.

If a utility begins holding state, owning dependencies, coordinating multiple operations, or requiring cleanup, it should be moved to the appropriate manager or application layer.

## Utility Versus Controller

A utility contains generic reusable operations. A controller owns the state, computation, and actions of one screen or layout.

```dart
class HomeScreenController {
  double calculateProgress(Project project) {
    return NumberUtility.safeRatio(
      project.completedTasks,
      project.totalTasks,
    );
  }
}
```

`NumberUtility.safeRatio` handles a generic numeric calculation. The controller decides why that calculation is needed and how the result affects the Home screen.

Do not move an entire screen process into a utility merely to reduce the size of a controller.

Incorrect:

```dart
abstract final class HomeUtility {
  static Future<void> loadFilterAndOpenProjects() async {
    // Feature-specific workflow.
  }
}
```

Feature-specific workflows remain in controllers or services.

## Static Utility Classes

Use an `abstract final` class with static methods when following this project structure:

```dart
abstract final class StringUtility {
  static String normalizeWhitespace(String value) {
    return value.trim().replaceAll(RegExp(r'\s+'), ' ');
  }

  static String truncate(
    String value, {
    required int maximumLength,
    String suffix = '...',
  }) {
    if (value.length <= maximumLength) return value;
    if (maximumLength <= suffix.length) {
      return value.substring(0, maximumLength);
    }

    return '${value.substring(0, maximumLength - suffix.length)}$suffix';
  }
}
```

This prevents instances from being created:

```dart
// Avoid unnecessary utility instances.
final utility = StringUtility();
```

Utility classes should not contain mutable static fields. Static methods are acceptable because the operations are stateless; global mutable state is not.

## String Utility Example

```dart
abstract final class StringUtility {
  static bool isBlank(String? value) {
    return value == null || value.trim().isEmpty;
  }

  static String capitalizeWords(String value) {
    return value
        .trim()
        .split(RegExp(r'\s+'))
        .where((word) => word.isNotEmpty)
        .map(
          (word) => '${word[0].toUpperCase()}${word.substring(1).toLowerCase()}',
        )
        .join(' ');
  }

  static String maskEmail(String value) {
    final separatorIndex = value.indexOf('@');
    if (separatorIndex <= 1) return value;

    final name = value.substring(0, separatorIndex);
    final domain = value.substring(separatorIndex);
    final visiblePrefix = name.substring(0, 1);
    final mask = List.filled(name.length - 1, '*').join();

    return '$visiblePrefix$mask$domain';
  }
}
```

Usage:

```dart
final displayName = StringUtility.capitalizeWords(rawName);
final maskedEmail = StringUtility.maskEmail(email);
```

Each method receives input, performs one focused transformation, and returns a result.

## Date Utility Example

Date utilities should receive the relevant date or current time through arguments. Avoid hidden calls to `DateTime.now()` when deterministic behavior matters.

```dart
abstract final class DateUtility {
  static bool isSameDay(DateTime first, DateTime second) {
    return first.year == second.year &&
        first.month == second.month &&
        first.day == second.day;
  }

  static bool isExpired({
    required DateTime expiration,
    required DateTime currentTime,
  }) {
    return !expiration.isAfter(currentTime);
  }
}
```

Usage:

```dart
final expired = DateUtility.isExpired(
  expiration: session.expiresAt,
  currentTime: clock.now(),
);
```

Passing the current time makes the utility predictable and easy to test.

## Validation Utility Example

Keep validation utilities generic and context-independent.

```dart
abstract final class ValidationUtility {
  static bool isValidEmail(String value) {
    final normalized = value.trim();
    final pattern = RegExp(r'^[^\s@]+@[^\s@]+\.[^\s@]+$');

    return pattern.hasMatch(normalized);
  }

  static bool hasMinimumLength(
    String value, {
    required int minimumLength,
  }) {
    return value.length >= minimumLength;
  }
}
```

The utility answers a generic question. The controller decides what the result means for a specific form:

```dart
if (!ValidationUtility.isValidEmail(email)) {
  emailError = LoginConstant.invalidEmailMessage;
  notifyListeners();
}
```

Do not place full form-submission workflows, controller state mutation, or API validation requests inside `ValidationUtility`.

## Purity and Side Effects

Prefer utilities that are deterministic:

```text
same input -> same output
```

Good:

```dart
static double percentage(int completed, int total) {
  if (total == 0) return 0;
  return completed / total;
}
```

Avoid hidden dependencies:

```dart
// Avoid: reads hidden global state.
static String currentUserName() {
  return globalSession.user.name;
}
```

Avoid side effects:

```dart
// Avoid: performs storage and logging.
static Future<void> normalizeAndSaveName(String value) async {
  await preferences.saveName(normalizeWhitespace(value));
  await logManager.info('Name saved');
}
```

Separate the focused transformation from the managed process:

```dart
final normalized = StringUtility.normalizeWhitespace(value);
await preferencesManager.saveName(normalized);
await logManager.info('Name saved');
```

## Reuse Rule

Before creating a utility method:

1. Check whether Dart or Flutter already provides a clear equivalent.
2. Check whether the project already contains the same operation.
3. Confirm that the operation is generic and reusable.
4. Add it to the utility matching its concern.
5. Create a new utility file only when no existing concern fits cleanly.

Do not create aliases that merely rename a clear standard-library method without adding safety or meaning.

Avoid:

```dart
static String lower(String value) => value.toLowerCase();
```

Useful wrappers may be appropriate when they add consistent normalization, null handling, validation, or project-wide semantics.

## Error Handling

Utility methods must define predictable behavior for invalid input.

Depending on the operation, a utility may:

- return `null` for a failed safe parse;
- return a boolean for validation;
- return an empty result when that behavior is unambiguous;
- throw `ArgumentError` for programmer misuse;
- require callers to provide valid values through non-null types.

Do not silently return misleading values that hide an error.

Example:

```dart
static int? tryParseInt(String value) {
  return int.tryParse(value.trim());
}
```

Document non-obvious fallback or failure behavior in the method name or Dart documentation.

## Dependency Rules

Dependencies should generally flow in this direction:

```text
controllers/managers/components -> utilities
```

Allowed:

- controllers use utilities for generic calculations and transformations;
- managers use utilities for focused stateless operations;
- services use utilities for parsing and normalization;
- UI code uses utilities for simple presentation-only transformations when appropriate;
- one utility uses another focused utility when the dependency remains clear and acyclic.

Not allowed:

- utilities import controllers, managers, screens, layouts, or components;
- utilities locate dependencies through global state or `BuildContext`;
- utilities call APIs, databases, storage, or managers;
- utilities hold mutable shared state;
- utilities return Flutter widgets;
- utilities display UI;
- utilities coordinate feature-specific workflows;
- circular dependencies exist between utility files.

Avoid depending on Flutter UI libraries unless the utility's concern genuinely requires a Flutter value type. Prefer plain Dart utilities when possible so they remain broadly reusable and easy to test.

## Testing Requirements

Utilities should be easy to test without application setup, dependency injection, network access, storage, or rendered UI.

Tests should cover:

- normal input;
- empty input;
- null input when accepted;
- boundary values;
- invalid input;
- Unicode and whitespace behavior for strings;
- zero and negative values for numeric operations;
- time-zone and date boundaries for date operations;
- documented fallback or exception behavior;
- deterministic results for repeated identical inputs.

Each public utility method should have focused tests when its behavior is not trivial.

## Agent Requirements

When creating or modifying code, all coding agents must:

1. Confirm that the operation is focused, generic, and reusable.
2. Check Dart, Flutter, and existing project utilities before creating a new method.
3. Place the method in the utility matching its concern.
4. Use an `abstract final` utility class with static methods for this project structure.
5. Pass every required value through method arguments.
6. Keep utility methods stateless and side-effect free whenever possible.
7. Keep application state, dependencies, resources, and lifecycle logic out of utilities.
8. Keep feature-specific workflows and business decisions in their proper layers.
9. Avoid vague utility names and miscellaneous helper files.
10. Define predictable behavior for invalid and boundary input.
11. Avoid mutable static fields and hidden global dependencies.
12. Keep utility dependency direction acyclic.
13. Add or update focused tests for non-trivial behavior.
14. Remove duplicated implementations after introducing a utility.
15. Preserve existing behavior unless a behavior change is explicitly requested.

If an operation starts managing state, resources, dependencies, or a multi-step process, do not force it into a utility. Move it to the appropriate manager, controller, or service.

## Review Checklist

Before completing work, verify that:

- [ ] The utility has one clear concern.
- [ ] The filename and class name follow the required convention.
- [ ] Every method is focused and reusable.
- [ ] Required values are provided through arguments.
- [ ] No mutable application state is stored.
- [ ] No API, database, storage, logging, or UI side effect occurs.
- [ ] No initialization or disposal is required.
- [ ] No manager or controller responsibility was moved into the utility.
- [ ] Existing Dart, Flutter, or project functionality was not duplicated unnecessarily.
- [ ] Invalid and boundary input behavior is predictable.
- [ ] Methods do not rely on hidden current time or global state.
- [ ] No vague catch-all utility file was introduced.
- [ ] Non-trivial methods have focused tests.
- [ ] Duplicate implementations were removed.
- [ ] Imports are valid and no circular dependency was introduced.
