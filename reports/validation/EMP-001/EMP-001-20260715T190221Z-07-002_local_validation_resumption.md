# EMP-001 Phase 07 Local Validation Resumption Evidence

- Artifact ID: EMP-001-20260715T190221Z-07-002-validation
- Linked blocked validation: `EMP-001-20260715T181351Z-07-001-validation`
- Work-item ID: EMP-001
- Work-item profile: Bug Fix
- Work-item lifecycle: ACTIVE
- Phase: 07 — Local Validation resumption
- Overall validation result: ALL_REQUIRED_TESTS_PASSED
- Phase state: APPROVED
- Entry Routing Record: `EMP-001-20260715T181351Z-route-011`
- Governance aggregate: `D1942728D7FC462523E4C7AFDC03B188C05B366D4F6FEDB8D280C8409AAC29AB`

## Environment Correction

The Java environment was corrected externally without repository mutation:

- Machine `JAVA_HOME`: `C:\Program Files\Eclipse Adoptium\jdk-17.0.19.10-hotspot\`
- JDK path existence: verified
- Java: OpenJDK 17.0.19 Temurin, build `17.0.19+10`
- Gradle wrapper: 9.5.1
- Launcher/daemon JVM: Temurin 17 at the supplied JDK path

The already-running Codex PowerShell process had not inherited the new machine variable, so the verified external JDK path was bound only to the Gradle child process. No repository file, Gradle property, wrapper, build script, or user-visible deliverable was changed.

## Pre-Resumption Equivalence

- Branch: `main`
- HEAD: `5c3168c8b5a6846158b985fc51123e9527ffe13d`
- Target and merge base: `origin/main` at `51045d1648dad955df586150c1a1a6e22ef400c2`
- Governance aggregate independently recomputed from the 13 canonical files: unchanged at `D1942728D7FC462523E4C7AFDC03B188C05B366D4F6FEDB8D280C8409AAC29AB`
- Tracked diff: exactly the approved `PetController.java` and `PetControllerTests.java`
- Index: empty
- Build/validation input diff: empty for Maven/Gradle wrappers, scripts, build files, settings, and workflows
- Deliverable diff fingerprint: unchanged at `988B9CCA3951E490C26BD1E109ABFDF5D3E196818CEB4FA51460B61C9FE5CF6A`
- Repository-managed EMP-001 evidence: 28 files before this resumption bundle

The prior successful Maven evidence belongs to the same deliverable/governance/build-input snapshot and is reusable. Repeating Maven was unnecessary and prohibited by the resumption contract.

## Missing Gradle Gate

Exact gate command in both observations: `.\gradlew.bat build`, with the verified external Java 17 JDK bound to the process.

### Initial resumption observation

- Start: `2026-07-15T15:54:44.2665623-03:00`
- Tool observation window: 304 seconds
- Wrapper observation result: the shell command window timed out with exit code 124 before the wrapper returned a final Gradle status.
- Important distinction: this was an orchestration observation timeout, not a Gradle build failure. The Gradle daemon continued and produced completed build outputs and test reports.
- Completed generated test evidence: 19 XML test-suite reports; 67 tests, 0 failures, 0 errors, 4 skipped.
- Skipped suites: 2 `MySqlIntegrationTests` and 2 `PostgresIntegrationTests`, all environment-conditioned container tests.
- Fresh generated outputs included compiled/AOT classes, test reports, Checkstyle reports, CycloneDX output, the executable Boot JAR, and the plain JAR under ignored `build/`.

Because the terminated wrapper did not supply an authoritative gate exit code, no success was inferred from outputs alone.

### Authoritative completion observation

- Start: `2026-07-15T16:01:33.3159118-03:00`
- Completion: approximately `2026-07-15T16:01:44-03:00`
- Exit code: 0
- Result: BUILD SUCCESSFUL in 10 seconds
- Actionable tasks: 21, all up to date against the outputs created by the immediately preceding same-snapshot Gradle execution
- Tests represented by current Gradle reports: 67 run, 0 failures, 0 errors, 4 skipped

Observed tasks/gates included:

- `compileJava`, `processResources`, `classes`
- CycloneDX direct/aggregate BOM tasks
- main-class resolution, AOT processing/compilation/resources/classes, reachability metadata
- `bootJar`, plain `jar`, `assemble`
- `checkFormatMain`, `checkFormatTest`, `checkFormat`
- `compileTestJava`, test/AOT test processing and compilation
- `checkstyleMain`, `checkstyleNohttp`, `checkstyleTest`
- `test`, `check`, `build`

`checkstyleAot` and `checkstyleAotTest` were Gradle task skips, not skipped tests. No Gradle coverage task was claimed because the `build` task output did not identify one. The only non-failing Gradle suggestion was to enable configuration cache.

Key ignored Gradle outputs:

| Output | SHA-256 |
| --- | --- |
| `build/libs/spring-petclinic-4.0.0-SNAPSHOT.jar` | `83AF28F585CA12F007B0941ED49AB830114F709E4000673A1241BD7F3C008697` |
| `build/libs/spring-petclinic-4.0.0-SNAPSHOT-plain.jar` | `17A65A98E2137DAE689E268DB7BAE876C1AEC50B84F3A303AEA5B6104AEE6D2C` |
| `build/reports/tests/test/index.html` | `B9CE0EB76E63A7B003EDDB36679C1E63DEA0D0450764C3A4AD1A55188A063BE5` |
| `build/reports/checkstyle/main.html` | `45BEC1AABA43471F4B0DF1326FD0BFEA73C134E9ABDAB5ECDFA5E288F0FD6A0D` |
| `build/reports/checkstyle/test.html` | `86E510856C0D9779ED693CA46798E308277B0B377518835EDFF029116E55E63C` |

All Gradle output is under ignored `build/` or `.gradle/`.

## Combined Phase 07 Result

Equivalent-snapshot evidence combines:

1. Prior Maven gate: `.\mvnw.cmd clean verify` — BUILD SUCCESS; 65 tests, 0 failures, 0 errors, 2 skipped; full Maven checks, JaCoCo reporting, and packaging passed.
2. Current Gradle gate: `.\gradlew.bat build` — BUILD SUCCESSFUL; current reports show 67 tests, 0 failures, 0 errors, 4 skipped; format, Checkstyle, AOT, assembly, and build responsibilities completed.

Overall result: ALL_REQUIRED_TESTS_PASSED.

The explicit Maven/Gradle container-test skips remain residual environment coverage information; they do not represent an omitted required command or a failing test, and both required repository-supported gates returned success on the equivalent snapshot.

## Historical Evidence Documentation Error

- Classification: Historical Evidence Documentation Error
- Severity: LOW
- Location: prior user-facing blocked Phase 07 completion checklist associated with `EMP-001-20260715T181351Z-07-001`
- Observed wording: an unchecked checklist item was labeled `Gradle build passed.` while the same report's structured result correctly recorded Gradle `BUILD FAILED` and Phase 07 `BLOCKED`.
- Authoritative historical result: BUILD FAILED during Gradle configuration because Java 17 was unavailable.
- Effect: none on the historical Phase 07 state. The item was unchecked, the structured fields and immutable evidence consistently retained `VALIDATION_FAILED`/`BLOCKED`, and no later phase was permitted.
- Correction behavior: prior immutable evidence was not overwritten. This linked record resolves the documentation ambiguity and preserves the successful resumption.
- Required governance action: none. Current governance did not allow contradictory phase evidence to pass unnoticed or advance; the discrepancy was detected and reconciled before Phase 08 eligibility.

## Criterion-Level Validation Evidence

The immutable Phase 02 matrix was not modified. This resumption appends:

| Criterion | Combined Phase 07 evidence | Projection |
| --- | --- | --- |
| AC-01 | The durable rendered-order regression passed in the Maven and Gradle repository suites on the same implementation fingerprint. | PHASE_07_VALIDATED |
| AC-02 | Repository-wide Maven and Gradle test/build evidence supports preserved valid creation behavior. | PHASE_07_VALIDATED |
| AC-03 | Pre/post diff remains exactly two non-schema files; both build systems completed without schema/migration changes. | PHASE_07_VALIDATED; final Phase 09 projection pending |
| AC-04 | Both build/test systems passed, supporting controller/public-contract preservation. | PHASE_07_VALIDATED; final Phase 09 projection pending |
| AC-05 | The durable regression remains present and passes under applicable Maven and Gradle validation. | PHASE_07_VALIDATED |
| AC-06 | Required Phase 06 and both Phase 07 gates are satisfied on the governed snapshot. | PHASE_06_AND_07_SATISFIED; final completion pending Phase 09 |

## Post-Validation Snapshot

- Branch/HEAD/base: unchanged
- Governance aggregate: unchanged
- Build inputs: unchanged
- Tracked diff: unchanged; exactly the approved two deliverables
- Index: empty
- Deliverable fingerprint: unchanged at `988B9CCA3951E490C26BD1E109ABFDF5D3E196818CEB4FA51460B61C9FE5CF6A`
- Generated Maven output: ignored under `target/`
- Generated Gradle output: ignored under `build/` and `.gradle/`
- No repository file was modified by the external Java correction or build execution.

## Confidence, Residual Risk, and Empirical Assessment

- Confidence: high for repository-wide Maven and Gradle compilation, tests, formatting, static checks, AOT/build processing, packaging, EMP-001 regression behavior, and cross-build compatibility on the current snapshot.
- Residual risk: 2 Maven MySQL and 4 Gradle MySQL/PostgreSQL container tests were explicitly skipped because their external container conditions were unavailable; final diff/evidence projection remains Phase 09 responsibility.
- Overall governance result: NO_GOVERNANCE_CHANGE_REQUIRED.
- Rationale: governance safely handled multiple build systems, external environment correction, equivalent-snapshot reuse, fresh missing-gate execution, criterion propagation, explicit test/task skips, generated-output isolation, timeout-versus-build-result semantics, failure ownership, fingerprint preservation, and historical documentation reconciliation.

## Decision

- Overall validation result: ALL_REQUIRED_TESTS_PASSED
- Phase 07 transition: `BLOCKED -> IN_PROGRESS -> APPROVED`
- Phase 07 final state: APPROVED
- Work-item lifecycle: ACTIVE
- Commit Readiness: NOT_READY
- Next legal route: PHASE_08_KNOWLEDGE_CAPTURE
