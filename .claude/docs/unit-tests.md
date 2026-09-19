# Unit tests

## What, when, how

- **What:** one class, in memory, with its dependencies mocked. No network, database, container or real clock.
- **When:** business logic, branches, mapping, validation, error handling and edge cases. The baseline for every project, regardless of size, covering **almost all code**.
- **How:** test first, with xUnit, NSubstitute and AutoFixture. See tdd.md.
- A test that needs the host, a container or real HTTP is a service test. See service-tests.md.
- For snapshots, files, time and random data see test-techniques.md.
- They run on the Linux agents too: explicit `CultureInfo`, no literal `\` in paths, sources saved as UTF-8. See linux-runtime.md.

## Layout

Mirror the source: one folder per project, then that project's own structure inside it. One test class per production class.

A test that pins a package's internals has no production class to mirror. It gets a class of its own, see test-techniques.md.

## Packages

```xml
<PackageReference Include="xunit" />
<PackageReference Include="NSubstitute" />       <!-- Mocking -->
<PackageReference Include="AutoFixture" />       <!-- Test data generation -->
```

With messaging, add `NServiceBus.Testing` for `TestableMessageHandlerContext` and `TestableMessageSession`.

Where a test needs an `HttpClient`, write a small `MockHttpMessageHandler` that returns the response you need. Don't add an HTTP mocking package.

## Naming

- Test class: `<Class>Tests`, such as `OrderServiceTests`, `RedeemCouponHandlerTests`.
- Test method: `Method_When_Should`, such as `HandleAsync_WhenRequestIsValid_ShouldReturnResult`, `HandleAsync_WhenInputIsEmpty_ShouldThrowArgumentException`.
  - Say what is thrown or returned. `ShouldThrow` alone is not enough.
- Mocks get descriptive names (`mockHttpMessageHandler`, `mockAuthService`) and are built in the constructor when several tests share them.
- Const values for test tokens and other fixed data.

## The pattern

Arrange-Act-Assert, each section labelled and separated by a blank line. Where two phases collapse
into one statement (the call under test written inside an `Assert.Throws`), the label says so:
`// Act & Assert`.

```csharp
// Arrange
var mockService = Substitute.For<IMyService>();

// Act
var result = await sut.HandleAsync(request, CancellationToken.None);

// Assert
Assert.NotNull(result);
```

## Test data

AutoFixture fills in what the test doesn't care about, so a new property on a request breaks no tests.

```csharp
private readonly Fixture _fixture = new();

[Fact]
public async Task CreateAsync_WhenReferenceIsEmpty_ShouldReturnFailure()
{
    // Arrange
    var request = _fixture.Build<CreateOrderRequest>()
        .With(order => order.Reference, string.Empty)
        .Create();

    // Act
    var result = await _orderService.CreateAsync(request, CancellationToken.None);

    // Assert
    Assert.False(result.IsSuccess);
}
```

- Set by hand every value the assertion depends on.
- Assert against the generated object, never against a guessed value.

## Parameterised tests

- `[Theory]` with `[InlineData]` for a handful of simple values.
- `[MemberData]` pointing at a `TheoryData<…>` property when the cases are objects, or several tests in the class reuse them.
- `[ClassData]` with a `TheoryData<…>` subclass when test classes share the same cases.

```csharp
[Theory]
[InlineData(OrderStatus.Pending, false)]
[InlineData(OrderStatus.Confirmed, true)]
[InlineData(OrderStatus.Cancelled, false)]
public void IsConfirmed_WhenStatusVaries_ShouldMatchStatus(OrderStatus status, bool expected)
{
    // Arrange
    var order = new Order { Status = status };

    // Act
    var result = order.IsConfirmed();

    // Assert
    Assert.Equal(expected, result);
}
```

```csharp
public static TheoryData<CreateOrderRequest, string> InvalidRequests
    => new()
    {
        { new CreateOrderRequest { Reference = string.Empty }, "Reference is required." },
        { new CreateOrderRequest { Reference = new string('x', 256) }, "Reference exceeds maximum length." },
    };

[Theory]
[MemberData(nameof(InvalidRequests))]
public async Task CreateAsync_WhenRequestIsInvalid_ShouldReturnFailure(
    CreateOrderRequest request,
    string expectedError
)
{
    // Act
    var result = await _orderService.CreateAsync(request, CancellationToken.None);

    // Assert
    Assert.False(result.IsSuccess);
    Assert.Equal(expectedError, result.Error);
}
```

## What to cover

- The happy path.
- Error handling and edge cases.
- Authentication and authorization logic.
- The points where external calls are made.
- Request validation.

