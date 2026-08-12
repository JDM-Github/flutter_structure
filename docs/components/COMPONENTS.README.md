# Components Structure

This directory contains UI components extracted from layouts and screens.

The purpose of this structure is to keep layout and screen files small, readable, and focused on composition. Do not place an entire interface in one large Dart file.

## Core Rules

1. Place a component as close as possible to the layout or screen that owns it.
2. Always check whether an existing shared component can produce the required UI before creating a new component.
3. If an existing shared component is only missing a small visual or behavioral option, update it with a reusable argument and use it instead of duplicating it.
4. Move a component to `shared/` when it is genuinely reusable by multiple layouts or screens.
5. Keep app-wide utility widgets that do not belong to a specific feature in `widgets/`.
6. A layout or screen file should primarily compose components and coordinate state. It should not contain large component implementations.
7. Do not create a new shared component for code that is used only once when no reusable abstraction already exists.
8. Components may depend on `shared/`, but shared components must never depend on a specific layout or screen.

## Directory Structure

```text
components/
├── layouts/
│   └── shell/
│       ├── cards/
│       ├── modals/
│       ├── sections/
│       └── other component groups as needed/
├── screens/
│   └── home/
│       ├── cards/
│       ├── modals/
│       ├── sections/
│       └── other component groups as needed/
├── shared/
│   ├── buttons/
│   ├── cards/
│   ├── forms/
│   ├── lists/
│   ├── modals/
│   ├── overlays/
│   ├── pickers/
│   └── tables/
└── widgets/
    ├── toast.widget.dart
    └── other app-wide utility widgets/
```

Only create folders that are actually needed. Empty placeholder folders are unnecessary.

## Component Ownership

Before creating or moving a component, determine who owns it.

| Location | Use it for | Example |
| --- | --- | --- |
| `layouts/<layout>/` | Components used only by one layout | Shell navigation, shell account menu |
| `screens/<screen>/` | Components used only by one screen | Home summary card, home filter section |
| `shared/` | Configurable UI building blocks used by multiple owners | Primary button, reusable data table |
| `widgets/` | Standalone, app-wide UI utilities not owned by a screen or layout | Toast presenter, global loading overlay |

### Decision Guide

Use the following order when deciding where a component belongs:

1. Search `components/shared/` for an existing component with the same purpose and behavior.
2. If an existing shared component already supports the requirement, use it directly.
3. If the difference is small and reusable, such as color, padding, border, radius, size, content, or callback behavior, add an optional argument to the shared component and use it.
4. If the component has genuinely unique structure, state, or feature-specific behavior and is used only by one screen, place it in `components/screens/<screen>/`.
5. If the component has genuinely unique structure, state, or layout-specific behavior and is used only by one layout, place it in `components/layouts/<layout>/`.
6. If a new component is needed by multiple screens or layouts and can be configured through constructor arguments, place it in `components/shared/`.
7. If it is an app-wide utility that is normally triggered rather than embedded as part of a feature's UI, place it in `components/widgets/`.

Do not move a component to `shared/` merely because it might be useful someday. Promote it only after a real reuse case exists or reuse is already required.

## Naming Convention

Use lowercase `snake_case` filenames.

```text
<descriptive_name>.<owner_type>.<component_type>.dart
```

- `descriptive_name` describes what the component is or does.
- `owner_type` is `screen`, `layout`, `shared`, or `widget`.
- `component_type` is singular, such as `card`, `modal`, `section`, `button`, or `form`.
- For files in `widgets/`, use `<descriptive_name>.widget.dart` because `widget` already describes the ownership category.

Examples:

```text
components/screens/home/cards/project_summary.screen.card.dart
components/screens/home/modals/create_project.screen.modal.dart
components/screens/home/sections/recent_activity.screen.section.dart

components/layouts/shell/cards/profile.layout.card.dart
components/layouts/shell/modals/account_menu.layout.modal.dart
components/layouts/shell/sections/navigation.layout.section.dart

components/shared/buttons/primary.shared.button.dart
components/shared/forms/search.shared.form.dart
components/shared/tables/data.shared.table.dart

components/widgets/toast.widget.dart
components/widgets/global_loading.widget.dart
```

