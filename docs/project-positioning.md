# JourneyEventMesh project positioning

## One-sentence description

JourneyEventMesh describes versioned event and customer-journey SDK primitives for privacy-aware identity linking, session/funnel/lifecycle models, event-quality checks, replay, and attribution under consumer-defined permissions.

## Problem context

Product applications often emit events with different names, payload conventions, identity context, and lifecycle semantics. Sessions, funnels, attribution, and customer journeys may then be defined separately by each product or analytics team.

This fragmentation can make event quality difficult to assess, replay behavior inconsistent, and cross-product journey interpretation dependent on assumptions that are not shared by all consumers.

Identity linking also has privacy implications. A technically possible join is not automatically permitted: consumers must define the permissions, purposes, and boundaries under which identity relationships may be created and used.

## Capability concept

The concept is a reusable set of versioned event and journey SDK primitives. Capability areas include event envelopes, privacy-aware identity linking, session/funnel/lifecycle models, event-quality checks, replay, and attribution.

Consumers own permissions, business-event definitions, and business outcomes. JourneyEventMesh is not a hosted customer-data platform, data warehouse, or complete analytics platform.

The canonical maintainer, concrete consumers, stable versioned contract, supported runtimes, compatibility policy, and distribution details remain unresolved.

See the [capability overview](product/overview.md), [scope and boundaries](product/scope.md), and [discovery questions](product/discovery-questions.md).

## Potential consumers

The following are hypotheses, not confirmed adopters:

- Product engineering teams.
- Product analytics and growth teams.
- Data and event-platform maintainers.
- Application developers responsible for instrumentation.
- Teams maintaining multiple products with shared event/journey concepts.

The actual consumers, their shared workflows, and their maintenance commitments require explicit validation.

## Positioning boundaries

- Focuses on versioned event and customer-journey SDK primitives.
- Includes privacy-aware identity linking under consumer-defined permissions.
- Includes session, funnel, lifecycle, event-quality, replay, and attribution concepts.
- Consumers own permissions, business-event definitions, and business outcomes.
- Not a hosted CDP, data warehouse, or complete analytics platform.
- No universal identity graph or cross-consumer data-sharing authority is implied.
- Supported runtimes, stable contracts, compatibility, and distribution details remain unresolved.
- No schema/API, identity model, provider, architecture, deployment, implementation, or release decision is implied.

## Adjacent market

The initial competitive landscape includes RudderStack, Snowplow, and Twilio Segment. These products cover event collection, event modeling, customer-data infrastructure, and analytics pipelines at different layers. The comparison is directional and should be validated against current first-party documentation and confirmed consumer requirements.

## GitHub repository metadata

The repository description currently identifies versioned event and journey SDK primitives for privacy-aware identity linking, session/funnel/lifecycle models, event-quality checks, replay, and attribution under consumer-defined permissions.

Suggested topics:
- `event-analytics`
- `customer-journey`
- `event-schemas`
- `session-tracking`
- `funnel-analysis`
- `event-attribution`
- `privacy-aware`

The name remains provisional and has not been legally cleared. Public metadata should not imply validated adoption, attribution accuracy, or a settled package/runtime contract.
