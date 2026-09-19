# Entities and EF Core

## Entities

- Entities are plain classes: no EF types, no DTOs, no framework attributes.
- Mapping decisions never live on the entity: no `[Table]`, `[Column]`, `[MaxLength]`, `[Required]`. The entity type configuration owns all of it.
- Plain get/set properties: `= null!` for a required reference, `?` for a genuinely optional one.
- Relationships are spelled out both ways: the child holds `<Parent>Id` plus a navigation property, the parent holds the collection.
- A contract type is never an entity. Anything persisted is an entity, mapped to and from the wire shape at the boundary. See api-design.md.

### Optional boilerplate

Both pieces are opt-in, and the second only makes sense with the first.

- `EntityBase`: take it when the entities share an id and audit dates, and keep it to exactly that. Entities then derive from the typed one, `public class OrderProduct : EntityBase<long>`:

```csharp
public abstract class EntityBase
{
    public object Id { get; set; } = default!;
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset? ModifiedAt { get; set; }
}

public abstract class EntityBase<TKey> : EntityBase
{
    public new TKey Id
    {
        get => (TKey)base.Id;
        set => base.Id = value!;
    }
}
```

- Stamping those dates on save, from the context, with an injected `TimeProvider`:

```csharp
public override Task<int> SaveChangesAsync(
    bool acceptAllChangesOnSuccess,
    CancellationToken cancellationToken = default
)
{
    UpdateEntityDates();

    return base.SaveChangesAsync(acceptAllChangesOnSuccess, cancellationToken);
}

private void UpdateEntityDates()
{
    var utcNow = _timeProvider.GetUtcNow();
    var entries = ChangeTracker
        .Entries()
        .Where(entry
            => entry.State is EntityState.Added or EntityState.Modified
            && entry.Entity is EntityBase
        )
        .ToArray();

    foreach (var entry in entries)
    {
        var entity = (EntityBase)entry.Entity;
        switch (entry.State)
        {
            case EntityState.Added:
                entity.CreatedAt = utcNow;
                entity.ModifiedAt = null;
                break;

            case EntityState.Modified:
                entity.ModifiedAt = utcNow;
                break;
        }
    }
}
```

## The context

- One `virtual DbSet<T>` per aggregate, `virtual` so tests can substitute it, and `OnModelCreating` just calls `modelBuilder.ApplyConfigurationsFromAssembly(...)`.
- One `sealed IEntityTypeConfiguration<T>` per entity, carrying every mapping decision.
  - Be explicit about all of it: table and column names, keys, lengths, required, indexes and filters, relationships.
  - Spell out even what EF would infer on its own; leave nothing to convention.
- An `IDesignTimeDbContextFactory<>` is what a migration run uses. It builds the context without the host, reading the connection string from config with a localhost fallback.
- Registration exposes one `Add…Data(services, configuration)` registering `AddDbContext<T>` against the connection string.
- `Microsoft.EntityFrameworkCore.Design` is referenced with `<PrivateAssets>all</PrivateAssets>` so it does not leak to consumers.

## Queries

- Work with the `DbContext` and its `DbSet<T>` directly, with no repository layer over EF Core. `DbSet<T>` already is one.
- `AsNoTracking()` on every read-only query.
- Project with `Select()` to what the caller needs. Never load whole entities to use a few of their fields.
- Async all the way, passing the `CancellationToken` through.

```csharp
var orders = await _dbContext.Orders
    .AsNoTracking()
    .Where(order => order.CustomerId == customerId)
    .Select(order => new OrderSummary(order.Id, order.Status, order.CreatedAt))
    .ToArrayAsync(cancellationToken);
```

## Dapper

- Reach for Dapper where EF Core is more machinery than the job needs: a reporting query, a bulk read, a stored procedure call.
- Always parameterised. Never build SQL by concatenating or interpolating values.
- Pass the `CancellationToken` through a `CommandDefinition`. The plain overloads don't take one.

```csharp
const string sql = """
    SELECT Id, Status, CreatedAt
    FROM Orders
    WHERE CustomerId = @CustomerId
    """;

var orders = await connection.QueryAsync<OrderSummary>(new CommandDefinition(
    commandText: sql,
    parameters: new { CustomerId = customerId },
    cancellationToken: cancellationToken
));
```

## Splitting the domain across projects, one shared DbContext

When entities and their configurations live in several projects but should share a single `DbContext`, keep each module ignorant of the host's concrete context type.

