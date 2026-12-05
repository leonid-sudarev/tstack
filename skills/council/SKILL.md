---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review
or feedback. Honor any council members the user specifies. The table defines
the default lineup and each model's reasoning setting.

| Model | T3 provider instance | Model ID | `target.options` |
| --- | --- | --- | --- |
| Claude Opus 5.5 | `claudeAgent` | `claude-opus-5-5` | `{"effort":"medium"}` |
| GPT-6.2 Sol | `codex` | `gpt-6.2-sol` | `{"reasoningEffort":"high"}` |
| DeepSeek V4.1 Flash 1017 | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"max"}` |

In T3 Code, use `orchestrator_capabilities` to verify that all three members
can run, then use `delegate_task` to start one delegate per model in parallel.
Elsewhere, use the harness's subagent tools. If any member is unavailable,
report the blocker.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10.
Tell code-review delegates not to deduct points for missing permanent tests on
narrow fixes, UI polish, or exotic edges when the author provides verification
proof, and to flag low-value or redundant new tests in the diff.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus 5.5 | 7/10 | 9/10 |
| GPT-6.2 Sol | 8/10 | 10/10 |
| DeepSeek V4.1 Flash 1017 | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited. Never add tests or extract helpers solely to satisfy
optional nits or chase a higher score once real bugs are fixed.
