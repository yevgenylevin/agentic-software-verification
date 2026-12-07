# Agentic Systems Verification Platform — Project Design

## 1. Project Overview

### Project Name

Agentic Systems Verification Platform (ASVP)

### Project Status

PLANNED — NOT IMPLEMENTED

### Objective

Develop a reproducible systems software verification platform combining native software development, deterministic verification, automated infrastructure, and controlled agentic AI workflows.

The project will demonstrate practical engineering capabilities relevant to software verification roles in networking, embedded software, distributed systems, and DPU-related environments.

## 2. Design Goals

- Develop realistic native software suitable for systems-level verification.
- Establish independent and reproducible verification mechanisms.
- Detect functional, memory, concurrency, networking, and performance defects.
- Automate verification execution and evidence collection.
- Integrate AI agents into controlled engineering workflows.
- Measure the effectiveness of AI-assisted verification.
- Produce professional engineering documentation.
- Enable reproduction without specialized hardware.

## 3. Non-Goals

The project will not attempt to:

- Implement a complete production-grade DPU.
- Replace the NVIDIA DOCA SDK.
- Implement a complete TCP/IP stack.
- Develop Linux kernel drivers.
- Perform semiconductor design verification.
- Train large language models.
- Replace deterministic verification with AI judgment.
- Build an unrestricted autonomous software engineering agent.
- Reproduce proprietary NVIDIA technology.

The project is an independent educational engineering implementation.

## 4. High-Level Architecture

The platform consists of seven principal layers:

1. Requirements and specifications.
2. Native software under test.
3. Networking and execution laboratory.
4. Deterministic verification framework.
5. Verification orchestration infrastructure.
6. Agentic AI workflows.
7. Reporting, observability, and evaluation.

The deterministic verification framework remains operational independently of the AI layer.

AI integration must not become a prerequisite for running the standard regression suite.

## 5. Requirements and Specifications

Project requirements will be defined before implementing the corresponding functionality.

Each requirement should contain:

- Unique requirement identifier.
- Functional or non-functional classification.
- Description.
- Expected behavior.
- Acceptance criteria.
- Priority.
- Associated verification methods.

Requirements will be maintained separately from implementation code and generated tests.

### Proposed Requirement Categories

| Prefix | Category |
|---|---|
| PAR | Packet parsing |
| FLT | Packet filtering |
| PRC | Packet processing |
| CON | Concurrency |
| NET | Networking |
| RES | Resource management |
| OBS | Observability |
| PRF | Performance |
| REL | Reliability |
| VER | Verification infrastructure |
| AGT | Agentic workflows |
| SEC | Security and execution boundaries |

Example requirement:

PAR-001: The parser shall reject messages shorter than the minimum documented header length without accessing memory outside the supplied buffer.

Associated verification should include boundary testing, malformed input testing, and sanitizer-enabled execution.

## 6. Software Under Test

### 6.1 Binary Packet Parser

Implementation language: C.

Responsibilities:

- Interpret a documented binary message format.
- Validate buffer lengths.
- Decode header fields.
- Handle network byte order.
- Validate supported protocol versions.
- Reject malformed messages.
- Return structured error information.
- Maintain explicit memory ownership rules.

The initial protocol will be deliberately limited in scope.

A custom application-level binary protocol will be used initially to avoid unnecessary implementation complexity.

### 6.2 Packet Processing Service

Implementation language: modern C++.

Responsibilities:

- Accept validated packet data.
- Apply configurable filtering rules.
- Maintain a bounded processing queue.
- Process messages using worker threads.
- Implement controlled startup and shutdown.
- Manage resources using RAII.
- Handle invalid input and internal failures.
- Expose operational metrics.

### 6.3 Networking Interface

Responsibilities:

- Receive traffic through Linux sockets.
- Deliver messages to the packet parser.
- Return responses or processing status where applicable.
- Handle timeouts and socket failures.
- Support controlled traffic generation.
- Collect network-related metrics.

UDP will be considered for the initial transport because it simplifies early message-oriented verification.

TCP support may be introduced later if justified by the curriculum and verification objectives.

### 6.4 Telemetry

The service should expose or record:

- Received messages.
- Accepted messages.
- Rejected messages.
- Processing errors.
- Queue occupancy.
- Processing duration.
- Throughput.
- Resource usage where appropriate.

Telemetry must support verification and defect investigation rather than serve solely as a demonstration feature.

## 7. Networking and Execution Laboratory

The laboratory provides reproducible environments for executing native software verification.

### Core Capabilities

