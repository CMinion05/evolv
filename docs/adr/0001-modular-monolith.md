# ADR-0001: Modular monolith
Status: Accepted
Context: Solo developer, strong transactional needs (workout completion + PRs + outbox).
Decision: Single Spring Boot deployable split into modules with enforced boundaries.
Consequences: Simple ops and transactions. Boundaries need tests (ArchUnit/Spring Modulith, planned).