## Rules

- Tests MUST cover the functionality being implemented, not a sample of it.
- Mock setups and assertions state the actual arguments passed. `Arg.Any<T>()` is for negative assertions only, proving a call never happened.
- Every project, whatever its size, has sufficient tests. There is no exception to this.

## Message handlers

A handler test is an ordinary unit test. Instantiate the handler with mocked dependencies and drive it with `TestableMessageHandlerContext`. No transport involved.

```csharp
public sealed class RedeemCouponHandlerTests
{
    private readonly IRewardsClient _client;
    private readonly RedeemCouponHandler _handler;

    public RedeemCouponHandlerTests()
    {
        _client = Substitute.For<IRewardsClient>();
        _handler = new RedeemCouponHandler(_client);
    }

    [Fact]
    public async Task Handle_WhenMessageIsValid_ShouldCallRedeemCoupon()
    {
        // Arrange
        var context = new TestableMessageHandlerContext();
        var message = new RedeemCoupon
        {
            OrderNumber = "ORD-1001",
            LastName = "Doe",
            PromoCode = "SUMMER2026"
        };

        // Act
        await _handler.Handle(message, context);

        // Assert
        await _client.Received(1).RedeemCouponAsync(
            request: Arg.Is<RedeemCouponRequest>(request
                => request.OrderNumber == "ORD-1001"
                && request.LastName == "Doe"
                && request.PromoCode == "SUMMER2026"
            ),
            cancellationToken: context.CancellationToken
        );
    }

    [Fact]
    public async Task Handle_WhenMessageHasNoItems_ShouldPassNullItems()
    {
        // Arrange
        var context = new TestableMessageHandlerContext();
        var message = new RedeemCoupon { OrderNumber = "ORD-1001", Items = null };

        // Act
        await _handler.Handle(message, context);

        // Assert
        await _client.Received(1).RedeemCouponAsync(
            request: Arg.Is<RedeemCouponRequest>(request => request.Items == null),
            cancellationToken: context.CancellationToken
        );
    }
}
```

- Instantiate the handler directly with mocked dependencies.
- Assert on `context.SentMessages`, `context.PublishedMessages` or `context.RepliedMessages` when it dispatches, and on the mocks when it calls out.
- Cover the awkward inputs too: null collections, empty values, cancellation.

## Sagas

```csharp
public sealed class OrderFulfillmentSagaTests
{
    [Fact]
    public async Task Handle_WhenFulfillmentIsInitiated_ShouldSendValidatePayment()
    {
        // Arrange
        var saga = new OrderFulfillmentSaga();
        var context = new TestableMessageHandlerContext();
        var message = new InitiateOrderFulfillment { ExternalId = Guid.NewGuid() };

        // Act
        await saga.Handle(message, context);

        // Assert
        var sent = Assert.Single(context.SentMessages);
        var command = Assert.IsType<ValidateOrderPayment>(sent.Message);
        Assert.Equal(message.ExternalId, command.ExternalId);
    }

    [Fact]
    public async Task Handle_WhenPaymentIsValidated_ShouldComplete()
    {
        // Arrange
        var saga = new OrderFulfillmentSaga { Data = new OrderFulfillmentSagaData() };
        var context = new TestableMessageHandlerContext();
        var message = new OrderPaymentValidated { ExternalId = Guid.NewGuid() };

        // Act
        await saga.Handle(message, context);

        // Assert
        Assert.True(saga.Completed);
    }
}
```

- Instantiate the saga directly, and set `saga.Data` when the message under test isn't the one that starts it.
- Walk the whole lifecycle across tests: the starting message, each follow-up, and completion.

## Endpoints that send messages

```csharp
public sealed class MyEndpointTests
{
    private readonly TestableMessageSession _messageSession = new();
    private readonly MyEndpoint _endpoint;

    public MyEndpointTests()
    {
        _endpoint = Factory.Create<MyEndpoint>(_messageSession);
    }

    [Fact]
    public async Task HandleAsync_WhenRequestIsValid_ShouldSendCommandLocally()
    {
        // Arrange
        var request = new MyRequest { OrderId = "ORD-123" };

        // Act
        await _endpoint.HandleAsync(request, CancellationToken.None);

        // Assert
        var sent = Assert.Single(_messageSession.SentMessages);
        var command = Assert.IsType<ProcessOrder>(sent.Message);
        Assert.Equal("ORD-123", command.OrderId);
    }
}
```

- Inject `TestableMessageSession` into the endpoint and assert on its `SentMessages` or `PublishedMessages`.
