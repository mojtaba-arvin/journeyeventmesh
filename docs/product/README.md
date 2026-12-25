# JourneyEventMesh capability documentation

This directory records the versioned event and customer-journey SDK capability concept, its boundaries, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Capability overview](overview.md) — problem context, potential consumers, and reusable event/journey primitives.
- [Capability scope and boundaries](scope.md) — permissions, identity linking, event quality, replay, attribution, and consumer-owned outcomes.
- [Competitive landscape](competitive-landscape.md) — directional comparison with RudderStack, Snowplow, and Twilio Segment.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence needed to validate consumers, stable contracts, runtimes, compatibility, privacy, and conformance.

## Current status

JourneyEventMesh is an exploratory shared SDK capability concept. The canonical maintainer, actual consumers, stable versioned contract, supported runtimes, compatibility policy, conformance fixtures, and distribution details remain unresolved. The documents intentionally describe capability and discovery themes rather than architecture or implementation decisions.

## Documentation principles

- Preserve event version and source context.
- Make event quality and incomplete data explicit.
- Bound identity linking by consumer-defined permissions and purposes.
- Keep business-event definitions and outcomes consumer-owned.
- Make replay and attribution assumptions traceable.
- Do not publish private planning metadata, internal identifiers, or unrelated project information.
