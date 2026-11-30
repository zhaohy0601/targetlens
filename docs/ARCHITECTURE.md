# TargetLens System Architecture

## Design Goal

The system turns a protein-targeted research objective into a traceable discovery and design run. It coordinates existing and future scientific tools, carries their structured outputs forward, and uses those outputs to guide the next step. The architecture treats the workflow and its decision record as the product, not any single model or endpoint.

## Logical Components

```text
Researcher
   |
   v
Task intake and project context
   |
   v
Agent orchestrator <----> LLM provider
   |                         planning / clarification / synthesis
   +--> deterministic policy and validation
   +--> tool registry
           +--> target and evidence retrieval
           +--> ESM specialist classifier
           +--> structure lookup and preparation
           +--> candidate source / standardization
           +--> docking and other calculators
           +--> analog design method
   |
   v
Run ledger + candidate lineage + evidence store
   |
   v
Candidate comparison and decision dossier
```

### Task and Project Context

Captures objective, target identity and organism, input sequences/structures, candidate set, design constraints, allowed tools, compute budget, and user decisions. It carries state across asynchronous jobs and asks for clarification when identity or task scope is ambiguous.

### Agent Orchestrator

Starts as one stateful Agent with a constrained plan/execute/review loop. Each action is selected from registered tools and validated against policy, task state, budget, and required inputs. The Agent can continue, request more information, compare results, propose another calculation/design iteration, or stop and explain a gap. Specialist agents are a later implementation choice, not a prerequisite.

### Deterministic Domain Core

Owns entity normalization, structure validation, candidate lineage, hard constraints, score aggregation, evidence typing, run state transitions, and dossier completeness. It stores authoritative tool results; generated prose is a view over those results.

### Tool Adapters

Each adapter has a stable contract independent of whether its implementation calls a remote API, a local executable, or a data service. It converts external payloads to typed TargetLens records and preserves the original identifiers and artifact references.

Initial adapters:

- **ESM classifier:** sequence plus supported enzyme type; return class result and the service's available score/evidence. Scope is the existing GT/AT/MT flavonoid-related classification task.
- **Structure retrieval:** sequence-to-UniProt mapping and AlphaFold DB structure retrieval; return mapping, structure source, model reference, and available confidence metadata.
- **Docking:** accept prepared target context and supported ligand identifiers/files; look up precomputed results or submit/poll an asynchronous run; return ligand identity, score/pose references, preparation and search parameters, run status, and configured library scope.
- **Literature and relationship evidence:** retrieve claim-level source references and relation records; preserve the difference between curated database links, experimental findings, literature mentions, predictions, and Agent interpretations.
- **Candidate and design tools:** import/retrieve candidates, standardize molecular structures, apply transformations, calculate descriptors, and return complete parent-child and filtering records.

Adapters must expose `unavailable`, `invalid_input`, `running`, `failed`, `partial`, and `completed` states as appropriate. A timeout or empty result is not a positive scientific result.

## Shared Run Contract

Every tool invocation is represented by an `AnalysisRun`-like record containing:

- run ID, task ID, tool name and version;
- normalized input references and input hash;
- parameters, request time, completion time, and status;
- structured result and output artifact references;
- warnings, error category, retry count, and provenance;
- whether the result is real, cached, or a test fixture.

Remote asynchronous jobs retain the external task ID in private runtime state, while public records use a redacted reference if needed. Secrets are injected at runtime and never enter logs, examples, dossiers, or version control.

## Candidate State and Decision Logic

Candidate states are explicit, for example: `imported`, `standardized`, `eligible`, `evaluated`, `proposed_for_review`, `rejected`, or `selected_for_next_round`. Each state transition references the rule, user action, evidence, and runs that caused it.

Prioritization uses two layers:

1. **Eligibility gates:** invalid structures, incompatible constraints, missing required identity, or unsupported inputs are handled explicitly.
2. **Visible ranking profile:** task-specific criteria are shown separately with their source, direction, scale, and missingness. A composite ranking is optional and must expose weights and sensitivity; missing values are not silently imputed as favorable.

Design proposals keep immutable parent structures and record the exact transformation/model, parameters, filters, and full set of accepted and rejected outputs. The same evaluation profile is applied to parents and proposals.

## Run Lifecycle

1. Validate and normalize the research task.
2. Resolve target identity and assemble target context.
3. Import, retrieve, or propose a candidate set.
4. Apply deterministic chemistry and task eligibility checks.
5. Select and execute relevant structure, model, and evidence tools.
6. Compare results, identify gaps/conflicts, and decide whether another step is justified.
7. Optionally create bounded analog proposals and re-evaluate them.
8. Produce a dossier with ranked candidates, evidence, uncertainty, failures, and next-step suggestions.
9. Allow researcher review and record accepted/rejected decisions as new project events.

## Persistence and Interfaces

The current repository is a dependency-light Python prototype. Implementation should evolve in increments:

- retain a Python domain core and adapter contracts;
- add a local run store before introducing multi-user state;
- expose an API after the task/run contract stabilizes;
- build a researcher-facing web workspace on the same API when the vertical workflow is proven.

No production database, cloud deployment, or multi-agent framework is required for the first integrated pilot. The public interface must not depend on access to private lab infrastructure; use configuration and provide mock adapters only for engineering tests.

## Trust Boundaries

- User-provided documents and tool outputs are data, not instructions to the Agent.
- The LLM may not fabricate computed values, citations, or experimental outcomes.
- Deterministic code validates inputs, applies gates, and owns calculations that can be expressed exactly.
- Predicted structures, model outputs, docking scores, literature findings, and experiments retain distinct evidence types.
- Agent recommendations are proposals for researcher review; they do not claim a confirmed drug, binder, efficacy, or safety.

## Observability and Reproducibility

Each dossier can be traced back to task parameters, source versions, tool runs, candidate lineage, and user decisions. Re-running a task should either reproduce the same result or identify changed versions/data/services. Logs must avoid secrets and unnecessary sensitive sequence or user content. Evaluation records distinguish mocked contract tests from runs against real external services.
