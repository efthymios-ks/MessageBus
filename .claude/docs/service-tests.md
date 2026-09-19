# Service tests

## What, when, how

- **What:** the whole microservice, called over HTTP or by message. Real host, DI, SQL Server and Redis; external APIs mocked.
- **When:** every main flow, critical business capabilities, authentication and authorization.
- **How:** test first, with xUnit, `WebApplicationFactory` and Testcontainers, and test names in business language. See tdd.md.
- For snapshots, files, time, waiting and parallel tests see test-techniques.md.

## Rules

- Verify the microservice end to end: the real ASP.NET Core host in-process, real HTTP requests, assertions on the responses. The real DI container, middleware pipeline and routing all run, which is what makes these tests catch registration and routing mistakes unit tests can't.
- Required for every microservice solution.
- External HTTP is mocked; infrastructure like Redis and SQL Server runs for real in containers.
- The project references the host projects so `Program` is reachable by `WebApplicationFactory`.
- One factory per host, running under a `ServiceTest` environment, which is also what selects the test transport and configuration.
- A client library the service publishes gets its own test class, with every public method exercised by at least one test.
- General edge cases, validation logic and internal helpers belong in unit tests. A service test covers an edge case only when it is a critical business capability: an error response a downstream system depends on, a fallback during a third-party outage.
- Without a Docker daemon the tests fail. Never skip them: a suite that quietly doesn't run is worse than a red one.
- These run on the Linux agents: every Testcontainers image must be a Linux image, and tests and assertions follow the same platform rules as production code, see linux-runtime.md.

## Layout

One project holding three things: the harness (host factories, containers, configuration, base class),
the mocks (HTTP responses and any service-level substitutes), and the test classes, one per feature area.

## Packages

```xml
<PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" />   <!-- WebApplicationFactory -->
<PackageReference Include="xunit" />
<PackageReference Include="Testcontainers.Redis" />                <!-- Real Redis in Docker -->
<PackageReference Include="Testcontainers.MsSql" />                <!-- Real SQL Server in Docker -->
<PackageReference Include="NSubstitute" />                         <!-- Service-level mocks -->
```

With messaging, add the shared messaging testing package for message capture, and `Testing.Toolkit` for `Polling`.

## What to mock, what to run real

| Dependency | Strategy | Why |
|---|---|---|
| ASP.NET Core host | Real (`WebApplicationFactory`) | Tests the actual middleware pipeline and routing |
| DI container | Real | Validates service registration |
| Authentication | Test handler | No dependency on an external auth provider |
| HTTP clients to external APIs | Mocked | Those services are outside our control |
| Redis | Real (Testcontainers) | Validates caching against real Redis semantics |
| Database (SQL Server) | Real (Testcontainers) | Validates persistence, including in message handlers |
| Azure App Configuration | Mocked, in-memory provider | No cloud dependency in tests |
| NServiceBus transport | Learning Transport, file-based | No broker needed, isolated per test |
| NServiceBus handlers and sagas | Real | That's the thing under test |
| Internal command handlers | Case-by-case (NSubstitute) | Mock only when their dependencies are heavy |

## The host factory

```csharp
public sealed class OrdersApiApp(
    HttpMocks httpMocks,
    ServiceMocks serviceMocks,
    string redisConnectionString
) : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("ServiceTest");

        builder.UseSetting("Logging:LogLevel:Default", "Warning");
        builder.UseSetting("AzureAppConfiguration:Endpoint", string.Empty);
        builder.UseSetting("HttpClientSettings:TimeoutSeconds", "30");
        builder.UseSetting("Redis:ConnectionString", redisConnectionString);

        builder.ConfigureTestServices(services =>
        {
            services.AddSingleton<IHttpClientFactory>(new MockHttpClientFactory(httpMocks));

            services.AddAuthentication("TestScheme")
                .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>("TestScheme", null);

            services.AddSingleton(serviceMocks.SomeDependency);
        });
    }
}
```

