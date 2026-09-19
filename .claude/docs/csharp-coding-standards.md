# C# coding standards

## General

- Target `net10.0`, set once in `Directory.Build.props`, never per project.
- Follow `.editorconfig` strictly; don't override its formatting rules in a file.
- One class per file, filename matching the class exactly.
- Dispose what you own with `using`.
- Follow the single-responsibility principle at both class and method level, and keep the scope tight. A class that needs a long dependency list, or a method that needs deep nesting to stay readable, is doing more than one thing.
- Replace a complex conditional with a strategy or a rules object rather than growing the `if`.
- Never hardcode a value that belongs in configuration or a constant.

## Project structure

- Organise by feature, not by layer: no `Services/`, `Models/` or `Interfaces/` folders holding a slice of every feature.
- Each endpoint gets its own folder under `Endpoints/`, holding the endpoint, its request, validator and response, all named after the folder. See csharp-naming.md.
- Everything else a feature needs lives under `Features/{Feature}/`: its interface/implementation pairs, its options and its `DependencyInjection.cs`. See csharp-patterns.md.
- Contract sub-types go in `Request/` or `Response/`, see api-design.md. Add any other subfolder only when there are many related classes, not by default.

```
Endpoints/
└── CreatePayment/
    ├── CreatePaymentEndpoint.cs
    ├── CreatePaymentRequest.cs
    ├── CreatePaymentRequestValidator.cs
    ├── CreatePaymentResponse.cs
    └── Response/
        └── Receipt.cs

Features/
└── Payments/
    ├── DependencyInjection.cs
    ├── IPaymentService.cs
    ├── PaymentService.cs
    ├── PaymentOptions.cs
    └── PaymentOptionsConfigure.cs
```

## Comments

- No comments, see comments.md.

## Type design

| Scenario | Use |
|---|---|
| Immutable internal model | `record` with `init`-only or positional properties |
| Mutable internal data transfer | `record` with `set` properties |
| Small value type | `record struct` |
| Object with behaviour | `class` |

- API and message contracts are the exception: `public sealed class` with `required` properties, see api-design.md and distributed-messaging.md.
- Seal by default. Unseal only for a type actually designed for inheritance.
- Abstract classes take a `Base` suffix.

## Methods

- Arrow bodies (`=>`) for simple logic and LINQ chains. Where the arrow goes is in `coding-style.md`: its own line after a one-line signature, after the `)` of a broken parameter list, inline in property and indexer accessors.
- Four or more parameters, not counting the `CancellationToken` → take a POCO arguments type instead.
- Split a long signature across lines rather than letting it run.

## Interfaces, enums, constants

- Services, clients, mappers and processing units come as an interface/implementation pair.
- Enums instead of magic strings, constants instead of magic numbers.
- Enum values start at **1**, never 0. A 0 is indistinguishable from an unset value.
- An enum that gets persisted has every member's value written out explicitly, and is stored as an int. See data.md.

## Examples

```csharp
public sealed class OrderService(
    IOrderClient orderClient,
    ILogger<OrderService> logger
) : IOrderService
{
    private readonly IOrderClient _orderClient = orderClient;
    private readonly ILogger _logger = logger;
}
```

```csharp
public sealed record OrderSummary(
    Guid Id,
    OrderStatus Status,
    DateTimeOffset CreatedAt
);
```

```csharp
public IReadOnlyList<OrderSummary> GetConfirmed(IEnumerable<Order> orders)
    => orders
        .Where(order => order.Status == OrderStatus.Confirmed)
        .Select(order => new OrderSummary(order.Id, order.Status, order.CreatedAt))
        .ToList();
```

```csharp
public sealed record CreateOrderArguments(
    Guid CustomerId,
    string ProductCode,
    int Quantity,
    DateTimeOffset RequestedAt
);

public Task<Order> CreateAsync(
    CreateOrderArguments arguments,
    CancellationToken cancellationToken = default
)
```

```csharp
public enum OrderStatus
{
    Pending = 1,
    Confirmed = 2,
    Cancelled = 3,
}
```

```csharp
// Default: sealed
public sealed class OrderService : IOrderService { … }

// Designed for inheritance: abstract, Base suffix
public abstract class NotificationHandlerBase<TMessage> : IHandleMessages<TMessage> { … }
```
