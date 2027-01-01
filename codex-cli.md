# Codex CLI context

[Shared LAB context](README.md) · [LAB assignments](assignments.md) · [MCP access](mcp.md)

Codex CLI is the command-line agent on LAB. It leads research, audits, implementation and follow-ups by default. Give it most of the work when it can meet the assignment. ChatGPT (Astra) coordinates the work, checks the evidence, combines proposals and verifies results. Codex CLI runs separately. Its usual independent partner is either Claude Code or Gemini Neon High. The [assignment guide](assignments.md#bidding-and-execution) covers selection, direct work and handovers.

Every brief includes the four rules.

```text
Stay within the request. Report only problems you can show.
Offer changes only when asked. Use everyday English.
```

## Start on LAB

- Codex CLI is already installed on the [LAB host](mcp.md#reach-the-lab-host). As the regular LAB user, check `command -v codex`, `codex --version` and `codex login status`. On 1 January 2027 the installed command was `~/.local/bin/codex`, version 0.180.0, signed in with ChatGPT. The [bootstrap](https://github.com/labonsky/bootstrap-cloud-lab#install) installs the CLI. If sign-in is missing, leave it to the owner. Never enable paid fallback.
- Create a unique disposable subdirectory under `~/Codex` for each session. Work there with only the relevant snapshots or an isolated Git branch checkout. Leave application state in `~/.codex`. Never copy it. Keep credentials, private logs and unrelated files out of the workspace.
- For an interactive read-only session, start `codex --sandbox read-only` from the prepared directory. The [`/status` command](https://learn.chatgpt.com/docs/developer-commands?surface=cli) shows the session settings and token use. Check the working directory and permissions before assigning work.

## Parallel Codex sessions

Astra can run multiple Codex CLI instances at the same time to speed up independent parts of one assignment. For example, one session can check the documented cloud start and park commands against `lifecycle.sh` while another checks the Basalt profiles against `basalt.py`.

Astra starts a separate `codex exec` call for each part, with its own brief, working folder and results. All sessions share the same allowance. Astra checks quota before and after each call. For approved edits, each session uses a separate branch checkout. Astra keeps edits to the same file together and waits when one part depends on another.

Astra checks the results and combines them into one Codex answer. The usual [independent review](assignments.md#bidding-and-execution) still comes from Claude Code or Gemini Neon High.

## Check quota before and after every task

Check quota immediately before and after every task, including bids, failures, retries, resumptions and reviews. For long calls, keep both checks inside the [detached job](mcp.md#long-operations-and-recovery).

[ChatGPT and Codex share the included Pro allowance](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan). The current Pro limit is weekly. Use the actual windows returned by `account/rateLimits/read`, including any separate limits. Work in ChatGPT can use the same allowance.

The following Python 3 reader prints only the usage windows. Save it as `quota.py` in the private job directory outside the source copy. It uses standard input and output, without opening a network listener. The account check does not start a model task.

<details>
<summary>Quota reader</summary>

```python
import datetime as dt
import json
import signal
import subprocess

def send(method, params, number=None):
    msg = {"method": method}
    if params is not None:
        msg["params"] = params
    if number is not None:
        msg["id"] = number
    print(json.dumps(msg), file=server.stdin, flush=True)

def request(number, method, params):
    send(method, params, number)
    for line in server.stdout:
        reply = json.loads(line)
        if reply.get("id") == number:
            if "result" not in reply:
                raise SystemExit(method + " failed")
            return reply["result"]
    raise SystemExit("No reply to " + method)

signal.alarm(20)
with subprocess.Popen(
    ["codex", "app-server", "--listen", "stdio://"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE,
    stderr=subprocess.DEVNULL, text=True
) as server:
    try:
        info = {"name": "lab_usage", "title": "LAB usage", "version": "1"}
        request(1, "initialize", {"clientInfo": info})
        send("initialized", {})
        data = request(2, "account/rateLimits/read", None)
        groups = data.get("rateLimitsByLimitId") or {"codex": data["rateLimits"]}
        windows = []
        for name, group in groups.items():
            for kind in ("primary", "secondary"):
                w = group.get(kind)
                if not w:
                    continue
                reset = w.get("resetsAt")
                utc = dt.datetime.fromtimestamp(reset, dt.timezone.utc) if reset else None
                windows.append({"group": name, "window": kind,
                                "minutes": w.get("windowDurationMins"),
                                "used": w.get("usedPercent"),
                                "reset": utc.isoformat() if utc else None})
        print(json.dumps(windows))
    finally:
        server.terminate()
```

</details>

Record every applicable window by its reported duration in minutes, percentage **used** and reset time in UTC. The number of windows can vary. Mark missing values unknown. Percentages give no guaranteed task or token count and cannot be compared across providers. Use the tightest applicable limit. If exhausted, skip retries and follow [missing agent or quota](assignments.md#missing-agent-or-quota).

## Run a read-only review

Start a fresh task with the agreed role, question, evidence, limits and completion checks. For example, a review can compare the version printed by the host checker with the one in its README without running the checker. Keep independent answers separate. Include private starting figures and ask the agent to conserve allowance, stop safely when low, list unfinished work and end with a brief usage note. Mark missing figures unknown.

For an [audit](audit.md#2-run-two-independent-reviews) that prohibits commands, include the relevant text in the brief so Codex can read it directly. The brief and inputs stay private. A read-only sandbox limits writes but does not hide unrelated files.

`codex exec` takes the brief from standard input. `--ephemeral` avoids a saved session. `--json` records events and `-o` saves the final answer. The example disables web search, memory reads and delegation. It denies requests for extra permissions. It never grants project trust.

This Bash example takes three absolute paths. `work` points to a prepared, non-Git snapshot under `~/Codex`. `brief` points to the private assignment text. `usage` points to the quota reader above. The result directory is separate from the source copy. It requires Bash, Python 3 and `jq`. It stops before the task if the normal Codex window is missing or exhausted.

<details>
<summary>Read-only task with usage checks</summary>

```bash
set -euo pipefail
umask 077
: "${work:?Set work to the prepared snapshot under ~/Codex}"
: "${brief:?Set brief to the absolute path of the private assignment}"
: "${usage:?Set usage to the absolute path of the quota reader}"
run=$(mktemp -d "$HOME/Codex/run.XXXXXXXX")
printf 'Private results in %s\n' "$run"
cd "$work"
codex login status 2>&1 | grep -q '^Logged in using ChatGPT' || {
  echo 'Check Codex sign-in before assigning work.' >&2
  exit 1
}
python3 "$usage" > "$run/before"
jq -e 'map(select(.group == "codex")) |
       length > 0 and all(.[]; (.used | type) == "number" and .used < 100)' \
  "$run/before" >/dev/null
{
  cat "$brief"
  printf '\nStay within the request. Report only problems you can show.\n'
  printf 'Offer changes only when asked. Use everyday English.\n'
  printf 'Read only the supplied files. No changes, live access or delegation.\n'
  printf 'Starting quota, percent used and resets in UTC\n'
  cat "$run/before"
  printf 'Conserve quota. Stop safely near a limit. Report gaps, tokens, quota, resets and warnings. Mark unknown values.\n'
} > "$run/prompt"
rc=0
codex exec --sandbox read-only --web-search disabled --effort medium \
  --ephemeral --no-subagents --no-read-memories --skip-git-repo-check \
  --config 'approval_policy="never"' --json -o "$run/answer" - < "$run/prompt" \
  > "$run/events" 2> "$run/stderr" || rc=$?
post=0
python3 "$usage" > "$run/after" || post=$?
printf 'Codex exit %s, quota exit %s\n' "$rc" "$post"
jq -c 'select(.type == "turn.completed") | .usage' "$run/events"
cat "$run/before" "$run/after"
jq -e 'map(select(.group == "codex")) |
       length > 0 and all(.[]; (.used | type) == "number")' \
  "$run/after" >/dev/null
test "$rc" = 0 && test "$post" = 0 && test -s "$run/answer" || exit 1
jq -se 'any(.[]; .type == "turn.completed") and
        all(.[]; .type != "turn.failed" and .type != "error")' "$run/events" >/dev/null
```

</details>

A zero exit code alone does not establish that the agent finished the work. Read the final message in `$run/answer` and check `$run/stderr` and `$run/events` for problems. Remove only the task’s temporary copies after verification. If the connection drops, check the job’s status before starting another call.

## Authorized changes and recovery

- Bids, research and reviews stay read-only. For approved edits, give the selected agent the combined proposal, allowed files and operations, and acceptance checks. Use a separate branch checkout under `~/Codex`. Replace the line that adds “Read only the supplied files. No changes, live access or delegation.” with the exact edit permission and its limits. Keep delegation and live access out of scope unless explicitly requested. Use `--sandbox workspace-write` in place of `--sandbox read-only` and omit `--skip-git-repo-check` in a Git checkout. Keep the same usage checks. Never grant trust automatically or bypass sandbox restrictions. Each [validation run](assignments.md#operational-validation-needs-written-permission) needs its own agreed scope and the owner’s written permission.
- After an interruption, check whether the job is still running. Inspect saved results and changes before retrying. Recover any missed quota check as soon as the job ends. Start a fresh task with the verified state and remaining authorized work. Never repeat a write solely because a reply was lost.

## Verify and report

- Check the exit code, diagnostics, JSON errors, `turn.failed`, missing `turn.completed`, incomplete steps and an empty final answer. Report failures and gaps. Astra checks the evidence and any edits independently. For changes, report affected files, checks, remaining risks and rollback.
- Read `usage` from `turn.completed`. Record `input_tokens`, `cached_input_tokens`, `cache_write_input_tokens` when present, `output_tokens` and `reasoning_output_tokens`. Never add cached tokens to input. Report counts, before and after quota, resets and warnings privately per call. Keep usage, prompts and raw logs out of project files.

## Official sources

[Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode) · [App server](https://learn.chatgpt.com/docs/app-server) · [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