Use `UseSetting`, not `ConfigureAppConfiguration`: `Program` reads connection strings while it registers services, and
`ConfigureAppConfiguration` is applied too late for that.

## Authentication

`TestAuthHandler` replaces the real scheme and builds the `ClaimsPrincipal` from test headers, so the request still flows through real authorization.

```csharp
var client = App.CreateClient();
client.DefaultRequestHeaders.Add("X-Test-AccessToken", "test-token-123");
client.DefaultRequestHeaders.Add("X-Test-CustomerId", "123456789");
client.DefaultRequestHeaders.Add("X-Test-AccountId", "ACC123");
```

## HTTP mocking

Outbound calls are intercepted by a mock handler registered through a custom `IHttpClientFactory`.

Arrange registers the expected responses.

```csharp
HttpMocks.WhenGet("/api/v1/someEndpoint", new { id = 1, name = "Test" });
HttpMocks.WhenPost("/api/v1/anotherEndpoint", new { success = true });
```

Assert checks what went out.

```csharp
HttpMocks.AssertRequestHadHeader("/api/v1/someEndpoint", "x-access-token", expectedToken);
HttpMocks.AssertAllRequestsHadBearerToken(expectedToken);
```

An unmatched request returns 404 and is logged to the console, so a missing mock is obvious rather than mysterious.

## Testcontainers

Each container starts once for the whole run, the first time a test asks for it. Testcontainers removes it when the run ends.

```csharp
public static class TestContainers
{
    private static readonly Lazy<Task<RedisTestPool>> _redis = new(RedisTestPool.StartAsync);

    public static Task<RedisTestPool> Redis => _redis.Value;
}
```

Each test leases its own Redis database from the pool, and its own SQL database the same way, so tests can run in parallel.

- Clear a database when a test **leases** it, so a failed clean-up fails that test.
- Migrate one SQL template database and restore the others from its backup. That is faster than running migrations for each.
- Put back the rows that migrations seed when resetting a database.
- Redis has 16 databases unless it is started with `--databases`.
- Give every lease a timeout, so a leaked one fails the test instead of hanging the run.

## The base class

xUnit creates a new instance for every test, so everything here belongs to one test.

```csharp
public abstract class ServiceTestBase : IAsyncLifetime
{
    private RedisLease? _redis;

    protected OrdersApiApp App { get; private set; } = null!;
    protected HttpMocks HttpMocks { get; } = new();
    protected ServiceMocks ServiceMocks { get; } = new();

    public async Task InitializeAsync()
    {
        var pool = await TestContainers.Redis;
        _redis = await pool.LeaseAsync();

        App = new OrdersApiApp(HttpMocks, ServiceMocks, _redis.ConnectionString);
    }

    public async Task DisposeAsync()
    {
        if (App is not null)
        {
            await App.DisposeAsync();
        }

        _redis?.Dispose();
    }

    protected HttpClient CreateAuthenticatedClient()
    {
        var client = App.CreateClient();
        client.DefaultRequestHeaders.Add("X-Test-AccessToken", "test-token");
        client.DefaultRequestHeaders.Add("X-Test-CustomerId", "123456789");

        return client;
    }

    protected static async Task<TResponse> ReadAsync<TResponse>(HttpResponseMessage response)
    {
        var body = await response.Content.ReadAsStringAsync();

        return JsonSerializer.Deserialize<TResponse>(body, JsonOptions)!;
    }
}
```

- Dispose the host before returning its databases, because it holds their connections open.
- Send the host's logs to `ITestOutputHelper`, so a failure shows next to the test that caused it.

## Tests from acceptance criteria

Write tests **from the side of the business**, derived from the story's acceptance criteria. A product owner should recognise the test name. Purely technical assertions (a status code, a forwarded header) may stay technical.

Given a story:

> *As a logged-in customer, I can see my recent orders so that I know what is on its way.*
> - The customer sees their list of recent orders
> - Each order shows the product and delivery date
> - If the customer has no orders, they see an empty list

the test class mirrors that language:

