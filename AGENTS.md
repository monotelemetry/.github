# Working on MonoTelemetry

Read [DESIGN.md](DESIGN.md) for the product and architecture principles. Use each repository's own AGENTS.md for its build commands, language conventions and local constraints. Keep shared decisions here and in DESIGN.md so contributors can change them in one place.

## Decide what to change

- Start from a question a user needs to answer. Follow one example from the application call through propagation and delivery to the result a user can inspect.
- Identify where the problem arises. Check the model, public API, implementation, examples and usage before adding a new abstraction. A missing record can mean that no component emitted it, that it lost context or that delivery failed.
- Keep changes to the event format distinct from SDK defaults and deployment advice. Check the [specification](https://monotelemetry.io/docs/specification) when compatibility is at stake.

## Review an API in use

- Write a complete caller example for the proposed API and the closest existing solution. Include setup, ordinary use and cleanup. For scope changes, include nesting, a task boundary and restoration after failure.
- Explain what the new concept or entry point buys the caller. Prefer one idiomatic public path for each capability. Add an alias or a second export only when it solves a specific problem for callers.
- Build convenience entry points from public components. Verify that equivalent manual setup produces the same result. Document any required registration order. Test reversed order, missing components and invalid configuration where applicable.
- Compare the same scenario across the Go, Node.js, Python and Rust SDKs. Use each language's idioms. A reader familiar with one SDK should be able to predict the others' behavior. Make differences in capture time, concurrency and lifetime explicit.
- Check the affected SDK guides, README examples and website together. Keep implementation details local to the repository that owns them.

## Verify the result

- Run the relevant repository checks. Exercise the public interface and compare the observed result with the original fact, including a failure case when it changes the answer.
- When dependencies change, verify that a clean checkout builds without unpublished changes in neighboring repositories.
- For a release, distinguish a successful build, publication and installation. Install the published package in a clean environment and run its first example. Prefer short-lived publishing credentials and check the actual registry permissions.
- For changes to these shared files, check the links and read the guidance from an affected repository. Keep it usable by someone who has only that repository checked out.

## SDK contracts

These rules apply to MonoTelemetry SDK repositories. Standalone libraries keep their own contracts.

### Repository rules

- Do not write design documents in SDK repositories.
- Do not write unit tests. Write only integration tests that use the SDK as an external caller would, through its public API alone. Do not expose internals for testing.
- Do not write code comments except for documentation comments visible to SDK users.

### SDK documentation

- Keep each SDK’s README runnable from a fresh project. Show installation, two related events, how to verify terminal output, a task boundary, sink selection and shutdown. Link to the SDK guide for integrations.
- Use the same upload and indexing example as the other SDKs and the website. Show an explicit sink, identify fields shared across events and explain when the language captures context.
- Document caller-visible behavior at the public API. Include required imports, setup and cleanup in examples. Use only public entry points. Keep examples offline and make any required external client explicit.

### Shared interfaces

- Before adding a core interface, explain which types, state or behavior packages must share and why an integration cannot own them. Allow small amounts of duplication when the implementations can evolve independently.
- Treat types exposed by the shared core and interfaces used across packages as compatibility commitments, even when hidden from generated documentation. Check whether an upgrade could split shared scopes or process defaults across versions.
- Keep library-specific fields, callbacks and dependencies in the integration that uses them. Avoid global hooks, implicit registration and hidden metadata that change another component’s behavior.
- Prefer a stable representation with explicit units in the event model. Convert to destination types and display formats at the sink.
- Raise minimum dependency versions only for a required API, bug fix or security fix. Use lockfiles for routine updates where available.

### Fields and propagation

- Let applications choose all body field names on direct events. Renaming a field must preserve which values the SDK accepts and how it converts them. Base conversions on the value’s type. Keep format-specific field mappings in adapters.
- Explicit application fields take precedence over automatic mappings in every SDK. Fill only missing keys within each field group. Check for key presence so `""`, `false`, `0` and `null` count as supplied values wherever the field type allows them.
- Explicit replacement may overwrite a value. A nested scope may shadow inherited keys. Preserve the parent and restore its bindings when the nested scope ends.
- Resolve context and emitter bindings independently. Adding context must preserve the inherited destination. Apply filters to the destination selected for the event, including when the caller supplies an explicit parent.
- Fill related IDs from the same operation as a group. If a supplied ID conflicts, leave the entire group unchanged. Keep destination-specific IDs out of the active scope and outgoing propagation.
- When a single input permits duplicate keys, keep the last valid value and its properties. Resolve duplicates before merging the parsed input into existing fields.
- On extraction, preserve local context values and their properties. On injection, preserve existing Baggage members and their properties and append only missing members.
- Match HTTP header names case-insensitively and Baggage keys case-sensitively. If either outgoing `traceparent` or `tracestate` is present, inject neither.
- Test conflicts, nested scope restoration and repeated injection. Injecting twice must leave the same members and properties as injecting once.

### Capture and export

- Use one field mapping per SDK for capture and export. Normalize equivalent inputs to the language’s conventional names and types. Keep control fields specific to a parent operation out of its children.
- Apply the same export rules to direct events and captured records without consulting a library identifier. Do not generate or reserve `source.instrumentation`. If a value cannot populate a native field, retain it as an ordinary attribute.
- When an explicit field occupies a mapped key, discard the generated value. Do not invent a fallback key or save a hidden copy. Respect edits and deletions made before export.
- Identify when the SDK binds the emitter, captures context and reads operation fields. Test an operation that starts in one execution context and finishes in another. Check which emitter receives the record and which IDs it carries.
- A sink may link ordinary events to the operation active at emission. For captured operations and their events, use the recorded IDs. If the capture API supplies no IDs, the sink may query the original operation during initial delivery. Never infer its identity from the operation active at completion. If the association is missing or invalid, leave the destination’s trace fields empty.
- Before queuing a record, store any IDs needed downstream in the record. On replay, use only the delivered fields and respect edits and deletions.
- Compare direct and captured records before and after export. Round-trip captured records through the event format, edit or remove fields and replay them under a different active operation. Check the resulting fields and associations.

### Sink composition

- Limit enrichment, filtering and recursion suppression to the affected delivery path. Constructing an unused integration must leave other outputs unchanged. Test components individually and together. Check that an independent sink receives the same events either way.
- Apply downstream filters to the transformed event. Forward flush and shutdown through wrappers, drain shared writers once per operation and leave caller-owned resources open. Test these behaviors through the emitter.

### Delivery failures

- Report invalid configuration at setup. Isolate delivery failures so other sinks can still receive events. Emission, flushing and shutdown must complete without returning a delivery status or propagating delivery errors to callers. Preserve errors from application code.
- Follow the language’s logging conventions for exceptions and panics. When the output format permits partial records, isolate encoding failures to the affected field and preserve the remaining fields.
- Use stderr as the only diagnostic channel for delivery failures. Never route diagnostics through application loggers or telemetry sinks. Keep successful retries silent and report a failed write only after safe retries are exhausted.
- Identify the sink, failed operation and a safe reason. Distinguish encoding errors, oversized events, queue limits, closed sinks and write failures. Include the batch size when known. Never print event data, credentials, connection strings or raw driver errors.
- Limit repeated warnings to once per minute per sink and cause. Keep variable details such as batch size out of the rate limit key.
- Keep only the state needed to bound queues, drain pending writes and produce actionable diagnostics. Do not add cumulative delivery counters, public statistics, error callbacks or delivery status flags.
- Test stderr and subsequent deliveries for redaction, rate limiting and recovery without inspecting internal counters.
