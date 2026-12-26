# ProductionAssetHealthMesh — Candidate Status

**No approved standalone CREATE disposition is established.**

This repository is an existing public candidate record for a possible production-line asset-health monitoring concept. Its existence, slug, topics, or GitHub About description must not be interpreted as approval to create or operate an independent product repository.

## Candidate profile — not approved product scope

The current repository description proposes FMCG production-equipment health monitoring that could combine operational measurements, maintenance history, and sensor data when available to learn asset behavior, detect anomalies, prioritize failure warnings by production impact, and help maintenance teams plan interventions before unplanned stoppages.

This is candidate-level profile information only. It is not evidence that these capabilities exist, have been approved, or should be implemented as an independent product.

## Authorization boundary

- Candidate-list membership is not authorization.
- The existence of this public repository is not authorization.
- Only an explicit, approved **CREATE** decision permits a standalone repository.
- **EXTEND**, **PACKAGE**, **MERGE**, **DEFER**, **REJECT**, and **PROPOSED** do not authorize independent-repository creation.
- No approved CREATE disposition for this candidate is established here.
- Do not implement, release, or present this as an approved independent product until its exact per-record disposition is explicitly approved.

See [creation and authorization boundary](docs/creation-authorization-boundary.md).

## What is and is not known

The candidate description mentions production-equipment health, operational measurements, maintenance history, sensor data when available, anomaly detection, production-impact prioritization, and maintenance planning.

The target user roles, customer segments, asset types, data contracts, sensor types, algorithms, thresholds, failure models, integrations, architecture, access controls, validation methods, operating model, and acceptance criteria are not established. They remain open decisions in the [execution specification](docs/EXECUTION-SPECIFICATION.md).

## Current status

**Disposition:** candidate only; no approved per-record CREATE decision is established.

**Implementation:** no product-specific implementation is established by this repository's current contents.

**Release:** no independent product release or production deployment is authorized or claimed.

## Repository engineering baseline

The inherited engineering baseline remains available while the candidate's disposition is resolved.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not an asset-health capability.
- The Gateway operation-routing contract is documented in [docs/gateway-operation-routing.md](docs/gateway-operation-routing.md). The central Gateway uses an Issue Inbox; the authenticated GitHub integration can create and read Issues for request transport, so the absence of a dedicated Gateway tool is not a tooling blocker.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## Documentation

- [Candidate profile](docs/candidate-profile.md)
- [Creation and authorization boundary](docs/creation-authorization-boundary.md)
- [Execution specification and open decisions](docs/EXECUTION-SPECIFICATION.md)
- [Documentation index](docs/product-documentation-index.md)

## License

This repository retains its inherited MIT license. That license does not authorize an independent product repository, implementation, or release.
