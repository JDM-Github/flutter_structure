# APIs Structure

This directory contains API endpoint classes and the request/response models used at the network boundary.

Each endpoint file represents one API operation. Endpoint files are grouped first by resource and then by HTTP method so agents can locate, add, review, and modify requests without placing all API behavior in one large file.

## Directory Structure

```text
apis/
├── endpoint/
│   ├── connections/
│   │   └── get/
│   │       ├── ping.connection.api.dart
│   │       └── other connection GET endpoints/
│   └── users/
│       ├── get/
│       │   ├── get-all-users.users.api.dart
│       │   └── other.users.api.dart
│       ├── post/
│       ├── put/
│       ├── patch/
│       └── delete/
└── models/
    ├── users.model.dart
    └── other.model.dart
```

Create HTTP method folders on demand. Do not pre-create the five method folders for a new resource.

The `users/` resource in this project is the reference example and intentionally shows all five method folders. Every other resource starts with only the methods it uses.

## Core Rules

1. Store every endpoint under its resource and HTTP method.
2. One `.api.dart` file must represent one endpoint operation.
3. Keep shared HTTP configuration and transport behavior in `ApiManager`.
4. Endpoint files define the request path, parameters, body, and response decoding for their one operation.
5. API models represent network request and response data only.
6. Keep widgets, UI state, navigation, and screen-specific behavior out of `apis/`.
7. Do not duplicate headers, authentication, timeout, retry, or error-normalization logic in every endpoint.
8. Validate external response data before trusting or returning it.
9. Never log passwords, tokens, authorization headers, or sensitive response data.
10. Preserve one consistent response and failure contract across endpoints.

## Endpoint Organization

Endpoint files are organized in this order:

```text
apis/endpoint/<resource>/<http_method>/<endpoint>.<resource>.api.dart
```

Examples:

```text
apis/endpoint/connections/get/ping.connection.api.dart
apis/endpoint/users/get/get-all-users.users.api.dart
apis/endpoint/users/get/get-user-by-id.users.api.dart
apis/endpoint/users/post/create-user.users.api.dart
apis/endpoint/users/put/replace-user.users.api.dart
apis/endpoint/users/patch/update-user.users.api.dart
apis/endpoint/users/delete/delete-user.users.api.dart
```

The resource folder groups related endpoints. The HTTP method folder identifies the request method. The filename describes the operation and repeats its resource context so the file remains understandable in searches, tabs, and imports.

## Supported HTTP Method Folders

Use lowercase HTTP method names:

```text
get/
post/
put/
patch/
delete/
```

Add another method folder only when the API genuinely uses it.

Do not place a POST request under `get/` merely because it retrieves data. Folder ownership follows the real HTTP method, not the business meaning of the request.

## Endpoint Filename Convention

Use lowercase `kebab-case` for the operation and the required dot-separated suffix:

```text
<operation>.<resource>.api.dart
```

Examples:

```text
ping.connection.api.dart
get-all-users.users.api.dart
get-user-by-id.users.api.dart
create-user.users.api.dart
replace-user.users.api.dart
update-user.users.api.dart
delete-user.users.api.dart
```

Use clear action names. Avoid vague filenames:

```text
api.dart
users.api.dart
request.users.api.dart
data.users.api.dart
other.api.dart
helper.api.dart
```

If the API documentation gives the operation a stable name, prefer that name when it remains clear to project contributors.

## Endpoint Class Naming

The primary class should match the operation:

```dart
class PingConnectionApi {
  // ...
}

class GetAllUsersApi {
  // ...
}

class GetUserByIdApi {
  // ...
}

class CreateUserApi {
  // ...
}
```

Avoid generic class names such as `UsersApi` when the file performs only one operation. One class should make the endpoint's purpose obvious.

Use `call()` as the endpoint's public method when the class represents only one operation:

```dart
final users = await getAllUsersApi();
```

A descriptive method name is also acceptable when required by established project conventions, but do not expose several unrelated endpoint methods from one class.

## One Endpoint Per File

Correct:

```text
get/get-all-users.users.api.dart
get/get-user-by-id.users.api.dart
post/create-user.users.api.dart
delete/delete-user.users.api.dart
```

Incorrect:

```dart
class UsersApi {
  Future<List<UserModel>> getAllUsers() async { ... }
  Future<UserModel> getUserById(String id) async { ... }
  Future<UserModel> createUser(...) async { ... }
  Future<void> deleteUser(String id) async { ... }
}
```

A large resource API class becomes difficult to review and causes unrelated endpoints to change together. Keep each operation isolated in its own file.

## API Manager Boundary

`ApiManager` owns behavior shared by all or most requests:

- base URL;
- HTTP client configuration;
- common headers;
- authentication headers;
- token refresh coordination;
- request timeouts;
- cancellation support;
- common retry rules;
- request and response logging with sensitive-data filtering;
- transport error normalization;
- common response envelope handling when truly global.

