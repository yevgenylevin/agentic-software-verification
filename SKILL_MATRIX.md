# Engineering Competency Matrix

## Purpose

This document defines the technical competencies required for the Agentic Software Verification project.

Competencies are derived from industry requirements, systems software verification practices, and the engineering objectives described in TARGET_ROLE.md.

Progress is measured through demonstrated engineering capability rather than time spent studying.

## Competency Levels

| Level | Definition |
|---|---|
| L0 | Competency not yet assessed |
| L1 | Understand concepts and terminology |
| L2 | Complete practical tasks with guidance |
| L3 | Independently implement, verify, and debug solutions |
| L4 | Design, optimize, and explain engineering trade-offs |

These levels represent project-specific competency milestones rather than professional certifications or seniority levels.

## Priority Definitions

- P0 — Essential to the target engineering roles.
- P1 — Important supporting engineering competency.
- P2 — Advanced or optional specialization.

## 1. C Programming

| Competency | Priority | Target |
|---|---|---|
| Data types and control flow | P0 | L3 |
| Functions and modular programming | P0 | L3 |
| Pointers and memory addressing | P0 | L3 |
| Arrays and strings | P0 | L3 |
| Structures and enumerations | P0 | L3 |
| Dynamic memory allocation | P0 | L3 |
| Bitwise operations | P0 | L3 |
| Binary data representation | P0 | L3 |
| Error handling | P0 | L3 |
| Compilation and linking | P0 | L3 |
| Undefined behavior | P0 | L3 |
| Function pointers | P1 | L3 |

### Required Evidence

Implement, test, and debug a binary packet parser with explicit memory management and input validation.

## 2. Modern C++

| Competency | Priority | Target |
|---|---|---|
| Classes and object-oriented programming | P0 | L3 |
| References and const correctness | P0 | L3 |
| Constructors and destructors | P0 | L3 |
| Object lifetime and RAII | P0 | L3 |
| Smart pointers and ownership | P0 | L3 |
| STL containers and algorithms | P0 | L3 |
| Error handling and exceptions | P0 | L3 |
| Move semantics | P1 | L3 |
| Templates and generic programming | P1 | L3 |
| Interfaces and dependency injection | P0 | L3 |
| Threads and synchronization | P0 | L3 |
| Mutexes and condition variables | P0 | L3 |
| Atomic operations | P1 | L2 |
| Advanced lock-free programming | P2 | L1 |

### Required Evidence

Develop a modular, multithreaded packet-processing service with deterministic resource ownership, testable interfaces, and documented concurrency behavior.

## 3. Python Verification Engineering

| Competency | Priority | Target |
|---|---|---|
| Modular Python development | P0 | L3 |
| Object-oriented design | P0 | L3 |
| Type annotations | P0 | L3 |
| Structured data models | P0 | L3 |
| Exception handling | P0 | L3 |
| pytest fixtures and parametrization | P0 | L3 |
| Subprocess management | P0 | L3 |
| API integration | P0 | L3 |
| Logging and configuration | P0 | L3 |
| Concurrent execution | P1 | L3 |
| Asynchronous programming | P1 | L3 |
| Packaging and dependency management | P1 | L3 |
| Performance profiling | P1 | L2 |

### Required Evidence

Develop a typed Python verification orchestration framework capable of executing native software tests, collecting structured results, managing failures, and producing reproducible reports.

Previously demonstrated Python competencies may be reassessed rather than taught again.

## 4. Linux Systems Engineering

| Competency | Priority | Target |
|---|---|---|
| Linux command-line operations | P0 | L3 |
| Processes and threads | P0 | L3 |
| Signals and process lifecycle | P0 | L3 |
| File descriptors | P0 | L3 |
| Virtual memory fundamentals | P0 | L3 |
| System calls | P0 | L3 |
| Shared and static libraries | P0 | L3 |
| Interprocess communication | P1 | L3 |
| Permissions and isolation | P0 | L3 |
| Linux namespaces | P1 | L3 |
| CPU and memory profiling | P1 | L3 |
| Kernel architecture fundamentals | P2 | L1 |

### Required Evidence

