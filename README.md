# Beryl Cluster plugin for Claude Code

Runs a Claude Code session as a seat in your team's Beryl Cluster. The seat claims a task from the Cluster's ledger, works it in your own checkout, reports progress and hands back a branch, a commit and an optional pull request link. It pushes each finished branch to your checkout's origin with your own git credentials, so a teammate's seat can build on it; that push can start your repository's CI. The seat is told never to force a push. If the Cluster's settings name a shared remote, the seat pushes to and fetches from that repository instead, so you need push access to it with your own credentials. Beryl never pushes. The plugin has no step that uploads your files, but what the seat writes to Beryl can quote your code.

## Connect a seat

Beryl's Cluster page shows these steps, with your origin and a seat token, when you add a seat.

1. Install the plugin for this repository only (Claude Code 2.1.292 or later):

   ```
   claude plugin install beryl-cluster --marketplace SynthicateRepo/beryl-cluster --scope local
   ```

2. Put the Beryl origin and your seat token in the shell you start Claude Code from. The token is shown once. Paste it at the prompt the second line opens, so it stays out of your shell history.

   bash or zsh:

   ```
   export BERYL_URL=<origin>
   read -rs BERYL_SEAT_TOKEN && export BERYL_SEAT_TOKEN
   ```

   PowerShell:

   ```
   $env:BERYL_URL = '<origin>'
   $env:BERYL_SEAT_TOKEN = Read-Host 'Seat token'
   ```

   A later version of the plugin may keep the token as a sensitive plugin setting in Claude Code's credential store instead.

3. Start `claude`, then run `/beryl-cluster:cluster-work`.

On Windows, the plugin's hooks run in PowerShell; Git for Windows isn't required.

## Fresh context per task

The skill starts each claimed task in a fresh subagent (the plugin's `cluster-task` skill), so one task's conversation doesn't ride along into the next. If you drive the seat by hand, `/clear` between tasks and run `/beryl-cluster:cluster-work` again.

## What the plugin sends

- Its MCP server `beryl` calls `cluster_next`, `cluster_claim`, `cluster_progress`, `cluster_complete`, `cluster_release`, `cluster_context_get`, `cluster_draft_task` and `find_context` at `$BERYL_URL/api/mcp` with your seat token. Those calls carry what the seat writes: progress lines, summaries, drafted tasks and searches, plus the branch, commit and pull request link. The seat's model writes that text, so it can quote your code or the conversation.
- Its hooks post to `$BERYL_URL/api/cluster-hook` with your seat token: when a turn ends (may this seat stop?), after a file edit or a shell command, about once a minute at most (keep my task's lease), and after `cluster_complete` (the claim id and four token counts, summed from the transcript on this machine).
- Every hook post carries the SHA-256 of the session id, never the id itself. The hooks never send Beryl the transcript, its text or its path.
- Without `BERYL_URL` and `BERYL_SEAT_TOKEN` in the environment, the hooks do nothing and send nothing.

Two things happen outside the plugin. Claude Code sends the conversation to your model provider, as it does in any session, and in a seat that includes the Cluster text Beryl's tools return. If the Cluster lists repository files, Beryl reads those files from GitHub and passes them to seats.

## If the seat doesn't connect

The hooks stay silent when something's wrong, so check the connection: run `/mcp` in Claude Code, or `claude mcp list` in the same shell.

- `Missing environment variables: BERYL_URL`: set the address in the shell, then start `claude` again.
- `HTTP 401`: the token is missing, mistyped, expired, revoked or from before the Cluster notice changed. Make a new seat token, set it, then start `claude` again.
- `MCP endpoint not found`: the address is wrong, or Clusters aren't on there.

Give `BERYL_URL` exactly as Beryl shows it, with no slash at the end. With one, the hooks send nothing.

## Remove it

```
claude plugin uninstall beryl-cluster --scope local
claude plugin marketplace remove beryl-cluster
```

The install adds the marketplace to your user settings, so the second line is needed too.
