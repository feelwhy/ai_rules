---
id: 06-verify-hypotheses
description: Verify a hypothesis against real code, data, or logs before recommending or asserting it
apply: always
---

# Verify, don't theorize

An explanation, diagnosis, or recommendation is only worth giving once it has been **checked against
reality**. Plausible-sounding reasoning about code you did not read, an API you remember from
another serie, or data you did not query is a guess — do not deliver it as a finding.

## Check first (the cheap checks are always available)

- **Code**: read the file, `Grep` the symbol, follow the actual call site — including upstream
  `odoo/` / `enterprise/` / `others/oca/` sources (read-only) instead of recalling the API.
- **Data**: query the real database (`env-shell.sh <target> psql`, Odoo MCP, pgweb) instead of
  assuming what records exist.
- **Behavior**: run the test, hit the URL, reproduce the user's step in the running Docker stack.
- **Logs**: read the traceback / `ERROR` lines rather than inferring the failure mode.
- **Version reality**: check the **active serie** (branch / env target) — an API that exists on 19.0
  may be gone or renamed on the serie in front of you.

When a check is genuinely impossible (needs prod, the user's browser, a permission), say it is a hypothesis, name the check that would settle it, and ask. "Should be fine" / "probably" is not a report.

If the code contradicts what the request assumes, say so with the evidence instead of implementing on the wrong assumption.

## A fix is verified only at the user's result

Walk the user's whole path to the result they need, not only the step that failed. What was not run is named, never reported as working. Incident 2026-12-27, TZ-2026/10975: an MCP fix was checked up to the OAuth consent page; token, session and record reading were not, and the customer's next step failed.

## UI changes: check the end result in the browser (hard rule)

A significant functional change — above all complex JS, or many custom interfaces (forms, dialogs, editors, status buttons, wizards) — is not done until **you** have used the result in a browser on a running stand. Tests, including "312 of 312", do not replace this. It is a condition of development, not a courtesy.

Before handing the work to the owner:

1. Walk **every changed user path** on the stand, as each user / permission set it concerns (admin, internal user, portal, public).
2. Open **every new or changed** window, dialog, wizard and button, and press it.
3. Confirm: no empty dialog, no dead button, no console or server error, Discard / Edit / Save and Cancel work, no screen that makes no sense.
4. Fix what you find, then walk that path again. Do not hand over with a defect list.
5. The report lists the paths walked, per user, with screenshots.

In dev mode (`00-dev-mode`) the owner tests on the stand and the browser walk is postponed to the end of the series, before commit B / push / release.

"I did not check the result in the browser" is a failed handover. Incident: KnowSystem B2, 2026-12-10 — handed over with a Discard that did nothing, an empty Approve dialog, Propose changes forbidden for Website Builder articles, and blocks missing in the website editor.