Investigate native software behavior using Linux process inspection, system-call tracing, runtime metrics, and controlled failure scenarios.

## 5. Native Software Debugging

| Competency | Priority | Target |
|---|---|---|
| GDB debugging | P0 | L3 |
| Breakpoints and watchpoints | P0 | L3 |
| Stack trace analysis | P0 | L3 |
| Core dump investigation | P0 | L3 |
| Segmentation fault analysis | P0 | L3 |
| Memory leak detection | P0 | L3 |
| AddressSanitizer | P0 | L3 |
| UndefinedBehaviorSanitizer | P0 | L3 |
| ThreadSanitizer | P0 | L3 |
| Valgrind | P1 | L3 |
| strace | P0 | L3 |
| perf profiling | P1 | L2 |
| Binary inspection | P1 | L2 |

### Required Evidence

Produce reproducible defect investigations covering memory corruption, segmentation faults, resource leaks, race conditions, and performance regressions.

Each investigation must include symptoms, reproduction steps, supporting evidence, root-cause analysis, and regression verification.

## 6. Software Verification

| Competency | Priority | Target |
|---|---|---|
| Requirements analysis | P0 | L4 |
| Verification planning | P0 | L4 |
| Requirements-to-test traceability | P0 | L3 |
| Test oracle design | P0 | L3 |
| Unit testing | P0 | L3 |
| Integration testing | P0 | L3 |
| Boundary and negative testing | P0 | L3 |
| GoogleTest and GoogleMock | P0 | L3 |
| State-based testing | P1 | L3 |
| Property-based testing | P1 | L3 |
| Fuzz testing | P0 | L3 |
| Fault injection | P0 | L3 |
| Regression testing | P0 | L4 |
| Coverage analysis | P0 | L3 |
| Mutation testing | P1 | L2 |
| Static analysis | P0 | L3 |
| Performance verification | P0 | L3 |
| Formal verification fundamentals | P2 | L1 |

### Required Evidence

Develop a requirements-driven verification suite demonstrating functional correctness, robustness, reliability, and measurable defect detection capabilities.

Code coverage alone must not be treated as proof of correctness.

## 7. Networking and Distributed Systems

| Competency | Priority | Target |
|---|---|---|
| Ethernet and packet structure | P0 | L3 |
| TCP/IP and UDP | P0 | L3 |
| Binary protocol parsing | P0 | L3 |
| Linux socket programming | P0 | L3 |
| Network interfaces and routing | P1 | L3 |
| Packet capture and inspection | P0 | L3 |
| Traffic generation | P0 | L3 |
| Virtual networking environments | P0 | L3 |
| Latency and throughput measurement | P0 | L3 |
| Packet loss and network failure simulation | P1 | L3 |
| Timeouts and retries | P0 | L3 |
| Distributed failure modes | P1 | L3 |
| Telemetry and observability | P0 | L3 |
| DPDK fundamentals | P2 | L1 |
| RDMA fundamentals | P2 | L1 |
| DPU and SmartNIC architecture | P1 | L2 |
| NVIDIA BlueField and DOCA concepts | P1 | L2 |

### Required Evidence

Build a reproducible virtual network laboratory supporting traffic generation, packet inspection, failure simulation, and performance verification.

Hardware-specific competencies require separate practical access to suitable equipment.

## 8. Build and Verification Infrastructure

| Competency | Priority | Target |
|---|---|---|
| GCC and Clang | P0 | L3 |
| CMake | P0 | L3 |
| Ninja | P1 | L3 |
| CTest | P0 | L3 |
| Git workflows | P0 | L3 |
| Code review | P0 | L3 |
| Docker | P0 | L3 |
| Jenkins pipelines | P1 | L3 |
| GitHub Actions | P0 | L3 |
| Automated regression execution | P0 | L4 |
| Test environment provisioning | P0 | L3 |
| Test artifacts and reporting | P0 | L3 |
| Quality gates | P0 | L3 |
| Change-impact analysis | P1 | L3 |
| Intelligent test selection | P1 | L3 |
| Flaky-test detection | P1 | L3 |
| Gerrit workflow concepts | P2 | L2 |

### Required Evidence

