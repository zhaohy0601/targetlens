# TargetLens Roadmap

## Product Direction

TargetLens is a protein-targeted small-molecule discovery and design Agent. It takes a research objective, coordinates target analysis, candidate discovery, computational evaluation, evidence review, and iterative molecular design, then produces a traceable decision dossier. It is a research decision-support workflow, not a consumer health product.

The product is not a collection of disconnected API demos. Its value is the task planning, data contracts, tool adapters, candidate-state management, result interpretation, and feedback loop that make scientific tools work together toward a design decision.

Natural products and flavonoids are optional case domains, not product boundaries. Existing flavonoid resources provide a practical integration case. The ESM classifier remains a specialist capability for its defined enzyme classes; it is one tool in the wider workflow, not the general target or ligand activity engine.

## Product Workflow

```text
Research objective
  -> target dossier
  -> candidate set (import, retrieve, or propose)
  -> structure and evidence evaluation
  -> candidate prioritization
  -> constrained design iteration
  -> reviewable decision dossier
```

The Agent maintains an explicit project state and advances it using actual tool outputs. It may ask for missing target, species, ligand, or design constraints; retrieve or prepare inputs; run tools; compare candidates; propose a next calculation; or stop with a documented gap. The LLM plans and explains. Deterministic code validates structures, applies hard constraints, calculates agreed metrics, and records provenance.

## Core Capabilities

1. **Research task and target analysis**: capture objective, target identifier/name/sequence, organism, known ligands, structures, and design constraints; resolve ambiguities and assemble a sourced target dossier.
2. **Candidate discovery and intake**: accept user structures, search approved sources or local libraries, standardize structures, deduplicate, apply task filters, and retain source and exclusion reasons. Later methods may propose new candidates.
3. **Structure evaluation**: retrieve suitable target structures, prepare protein and ligand inputs, inspect binding-site context, run docking or other selected calculations, and compare results against reference ligands and task-specific evidence.
4. **Evidence and mechanism review**: carry forward the earlier evidence-checking, association-exploration, and network/mechanism capabilities as target-compound-disease/pathway evidence views, not consumer health features.
5. **Candidate prioritization**: combine hard eligibility gates with configurable evidence and calculation criteria. Show component results and uncertainty; do not collapse heterogeneous evidence into an unexplained score.
6. **Molecular design iteration**: start from selected lead(s), propose bounded analogs or modifications, validate structures and constraints, re-evaluate them with the same workflow, and compare them with the unchanged parent and baseline candidates.
7. **Decision dossier**: preserve target and molecule identities, provenance, evidence, tool calls, versions, parameters, outputs, failures, candidate lineage, decision rationale, uncertainty, and proposed follow-up experiments.

## Existing Assets as Workflow Tools

The following server-side capabilities have been inspected and are suitable for adapter integration. The TargetLens repository does not yet contain those adapters; this table describes available external entry points, not completed TargetLens integration.

| Capability | Existing entry point and role | How TargetLens uses the result |
| --- | --- | --- |
| ESM enzyme classifier | Asynchronous submit/status API; sequence plus `enzyme_type` (`GT`, `AT`, or `MT`); ESM2 650M backbone and task-specific heads | Adds a specialist protein-function annotation when the input/task is in scope; it does not replace broad target biology, DTI, or ligand activity analysis |
| Structure lookup | Sequence API performs BLAST/UniProt mapping and retrieves/caches a matching AlphaFold DB model | Provides a sourced predicted structure for downstream inspection/preparation; it is retrieval by sequence mapping, not de novo AlphaFold prediction |
| Docking | Precomputed-result lookup, asynchronous submit/status API, and pose retrieval; server uses MGLTools and AutoDock Vina with its configured substrate library | Adds comparable structure-calculation results to a candidate dossier; the configured ligand collection and scoring setup are explicit run metadata |

Adapters will normalize asynchronous and synchronous tools into a common run contract: request, normalized inputs, status, result artifact references, provenance, warnings, and failure reason. TargetLens will not expose server hostnames, credentials, or private deployment details in the public repository. Endpoints are environment-configured.

## Architecture Direction

- **One orchestrating Agent first**, with explicit workflow states and typed tool contracts. Add specialist agents only if evaluation shows a need for independent responsibilities.
- **Tool adapters** isolate remote services and local scientific executables behind consistent input/output contracts. Adapters handle polling, timeout, cancellation where supported, retries, and unavailable states.
- **Domain core** owns target, molecule, evidence, analysis-run, candidate-lineage, and decision records. LLM text is never the system of record for measured or computed values.
- **Deterministic gates and scoring** own structure validity, hard constraints, unit handling, eligibility, and transparent multi-criteria ranking.
- **Model layer** is provider-agnostic. A language model can plan, request clarification, select tools from an allowlist, summarize sourced results, and propose bounded design hypotheses. It cannot invent tool outputs or bypass gates.
- **First interface** is a local research workflow (CLI/API) suitable for reproducible development; a focused researcher-facing web UI follows once the run and candidate contracts stabilize. No C-end-user health interface is planned.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for component boundaries and run lifecycle.