- Isolated software execution.
- Controlled traffic generation.
- Packet capture.
- Network impairment simulation.
- Resource monitoring.
- Process lifecycle control.
- Repeatable environment configuration.

### Planned Technologies

- Linux and WSL2.
- Linux virtual machine when required.
- Docker.
- Linux network namespaces.
- Virtual Ethernet interfaces.
- Scapy.
- tcpdump.
- Wireshark.
- iperf3 where applicable.

Specialized DPU hardware is not required for the core laboratory.

## 8. Deterministic Verification Framework

### 8.1 Unit Verification

Technologies:

- GoogleTest.
- GoogleMock.
- CTest.

Scope:

- Packet parsing.
- Input validation.
- Filtering rules.
- Data structures.
- Error handling.
- Resource ownership.
- Individual processing components.

### 8.2 Integration Verification

Scope:

- Parser and service integration.
- Network interface behavior.
- Processing pipeline.
- Configuration handling.
- Process startup and shutdown.
- Telemetry accuracy.

### 8.3 Robustness Verification

Scope:

- Malformed messages.
- Invalid lengths.
- Unexpected protocol fields.
- Empty input.
- Boundary values.
- Resource exhaustion.
- Dependency failures.

### 8.4 Memory Verification

Technologies:

- AddressSanitizer.
- UndefinedBehaviorSanitizer.
- Valgrind where appropriate.

Scope:

- Buffer access violations.
- Use-after-free.
- Double-free.
- Memory leaks.
- Undefined behavior.

### 8.5 Concurrency Verification

Technologies:

- ThreadSanitizer.
- Controlled synchronization tests.
- Stress testing.

Scope:

- Data races.
- Deadlocks.
- Shared state consistency.
- Queue capacity.
- Worker lifecycle.
- Concurrent shutdown behavior.

### 8.6 Fuzz Verification

Technology: libFuzzer.

Scope:

- Binary packet parser.
- Protocol validation.
- Selected processing interfaces.

Fuzzing artifacts should include:

- Initial input corpus.
- Execution configuration.
- Reproducible random seeds where applicable.
- Failure-inducing inputs.
- Minimized regression inputs.
- Diagnostic evidence.

### 8.7 Performance Verification

Scope:

- Message throughput.
- Processing latency.
- Queue behavior under load.
- Resource consumption.
- Performance regressions.

Performance thresholds will be defined after establishing a reproducible baseline.

No unsupported performance claims or arbitrary hardware-independent throughput targets will be used.

## 9. Verification Orchestration

Implementation language: Python.

Responsibilities:

- Load and validate execution configuration.
- Provision verification environments.
- Build native software.
- Execute approved verification suites.
- Enforce execution timeouts.
- Capture process exit codes.
- Collect standard output and standard error.
- Collect verification artifacts.
- Classify observed failures.
- Generate structured reports.

### Proposed Core Components

| Component | Responsibility |
|---|---|
| Configuration Manager | Validate execution settings |
| Build Manager | Build native software |
| Environment Manager | Provision and clean test environments |
| Execution Manager | Run approved commands and tests |
| Artifact Manager | Collect and organize evidence |
| Result Analyzer | Classify deterministic outcomes |
| Report Generator | Produce structured verification reports |
| Regression Manager | Select and coordinate regression suites |

Python interfaces should use type annotations and validated data structures.

Infrastructure should distinguish software defects from failures in the test environment or verification tooling.

## 10. Continuous Integration

### Planned CI Systems

- GitHub Actions as the primary repository CI system.
- Jenkins as an additional verification infrastructure exercise.

### Planned Pipeline Stages

1. Source and configuration validation.
2. Native compilation.
3. Static analysis.
4. Unit verification.
5. Integration verification.
6. Sanitizer-enabled verification.
7. Selected networking verification.
8. Performance regression checks where appropriate.
9. Artifact collection.
10. Verification report generation.

Expensive verification activities may run separately from the standard commit-level regression pipeline.

Sanitizer configurations should use separate build jobs where necessary.

AI availability must not determine whether the deterministic pipeline passes.

## 11. Agentic AI Architecture

The AI layer assists the verification process through structured workflows.

The first implementation should use a simple orchestrated workflow.

Additional agents will be introduced only when separate responsibilities provide measurable engineering value.

### 11.1 Requirements Analysis Agent

Responsibilities:

- Analyze specifications.
- Identify ambiguous requirements.
- Propose verification scenarios.
- Map requirements to existing tests.
- Identify missing coverage.

Restrictions:

- Cannot independently redefine requirements.
- Cannot approve changes to acceptance criteria.

