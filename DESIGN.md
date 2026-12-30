# MonoTelemetry design principles

MonoTelemetry records facts about a running system so people can ask questions they did not anticipate when they instrumented it. These principles guide design decisions. The [event specification](https://monotelemetry.io/docs/specification) defines the portable record.

## Record facts that stand on their own

An event states what was true at one point in time. Choose a name that remains accurate if the next step fails. A request can be accepted and its transaction can still roll back. Record acceptance when it happens and a committed change only once the commit succeeds.

If two actions can fail independently or occur a different number of times, consider recording them separately. This lets readers count each fact without reconstructing an operation's lifecycle.

## Preserve room for new questions

Keep the identifiers and measurements needed to interpret an event. A file can belong to a project and appear in several indexing jobs. Keeping those relationships lets someone investigate a single file, compare projects or follow one job using the same records.

Shared IDs establish associations. Interpret direction and causality using the event names, their timing and the rules of the system. Avoid requiring a single primary relationship at capture time.

The value of a signal depends on the observer. A query plan may be central to a database developer and incidental to an application developer. Decide what to model, retain, aggregate or sample by considering which questions each choice preserves, its cost and the sensitivity of the data. Select fields deliberately. Copying an entire object can expose unrelated data.

## Choose fields by how they travel

Ask who supplies a value and which later events should inherit it.

- **Body** describes this occurrence. A subsequent event supplies its own details.
- **Source** describes the emitter's origin. A receiving service supplies its own origin.
- **Context** carries shared fields through related work. Each event captures the values active when it is emitted.

A scope binds context and an emitter to a unit of work. Changing the emitter can redirect output without losing the current IDs. Adding an ID can leave routing unchanged. Keep these choices independent.

## Preserve meaning across delivery

An event may be copied, queued or replayed in a different process. Record the facts needed to interpret it in the event itself. During initial delivery, a sink may consult the original operation to enrich its own output. Save any values needed downstream in the delivered record so it remains usable after the operation ends.

An incorrect association can point an investigation at the wrong operation. The operation active when a record arrives may be unrelated to the one that produced it. When the association is uncertain, deliver the event without adding a link.

Each SDK uses its language’s conventions for field names and types. Equivalent fields have the same meaning whether the application or a library supplied them. A destination can enrich its own output without changing what other destinations receive.

## Keep integrations at the edges

Keep the shared core small and stable. Packages that share a scope or a process-wide emitter must agree on its identity. Exposing a dependency’s types through that boundary can force otherwise independent packages to upgrade together.

Keep the event model usable without a particular runtime, transport, tracing library or storage engine. Adapters translate library conventions into event fields. Sinks handle destination-specific conversion and rendering. Keep OpenTelemetry dependencies in integrations.

When one integration consumes another’s output, let the consumer own the connection. Adding an optional destination should leave the capture library’s dependencies unchanged.

Treat accepting incoming context, recording it and forwarding it as separate decisions. A transport adapter can forward trace headers without creating spans or adding protocol metadata to every event. Applications express trust boundaries through the routes and clients where they enable propagation. Correlation fields carry no authority.

## Protect the application

Instrumentation shares the application's latency, memory and failure budgets. Consider work on the calling thread, queue bounds, retries and shutdown together. Isolate destination failures so the application and other sinks can continue. Make delivery problems diagnosable without exposing event data or triggering more telemetry.
