# Claude Code context

[Shared LAB context](README.md) · [LAB assignments](assignments.md) · [MCP access](mcp.md)

The [four rules](assignments.md) apply to Astra, Codex CLI, Claude Code and Gemini Neon High. Every brief, including bids, follow-ups, implementation and reviews, carries the same instruction.

```text
Stay within the request. Report only problems you can show.
Offer changes only when asked. Use everyday English.
```

A wiki and repository review compares the documents with the code. Live checks require a request that includes them. Missing evidence is a limit on the answer. Do not list it as a defect.

When Astra selects Claude Code for a bid, it normally works independently alongside [Codex CLI](codex-cli.md). Astra [combines the proposals and selects an agent](assignments.md#bidding-and-execution) unless the owner chooses direct work. Astra handles verification and the GitHub workflow. Claude’s bids are read-only and use `Read,Glob,Grep`, or the web tools below for research. Run Claude on the LAB host as the regular signed-in user through [MCP](mcp.md#reach-the-lab-host).

## Independent audits

- Use `--effort high` for independent audits. A review of commissioned work is an internal step. Start a fresh session and keep both the bid and the review read-only.
- Give Claude the scope and relevant evidence without sharing your conclusions. The 29 December 2026 audit used `Read,Glob,Grep` on read-only repository snapshots with sanitized live observations.
- Review the work independently. Check Claude’s findings against the requested evidence. Report only confirmed problems that affect the request. Fix only confirmed issues within the user’s authorization.
- Follow the usage checks and reporting rules below. If quota limits a review, finish safe independent checks, report partial coverage and follow [missing agent or quota](assignments.md#missing-agent-or-quota).

## Ask Claude directly

- Check that `jq` is on PATH and that the regular LAB user has installed and signed in to Claude Code at `~/.local/bin/claude`. Host bootstrap and the host checker do not cover these prerequisites.
- **Pass `--effort` explicitly on every Claude Code invocation**, including `/usage`, retries, resumed sessions and background jobs. Use `--effort medium` for usage checks, routine bids and other routine calls. Use `--effort high` for independent audits and harder bids or tasks such as upgrades or diagnosis when quota allows. Never rely on saved defaults or change the user’s interactive settings.
- **Before and after every Claude task**, including research and implementation, check the subscription as the regular LAB user. Run this separately from the task so `/usage` stays enabled.

```bash
set -o pipefail
printf '%s\n' '/usage' | ~/.local/bin/claude -p --effort medium --tools "" --strict-mcp-config \
  --permission-mode dontAsk --no-session-persistence --output-format stream-json --verbose |
  jq -c 'select(.usage_report) | .usage_report.rate_limits.limits[]? | {kind,scope,percent,resets_at,severity}'
```

- Read the session, weekly and any model-specific percentages **used** and reset times. If the rows are missing, check plain `/usage` or report unknown. Keep live figures out of Git.
- Fit the task to the tightest applicable limit. Send only essential context, request a concise answer and avoid repeated calls. If capacity is low, narrow the call. If exhausted, report the reset time, skip retries and follow [missing agent or quota](assignments.md#missing-agent-or-quota). Never enable paid usage without approval.

## Prepare the prompt

- For an independent opinion, send the question and relevant public context without your recommendation. Compare the answers afterwards.
- Include the four rules, the agreed limits, the starting figures and the usage instruction below in **every task prompt**. Use `--output-format json` for both research and implementation. For `--output-format stream-json --verbose`, read the final `result` event. For web research, replace the first two strings and run outside a checkout.

```bash
set -o pipefail
printf '%s\n' 'You are a read-only researcher. Do not delegate or open new bids. Stay within the request. Report only problems you can show. Offer changes only when asked. Use everyday English. <Your research question>' 'Starting plan usage: <used percentages and resets>' \
  'Conserve the available allowance. If a limit is close, stop at a safe point and list unfinished work. End with a brief usage report covering tokens used, plan usage, resets and warnings. Label starting figures and mark anything you cannot measure as unknown. Do not guess.' |
  ~/.local/bin/claude -p --effort medium --output-format json \
    --tools WebSearch,WebFetch --allowedTools WebSearch,WebFetch \
    --strict-mcp-config --disable-slash-commands --permission-mode dontAsk |
  jq '{is_error, result, modelUsage, deniedTools: [.permission_denials[]?.tool_name]}'
```

## Verify the result

- Check the process exit status, `is_error`, denied tools and skipped steps. Preserve the CLI exit code when piping output through `jq` by enabling `pipefail`. A successful process can still report incomplete work.
- **Report usage to the user** alongside the outcome. Include before/after percentages, resets, warnings and per-model input, cache writes, cache reads and output tokens. Take counts from the final [`modelUsage`](https://code.claude.com/docs/en/agent-sdk/cost-tracking) in the task JSON, including subagents. For resumed sessions subtract the previous totals. If the task ends without a final result, flag missing counts. Never infer remaining tokens from plan percentages or API prices.
- **Tested 29 December 2026** with Claude Code 2.1.358. Both `/usage` checks used zero model tokens. Claude could report the supplied starting figures. The CLI returned the final token counts after Claude answered.
- Use a [detached job](mcp.md#long-operations-and-recovery) for calls that may exceed 30 seconds. Keep raw prompts and streams private.

## Delegate implementation to Claude

- When Astra [selects Claude](assignments.md#bidding-and-execution), give Claude the combined proposal, agreed scope and acceptance checks. Honor any explicit agent choice from the user. Execution does not start another round of bidding. Keep a read-only assignment read-only.
- Record the starting state, define the allowed files and operations, and enable only the tools the task needs. For repository work, prepare the branch first. The [Basalt v0.12.0 upgrade](basalt.md) used `claude -p --effort high`.
- Require Claude to finish with a report covering files and systems changed, tests and results, skipped or failed steps, remaining risks, rollback instructions and usage.
- After Claude finishes, independently check the result against the request and the commissioned proposal. Review the changes and repeat the checks needed for this request. Check a running service only when the request includes it. Look for unreported changes and missing work.
- Complete the agreed checks before merging or declaring success. Tell the user what you verified and flag any unresolved discrepancies.
