# C# formatting

Multiple rules can apply to one case, but at least one always does.

## Parameter lists

Break across lines when any one is true: 3+ parameters; any parameter has a long or generic type; signature includes `CancellationToken` or `= default`; signature has a `where` constraint; full signature exceeds ~100-120 columns.

When broken:
- `(` stays on the signature line.
- Each parameter on its own line, 4-space indent.
- `)` on its own line, aligned with the signature keyword.
- An expression body's `=>` follows that `)` on the same line, see [Expression-bodied members](#expression-bodied-members).
- No trailing comma.

Public methods take `CancellationToken cancellationToken = default`. Internal and private methods take `CancellationToken cancellationToken` without a default.

Generic type parameters stay on the same line as the signature. Always descriptive, `T`-prefixed: `TMessage`, `TCommand`, `TTransport`, never bare `T`, `U`, `V`.

A single `where` constraint sits on the same line as `)`. Multiple constraints stack below it, one per line.

```csharp
public static async Task<BulkResult> ExecuteAsync<TEntity>(
    BulkConfiguration<TEntity> config,
    SqlConnection connection,
    SqlTransaction? transaction,
    CancellationToken cancellationToken = default
) where TEntity : class
```

```csharp
public static IServiceCollection AddRuleProvider<TRuleContext, TRuleProvider>(
    this IServiceCollection services,
    ServiceLifetime lifetime = ServiceLifetime.Scoped
)
    where TRuleContext : class
    where TRuleProvider : class, IRuleProvider<TRuleContext>
```

```csharp
private async Task PruneAsync(
    CancellationToken cancellationToken
)
```

## Call arguments

Break across lines when any one is true: 3+ arguments; any argument is non-trivial (nested call, lambda block, long literal); full call exceeds ~100-120 columns.

When broken, every argument becomes named (`param: value`), each on its own line. `)` on its own line, always, including when the single argument is a lambda whose body wraps. No trailing comma. The `)` carries the trailing `;` or chains into the next `.Call()`.

```csharp
services.TryAdd(new ServiceDescriptor(
    serviceType: typeof(IRuleProvider<TRuleContext>),
    implementationType: typeof(TRuleProvider),
    lifetime: lifetime
));
```

Short calls stay inline, positional:

```csharp
var plan = OperationPlanner.Plan(config, metadata);
```

## Method chains

Break when the chain has 3+ calls or exceeds ~100 columns. Receiver on its own line. Each call on its own line with a leading `.`, indented 4 spaces from the receiver. The terminal operator (`.ToList()`, `.FirstOrDefault()`) gets its own line.

Suffix operators `?` and `!` stick to the end of the expression they apply to, never on the next line.

```csharp
=> AppDomain.CurrentDomain
    .GetAssemblies()
    .Select(assembly => assembly.GetCustomAttribute<CollectionBehaviorAttribute>())
    .FirstOrDefault(attribute => attribute is not null)?
    .MaxParallelThreads
    ?? DefaultMaxParallelThreads;
```

```csharp
var match = names
    .Where(name => name.EndsWith(suffix, StringComparison.Ordinal))
    .OrderBy(name => name.Length)
    .FirstOrDefault();
```

LINQ uses method syntax only, never query syntax. `[.. source.Chain()]` is preferred over `.ToList()` / `.ToArray()` in initializer contexts.

```csharp
=> [.. ItemsOf(typeof(TTarget)).Cast<TTarget>()];
```

## Lambdas

Single-param, single-expression: no parens. Multi-param: parens required. Block body uses Allman braces, reserved for multi-statement callbacks. The no-op configuration callback is `_ => { }`.

Parameter names are always descriptive (`message`, `handlerType`, `property`, `failure`), never single letters, except the discard `_`.

```csharp
.Where(property => property.CanRead)
```

```csharp
services.Configure<CatalogDbContext>(options =>
{
    options.UseSqlite(connectionString);
    options.EnableDetailedErrors();
});
```

A lambda inside a call that wraps keeps its parameter and `=>` on the same line as the enclosing call; the body wraps one indent deeper.

```csharp
.SelectMany(handlerType => handlerType
    .GetInterfaces()
    .Where(iface => iface.IsGenericType)
    .Select(iface => iface.GetGenericArguments()[0]))
```

## Expression-bodied members

- **Declarations** (methods, properties, indexers, operators, local functions, constructors) whose signature fits on one line: `=>` on its own line, 4-space indent, body following. Even for one-liners.
- **Declarations with a broken parameter list**: `=>` follows the closing `)` on the same line, `) => body`.
- **Accessors inside a property or indexer block** (`get =>`, `set =>`, `init =>`): `=>` inline when the whole accessor fits on one line.
- A ternary or chain in the body gets one more indent level.