An endpoint class owns behavior specific to one operation:

- HTTP method;
- endpoint path;
- path parameters;
- query parameters;
- request body;
- endpoint-specific headers when required;
- expected success status codes;
- response-model decoding;
- endpoint-specific response validation.

```text
Endpoint class
    ↓ method, path, parameters, body, decoder
ApiManager
    ↓ shared transport behavior
HTTP client
```

Do not recreate the HTTP client inside every endpoint.

## GET Endpoint Example

File:

```text
apis/endpoint/users/get/get-all-users.users.api.dart
```

```dart
class GetAllUsersApi {
  const GetAllUsersApi({
    required ApiManager apiManager,
  }) : _apiManager = apiManager;

  final ApiManager _apiManager;

  Future<List<UserModel>> call({
    int? page,
    int? limit,
  }) async {
    final response = await _apiManager.get(
      _path,
      queryParameters: {
        if (page != null) 'page': page,
        if (limit != null) 'limit': limit,
      },
    );

    final data = response.data;
    if (data is! List<Object?>) {
      throw const ApiParsingFailure(
        message: 'Expected a list of users.',
      );
    }

    return data
        .map(UserModel.fromJsonObject)
        .toList(growable: false);
  }

  static const String _path = '/users';
}
```

The endpoint owns `/users`, pagination parameters, and user-list decoding. `ApiManager` owns shared request execution and transport failures.

## Connection Ping Example

File:

```text
apis/endpoint/connections/get/ping.connection.api.dart
```

```dart
class PingConnectionApi {
  const PingConnectionApi({
    required ApiManager apiManager,
  }) : _apiManager = apiManager;

  final ApiManager _apiManager;

  Future<bool> call() async {
    final response = await _apiManager.get(_path);
    return response.statusCode == 200;
  }

  static const String _path = '/ping';
}
```

Do not add user retrieval, authentication, or unrelated health checks to this class. It represents one connection ping operation.

## POST Endpoint Example

File:

```text
apis/endpoint/users/post/create-user.users.api.dart
```

```dart
class CreateUserApi {
  const CreateUserApi({
    required ApiManager apiManager,
  }) : _apiManager = apiManager;

  final ApiManager _apiManager;

  Future<UserModel> call(CreateUserRequestModel request) async {
    final response = await _apiManager.post(
      _path,
      body: request.toJson(),
    );

    return UserModel.fromJsonObject(response.data);
  }

  static const String _path = '/users';
}
```

Request-body creation belongs to the request model. Response decoding belongs to the endpoint and response model.

## Path Parameters

Construct endpoint paths safely and encode dynamic segments.

```dart
Future<UserModel> call(String userId) async {
  final encodedUserId = Uri.encodeComponent(userId);
  final response = await _apiManager.get('/users/$encodedUserId');

  return UserModel.fromJsonObject(response.data);
}
```

Do not insert untrusted raw values directly into a URL path.

Validate required identifiers before starting the request:

```dart
if (userId.trim().isEmpty) {
  throw ArgumentError.value(userId, 'userId', 'Must not be empty.');
}
```

## Query Parameters

Pass query parameters through the HTTP client's supported query mechanism rather than manually concatenating strings.

Correct:

```dart
await _apiManager.get(
  '/users',
  queryParameters: {
    'page': page,
    'limit': limit,
    if (query != null && query.isNotEmpty) 'search': query,
  },
);
```

Avoid:

```dart
await _apiManager.get('/users?page=$page&limit=$limit&search=$query');
```

Using the query mechanism ensures values are encoded correctly and omitted intentionally.

## PUT, PATCH, and DELETE

Use HTTP methods according to the API contract:

- `PUT` normally replaces a complete resource representation.
- `PATCH` normally applies a partial update.
- `DELETE` removes a resource or relationship.

Do not interchange PUT and PATCH based only on convenience. Follow the backend contract exactly.

Example PATCH endpoint:

```dart
class UpdateUserApi {
  const UpdateUserApi({
    required ApiManager apiManager,
  }) : _apiManager = apiManager;

  final ApiManager _apiManager;

  Future<UserModel> call({
    required String userId,
    required UpdateUserRequestModel request,
  }) async {
    final encodedUserId = Uri.encodeComponent(userId);
    final response = await _apiManager.patch(
      '/users/$encodedUserId',
      body: request.toJson(),
    );

    return UserModel.fromJsonObject(response.data);
  }
}
```

Example DELETE endpoint:

```dart
class DeleteUserApi {
  const DeleteUserApi({
    required ApiManager apiManager,
  }) : _apiManager = apiManager;

  final ApiManager _apiManager;

  Future<void> call(String userId) async {
    final encodedUserId = Uri.encodeComponent(userId);
    await _apiManager.delete('/users/$encodedUserId');
  }
}
```

