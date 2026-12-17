# Prompt: give this to your AI agent

Copy the instructions below into an AI coding agent that can run shell commands (Claude Code,
Codex CLI, Cursor agent, and so on). Start it in an empty folder on your computer. The agent can
help set up the project, but **never paste credentials into the AI chat**. Authenticate with GitHub
locally and enter other secrets only in local terminal prompts or a secret manager.

The user must complete credential steps locally; the agent must never ask to see secret values.

| # | Credential/task | Where you get it | Needed? |
|---|---|---|---|
| 1 | GitHub login: run `gh auth login` locally; do not paste tokens into chat | https://cli.github.com | yes |
| 2 | GA6 query line (`email=...&quizSign=...&questionId=...`) stored in a local secret file; never send it in chat | console snippet below | yes |
| 3 | **Claude login token** (starts `sk-ant-oat`) | run `claude setup-token` in a terminal with Claude Code installed (`npm i -g @anthropic-ai/claude-code`) | **strongly recommended**: it reads the chart's digit images |
| 4 | Gemini API key (`AIza…` or `AQ.…`) | https://aistudio.google.com/apikey → Create API key (free) | recommended: second reader |
| 5 | Server public IP + local `.pem` file path (never paste the key contents) | AWS EC2 → Launch instance (Ubuntu, t3.micro, SSH from My IP) | only for AWS |
| 6 | Fine-grained GitHub token, **Contents: Read and write** on the new repo only | GitHub → Settings → Developer settings → Fine-grained tokens | only for AWS |

**Why the Claude token matters:** the chart shows each exact value only as a small picture of digits
(after you click a date). Claude reads those pictures exactly. Without it, values come from Gemini or
plain OCR, and plain OCR misreads the slashed zero. Never share these credentials with an AI chat, issue, or public repository. Revoke any credential that was already exposed.

**Getting your GA6 token (item 2):** open the GA6 exam page and sign in, press **F12** → **Console**
(Chrome may ask you to type `allow pasting` first), paste this and press Enter:

```js
(() => {
  const a = [...document.querySelectorAll('a[href]')]
    .find(a => /questionData/.test(a.href) && /quizSign=/.test(a.href) && /q-night-chart-server/.test(a.href));
  if (!a) return console.warn('Chart link not found: open the GA6 page, sign in, wait for the questions to load, run again.');
  const q = a.href.split('?')[1];
  copy(q);                      // DevTools helper: puts it on your clipboard
  console.log(q);
})();
```

Save the printed line directly to a local file with restrictive permissions. It is an authentication secret; never paste it into the AI chat or commit it.

---

```text
You are helping me set up and verify my own copy of the GA6 "The chart without a CSV" watcher (IIT Madras TDS, question q-night-chart-server). Use the files in my current local checkout as the source of truth. Do not target or configure the original author's repository.

FIRST, read these files from the local checkout completely and follow them:
  - AGENTS.md            (gated runbook: do the steps in order, run every "Verify")
  - README.md            (context, troubleshooting)
  - deploy/aws/README.md (only if I choose the AWS server)
Never pipe remote scripts directly into a shell; download and inspect them first.

HOW TO WORK
1. Before you start, ask me two things in ONE message:
   a) the repo name to create (default: ga6-night-chart), and
   b) "Actions only" or "AWS server + Actions backup" (recommended: AWS).
2. Then go through AGENTS.md sections 2 -> 5 in order. After each step, show me a one-line result
   (e.g. "Step 4: repo created, PUBLIC ✓") and continue on your own. Do not stop to ask whether
   to continue: stop only when the user must perform a local authentication/secret-entry step or when a Verify fails twice. Never request secret values in chat.
3. If a Verify fails, read the error, fix the cause (use README.md "Troubleshooting"), and retry
   once. If it fails again, stop and show me the exact command and output.

CREDENTIAL SECURITY (mandatory)
- NEVER ask me to paste a token, API key, chart link, private key, or secret into this AI chat.
- Use `gh auth login` for GitHub authentication in my local terminal.
- For each other secret, explain how I can save it locally using a hidden terminal prompt or add it directly to GitHub/AWS Secrets. Do not echo it, print it, or put it in command arguments.
- Keep local secrets under `~/.ga6-secrets` with directory mode 700 and file mode 600 (server.pem mode 400). Add local secret files and browser profiles to `.gitignore`.
- Never request or accept pasted `.pem` contents; use a local file path and verify permissions.
- For my GA6 token, instruct me to run the console snippet from AGENTS.md section 3 on the signed-in
  GA6 page and save the result directly into a local secret file. Never ask me to paste it into chat.
  If the local value is a full URL, keep only the part after "?"; add "&questionId=q-night-chart-server"
  if missing. If it later returns HTTP 401/403, tell me to sign in to GA6 again and refresh the local file.
- Pass secrets only through stdin or files, for example:
    # Prefer `gh auth login` interactive flow; do not create or paste a token in chat.
    gh secret set GA6_QUERY --repo "$REPO" < ~/.ga6-secrets/ga6_query
    ssh ... 'cat > file' < ~/.ga6-secrets/push_token
  Never put a secret in a command argument, a commit, a log, the dashboard, README, or any repo
  file. The repo is PUBLIC.
- Check that each credential works immediately after I enter it locally (GitHub CLI login; GA6 link -> HTTP 200 on
  /night-chart-status; Claude token -> replies CLAUDE-OK (AGENTS.md 4b); Gemini key -> HTTP 200
  (AGENTS.md 4c); SSH login; git push --dry-run -> "push ok"). If it fails, explain what is wrong and tell me how to rotate it locally.
- My email and quizSign are secrets too: never print them and never write them to logs.

NON-NEGOTIABLE RULES (from AGENTS.md section 0)
- Keep CHECK_SECONDS=30. Never force-push main. Never delete README.md (the grader needs
  README.md + report.json + extract.txt in the same commit). The repo stays public.
- Don't pause or stop the watcher before GA6 closes (2026-12-20 23:59:59 IST) unless I ask.
- Ask me before anything costly or irreversible that this prompt does not already cover.

FINISH (AGENTS.md 5.3)
- Run check.sh; it must say HEALTHY. If AWS: status.json must show "host": "aws", and the test
  suite with --live must pass on the server (AGENTS.md 5.2, checks 5 and 6).
- Delete ~/.ga6-secrets/ga6_query and any secret files you no longer need (keep nothing on
  disk that the watcher does not use). Tell me which ones you deleted.
- Give me a short final report: repo URL, dashboard URL, which host is primary, current status
  line from the log, and the exact command for refreshing an expired chart link.
```

---

**After setup**, to check on it later, give the agent:

```text
Read AGENTS.md section 6 from my own checked-out project and
check my watcher repo <owner/name>: run check.sh, look in the logs for any chart opening,
submission, score or error (including "401 OAuth access token is invalid", which means my Claude
token needs replacing), and fix anything that is not HEALTHY. Never ask me to send a credential in chat. If a fix needs one (e.g. an expired GA6 token: give me the console snippet from AGENTS.md section 3) and never print it back.
```
