# Constants Structure

This directory contains meaningful fixed values used by screens, layouts, and the application as a whole.

Constants remove important fixed content from UI files, prevent repeated literals, and give each value a clear owner. Do not move every literal into this directory. A constant must represent something meaningful, not merely a number or string that appears in code.

## Directory Structure

```text
constants/
├── screens/
│   ├── home.screen.constant.dart
│   ├── login.screen.constant.dart
│   └── other screen constants/
├── layouts/
│   ├── shell.layout.constant.dart
│   └── other layout constants/
└── global.constant.dart
```

Only create a constants file when the owner has meaningful fixed values to store. Do not create empty constants classes for every screen or layout.

## Core Rules

1. Store a constant under the screen, layout, or global scope that owns it.
2. Use `static const` whenever Dart allows it.
3. Give every constant a descriptive semantic name.
4. Extract meaningful fixed content, not arbitrary implementation details.
5. Do not place mutable values, runtime state, calculations, or fetched data in constants.
6. Do not use `global.constant.dart` merely to make a value easy to import.
7. Screens and layouts may pass constant values to components through arguments.

## Naming Convention

Use lowercase `snake_case` filenames.

```text
<owner_name>.<owner_type>.constant.dart
```

Examples:

```text
constants/screens/home.screen.constant.dart
constants/screens/login.screen.constant.dart
constants/layouts/shell.layout.constant.dart
constants/global.constant.dart
```

Class names should match their owner:

```dart
abstract final class HomeConstant {
  // ...
}

abstract final class LoginConstant {
  // ...
}

abstract final class ShellConstant {
  // ...
}

abstract final class GlobalConstant {
  // ...
}
```

Use singular `Constant`, not `Constants`, to match the filename convention.

Avoid vague names such as:

```text
constant.dart
common.constant.dart
values.dart
strings.dart
misc.constant.dart
```

## Ownership

| Location | Use it for | Example |
| --- | --- | --- |
| `constants/screens/` | Fixed values owned by one screen | Login terms text |
| `constants/layouts/` | Fixed values owned by one layout | Shell navigation labels |
| `global.constant.dart` | Fixed values genuinely used application-wide | Application version |

Keep a value at the narrowest correct scope.

- Used only by the Login screen: `LoginConstant`
- Used only by the Shell layout: `ShellConstant`
- Used throughout unrelated parts of the application: `GlobalConstant`

Do not place a Login-only value in `GlobalConstant` just because another file may import it later.

## What Is Worthy of a Constant?

A value is worthy of a constant when it has meaning beyond its literal representation.

Good candidates include:

- screen and layout titles;
- section headings and descriptive labels;
- button and action labels;
- long informational text;
- terms and conditions text;
- privacy notices and disclaimers;
- empty-state and fixed error messages;
- fixed URLs and route identifiers;
- meaningful limits or fixed configuration values;
- application-wide metadata that is intentionally maintained in code;
- repeated fixed values whose meaning should remain consistent.

Example:

```dart
abstract final class LoginConstant {
  static const String title = 'Welcome Back';
  static const String signInLabel = 'Sign In';
  static const String termsTitle = 'Terms and Conditions';
  static const String termsText = '''
By continuing, you agree to the Terms and Conditions and acknowledge the
Privacy Policy.
''';
}
```

Usage:

```dart
TermsCard(
  title: LoginConstant.termsTitle,
  content: LoginConstant.termsText,
)
```

The Terms card remains pure UI. The meaningful fixed content is owned by the Login screen's constants file and passed into the component.

## What Is Not Worthy of a Constant?

Do not extract arbitrary UI literals simply because they can be declared as constants.

Incorrect:

```dart
abstract final class HomeConstant {
  static const double padding = 16;
  static const double gap = 8;
  static const double iconSize = 20;
}
```

For ordinary one-off UI measurements, keep the value where it is used:

```dart
const Padding(
  padding: EdgeInsets.all(16),
  child: HomeContent(),
)
```

The number `16` alone has no screen-specific meaning. Moving it to `HomeConstant.padding` adds indirection without improving clarity.

Other values that normally do not belong here:

- one-off padding, gaps, width, height, or icon size;
- colors, typography, shadows, and design tokens that belong to the theme or design system;
- animation values used only by one small widget;
- temporary local values;
- values calculated at runtime;
- controller state;
- API, database, or user-provided data;
- values loaded from environment or remote configuration;
- functions, callbacks, or services;
- entire widgets or `BuildContext`-dependent values.

## Semantic Naming

Name constants by meaning, not by value or implementation.

Good:

```dart
static const String termsText = '...';
static const String emptyProjectsMessage = 'No projects available';
static const int maximumLoginAttempts = 5;
```

Avoid:

```dart
static const String text1 = '...';
static const String message = 'No projects available';
static const int five = 5;
```

The name should explain why the value exists without requiring an agent to inspect every usage.

## Screen Constants

Screen constants contain fixed values owned by one screen.

For example:

```text
screens/login.screen.dart
constants/screens/login.screen.constant.dart
```

