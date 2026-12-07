# Software Verification and Agentic AI Engineering — Course Plan

## 1. Course Overview

This course develops practical engineering competencies in native software development, systems-level software verification, networking, verification infrastructure, and agentic AI.

The curriculum is driven by industry requirements documented in TARGET_ROLE.md and measurable engineering competencies defined in SKILL_MATRIX.md.

### Course Status

PREPARED — NOT STARTED

### Estimated Duration

- Baseline: 18 weeks.
- Estimated effort: 160–240 hours.
- Recommended pace: approximately 10–14 hours per week.
- Actual duration depends on demonstrated competency.

The schedule is indicative rather than mandatory. Additional time must be allocated when essential competencies have not been achieved.

### Learning Environment

- Windows development workstation.
- WSL2 with a Linux distribution.
- Native Linux virtual machine when required.
- VS Code.
- Git and GitHub.
- Free and open-source engineering tools wherever practical.

Specialized hardware and paid AI services are not mandatory prerequisites.

## 2. Learning Methodology

The course follows an incremental, practical engineering methodology.

Each lesson should include:

1. Technical objectives.
2. Relevant theoretical foundations.
3. Guided practical exercises.
4. Independent implementation.
5. Positive and negative verification scenarios.
6. Failure investigation.
7. Knowledge assessment.
8. Documentation updates.
9. Git commit and repository synchronization.

Previously demonstrated competencies may be reassessed and reused instead of repeating equivalent material.

AI assistance must support learning without replacing independent engineering understanding.

The learner must be capable of explaining, modifying, testing, and debugging the implemented solution.

## 3. Curriculum Roadmap

| Phase | Focus | Estimated Weeks |
|---|---|---|
| 0 | Environment and competency assessment | Before Week 1 |
| 1 | C programming | 1–2 |
| 2 | Modern C++ programming | 3–6 |
| 3 | Linux systems engineering and debugging | 7–9 |
| 4 | Software verification engineering | 10–11 |
| 5 | Networking and DPU architecture | 12–13 |
| 6 | Verification infrastructure | 14–15 |
| 7 | Agentic AI verification | 16–17 |
| 8 | Final integration and portfolio delivery | 18 |

## Phase 0 — Environment and Initial Assessment

### Lesson 0.1 — Development Environment

- Configure WSL2 and Linux.
- Verify Linux distribution capabilities.
- Install GCC, Clang, GDB, CMake, and Ninja.
- Configure VS Code for Linux-based C/C++ development.
- Validate compilation and debugging.
- Verify Git and GitHub connectivity.

### Lesson 0.2 — Existing Competency Assessment

- Linux command-line operations.
- Git workflows.
- Bash scripting.
- Python programming.
- Object-oriented programming.
- pytest and automated testing.
- Docker fundamentals.
- CI/CD fundamentals.
- Existing agentic AI knowledge.

Previously demonstrated skills should be recorded and reused.

### Lesson 0.3 — Engineering Workflow

- Repository structure.
- Coding conventions.
- Compiler warnings.
- Documentation standards.
- Test execution conventions.
- Git commit conventions.
- AI-assisted development boundaries.

### Phase Completion Gate

- Development environment verified.
- Native compilation and debugging demonstrated.
- Initial competency assessment documented.
- Engineering workflow established.

## Phase 1 — C Programming

Estimated duration: Weeks 1–2.

### Lesson 1.1 — Compilation and Program Structure

- C source files and header files.
- Preprocessing, compilation, assembly, and linking.
- Compiler warnings and errors.
- Program entry points.
- Exit codes.
- Basic Make and CMake usage.

### Lesson 1.2 — Data Types and Control Flow

- Integer and floating-point types.
- Signed and unsigned values.
- Fixed-width integer types.
- Type conversions.
- Conditional execution.
- Loops.
- Overflow and boundary conditions.

### Lesson 1.3 — Functions and Modular Programming

- Function declarations and definitions.
- Parameter passing.
- Return values.
- Scope and storage duration.
- Header guards.
- Modular interfaces.
- Error propagation.

### Lesson 1.4 — Pointers and Memory Addressing

