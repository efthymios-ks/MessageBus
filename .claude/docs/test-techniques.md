# Test techniques

How to test the things that make tests hard to write or flaky. For what each test type covers see unit-tests.md and
service-tests.md. For the platform rules behind them see linux-runtime.md.

## Pick a technique

| You are testing | Use |
|---|---|
| A few values | Plain `Assert` |
| A large JSON, CSV, Excel, HTML or image output | [Snapshot](#snapshots) |
| Code that reads or writes files | [Temp folder per test](#files) |
| Expiry, retries, schedules | [Fake clock](#time) |
| Generated or random input | [Fixed seed](#random-data) |
| Outgoing HTTP calls | [Captured requests](#outgoing-http-calls) |
| Messages, background work | [Polling with a limit](#waiting) |
| Formatted numbers and dates | [Forced culture](#culture) |
| Reliance on how a package works inside | [Pinning test](#third-party-internals) |

## Snapshots

Compare the output with an approved file in the repo.

- **A missing baseline fails the test.** The first run writes the file, and someone reviews it before committing.
- On a mismatch, write the actual output next to the baseline as `<name>.received.<ext>`. Add `*.received.*` to `.gitignore`.
- Name the baseline after the test class and method, and keep it in a `Snapshots` folder in the test project.
- Compare structure, not text: report `orders[2].total: expected 100.50, actual 99.50`.
- Fix or remove values that change on every run: ids, dates, durations, machine names.
- Never update a baseline only to make a test pass. Review its diff like code.
- Don't use a snapshot when three assertions say it better.

| Output | Compare |
|---|---|
| JSON, XML | Parsed structure |
| CSV | Headers, then rows |
| Excel | Cell values by sheet, not the file's bytes |
| Zip | Entry names and contents, not the file's bytes |
| PDF | Extracted text, or the pages drawn as images |
| Image | Decoded pixels, with a small tolerance |

Excel and zip files can store dates, so two files with the same content may differ in bytes.

For images, bundle the fonts and record the baseline on Linux. See linux-runtime.md.

## Files

- Give every test its own folder with `Directory.CreateTempSubdirectory()`, and delete it in `Dispose`.
- Copy test files to the output, and find them from `AppContext.BaseDirectory`.
- Set file dates with `File.SetLastWriteTimeUtc`. Never wait for the clock to move.
- Sort file listings before comparing them.
- When the code only passes content along, take a `Stream` and test it in memory.

## Time

- Inject `TimeProvider`, and use `FakeTimeProvider` from `Microsoft.Extensions.TimeProvider.Testing`.
- Move time with `Advance`. Never use `Task.Delay` to reach an expiry.
- Cover the edges: just before, exactly at and just after the limit.
- Cover the days the clocks change when local time matters.

## Random data

- AutoFixture for values the test doesn't care about. See unit-tests.md.
- Pass a seeded `Random` to code that uses randomness, so a failure can be repeated.
- Assert on rules that always hold, such as a range or a total, not on one generated value.

## Outgoing HTTP calls

- Copy the method, address, headers and body as the request goes out. `HttpClient` disposes the content after the call.
- Build a new response for every call. A response shared by two calls fails on the second read.
- Cover the failures too: a timeout, a refused connection, a 500 and an invalid body.

## Waiting

- Never sleep for a fixed time. Poll until the condition holds, with a limit. Use `Polling` from `Testing.Toolkit`.
- When the limit passes, fail with what was expected and the last value seen.
- To prove that something did **not** happen, first wait for the work to finish.
- To control the order of concurrent work, use a `TaskCompletionSource` as a gate.

## Culture

Run the code under a culture with different separators, such as `el-GR`, to prove that files and APIs still use the
invariant format. Restore the previous culture in a `finally`.

## Parallel tests

- xUnit runs test classes in parallel, and the tests of one class one after another.
- Classes in the same `[Collection]` never run in parallel with each other.
- Share containers, never data. Each test leases its own database.
- Use one constant for xUnit's `MaxParallelThreads` and the size of every pool.
- Never change process-wide state in a test: environment variables, the current directory, `DefaultThreadCurrentCulture`.
- Add a test that proves isolation: at its start it finds only the seeded rows.

## Database schema

Add a test that `Database.HasPendingModelChanges()` is false. It fails when an entity changes without a migration.

## Third-party internals

Sometimes our code relies on how a package works inside, and none of our own code would show a change. An upgrade can
then break us while the build and every other test stay green. A pinning test reads the package's internals by reflection
and fails when they change.

This is an exception. Use it only when nothing simpler shows the break, in this order:

1. Rely on the public API.
2. Write a service test that fails when the behaviour changes.
3. Pin the internals.

What can be worth pinning:

- The order in which the package runs its steps, filters or handlers.
- A private member that our code reads by reflection.
- A default value that the package doesn't document.
- The name or format of something it generates, such as a key, a header or a table.

How to pin it:

- Pin only what our code relies on, not everything the package does.
- Use one test class per behaviour, `<Package><Behaviour>Tests`: `PaymentSdkStepOrderTests`.
- Make a missing type or member fail the test. Reflection returns null for both unless told otherwise.
- Prove that the test can fail. See tdd.md.
- When it fails after an upgrade, check our code first. Change the expected values only once it works with the new behaviour.

Open the class with a short comment: what we rely on, which class of ours relies on it, and what to do when the test fails.

```csharp
// RequestSigner relies on the order in which PaymentSdk runs its steps, which its public API doesn't expose.
// Nothing in our code changes when that order does, so only this test shows the break.
// If it fails, check RequestSigner against the actual order before changing the expected values.
public sealed class PaymentSdkStepOrderTests
{
    [Fact]
    public void DefaultSteps_WhenSdkIsLoaded_ShouldKeepExpectedOrder()
    {
        // Arrange
        const string typeName = "PaymentSdk.Internal.RequestPipeline";
        const string fieldName = "_defaultSteps";

        var pipelineType = typeof(PaymentSdkClient).Assembly.GetType(typeName, throwOnError: true)!;
        var stepsField = pipelineType.GetField(fieldName, BindingFlags.NonPublic | BindingFlags.Static)
            ?? throw new MissingFieldException(typeName, fieldName);

        // Act
        var steps = (IEnumerable<Type>)stepsField.GetValue(null)!;

        // Assert
        Assert.Equal(["ValidateStep", "SignStep", "SendStep"], steps.Select(step => step.Name));
    }
}
```

## Flaky tests

- A flaky test is a bug in the test or in the code. Find the cause.
- Never add a retry or a longer timeout to hide it.
- Check first: time, order, shared data, culture, line endings, platform.
