# Architecture

- Main flow — [entry] → [service] → [storage] → [response].
- Ownership — Which module owns each decision and each write?
- Boundaries — Where are identity, permissions and input checked?
- Failure — What happens on timeout, retry or partial completion?
- Deployment — Required services and configuration names only.
