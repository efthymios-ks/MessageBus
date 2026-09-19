# Distributed messaging

## Message types

| Type | Direction | Transport | Naming |
|---|---|---|---|
| Query | one → one | queue | imperative: `GetOrderDetails` |
| QueryReply | back to the requester | reply-to queue | the query plus `Reply` |
| Command | one → one | queue | imperative: `SendOrderConfirmationSms` |
| CommandReply | back to the sender | reply-to queue | the command plus `Reply` |
| Event | one → many | topic | past tense: `OrderPlaced` |

- A query is read-only. Anything with a side effect is a command.
- Commands and queries have exactly one receiver. An event has as many as subscribe to it.
- Messages stay lightweight: identifiers or a few minimal fields.
  - No data that can go stale, such as entity snapshots. The handler fetches what it needs when it runs.
  - No large buffers, such as a file or image `byte[]`. The handler calls an endpoint of the service that owns the data.
- Messages are immutable once sent. Changing a shape means a new version.

## Changing a message contract

Senders and receivers deploy separately, and queued messages keep the shape they were sent with. Every change has to work in both directions.

- **Additive only.** A field added to a published contract is optional, not `required`. Senders that haven't redeployed and queued messages don't carry it.
- Never rename a field, change its type, or change what it means.
- A change that isn't additive is a separate message type. Run both until every consumer has moved, then retire the type it replaces.
- Deploy the side that handles both first.
  - Command: the receiver before the senders.
  - Event: the subscribers before the publisher.

## Service types

- A **domain** service owns a bounded context and its business logic.
- A **technical** service is a reusable capability with no business logic of its own, such as Email or SMS.
- The message belongs to the service that handles the command or raises the event, never to the caller.
  - A technical service owns and publishes the command contracts others send it.

## What may talk to what

| From → To | Event | Query | Command |
|---|---|---|---|
| Domain → Domain | ✅ | ✅ | ❌ |
| Domain → Technical | ❌ | ✅ | ✅ |
| Technical → Domain | ✅ proactive notifications only | ❌ | ❌ |
| Technical → Technical | ❌ | ❌ | ❌ |

- A domain service never tells another domain service what to do.
  - It publishes an event and lets the other side decide how to react.
  - It sends a query when it only needs data.
- Ask for a technical capability explicitly, with a command or a query.
  - A technical service never subscribes to a domain event. That would make it depend on a contract it doesn't own.
- A technical service replies, or publishes something that genuinely happened to it (`EmailBounced`, `SmsDeliveryFailed`). It never commands or queries a domain service.

```csharp
// Domain service: publish the domain event, without knowing who listens
await context.PublishAsync(new OrderConfirmed { OrderId = order.ExternalId });

// And send the technical work explicitly, using contracts those services own
await context.SendAsync(new SendOrderConfirmationEmail { OrderId = order.ExternalId });
await context.SendAsync(new SendOrderConfirmationSms { OrderId = order.ExternalId });
```

```csharp
// ❌ Technical service subscribing to a domain event
public sealed class OrderConfirmedEmailHandler : IMessageHandler<OrderConfirmed>

// ❌ Domain telling another domain what to do
await context.SendAsync(new ReserveInventory { OrderId = order.ExternalId });

// ✅ Publish and let the other domain react
await context.PublishAsync(new OrderConfirmed { OrderId = order.ExternalId });
```

## Messaging or a client call

The choice is about who needs an answer and when.

- Use a **message** when the work belongs to someone else and can complete later.
  - Notifications, generation, dispatch.
  - Anything that must survive a restart, retry safely, or fan out.
- Use the callee's **published API client** when an open HTTP request can't be answered without the data.
- Never hand-roll an HTTP call to another service.
- Never use an HTTP call to trigger work that should be a command. A queued command retries on its own, an HTTP call fails with the request.

## Core rules

- One endpoint per service. The endpoint name is the queue name.
- **Aim to make every handler idempotent.** Delivery is at-least-once, and a retry replays the message.
  - Where that isn't possible, it's a deliberate decision, not an oversight. See Idempotency.
- Use a **transactional outbox**, so the database write and the message dispatch commit together or not at all.
  - Prefer the messaging library's built-in outbox to hand-rolling one.
- Configure and watch the **dead letter queue**. A message nobody looks at is a silent failure.
- Use a **saga** for a workflow that spans services or waits on replies, not a chain of handlers each guessing the state.
  - Don't overdo it: a simple query or command plus its reply stays a plain handler, not a saga.
- Accept **eventual consistency**. State arrives late, and the read side has to tolerate that.

```csharp
// Inside the handler's transaction: both land or neither does
await _dbContext.SaveChangesAsync(context.CancellationToken);
await context.PublishAsync(new OrderConfirmed { OrderId = order.ExternalId });
```

