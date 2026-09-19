# C# patterns

## Null safety

- `is null` / `is not null`, never `== null` or `!= null`.
  - Except inside an expression tree, such as an EF Core query or `Arg.Is`, which can't hold a pattern.
- `??` only where a fallback is genuinely meaningful.
- Assign repeated nested access to a local first.

```csharp
if (user is null)
{
    return;
}

var address = user.Profile?.Address;
if (address is null)
{
    return;
}

// Property pattern with deconstruction
if (order is { Status: OrderStatus.Pending, CustomerId: var customerId })
{
    await ProcessAsync(customerId, cancellationToken);
}
```

## String comparison

- Always pass an explicit `StringComparison`. Default to `OrdinalIgnoreCase`.
- `StringComparer.OrdinalIgnoreCase` for dictionaries and LINQ lookups.

```csharp
string.Equals(status, "confirmed", StringComparison.OrdinalIgnoreCase);

var lookup = new Dictionary<string, Order>(StringComparer.OrdinalIgnoreCase);

orders.Where(order => string.Equals(order.Status, filter, StringComparison.OrdinalIgnoreCase));
```

## Dates

- `TimeProvider` over `DateTime.Now` / `DateTimeOffset.Now`. It's injectable, so time is testable.
- `DateTimeOffset` over `DateTime`.

```csharp
public sealed class OrderService(TimeProvider timeProvider) : IOrderService
{
    public DateTimeOffset GetNow()
        => timeProvider.GetUtcNow();
}
```

## Environment-dependent behaviour

- The environment comes only from `IHostEnvironment`: `EnvironmentName`, or `IsProduction()`, `IsStaging()`, `IsDevelopment()` and `IsEnvironment(...)`.
  - Its value is ASP.NET Core's `ASPNETCORE_ENVIRONMENT`.
- Never add an environment name of your own: no label, flag or variable per environment next to `ASPNETCORE_ENVIRONMENT`.
- Check the environment at start-up, never in feature code.
  - Options: work the value out at start-up or in the options' configure step, so feature code reads only the option.
- When a whole implementation changes rather than a value, that's a feature switch, not a configuration value.

```yaml
# ❌ An environment name of our own, in the values file
"Alerts__EnvironmentLabel": "$(Alerts.EnvironmentLabel)"
```

```csharp
// ❌ Feature code checks the environment
var subject = hostEnvironment.IsProduction() ? title : $"[STAGING] {title}";

// ✅ The options' configure step works it out once, at start-up
public sealed class AlertOptionsConfigure(IConfiguration configuration, IHostEnvironment hostEnvironment)
    : IConfigureOptions<AlertOptions>
{
    private const string SectionName = "Alerts";

    public void Configure(AlertOptions options)
    {
        configuration.Bind(SectionName, options);
        options.SubjectPrefix = hostEnvironment.IsProduction()
            ? string.Empty
            : "[STAGING] ";
    }
}

// ✅ Feature code reads only the option
var subject = $"{options.Value.SubjectPrefix}{title}";
```

## Collections

- Return the least-privileged interface: `IReadOnlyList<T>` or `IEnumerable<T>`.
- Always materialize: `.ToList()`, `.ToArray()`, `.ToDictionary()`.
- Initialize to empty, never `null`.

```csharp
public IReadOnlyList<Order> GetAll()
    => _orders.ToList();

private readonly List<Order> _pending = [];
```

## LINQ

- One operator per line, operator at the start of the line.
- Descriptive lambda parameter names, not single letters.

```csharp
var activeOrders = orders
    .Where(order
        => order.Status == OrderStatus.Active
        && order.CreatedAt > cutoff
    )
    .OrderByDescending(order => order.CreatedAt)
    .Select(order => new OrderSummary(order.Id, order.CreatedAt))
    .ToArray();
```

## Async

- Always accept and propagate a `CancellationToken`; in a handler that's `context.CancellationToken`.
- `ConfigureAwait(false)` in library code: `Clients.Api` and anything packaged. Not needed in the host.
- Never `.Result` or `.GetAwaiter().GetResult()`.

```csharp
public async Task<Order?> GetAsync(
    Guid id,
    CancellationToken cancellationToken = default
) => await _client.FetchAsync(id, cancellationToken).ConfigureAwait(false);
```

### Calling many async operations

Always cap how many run at once. Starting them all with one `Task.WhenAll` floods the downstream service, its connection pool and its rate limits as the input grows.

**1. `Task.WhenAll` in batches**

Splits the input into fixed batches. Each batch waits for its slowest call before the next batch starts.

```csharp
const int maxConcurrency = 8;
var products = new List<Product>();
foreach (var batch in productIds.Chunk(maxConcurrency))
{
    var tasks = batch.Select(productId => catalog.GetProductAsync(productId, cancellationToken));
    products.AddRange(await Task.WhenAll(tasks));
}
```

