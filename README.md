# tds-p2-artifacts

Artifacts published by the TDS Project 2 Telegram agent (`tds-p2-agent`) running on the project's EC2 instance.

What lands here: proof files the agent publishes on request (`!publish <path>` in the agent's Saved Messages). Only files from the agent's `state/proofs/` directory are accepted, and only this repository can be written to. Nothing else writes here.

## How it is written

A repo-scoped SSH deploy key with write access, named `tds-p2-agent publish key (EC2)`. Its private half lives only on the instance, at `/opt/tds-p2-agent/.ssh/id_artifacts` (mode 600, owner `tdsagent`). It grants git write to this one repository and nothing account-wide. It is never opened by the publishing code, and it appears in no log, audit line, commit or model prompt.

## How to revoke it

Deploy keys do not expire on their own, so revoking is a manual step:

1. On GitHub: this repository -> Settings -> Deploy keys -> the entry `tds-p2-agent publish key (EC2)` -> Delete.
2. On the instance: `sudo rm -f /opt/tds-p2-agent/.ssh/id_artifacts /opt/tds-p2-agent/.ssh/id_artifacts.pub`.
3. Optional: delete the working clone at `/opt/tds-p2-agent/state/publish-repo`.

Step 1 alone stops all writes; step 2 removes the now-useless private key from the box.

Scheduled: revoke when Project 2 ends (2026-12-21).
