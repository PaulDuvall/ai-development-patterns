# Experimental Pattern Notes

This file tracks ideas that are not yet full catalog patterns. Formal experimental patterns live in
[README.md](README.md).

## Pattern Exploration Queue

### Team Compression

**Status**: Early exploration
**Date Added**: 2025-07-05

**Description**: Explore whether AI-assisted development can let a smaller cross-functional team
own intent, implementation, and validation without weakening quality, operational coverage, or
human accountability.

**Potential Use Cases**:

- Testing whether one small team can own a narrowly bounded product slice end to end
- Measuring which coordination tasks agents can reduce without hiding decisions
- Identifying the point at which specialist expertise remains necessary
- Comparing throughput and defect escape rates before changing team structure

**Research Lead**:

- [AI Engineer World's Fair 2025: Tiny Teams](https://www.youtube.com/watch?v=xhKgTkzSmuQ) — a
  source to evaluate, not verified adoption evidence.

**Research Questions**:

1. Which work can a smaller team own without losing security, accessibility, operations, or domain
   expertise?
2. Do lead time and coordination cost improve after controlling for product scope and team
   experience?
3. What quality, reliability, and workload signals should prevent further team-size reduction?
4. When should the team add a specialist instead of adding another agent or automation step?

**Related Patterns**:

- [Agent Readiness](../README.md#agent-readiness) — establishes whether the codebase and team can
  support more AI-assisted work.
- [Developer Lifecycle](../README.md#developer-lifecycle) — keeps end-to-end ownership explicit.
- [Parallel Agents](../README.md#parallel-agents) — provides isolated concurrency without implying
  that human roles are interchangeable.
- [Handoff Protocols](README.md#handoff-protocols) — preserves review and takeover boundaries.

**Anti-patterns to Avoid**:

- Reducing headcount before measuring delivery quality, operational load, and failure recovery
- Treating generated output as a substitute for missing security or domain expertise
- Reporting revenue or throughput changes as an AI effect without controlling for scope and market

---

### Voice-to-Code Interface

**Status**: Early exploration
**Date Added**: 2025-12-04

**Description**: Use voice input tools to dictate prompts, commands, and limited code while
preserving keyboard or pointer fallback for precision work.

**Potential Use Cases**:

- Accessibility for developers with mobility limitations
- Reduced repetitive strain during prompt-heavy work
- Faster high-level prompt composition
- Hands-free code review and navigation

**Tools to Evaluate**:

- [Wispr Flow](https://wisprflow.ai/)
- [Talon Voice](https://talonvoice.com/)
- [Cursorless](https://www.cursorless.org/)
- Native operating-system voice control

**Research Questions**:

1. How accurately does voice input handle identifiers and technical vocabulary?
2. Which tasks benefit from voice rather than keyboard input?
3. How should sensitive dictated content be detected and redacted?
4. Does voice input improve throughput without increasing correction time?

**Related Patterns**:

- [Tool Integration](../README.md#tool-integration) — voice is an input tool.
- [Developer Lifecycle](../README.md#developer-lifecycle) — voice may trigger workflow steps.
- [Agent Memory](../README.md#agent-memory) — transcripts can become retained context.

**Anti-patterns to Avoid**:

- Voice-only workflows without a precision fallback
- Dictating secrets or regulated data into unapproved transcription services
- Treating transcription confidence as code correctness

---

### Mention Delegation

**Status**: Early exploration
**Date Added**: 2026-07-10

**Description**: Trigger asynchronous agent work by mentioning an agent in an existing collaboration
thread so the request inherits bounded context and reports status back to the same surface.

This exploration owns only the **trigger**. [Code Research](../README.md#code-research) owns
investigative intent; [Long-Running Orchestration](README.md#long-running-orchestration) owns
duration, durable state, and checkpoints; [Bounded Autonomy](../README.md#bounded-autonomy) owns
turn, spend, time, stall, and divergence limits; and
[Handoff Protocols](README.md#handoff-protocols) owns return, approval, correction, and takeover.

**Potential Use Cases**:

- Assigning a repository task from a Slack or Teams discussion
- Turning incident or support conversations into agent-executed follow-up work
- Letting non-IDE collaborators request analysis, documentation, issues, or pull requests
- Preserving a visible delegation and status trail in the originating thread

**Tools to Evaluate**:

- [Claude in Slack](https://www.anthropic.com/news/introducing-claude-tag)
- [GitHub Copilot coding agent for Slack](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/integrate-cloud-agent-with-slack)
- [ChatGPT workspace agents](https://help.openai.com/en/articles/20001143-chatgpt-workspace-agents-for-enterprise-and-business)

**Trigger Contract**:

```yaml
mention_delegation:
  requester: user-123
  source_thread: slack:C0123:1720000000.0001
  requested_scope: repository-analysis
  authorization: read-only
  context_policy: summarize-and-redact
  accepted_statuses: [queued, running, blocked, completed]
  mutation_requires_separate_approval: true
```

**Research Questions**:

1. What permission model prevents a casual mention from granting repository write access?
2. How should private thread context be redacted before becoming durable task context?
3. Which status markers make queued, blocked, and completed work visible?
4. When should a mention create a durable issue or pull request?

**Related Patterns**:

- [Handoff Protocols](README.md#handoff-protocols) — receives completed or blocked work.
- [Long-Running Orchestration](README.md#long-running-orchestration) — persists state after the trigger.
- [Code Research](../README.md#code-research) — supplies one bounded asynchronous intent.

**Anti-patterns to Avoid**:

- Treating every mention as authorization to mutate a repository
- Persisting sensitive conversation context in a public issue or pull request
- Hiding agent status in side threads without clear ownership
- Executing incident-response mutations from a mention without explicit approval

---

### Dependency Slicing

**Status**: Early exploration
**Date Added**: 2026-12-15

**Description**: Have an agent find which parts of each dependency the code calls, remove the
dependencies nothing calls, and reimplement only the called parts, each verified against a
reference spec.

This exploration removes a dependency. [Dependency Migration](README.md#dependency-migration) moves
a dependency to a new version and keeps it.

**Potential Use Cases**:

- Auditing which parts of each dependency a codebase calls before changing anything
- Removing dependencies that nothing calls but that still load on every boot
- Reducing build time and memory for a small application that uses a narrow slice of its framework
- Shrinking the package supply-chain surface where a slice is small and has a public reference spec

**Research Lead**:

- Erik Meijer, "[The AI Chop Shop: Everything You Ship Will Be Stolen](https://tessl.io/speaker/erik-meijer)",
  keynote, AI DevCon NYC, 4 Nov 2026 — attended in person by the maintainer. Reimplementation is
  one point in a broader talk on IP and provenance. A source to evaluate, not verified adoption
  evidence.
- Ian Johnson, "[I deleted every dependency in my side project](https://blog.tacoda.dev/i-deleted-every-dependency-in-my-side-project-f123fa9530e9)",
  15 Nov 2026 — one practitioner's run on one app. A source to evaluate, not verified adoption
  evidence.

**Reported Results** (Johnson; one app, one machine, one run each way; not reproduced here):

| Measure | Before | After |
|---------|--------|-------|
| Gems | 112 | 0 |
| npm packages | 134 | 0 |
| App's own code (lines) | 1,615 | 2,411 (+796) |
| Image build, no cache | 68.1 s | 1.3 s |
| Memory | 237.8 MiB | 28.2 MiB |

- 4 gems had zero callers but loaded on every boot (same single run).
- The agent hand-wrote a Postgres wire client, including SCRAM-SHA-256 auth, and checked its proof
  math against the RFC 7677 example values.
- A missing `TCP_NODELAY` setting caused a stall of about 45 ms per query (same single run). A
  standard driver prevents that bug.
- The author did not read the generated code and does not recommend the practice.

**Research Questions**:

1. Which slices are safe to reimplement, and which stay as libraries (auth, crypto, wire
   protocols)?
2. What conformance evidence, such as reference test vectors or contract tests, must a slice pass
   before it replaces a library?
3. Does a zero-caller audit alone deliver most of the benefit at a fraction of the risk?
4. Who owns security fixes for reimplemented code that has no upstream and no CVE feed?
5. Do license and provenance obligations follow a reimplemented slice? Meijer's talk argues that
   reimplementation strips provenance.

**Related Patterns**:

- [Dependency Migration](README.md#dependency-migration) — moves a dependency to a new version and
  keeps it; this exploration removes the dependency.
- [Code Research](../README.md#code-research) — runs the caller audit and before/after measurement
  as an isolated experiment with reviewable evidence.
- [Guided Refactoring](../README.md#guided-refactoring) — keeps call-site changes test-covered and
  measured while they move from library APIs to owned code.
- [Spec-Driven Development](../README.md#spec-driven-development) — supplies the executable
  specification each reimplemented slice must pass before it replaces the library.

**Anti-patterns to Avoid**:

- Reimplementing auth, crypto, or protocol code without reference-vector tests and human review
- Removing dependencies without a before/after measurement
- Claiming the supply-chain risk is gone while the runtimes and base images are still third-party
  code

## Consolidated Concepts

Iteration and retry-loop mechanics belong to
[Long-Running Orchestration](README.md#long-running-orchestration), while all turn, spend, time,
stall, and divergence controls belong to [Bounded Autonomy](../README.md#bounded-autonomy).

Post-task quality checkpoints belong to [Testing Orchestration](README.md#testing-orchestration)
for test and quality-gate execution and [Autonomous Acceptance](README.md#autonomous-acceptance) for
separately owned release policy. They are not tracked as an independent exploration.

## Notes Template

```markdown
### Exploration Name

**Status**: Early exploration
**Date Added**: YYYY-MM-DD

**Description**: One-sentence mechanism and outcome.

**Research Questions**:
1. What makes this distinct from existing linked patterns?
2. Which runnable implementation demonstrates it?
3. What evidence would justify formalization?

**Related Patterns**:
- [Existing Pattern](link)

**Anti-patterns to Avoid**:
- Concrete failure mode
```