```dart
abstract final class LoginConstant {
  static const String title = 'Sign In';
  static const String emailLabel = 'Email Address';
  static const String passwordLabel = 'Password';
  static const String termsTitle = 'Terms and Conditions';
  static const String termsText = '''
By continuing, you agree to the Terms and Conditions.
''';
}
```

The matching screen uses these values and passes them to its components:

```dart
LoginTermsCard(
  title: LoginConstant.termsTitle,
  content: LoginConstant.termsText,
)
```

Components should receive these values through constructor arguments. A reusable or screen-owned component should not need to import `LoginConstant` directly.

## Layout Constants

Layout constants contain fixed values owned by one layout.

For example:

```text
layouts/shell.layout.dart
constants/layouts/shell.layout.constant.dart
```

```dart
abstract final class ShellConstant {
  static const String homeLabel = 'Home';
  static const String scheduleLabel = 'Schedule';
  static const String settingsLabel = 'Settings';
  static const String signOutLabel = 'Sign Out';
}
```

Use a layout constant only for values owned by that layout. A label used by one screen inside the layout still belongs to the screen, not automatically to the layout.

## Global Constants

`global.constant.dart` contains fixed values that are genuinely application-wide and not owned by one screen or layout.

```dart
abstract final class GlobalConstant {
  static const String applicationName = 'Project Estimator';
  static const String applicationVersion = '1.0.0';
}
```

Use global constants sparingly. Before adding a value, verify that unrelated screens, layouts, or application services genuinely share the same value.

Do not use `GlobalConstant` for:

- a value used only by one screen;
- a value used only by one layout;
- arbitrary UI measurements;
- feature-specific text;
- mutable or runtime configuration;
- a collection of unrelated values added only for convenience.

If the application version comes from build metadata or a package at runtime, it is runtime data rather than a compile-time constant and should be handled by the appropriate application service or configuration layer. Store it in `GlobalConstant` only when the project intentionally maintains it as a fixed code value.

## Passing Constants to Components

The owning screen or layout imports its constants file and passes values down to components.

```dart
class LoginScreen extends StatelessWidget {
  const LoginScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return LoginTermsCard(
      title: LoginConstant.termsTitle,
      content: LoginConstant.termsText,
    );
  }
}
```

The component accepts plain values:

```dart
class LoginTermsCard extends StatelessWidget {
  const LoginTermsCard({
    super.key,
    required this.title,
    required this.content,
  });

  final String title;
  final String content;

  @override
  Widget build(BuildContext context) {
    return AppCard(
      child: Column(
        children: [
          Text(title),
          Text(content),
        ],
      ),
    );
  }
}
```

This keeps the component reusable and prevents it from depending directly on one screen's constants.

## Dependency Rules

Allowed:

- a screen imports its matching screen constants;
- a layout imports its matching layout constants;
- screens and layouts import `global.constant.dart` when they need a truly global value;
- a screen or layout passes constant values into components;
- one constant may reference another compile-time constant when ownership remains clear.

Not allowed:

- a shared component imports a screen- or layout-specific constants file;
- a screen-owned component directly imports constants instead of receiving values from its screen;
- constants import controllers, services, screens, layouts, or components;
- constants perform calculations with runtime data;
- constants read storage, environment values, APIs, or databases;
- constants hold mutable collections or mutable objects;
- unrelated owner-specific values are placed in `GlobalConstant`.

Constants should remain dependency-light and must not create circular imports.

## Agent Requirements

When creating or modifying code, all coding agents must:

1. Determine whether the value is meaningful enough to become a constant.
2. Keep arbitrary one-off UI measurements in the UI unless they are part of an established design-token system.
3. Store screen-owned values in the matching screen constant file.
4. Store layout-owned values in the matching layout constant file.
5. Use `global.constant.dart` only for genuinely application-wide values.
6. Use `static const` whenever Dart allows it.
7. Give constants descriptive semantic names.
8. Pass constant values from screens and layouts into components through arguments.
9. Keep components independent of screen- and layout-specific constants.
10. Keep runtime state, computation, processing, and mutable values out of constants.
11. Avoid duplicating an existing constant with a different name.
12. Remove obsolete hard-coded literals and imports after extracting a constant.

If a value's ownership is unclear, keep it with the narrowest screen or layout currently using it. Do not promote it to `GlobalConstant` without a genuine application-wide use case.

## Review Checklist

Before completing work, verify that:

- [ ] Each constant is meaningful and not merely an extracted literal.
- [ ] Each constant is stored under the correct owner.
- [ ] Screen and layout filenames follow the required convention.
- [ ] Constants use `static const` whenever possible.
- [ ] Constant names describe their purpose.
- [ ] Long fixed content such as terms text is removed from UI files.
- [ ] One-off padding and similar UI measurements were not extracted unnecessarily.
- [ ] Components receive owner-specific constant values through arguments.
- [ ] `GlobalConstant` contains only truly application-wide values.
- [ ] No runtime state, mutable data, service call, or computation exists in a constants file.
- [ ] No duplicate constant already exists.
- [ ] Imports are valid and no circular dependency was introduced.