- Memory addresses.
- Pointer declaration and dereferencing.
- Pointer arithmetic.
- Null pointers.
- Pointer const correctness.
- Passing data through pointers.
- Invalid pointer access.

### Lesson 1.5 — Arrays, Strings, and Buffers

- Static arrays.
- Array bounds.
- Null-terminated strings.
- Buffer lengths.
- Safe copying and comparison.
- Binary buffers.
- Buffer overflow prevention.

### Lesson 1.6 — Structures and Binary Representation

- Structures and enumerations.
- Structure padding and alignment.
- Bitwise operations.
- Bit masks.
- Endianness.
- Binary message formats.
- Portable serialization and deserialization.

### Lesson 1.7 — Dynamic Memory Management

- Stack and heap.
- malloc, calloc, realloc, and free.
- Allocation failure.
- Ownership conventions.
- Memory leaks.
- Double-free errors.
- Use-after-free errors.

### Lesson 1.8 — Defensive Programming

- Input validation.
- Error codes.
- Preconditions and postconditions.
- Assertions.
- Undefined behavior.
- Failure handling.
- Introductory memory diagnostics.

### Lesson 1.9 — C Verification Mini-Project

Implement a binary packet parsing library.

Required capabilities:

- Parse a documented binary message format.
- Validate message lengths.
- Decode header fields.
- Reject malformed input.
- Handle memory allocation failures where applicable.
- Return meaningful error codes.
- Include deterministic positive and negative tests.

### Phase Completion Gate

- Independently implement modular C code.
- Explain pointer and memory behavior.
- Diagnose basic native software defects.
- Demonstrate safe binary parsing.
- Pass the documented parser regression suite.

## Phase 2 — Modern C++ Programming

Estimated duration: Weeks 3–6.

The primary language standard will be C++20, while maintaining awareness of C++17 compatibility where relevant.

### Lesson 2.1 — Transition from C to C++

- Language differences.
- Namespaces.
- References.
- const correctness.
- Function overloading.
- C++ initialization.
- Standard library fundamentals.

### Lesson 2.2 — Classes and Objects

- Classes and structures.
- Encapsulation.
- Constructors.
- Destructors.
- Member functions.
- Access modifiers.
- Class invariants.

### Lesson 2.3 — Object Lifetime and RAII

- Automatic and dynamic object lifetime.
- Resource acquisition and release.
- RAII.
- Copy semantics.
- Move semantics.
- Rule of zero.
- Resource management under exceptions.

### Lesson 2.4 — Ownership and Smart Pointers

- unique_ptr.
- shared_ptr.
- weak_ptr.
- Ownership transfer.
- Shared ownership limitations.
- Resource lifetime investigation.

### Lesson 2.5 — STL Containers

- vector.
- array.
- string.
- map and unordered_map.
- queue and deque.
- Container selection.
- Iterator validity.
- Complexity considerations.

### Lesson 2.6 — Algorithms and Generic Programming

- Iterators.
- Standard algorithms.
- Lambda expressions.
- Function templates.
- Class templates.
- Type safety.
- Practical generic interfaces.

### Lesson 2.7 — Error Handling

- Exceptions.
- Error codes.
- Optional values.
- Result-oriented interfaces.
- Exception safety.
- Error propagation across components.
- Failure recovery.

### Lesson 2.8 — Interfaces and Testable Design

- Abstract interfaces.
- Polymorphism.
- Composition.
- Dependency injection.
- Separation of concerns.
- Test doubles.
- Designing software for verification.

### Lesson 2.9 — Build Systems and Libraries

- CMake targets.
- Target-based configuration.
- Static and shared libraries.
- Include directories.
- External dependencies.
- Debug and release configurations.
- CMake presets and Ninja.

### Lesson 2.10 — Threads and Concurrency

- Processes versus threads.
- std::thread and std::jthread.
- Thread lifecycle.
- Shared state.
- Race conditions.
- Synchronization fundamentals.

### Lesson 2.11 — Synchronization and Resource Safety

- Mutexes.
- Lock guards.
- Scoped locks.
- Condition variables.
- Deadlocks.
- Atomic operations.
- Producer-consumer patterns.