Folder names are plural because they contain collections. The component type in a filename is singular because one file should normally expose one primary component.

Avoid vague filenames such as:

```text
card.dart
custom_widget.dart
helper.dart
home_component.dart
common.dart
```

## Layout Components

`components/layouts/` stores components owned by a specific layout file.

For example, if the project contains:

```text
layouts/shell.layout.dart
```

Create the matching component directory:

```text
components/layouts/shell/
```

Shell-specific cards, modals, sections, navigation, and other extracted components belong inside that directory.

```text
components/layouts/shell/
├── cards/
│   └── profile.layout.card.dart
├── modals/
│   └── account_menu.layout.modal.dart
└── sections/
    └── navigation.layout.section.dart
```

These components may be imported by `shell.layout.dart`. They must not be imported by unrelated screens or layouts. If another owner needs one of them, evaluate whether it should be promoted to `shared/`.

## Screen Components

`components/screens/` stores components owned by a specific screen file.

For example, if the project contains:

```text
screens/home.screen.dart
```

Create the matching component directory:

```text
components/screens/home/
```

```text
components/screens/home/
├── cards/
│   └── project_summary.screen.card.dart
├── modals/
│   └── create_project.screen.modal.dart
└── sections/
    └── recent_activity.screen.section.dart
```

If a card is rendered inside a section, the card still belongs in `cards/` and the section belongs in `sections/`. Organize components by what they are, not by which component renders them.

## Shared Components

`components/shared/` contains reusable UI building blocks. A shared component should:

- be useful to more than one screen or layout;
- accept the values and behavior it needs through constructor arguments or callbacks;
- remain independent of feature-specific state and business logic;
- avoid importing from `components/screens/` or `components/layouts/`;
- avoid assuming a specific parent screen, layout, route, or data source.

### Shared-First Reuse Rule

Prefer shared components whenever the required structure and behavior are fundamentally the same.

If a screen or layout needs a card that differs from an existing shared card only by color, spacing, border, radius, shadow, text, child content, icon, or callback, do not create another card component. Extend the shared card with an optional, reusable constructor argument and pass the required value from the caller.

```dart
AppCard(
  backgroundColor: context.colors.surfaceAccent,
  borderRadius: BorderRadius.circular(16),
  padding: const EdgeInsets.all(20),
  onTap: onProjectSelected,
  child: const ProjectSummaryContent(),
)
```

The shared component should provide sensible defaults so existing callers keep the same appearance and behavior when new arguments are added.

Create a screen- or layout-specific card only when the difference involves meaningful feature structure, feature-specific state, business logic, or behavior that cannot be expressed cleanly through reusable arguments.

#### Example

Suppose `AppCard` is already used on one screen and another screen needs the same card with a different background color.

Incorrect:

```text
components/screens/reports/cards/report_card.screen.card.dart
```

Correct:

```dart
AppCard(
  backgroundColor: context.colors.reportCard,
  child: const ReportCardContent(),
)
```

In this situation, update `AppCard` to accept `backgroundColor` if it does not already. The structure and behavior remain shared; only the caller-provided configuration changes.

Apply the same principle to shared buttons, modals, forms, tables, lists, pickers, and overlays. When the behavior is the same and only configuration changes, reuse the shared component and pass arguments.

Good shared-component API:

```dart
class AppCard extends StatelessWidget {
  const AppCard({
    super.key,
    required this.child,
    this.title,
    this.backgroundColor,
    this.padding = const EdgeInsets.all(16),
    this.border,
    this.borderRadius,
    this.boxShadow,
    this.onTap,
  });

  final Widget child;
  final String? title;
  final Color? backgroundColor;
  final EdgeInsetsGeometry padding;
  final BoxBorder? border;
  final BorderRadiusGeometry? borderRadius;
  final List<BoxShadow>? boxShadow;
  final VoidCallback? onTap;

  // ...
}
```

Avoid a shared component that directly reads home-screen state, performs screen-specific fetching, or contains hard-coded feature content. That behavior belongs to the owning screen component.

