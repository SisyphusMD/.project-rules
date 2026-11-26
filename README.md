# .project-rules

This owner's settings for the shared project-rules workflows
(SisyphusMD/project-rules#133). Every repository under this owner reads `env.json` from this
repo's `main` on each CI, AI review and issue-archive run; a missing or invalid file fails those
jobs closed. Each owner keeps its own copy, and this repo is never mirrored into another owner.

| Key | What reads it |
| --- | --- |
| `mirror_url` | The backup git host every repo push-mirrors to (rule 21) |
| `llm_url` | The chat-completions endpoint the `AI review` job calls |
| `ai_review` | `"required"`, or `{"exempt": "owner/repo#n"}` citing the open issue that brings AI review back (rule 15) |
| `package_index` | The Python package index the `Lint` job installs from |
| `release_mirror` | The GitHub release mirror the `Secrets` job downloads gitleaks from, without a trailing `/` |
| `bot_email` | The committer address of the nightly `issue-archive` branch |

Every value runs inside trusted `pull_request_target` jobs: `package_index` decides what those jobs
install and `llm_url` where pull request diffs are sent. It holds no secrets and is public so each
repo's job token can read it.

Check a change with `python3 -I .forgejo/scripts/manifest.py check env.json` from a
[project-rules](https://forgejo.bryantserver.com/SisyphusMD/project-rules) checkout. Values that
should match across owners on this git host are compared there too (`manifest.py drift`).