## API Models

`apis/models/` contains models that represent request bodies, response bodies, and API response envelopes.

```text
apis/models/
├── users.model.dart
└── other.model.dart
```

Model files are grouped by API resource. A resource model file may contain closely related request and response models while it remains readable.

Example:

```dart
class UserModel {
  const UserModel({
    required this.id,
    required this.name,
    required this.email,
  });

  final String id;
  final String name;
  final String email;

  factory UserModel.fromJsonObject(Object? value) {
    if (value is! Map<String, Object?>) {
      throw const ApiParsingFailure(
        message: 'Expected a user object.',
      );
    }

    final id = value['id'];
    final name = value['name'];
    final email = value['email'];

    if (id is! String || name is! String || email is! String) {
      throw const ApiParsingFailure(
        message: 'User response contains invalid fields.',
      );
    }

    return UserModel(
      id: id,
      name: name,
      email: email,
    );
  }
}
```

API models must validate required fields and handle optional fields deliberately. Do not cast arbitrary external JSON without checking its shape.

## Request Models

Use request models for structured bodies, especially when several fields or multiple endpoints use the same payload.

```dart
class CreateUserRequestModel {
  const CreateUserRequestModel({
    required this.name,
    required this.email,
  });

  final String name;
  final String email;

  Map<String, Object?> toJson() {
    return {
      'name': name,
      'email': email,
    };
  }
}
```

Do not pass widgets, controllers, text-editing controllers, or complete form state into an endpoint. Convert validated form values into a request model first.

## Response Models

Response models represent the API contract, not the visual needs of one component.

They may contain:

- fields returned by the API;
- nested response models;
- pagination metadata;
- stable parsing and serialization methods;
- API-specific enum codes;
- optional fields explicitly supported by the contract.

They must not contain:

- widgets;
- `BuildContext`;
- colors, text styles, padding, or icons;
- screen loading state;
- controller callbacks;
- navigation logic;
- API calls;
- storage access.

When the API representation differs significantly from what the application needs, map it in a service rather than adding UI or business behavior to the API model.

## Model Filename Convention

Use lowercase `snake_case` with the required suffix:

```text
<resource>.model.dart
```

Examples:

```text
users.model.dart
connections.model.dart
projects.model.dart
authentication.model.dart
```

Use descriptive model class names even when several models share one file:

```dart
UserModel
CreateUserRequestModel
UpdateUserRequestModel
UsersPageModel
UsersPaginationModel
```

Split a model file when it becomes difficult to navigate. Do not keep hundreds of unrelated model classes together merely because they came from the same resource.

## Nullability and Missing Fields

Treat missing, `null`, and invalid values as different cases when the API contract distinguishes them.

Rules:

- required fields must be validated;
- optional fields must be declared nullable or given an intentional default;
- do not replace missing required data with misleading empty strings or zero values;
- do not use `dynamic` when a safer type can be validated;
- parsing errors must identify the response problem without exposing sensitive content;
- unexpected new fields may be ignored when backward compatibility permits it.

Never assume external data is valid solely because the backend is controlled by the same team.

## Pagination

Paginated endpoints should return both items and pagination metadata when the API provides them.

```dart
class UsersPageModel {
  const UsersPageModel({
    required this.users,
    required this.currentPage,
    required this.totalPages,
  });

  final List<UserModel> users;
  final int currentPage;
  final int totalPages;
}
```

Do not discard cursors, page totals, or continuation tokens that callers need to request the next page.

Pagination state such as the currently displayed page remains in the owning controller or shared state, not in the endpoint class.

## Error Handling

Use one consistent API failure hierarchy or result contract.

Typical failure categories include:

- connection failure;
- timeout;
- cancellation;
- authentication failure;
- authorization failure;
- validation failure;
- not found;
- rate limited;
- server failure;
- parsing failure;
- unknown transport failure.

`ApiManager` should normalize transport-wide failures. Endpoint files may add operation-specific parsing or validation failures.

Do not return `null` for every possible failure. A missing optional response and a failed network request are different outcomes.

Errors must not include:

- passwords;
- access or refresh tokens;
- authorization headers;
- secret API keys;
- sensitive request bodies;
- complete private response payloads.

Endpoints must not display errors. They return or throw a consistent failure; the owning controller or manager decides how the application responds.

## Authentication and Headers

Common authentication headers belong in `ApiManager` or its authentication interceptor, not in every endpoint.

Endpoint-specific headers are allowed only when required by that endpoint:

```dart
await _apiManager.post(
  '/files',
  headers: {
    'Content-Type': 'multipart/form-data',
  },
  body: body,
);
```

Do not hard-code tokens or secret keys in endpoint files. Do not log authorization headers.

## Retries and Idempotency

Retry rules must account for the HTTP method and backend contract.

