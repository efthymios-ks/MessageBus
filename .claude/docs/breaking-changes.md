# Breaking changes

## Merging to develop

- Everything merged to `develop` must be safe to go to production at any time.
- A PR that breaks production is never merged.
- Every PR is either non-breaking, or ships behind a feature flag that stays off until the feature is ready.
- A breaking change that can't be avoided is split into several PRs, each one safe on its own.
  - This matters most when the change affects other services.

## Breaking change in steps

E.g. renaming `orderDate` to `placedAt` on `GET /v1/orders/{id}`:

1. PR 1 adds `placedAt` beside `orderDate`, and fills both.
2. Every consumer moves to `placedAt`, each in its own PR.
3. PR 2 removes `orderDate`, once no consumer in production reads it.

## Examples of breaking changes

### API

- Removing an endpoint.
- Changing an endpoint's route or HTTP method.
- Removing a request or response field.
- Renaming a field, a query parameter or a header.
- Changing a field's type, e.g. `int` to `string`, or one value to an array.
- Making an optional request field required.
- Adding a required request field, query parameter or header.
- Returning `null` in a response field that was always set.
- Removing or renaming an enum value, or changing its number.
- Adding an enum value to a response.
  - A caller that doesn't know the new value may fail to read the response.
- Changing a field's meaning or format, e.g. a time from UTC to local, an amount from euros to cents.
- Tightening validation, e.g. a shorter max length or fewer allowed values.
- Changing a status code a caller relies on, e.g. `404` to `200` with an empty body.
- Requiring authentication, or a new scope, on an endpoint that didn't need it.
- Taking an endpoint off a gateway or ingress that callers still use.

### Messages

- Removing, renaming or retyping a message property.
- Renaming a message, or moving it to another namespace.
- Adding a message property the handler can't work without, since senders on the old version don't send it.
- See distributed-messaging.md for changing a message contract.

### Database

- Dropping or renaming a table or column that the production version, or another service, still reads.
- Changing a column's type, or making it shorter.
- Adding a `NOT NULL` column without a default.

### Packages

- Removing or renaming a public type, property, method or export in a published package, e.g. a contracts or client package.

### Configuration

- Reading a new config key that production doesn't have yet, with no default.
  - The service fails to start, or runs with an empty value.

## Examples of non-breaking changes

### API

- Adding an optional request field, query parameter or header.
- Adding a response field.
- Adding a new endpoint.
- Adding a new version of an endpoint, e.g. `GET /v2/orders/{id}` beside `GET /v1/orders/{id}`.
- Making a required request field optional.
- Loosening validation, e.g. a longer max length or more allowed values.
- Adding an enum value to a request.

### Messages

- Adding an optional message property.
- Adding a new message.
- Adding a new version of a message, e.g. `PlaceOrderV2` beside `PlaceOrder`, with both handled.

### Database

- Adding a table.
- Adding a nullable column, or a `NOT NULL` column with a default.
- Adding an index.

### Configuration

- Adding a config key with a default in the default config, e.g. `appsettings.json`.
- Adding a feature flag, off in the default config.