Arguments added to a shared component must describe reusable presentation or behavior. Do not add arguments such as `isHomeScreen`, `isReportPage`, or `useProjectFeatureStyle`. Prefer meaningful properties such as `backgroundColor`, `padding`, `variant`, `onTap`, or `child`.

Do not duplicate an existing shared component merely to change one or two property values. At the same time, do not force unrelated structures into one component with dozens of feature-specific flags. If two components no longer share the same fundamental structure or behavior, keep them separate and reuse smaller shared primitives inside them.

### Composition Rule

Screen- and layout-owned components should reuse shared primitives where appropriate. However, not every internal element must become shared.

For example:

```text
Home screen
└── Recent activity section           screen-owned
    └── Project summary card          screen-owned
        ├── App card container        shared
        ├── Status badge              shared
        └── Primary action button     shared
```

The complete project card remains owned by the Home screen because its content and behavior are feature-specific. Its generic building blocks may live in `shared/`.

## App-Wide Widgets

`components/widgets/` contains standalone UI utilities that are available across the application but are not normal screen or layout building blocks.

Typical examples include:

- toast notifications;
- global loading overlays;
- app-level error presenters;
- global keyboard-dismiss or focus wrappers.

These widgets are commonly invoked through a helper, controller, overlay, or application-level wrapper. They are not tied to a specific feature.

Do not use `widgets/` as a dumping ground. A reusable button, card, modal, form field, or table belongs in the appropriate `shared/` folder.

## Dependency Rules

Dependencies must flow in this direction:

```text
screens/layouts -> screen/layout components -> shared components
                                           -> app-wide widgets
```

Allowed:

- a screen imports its own screen components;
- a layout imports its own layout components;
- screen and layout components import shared components;
- shared components import theme, utility, and domain-agnostic dependencies.

Not allowed:

- `shared/` imports from `screens/` or `layouts/`;
- one screen imports another screen's private components;
- one layout imports another layout's private components;
- feature-specific state or business logic is hidden inside a generic shared component;
- circular imports between components.

## Extraction Guidelines

Extract a component when at least one of the following is true:

- it is reused;
- it has a clear visual or behavioral responsibility;
- it contains meaningful state or interaction logic;
- it makes the parent screen or layout difficult to scan;
- it is large enough to distract from the parent's composition;
- it can be tested independently.

Do not extract a component only to wrap a trivial `Padding`, `Row`, `Column`, or `Text` unless that wrapper represents a meaningful and repeated design pattern.

## Agent Requirements

When creating or modifying UI code, all coding agents must:

1. Inspect the relevant layout, screen, and existing component folders before creating a new file.
2. Reuse an existing shared component when it already satisfies the requirement.
3. When an existing shared component is only slightly different, extend it with reusable optional arguments instead of creating a duplicate.
4. Preserve backward compatibility by giving new shared-component arguments sensible defaults whenever possible.
5. Determine ownership using the decision guide in this document.
6. Follow the filename and directory conventions exactly.
7. Keep layout and screen files focused on composition and state coordination.
8. Extract large cards, modals, sections, forms, tables, and similar UI blocks into their proper component folders.
9. Keep screen- and layout-specific content, state, and business logic out of `shared/`.
10. Avoid duplicate components that differ only by style values or minor configuration.
11. Update imports after moving or extracting a component.
12. Preserve existing behavior while refactoring unless a behavior change is explicitly requested.

If component ownership is unclear, keep it with the screen or layout currently using it. Do not guess that it belongs in `shared/`.

## Review Checklist

Before completing UI work, verify that:

- [ ] The screen or layout remains easy to read.
- [ ] Every extracted component has one clear responsibility.
- [ ] Each component is stored under the correct owner.
- [ ] Filenames follow the required convention.
- [ ] Folder names are plural and filename component types are singular.
- [ ] Shared components are configurable and feature-independent.
- [ ] Existing shared components were checked before new components were created.
- [ ] Minor style or behavior differences are handled through reusable arguments.
- [ ] New shared-component arguments have safe defaults and do not break existing callers.
- [ ] Private screen or layout components are not imported by unrelated owners.
- [ ] `widgets/` has not become a miscellaneous component folder.
- [ ] No duplicate reusable component already exists.
- [ ] Imports are valid and no circular dependency was introduced.