- GET requests may often be retried when failures are transient.
- PUT and DELETE may be retryable when the operation is idempotent.
- POST and PATCH must not be retried automatically unless the backend supports safe idempotency or the request includes an idempotency key.

Centralize common retry behavior in `ApiManager`. Do not add inconsistent retry loops to individual endpoints.

## Endpoint Consumption

Create endpoints at the application composition boundary and inject them into the manager, service, or controller that owns the process.

```dart
final getAllUsersApi = GetAllUsersApi(
  apiManager: apiManager,
);

final usersController = UsersScreenController(
  getAllUsersApi: getAllUsersApi,
);
```

Components must never create or call endpoint classes directly. Screens and layouts should connect through their controllers and pass only values and callbacks to components.

For complex features, prefer a manager or service that coordinates multiple endpoints instead of injecting many endpoint classes directly into one controller.

## Dependency Rules

Dependencies should generally flow in this direction:

```text
screen/layout
      ↓
controller
      ↓
manager/service
      ↓
endpoint
      ↓
ApiManager
      ↓
HTTP client
```

Allowed:

- endpoint classes depend on `ApiManager`;
- endpoint classes use API request and response models;
- managers, services, and approved controllers receive endpoints through injection;
- API models depend on plain Dart types and API enums needed by the contract;
- endpoint classes use focused utilities for safe encoding or parsing;
- application bootstrap creates `ApiManager` and endpoint instances.

Not allowed:

- components call endpoints or `ApiManager` directly;
- endpoint classes import screens, layouts, cards, modals, sections, or controllers;
- API models contain UI, controller state, or navigation;
- endpoint files instantiate a new HTTP client for each request;
- endpoint files duplicate global authentication, timeout, retry, or error handling;
- one endpoint class contains unrelated operations;
- APIs read or write shared preferences, files, or databases directly;
- circular dependencies exist between endpoints, managers, controllers, and models.

## Testing Requirements

Endpoint tests should use a fake or mocked `ApiManager` or HTTP adapter and cover:

- correct HTTP method;
- correct path;
- encoded path parameters;
- query parameters;
- request headers and body;
- successful decoding;
- missing required fields;
- malformed response data;
- empty responses;
- endpoint-specific status codes;
- normalized API failures;
- sensitive-data filtering;
- pagination metadata;
- cancellation and retry behavior when applicable.

API model tests should cover:

- valid parsing;
- serialization round trips where supported;
- required, optional, and nullable fields;
- wrong field types;
- unknown enum codes;
- backward-compatible extra fields;
- corrupt nested data.

Tests must not call production APIs or depend on a developer's real credentials.

## Agent Requirements

When creating or modifying API code, all coding agents must:

1. Place the endpoint under the correct resource and HTTP method folder.
2. Keep one endpoint operation per `.api.dart` file.
3. Follow the endpoint and model filename conventions exactly.
4. Use a descriptive class matching the endpoint operation.
5. Use `ApiManager` for shared transport, authentication, timeout, retry, logging, and error behavior.
6. Keep endpoint-specific path, parameters, body, and decoding in the endpoint class.
7. Use request and response models for structured API data.
8. Validate required response fields and handle optional values intentionally.
9. Encode path and query parameters safely.
10. Keep UI, controller state, navigation, storage, and business workflows out of API files.
11. Never expose or log secrets, tokens, authorization headers, or sensitive payloads.
12. Use stable external enum codes rather than enum indices.
13. Preserve pagination metadata when callers need it.
14. Respect method-specific retry and idempotency rules.
15. Inject endpoint classes instead of constructing them inside components or request methods.
16. Add or update endpoint and model tests.
17. Remove obsolete duplicate request code after extracting an endpoint.
18. Preserve the backend contract unless an API change is explicitly requested.

If endpoint ownership is unclear, use the backend resource represented by the URL and API documentation. Do not place unrelated operations in a general or miscellaneous resource folder.

## Review Checklist

Before completing API work, verify that:

- [ ] The endpoint is under the correct resource and HTTP method.
- [ ] The file contains one endpoint operation.
- [ ] The filename and class name clearly describe the operation.
- [ ] Shared transport behavior remains in `ApiManager`.
- [ ] The endpoint owns only its path, parameters, body, and decoding.
- [ ] Request and response models represent the API contract.
- [ ] Required fields and external types are validated.
- [ ] Path and query values are encoded safely.
- [ ] API models contain no UI or controller behavior.
- [ ] No storage or database access exists in API files.
- [ ] Errors use the consistent API failure contract.
- [ ] Sensitive information is absent from logs and errors.
- [ ] Pagination metadata is preserved when needed.
- [ ] Retry behavior is safe for the HTTP method.
- [ ] Endpoint and model tests cover success and failure cases.
- [ ] Imports are valid and no circular dependency was introduced.
