# Controllers Structure

This directory contains the controllers used by layouts and screens.

Controllers own computation, processing, state changes, validation, and user-action handling. Layouts, screens, and components should remain focused on UI rendering and composition so they are easier to read, edit, test, and reuse.

## Core Rule

The controller is connected only at the owning screen or layout.

The screen or layout reads state from the controller and passes only the required values and callbacks to its child components. Components must not import, locate, instantiate, or directly access controllers.

```text
Controller
    ↓ state and callbacks
Screen or layout
    ↓ values and callbacks
Components
```

## Directory Structure

```text
controllers/
├── layouts/
│   ├── shell.layout.controller.dart
│   └── other layout controllers/
└── screens/
    ├── home.screen.controller.dart
    └── other screen controllers/
```

Only create a controller when the screen or layout has state, computation, processing, or actions to manage. A static UI does not need an empty controller.

## Naming Convention

Use lowercase `snake_case` filenames.

```text
<owner_name>.<owner_type>.controller.dart
```

Examples:

```text
controllers/screens/home.screen.controller.dart
controllers/screens/schedule.screen.controller.dart
controllers/layouts/shell.layout.controller.dart
controllers/layouts/dashboard.layout.controller.dart
```

Controller class names should clearly match their owner:

```dart
class HomeScreenController {
  // ...
}

class ShellLayoutController {
  // ...
}
```

Do not use vague names such as:

```text
controller.dart
main_controller.dart
helper_controller.dart
logic.dart
manager.dart
```

## Ownership

| Location | Responsibility | Connected by |
| --- | --- | --- |
| `controllers/screens/` | Logic and state for a specific screen | The matching screen file |
| `controllers/layouts/` | Logic and state for a specific layout | The matching layout file |

Examples:

```text
controllers/screens/home.screen.controller.dart
screens/home.screen.dart

controllers/layouts/shell.layout.controller.dart
layouts/shell.layout.dart
```

A screen controller must not be connected directly inside a card, modal, section, form, or other child component. A layout controller follows the same rule.

## Controller Responsibilities

Place the following work in controllers:

- calculations and derived values;
- data processing and transformation;
- filtering, sorting, grouping, and searching;
- form validation and submission handling;
- loading, success, empty, and error state management;
- asynchronous operations;
- calling services or APIs;
- creating, updating, and deleting data;
- handling user actions that start a process;
- coordinating multiple operations;
- preparing display-ready values when preparation requires logic;
- deciding what should happen after an action succeeds or fails.

Examples include:

```dart
class HomeScreenController {
  Future<void> loadProjects() async {
    // Fetch and process projects.
  }

  void filterProjects(String query) {
    // Apply filtering and update state.
  }

  Future<void> deleteProject(String projectId) async {
    // Validate, delete, and update state.
  }

  int calculateCompletionPercentage() {
    // Return a computed value.
  }
}
```

## UI Responsibilities

Screens, layouts, and components should contain only presentation-related code:

- widget composition;
- layout, spacing, sizing, and alignment;
- colors, typography, icons, and decoration;
- rendering values received from the controller or parent;
- forwarding user interactions through callbacks;
- simple visual-only state such as hover, focus, expansion, or animation state.

UI files must not contain:

- API or database calls;
- business calculations;
- data filtering or sorting;
- validation rules;
- data mutation;
- async business workflows;
- feature-specific decision logic;
- controller lookup or controller creation inside child components.

Visual conditions are acceptable when they only decide how supplied state is rendered:

```dart
if (isLoading) {
  return const LoadingIndicator();
}
```

Business decisions must remain in the controller:

```dart
// Do not place this in a component.
if (project.tasks.where((task) => task.isComplete).length > 10) {
  // ...
}
```

Instead, compute the result in the controller and pass a display-ready value such as `completedTaskCount` or `isMilestoneReached` to the UI.

## Connecting a Controller

Only the matching screen or layout connects to its controller.

The exact connection syntax may depend on the project's state-management solution, but the ownership rule remains the same.

```dart
class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  late final HomeScreenController _controller;

  @override
  void initState() {
    super.initState();

    _controller = HomeScreenController();
    _controller.loadProjects();
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ListenableBuilder(
      listenable: _controller,
      builder: (context, _) {
        return HomeProjectCard(
          title: HomeConstant.title,
          progress: _controller.projectProgress,
          isLoading: _controller.isLoading,
          onRefresh: _controller.loadProjects,
          onDelete: _controller.deleteSelectedProject,
        );
      },
    );
  }
}
```

This example assumes `HomeScreenController` is listenable. The exact reactive wrapper may change with the project's state-management solution, but the ownership boundaries remain the same.

The screen connects the controller to the UI. The card receives plain values and callbacks and remains independent of the controller implementation.

## Passing Functions to Components

When a screen- or layout-owned component needs to start a process, declare a callback argument on the component and pass the controller method from its owner.

### Component

