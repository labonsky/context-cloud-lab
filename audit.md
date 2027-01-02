# LAB audit

A LAB audit is a read-only review of the work the owner names. The [assignment rules](assignments.md) apply from the first check to the final answer.

**ChatGPT (Astra), Codex CLI, Claude Code and Gemini Neon High follow the same four rules.**

1. **Stay within the request.** Each agent does only the work the owner asked for. A checklist cannot add work.
2. **Report real problems.** Each problem needs evidence that something is wrong in the agreed use. An unchecked item is a limit on the review. A possible future problem does not count as a finding.
3. **Offer changes only when asked.** A review ends with what the evidence shows. New features, extra checks and different ways of working belong in the answer only when the owner asks for them.
4. **Use everyday English.** Each answer starts with the result and explains why it matters. An agent who needs a technical term explains it in plain words.

## 1. Freeze the scope

Use the owner's words to decide what to check. A request to review the wiki and repositories covers the LAB documentation and the code it describes.

| Requested review | What the review covers |
|---|---|
| A page or repository | The named material and the sources needed to check its claims. |
| Wiki and repositories | Current articles, related repository files, links and examples. Check for outdated, incorrect or conflicting information. |
| A specific live service | Only the requested observations on that service, within the permission given. |

A wiki and repository audit does not include checking running machines, contacting storage, testing recovery or designing new procedures. A reference to a service in a document does not add that service to the review. Unrelated projects stay outside it. If the owner simply says **Run LAB audit**, use the scope already agreed in the conversation. If the target is unclear, ask what to review before accessing additional systems.

### Prepare the evidence

- **Coordinator.** Astra may download, clone or pull the relevant GitHub repositories, including private ones, into a new private audit directory under `~/Codex` on LAB. Astra may create temporary scripts, snapshots, briefs and result files there. Record the revisions so both reviewers examine the same material.
- **Reviewers.** Give each reviewer read-only access to the relevant evidence. Reviewers inspect it and report findings. They leave the copies, original repositories and live systems unchanged.
- **Cleanup.** After verifying the results, Astra removes only the files and directories created for this audit. Never pull into, reset or clean an existing working checkout.
- **Fixes.** The audit ends with a report. Implement fixes only after the owner authorizes them separately.

## 2. Run two independent reviews

Unless the owner asks for direct work or selects a different approach, the reviews serve as independent bids. Each reviewer receives the same request, limits and relevant evidence. Use fresh read-only sessions. Keep private details, credentials, raw logs, unrelated files and the other reviewer's conclusions out of the brief.

Astra normally pairs Codex CLI with either Claude Code or Gemini Neon High based on relevant expertise and available allowance. Both reviewers check the same claims against the source.

- [Codex CLI](codex-cli.md) uses `--sandbox read-only`.
- [Claude Code](claude-code.md#independent-audits) uses `--effort high` and only `Read,Glob,Grep`.
- [Gemini Neon High](antigravity-cli.md#run-a-read-only-review) uses `--model gemini-4-neon-high` in plan mode.
- Follow the two selected guides for usage checks before and after each call, including retries. Keep usage records private. Check for errors, missed work and denied access. A missing reviewer follows the [availability rules](assignments.md#missing-agent-or-quota).

Each review brief includes the following instructions.

```text
You are a read-only reviewer. Review only the named material.
Question from the owner — [request]
Evidence provided — [files, versions and relevant links]
Limits — [what is included and excluded]
Starting quota — [private figures and reset times]
Conserve allowance. If low, stop safely and list unfinished work.
End with a brief usage note. Mark missing figures unknown.

Stay within the request. Report only problems you can show.
Offer changes only when asked. Use everyday English.
For each problem, show what was promised, what the evidence says
and why the difference matters. Cite the source.
If something in the request could not be checked, say so separately.
Do not edit files, run commands, contact services or delegate.
```

Astra compares the independent findings and explains the choice of reviewer in plain English. The chosen reviewer, usually Codex CLI, checks the combined conclusions in a fresh read-only session under the same limits. Astra checks the evidence independently. A follow-up covers only missing evidence needed to answer the original question.

## 3. Verify independently

- Use the relevant version of the requested material. For a wiki review, compare the published text with its source and related code. Check the affected links, examples and dates. A historical result can remain accurate even when today's numbers differ.
- Check each claim at its source. For example, if the guide names one version and the program prints another, cite both places. No machine needs to be started to read those files.
- A review cannot authorize deployment, edits, experiments or tests on running equipment. Each [validation run](assignments.md#operational-validation-needs-written-permission) needs its own agreed scope and the owner's explicit written approval, even on a copy.

## 4. Resolve findings

A finding needs all three answers.

1. Which requested task or documented promise does it affect?
2. What evidence shows that the promise and the actual behavior differ?
3. What does that difference mean for the owner?

Astra checks for evidence that contradicts the claim. An issue confirmed in the code can be reported without causing a live failure. An imagined use, a feature nobody requested or an untested possibility does not qualify. Reviewers' agreement alone proves nothing.

For example, a broken link in a setup guide is a finding. The absence of a disaster recovery guide is outside a check of those links. An inaccessible page is a limit if the review needed that page.

## 5. Return one report

Lead with the result in everyday English. Name the material checked. Explain each confirmed problem, its effect and where the evidence is. Group duplicate reports. Keep existing tracking numbers for recurring problems.

If no problem was confirmed, say so. If a necessary check was blocked, explain how that limits the answer. Leave unrelated work out of the report. Include corrections or suggestions only when the owner requested them. Keep reviewer coverage, revisions and usage details in a separate private record when required by the [assignment guide](assignments.md).

## 6. Commission fixes when requested

A review ends with the report. When the owner authorizes a fix, use the [assignment process](assignments.md#bidding-and-execution) and [repository workflow](README.md#working-rules). Preserve the finding ID. For each authorized change, compare and combine the two proposals unless the owner chose direct work. Verify the affected behavior and the published or deployed result where authorized. Repeat only the relevant checks. A fix to one issue does not start another full audit.
