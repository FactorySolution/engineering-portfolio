# Agentic Software Engineering Factory

> A human-governed development workflow for legacy enterprise software.

**Status:** Functional R&D prototype, undergoing validation on small projects. Not a large-scale production deployment.

## The engineering problem

Coding agents can assist with implementation, but mature enterprise systems impose constraints that generic code-generation workflows do not automatically handle: legacy compilers, existing architecture, business rules, validation requirements and controlled release processes.

The objective is to coordinate AI-assisted investigation, planning and implementation without removing human responsibility for engineering decisions.

## Architecture

```mermaid
flowchart TD
    A[Ticket and requirements] --> B[AI investigation and planning]
    B --> C{Human plan approval}
    C -->|Approved| D[Isolated implementation]
    C -->|Revise| B
    D --> E[Verification and review]
    E --> F{Human acceptance}
    F -->|Revise| D
    F -->|Approved| G[Explicit merge request publication]
    G --> H[Human merge and status synchronization]
```

The diagram describes the intended controlled workflow. A monitoring dashboard provides visibility into execution state.

## Engineering decisions

| Decision | Rationale |
| --- | --- |
| Explicit workflow stages | Keep execution state visible and decisions traceable. |
| Technology-specific skills and architectural context | Give agents the constraints they need to work in an existing codebase. |
| Isolated implementation | Reduce interference with the main development workspace. |
| Verification and review gates | Require evidence before advancing a change. |
| Human approval and explicit publication | Retain responsibility for changes and merge decisions. |
| GitLab integration | Connect engineering work to existing issue and merge request processes. |

## My contribution

I designed and developed the prototype, including the agent workflow, project-specific context, human approval stages and GitLab integration. The primary motivation is to make controlled AI-assisted development practical for legacy Delphi 7 applications.

## Validation and limitations

The prototype is being validated on small projects. Merge request publication, human merge and status synchronization have been exercised. Large-scale adoption, sustained productivity improvement and production readiness have not yet been established.

Next steps include broader validation against legacy build constraints, regression testing and measurement of delivery outcomes.

## Technology focus

Agent orchestration, Codex CLI, Git, GitLab, workflow state, context engineering and human-in-the-loop governance.

This case study intentionally omits client identities, internal code, infrastructure details and proprietary business rules.

[Back to portfolio](../README.md)