```csharp
// Property arrow body: on its own line
public bool IsFailure
    => !IsSuccess;

// Method arrow body: on its own line, even for one-liners
public static Result Ok()
    => _ok;

// Constructor arrow body: on its own line
public Thing(string name)
    => _name = name;

// Accessors inside a property block: inline
public int Count
{
    get => _count;
    set => _count = value;
}

// Body wraps: arrow on its own line, ternary indented one more
public IOperationBinding GetByClrType(Type operationClrType)
    => _byClrType.TryGetValue(operationClrType, out var binding)
        ? binding
        : throw new DeferredTransactionRegistrationException(...);

// Broken parameter list: arrow follows the closing paren
public async Task<Order?> GetAsync(
    Guid id,
    CancellationToken cancellationToken = default
) => await _client.FetchAsync(id, cancellationToken);
```

## Boolean conditions

Break when the condition exceeds the width budget or has 3+ clauses.

Operators lead on the next line, all at the same indent for vertical alignment. Each operand on its own line. The condition's `)` always on its own line, never trailing the last operand. Extra parens for precedence grouping (`&&` within `||`).

```csharp
if (parameterType is null
    || !parameterType.IsGenericType
    || parameterType.GetGenericTypeDefinition() != typeof(ApiEnum<>)
)
{
    return;
}
```

```csharp
catch (Exception exception) when (canRetry
    && retries < config.MaxRetries
    && RetryPolicy.IsTransient(exception)
    && !cancellationToken.IsCancellationRequested
)
```

A nested group indents its body one level deeper, and its closing `)` aligns with the leading operator of the line that opened it, so the paren obviously belongs to that operator.

Inside a lambda, the parameter goes on its own line, `=>` on the next line leading, operators remain leading.

```csharp
query = query.Where(failure
    => failure.MessageId.Contains(needle)
    || failure.CorrelationId.Contains(needle)
    || (failure.CausationId != null
        && failure.CausationId.Contains(needle)
    )
);
```

## Ternaries

Short ternaries stay inline. Long ones break with `?` and `:` leading on their own lines, 4-space indent under the subject.

```csharp
saga.StateObject = existing is null
    ? NewState(saga.StateType, correlationId)
    : SagaStateSerializer.Deserialize(existing.State, saga.StateType);
```

## Control flow

Prefer independent `if` guards with blank lines between, not chained `else if`. Favor early returns over deep nesting. `else if` chains are reserved for genuinely exclusive branches.

```csharp
if (operation.Parameters is null)
{
    return;
}

if (handler is null)
{
    throw new InvalidOperationException("Handler not registered");
}

if (!context.IsEnabled)
{
    return;
}
```

## Switch expressions

`=>` leads each arm. Trailing comma on every arm, including the last. `_ => ...` comes last. Property patterns preferred for compound checks.

```csharp
var text = candidate switch
{
    JsonValue value when value.TryGetValue<string>(out var stringValue) => stringValue,
    JsonObject wrapper => GetWrappedString(wrapper),
    _ => null,
};
```

## Trailing commas

- No on parameter lists, method call arguments, and positional record primary constructor parameters.
- Yes on multi-line object initializers, switch expression arms, and collection expressions.

## Blank lines

- Between guard clauses and the real body.
- Before every `return` (unless the method is a one-liner).
- Between methods.
- Between logical paragraphs inside a method.
- Between independent `if` guards.
- Between semantically distinct groups in a fluent builder chain.

## Guard clauses

Use `ArgumentNullException.ThrowIfNull(x)` and `ArgumentException.ThrowIfNullOrEmpty(x)`. Never the manual `if (x is null) throw new ArgumentNullException(nameof(x))` form. Guards go on the first lines of a public method, followed by a blank line before the real body.

```csharp
public async Task<FailurePage> ListAsync(
    FailureFilter filter,
    CancellationToken cancellationToken = default
)
{
    ArgumentNullException.ThrowIfNull(filter);

    var query = Filtered(filter);
    ...
}
```

## Attributes

Each attribute on its own line, directly above its target, same indent. Multi-argument attributes stay inline internally, never broken across lines.

```csharp
[Theory]
[InlineData(1, "one")]
[InlineData(2, "two")]
[InlineData(3, "three")]
public void ToWord_WhenNumberIsKnown_ShouldReturnItsWord(int number, string expected)
{
    ...
}
```

## Fluent builder chains

Semantically distinct groups separated by a blank line, with no `// comment` label (comments.md). Nested configure lambdas follow the chain rules: receiver on its own line, leading `.`, closing `)` on its own line.

```csharp
services
    .AddMessaging()
    .WithEntityFrameworkCorePersistence<AppDbContext>()

    .WithReceiver(receiver => receiver
        .WithMaxConcurrentMessages(10)
        .WithPrefetchCount(50)
    )

    .WithOutbox()
    .WithPollingInterval(TimeSpan.FromSeconds(5));
```

## Null-check patterns

Use `is { } x` to combine non-null with capture.

```csharp
if (filter.Status is { } status)
{
    query = query.Where(failure => failure.Status == status);
}

if (filter.EndpointName is { Length: > 0 } endpointName)
{
    query = query.Where(failure => failure.EndpointName == endpointName);
}
```
