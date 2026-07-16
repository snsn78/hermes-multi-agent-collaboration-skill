# Hermes Multi-Agent Collaboration Skill

A Hermes Agent skill for splitting complex tasks across multiple AI workers and synthesizing the results into one verified deliverable.

It covers:

- research workflows: source scout + practical validator + skeptical reviewer
- development workflows: implementer + test runner + code reviewer
- demo workflows: design research + demo builder + verifier
- `delegate_task(tasks=[...])` prompt templates
- verification and synthesis rules so worker summaries are not accepted blindly

## Install

```bash
hermes skills install --force --yes --category autonomous-ai-agents https://raw.githubusercontent.com/snsn78/hermes-multi-agent-collaboration-skill/main/SKILL.md
```

`--force` is included because Hermes Hub's community-source scanner can cache false positives for freshly edited skill files. The repository content is plain Markdown and can be inspected before installation.

Or copy `SKILL.md` into:

```text
~/.hermes/skills/autonomous-ai-agents/multi-agent-collaboration/SKILL.md
```

Then start a fresh Hermes session or use `/reload-skills` if available.

## Use

Load the skill when a task is too broad for one linear agent pass, for example:

- “调研一个技术方案并做 Demo”
- “比较几个库，跑一个最小验证，再给我推荐方案”
- “实现这个功能，同时让另一个 Agent 写测试和审查代码”

The skill uses Hermes built-in `delegate_task` batch mode where available.
