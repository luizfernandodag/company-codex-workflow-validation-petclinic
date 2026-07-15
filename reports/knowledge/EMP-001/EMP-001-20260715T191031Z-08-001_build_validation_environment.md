# Repository Build and Validation Environment Supplement

- Knowledge ID: EMP-001-20260715T191031Z-08-001-knowledge
- Scope: durable repository-specific build/validation facts not already explicit in `EMP-001-20260715T162713Z-01-001-knowledge`
- Evidence snapshot: HEAD `5c3168c8b5a6846158b985fc51123e9527ffe13d`; governance aggregate `D1942728D7FC462523E4C7AFDC03B188C05B366D4F6FEDB8D280C8409AAC29AB`
- Source validation: `EMP-001-20260715T181351Z-07-001-validation` and `EMP-001-20260715T190221Z-07-002-validation`

## Confirmed Durable Facts

### Java requirements differ by build mechanism

- Maven declares `<java.version>17</java.version>` and its Enforcer rule uses that value as a minimum accepted runtime version. Maven can therefore accept a later JDK when the repository plugins remain compatible, while compiling the project for Java 17.
- Gradle declares `java.toolchain.languageVersion = 17`. Local Gradle compilation/test configuration requires a discoverable Java 17 toolchain; this repository does not configure a toolchain download repository.
- Both Maven and Gradle GitHub Actions explicitly provision JDK 17 before invoking their wrappers.

Evidence: `pom.xml` lines 19 and 186-200; `build.gradle` lines 17-21; `.github/workflows/maven-build.yml` and `.github/workflows/gradle-build.yml` Java matrices and wrapper steps; Phase 07's failed-then-passing equivalent-snapshot Gradle evidence.

Practical consequence for future local validation: provision a discoverable JDK 17 before the Gradle gate. Using JDK 17 for both wrappers most closely matches repository CI. A Maven pass under a later JDK does not prove that Gradle can locate its Java 17 compiler toolchain.

### Database integration coverage is Docker-conditioned

- `MySqlIntegrationTests` uses `@Testcontainers(disabledWithoutDocker = true)`.
- `PostgresIntegrationTests` uses a JUnit assumption based on `DockerClientFactory.instance().isDockerAvailable()`.
- A successful wrapper build may therefore contain explicit skipped database integration tests when Docker is unavailable. The build result and skipped-test coverage are distinct facts and both must be recorded.

Evidence: `MySqlIntegrationTests.java` lines 41-46; `PostgresIntegrationTests.java` lines 66-69; Phase 07 Maven/Gradle reports.

Practical consequence: ensure Docker is available when MySQL/PostgreSQL integration coverage is required. Never translate a successful build with these skips into a claim that container-backed profiles executed.

### Generated-output boundaries are repository-defined

- Maven output under root `target/` is ignored.
- Gradle output under root `.gradle/` and `build/` is ignored.
- The repository retains exceptions for wrapper JARs and nested source directories named `target` or `build`; those exceptions must not be confused with root generated-output directories.

Evidence: `.gitignore` lines 3-11; Phase 07 pre/post status and fingerprint evidence.

Practical consequence: Maven/Gradle validation may replace or remove ignored generated reports without changing the deliverable boundary. Durable engineering evidence belongs under `reports/`, not in `target/`, `build/`, or `.gradle/`.

## Explicitly Non-Durable Observations

The following are not repository knowledge and are intentionally excluded from reusable guidance: a particular workstation's JDK installation path, `JAVA_HOME` inheritance, Docker availability at one time, command-observation timeouts, Gradle daemon process timing, work-item routing/equivalence mechanics, checklist wording, and requirement-matrix propagation. Their exact evidence remains in the owning execution records.

## Relationship to Existing Knowledge

The Phase 01 Repository Understanding already establishes Java 17, both Maven/Gradle wrappers and CI workflows, and dual-build validation as a repository constraint. This supplement does not duplicate those facts; it adds only the evidenced local-toolchain semantics, conditional database-test behavior, and generated-output boundaries that future work items need to interpret validation accurately.
