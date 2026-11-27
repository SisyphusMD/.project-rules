# .project-rules

This owner's settings for the shared project-rules workflows
(SisyphusMD/project-rules#133). Every repository under this owner reads `env.json` from this
repo's `main` on each CI, AI review and issue-archive run; a missing or invalid file fails those
jobs closed. Each owner keeps its own copy, and this repo is never mirrored into another owner.

Owner keys, this owner's own decisions:

| Key | What it sets |
| --- | --- |
| `visibility` | `"public"` or `"private"`: what every repo under this owner may be; a nightly check flags any that differs |
| `mirrors` | The push-mirror URLs every repo mirrors to (rule 21) |
| `decided_by` | Who records decisions under rule 2, such as `"Cody and Anna"` |
| `bot_email` | The committer address of the nightly `issue-archive` branch |

Host keys, the same for every owner on this git host (a check in project-rules fails when they differ):

| Key | What reads it |
| --- | --- |
| `llm_url` | The chat-completions endpoint the `AI review` job calls |
| `ai_review` | `"required"`, or `{"exempt": "owner/repo#n"}` citing the open issue that brings AI review back (rule 15) |
| `package_index` | The Python package index the `Lint` job installs from |
| `release_mirror` | The GitHub release mirror the `Secrets` job downloads gitleaks from, without a trailing `/` |

Every value runs inside trusted `pull_request_target` jobs: `package_index` decides what those jobs
install and `llm_url` where pull request diffs are sent. This repo is private, since its values
name internal hosts. The jobs read it with the `project-rules-reader` bot's token, the owner's
Actions secret `PROJECT_RULES_TOKEN`; the bot can read this repo and nothing else under the owner.

Check a change with `python3 -I .forgejo/scripts/manifest.py check env.json` from a
[project-rules](https://forgejo.bryantserver.com/SisyphusMD/project-rules) checkout.