Implement a reproducible verification pipeline supporting native compilation, automated tests, static analysis, sanitizers, regression execution, and artifact collection.

## 9. Agentic AI Engineering

| Competency | Priority | Target |
|---|---|---|
| LLM capabilities and limitations | P0 | L3 |
| Prompt and context engineering | P0 | L3 |
| Structured model outputs | P0 | L3 |
| Tool calling | P0 | L3 |
| Typed agent interfaces | P0 | L3 |
| Agent orchestration | P0 | L3 |
| Workflow state management | P0 | L3 |
| Controlled feedback and correction loops | P0 | L3 |
| Context and memory management | P1 | L3 |
| Agent permissions | P0 | L3 |
| Sandboxed execution | P0 | L3 |
| Human approval gates | P0 | L3 |
| Independent test oracles | P0 | L3 |
| AI-assisted test generation | P0 | L3 |
| AI-assisted failure investigation | P0 | L3 |
| Agent observability | P0 | L3 |
| Agent evaluation and benchmarking | P0 | L3 |
| Prompt injection resistance | P0 | L3 |
| Model and prompt version management | P1 | L3 |
| Execution cost and resource management | P1 | L3 |
| Retrieval-augmented generation | P2 | L2 |

### Required Evidence

Develop controlled AI-assisted verification workflows capable of analyzing requirements, proposing tests, executing approved operations, investigating failures, and identifying verification gaps.

All conclusions must be supported by independently verifiable evidence.

## 10. AI Verification Evaluation

| Competency | Priority | Target |
|---|---|---|
| Deterministic baseline design | P0 | L3 |
| Benchmark dataset construction | P0 | L3 |
| Known-defect evaluation | P0 | L3 |
| False-positive analysis | P0 | L3 |
| False-negative analysis | P0 | L3 |
| Generated-test effectiveness | P0 | L3 |
| Reproducibility measurement | P0 | L3 |
| Execution time measurement | P1 | L3 |
| Token and cost measurement | P1 | L3 |
| Agent failure classification | P0 | L3 |
| Guardrail effectiveness evaluation | P0 | L3 |

### Required Evidence

Compare AI-assisted verification against a deterministic non-AI baseline using documented, repeatable benchmark scenarios.

Evaluation must distinguish improvements in verification quality from improvements in execution speed or engineering productivity.

## 11. Engineering Communication

| Competency | Priority | Target |
|---|---|---|
| Technical documentation | P0 | L4 |
| Architecture documentation | P0 | L3 |
| Verification reports | P0 | L4 |
| Defect reporting | P0 | L4 |
| Root-cause analysis | P0 | L3 |
| Engineering trade-off analysis | P0 | L3 |
| Reproduction instructions | P0 | L4 |
| Technical presentation | P1 | L3 |

### Required Evidence

Maintain professional documentation sufficient for another engineer to understand, reproduce, review, and extend the project.

## Assessment Policy

A competency may be marked as achieved only when supported by appropriate evidence.

Acceptable evidence includes:

- Independently completed practical exercises.
- Working implementations.
- Passing deterministic regression tests.
- Reproducible debugging investigations.
- Documented engineering decisions.
- Verified CI pipeline executions.
- Benchmark results.
- Technical explanations demonstrating understanding.

AI-generated implementations do not independently establish competency.

The engineer must be capable of explaining the implementation, identifying its limitations, modifying its behavior, and investigating failures.

## Progress Tracking

Initial assessment status: NOT STARTED.

Individual competency assessments will begin when the course starts.

Progress will be recorded in COURSE_STATE.md and COURSE_NOTES.md, with references to relevant implementation files, tests, and Git commits.

Target competency levels may be revised when justified by updated industry requirements or practical project constraints.

## Completion Criteria

The core curriculum is considered complete when:

1. Essential P0 competencies have been demonstrated at their defined target levels.
2. Required portfolio evidence is available and reproducible.
3. The final verification platform passes its documented quality gates.
4. Agentic verification workflows have been independently evaluated.
5. Known limitations and outstanding technical risks are documented.
6. The project can be explained and demonstrated without relying exclusively on AI assistance.

Optional P2 competencies are not required for core curriculum completion.