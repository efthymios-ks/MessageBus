# Comments

- No comments.
  - The code carries the what and the how: names, types, small methods, tests.
- The only exception is a comment that explains something complex, or something a reader would easily miss.
  - Technical: a workaround, a hidden constraint, a third-party behaviour, a token that must not be cancelled, a package pin that looks unused.
  - Business: a rule that comes from the business and that the code alone can't make obvious.
- Delete the comment and read the code again. If nothing is lost, leave it deleted.

## Before writing one

- Rename the variable, the method or the constant until it says it.
- Extract a method or a constant whose name says it.
- Pin a business rule with a test whose name states the rule.
- Comment only what is still left unsaid.

## Never

- Restate the code below: the `if`, the `throw`, the `switch`, the `catch`, the mapping, the regex.
- Restate a name: the method, the constant, the error code, the property, the test.
- Label a group of lines: `// Validation`, `// Mapping`, `// Calls that carry personal data`.
  - Extract a method instead.
- Tell history: what the code did before, what the old system did, what it replaced.
  - "previously", "as the old system did", "instead of falling back to", "callers that predate it keep working".
- Say who uses it: the front end, a page, another service, a consumer.
  - Callers change without touching this file, so the comment goes stale.
- Describe how another system behaves, when the code already handles it.
- Explain the change: the reasoning, the design discussion, deployment steps, known gaps.
  - That goes in the PR description, the commit message or the task.
- Link to framework or library docs.
- Put a CMS item path next to its id.
  - The id is enough, the path moves.
- Use real data: customer ids, order numbers, e-mails, names.
- Tie values together with a comment.
  - Make them one constant and reference it everywhere.
- Add comments to `appsettings*.json`.

## Doc comments

- No XML docs or JSDoc on internal or private members.
- None on API contracts.
  - Describe the endpoint, its fields and their allowed values in the Swagger summary and description, see api-design.md.
- None on test classes and test methods.
- One line at most, and only on a member used outside its feature whose name can't say what it restricts.

## Tests

- `// Arrange`, `// Act`, `// Assert` and `// Act & Assert` stay, see unit-tests.md.
  - The label only, nothing after it.
- No comment on what the test name, the setup, the stub or the dates already say.
  - If the name doesn't say it, rename the test.
- A test class that pins a package's internals is the exception. It opens with a comment of up to four lines, see test-techniques.md.

## The comment that stays

- One line, two at most.
- The why, never the what.
- Evergreen: true for as long as the code stands.
  - No versions, dates, "now", "new", "for now".
- Right above the line it explains.
- `// TODO: [Ticket] Description` for deferred work, always with the ticket.

## Examples

Restates the code, drop it.

```csharp
// Skip orders that can't ship
.Where(order => CanShip(order))
```

```csharp
/// <summary>Returns null when the product has no image.</summary>
Task<string?> GetImageUrlAsync(
    Guid productId,
    CancellationToken cancellationToken = default
);
```

Says who uses it, drop it.

```csharp
/// <summary>Shown as tags on the product card.</summary>
public IReadOnlyList<string> Categories { get; init; } = [];
```

Restates the test, keep the label only.

```csharp
// Arrange: a customer with two coupons, one of them expired
```

```csharp
// Arrange
```

History instead of the rule, state the rule.

```csharp
// The old checkout refused a redemption that would leave the customer with fewer points than the
// MinimumPoints setting (500 when unset). It is a floor on the balance left after the redemption,
// unrelated to the reward's own minimum for the redemption itself.
public static class PointsBalanceFloor
```

```csharp
// A floor on the balance left after the redemption, not the reward's own minimum for the redemption itself.
public static class PointsBalanceFloor
```

An essay, keep one line of why.

```csharp
// The customer has already paid before this method runs (the payment step completed after validation),
// and the points provider exposes no compensating reversal. Every failure exit below therefore leaves the
// customer charged with nothing credited, so each is routed through PaidButNotCredited for a reconciliation trail;
// ...
var afterPayment = CancellationToken.None;
```

```csharp
// The customer has already paid, so a closed tab must not stop the crediting halfway.
var afterPayment = CancellationToken.None;
```

A business rule a reader would miss, keep it.

```csharp
// An admin joins by an invitation that must still be accepted, a viewer is added at once.
return new AddAccountUserResult { InvitationPending = true };
```

A pin that looks unused, keep it.

```xml
<!-- GHSA-6527-9fp8-r4x6: WireMock.Net brings in a vulnerable version -->
<PackageVersion Include="Microsoft.AspNetCore.WebUtilities" Version="..." />
```
