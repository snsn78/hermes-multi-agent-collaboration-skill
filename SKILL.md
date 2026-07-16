---
name: multi-agent-collaboration
description: "Use when a complex task should be decomposed across multiple AI workers and synthesized into one verified answer, demo, or implementation. Routes research, development, testing, and review work through parallel subagents with clear contracts and final integration checks."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [multi-agent, delegation, orchestration, research, development, review, parallel]
    related_skills: [hermes-agent, subagent-driven-development, multi-source-research, code-review-and-quality, test-driven-development]
    requires_toolsets: [delegation]
---

# Multi-Agent Collaboration

## Overview

Use this skill to turn one complex request into several focused AI workstreams, then merge the results into a single grounded deliverable. It is inspired by crewAI-style role assignment, Flowise-style flow composition, and Hermes `delegate_task` subagents.

The core pattern is simple:

1. Define the outcome and acceptance criteria.
2. Split the work into independent roles with non-overlapping responsibilities.
3. Dispatch workers in parallel with complete context and explicit output contracts.
4. Verify each worker's claims against source/tool output where possible.
5. Synthesize a final answer, demo, patch, or decision with conflicts called out.

This is for tasks where one agent thinking alone becomes slow, narrow, or hard to verify. It is not a replacement for careful integration by the parent agent.

## When to Use

Use this skill when the user asks for:

- Research plus a concrete recommendation or demo.
- A technical solution that needs source search, code validation, and risk review.
- A development task with separable implementation, testing, and review tracks.
- Comparing multiple libraries, products, architectures, APIs, or implementation paths.
- Producing a report where claims need independent verification.
- Debugging where root cause, reproduction, and fix review can run separately.

Do not use this skill for:

- Simple questions answerable directly.
- Tiny edits where orchestration overhead exceeds the work.
- Tasks where workers would edit the same files concurrently.
- Actions requiring user interaction inside subagents. Subagents cannot clarify with the user.
- Durable long-running work. Use cron jobs or background terminal processes for that.

## Role Patterns

### Research Task

Use this when the user asks to investigate a technology, tool, market, paper trail, or implementation approach.

| Role | Responsibility | Toolsets |
|---|---|---|
| Source scout | Find official docs, repos, specs, examples, and recent references | `web`, `terminal` if needed |
| Practical validator | Try a minimal install, API call, benchmark, or code snippet | `terminal`, `file`, `web` |
| Skeptical reviewer | Identify risks, maintenance concerns, hidden assumptions, and alternatives | `web`, `terminal` |

Expected synthesis:

- What is true, with citations or tool-backed evidence.
- What worked locally, including exact commands and outputs.
- What did not work or remains uncertain.
- Recommended path and next concrete step.

### Development Task

Use this when the user asks for code changes and the work can be separated safely.

| Role | Responsibility | Toolsets |
|---|---|---|
| Implementer | Make the scoped change in one ownership area | `terminal`, `file` |
| Test author/runner | Add or run focused tests; report exact failures | `terminal`, `file` |
| Code reviewer | Review diff for bugs, regressions, security, and maintainability | `terminal`, `file` |

Only dispatch parallel implementers when their file sets do not overlap. If two workers need the same files, serialize the work or use one implementer plus independent reviewers.

### Demo-Build Task

Use this when the user asks for “research a solution and make a demo”.

| Role | Responsibility | Toolsets |
|---|---|---|
| Design researcher | Identify viable stack, docs, examples, and constraints | `web` |
| Demo builder | Build the smallest useful artifact | `terminal`, `file` |
| Demo verifier | Run it, inspect output, and list breakages | `terminal`, `browser`, `file` |

Expected synthesis:

- Working artifact path or URL.
- How it was run.
- Verification evidence.
- Remaining limitations.

## Orchestration Procedure

### 1. Frame the Mission

Before delegation, write a compact mission block:

```text
MISSION:
Deliverable: <answer/demo/patch/report>
User constraints: <language, platform, deadline, must/must-not>
Known context: <repo path, docs, prior findings, environment>
Acceptance criteria:
- <criterion 1>
- <criterion 2>
- <criterion 3>
```

If required context is missing but retrievable, the parent agent retrieves it first. Ask the user only when the ambiguity changes the work and cannot be resolved by tools.

### 2. Decompose by Independence

Create 2-3 worker tasks. Hermes delegation usually caps concurrent children, so keep the first wave small and high-signal.

Good worker tasks:

- Have one clear outcome.
- Provide the worker with only the task-relevant background it needs.
- Specify allowed sources or files.
- Specify output format.
- Do not depend on another worker's future result.

Bad worker tasks:

- “Look into this.”
- “Do whatever is needed.”
- “Read the whole repo and fix it.”
- “Use the other agent's output” in the same parallel wave.

### 3. Dispatch Parallel Workers

Use batch `delegate_task` when tasks are independent:

```python
delegate_task(tasks=[
    {
        "goal": "Find official docs, mature libraries, and current examples for <topic>",
        "context": """
        MISSION: <mission block>

        OUTPUT FORMAT:
        - Sources: URL/title/why it matters
        - Key facts: bullet list with evidence
        - Recommended options: ranked with tradeoffs
        - Unknowns: claims you could not verify
        """,
        "toolsets": ["web", "terminal"]
    },
    {
        "goal": "Validate the smallest runnable path for <topic>",
        "context": """
        MISSION: <mission block>

        Try a minimal command, script, or install only if safe.
        Return exact commands, exit codes, and key output.
        Do not claim success without execution evidence.
        """,
        "toolsets": ["terminal", "file", "web"]
    },
    {
        "goal": "Review risks and alternatives for <topic>",
        "context": """
        MISSION: <mission block>

        Focus on failure modes, maintenance, security, licensing,
        hidden costs, and when NOT to use the proposed approach.
        """,
        "toolsets": ["web", "terminal"]
    }
])
```