### Lesson 2.12 — Concurrent Software Verification

- Deterministic concurrency tests.
- Thread coordination.
- Stress testing.
- Timing-sensitive behavior.
- Resource contention.
- Reproduction of concurrency defects.

### Lesson 2.13 — C++ Systems Mini-Project

Implement the initial packet-processing service.

Required capabilities:

- Integrate the C packet parsing library.
- Represent packets using appropriate C++ abstractions.
- Implement configurable packet filtering.
- Introduce a bounded processing queue.
- Implement worker threads.
- Handle resource ownership safely.
- Support controlled startup and shutdown.

### Phase Completion Gate

- Independently implement modular C++ components.
- Explain ownership and object lifetime.
- Demonstrate testable software architecture.
- Implement a functioning multithreaded service.
- Investigate native programming failures.
- Pass the phase regression suite.

## Phase 3 — Linux Systems Engineering and Debugging

Estimated duration: Weeks 7–9.

### Lesson 3.1 — Linux Process Architecture

- Process creation and termination.
- Process identifiers.
- Parent and child processes.
- Signals.
- Exit statuses.
- Process inspection through procfs.

### Lesson 3.2 — Virtual Memory and Resources

- Virtual address spaces.
- Stack and heap mappings.
- Memory permissions.
- File descriptors.
- Resource limits.
- Memory-mapped files.

### Lesson 3.3 — System Calls and Interprocess Communication

- System-call fundamentals.
- File operations.
- Pipes.
- Unix domain sockets.
- Shared memory concepts.
- System-call tracing with strace.

### Lesson 3.4 — Native Debugging with GDB

- Debug builds and symbols.
- Breakpoints.
- Conditional breakpoints.
- Watchpoints.
- Stack traces.
- Variable and memory inspection.
- Multithreaded debugging.

### Lesson 3.5 — Crash Investigation

- Segmentation faults.
- Abort signals.
- Core dumps.
- Postmortem debugging.
- Symbol resolution.
- Reproducible crash reports.

### Lesson 3.6 — Memory Verification

- AddressSanitizer.
- UndefinedBehaviorSanitizer.
- Valgrind.
- Memory leaks.
- Invalid memory accesses.
- Use-after-free.
- Double-free.
- Diagnostic report interpretation.

### Lesson 3.7 — Concurrency Verification

- ThreadSanitizer.
- Data races.
- Deadlocks.
- Shared resource contention.
- Reproducing intermittent failures.
- Concurrency regression scenarios.

### Lesson 3.8 — Performance Investigation

- CPU and memory metrics.
- Execution time measurement.
- perf where supported.
- Profiling fundamentals.
- Identifying performance bottlenecks.
- Debug versus release behavior.

### Lesson 3.9 — Native Binary Investigation

- ELF executable fundamentals.
- Static and dynamic linking.
- Symbol inspection.
- nm.
- readelf.
- objdump.
- Library dependency investigation.

### Lesson 3.10 — Defect Investigation Laboratory

Introduce controlled defects into isolated versions of the packet-processing service.

Investigate:

- Invalid memory access.
- Memory leaks.
- Buffer corruption.
- Race conditions.
- Deadlocks.
- Unexpected termination.
- Performance degradation.

Each defect must have a documented reproduction procedure, supporting evidence, root cause, proposed correction, and regression test.

### Phase Completion Gate

- Independently investigate native software failures.
- Demonstrate competent GDB usage.
- Interpret sanitizer diagnostics.
- Produce reproducible defect reports.
- Establish separate sanitizer-enabled build configurations.

## Phase 4 — Software Verification Engineering

Estimated duration: Weeks 10–11.

### Lesson 4.1 — Requirements and Verification Planning

- Functional requirements.
- Non-functional requirements.
- Acceptance criteria.
- Verification versus validation.
- Requirements traceability.
- Verification strategy.
- Risk-based test prioritization.

### Lesson 4.2 — Test Oracles

- Expected behavior.
- Independent reference implementations.
- Invariants.
- Assertions.
- State transitions.
- Test oracle independence.
- Avoiding circular verification.

