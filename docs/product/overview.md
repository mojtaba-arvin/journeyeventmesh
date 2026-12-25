# Capability overview

## Summary

JourneyEventMesh describes versioned event and customer-journey SDK primitives for privacy-aware identity linking, session/funnel/lifecycle models, event-quality checks, replay, and attribution under consumer-defined permissions.

The concept aims to provide reusable event and journey concepts for product teams while leaving consumer permissions, business-event definitions, and business outcomes under the control of each consuming product.

## Problem context

Product applications may define event envelopes, identities, sessions, funnels, and lifecycle stages differently. Analytics teams then need to reconcile these differences, assess event quality, and understand how events relate across a customer's journey.

Events may also be incomplete, malformed, duplicated, stale, or inconsistent. Replay and attribution introduce additional questions about event versions, identity permissions, ordering, and the assumptions used to connect activity.

## Capability concept

The concept is a set of versioned event and journey SDK primitives that consumers can use within their own applications and data workflows. It is not a hosted customer-data platform or data warehouse.

Consumers define their permissions, business events, and business outcomes. Identity linking and attribution must operate only within those consumer-defined permissions and purposes.

## Potential consumers

The following are hypotheses, not confirmed adopters:

- Product engineering teams.
- Product analytics and growth teams.
- Data and event-platform maintainers.
- Application developers responsible for instrumentation.
- Teams maintaining multiple products with shared event/journey concepts.

Concrete consumers, accountable maintainers, and adoption commitments remain open questions.

## Capability areas to explore

- **Versioned event envelopes:** provide consistent event context and versioning concepts.
- **Privacy-aware identity linking:** support identity relationships only under consumer-defined permissions and purposes.
- **Session models:** organize event activity into consumer-relevant sessions.
- **Funnel models:** support consumer-defined journey and funnel stages.
- **Lifecycle models:** represent relevant lifecycle concepts without imposing universal business meaning.
- **Event-quality checks:** surface malformed, incomplete, duplicate, stale, or inconsistent events.
- **Replay:** explore controlled replay behavior with explicit version and traceability semantics.
- **Attribution:** support attribution context and assumptions defined by the consumer.

These are capability themes, not a selected schema, API, identity model, algorithm, runtime, or implementation.

## Expected value hypotheses

Potential value to validate includes more consistent instrumentation, improved event quality visibility, and reusable session/journey concepts across consumers. No analytics accuracy, attribution accuracy, adoption, conversion, retention, or business outcome has been measured or established.

## Consumer-owned responsibilities

Consumers own permissions, business-event definitions, and business outcomes. The capability does not decide which events are meaningful for a particular business, what a customer identity means, or which outcome a product should optimize.

See [Capability scope and boundaries](scope.md).