```csharp
public sealed class RecentOrdersTests : ServiceTestBase
{
    [Fact]
    public async Task GetRecentOrders_WhenCustomerHasOrders_ShouldReturnProductAndDeliveryDate()
    {
        // Arrange
        HttpMocks.WhenGet("/api/v1/orders", new
        {
            items = new[]
            {
                new { product = "Laptop", deliveryDate = "2026-05-10" },
                new { product = "Headphones", deliveryDate = "2026-06-15" }
            }
        });

        using var client = CreateAuthenticatedClient();

        // Act
        using var response = await client.GetAsync("/v1/orders/recent");

        // Assert
        var data = await ReadAsync<OrdersResponse>(response);

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Equal(["Laptop", "Headphones"], data.Orders.Select(order => order.Product));
        Assert.All(data.Orders, order => Assert.NotEqual(default, order.DeliveryDate));
    }

    [Fact]
    public async Task GetRecentOrders_WhenCustomerHasNoOrders_ShouldReturnEmptyList()
    {
        // Arrange
        HttpMocks.WhenGet("/api/v1/orders", new { items = Array.Empty<object>() });

        using var client = CreateAuthenticatedClient();

        // Act
        using var response = await client.GetAsync("/v1/orders/recent");

        // Assert
        var data = await ReadAsync<OrdersResponse>(response);

        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.Empty(data.Orders);
    }
}
```

| Section | Responsibility |
|---|---|
| Arrange | Translate the business state into mock responses and database rows |
| Act | One HTTP request, or one message |
| Assert | Translate the business expectation into assertions |

Setup that several tests share becomes a method named after the business state, such as `ArrangeConfirmedOrder`.

## Writing a new service test

1. Start from the story's acceptance criteria, in business language where possible.
2. Create or extend the test class for that feature area, deriving from `ServiceTestBase`.
3. Name the test after the main flow: `Method_When_Should`.
4. Arrange: register an HTTP mock for every external API the endpoint calls.
5. Act: make the request with `CreateAuthenticatedClient()`.
6. Assert: status code, body, and any outbound header forwarding.
7. Run it and see it fail on its assertion, before writing the code.
8. Write the code, with unit tests for each class. See tdd.md.
9. Run the service test project.

## Messaging in service tests

Not a separate test type, but the same approach with messaging concerns layered in. The shared messaging testing package hooks the NServiceBus pipeline at three points (incoming messages, outgoing messages, handler invocations) and stores each context in a bucket keyed by scenario id. Each test is one scenario, with an id of its own.

| Component | Purpose |
|---|---|
| `RegisterServiceTestMessageCapturePipelines()` | Registers the capture behaviours |
| `ContextsCollector` | Static registry of per-scenario buckets |
| `ScenarioMessagingContextsBucket` | Thread-safe incoming / outgoing / handler contexts for one scenario |
| `Polling` | Waits for a condition or a value, because delivery is asynchronous |
| `TestableTransactionalSession` | Test double for `ITransactionalSession`, extends `TestableMessageSession` |

**MessageSpy** must live in the test assembly. NServiceBus discovers it by reflection through `INeedInitialization`, so it can't sit in a shared library:

```csharp
// MessageSpy.cs
public sealed class MessageSpyRegistrator : INeedInitialization
{
    public void Customize(EndpointConfiguration configuration)
        => configuration.RegisterServiceTestMessageCapturePipelines();
}
```

**Learning Transport** needs its own directory per test, injected by the factory:

```csharp
builder.UseSetting(
    key: "Messaging:LearningTransportDir",
    value: Path.Combine(Path.GetTempPath(), "LearningTransport", scenarioId)
);
builder.UseSetting("Messaging:ScenarioId", scenarioId);
```

**Cleanup**: release the captured contexts in `ServiceTestBase`, along with everything else:

```csharp
protected string ScenarioId { get; } = Guid.NewGuid().ToString("N");

public async Task DisposeAsync()
{
    // Standard cleanup: dispose the app, release the databases
    ContextsCollector.RemoveScenario(ScenarioId);
}
```