For development work, use separate file scopes:

```python
delegate_task(tasks=[
    {
        "goal": "Implement the API client changes only in src/api/",
        "context": "Repo: <path>. Requirements: <spec>. Do not edit tests or UI files. Run focused checks.",
        "toolsets": ["terminal", "file"]
    },
    {
        "goal": "Design focused tests for the new API behavior",
        "context": "Repo: <path>. Requirements: <spec>. Inspect existing test style. You may propose tests or add them if they do not touch implementation files.",
        "toolsets": ["terminal", "file"]
    },
    {
        "goal": "Review the planned change for edge cases and regressions",
        "context": "Repo: <path>. Requirements: <spec>. Produce findings with file/line references where possible.",
        "toolsets": ["terminal", "file"]
    }
])
```

### 4. Verify Worker Outputs

Subagent summaries are self-reports. The parent agent must verify high-impact claims before presenting them as facts.

Verification examples:

- If a worker says a file was written, read or stat the file.
- If a worker says tests passed, run the relevant test or inspect the exact command output if available.
- If a worker cites a URL, fetch or open the source when it matters.
- If two workers disagree, run a targeted tie-breaker check or state the conflict explicitly.

### 5. Synthesize

Use this final structure unless the user requested another format:

```text
Result:
<the direct answer or deliverable>

Evidence:
- <tool-backed fact>
- <worker-backed finding that was verified>

Decision:
<recommended path and why>

Risks / Unknowns:
- <remaining uncertainty>

Next action taken:
<what was built/run/published, or the exact blocker>
```

For code review outputs, lead with findings by severity and include file/line references.

## Conflict Handling

When workers disagree:

1. Separate factual disagreement from preference disagreement.
2. Check primary sources or local execution first.
3. If still unresolved, dispatch one narrow adjudicator task:

```python
delegate_task(
    goal="Resolve this specific disagreement: <A says X, B says Y>",
    context="""
    Evidence from worker A: <summary>
    Evidence from worker B: <summary>
    Verify against primary docs or local execution.
    Output: VERIFIED_X, VERIFIED_Y, BOTH_PARTIAL, or UNRESOLVED with evidence.
    """,
    toolsets=["web", "terminal", "file"]
)
```

Do not average conflicting answers. Resolve or disclose.

## Prompt Templates

### Source Scout

```text
You are the source scout for a multi-agent task.
Find primary sources first: official docs, standards, repository docs, release notes, maintainer posts.
Then add high-quality secondary references only if they clarify practice.
Return URLs, short evidence notes, and confidence. Do not write the final recommendation.
```

### Practical Validator

```text
You are the practical validator for a multi-agent task.
Try the smallest safe command, script, or demo that tests whether the proposed path is real.
Capture commands, exit codes, versions, and important output.
Do not claim success unless you actually ran it.
Do not make broad project edits unless explicitly scoped.
```

### Skeptical Reviewer

```text
You are the skeptical reviewer for a multi-agent task.
Assume the happy path is incomplete. Look for unsupported claims, security issues, licensing problems,
maintenance risk, missing tests, integration gaps, and simpler alternatives.
Return findings ordered by severity, with evidence.
```

### Integrator

The parent agent is the integrator. Do not outsource final responsibility. The integrator must:

- Reconcile duplicate or contradictory findings.
- Verify side effects and important claims.
- Keep the final response concise and useful.
- Say exactly what was not verified.

## Common Pitfalls

1. **Delegating vague work.** Subagents perform best with explicit goals, context, and output contracts.

2. **Letting workers edit the same files in parallel.** This creates merge conflicts and accidental overwrites. Split by ownership area or serialize.

3. **Trusting worker self-reports.** Treat summaries as leads. Verify files, commands, URLs, and external side effects yourself.

4. **Over-delegating small tasks.** Multi-agent orchestration has overhead. Use it when parallelism or independent review changes the outcome.

5. **Forgetting user-facing synthesis.** The user asked for an answer, not three worker transcripts. Merge the findings into one result.

6. **Using subagents for interactive clarification.** Subagents cannot ask the user questions. The parent handles ambiguity.

7. **Recursive scheduling.** Cron-run sessions must not schedule more cron jobs. Keep multi-agent orchestration inside the current task unless the user asks for durable automation.

8. **No verification after a demo build.** A demo is not done until it has been run or the blocker is clearly reported.

## Verification Checklist

- [ ] Mission and acceptance criteria were explicit.
- [ ] Worker tasks were independent or intentionally serialized.
- [ ] Each worker received enough context to avoid guessing.
- [ ] Output contracts requested evidence, commands, sources, or file paths.
- [ ] Important worker claims were verified by the parent agent.
- [ ] Conflicts were resolved or disclosed.
- [ ] Final response contained one coherent deliverable, not raw worker dumps.
- [ ] Tests, browser checks, or source fetches were run when required by the task.
