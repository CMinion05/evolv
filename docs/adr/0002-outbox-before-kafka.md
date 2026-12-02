# ADR-0002: Outbox table first, Kafka in Phase 3
Status: Accepted
Decision: Write domain events to `outbox_events` in the same DB transaction from day one. A relay publishes to Kafka once consumers exist.
Consequences: No dual-write risk; Kafka adoption is a relay swap, not a rewrite.