**Injecting messages**: `ServiceTestBase` helpers push a message into the running service:

```csharp
protected async Task SendMessageToApiAsync<TMessage>(
    TMessage message
) where TMessage : IMessage
{
    var session = App.Services.GetRequiredService<IMessageSession>();
    await session.SendLocal(message);
}

protected async Task PublishEventAsync<TEvent>(
    Action<TEvent> configure
) where TEvent : IEvent, new()
{
    var session = App.Services.GetRequiredService<IMessageSession>();
    var message = new TEvent();
    configure(message);
    await session.Publish(message);
}
```

**Asserting on messages**: poll. Never sleep, and never assert straight after the trigger:

```csharp
private static readonly PollingWait _polling = Polling
    .WithInterval(TimeSpan.FromMilliseconds(100))
    .WithTimeout(TimeSpan.FromSeconds(30));

protected Task<TMessage> WaitForSentMessageAsync<TMessage>(
    Func<TMessage, bool> predicate
) where TMessage : class, IMessage
    => _polling.WaitForValueAsync(() => ContextsCollector
        .GetOrCreateBucket(ScenarioId)
        .OutgoingMessageContexts
        .Where(context => context.Message.MessageType == typeof(TMessage))
        .Select(context => (TMessage)context.Message.Instance)
        .FirstOrDefault(predicate)
    );
```

| Call | Use when |
|---|---|
| `WaitUntilAsync(() => …)` | Something has to become true |
| `WaitForValueAsync(() => …)` | The test needs the value itself, such as a message or a row |
| `Polling.WithDuration(…).EnsureStaysTrueAsync(() => …)` | Something has to stay true for a while |

**Asserting a message was NOT sent**: wait for the handler to finish first. Otherwise the test passes only because nothing has happened yet:

```csharp
await WaitForHandledMessageAsync<OrderConfirmed>();

var bucket = ContextsCollector.GetOrCreateBucket(ScenarioId);

Assert.DoesNotContain(
    bucket.OutgoingMessageContexts,
    context => context.Message.MessageType == typeof(SomeDownstreamMessage)
);
```

`WaitForHandledMessageAsync` polls the bucket's handler contexts the way `WaitForSentMessageAsync` polls the outgoing ones.

### Full example

The only difference from an HTTP service test: the trigger is a published event, and some assertions look at captured messages.

```csharp
public sealed class OrderProcessingTests : ServiceTestBase
{
    private const string OrderNumber = "ORD-1001";

    [Fact]
    public async Task OrderConfirmed_WhenOrderIsNew_ShouldSaveOrderAndRedeemCoupon()
    {
        // Arrange
        ServiceMocks.SupplierSetup.SetupSuccessfulOrderResponse(OrderNumber);

        // Act
        await PublishOrderConfirmedAsync();

        // Assert
        await WaitForHandledMessageAsync<OrderConfirmed>();
        await WaitForSentMessageAsync<RedeemCoupon>(message => message.OrderNumber == OrderNumber);

        Assert.Equal(1, await CountOrdersAsync(OrderNumber));
    }

    [Fact]
    public async Task OrderConfirmed_WhenOrderAlreadyExists_ShouldIgnoreIt()
    {
        // Arrange
        await SaveOrderAsync(OrderNumber);

        // Act
        await PublishOrderConfirmedAsync();

        // Assert
        await WaitForHandledMessageAsync<OrderConfirmed>();

        var bucket = ContextsCollector.GetOrCreateBucket(ScenarioId);

        Assert.Equal(1, await CountOrdersAsync(OrderNumber));
        Assert.DoesNotContain(
            bucket.OutgoingMessageContexts,
            context => context.Message.MessageType == typeof(RedeemCoupon)
        );
    }

    private Task PublishOrderConfirmedAsync()
        => PublishEventAsync<OrderConfirmed>(message =>
        {
            message.OrderNumber = OrderNumber;
            message.LastName = "Doe";
        });
}
```