### Lesson 4.3 — GoogleTest

- Test structure.
- Assertions.
- Test fixtures.
- Parameterized tests.
- Test organization.
- Failure diagnostics.
- CTest integration.

### Lesson 4.4 — GoogleMock and Dependency Isolation

- Test doubles.
- Mock interfaces.
- Dependency isolation.
- Interaction verification.
- Mocking limitations.
- Avoiding over-mocking.

### Lesson 4.5 — Advanced Test Design

- Equivalence partitioning.
- Boundary value analysis.
- State-based verification.
- Property-based testing.
- Randomized test scenarios.
- Reproducible random seeds.

### Lesson 4.6 — Fuzz Testing

- Fuzzing fundamentals.
- libFuzzer.
- Corpus management.
- Input mutation.
- Crash reproduction.
- Minimizing failure-inducing inputs.
- Converting discovered failures into regression tests.

### Lesson 4.7 — Fault Injection

- Allocation failure.
- Input corruption.
- Resource exhaustion.
- Controlled service termination.
- Simulated dependency failure.
- Recovery verification.

### Lesson 4.8 — Coverage and Static Analysis

- Line and branch coverage.
- Coverage limitations.
- gcov or llvm-cov.
- clang-tidy.
- Compiler diagnostics.
- Introductory mutation testing.
- Optional formal verification exercise.

### Lesson 4.9 — System Verification Suite

Build the formal verification suite for the packet-processing service.

Required artifacts:

- Requirements specification.
- Verification plan.
- Requirements-to-test traceability matrix.
- Native unit tests.
- Integration tests.
- Negative tests.
- Fuzzing configuration.
- Sanitizer configurations.
- Defect regression tests.
- Coverage reports.

### Phase Completion Gate

- Every critical requirement has associated verification evidence.
- Native regression suites execute reproducibly.
- Known defects are detected by appropriate tests.
- Coverage gaps and test limitations are documented.
- Static and dynamic analysis findings are reviewed.

## Phase 5 — Networking and DPU Architecture

Estimated duration: Weeks 12–13.

### Lesson 5.1 — Networking Foundations

- OSI and TCP/IP models.
- Ethernet frames.
- MAC addresses.
- IPv4 and IPv6 concepts.
- TCP and UDP.
- Ports.
- Network interfaces.
- Routing fundamentals.

### Lesson 5.2 — Binary Network Protocols

- Packet headers.
- Payloads.
- Network byte order.
- Length fields.
- Checksums.
- Malformed packets.
- Protocol parsing boundaries.

### Lesson 5.3 — Linux Socket Programming

- Socket creation.
- Bind and listen.
- Connections.
- Datagram communication.
- Blocking and non-blocking operations.
- Timeouts.
- Connection termination.
- Error handling.

### Lesson 5.4 — Packet Inspection and Traffic Generation

- tcpdump.
- Wireshark.
- Scapy.
- iperf3.
- Controlled traffic generation.
- Traffic capture.
- Packet-level verification.

### Lesson 5.5 — Virtual Networking Laboratory

- Linux network namespaces.
- Virtual Ethernet interfaces.
- Virtual bridges.
- Isolated network environments.
- Traffic routing.
- Controlled network impairment.

Use a Linux virtual machine if required networking functionality is unavailable in WSL2.

### Lesson 5.6 — Distributed Failure Scenarios

- Packet loss.
- Latency.
- Timeouts.
- Retries.
- Partial failures.
- Resource exhaustion.
- Backpressure.
- Duplicate or reordered messages where applicable.

### Lesson 5.7 — Telemetry and Observability

- Structured logs.
- Runtime metrics.
- Error counters.
- Throughput and latency.
- Correlation identifiers.
- Diagnostic event collection.
- Distinguishing symptoms from root causes.

### Lesson 5.8 — DPU and SmartNIC Architecture

- Network interface cards.
- SmartNICs.
- Data Processing Units.
- Hardware offloading.
- Data-plane and control-plane separation.
- DMA concepts.
- DPDK and RDMA fundamentals.
- NVIDIA BlueField architecture.
- DOCA SDK overview.

