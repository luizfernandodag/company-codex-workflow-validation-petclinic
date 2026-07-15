# Initial Repository Baseline

- Baseline ID: RC-EMP-CYCLE-001-20260715T010613Z-00-001
- Baseline status: COMPLETED_AWAITING_APPROVAL
- Created at: 2026-07-15T01:06:13Z
- Owner: Phase 00 — New Project Setup
- Work-item ID: RC-EMP-CYCLE-001
- Work-item lifecycle: ACTIVE
- Governance Distribution Mode: LOCAL_GOVERNANCE
- Engineering Evidence Persistence Mode: REPOSITORY_MANAGED_EVIDENCE
- Governance version: 2.0.0-draft
- Governance aggregate SHA-256: ED82B8B7530F631F59CA7DB686A98C7F82BC50EF0AE10FFBDCD3FB0B263834F3

## Repository Snapshot

- Repository identity: `spring-petclinic`; origin repository `git@github.com:luizfernandodag/company-codex-workflow-validation-petclinic.git`.
- Repository path: `C:\A_JOB\company-codex-workflow-validation\spring-petclinic`.
- Current branch: `main`.
- Target branch: `origin/main`.
- HEAD commit: `2a3fa3ccbd312d0a7ecc7960d598cc3fd3cb8800`.
- Base commit: `51045d1648dad955df586150c1a1a6e22ef400c2` (merge base of HEAD and `origin/main`).
- Branch relation at inspection: one commit ahead of and zero commits behind `origin/main`.
- Effective diff fingerprint: `CCE315ECFA01F888B90D72B6E71D7CFE7543754E1CFBF5EF15BB00DC1B3366C4`.
- Fingerprint method: SHA-256 of UTF-8 output from `git diff --no-ext-diff --no-color --binary origin/main...HEAD`, normalized by joining output lines with LF and a final LF.
- Effective diff paths at inspection: modified `.gitignore`; added `backlog.md`. Phase 00 did not change either file or inspect backlog content.
- Git status before Phase 00 writes: porcelain empty; branch `main` tracked `origin/main` and was ahead by one commit.
- Git status after the storage-policy correction: `reports/` is visible as repository-managed evidence; the Git index, HEAD, history, branch, remotes, and target references are unchanged.

## Remotes

- `origin` fetch/push: `git@github.com:luizfernandodag/company-codex-workflow-validation-petclinic.git`.
- `upstream` fetch: `https://github.com/spring-projects/spring-petclinic.git`.
- `upstream` push: `DISABLED`.

## Build and Delivery Baseline

- Maven: `pom.xml`, Maven wrapper, Spring Boot parent `4.1.0`, project version `4.0.0-SNAPSHOT`, and Java `17`.
- Gradle: `build.gradle`, `settings.gradle`, Gradle wrapper, Spring Boot plugin `4.1.0`, and Java toolchain `17`.
- Application evidence: Spring Boot entry point at `src/main/java/org/springframework/samples/petclinic/PetClinicApplication.java`.
- Persistence evidence: H2, MySQL, and PostgreSQL resource directories and corresponding application profiles.
- Test inventory: 18 Java test files and one JMeter plan were present; no test was executed.
- Delivery and operations evidence: Maven and Gradle GitHub Actions, cluster deployment workflow, Docker Compose, Kubernetes manifests, devcontainer, and Gitpod configuration.
- Existing generated state: `.gradle/` and `target/` were present before Phase 00 and are outside the authorized durable baseline writes.

## Governance and Documentation Baseline

- Available governance: one `AGENTS.md`; ten canonical phase prompts; `WORKFLOW_CONFORMANCE.md`; `RELEASE_READINESS.md`; `.editorconfig`; `.gitattributes`; `.github/dco.yml`; repository ignore rules.
- Governance aggregate verification: the supplied SHA-256 was reproduced from the 13 governed files.
- Company rules: `COMPANY_PROJECT_WORKFLOW/COMPANY_RULES.md` is absent; no company-rule content was supplied or invented.
- Available root documentation: `README.md`, `LICENSE.txt`, and `backlog.md`. No `docs/` directory exists.
- README validation: Maven/Gradle support, Java 17, Spring Boot entry point, H2/MySQL/PostgreSQL profiles, wrappers, and delivery files were corroborated by repository files. The README correctly has no root application `Dockerfile`; `.devcontainer/Dockerfile` exists for development-container support.
- Architecture limitation: no current repository-owned architecture document was found. Linked legacy presentation material in README is explicitly described there as potentially outdated.

## Workflow Support Structure

The canonical `reports/` directory structure exists. Only the evidence-supported initial baseline, Routing Record, and Phase 00 execution record contain content. No placeholder knowledge, analysis, design, review, test, validation, handoff, Pull Request, or company-rules file was created.

## Baseline Limitations and Risks

- This is a focused Phase 00 baseline, not Phase 01 repository understanding; it does not claim complete architecture, behavior, dependency, or sensitive-area analysis.
- No build or test was run, so build and test success are not claimed.
- Evidence remains pending baseline approval; repository visibility does not imply approval.
- Repository-managed evidence under `reports/` must follow normal review and human-only Git procedures.
- The branch is one commit ahead of the target; that existing commit changes `.gitignore` and adds `backlog.md`. Phase 00 makes no conclusion about its delivery readiness.

## Files Intentionally Excluded from Phase 00

- All application source, application tests, build files, infrastructure, delivery configuration, product documentation, backlog content, and existing governance files.
- `.gitignore`, Git index, Git history, branches, remotes, and Pull Requests.
- `COMPANY_PROJECT_WORKFLOW/COMPANY_RULES.md`, because no authoritative company rule was supplied.
- Story, analysis, design, implementation, testing, validation, knowledge-capture, handoff, and Pull Request artifacts not required by this Phase 00 execution.

## Storage Policy Migration

- Human decision: explicit storage-policy correction received 2026-07-15.
- Previous path: `codex_docs/knowledge/repository.md`.
- Previous SHA-256: `AAC949479C80CEA36BB81D45625CA4FAF274365F7EE6220B40F1B45764BF8332`.
- Corrected path: `reports/knowledge/repository.md`.
- Baseline ID, creation timestamp, repository snapshot, lifecycle `ACTIVE`, and state `COMPLETED_AWAITING_APPROVAL` are preserved.
- The original unified-storage assumption was corrected without approving the baseline or starting Phase 01.
- Corrected governance aggregate SHA-256: `B0938CFF99929D0B3A5D84320EDDECD1E833B100B23067DE20696ED06BDF04DF`.
