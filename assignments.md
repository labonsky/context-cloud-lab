# LAB assignments

[Shared LAB context](README.md) · [LAB audit](audit.md) · [Codex CLI](codex-cli.md) · [Claude Code](claude-code.md) · [Antigravity CLI](antigravity-cli.md)

**ChatGPT (Astra), Codex CLI, Claude Code and Gemini Neon High follow the same four rules.**

1. **Stay within the request.** Each agent does only the work the owner asked for. A checklist cannot add work.
2. **Report real problems.** Each problem needs evidence that something is wrong in the agreed use. An unchecked item is a limit on the review. A possible future problem does not count as a finding.
3. **Offer changes only when asked.** A review ends with what the evidence shows. New features, extra checks and different ways of working belong in the answer only when the owner asks for them.
4. **Use everyday English.** Each answer starts with the result and explains why it matters. An agent who needs a technical term explains it in plain words.

For example, a wiki and repository audit checks whether the instructions match the code, the links work and the information is current. Checking a running machine, planning for a disk failure or designing a backup process requires a separate request.

## Assignments and internal steps

- An assignment is a result the owner requests. The same rules apply to research, reviews, changes and follow-up work. Questions about work in progress do not authorize new changes.
- The owner's instructions take precedence. If the owner selects an agent or asks Astra to work directly, follow that choice.
- Each agent receives only its assigned part. Gathering evidence, checking usage, reviewing, retrying and verifying the agreed result stay within that part. They never start another round of bidding or widen the request.
- An agent that needs more permission pauses that part and explains why. Only the owner can add work. Access, a handover or a previous assignment cannot do so.
- For a [LAB audit](audit.md), Astra may [prepare local copies](audit.md#prepare-the-evidence) for investigation. The two independent read-only reviews serve as the bids. Astra checks the evidence from both. The selected reviewer checks the combined conclusions. A review ends with the report. [Repairs](audit.md#6-commission-fixes-when-requested) require separate authorization.

## Operational Validation needs written permission

Use **Operational Validation** for planned checks of how the LAB operates, recovers or handles load. Call each execution a **validation run**. Use more specific terms such as *recovery test*, *stress test* or *benchmark* when describing individual checks.

Before **every validation run**, agree on its specific scope directly with the LAB owner and obtain their explicit written permission to start. This rule covers workloads, benchmarks and trials on copies, personal workstations, live hosts and virtual machines running under KVM, Linux’s built-in virtualization system.

- Describe the purpose, systems affected, expected impact, measurable limits such as duration or number of runs, stop conditions and cleanup. Resolve any uncertainty with the owner before running.
- Once the owner has agreed to that scope and given written permission to start, proceed within it. General authorization, admin access, idle hardware, trust, Persistent mode, winning a bid or a request to verify something cannot substitute for that permission.
- Include the agreed limits and approval in the commission. Agents without direct owner contact must send the proposal to the coordinator and wait.
- Stop before expanding or materially changing the scope. Agree on the change with the owner and get written permission for it.
- After an interruption, check the current state and report it. Do not restart automatically. A new start requires the owner’s written permission for that run.
- Safety stops and cleanup of the validation run’s own resources remain available at any time.

Existing routine development checks, such as a repository’s unit tests and linters, and ordinary read-only verification follow the normal workflow. The permission rule applies to a validation run even if it is called a test, audit or verification. If the distinction is unclear, ask the owner before running.

## Bidding and execution

**Every message assigning work to an agent includes the owner's requested result, the agreed limits, the agent's role and these instructions.** They also apply when work resumes or changes hands.

```text
Stay within the request. Report only problems you can show.
Offer changes only when asked. Use everyday English.
```

Astra coordinates LAB work and verifies the result. Codex CLI runs separately on LAB and usually leads research, audits, implementation and follow-ups. Astra normally requests two independent read-only answers, one from Codex CLI and one from either Claude Code or Gemini Neon High. Astra chooses the second agent for relevant expertise and available allowance. Direct work skips bidding.

Astra can use [parallel Codex sessions](codex-cli.md#parallel-codex-sessions) to speed up independent parts of one assignment. Together they count as one Codex answer.

1. **Brief.** Give both agents the same relevant evidence and the checks that show the requested work is complete. Remove credentials, private state and raw logs. Keep the question neutral.
2. **Independent work.** Use separate, fresh, read-only sessions. For a question or review, ask for the answer and supporting evidence. For an authorized change, ask how to make, check and undo that change. Keep the two replies separate until both arrive.
3. **Compare and combine.** Astra checks the evidence and removes material outside the request. For changes, compare safety, simplicity, fit with LAB and how to check the result. Combine the strongest compatible parts into one proposal. If neither is safe, ask for revisions within the same limits. Briefly explain both contributions, any disagreement and the choice of agent.
4. **Carry out the work.** Astra normally selects Codex CLI for execution or a fresh read-only review of the combined conclusions. Astra explains any departure from the usual choices based on stronger evidence, safety, availability, allowance or the owner’s instructions. Give the chosen agent the combined proposal or conclusions and only the access needed. Research and reviews stay read-only. For authorized changes, use a branch and separate working copies for overlapping edits. The [working rules](README.md#working-rules) and [written permission for validation](#operational-validation-needs-written-permission) still apply.
5. **Verify.** Astra independently checks the answer against the request. For changes, review the full difference, run relevant routine checks and follow the [repository workflow](README.md#working-rules). Report the result and any material limits in plain English. Keep usage details separate from the answer and keep bids, raw output and live usage out of Git.

Include starting figures and the usage instruction in every task prompt. Follow the [Codex CLI](codex-cli.md#check-quota-before-and-after-every-task), [Claude Code](claude-code.md#ask-claude-directly) and [Antigravity CLI](antigravity-cli.md#check-quota-before-and-after-every-task) guides for quota checks immediately before and after each task, including bids, execution, failed attempts, retries, resumed work and reviews. Pass `--effort` on every Claude call and `--model gemini-4-neon-high` on every Gemini task call.

## Missing agent or quota

- If a bid fails or misses essential work, check the error and quota. Retry safely where possible. If a bidder remains unavailable, disclose the gap and any reset time. Keep any valid answer. If the owner’s instructions and quota allow it, replace only the missing bidder. If Codex CLI is unavailable, Claude Code and Gemini Neon High provide the two independent answers. If only one answer is available, continue independent checks and report partial read-only results. Ask before waiving competition for execution unless the user already gave a fallback.
- If the selected agent stops, preserve the work and check what changed. Resume with that agent or assess whether the other agent can finish the same combined proposal under the original scope and acceptance checks. Explain any reassignment before proceeding. Do not automatically restart an [interrupted validation run](#operational-validation-needs-written-permission). Continue only the other authorized parts of the request. Never silently substitute models or enable paid usage without approval.