Hardware-specific development and validation are optional extensions and require appropriate hardware.

### Lesson 5.9 — Network Verification Mini-Project

Extend the packet-processing service into a virtual networking laboratory.

Required capabilities:

- Receive controlled network traffic.
- Parse and filter messages.
- Collect runtime metrics.
- Verify behavior under network impairments.
- Measure throughput and latency.
- Reproduce and investigate network-related defects.

### Phase Completion Gate

- Virtual networking environment is reproducible.
- Network traffic can be generated and inspected.
- Functional and negative networking scenarios are verified.
- Performance measurements include documented methodology.
- DPU architecture concepts can be explained accurately.

## Phase 6 — Verification Infrastructure

Estimated duration: Weeks 14–15.

### Lesson 6.1 — Typed Python Verification Architecture

- Modular Python design.
- Type annotations.
- Structured data models.
- Configuration validation.
- Error handling.
- Interface definitions.
- Separation of execution and reporting.

Existing Python knowledge should be reused after assessment.

### Lesson 6.2 — Native Test Orchestration

- subprocess execution.
- Command construction.
- Exit code interpretation.
- Timeouts.
- Standard output and error collection.
- Process termination.
- Structured execution results.

### Lesson 6.3 — pytest Infrastructure

- Fixtures.
- Parametrization.
- Environment lifecycle.
- Test configuration.
- Native executable integration.
- Artifact collection.
- Failure classification.

### Lesson 6.4 — Reproducible Environments

- Docker images.
- Build environments.
- Runtime environments.
- Dependency management.
- Environment isolation.
- Resource constraints.
- Reproducible configuration.

### Lesson 6.5 — Continuous Integration

- GitHub Actions.
- Jenkins pipelines.
- Build matrices.
- Compiler configurations.
- Test stages.
- Sanitizer stages.
- Static analysis.
- Artifact publication.
- Quality gates.

### Lesson 6.6 — Verification Reporting

- Structured JSON results.
- JUnit XML.
- HTML reports.
- Execution metadata.
- Build and commit identification.
- Failure summaries.
- Historical result comparison.

### Lesson 6.7 — Intelligent Regression Management

- Git change analysis.
- Requirement impact mapping.
- Test selection.
- Full versus selective regression.
- Flaky-test detection.
- Retry policies.
- Test quarantine principles.
- Regression execution metrics.

### Lesson 6.8 — Verification Infrastructure Mini-Project

Implement an automated verification pipeline for the packet-processing service.

The pipeline must support:

- Native compilation.
- Environment provisioning.
- Unit and integration tests.
- Network verification.
- Sanitizer execution.
- Static analysis.
- Performance verification.
- Structured reporting.
- Reproducible artifact collection.

### Phase Completion Gate

- End-to-end verification pipeline operates reproducibly.
- CI quality gates are documented and enforced.
- Failures are classified without concealing defects.
- Test evidence is retained and traceable.
- Another engineer can execute the verification workflow.

## Phase 7 — Agentic AI Verification Engineering

Estimated duration: Weeks 16–17, with earlier AI-assisted exercises throughout the curriculum.

### Lesson 7.1 — Agentic Verification Architecture

- LLM capabilities and limitations.
- Agent responsibilities.
- Tool calling.
- Deterministic versus probabilistic components.
- Workflow state.
- Agent permissions.
- Independent verification boundaries.

### Lesson 7.2 — Structured Agent Interfaces

- Typed requests and responses.
- Schema validation.
- Structured model outputs.
- Tool contracts.
- Error handling.
- Model output validation.
- Retry boundaries.

### Lesson 7.3 — Requirements and Change Analysis Agent

- Requirements extraction.
- Git diff analysis.
- Risk identification.
- Change-impact analysis.
- Verification planning.
- Requirements-to-test mapping.

### Lesson 7.4 — Test Generation Agent

- Context-aware test proposals.
- Boundary and negative scenario generation.
- Test oracle independence.
- Generated code review.
- Compilation validation.
- Duplicate test identification.
- Regression integration.

