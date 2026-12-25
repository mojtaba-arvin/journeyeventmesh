# Capability discovery questions

These questions identify evidence needed to validate JourneyEventMesh. They are intentionally open and do not prescribe a package, schema, API, identity model, runtime, or implementation.

## Ownership and consumers

1. Who is the accountable maintainer for the shared event and journey capability?
2. Which concrete products or repositories need these SDK primitives today?
3. Which consumers have explicitly confirmed that they would adopt a shared contract?
4. Which event and journey workflows are genuinely common across those consumers?
5. What maintenance commitment can the canonical owner make?

## Event contracts and versioning

6. Which event envelope fields are shared across confirmed consumers?
7. How are event versions introduced, supported, and deprecated?
8. Which compatibility guarantees do consumers require?
9. How should unsupported, malformed, incomplete, or stale events fail?
10. What consumer-facing conformance fixtures and acceptance tests are needed?

## Identity permissions and privacy

11. Which identity relationships are required by each consumer?
12. Who defines the permissions and purposes that allow identity linking?
13. How are consent, permission withdrawal, correction, and deletion handled?
14. What identity context must remain consumer-owned?
15. How can the capability avoid creating an unrestricted or cross-consumer identity graph?
16. Which event properties may contain personal or sensitive information?

## Sessions, funnels, and lifecycle models

17. Which session definitions are shared and which are product-specific?
18. How do consumers define funnel stages and lifecycle events?
19. What event ordering and time semantics are required?
20. How should late, duplicate, or out-of-order events affect session and funnel interpretation?
21. Which business-event definitions and outcomes must remain consumer-owned?

## Event quality, replay, and attribution

22. Which event-quality checks are required by confirmed consumers?
23. How are duplicate events and idempotency handled today?
24. What replay use cases are required, and which side effects must be controlled?
25. How should replay preserve event versions and source context?
26. Which attribution methods or assumptions are required by each consumer?
27. How should attribution uncertainty and limitations be communicated?

## Runtime, compatibility, and distribution

28. Which supported runtimes and languages are required?
29. What dependency and compatibility policies do consumers need?
30. Is a package, SDK, adapter, or another form the smallest suitable distribution?
31. What evidence would justify a separately deployed service rather than reusable SDK primitives?
32. How should consumer migrations and breaking changes be coordinated?

## Security and governance

33. What customer, product, tenant, and user boundaries must be preserved?
34. What access, retention, deletion, correction, and audit requirements apply?
35. How should unauthorized or stale inputs be handled?
36. What evidence is needed to show that permissions are enforced by consumers?

## Evidence needed before stronger claims

Before documenting a stable shared contract or adoption claim, obtain:
- Explicit maintainer and consumer confirmation.
- Representative event and journey workflows.
- A stable versioned contract and compatibility policy.
- Consumer-facing acceptance tests and conformance fixtures.
- Documented permission and identity-linking semantics.
- A repeatable evaluation method for event quality, replay, and attribution.
- Privacy, data rights, retention, and security review.

Until then, ownership, consumers, stable contracts, supported runtimes, and distribution remain unresolved.
