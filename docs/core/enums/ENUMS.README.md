# Enums Structure

This directory contains meaningful finite sets of values used by screens, layouts, and the application as a whole.

Enums replace unclear strings, numbers, and combinations of booleans with named, type-safe choices. Do not create an enum merely because several values exist. An enum should represent a real concept with a closed set of valid options.

## Directory Structure

```text
enums/
├── screens/
│   ├── home.screen.enum.dart
│   ├── login.screen.enum.dart
│   └── other screen enums/
├── layouts/
│   ├── shell.layout.enum.dart
│   └── other layout enums/
└── global.enum.dart
```

Only create an enum file when the owner has at least one meaningful finite choice or state to represent. Do not create empty enum files for every screen or layout.

## Core Rules

1. Store an enum under the screen, layout, or global scope that owns it.
2. Use an enum only for a meaningful, closed set of valid values.
3. Give the enum type and every value descriptive semantic names.
4. Keep the enum focused on one concept.
5. Prefer an enum over strings, integers, or multiple booleans when they represent mutually exclusive choices.
6. Do not use an enum for open-ended, runtime-generated, or user-created values.
7. Do not place an enum in `global.enum.dart` merely to make it easy to import.
8. Screens and layouts may pass enum values to components through arguments.

## Naming Convention

Use lowercase `snake_case` filenames.

```text
<owner_name>.<owner_type>.enum.dart
```

Examples:

```text
enums/screens/home.screen.enum.dart
enums/screens/login.screen.enum.dart
enums/layouts/shell.layout.enum.dart
enums/global.enum.dart
```

The enum type should describe the actual concept, not the file or folder:

```dart
enum HomeViewMode {
  grid,
  list,
}

enum LoginStep {
  credentials,
  verification,
  completed,
}

enum ShellNavigationState {
  expanded,
  collapsed,
}
```

Avoid vague names:

```dart
enum HomeEnum { ... }
enum AppType { ... }
enum Status { ... }
enum Option { ... }
enum Mode { ... }
```

Prefer names that explain the subject:

```dart
enum ProjectStatus { ... }
enum ScheduleViewMode { ... }
enum AuthenticationStatus { ... }
```

Enum values use lower camel case:

```dart
enum ProjectStatus {
  notStarted,
  inProgress,
  completed,
  cancelled,
}
```

## Ownership

| Location | Use it for | Example |
| --- | --- | --- |
| `enums/screens/` | Finite choices or states owned by one screen | Home grid/list view mode |
| `enums/layouts/` | Finite choices or states owned by one layout | Shell navigation state |
| `global.enum.dart` | Enums genuinely shared across unrelated parts of the application | Application environment |

Keep an enum at the narrowest correct scope.

- Used only by the Home screen: `home.screen.enum.dart`
- Used only by the Shell layout: `shell.layout.enum.dart`
- Used throughout unrelated parts of the application: `global.enum.dart`

Do not place a Login-only enum in `global.enum.dart` because it might be reused someday. Promote it only when a genuine application-wide use case exists.

## What Is Worthy of an Enum?

An enum is worthy when the application must choose exactly one value from a known and finite set.

Good candidates include:

- statuses;
- modes;
- steps in a fixed flow;
- sorting directions;
- fixed filter types;
- fixed tabs or views;
- permission levels defined by the application;
- navigation states;
- finite action types;
- application environments;
- mutually exclusive UI states with real semantic meaning.

Example:

```dart
enum ScheduleViewMode {
  month,
  week,
  gantt,
}
```

Usage:

```dart
ScheduleViewSelector(
  selectedMode: controller.selectedViewMode,
  onModeChanged: controller.changeViewMode,
)
```

The enum clearly defines every valid schedule view and prevents unsupported string values.

## What Is Not Worthy of an Enum?

Do not create an enum for values that do not represent a meaningful closed set.

Usually incorrect:

```dart
enum HomePadding {
  sixteen,
}

enum CardColor {
  blue,
  gray,
}
```

The padding value is an arbitrary UI measurement. The colors are presentation configuration unless they represent a real semantic variant in an established component system.

Other values that normally do not belong in enums:

- one-off padding, gaps, sizes, or numeric measurements;
- arbitrary colors, fonts, icons, and styling values;
- text labels and long content;
- IDs loaded from an API or database;
- user-created categories or tags;
- dates, names, search queries, and free-form input;
- values that can grow dynamically at runtime;
- functions, callbacks, or services;
- a single value with no alternative;
- combinations that are not mutually exclusive.

## Enum Versus Boolean

Use a boolean when the concept is truly binary and the name remains clear:

```dart
final bool isLoading;
final bool isEnabled;
```

Use an enum when there are multiple mutually exclusive states or when a boolean pair can create invalid combinations.

Avoid:

```dart
bool isGridView;
bool isListView;
bool isGanttView;
```

This permits impossible states such as every value being `true` or every value being `false`.

Use:

```dart
ScheduleViewMode selectedViewMode;
```

An enum guarantees that exactly one valid mode is selected.

Do not replace every boolean with an enum. `isLoading` is clearer than an enum containing only `loading` and `notLoading` unless the process has additional meaningful states such as `idle`, `loading`, `success`, and `failure`.

## Screen Enums

Screen enums contain finite choices or states owned by one screen.

For example:

```text
screens/home.screen.dart
enums/screens/home.screen.enum.dart
```

