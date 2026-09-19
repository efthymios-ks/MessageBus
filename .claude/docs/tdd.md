# Test-driven development

## What, when, how

- **What:** a way of working. A failing test comes first, then the code that makes it pass. It covers unit tests and service tests alike.
- **When:** every feature, bug fix and change in behaviour. It is mandatory. For the exceptions see [Without a test first](#without-a-test-first).
- **How:** one behaviour at a time, in short rounds of red, green and refactor.
- For what each test type covers see unit-tests.md and service-tests.md.
- For snapshots, files, time and other techniques see test-techniques.md.

## The cycle

1. **Red:** name the next behaviour, write one test for it, and run it. It must fail on its assertion, for the reason you
   expect.
   - Write no implementation until it has failed.
   - A compile error is not red. Add the missing member with an empty or wrong result, and run the test again.
   - A test that passes at once proves nothing yet. See [Tests that pass at once](#tests-that-pass-at-once).
2. **Green:** write the least code that passes, and run the whole test class.
3. **Refactor:** clean up the code and the test without adding behaviour, and run the tests again.
4. **Repeat** with the next behaviour. Keep the remaining cases as a list, not as a batch of tests written up front.

## Where to start

| Work | First test |
|---|---|
| Endpoint or message flow | A service test for the main flow. See [From service test to unit tests](#from-service-test-to-unit-tests) |
| Logic in a class | A unit test for the simplest case, then the edges |
| Bug | A test that reproduces it, seen failing before the fix |
| Refactoring | None. The existing tests are green before and after |
| Legacy code without tests | Tests that pin what the code does, before changing it. Ask first when it can't be tested as it is |
| Reliance on a package's internals | A pinning test. See test-techniques.md |

## From service test to unit tests

1. Write the service test for one acceptance criterion, and see it fail. A 404 from a missing endpoint is a valid red. A
   host or container that doesn't start is not.
2. Build each class the flow needs in its own rounds of red, green and refactor, with unit tests.
3. Run the service test again. When it is green, the criterion is met.
4. Go on to the next criterion. Edge cases and validation stay in unit tests.

## Tests that pass at once

Tests that pin existing behaviour pass on the first run. Prove that each one can fail: change the expected value, see it
fail, and change it back.

Any other test that passes at once either repeats a covered case or checks nothing. Find out which before going on.

## Without a test first

- Documentation, configuration values, generated code, and markup or styles without logic.
- A spike to learn something. Delete it, then start with a test.
- Anything else: ask first.

## Example

The delivery fee is 5. Orders from 50 ship free.

**Red**: fails with expected 0, actual 5:

```csharp
[Fact]
public void Calculate_WhenTotalReachesFreeDelivery_ShouldReturnZero()
{
    // Arrange
    var calculator = new DeliveryFeeCalculator();

    // Act
    var fee = calculator.Calculate(orderTotal: 50m);

    // Assert
    Assert.Equal(0m, fee);
}
```

**Green**: the least code that passes:

```csharp
public decimal Calculate(decimal orderTotal)
    => orderTotal >= 50m ? 0m : 5m;
```

**Refactor**: same behaviour, named values:

```csharp
private const decimal StandardFee = 5m;
private const decimal FreeDeliveryFrom = 50m;

public decimal Calculate(decimal orderTotal)
    => orderTotal >= FreeDeliveryFrom ? 0m : StandardFee;
```
