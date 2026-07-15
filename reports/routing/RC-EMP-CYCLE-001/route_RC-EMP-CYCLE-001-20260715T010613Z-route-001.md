# Routing Record

- Record ID: RC-EMP-CYCLE-001-20260715T010613Z-route-001
- Workflow: Company Codex Workflow Release Candidate empirical validation
- Governance version: 2.0.0-draft
- Governance aggregate SHA-256: ED82B8B7530F631F59CA7DB686A98C7F82BC50EF0AE10FFBDCD3FB0B263834F3
- Work-item ID: RC-EMP-CYCLE-001
- Work-item profile: Review-only
- Work-item lifecycle: ACTIVE
- Repository: spring-petclinic
- Governance Distribution Mode: LOCAL_GOVERNANCE
- Engineering Evidence Persistence Mode: REPOSITORY_MANAGED_EVIDENCE
- Objective: Empirically validate only Phase 00 by bootstrapping canonical repository-managed engineering evidence and creating an initial evidence-based repository baseline.
- Requested scope: Phase 00 only; no Phase 01, Story, CWF-002, EMP-001, application mutation, build, test, Git mutation, or external action.
- Applicable route: Phase 00 → WAITING_FOR_CORRECTED_BASELINE_APPROVAL. Phase 01 remains NOT_STARTED.
- Applicable responsibilities: repository bootstrap, documentation inventory and evidence check, initial baseline, Phase 00 execution evidence, and baseline approval request.
- Omitted responsibilities: Phases 01–09 are outside this execution; Story analysis, Technical Design, implementation, application testing, and delivery preparation are prohibited.
- Required artifacts: initial repository baseline and Phase 00 execution record.
- Required approval: human approval of the newly created initial repository baseline.
- Required validation: Phase 00 completion checklist, canonical-path inspection, repository/Git read-only evidence, and write-scope inspection.
- Completion condition: Phase 00 is COMPLETED_AWAITING_APPROVAL with lifecycle ACTIVE and no later phase started.
- Current evidence: `reports/knowledge/repository.md`; `reports/executions/RC-EMP-CYCLE-001/RC-EMP-CYCLE-001-20260715T010613Z-00-001_phase_00.md`.

## Human Decision

The user initially selected the unified LOCAL_WORKSPACE model, authorized only Phase 00 support and baseline writes, required the initial baseline to await approval, and prohibited Phase 01 and all Story execution. The subsequent explicit Human Storage Decision separated local governance distribution from repository-managed engineering-evidence persistence and required migration to `reports/` without changing the work-item lifecycle or Phase 00 state.

## Risks

- Evidence remains pending baseline approval and must not be represented as approved.
- `reports/` is visible to Git and reviewable; human-only Git procedures still apply. The Git index, history, and remotes remain unchanged.

## Storage Policy Migration

- Human decision: explicit storage-policy correction received 2026-07-15.
- Previous path: `codex_docs/reports/routing/RC-EMP-CYCLE-001/route_RC-EMP-CYCLE-001-20260715T010613Z-route-001.md`.
- Previous SHA-256: `5335B86861981DAA3DBE48DAC7F82E3E5DC3B9866C24036441DD66CA83BC1034`.
- Corrected path: `reports/routing/RC-EMP-CYCLE-001/route_RC-EMP-CYCLE-001-20260715T010613Z-route-001.md`.
- Record identity, timestamp, profile, lifecycle `ACTIVE`, completion condition, and evidence links are preserved.
- Corrected governance aggregate SHA-256: `B0938CFF99929D0B3A5D84320EDDECD1E833B100B23067DE20696ED06BDF04DF`.
