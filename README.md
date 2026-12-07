# Agentic Software Verification

## Project Overview

A practical, job-driven engineering project focused on systems-level software verification, native software development, verification infrastructure, and agentic AI.

The project combines traditional deterministic verification techniques with AI-assisted engineering workflows to investigate software defects, improve test coverage, analyze failures, and support reliable software delivery.

## Project Status

**PREPARED — NOT STARTED**

The initial curriculum, architecture, engineering competency matrix, verification strategy, and AI operating policies have been established.

Technical implementation has not started. The project remains inactive until an explicit decision is made to begin the course.

## Engineering Objectives

- Develop practical C and modern C++ programming skills.
- Build a deeper understanding of Linux systems programming.
- Investigate memory management, concurrency, and networking behavior.
- Design requirements-driven software verification strategies.
- Develop automated verification infrastructure for native software.
- Apply static analysis, sanitizers, fuzzing, and performance testing.
- Integrate specialized AI agents into verification workflows.
- Evaluate AI-assisted verification against deterministic engineering baselines.

## Planned Technology Stack

| Domain | Technologies |
|---|---|
| Programming | C, C++17/20, Python, Bash |
| Operating systems | Linux, WSL2 |
| Build systems | CMake, Ninja, GCC, Clang |
| Testing | GoogleTest, GoogleMock, CTest, pytest |
| Debugging | GDB, Valgrind |
| Runtime analysis | ASan, UBSan, TSan |
| Static analysis | clang-tidy |
| Fuzzing | libFuzzer |
| Networking | TCP/IP, Linux sockets, Scapy, Wireshark |
| Infrastructure | Docker, Jenkins, GitHub Actions |
| Agentic AI | Tool calling, structured outputs, agent orchestration, sandboxed execution |

Technology selections are provisional and may evolve during development.

## Planned Learning Roadmap

| Phase | Focus | Lessons | Status |
|---|---|---:|---|
| 0 | Environment and competency assessment | 3 | Not started |
| 1 | C programming | 9 | Not started |
| 2 | Modern C++ programming | 13 | Not started |
| 3 | Linux systems engineering and debugging | 10 | Not started |
| 4 | Software verification engineering | 9 | Not started |
| 5 | Networking and DPU architecture | 9 | Not started |
| 6 | Verification infrastructure and CI/CD | 8 | Not started |
| 7 | Agentic AI verification | 12 | Not started |
| 8 | Final integration and portfolio delivery | 6 | Not started |
| **Total** | | **79** | **Not started** |

The curriculum defines 156 technical competency entries across 11 engineering domains.

Progress is measured through demonstrated engineering competency rather than time spent studying.

## Final Project: Agentic Systems Verification Platform

The planned final project is an AI-assisted software verification platform targeting a Linux-based C/C++ packet-processing service.

### Software Under Test

- Binary packet parsing and validation.
- Configurable packet filtering.
- Multithreaded packet processing.
- Memory and resource management.
- Runtime metrics and performance monitoring.

### Verification Infrastructure

- Requirements traceability.
- Unit and integration testing.
- Negative and boundary testing.
- Memory and concurrency analysis.
- Fuzz testing.
- Fault injection.
- Performance regression testing.
- Automated CI execution and reporting.

### Agentic AI Integration

Specialized AI agents will support:

- Requirements analysis and verification planning.
- Source code analysis.
- Change-impact analysis.
- Test case generation.
- Controlled test execution.
- Failure investigation and defect triage.
- Coverage analysis and verification gap identification.

AI-generated recommendations will be evaluated using independent, reproducible verification mechanisms.

The deterministic verification infrastructure must remain operational independently of the AI layer.

## Engineering Principles

1. Deterministic evidence takes precedence over AI-generated conclusions.
2. Verification results must be reproducible.
3. Requirements, tests, and defects must be traceable.
4. AI agents operate within explicitly defined permissions.
5. AI-generated changes require independent validation.
6. Failing tests must not be modified solely to obtain passing results.
7. Engineering decisions and limitations must be documented.
8. Security, maintainability, and correctness take precedence over automation volume.
9. Architectural complexity must be justified by engineering requirements.
10. Competencies must be demonstrated through practical, independently verifiable evidence.

## Industry Relevance

The project is inspired by software verification challenges in systems software, networking, embedded environments, and Data Processing Unit (DPU) architectures.

The curriculum draws upon industry requirements for native software verification and agentic AI engineering.

The core implementation will use accessible software-based environments without requiring specialized DPU hardware.

This is an independent engineering project and is not affiliated with NVIDIA or any other hardware vendor.

## Project Documentation

The following documentation establishes the project baseline:

| Document | Purpose |
|---|---|
| [TARGET_ROLE.md](TARGET_ROLE.md) | Industry requirements and reference roles |
| [SKILL_MATRIX.md](SKILL_MATRIX.md) | Engineering competencies and assessment criteria |
| [COURSE_PLAN.md](COURSE_PLAN.md) | Detailed engineering curriculum |
| [PROJECT_DESIGN.md](PROJECT_DESIGN.md) | Project architecture and acceptance criteria |
| [COURSE_STATE.md](COURSE_STATE.md) | Current progress and continuation point |
| [COURSE_NOTES.md](COURSE_NOTES.md) | Engineering and learning history |
| [AGENTS.md](AGENTS.md) | AI agent responsibilities, permissions, and operating rules |

## License

To be determined.