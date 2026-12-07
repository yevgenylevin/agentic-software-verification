# Course Notes

## Course Identity

- Course: Software Verification and Agentic AI Engineering
- Project: Agentic Systems Verification Platform (ASVP)
- Repository: https://github.com/yevgenylevin/agentic-software-verification
- Course status: PREPARED — NOT STARTED

## Documentation Purpose

This document maintains a chronological record of engineering activities, technical learning, implementation decisions, verification results, and identified limitations.

COURSE_STATE.md provides the current continuation checkpoint, while this document preserves the historical context.

---

## 2026-12-07 — Course Planning and Repository Preparation

### Objectives

- Establish a job-driven systems software verification curriculum.
- Identify relevant industry competencies.
- Define a practical engineering portfolio project.
- Integrate agentic AI into traditional software verification workflows.
- Prepare a repository that supports future course continuation.

### Industry References

Two NVIDIA software verification positions were selected as curriculum references:

- Software Verification Engineer, DOCA — JR2029337.
- Software Verification Engineer — JR2027793.

The combined curriculum addresses native software development, Linux systems engineering, networking, Python verification infrastructure, and reliable agentic AI workflows.

Detailed reference requirements are maintained in TARGET_ROLE.md.

### Curriculum Baseline

- 9 curriculum phases, including environment preparation.
- 79 individual lessons.
- 156 defined competency entries.
- Estimated duration: 18 weeks, subject to demonstrated competency.
- Estimated effort: 160–240 hours, subject to reassessment.
- Final deliverable: Agentic Systems Verification Platform.

No technical lessons have started.

### Repository Initialization

- Public GitHub repository created.
- Default branch: main.
- Initial commit: 35f1004.
- Local repository cloned.
- Remote configuration verified.
- Initial local and remote synchronization verified.

### Preparation Documents

- README.md — project overview and objectives.
- TARGET_ROLE.md — industry reference requirements.
- SKILL_MATRIX.md — engineering competency targets.
- COURSE_PLAN.md — detailed curriculum.
- PROJECT_DESIGN.md — proposed system architecture.
- COURSE_STATE.md — progress and continuation tracking.
- COURSE_NOTES.md — chronological engineering history.
- AGENTS.md — planned AI assistance and operating policies.

### Engineering Decisions

1. The curriculum focuses on software verification rather than semiconductor design verification.
2. C and modern C++ form the native software development foundation.
3. Python provides the primary verification orchestration layer.
4. Linux provides the principal execution and debugging environment.
5. The final project uses a deliberately limited binary network protocol.
6. Specialized DPU hardware is not required for the core project.
7. Deterministic verification must remain operational independently of AI.
8. Agentic AI complexity must be justified by measurable engineering value.
9. Previously acquired competencies may be reassessed and reused.
10. Curriculum expansion must support documented engineering objectives.
11. Course progression is competency-driven rather than calendar-driven.
12. Repository preparation does not constitute the start of technical implementation.

### Planned Final Project

The Agentic Systems Verification Platform will combine:

- Native C packet parser.
- Modern C++ packet-processing service.
- Virtual networking laboratory.
- Deterministic verification framework.
- Python verification orchestration.
- Continuous integration pipelines.
- Controlled agentic AI workflows.
- Comparative verification benchmarks.

Detailed architectural decisions and acceptance criteria are maintained in PROJECT_DESIGN.md.

### Preparation Verification

The following preliminary checks have been performed:

- GitHub repository accessibility and visibility.
- Local repository initialization.
- Git remote configuration.
- Initial branch synchronization.
- Planning document creation.
- Curriculum lesson count.
- Competency matrix entry count.
- Project design section count.
- UTF-8 document readability.
- Tracked-file whitespace validation.

Final staged-content validation and repository synchronization remain pending.

### Outstanding Decisions

- Linux distribution and toolchain versions.
- Native development environment configuration.
- Binary protocol specification.
- Verification library versions.
- AI model and orchestration framework.
- Execution isolation implementation.
- Benchmark methodology.
- Quantitative quality thresholds.
- Repository licensing.

These decisions are intentionally deferred until the relevant course activities.

### Continuation Point

Initial repository preparation is complete.

The curriculum, competency matrix, architecture, course state, and AI operating policies are established.

Final staged-content validation and repository synchronization are required before closing the preparation activity.

The course remains inactive until explicitly started.

First technical lesson: Phase 0, Lesson 0.1 — Development Environment.

No technical lessons, implementations, regression tests, or benchmarks have been executed.

---

## Future Lesson Documentation Template

Use the following structure for subsequent lesson entries.

### Date and Lesson Identifier

Record the execution date, phase, lesson number, and lesson title.

### Objectives

Describe the intended technical competencies and practical outcomes.

### Concepts Covered

Record relevant technical concepts and their engineering applications.

### Practical Activities

Document completed exercises, implementation changes, and investigations.

### Files Created or Modified

Reference relevant source files, tests, configuration files, and documentation.

### Verification Results

Record observed results, including:

- Executed commands.
- Test counts.
- Passing and failing tests.
- Exit codes.
- Compiler diagnostics.
- Static or dynamic analysis findings.
- Relevant execution measurements.

Do not report unobserved or hypothetical results as verified evidence.

### Defects and Troubleshooting

Document encountered failures, reproduction steps, investigations, corrections, and regression evidence.

### Engineering Decisions

Record significant design choices, alternatives, trade-offs, and justifications.

### AI-Assisted Activities

When applicable, document:

- AI assistance used.
- Purpose of the assistance.
- Generated recommendations or implementations.
- Independent verification performed.
- Identified limitations or incorrect outputs.

### Competency Assessment

Record demonstrated competencies with references to supporting engineering evidence.

### Outstanding Work

Identify incomplete activities, unresolved defects, and known limitations.

### Git Checkpoint

Record the relevant commit identifier and synchronization status when verified.

### Next Continuation Point

Identify the first incomplete activity or next planned lesson.

Do not mark a lesson as completed until its required completion criteria have been satisfied.

---

## Documentation Rules

- Preserve historical entries.
- Correct factual errors transparently.
- Distinguish observed results from planned activities.
- Record significant engineering decisions and limitations.
- Reference reproducible evidence wherever possible.
- Do not include credentials, secrets, or sensitive personal information.
- Keep COURSE_STATE.md synchronized with the latest verified progress.
- Avoid unnecessary repetition of source code and technical documentation.
- Maintain sufficient context for independent course continuation.