### Lesson 7.5 — Controlled Execution Agent

- Approved command execution.
- Sandboxed environments.
- Restricted filesystem access.
- Resource limits.
- Timeouts.
- Artifact collection.
- Execution evidence.
- Human approval boundaries.

### Lesson 7.6 — Failure Investigation Agent

- Structured log analysis.
- Native crash diagnostics.
- Sanitizer output interpretation.
- Failure classification.
- Root-cause hypotheses.
- Evidence correlation.
- Reproduction proposals.

AI-generated root-cause conclusions must remain hypotheses until independently verified.

### Lesson 7.7 — Coverage and Gap Analysis Agent

- Requirements coverage.
- Code coverage.
- Missing scenario identification.
- Risk prioritization.
- Test effectiveness.
- Redundant test detection.
- Verification gap reporting.

### Lesson 7.8 — Agent Orchestration

- Workflow coordination.
- Agent handoffs.
- State persistence.
- Controlled feedback loops.
- Correction limits.
- Explicit termination conditions.
- Human intervention.
- Recovery from agent failures.

### Lesson 7.9 — Agent Security and Reliability

- Prompt injection resistance.
- Treating source code and logs as untrusted data.
- Least-privilege execution.
- Secret handling.
- Restricted network access.
- Tool argument validation.
- Protection of test oracles.
- Audit logging.

### Lesson 7.10 — Agent Observability

- Structured execution traces.
- Tool call logging.
- Model and prompt versions.
- Workflow duration.
- Resource consumption.
- Token and cost tracking where applicable.
- Failure categories.
- Evidence provenance.

### Lesson 7.11 — Agent Evaluation

- Deterministic verification baseline.
- Known-defect benchmark dataset.
- Held-out evaluation scenarios.
- Defect detection rate.
- False-positive rate.
- False-negative rate.
- Generated-test effectiveness.
- Reproducibility.
- Execution time.
- Guardrail effectiveness.
- Comparative evaluation across repeated runs.

### Lesson 7.12 — Agentic Verification Integration

Integrate specialized agent workflows with the existing verification infrastructure.

Required capabilities:

- Analyze proposed software changes.
- Generate a structured verification plan.
- Propose new tests.
- Execute approved verification operations.
- Collect deterministic evidence.
- Investigate observed failures.
- Identify verification gaps.
- Produce evidence-backed reports.

The architecture may begin with a single orchestrated workflow. Additional agents should be introduced only when distinct responsibilities justify their complexity.

### Phase Completion Gate

- Agent workflows operate within documented permissions.
- AI-generated outputs undergo independent validation.
- Execution evidence is auditable.
- Known-defect benchmarks are reproducible.
- AI-assisted and non-AI verification results are compared.
- Limitations and failure modes are documented.

## Phase 8 — Final Integration and Portfolio Delivery

Estimated duration: Week 18, with additional time allocated where necessary.

### Lesson 8.1 — System Integration

- Native packet-processing service.
- Networking laboratory.
- Verification framework.
- CI pipelines.
- Agentic verification workflows.
- Reporting infrastructure.

### Lesson 8.2 — End-to-End Verification

Execute the complete verification strategy.

Include:

- Functional tests.
- Integration tests.
- Negative tests.
- Fuzz testing.
- Memory verification.
- Concurrency verification.
- Fault injection.
- Networking verification.
- Performance testing.
- Agent evaluation.

### Lesson 8.3 — Benchmarking and Engineering Assessment

- Compare deterministic and AI-assisted verification.
- Measure known-defect detection.
- Evaluate generated-test effectiveness.
- Investigate false positives and false negatives.
- Measure execution costs where applicable.
- Document reproducibility limitations.
- Identify opportunities for future improvement.

### Lesson 8.4 — Portfolio Preparation

- Professional README.
- Architecture diagrams.
- Requirements specification.
- Verification plan.
- Traceability matrix.
- Reproduction instructions.
- Sample verification reports.
- Defect investigation reports.
- Benchmark results.
- Demonstration scenarios.
- Known limitations.

### Lesson 8.5 — Technical Interview Preparation

