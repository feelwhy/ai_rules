---
id: 00-index
description: Index of centralized AI rules — what to read and when
apply: always
---

# AI rules index

This folder (`ai_rules`) holds **universal** Cursor / agent rules shared across faOtools workspaces. faOtools-specific rules live in sibling `ai_rules_fao`.

## Always-on (read every turn)

| id | Topic |
|----|--------|
| `00-chunk-gate` | **First rule.** Small chunks, follow the approved plan, stop and confirm |
| `00-dev-mode` | "Dev mode" / «режим разработчика»: one fix per fast chunk, stand update + clean log, checks at the end |
| `00-plain-replies` | Summary first, then only the asked-for facts; technical asks include the how |
| `00-index` | This map |
| `01-process-confirmation` | Confirm before irreversible steps |
| `02-docker-only` | Never host venv / `odoo-bin` |
| `03-never-discard-wip` | Do not stash/discard foreign WIP |
| `08-no-ai-commit-sign` | No Cursor / AI trailer on any commit (`Co-authored-by` included) |
| `07-parallel-sessions` | Coordinate parallel chats on shared code and DBs |
| `06-verify-hypotheses` | Check the hypothesis before recommending |
| `18-xml-translate-html` | Never empty/`<i/>` icons in `xml_translate` HTML |
| `30-command-vocabulary` | Natural-language → concrete commands |
| `40-paseo-orchestration` | Paseo only: the top chat delegates to a profile; a marked worker does its role |

## Agent-requestable (pull when the task matches)

| id | When |
|----|------|
| `04-plan-challenge` | Planning, large tasks, ambiguous scope |
| `05-module-structure` | New modules / scaffolding |
| `10-python-odoo` | Python / ORM |
| `11-xml-views` | XML views / data / QWeb |
| `12-owl-assets` | JS / OWL / SCSS assets |
| `13-security` | ACL, record rules, controllers |
| `14-tests` | Writing or running tests |
| `15-translations` | i18n / exportable strings |
| `16-commit-workflow` | Commit / push / review |
| `20-migrate-v17-to-v18` | Port module 17 → 18 |
| `21-migrate-v18-to-v19` | Port module 18 → 19 |
| `22-migrate-v19-to-v20` | Port module 19 → 20 (via saas-19.4); living rule + `tools/check_migrate_v20.py` |
| `40-paseo-run` | Paseo tools are available and this chat must launch a worker |
## Companion repo

When the Cursor workspace includes `ai_rules_fao`, follow its always-on map `00-repo-map`. “Change version” / “pull changes” must pull the skill `ai_rules_fao` `01-hub-serie`. Any task that changes copy, `.po`, `module.description`, or `module.release.description` must pull `ai_rules_fao` `17-translations` as well. “Prepare / make / publish a release” must pull `ai_rules_fao` `33-faotools-release`, which reads KnowSystem article 2137. The live bans are `33-release-gates`. HTML in those fields must follow always-on `18-xml-translate-html`.

## Editing rules

Edit `src/*.md` only, then run `python3 tools/sync_rules.py`. Do not hand-edit `.cursor/rules/*.mdc` or `docs/rules.md`.