**2. `Parallel.ForEachAsync`**

Keeps up to `MaxDegreeOfParallelism` calls running, and starts the next one as soon as one finishes. Prefer it when call times vary.

```csharp
const int maxConcurrency = 8;
var products = new Product[productIds.Length];
var options = new ParallelOptions
{
    MaxDegreeOfParallelism = maxConcurrency,
    CancellationToken = cancellationToken,
};

await Parallel.ForEachAsync(
    source: Enumerable.Range(0, productIds.Length),
    parallelOptions: options,
    body: async (index, token) => products[index] = await catalog.GetProductAsync(productIds[index], token)
);
```

Both keep the input order. `Task.WhenAll` returns its results in input order, and option 2 writes by index.

## Try-catch

- Only wrap external I/O: HTTP, database, file system, SFTP. Everywhere else, check explicitly or let it throw.
- Log with context before handling. Never swallow silently.

```csharp
try
{
    return await _httpClient
        .GetFromJsonAsync<Order>($"orders/{id}", cancellationToken)
        .ConfigureAwait(false);
}
catch (HttpRequestException exception)
{
    _logger.LogError(exception, "Failed to fetch order {OrderId}", id);
    return null;
}
```

## Result over throwing

Return a result for an expected failure instead of throwing. Client calls already do this with a shared result type. See api-design.md. The same shape applies to internal services.

- **A method that returns a result never throws.** Once the signature says `Result<T>` or `HttpResult<T>`, that is the only channel the caller reads. An exception thrown past it defeats the pattern and turns a handled outcome into a 500.
- That includes argument validation. No `ArgumentNullException.ThrowIfNull` or `ThrowIfNullOrWhiteSpace` inside a result-returning method: check the value and return the failure.
- Handle it where it happens, gracefully. A missing argument, a not-found row, a rejected downstream call are all results, not exceptions.
- Throwing is for a genuine programmer error in a method that has no result channel to use.

```csharp
// ❌ Throws out of a Result-returning method
public async Task<Result<Order>> CreateAsync(
    CreateOrderRequest request,
    CancellationToken cancellationToken = default
)
{
    ArgumentNullException.ThrowIfNull(request);
    …
}

// ✅ The failure comes back through the result
public async Task<Result<Order>> CreateAsync(
    CreateOrderRequest request,
    CancellationToken cancellationToken = default
)
{
    if (request is null)
    {
        return Result.Fail("Request is required.");
    }
    …
}
```

```csharp
public async Task<Result<Order>> CreateAsync(
    CreateOrderRequest request,
    CancellationToken cancellationToken = default
)
{
    if (await _client.ExistsAsync(request.Reference, cancellationToken))
    {
        return Result.Fail("Order with this reference already exists.");
    }

    var order = await _client.CreateAsync(request, cancellationToken);

    return Result.Ok(order);
}
```

## Argument validation

Guard clauses like these belong in a method that throws. In a result-returning method, return the failure instead. See Result over throwing.

```csharp
public async Task<Order> ProcessAsync(
    ProcessOrderArguments arguments,
    CancellationToken cancellationToken = default
)
{
    ArgumentNullException.ThrowIfNull(arguments);
    ArgumentException.ThrowIfNullOrWhiteSpace(arguments.Reference);
    …
}
```

## Entity hierarchies for kind variants

When a domain concept has several variants that share some fields but each carries fields the others do not need, model it as an **abstract base + sealed subclasses** rather than one entity with nullable fields that only apply to some variants.

- The base holds only the fields every variant genuinely has.
- Each sealed subclass carries only its own fields.
- The variant discriminator is an **abstract read-only property** the subclass overrides, not a settable column on the base.
- Behaviour that differs per variant goes on the base as an abstract method, so callers never `switch` on the discriminator.
- Persist with EF Core TPH.

```csharp
public abstract class NotificationBase
{
    public Guid Id { get; set; }
    public required string Recipient { get; set; }
    public DateTimeOffset SentAt { get; set; }
    public abstract NotificationChannel Channel { get; }
}

public sealed class EmailNotification : NotificationBase
{
    public override NotificationChannel Channel
        => NotificationChannel.Email;

    public required string Subject { get; set; }
    public required string HtmlBody { get; set; }
    public string? ReplyTo { get; set; }
}

public sealed class SmsNotification : NotificationBase
{
    public override NotificationChannel Channel
        => NotificationChannel.Sms;

    public required string Text { get; set; }
    public string? SenderName { get; set; }
}
```

```csharp
builder.Ignore(notification => notification.Channel);

builder.HasDiscriminator<int>(nameof(NotificationBase.Channel) + "Discriminator")
    .HasValue<EmailNotification>((int)NotificationChannel.Email)
    .HasValue<SmsNotification>((int)NotificationChannel.Sms);
```

Adding a new variant is a new subclass plus one `HasValue` line.