## Idempotency

The messaging library retries a failed message on its own, first at once, then with a delay. Both counts are configurable per endpoint.

So every handler sees the same message more than once, whether or not it was written for it.

Pick one of three, in this order of preference:

- **Guard before acting.** Check whether the work is already done and return.
- **Isolate the non-idempotent step** into its own command, so its handler owns the check on its own.
- **Disable retries** only where a retry would do real harm and a guard genuinely isn't possible.

```csharp
public sealed class SendEmailHandler : IMessageHandler<SendOrderConfirmationEmail>
{
    public async Task Handle(SendOrderConfirmationEmail message, IMessageContext context)
    {
        if (await _emailLog.AlreadySentAsync(message.OrderId))
        {
            return;
        }

        await _emailService.SendAsync(message.OrderId, context.CancellationToken);
        await _emailLog.RecordAsync(message.OrderId);
    }
}
```

```csharp
// ❌ Charging inline, a retry double-charges
await _paymentService.ChargeAsync(message.OrderId);

// ✅ Isolate it, ProcessPaymentHandler owns the guard and is safe to re-send
await context.SendAsync(new ProcessPayment { OrderId = message.OrderId });
```

When a third-party API accepts an idempotency key, send the message's `ExternalId`. A retry is then deduplicated on their side too.

## Message order

Delivery order is not guaranteed. Retries, delayed retries and competing consumers all reorder messages.

Never write a handler that assumes one message arrives before another.

- A saga that needs two messages is started by **either** of them and acts once both have arrived.
- A handler whose prerequisite hasn't landed yet throws, and the delayed retry picks it up once it has.
- A late message still acts on fresh data, because it carries identifiers and the handler fetches the current state.

## No loose ends

A flow that waits on another service always finishes. No message flow, DB record or saga is left hanging.

- **Always reply.** When the sender expects a reply, answer on every expected exit, success or error.
  - An expected error is a reply, not an exception.
- **Always time out.** Every saga step that waits on a reply has a timeout.
  - Unexpected failures land in the dead letter queue and never reply. The timeout is what closes them.
  - A simple query or command plus its reply gets no saga just for the timeout.
- **Always end in a terminal state:** `Completed`, `Failed` or `Compensated`. A flow never stops at `Pending`.
- **Clean up on failure.** On an error reply or a timeout, compensate what already happened and move the record to its terminal state. No orphaned rows.
- **Ignore late replies.** A reply that arrives after the timeout finds a terminal state and does nothing.
- **Deadlines are timeouts.** A hold that expires or a payment due within 24 hours is a saga timeout, never a scheduled job scanning for expired rows.

```csharp
// ✅ An expected error is a reply
if (recipient.MobileNumber is null)
{
    await context.ReplyAsync(new SendSmsReply { Succeeded = false, Error = SmsError.NoMobileNumber });
    return;
}
```

## Identifiers

- An entity whose id crosses a service boundary (a message, an API response, a webhook, a URL) carries two:
  - `long Id`: the internal primary key, never leaves the service.
  - `Guid ExternalId`: the only id that appears anywhere outside.
- Internal-only entities keep a single key. Don't add an `ExternalId` nothing external uses.
- **The producer mints the `ExternalId`** before sending, and persists its own row with it.
  - Never wait for a downstream service to generate an id and echo it back. Until the reply lands, nobody could query the producer's row.

```csharp
public sealed class RefundRequest
{
    public long Id { get; set; }                       // Internal PK
    public Guid ExternalId { get; set; }               // Producer-minted, used in messages
    public RefundStatus Status { get; set; }           // Pending → Completed / Failed / Compensated
    public DateTimeOffset? StatusChangedAt { get; set; }
}

var request = new RefundRequest { ExternalId = Guid.NewGuid(), … };
await _dbContext.RefundRequests.AddAsync(request, context.CancellationToken);
await _dbContext.SaveChangesAsync(context.CancellationToken);

await context.SendAsync(new ProcessRefund { RefundExternalId = request.ExternalId });
```

## Workflow status

Audit dates don't tell you whether the work finished. Give the workflow its own field.

- **Two states**: one nullable `DateTimeOffset?` is enough: `ProcessedAt`, `SentAt`, `CompletedAt`. Null means pending.
- **More than two**: a `Status` enum plus `DateTimeOffset? StatusChangedAt`, updated together on every transition.
- A flow that can fail or time out has more than two states, so use the enum. Its values include `Failed` and `Compensated`, not just `Completed`.
- `CreatedAt` / `ModifiedAt` stay what they are: audit columns.
- Naming follows the `At` / `On` convention, see csharp-naming.md.
