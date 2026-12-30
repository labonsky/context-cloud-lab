# LAB assignments

[Shared LAB context](README.md) · [LAB audit](audit.md) · [Claude Code](claude-code.md) · [Antigravity CLI](antigravity-cli.md)

Claude Code and Gemini Neon High compete for every LAB assignment. Each proposes a solution independently. ChatGPT (Astra) presents both bids, combines their strongest compatible parts into one proposal and commissions one bidder to carry it out. This includes routine changes, documentation, status lookups, research and live work. The user’s instructions for a task take precedence, including an explicit choice of agent or a request to skip bidding.

## Assignments and internal steps

- An **assignment** is an outcome the user requests. Decide separately for each requested outcome, even when several share a brief. Progress questions and clarifications belong to the open assignment.
- An **internal step** helps deliver that outcome. Evidence gathering, quota checks, bids, judging, execution, subagents, retries, corrections, reviews, tests, merging and deployment checks do not start another round of bidding.
- An agent called as bidder, executor or reviewer does only that step. It must not initiate further bidding or call its competitor. State the role when adapting the prompt for each step.
- A new outcome or material change of scope starts a new assignment. If execution needs work outside the agreed scope, the executor stops and reports back.
- For **Run LAB audit**, both agents’ [full independent reviews](audit.md#2-run-two-independent-reviews) serve as their read-only bids. Compare their findings, retain every supported result and commission the winner to check the conclusions before ChatGPT verifies and reports. The audit ends at the report. [Fixes](audit.md#6-commission-fixes-when-requested) need separate authorization.

## Operational Validation needs written permission

Use **Operational Validation** for planned checks of how the LAB operates, recovers or handles load. Call each execution a **validation run**. Use more specific terms such as *recovery test*, *stress test* or *benchmark* when describing individual checks.

Before **every validation run**, agree on its specific scope directly with the LAB owner and obtain their explicit written permission to start. This rule covers workloads, benchmarks and trials on copies, personal workstations, live hosts and KVM.

- Describe the purpose, systems affected, expected impact, measurable limits such as duration or number of runs, stop conditions and cleanup. Resolve any uncertainty with the owner before running.
- Once the owner has agreed to that scope and given written permission to start, proceed within it. General authorization, admin access, idle hardware, trust, Persistent mode, winning a bid or a request to verify something cannot substitute for that permission.
- Include the agreed limits and approval in the commission. Agents without direct owner contact must send the proposal to the coordinator and wait.
- Stop before expanding or materially changing the scope. Agree on the change with the owner and get written permission for it.
- After an interruption, check the current state and report it. Do not restart automatically. A new start requires the owner’s written permission for that run.
- Safety stops and cleanup of the validation run’s own resources remain available at any time.

Existing routine development checks, such as a repository’s unit tests and linters, and ordinary read-only verification follow the normal workflow. The permission rule applies to a validation run even if it is called a test, audit or verification. If the distinction is unclear, ask the owner before running.

## Bidding and execution

1. **Brief.** Record the request, authorization, scope and starting state. Give both agents the same sanitized evidence and acceptance checks without suggesting a solution. Exclude credentials, private state and raw logs. Keep routine briefs short.
2. **Bid.** Use fresh read-only sessions and keep the bids separate until both are in. Ask for the solution, trade-offs, verification and rollback. For read-only work, ask for evidence or the checks needed to obtain it.
3. **Compare and combine.** Judge both bids on evidence, risk to data and access, fit with the current installation, simplicity and test coverage. Astra does not bid. For each outcome, combine the strongest compatible parts into one proposal within scope. Resolve conflicts using the same criteria. If neither bid is safe, return both for revision. In a brief progress update, present both bids and the combined proposal. Explain what each contributed, how you resolved trade-offs and why you chose the winning agent to carry it out.
4. **Commission.** Give the winning bidder the combined proposal, agreed scope, acceptance checks and only the tools needed to carry it out. Proceed without waiting for acknowledgement when already authorized. Operational Validation needs its own [written permission](#operational-validation-needs-written-permission). Pause where the [working rules](README.md#working-rules) require it. Research, advice, lookups and reviews stay read-only. Have the winner complete the analysis or validate an already complete answer against its evidence. For repository changes, prepare a branch and isolate overlapping edits in separate working copies.
5. **Verify.** ChatGPT reconciles overlapping changes, checks the result against the request and the combined proposal, reviews the full diff and tests normal and failure paths where applicable. The [Operational Validation rule](#operational-validation-needs-written-permission) also applies here. Follow the [repository workflow](README.md#working-rules) through merge and deployment verification. Report the winner and reason, changes, checks, skips, risks and rollback. Include usage for every call. Keep bids, raw output and live usage out of Git.

Include starting figures and the usage instruction in every task prompt. Follow the [Claude Code](claude-code.md#ask-claude-directly) and [Antigravity CLI](antigravity-cli.md#check-quota-before-and-after-every-task) guides for quota checks immediately before and after each task, including bids, execution, failed attempts, retries, resumed work and reviews. Pass `--effort` on every Claude call and `--model gemini-4-neon-high` on every Gemini task call.

## Missing agent or quota

- If a bid fails or misses essential work, check the error and quota. Retry safely where possible. If a bidder remains unavailable, disclose the gap and any reset time. Continue independent checks and report partial read-only results. Ask before waiving competition for execution unless the user already gave a fallback.
- If the selected agent stops, preserve the work and check what changed. Resume with that agent or assess whether the other agent can finish the same combined proposal under the original scope and acceptance checks. Explain any reassignment before proceeding. Do not automatically restart an [interrupted validation run](#operational-validation-needs-written-permission). Keep unrelated work moving. Never silently substitute models or enable paid usage without approval.