- C and C++ programming.
- Memory management.
- Linux debugging.
- Concurrency.
- Networking fundamentals.
- Software verification design.
- Verification infrastructure.
- Agentic AI reliability.
- Engineering trade-off discussions.
- Final project architecture explanation.

### Lesson 8.6 — Final Engineering Review

- Review SKILL_MATRIX.md.
- Identify achieved competencies.
- Identify outstanding competencies.
- Validate all mandatory project artifacts.
- Review security and reliability boundaries.
- Perform final regression testing.
- Prepare a versioned portfolio release.

### Phase Completion Gate

- Final project can be reproduced from documented instructions.
- Essential competencies are supported by evidence.
- Verification infrastructure passes defined quality gates.
- Agentic workflows are independently evaluated.
- Project limitations are clearly documented.
- The complete architecture can be explained and demonstrated independently.

## 4. Continuous AI Integration Policy

AI-assisted engineering activities may be introduced during every phase.

| Phase | AI-Assisted Activities |
|---|---|
| C programming | Code explanation and defect hypotheses |
| C++ programming | Design review and ownership analysis |
| Linux debugging | Diagnostic interpretation |
| Software verification | Test proposals and coverage analysis |
| Networking | Traffic analysis and failure investigation |
| Infrastructure | Workflow assistance and failure classification |
| Agentic engineering | Controlled autonomous verification workflows |
| Final integration | Comparative evaluation and reporting |

AI assistance should gradually progress from supervised recommendations to controlled workflow execution.

Independent competency assessments must include tasks completed without relying on generated solutions.

## 5. Assessment Strategy

### Lesson Assessment

- Explain relevant concepts.
- Complete practical exercises.
- Verify expected behavior.
- Investigate intentionally introduced failures.
- Document results.

### Phase Assessment

- Complete the required engineering artifact.
- Pass deterministic regression tests.
- Demonstrate relevant competency targets.
- Document known limitations.
- Complete an independent technical assessment.

### Final Assessment

The final assessment follows the completion criteria defined in SKILL_MATRIX.md.

Calendar completion does not imply competency completion.

## 6. Scope Control

The curriculum must remain aligned with the target engineering roles and final project.

Topics should not be expanded solely because they are technically interesting.

Additional material must satisfy at least one of the following conditions:

- Supports a documented target competency.
- Resolves an implementation blocker.
- Improves verification reliability.
- Improves final project maintainability.
- Addresses a relevant industry requirement.

Advanced specialization should be documented separately when it is not necessary for the core project.

The course should not become an exhaustive C++ language course, Linux kernel development course, networking certification program, semiconductor verification course, or machine learning research program.

## 7. Repository and Documentation Policy

After every completed lesson:

1. Review implementation changes.
2. Execute relevant regression tests.
3. Investigate unexpected failures.
4. Clean temporary artifacts.
5. Update COURSE_NOTES.md.
6. Update COURSE_STATE.md.
7. Review Git changes.
8. Validate staged content.
9. Commit and push verified changes.

Do not mark incomplete lessons as completed.

Do not claim test results that have not been observed.

## 8. Course Resumption Procedure

Before continuing the course:

1. Review COURSE_STATE.md.
2. Review recent COURSE_NOTES.md entries.
3. Inspect recent Git commits.
4. Confirm the local working tree state.
5. Review the current lesson's objectives.
6. Verify existing implementation and regression status.
7. Continue from the first incomplete activity.

Do not repeat completed material unless reassessment identifies a specific competency gap.

## 9. Planned Final Deliverable

Agentic Systems Verification Platform (ASVP).

A reproducible, AI-assisted systems software verification platform for a Linux-based, network-oriented C/C++ service.

The project will demonstrate native development, systems debugging, networking, requirements-driven verification, automated infrastructure, and controlled agentic AI workflows.

Detailed architecture and acceptance criteria will be defined in PROJECT_DESIGN.md.

## 10. Initial Continuation Point

The initial curriculum and project documentation have been prepared.

No technical lessons have started.

The course remains inactive until explicitly started.

The first technical activity will be Phase 0, Lesson 0.1 — Development Environment.
