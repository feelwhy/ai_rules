---
id: 00-dev-mode
description: Dev mode — the owner tests on the stand and sends fixes one by one; fast chunks, all checks at the end
apply: always
---

# Dev mode (режим разработчика)

The owner tests on the stand and sends fixes one by one. Speed and quality come first; the full checks run at the end.

## When it is on

The owner says "dev mode" or "режим разработчика". It lasts until the end of the chat or until the owner cancels it in words. Do not turn it on yourself.

Under Paseo, the orchestrator keeps one worker for the series and sends each fix to it (`send_agent_prompt`). A worker whose prompt says dev mode follows this rule.

## One fix = one fast chunk

For each fix the owner sends, do all of this and nothing more:

1. Make the fix.
2. Update the stand (`30-command-vocabulary`): `env-up.sh <target> --update <modules>` when fields, views, data or security changed, otherwise `env-up.sh <target> --restart`. The stand is the target the owner tests on. Another chat's target: ask (`07-parallel-sessions`).
3. Read the log since the update. An `ERROR` / `CRITICAL` from this fix: fix it and update again. Any other: name it in the report, do not fix it.
4. Report in a few lines: what changed (paths), that the stand is updated, the link to the changed screen (no login or database every time, `00-plain-replies` §3).

The fix the owner just sent is approved. Do not ask "proceed?". Report and stop; the next fix comes from the owner. Do not hold a fix to batch it with the next. Several fixes in one message: do them in order, one stand update, one report.

## Left for the end of the series, or for an explicit request

Do not run these per fix:

- tests (`--test`), and writing new tests;
- Challenger (`04-plan-challenge`) and Code review;
- the browser walk. In dev mode a browser walk per fix is not required; it is part of the final check (`06-verify-hypotheses` "UI changes").

## What does not relax

- Code quality: the rules of the skills, no stubs, no quick hacks.
- Every stop of `00-chunk-gate` stays except the stand update: about ten writes, a second repo, a manifest `version` / migration / schema change, push / deploy / live write, a plan that turned out wrong or something the owner does not know yet, a failure not yet reported.
- Foreign WIP stays untouched (`03-never-discard-wip`).

## The end

Dev mode does not cancel the final check. Before commit B*, a push, or a release, run what was left: write the missing tests and run them, Challenger, the browser walk, and Code review — unless the owner said B2 or "without review" (`16-commit-workflow`). "Done" is not said before that. A commit A in dev mode names the checks still left. When the owner says the series is over, offer the final check in one line.
