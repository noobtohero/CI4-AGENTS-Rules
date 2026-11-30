# Architecture

## Layers

- Controller receives requests and returns responses only.
- Controller must not contain business logic.
- Model is responsible for data persistence and retrieval only.
- Model must not contain business workflows.
- Entity holds domain state and domain behavior.
- When an Entity exists, the Model must return it.
- Service contains business rules, workflows and application logic.
- Service may coordinate multiple models.
- Service is responsible for transactions.

## Services

- Services live in `app/Services` under the `App\Services` namespace.
- Every Service must be registered in `Config\Services` and accessed through `service('name')`.
- `Config\Services` only registers and resolves services. It never contains business logic.
- Do not instantiate Services directly inside Controllers.
- Services must not depend on Controllers, Views or HTTP-specific responses.
- Services must not call `redirect()` or `view()`, or return HTTP responses.
- Services throw exceptions when operations fail.
- Use `$db->transException(true)->transStart()` for database transactions.

## Exception Handling

- Catch exceptions at application boundaries (Controllers, Commands).
- Do not silently suppress exceptions.
- Log unexpected exceptions appropriately.

## Routes

- Auto Routing is disabled. Define routes explicitly, grouped, with filters.