```dart
enum HomeViewMode {
  grid,
  list,
}

enum HomeProjectFilter {
  all,
  active,
  completed,
}
```

The matching screen or controller may use these enum types:

```dart
HomeViewSelector(
  selectedMode: controller.selectedViewMode,
  onModeChanged: controller.changeViewMode,
)
```

Components receive enum values and callbacks through constructor arguments. A reusable or screen-owned component should not locate screen state by itself.

## Layout Enums

Layout enums contain finite choices or states owned by one layout.

For example:

```text
layouts/shell.layout.dart
enums/layouts/shell.layout.enum.dart
```

```dart
enum ShellNavigationState {
  expanded,
  collapsed,
}
```

Use a layout enum only when the concept belongs to the layout. A screen-specific mode does not become a layout enum merely because the screen is rendered inside that layout.

## Global Enums

`global.enum.dart` contains meaningful finite sets used across unrelated areas of the application.

```dart
enum ApplicationEnvironment {
  development,
  staging,
  production,
}
```

Use global enums sparingly. Before placing an enum here, verify that its meaning is truly application-wide and not owned by one feature, screen, or layout.

Do not use `global.enum.dart` for:

- an enum used by only one screen;
- an enum used by only one layout;
- feature-specific workflow states;
- arbitrary UI variants;
- unrelated enums grouped together only for convenience.

If the application develops many domain-wide enums, they may later belong in the relevant domain or model layer instead of one increasingly large `global.enum.dart` file.

## Passing Enums to Components

The owning screen or layout passes the selected enum value and change callback to its components.

```dart
HomeViewSelector(
  selectedMode: _controller.selectedViewMode,
  onModeChanged: _controller.changeViewMode,
)
```

The component accepts the enum and callback:

```dart
class HomeViewSelector extends StatelessWidget {
  const HomeViewSelector({
    super.key,
    required this.selectedMode,
    required this.onModeChanged,
  });

  final HomeViewMode selectedMode;
  final ValueChanged<HomeViewMode> onModeChanged;

  // ...
}
```

The component renders the supplied value and forwards user selection. Processing and state changes remain outside the component.

## Serialization

Do not depend on an enum's index for persistent storage, APIs, or databases:

```dart
// Avoid: changing enum order breaks stored values.
await storage.saveInt(status.index);
```

Use stable string codes when an enum crosses a storage or network boundary:

```dart
enum ProjectStatus {
  notStarted('not_started'),
  inProgress('in_progress'),
  completed('completed');

  const ProjectStatus(this.code);

  final String code;
}
```

Parsing external values must handle unknown or unsupported input safely. Do not assume an API will always return a valid enum value.

## Dependency Rules

Allowed:

- a screen imports its matching screen enum file;
- a layout imports its matching layout enum file;
- a matching controller imports the enums required for its state and actions;
- screens and layouts import `global.enum.dart` when they need a truly global enum;
- a screen or layout passes enum values and callbacks to components;
- shared components accept an enum when that enum is part of the shared component's public contract.

Not allowed:

- unrelated screen- or layout-specific enums are placed in `global.enum.dart`;
- enums import controllers, services, screens, layouts, or components;
- an enum performs API calls, storage access, or mutable state management;
- an enum stores `BuildContext`, widgets, controllers, or services;
- components create or modify controller state directly;
- enum indices are persisted as stable external identifiers;
- circular dependencies are introduced between enums and their consumers.

Enums should remain dependency-light and describe values, not coordinate application behavior.

## Agent Requirements

When creating or modifying code, all coding agents must:

1. Confirm that the concept has a meaningful, finite set of valid values.
2. Keep arbitrary UI measurements, styling values, and open-ended data out of enums.
3. Store screen-owned enums in the matching screen enum file.
4. Store layout-owned enums in the matching layout enum file.
5. Use `global.enum.dart` only for genuinely application-wide enums.
6. Name enum types after the actual concept, not the owner folder alone.
7. Give every enum value a clear semantic name.
8. Prefer one enum over multiple booleans when the options are mutually exclusive.
9. Pass enum values and callbacks into components through arguments.
10. Use stable codes instead of enum indices for storage or network serialization.
11. Handle unknown external values safely when parsing.
12. Avoid duplicating an existing enum with a different name.
13. Remove obsolete strings, integers, booleans, and imports after introducing an enum.

If an enum's ownership is unclear, keep it with the narrowest screen or layout currently using it. Do not promote it to `global.enum.dart` without a genuine application-wide use case.

## Review Checklist

Before completing work, verify that:

- [ ] The enum represents a real finite set of valid values.
- [ ] The enum is stored under the correct owner.
- [ ] Screen and layout filenames follow the required convention.
- [ ] The enum type clearly names the concept.
- [ ] Every enum value has a descriptive semantic name.
- [ ] Multiple mutually exclusive booleans were replaced where appropriate.
- [ ] Arbitrary UI measurements and styles were not converted into enums.
- [ ] Open-ended API, database, or user-created values were not treated as closed enums without validation.
- [ ] Components receive enum values and callbacks through arguments.
- [ ] `global.enum.dart` contains only truly application-wide enums.
- [ ] Stable codes, not enum indices, are used across persistence or network boundaries.
- [ ] Unknown external values are handled safely.
- [ ] No duplicate enum already exists.
- [ ] Imports are valid and no circular dependency was introduced.
