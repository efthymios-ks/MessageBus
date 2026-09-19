# C# performance

For a measured hot path only. Everywhere else the readable version wins. Measure first, and keep a change only when the numbers move.

## Measure first

- Benchmark with BenchmarkDotNet before optimising. Never guess the bottleneck.
- Find the real hot path with `dotnet-trace` or the Visual Studio profiler.

```csharp
[MemoryDiagnoser]
public class OrderBenchmarks
{
    [Benchmark(Baseline = true)]
    public void FindActive_Linq() { … }

    [Benchmark]
    public void FindActive_Foreach() { … }
}
```

## Allocations

- `ArrayPool<T>.Shared` for a large temporary buffer, returned in a `finally`.
- `stackalloc` for a small fixed-size buffer, under about 1 KB.
- No boxing. Don't pass a value type as `object` on a hot path.
- Pre-size a collection when the count is known.

```csharp
var buffer = ArrayPool<byte>.Shared.Rent(4096);
try
{
    …
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);
}
```

```csharp
var results = new List<Order>(expectedCount);
```

## Strings

- `AsSpan()` instead of `Substring`: a slice, not a copy.
- `StringBuilder` for a string built up in a loop.
- `string.Create()` instead of interpolation on a hot path.

```csharp
var prefix = value.AsSpan(0, 5);

var builder = new StringBuilder();
foreach (var item in items)
{
    builder.Append(item.Name).Append(',');
}
```

## Lookups

- `HashSet<T>` for an existence check, never `List<T>.Contains`.
- `TryGetValue` over `ContainsKey` plus the indexer: one lookup, not two.
- `FrozenDictionary<TKey, TValue>` / `FrozenSet<T>` for a lookup table built once and only read.

```csharp
if (_ordersById.TryGetValue(id, out var order))
{
    return order;
}
```

```csharp
private static readonly FrozenDictionary<string, int> _statusIds = new Dictionary<string, int>
{
    ["active"] = 1,
    ["cancelled"] = 2,
}.ToFrozenDictionary(StringComparer.OrdinalIgnoreCase);
```

## LINQ

- On a hot path, a `foreach` over LINQ.
- Never enumerate the same sequence twice. Materialise it once.

```csharp
var activeCount = 0;
foreach (var order in orders)
{
    if (order.Status == OrderStatus.Active)
    {
        activeCount++;
    }
}
```

## Concurrency

- `Task.WhenAll` to run a few independent calls side by side, then `await` each task for its result, never `.Result`.
- Over a collection of inputs, cap concurrency. See "Calling many async operations" in csharp-patterns.md.
- `Lazy<T>` for expensive initialisation that may never be needed.

```csharp
var ordersTask = _orderClient.GetAllAsync(cancellationToken);
var customersTask = _customerClient.GetAllAsync(cancellationToken);
await Task.WhenAll(ordersTask, customersTask);

var orders = await ordersTask;
var customers = await customersTask;
```