### 11.2 Change Analysis Agent

Responsibilities:

- Inspect approved source changes.
- Identify potentially affected components.
- Propose regression scope.
- Identify high-risk changes.
- Recommend additional verification.

Restrictions:

- Cannot exclude mandatory regression tests.
- Cannot approve software changes.

### 11.3 Test Generation Agent

Responsibilities:

- Propose unit and integration tests.
- Identify boundary scenarios.
- Generate candidate regression tests.
- Propose fuzzing inputs.
- Explain expected behavior using requirements.

Restrictions:

- Cannot silently modify existing test oracles.
- Cannot merge generated tests without validation.
- Cannot define expected behavior solely from observed implementation behavior.

### 11.4 Execution Agent

Responsibilities:

- Request approved verification operations.
- Collect execution results.
- Monitor workflow state.
- Report execution failures.

Restrictions:

- Uses validated tool interfaces.
- Operates inside controlled environments.
- Cannot execute arbitrary unrestricted commands.
- Cannot fabricate execution evidence.

### 11.5 Failure Investigation Agent

Responsibilities:

- Analyze logs.
- Inspect crash diagnostics.
- Interpret sanitizer reports.
- Correlate failures with source changes.
- Propose reproduction steps.
- Generate root-cause hypotheses.

Restrictions:

- Must distinguish observed evidence from hypotheses.
- Cannot declare an unverified root cause as established fact.

### 11.6 Coverage Analysis Agent

Responsibilities:

- Analyze requirements coverage.
- Inspect available code coverage.
- Identify unverified scenarios.
- Propose additional verification activities.

Restrictions:

- Cannot treat code coverage as proof of correctness.
- Cannot approve its own verification changes.

## 12. Agentic Workflow

A proposed verification workflow:

1. Receive a software change or verification request.
2. Collect relevant requirements and approved source context.
3. Analyze change impact.
4. Generate a structured verification plan.
5. Validate the proposed plan.
6. Request human approval where required.
7. Execute approved deterministic verification.
8. Collect execution evidence.
9. Investigate failures.
10. Propose corrections or additional tests.
11. Perform independent validation.
12. Produce the final verification report.

Feedback loops must have explicit iteration limits and termination conditions.

The system must support cancellation and manual intervention.

## 13. Agent Security and Reliability

### Required Controls

- Least-privilege execution.
- Explicit tool permissions.
- Command argument validation.
- Restricted filesystem access.
- Controlled network access.
- Execution timeouts.
- Resource limits.
- Secret protection.
- Human approval boundaries.
- Audit logging.

Source code, comments, logs, external documents, and tool outputs must be treated as potentially untrusted data.

Instructions found inside verification artifacts must not override agent permissions or system policies.

AI agents must not have unrestricted access to host credentials, production systems, or unrelated repositories.

Generated modifications should be isolated and independently reviewed before acceptance.

## 14. Verification Evidence Model

Each verification execution should produce structured evidence containing:

- Execution identifier.
- Git commit identifier.
- Build configuration.
- Environment information.
- Test identifiers.
- Associated requirements.
- Execution timestamps.
- Expected and observed results.
- Exit codes.
- Failure classification.
- Artifact references.
- Relevant diagnostic information.

Agent-assisted results should additionally record:

- Workflow identifier.
- Agent or workflow version.
- Model identifier where applicable.
- Prompt or configuration version.
- Tool calls.
- Validation results.
- Human approval events.
- Resource consumption.
- Known uncertainties.

Secrets and sensitive information must not be included in published artifacts.

## 15. Result Classification

The proposed result model distinguishes:

| Result | Meaning |
|---|---|
| PASS | Expected behavior independently verified |
| FAIL | Observed behavior violates a defined expectation |
| ERROR | Verification execution encountered an infrastructure or tooling error |
| TIMEOUT | Execution exceeded its configured limit |
| SKIPPED | Verification was intentionally not executed |
| BLOCKED | Required conditions were unavailable |
| INCONCLUSIVE | Available evidence was insufficient |

The AI layer cannot convert failures into passing results without a new independently validated execution.

## 16. Evaluation and Benchmarking

AI-assisted verification will be compared with a deterministic non-AI baseline.

### Evaluation Dataset

The evaluation dataset should contain controlled scenarios involving:

- Functional defects.
- Incorrect filtering rules.
- Malformed input handling.
- Memory management errors.
- Concurrency defects.
- Networking failures.
- Performance regressions.
- Verification infrastructure failures.
- Misleading diagnostic information.
- Prompt injection attempts within test artifacts.