- Each module exposes a `ModelBuilder` extension that applies its `IEntityTypeConfiguration<T>` classes.
- Services inside the module take `TDbContext` as a generic parameter constrained to `DbContext` and reach entities via `dbContext.Set<TEntity>()`, with no module-specific `DbSet` properties.
- The host defines one `DbContext` and composes every module's extension inside `OnModelCreating`.

```csharp
// Products module side:
public static class ProductsModelExtensions
{
    public static ModelBuilder AddProductsModel(this ModelBuilder modelBuilder)
    {
        ArgumentNullException.ThrowIfNull(modelBuilder);

        modelBuilder.ApplyConfiguration(new ProductConfiguration());
        modelBuilder.ApplyConfiguration(new ProductOptionConfiguration());

        return modelBuilder;
    }
}

internal sealed class ProductReader<TDbContext>(TDbContext dbContext) : IProductReader
    where TDbContext : DbContext
{
    private readonly TDbContext _dbContext = dbContext;

    public async Task<Product?> GetByIdAsync(
        Guid id,
        CancellationToken cancellationToken = default
    ) => await _dbContext.Set<Product>()
        .AsNoTracking()
        .FirstOrDefaultAsync(product => product.Id == id, cancellationToken);
}
```

```csharp
// Host side:
public sealed class AppDbContext(DbContextOptions<AppDbContext> options)
    : DbContext(options)
{
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        modelBuilder.AddProductsModel();
        modelBuilder.AddOrdersModel();
        modelBuilder.AddCustomersModel();
    }
}

services.AddDbContext<AppDbContext>(options => options.UseNpgsql(connectionString));
services.TryAddScoped<IProductReader, ProductReader<AppDbContext>>();
```

Entity names must be unique across the composed model.

## Concurrency

An aggregate that more than one user or handler can change at the same time gets optimistic concurrency.

- Add a `byte[] RowVersion` property and map it with `IsRowVersion()` in the configuration. SQL Server bumps it on every write. On PostgreSQL, map a `uint` property with `IsRowVersion()` instead; Npgsql binds it to the `xmin` system column.
- Where users routinely edit unrelated fields of the same row, mark only the properties whose concurrent change is a real conflict with `IsConcurrencyToken()`, so harmless edits don't reject each other.
- In a message handler, let `DbUpdateConcurrencyException` throw. The retry reloads fresh state and runs again.
- In an HTTP endpoint, return `409`, see api-design.md.

```csharp
public sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.Property(order => order.RowVersion).IsRowVersion();
    }
}
```

## Data owned by other services

- Store another service's `ExternalId` and nothing else of its data: no foreign key, no join, no copy of its tables.
- A message may reference an id your service hasn't seen yet. State arrives late, so treat that as a normal case, not corruption.
- Prefer states to deletes for anything other services reference: `Cancelled`, `Discontinued`, `Inactive`. A hard delete leaves their ids pointing at nothing.

## Rows maintained from messages

A row that a handler keeps up to date (a summary, a count, a status mirror) is recomputed from its source, never adjusted by a delta. A retry or a replay then leaves the same row.

```csharp
// ✅ Replay-safe, recomputed
summary.OrderCount = await _dbContext.Orders.CountAsync(order => order.CustomerId == customerId, cancellationToken);

// ❌ A retry counts the order twice
summary.OrderCount++;
```

## Enums in the database

- An enum column is stored as an **int**, never as a string.
- Every member that reaches the database carries an explicit value. Nothing is left to auto-increment, because those numbers *are* the stored data.
- Adding a member appends a new number; never renumber or reorder the existing ones, and never reuse a retired number.

## Migrations

- EF-generated and committed with their `.Designer.cs` and the model snapshot, never hand-edited.
- Locally they run on startup when the host is told to; deployed, the pipeline runs them.

## Caching

Caching a service's own results. For output-caching an HTTP response, see api-design.md.

- `IMemoryCache` when the service runs as a single instance, or when each instance may hold its own copy without harm. `IDistributedCache` (Redis) when every instance must see the same value.
- Cache internal models, never a request or response contract, see api-design.md.
- Every key comes from one `static CacheKeys` class, prefixed by resource so keys stay readable in Redis.
- Every entry gets an explicit expiry: absolute for data that goes stale, sliding for data kept warm by use.
- A miss is a normal path. Never assume a hit.
- Add caching as a decorator over the real service, not inside it, see csharp-patterns.md.

```csharp
public static class CacheKeys
{
    public static string Order(Guid id)
        => $"orders:{id}";

    public static string CustomerOrders(Guid customerId)
        => $"customers:{customerId}:orders";
}
```