Pair with a strategy interface when behaviour of a service also differs per variant.

## Decorator

Layer a cross-cutting concern (caching, logging) over the real service without touching it.

```csharp
public sealed class CachedOrderService(
    IOrderService orderService,
    IDistributedCache cache
) : IOrderService
{
    public async Task<Order?> GetByIdAsync(
        Guid id,
        CancellationToken cancellationToken = default
    )
    {
        var key = CacheKeys.Order(id);
        var cached = await cache.GetStringAsync(key, cancellationToken);

        if (cached is not null)
        {
            return JsonSerializer.Deserialize<Order>(cached);
        }

        var order = await orderService.GetByIdAsync(id, cancellationToken);

        if (order is not null)
        {
            await cache.SetStringAsync(key, JsonSerializer.Serialize(order), cancellationToken);
        }

        return order;
    }
}
```

Register the real service as its concrete type, then wire the interface to the decorator.

```csharp
services.TryAddScoped<OrderService>();
services.TryAddScoped<IOrderService>(serviceProvider => new CachedOrderService(
    orderService: serviceProvider.GetRequiredService<OrderService>(),
    cache: serviceProvider.GetRequiredService<IDistributedCache>()
));
```

## Dependency injection

- Each feature registers its own services in a `DependencyInjection.cs` extension. `Program.cs` only composes the features.
- Register with `TryAdd*` (`TryAddScoped`, `TryAddSingleton`, `TryAddTransient`), so a feature added twice doesn't end up registered twice.
- Lifetimes:
  - `Singleton` for a stateless, thread-safe service.
  - `Scoped` for anything that holds per-request state or touches a `DbContext`.
  - `Transient` for a `DelegatingHandler`, see Outbound HTTP client.
- Constructor injection only. A class never pulls its dependencies from `IServiceProvider`; registration factories, like the decorator above and the strategy below, are the only place that resolves by hand.
- A singleton that needs a scoped service, such as a hosted service using a `DbContext`, takes `IServiceScopeFactory` and opens one scope per unit of work. Never inject the scoped service into the singleton directly.

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddPayments(this IServiceCollection services)
    {
        services.ConfigureOptions<PaymentOptionsConfigure>();
        services.TryAddScoped<IPaymentService, PaymentService>();

        return services;
    }
}

// Program.cs
builder.Services.AddPayments();
```

```csharp
public sealed class ReportExportService(IServiceScopeFactory scopeFactory) : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken
    )
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        …
    }
}
```

## Request-scoped strategy

Pick the implementation per request through a factory registration, with no enum and no `if`-chain in the consumer.

- The detection lives on `HttpContext` as an extension method.
- Register both concretes, then wire the interface to a factory func.
- Always resolve from the container, never `new`.
- When the variants share logic, put it in a `…Base` class with an abstract hook instead of duplicating.

```csharp
public static class HttpContextExtensions
{
    public static bool IsSiteA(this HttpContext context)
        => context.Request.Headers.TryGetValue("Origin", out var origin)
        && origin.ToString().Contains("siteA", StringComparison.OrdinalIgnoreCase);
}
```

```csharp
services.AddHttpContextAccessor();
services.TryAddScoped<SiteAContentService>();
services.TryAddScoped<SiteBContentService>();
services.TryAddScoped<IContentService>(serviceProvider =>
{
    var httpContext = serviceProvider
        .GetRequiredService<IHttpContextAccessor>()
        .HttpContext!;

    return httpContext.IsSiteA()
        ? serviceProvider.GetRequiredService<SiteAContentService>()
        : serviceProvider.GetRequiredService<SiteBContentService>();
});
```

## Outbound HTTP client

- Authentication goes in a `DelegatingHandler`, never inside the client's methods. The client codes the calls; the handler codes the credentials.
- Credentials and base addresses bind from configuration into an options class with `[Required]` on every field. `ValidateOnStart` fails the host at boot, not at the first call.
- If the token needs caching, cache it in memory in the handler. It is minor state.
  - Keep the token (or whatever the auth call returns) and a `DateTimeOffset expiresAt` field; re-fetch when expired.
  - Always set `expiresAt` to the returned expiry minus 60 seconds for safety.

```
Features/Pricing/
├── DependencyInjection.cs
├── IPricingClient.cs
├── PricingClient.cs
├── PricingAuthDelegatingHandler.cs
├── PricingOptions.cs
└── PricingOptionsConfigure.cs
```

Register the handler as transient, then attach it to the typed client.

```csharp
services.ConfigureOptions<PricingOptionsConfigure>();
services.AddOptions<PricingOptions>()
    .ValidateDataAnnotations()
    .ValidateOnStart();

services.TryAddTransient<PricingAuthDelegatingHandler>();
services.AddHttpClient<IPricingClient, PricingClient>()
    .AddHttpMessageHandler<PricingAuthDelegatingHandler>()
    .WithLogging();
```