```dart
class HomeProjectCard extends StatelessWidget {
  const HomeProjectCard({
    super.key,
    required this.title,
    required this.progress,
    required this.onOpen,
    required this.onDelete,
  });

  final String title;
  final double progress;
  final VoidCallback onOpen;
  final Future<void> Function() onDelete;

  @override
  Widget build(BuildContext context) {
    return AppCard(
      child: Column(
        children: [
          Text(title),
          LinearProgressIndicator(value: progress),
          PrimaryButton(
            label: 'Open',
            onPressed: onOpen,
          ),
          PrimaryButton(
            label: 'Delete',
            onPressed: onDelete,
          ),
        ],
      ),
    );
  }
}
```

### Screen

```dart
HomeProjectCard(
  title: HomeConstant.title,
  progress: _controller.projectProgress,
  onOpen: _controller.openSelectedProject,
  onDelete: _controller.deleteSelectedProject,
)
```

### Controller

```dart
class HomeScreenController extends ChangeNotifier {
  double get projectProgress {
    if (selectedProject.totalTasks == 0) return 0;

    return selectedProject.completedTasks /
        selectedProject.totalTasks;
  }

  void openSelectedProject() {
    // Handle the action.
  }

  Future<void> deleteSelectedProject() async {
    // Validate, delete, and update state.
  }
}
```

The component knows only what to display and which callback to invoke. It does not know where the data comes from or how the action works.

## Modal and Form Actions

Modals and forms follow the same rule.

The component receives current values, validation messages, and callbacks:

```dart
CreateProjectModal(
  name: controller.projectName,
  nameError: controller.projectNameError,
  isSubmitting: controller.isSubmitting,
  onNameChanged: controller.updateProjectName,
  onSubmit: controller.createProject,
  onCancel: controller.cancelProjectCreation,
)
```

The modal must not import `HomeScreenController` or call a service directly.

## Dependency Rules

Dependencies should flow in this direction:

```text
screen/layout -> controller -> service
      |
      └── values and callbacks -> components -> shared components
```

Allowed:

- a screen imports its matching screen controller;
- a layout imports its matching layout controller;
- a controller imports models, services, and utilities;
- a screen or layout passes controller state and methods to components;
- a component accepts plain values, view models, and callbacks.

Not allowed:

- a component imports a screen or layout controller;
- a component creates or locates a controller;
- a component calls an API or service directly;
- a controller imports a screen, layout, card, modal, section, or other widget;
- a controller returns Flutter widgets;
- a screen controller directly manages an unrelated screen;
- circular dependencies between UI, controllers, and services.

When possible, keep controllers independent of Flutter UI types such as `Widget`, `BuildContext`, colors, padding, and text styles. Controllers should expose state, results, and actions—not visual implementations.

## Screen and Layout Boundaries

A screen controller owns only the processes required by its matching screen. A layout controller owns only processes that belong to the matching layout and persist across its child screens.

Examples of layout-controller responsibilities:

- shell navigation state;
- sidebar expanded or collapsed state when it affects the layout globally;
- account-menu actions;
- layout-wide session or workspace selection;
- processes shared by the layout's child content.

Examples of screen-controller responsibilities:

- loading the Home screen's projects;
- filtering the Schedule screen's entries;
- submitting the Settings screen's form;
- handling actions initiated by cards and modals owned by that screen.

Do not move screen-specific processes into a layout controller merely because the screen is rendered inside that layout.

## Shared Logic

If the same process is needed by multiple controllers, do not make one screen controller depend on another screen controller.

Extract the shared process into the appropriate service or utility, then let each controller use it.

```text
HomeScreenController ──┐
                       ├── ProjectService
ScheduleController  ───┘
```

Controllers coordinate feature behavior. Services provide reusable data and domain operations.

## Agent Requirements

When creating or modifying code, all coding agents must:

1. Keep layouts, screens, and components focused on UI only.
2. Move computation, processing, validation, async work, and state mutation into the matching controller.
3. Connect controllers only in their matching screen or layout.
4. Pass controller state to components as plain values or presentation models.
5. Pass controller methods to components as callbacks.
6. Never import, instantiate, locate, or access a controller inside a card, modal, section, form, or shared component.
7. Never call services, APIs, or databases directly from UI components.
8. Keep controllers independent of widget implementations.
9. Reuse services for processes shared by multiple controllers.
10. Preserve existing behavior when separating UI and controller logic unless a behavior change is explicitly requested.
11. Follow the directory and filename conventions in this document.
12. Remove obsolete imports and dead logic after extraction.

If a component requires a new action, first add the action to the owning controller, connect it in the screen or layout, and pass it to the component through a callback argument.

## Review Checklist

Before completing work, verify that:

- [ ] Every controller is under the correct `screens/` or `layouts/` folder.
- [ ] The controller filename and class name match its owner.
- [ ] The controller is connected only by its matching screen or layout.
- [ ] Components receive data and callbacks through arguments.
- [ ] No component imports or locates a controller.
- [ ] No UI file contains business computation, processing, validation, or data mutation.
- [ ] No component calls an API, service, or database directly.
- [ ] Controllers do not import or return widgets.
- [ ] Shared processes are extracted into services or utilities.
- [ ] UI files remain easy to read and focused on presentation.
- [ ] Existing behavior is preserved.
- [ ] Imports are valid and no circular dependency was introduced.