## Delivery Plan

### Stage 0: Repository and asset baseline

- Preserve the existing public contracts and tests.
- Record the external service contracts, input requirements, outputs, async behavior, versions where available, permissions, and operational assumptions.
- Define one pilot task from available target, structure, candidate, and evidence assets. The pilot is a validation case, not a restriction on the product domain.
- Freeze the minimum run, evidence, candidate-lineage, and tool-result schemas.

**Exit:** reproducible local tests pass; tool contracts and unresolved dependencies are documented; pilot data use is permitted; no credentials or private infrastructure details enter Git.

### Stage 1: Agent runtime and integrated tool path

- Implement a single task planner/executor with persisted workflow state and an allowlisted tool registry.
- Implement adapters for the existing ESM, structure lookup, and docking endpoints, including async polling and explicit failures.
- Build a vertical path from task intake through target/structure context, candidate evaluation, evidence review, and a decision dossier.
- Keep mocked adapter tests separate from real-service integration evidence.

**Exit:** one pilot task can be replayed end-to-end; every result links to the exact request, tool, parameters, version, and status; an unavailable or failed tool does not produce a fabricated success.

### Stage 2: Candidate discovery and prioritization

- Add candidate import and one source-backed retrieval route or curated pilot library.
- Add molecular standardization, deduplication, eligibility filters, and candidate provenance.
- Create an explicit ranking profile with hard gates and visible component criteria; establish a fixed baseline and negative/failure cases.
- Present literature, database, sequence-model, structure, and docking evidence as distinct evidence classes.

**Exit:** fixed candidate sets are reproducibly processed and compared; rankings can be explained; source/license and data-split rules are recorded.

### Stage 3: Bounded molecular design loop

- Add one practical analog/design method selected for the pilot, such as rule-based transformations or a compatible pretrained method.
- Preserve parent-child molecular lineage and rejected proposals; enforce chemical validity and user-defined constraints before expensive calculations.
- Re-run the same evaluation workflow on parent and proposed analogs; compare against an unchanged baseline.

**Exit:** report valid-structure rate, constraint pass rate, candidate diversity, duplicate rate, evaluation change, failures, and compute cost across the full proposal set. If the method does not improve the predeclared objective, report that outcome rather than presenting selected wins.

### Stage 4: Researcher interface and broader evaluation

- Add a project/candidate workspace for task setup, run progress, candidate comparison, evidence inspection, and exportable reports.
- Compare Agent orchestration with a fixed workflow on tool choice, completion, evidence fidelity, ranking behavior, failure recovery, latency, and cost.
- Add further target classes and data/tool sources through adapters after their input scope and terms are checked.

**Exit:** the pilot and failure cases are reproducible by another user from documented public inputs; UI claims match the measured implementation state.

## Thesis Contribution

The thesis contribution is the integration and evaluation of an Agent-mediated protein-targeted discovery workflow: how a research objective becomes a sequence of tool calls, how heterogeneous computational and literature evidence is combined without losing provenance, and whether result-aware orchestration improves workflow completion and candidate review compared with a fixed baseline. The pilot case demonstrates the method; it does not define the product's only target or molecule class.

## Evaluation

- **Workflow:** task completion, correct tool selection, required-step coverage, run replayability, failure recovery, latency, and cost.
- **Target and candidate data:** entity mapping, structure availability, source coverage, standardization, duplicate removal, and eligibility decisions.
- **Structure calculations:** preparation success, parameter completeness, reproducibility, reference-set behavior, and sensitivity to setup. Docking score alone is not a binding label.
- **Prioritization:** fixed split/benchmark ranking metrics, baseline comparison, calibration if probabilities are claimed, and performance by target/scaffold where data allow.
- **Design loop:** validity, constraint satisfaction, diversity, lineage completeness, baseline-relative change, failure rate, and compute cost.
- **Evidence quality:** source traceability, citation support, evidence-type separation, conflict/missing-data handling, and unsupported-claim rate.

Freeze task definitions, datasets, splits, thresholds, and metrics before evaluation. Report denominators, missingness, uncertainty, and unsuccessful runs.

## Release Status

The current `0.1.0` repository contains domain contracts, a deterministic offline planner, one example, and contract tests. It does not yet contain the Agent runtime or adapters. Existing external services have been inspected, but TargetLens integration, end-to-end workflow, candidate discovery, molecular design, and UI remain planned. Update this status only with code and verification evidence.
