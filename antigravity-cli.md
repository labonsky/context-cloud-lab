# Antigravity CLI context

[Shared LAB context](README.md) · [LAB assignments](assignments.md) · [MCP access](mcp.md) · [CLI reference](https://antigravity.google/docs/cli/reference/)

The [four rules](assignments.md) apply to Astra, Codex CLI, Claude Code and Gemini Neon High. Every brief, including bids, follow-ups, implementation and reviews, carries the same instruction.

```text
Stay within the request. Report only problems you can show.
Offer changes only when asked. Use everyday English.
```

A wiki and repository review compares the documents with the code. Live checks require a request that includes them. Missing evidence is a limit on the answer. Do not list it as a defect.

Gemini Neon High uses Google Antigravity CLI (`agy`). When Astra selects Gemini Neon High for a bid, it normally works independently alongside [Codex CLI](codex-cli.md). Astra [combines the proposals and selects an agent](assignments.md#bidding-and-execution) unless the owner chooses direct work. Astra handles verification and the GitHub workflow. Bids are read-only.

## Before delegating

- Use the regular signed-in account on the [LAB host](mcp.md#reach-the-lab-host). Check `command -v agy jq`, `agy --version`, `agy login --status` and `agy models`. The tested executable is `~/.local/bin/agy`. If sign-in is needed, the user can run `agy login --no-browser` over SSH. Keep authorization codes private.
- Pin **Gemini Neon High** with `--model gemini-4-neon-high` on every task call, including bids, reviews, execution, retries and resumed work. Confirm the slug is listed. If it is missing, skip the call and follow [missing agent or quota](assignments.md#missing-agent-or-quota). For an interactive review, open the repository and run `agy --model gemini-4-neon-high --mode plan`. Use `/usage`, `/model` and `/context` inside the session.
- For bids and reviews, give the question and relevant source without your conclusions. Prefer a read-only snapshot of the intended revision. Exclude credentials, local state and unrelated files. Use a [detached job](mcp.md#long-operations-and-recovery) for calls that may exceed the MCP time limit.

## Check quota before and after every task

- Run [`agy usage --json`](https://antigravity.google/docs/cli/commands/usage/) immediately before and after each task. This includes research, implementation, failed attempts, retries and resumed work. For a detached job, put both checks inside the job. Quota queries themselves need no surrounding checks.
- Read every reported group and window. `remaining_fraction` is the share **remaining**. Check both five-hour and weekly limits for the chosen group. Treat missing percentages and resets as unknown. Report any count-based limits in their original units. If the response is incomplete, check plain `agy usage`. Keep live figures out of Git.
- Fit the task to the tightest applicable limit. Narrow it when low. If exhausted, report the reset, skip retries and follow [missing agent or quota](assignments.md#missing-agent-or-quota). Never enable paid usage without approval.

## Run a read-only review

Use this for bids, reviews and read-only commissions. From the snapshot directory, run it as a Bash script. Replace the question with the [assignment brief](assignments.md#bidding-and-execution) or audit brief. Load longer prompts from a private file with `$(cat "$brief")`. Text pasted inside the double quotes can run as shell code. Include the four rules, the agreed limits, starting figures and the usage instruction in every prompt. The example checks both Gemini windows, saves diagnostics separately and checks quota again even if the task exits with an error.

```bash
set -euo pipefail
umask 077
run=$(mktemp -d)
printf 'Private results in %s\n' "$run"
agy_quota() {
  agy usage --json | jq -ce '
    select(.status == "SUCCESS" and .command.name == "usage")
    | .command.data.groups[] as $g | $g.buckets[]
    | {group: $g.name, window,
       remaining_pct: (if (.remaining_fraction | type) == "number"
                       then (.remaining_fraction * 10000 | round) / 100 else null end),
       reset_time}'
}
agy_quota > "$run/before"
cat "$run/before"
jq -es '[.[] | select(.group == "Gemini Models" and .remaining_pct > 0) | .window]
        | sort == ["5h","weekly"]' "$run/before" >/dev/null
prompt="You are a read-only reviewer. Do not delegate or open new bids.
Stay within the request. Report only problems you can show.
Offer changes only when asked. Use everyday English.
Explain how the launcher decides it is ready. Cite the relevant code. Do not edit files or run commands.
Starting quota, percent remaining and resets
$(cat "$run/before")
Conserve quota. If a limit is close, stop at a safe point and list unfinished work. End with a brief usage report covering tokens, quota, resets and warnings. Label starting figures and mark anything you cannot measure as unknown. Do not guess."
rc=0
agy --no-server --model gemini-4-neon-high --mode plan \
  --print-timeout 5m --output-format json -p "$prompt" \
  > "$run/result.json" 2> "$run/stderr" || rc=$?
post=0
agy_quota > "$run/after" || post=$?
printf 'agy exit %s, quota check exit %s\n' "$rc" "$post"
cat "$run/after"
cat "$run/stderr" >&2
jq '{status,error,response,usage}' "$run/result.json" || echo 'Invalid result JSON' >&2
if (( rc )); then exit "$rc"; fi
test "$post" = 0 && test -s "$run/after" || exit 1
test -s "$run/result.json"
jq -e '.status == "SUCCESS" and ((.response // "") | length > 0)' "$run/result.json" >/dev/null
```

- `--no-server` uses an embedded server for this invocation. `--mode plan` requests investigation before edits. A read-only snapshot limits exposure of the checkout. Plan mode alone does not isolate the process. Avoid blanket permission overrides.
- Keep the private results until verification is complete, then remove only the temporary files you created. If the job is interrupted, check whether it is still running. Retrieve the post-task quota as soon as it ends if the job missed that step.

## Verify and report

- Check the exit code, JSON `status`, `error`, answer and stderr. In [headless mode](https://antigravity.google/docs/cli/headless/) a denied tool can leave the exit code at zero. Look for skipped steps or pending subagents. Verify findings against the exact source revision. Check a running service only when the request includes it.
- Report the model, before/after percentages remaining by group and window, reset times and warnings. Take `input_tokens`, `output_tokens`, `thinking_tokens`, `cache_read_tokens` and `total_tokens` from the final task JSON’s `usage`. Use the reported total directly. Keep separate calls distinct and mark missing counts unknown. Quota percentages cannot be converted to token counts.
- When Astra selects Gemini, give it the combined proposal, agreed scope and acceptance checks. Keep the same model pin and quota checks. For authorized changes, prepare the branch first, scope files and operations, and request changes, tests, skipped work, risks, rollback and usage in the report. Review the diff against the request and the commissioned proposal. Rerun checks before merging. The example above is read-only. For file edits, LAB has used `--mode accept-edits` in a disposable working copy. Review the result before applying it to the branch.

## Verified on LAB · 29 December 2026

Antigravity CLI 1.6.5 with Gemini Neon High read a snapshot of [basalt-cloud-lab at e94e005](https://github.com/labonsky/basalt-cloud-lab/tree/e94e00588f144486eca10aa45325354d9c6d643c80ff42950a4eed619bc97a07). Gemini accurately described the launcher checks and identified that the benchmark discards the timed code and JSON outputs. All three files retained their checksums. Both quota queries reported zero model tokens. Gemini could report only the supplied starting figures. The final JSON and the second quota query provided the actual usage.