A separate held-out scenario set should be maintained to reduce evaluation bias.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| Defect detection rate | Measure known defects detected |
| False-positive rate | Measure incorrect defect reports |
| False-negative rate | Measure missed defects |
| Generated-test effectiveness | Measure the ability of generated tests to expose defects |
| Reproducibility | Measure consistency across repeated executions |
| Execution duration | Measure verification efficiency |
| Investigation accuracy | Measure evidence-backed failure analysis |
| Guardrail effectiveness | Measure prevention of prohibited operations |
| Resource consumption | Measure computational or API usage |
| Coverage improvement | Measure additional verified scenarios |

Metric definitions and benchmark procedures will be established before comparative evaluation.

No claim of AI superiority will be made without supporting results.

## 17. Proposed Repository Structure

    agentic-software-verification/
    |-- README.md
    |-- TARGET_ROLE.md
    |-- SKILL_MATRIX.md
    |-- COURSE_PLAN.md
    |-- PROJECT_DESIGN.md
    |-- COURSE_STATE.md
    |-- COURSE_NOTES.md
    |-- AGENTS.md
    |-- docs/
    |   |-- architecture/
    |   |-- requirements/
    |   |-- verification-plans/
    |   |-- defect-reports/
    |   `-- decisions/
    |-- exercises/
    |   |-- c/
    |   |-- cpp/
    |   |-- linux/
    |   `-- networking/
    |-- src/
    |   |-- packet_parser/
    |   |-- packet_processor/
    |   |-- networking/
    |   `-- telemetry/
    |-- tests/
    |   |-- unit/
    |   |-- integration/
    |   |-- networking/
    |   |-- performance/
    |   |-- regression/
    |   `-- fuzzing/
    |-- verification/
    |-- agents/
    |-- benchmarks/
    |-- infrastructure/
    |-- .github/
    |   `-- workflows/
    |-- CMakeLists.txt
    `-- Jenkinsfile

This structure is provisional.

Directories and implementation files will be introduced incrementally when required by the curriculum.

Empty directories and placeholder implementation files are not required during preparation.

## 18. Implementation Milestones

| Milestone | Deliverable | Course Phase |
|---|---|---|
| M0 | Verified development environment | 0 |
| M1 | Native C packet parser | 1 |
| M2 | Multithreaded C++ processing service | 2 |
| M3 | Native debugging and diagnostic laboratory | 3 |
| M4 | Requirements-driven verification suite | 4 |
| M5 | Virtual networking verification laboratory | 5 |
| M6 | Automated verification infrastructure | 6 |
| M7 | Controlled agentic verification workflows | 7 |
| M8 | Integrated portfolio release | 8 |

Every milestone must have reproducible verification evidence.

## 19. Final Acceptance Criteria

The core project is considered complete when:

1. The native software can be built reproducibly in the documented environment.
2. The packet parser handles valid and invalid input according to documented requirements.
3. The processing service demonstrates controlled concurrency and resource ownership.
4. Critical requirements have associated verification evidence.
5. Native memory and concurrency diagnostics are integrated into verification.
6. The networking laboratory supports reproducible verification scenarios.
7. Deterministic regression tests can execute without AI dependencies.
8. CI pipelines enforce documented quality gates.
9. Controlled agentic workflows generate independently validated engineering outputs.
10. AI-assisted and non-AI verification are evaluated using documented benchmarks.
11. Defect investigations and known limitations are documented.
12. Another engineer can reproduce the principal project demonstration using repository instructions.

Quantitative performance, coverage, and evaluation thresholds will be defined as the implementation and benchmark baselines become available.

## 20. Architecture Decision Policy

Significant technical decisions should be recorded as architecture decision records.

Each record should contain:

- Decision identifier.
- Context.
- Alternatives.
- Selected approach.
- Justification.
- Trade-offs.
- Known limitations.
- Verification implications.

Technology selections may change when justified by project requirements, environment limitations, or engineering evidence.

## 21. Scope and Complexity Management

The project should evolve through small, independently verifiable increments.

The minimum viable verification platform takes priority over architectural sophistication.

Additional protocols, AI frameworks, distributed services, dashboards, hardware integrations, and advanced infrastructure should be introduced only when they support documented competency or verification objectives.

Optional extensions must not prevent completion of the core project.

## 22. Initial Status

Architecture proposed.

Requirements not yet finalized.

Implementation not started.

Verification infrastructure not implemented.

Agentic workflows not implemented.

Benchmarks not executed.

No performance or defect detection results are currently available.

The project will begin only after an explicit decision to start the course.