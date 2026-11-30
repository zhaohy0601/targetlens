# Open-Source Scope

TargetLens is the public research codebase for a protein-targeted small-molecule discovery and design Agent. The public repository is intended to demonstrate both software engineering and a reproducible computational research workflow. It will integrate model/data/tool results into a candidate progression process rather than present unrelated service demos.

## Public Components

- domain contracts, task/run state, candidate lineage, and evidence records;
- Agent orchestration and deterministic policy/validation;
- configurable adapters for compatible model, structure, literature, candidate, and docking services;
- candidate standardization, filtering, ranking, and bounded design methods;
- reproducible examples, tests, benchmark definitions, and evaluation reports;
- researcher-facing workflow interface as the task/run contracts mature.

The repository should be runnable by external researchers using public inputs and their own compatible service configuration. Private lab services may be used during development, but their hostnames, credentials, deployment scripts, private logs, and server-specific paths are not public assets.

## Existing Capability Integration

The existing ESM, structure, and docking services are initial integration targets. Public adapters describe configuration and normalized contracts; they do not embed private endpoints or credentials. The ESM adapter exposes the currently supported enzyme classification task. The structure adapter describes sequence mapping and AlphaFold DB retrieval. The docking adapter records the configured ligand collection, async task state, parameters, pose references, and score provenance.

The earlier evidence verification, association exploration, and network/mechanism analysis capabilities remain as evidence and mechanism workstreams in the drug discovery workflow. They are not carried forward as consumer health advice features.

## Data and Model Distribution

Do not commit by default:

- credentials, `.env`, tokens, private server configuration, logs, or user uploads;
- private or unlicensed databases, full-text literature, embeddings, or generated run data;
- ESM or other model weights unless their license explicitly permits redistribution;
- third-party ligand libraries, structures, or benchmark labels without verified redistribution rights.

For every distributed or externally downloaded asset, document source/version, license and use terms, retrieval/preprocessing steps, checksum where useful, task scope, and known limitations. Code license does not grant rights to data, model weights, or external services.

## Scientific Reporting

Keep experimental evidence, curated database records, literature extraction, model predictions, structure calculations, and Agent interpretations distinct. AlphaFold structures are predicted models; docking is a computational evaluation; neither alone establishes binding, efficacy, or safety. Report the complete candidate denominator, failed runs, missing data, parameters, and evaluation split.

## Release Rule

Use explicit implementation states: planned, implemented with mocks, integrated with a real service, evaluated on a fixed benchmark, and externally/experimentally validated. Advance a feature's status only with corresponding code, tests, run records, and evaluation evidence.
