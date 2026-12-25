# Capability scope and boundaries

## Scope statement

JourneyEventMesh explores versioned event and customer-journey SDK primitives for privacy-aware identity linking, session/funnel/lifecycle models, event-quality checks, replay, and attribution under consumer-defined permissions.

This document defines capability themes and boundaries to validate. It is not a schema, API, identity-model, architecture, or implementation specification.

## Included capability themes to validate

### Versioned event envelopes

- Provide reusable event context and versioning concepts for consumer applications.
- Preserve event source and relevant time context.
- Make schema/contract version and compatibility expectations explicit once validated.
- Distinguish original event data from normalized or derived context.
- Make malformed, incomplete, or unsupported event versions visible.

### Privacy-aware identity linking

- Support identity relationships only under consumer-defined permissions and purposes.
- Preserve the consumer's authority over identity semantics and permission scope.
- Avoid implying a universal identity graph or cross-consumer identity-sharing authority.
- Make missing, withdrawn, or insufficient permission explicit.
- Validate how identity relationships are corrected, expired, or removed.

### Session, funnel, and lifecycle models

- Provide reusable concepts for sessions, funnels, and lifecycle stages.
- Let consumers define business meaning, event selection, and outcome semantics.
- Preserve relevant event and version context.
- Avoid imposing universal journey definitions across unrelated products.

### Event-quality checks

- Surface malformed, incomplete, duplicate, stale, or inconsistent event data.
- Make event-quality results traceable to the relevant event and contract version.
- Distinguish quality warnings from business conclusions.
- Validate ordering, deduplication, and idempotency expectations with consumers.

### Replay

- Explore controlled replay of event data.
- Preserve the context needed to understand what is being replayed and why.
- Validate duplicate handling, ordering, version compatibility, and downstream side effects.
- Avoid implying that replay is automatically safe for every consumer workflow.

### Attribution

- Support attribution context under consumer-defined rules and permissions.
- Make assumptions and limitations visible.
- Avoid presenting attribution as a universal or objectively correct business outcome.
- Leave attribution definitions and business decisions with the consumer.

## Explicit exclusions and unresolved boundaries

- **Hosted CDP:** the concept is not a hosted customer-data platform.
- **Data warehouse:** it is not a data warehouse or storage destination for all customer events.
- **Complete analytics platform:** it does not define a universal analytics product or business-metrics layer.
- **Universal identity graph:** no cross-consumer identity authority or unrestricted identity linking is implied.
- **Consumer business logic:** business-event definitions and outcomes remain consumer-owned.
- **Permission authority:** consumers define permissions and purposes; the SDK does not override them.
- **Distribution commitment:** supported runtimes, package ownership, and distribution details remain unresolved.
- **Architecture commitment:** no event schema, API, identity model, storage, provider, or deployment choice is selected.

## Privacy, permissions, and data governance requirements to validate

- Consumer-defined permissions and lawful purposes for identity linking and event processing.
- Data minimization and limits on secondary use.
- Consumer, tenant, product, and user boundaries.
- Consent and permission withdrawal behavior where applicable.
- Access, retention, deletion, correction, and audit requirements.
- Traceability of identity relationships and attribution assumptions.
- Handling of sensitive event properties and personal information.

These are requirements to investigate, not claims that a particular compliance posture or control has been implemented.

## Contracts, compatibility, and conformance questions

- Canonical maintainer and concrete consumers.
- Stable versioned event and journey contract.
- Supported runtimes and dependency policy.
- Compatibility and deprecation expectations.
- Consumer-facing acceptance tests and conformance fixtures.
- Explicit error behavior for malformed, unauthorized, stale, or unsupported inputs.

## Open ownership and distribution questions

The canonical owner, actual consumers, stable contract, supported runtimes, compatibility policy, conformance fixtures, and smallest suitable distribution form remain unresolved. Validate these with consumer maintainers before recording decisions.
