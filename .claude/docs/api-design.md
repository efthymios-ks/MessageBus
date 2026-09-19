# API design

## Routes

- kebab-case for every path segment: `/product-options`, never `ProductOptions` or `product_options`.
- Plural nouns for top-level resources: `/orders`, `/products`.
- Grouped by domain under `/api/{domain}`, which is also the path the ingress routes.
- Subresources nest hierarchically:
  - `/api/orders/{id}/status`
  - `/api/orders/{id}/shipping-details`
- No verbs in a path. The HTTP verb is the verb.
- Versioning goes in the path, `/api/v1/…`. Declare it per endpoint, one class per version.

```
✅ api/v1/orders/{id}/shipping-details
❌ api/v1/getOrderShippingDetails/{id}        verb in path
❌ api/v1/OrderDetails/{id}                   PascalCase segment
```

## Verbs and status codes

- `GET` list or single, `POST` create, `PUT` replace, `PATCH` partial update, `DELETE` remove.
- Return what actually happened: `200`, `201`, `204`, `400`, `404`, `409`, `500`. A `200` carrying an error payload is a lie.
- Filtering, sorting and paging are query parameters, not routes: `/api/v1/orders?status=confirmed&page=2&pageSize=50`.
- A multi-value filter takes a comma-separated list: `?status=scheduled,cancelled`.

## Documentation

- Every endpoint declares every response it can produce, type and status code, not just the happy path.
- Every endpoint carries a summary, a description, and a tag grouping it with its domain.
- Give the endpoint a request example so Swagger shows something real.
- Never hardcode a string that already exists as a constant:
  - `MediaTypeNames.Application.Json` for content types
  - `HeaderNames.Accept` and friends for headers
  - `StatusCodes.Status200OK` in ASP.NET Core, `HttpStatusCode.OK` for `System.Net`

## Calling other services

- Another microservice on the platform → use its published client package, never a hand-rolled call.
- Work that can finish later, or that more than one service reacts to → send a message instead. See distributed-messaging.md.
- The rules below apply to third-party and legacy endpoints, which have no client package.

## Request and response contracts

- Contracts exist for the API surface and nothing else.
  - No internal process works with a contract type, or with an enum declared in one.
  - Never persist or cache one. The next contract change would silently break the stored data.
  - Map at the boundary only: request → internal model on the way in, internal model → response on the way out.
- One request and one response type per endpoint, named after it.
  - Sub-types go in a `Request/` or `Response/` folder with clean names, no `Dto` suffix.
- Enums live with the request or response that uses them, not in a global enums folder. A type shared by several endpoints moves up one level.
- Keep the DTOs lean:
  - No binding attributes. The host does the binding.
  - No `[JsonPropertyName]` that only restates the camelCased property name. Keep it where the wire name differs.
  - No `[JsonIgnore]` computed or formatting properties. Formatting belongs in the mapper.
- Renaming a property or a type is a breaking change for every consumer, so treat a published contract as append-only.

## Caching responses

- Cache a `GET` only when its response is the same for every caller and changes rarely: descriptions, reference data, catalogues.
- Personalised data depends on the user, their session or their rights.
  - It goes on its own endpoint and is never output-cached. The shared part then stays cacheable.
- Use ASP.NET Core output caching, with an explicit expiry and a tag per resource.
  - Evict by tag when the data changes. Don't wait for the expiry.
- Output caching holds the serialized response, not a contract object, so it doesn't break the rule above.
  - Keep expiries short, so a deploy with a changed contract isn't served the old shape for long.

```csharp
builder.Services.AddOutputCache();
app.UseOutputCache();

app.MapGet("api/v1/products/{id}/description", GetProductDescriptionAsync)
    .CacheOutput(policy => policy.Expire(TimeSpan.FromMinutes(30)).Tag("products"));

// When a product description changes
await _outputCacheStore.EvictByTagAsync("products", cancellationToken);
```

```
✅ GET api/v1/products/{id}/description    shared, cached
✅ GET api/v1/products/{id}/my-price       personalised, not cached
❌ GET api/v1/products/{id}                description and the user's price in one response, nothing can be cached
```

## HTTP clients

- Always `IHttpClientFactory`, a named or typed client per external service. Never `new HttpClient()`.
- Retry, circuit breaker and timeout come from a Polly policy, not hand-written loops.
- `BaseAddress` always ends in a trailing slash. Normalise it when it comes from config: `options.BaseUrl.TrimEnd('/') + "/"`.
- A relative path must **never** start with a slash: a leading slash resets to the host root and throws the base path away.

```csharp
builder.Services.AddHttpClient("PaymentApi", client =>
{
    client.BaseAddress = new(options.BaseUrl.TrimEnd('/') + "/");
    client.DefaultRequestHeaders.Add(HeaderNames.Accept, MediaTypeNames.Application.Json);
});
```

```csharp
// BaseAddress = https://api.example.com/payments/
await _httpClient.GetAsync("orders/123");    // ✅ …/payments/orders/123
await _httpClient.GetAsync("/orders/123");   // ❌ …/orders/123, base path lost
```

## Typed clients for your own services

- One `I<Service>ApiClient` + `<Service>ApiClient` pair, taking `HttpClient` in the constructor.
  - It exposes every endpoint the service has. A partial client pushes callers into writing their own HTTP.
- Every method returns a result type carrying the failure, never `EnsureSuccessStatusCode` and never a throw on a status code.
- One static `JsonSerializerOptions` per client, with `JsonStringEnumConverter` and case-insensitive matching.
  - Without the converter, string enums fail to deserialize.
- Route constants shared with the host keep the two from drifting apart.
- Registration lives in the client's own `DependencyInjection.cs`:
  - Bind its options section (`BaseAddress`, `Timeout`).
  - Normalise `BaseAddress` to a trailing `/`.
  - Register the typed client with the resilience policy.
- Every public method needs at least one service test.

## Documenting allowed values

- When a request or response carries an enum or a set of constants, list the values in the Swagger description.
  - Use a markdown bullet list. Swagger renders it as one.
- Generate enum values from the type with `Enum.GetValues<TEnum>()`, never by hand, so the docs can't drift from the code.
  - List both the numeric value and the name.
- Constants are written out manually, in the same shape.

```csharp
var tiers = string.Join("\n", Enum
    .GetValues<CustomerTier>()
    .Select(value => $"- `{(int)value}` - `{value}`"));

summary.Description = $"""
    Returns the authenticated user's information.

    **Tier**
    {tiers}
    """;
```

## Reads with a side effect

Some reads write to answer. The caller asked for a list, and minor state changes were applied on the way.

```
✅ POST api/v1/orders/refresh                 RefreshOrdersEndpoint
❌ GET  api/v1/orders                         lists, calls the provider for latest status, writes, returns

✅ POST api/v1/products/{id}/prices/refresh   RefreshProductPricesEndpoint
❌ GET  api/v1/products/{id}/prices           reads, calls the supplier for latest prices, writes, returns
```

- That is not a `GET`. Name the action and `POST` it.
  - `Refresh` is the verb for going to the source and updating what is stored.
- The exception is narrow: existing rows updated only to answer the request, such as a status, a snapshot or a `LastSyncedAt` stamp.
- Creating or replacing a resource is ordinary write work. It belongs on a plain `POST`, `PUT` or `PATCH`.
- Keep it idempotent. Callers retry, so ten calls must leave the same rows as one.
- A `GET` stays a `GET` when no caller can observe what it writes, such as an in-memory cache fill or a log line.
