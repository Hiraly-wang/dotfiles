---
name: refresh-model-context-windows
description: Refresh sessions/models.json for the CONTEXT column in bin/sessions. Use WebFetch to check Anthropic's public documentation without an API key. Preserve historical entries and commit only when model data changes.
---

# Refresh model context windows

`bin/sessions` renders the CONTEXT column as `N/M`, where `M` is the model's
context window. It reads those windows from `sessions/models.json` (symlinked to
`$XDG_CONFIG_HOME/sessions/models.json` by `install.sh`). This skill refreshes
that table from Anthropic's public model documentation using `WebFetch`.

When a model isn't in the table, `bin/sessions` shows the raw token count in
lavender instead of inventing a denominator, so a stale table degrades gracefully
— but keeping it current is the point of running this weekly.

## Steps

1. **Confirm a clean tree** for `sessions/models.json`:
   `git status --porcelain sessions/models.json`. If it has uncommitted changes,
   stop and tell the user — don't fold their edits into an automated refresh.

2. **Fetch the live model data** with `WebFetch`.
   - Read `https://platform.claude.com/docs/en/models/overview.md` for the
     current models' Claude API aliases, context windows and max output tokens.
     Request the older models and their links too, whether they appear in an
     **All models** table or a **Legacy models** list.
   - Follow each legacy model's link to its own overview (for example,
     `https://platform.claude.com/docs/en/models/opus-4-8/overview`). Read
     the Claude API alias or ID and both limits there. Use the standard max
     output limit, excluding beta overrides.
   - Leave retired entries without published API identifiers untouched.
     **Stop and report the problem before merging** if the overview has no
     recognizable current models, a required page fails to load, or you can't
     verify the identifier and both limits for a current or legacy model.

3. **Merge into the existing table.** Read `sessions/models.json` as `existing`
   and collect the verified current and legacy entries in `fetched`.
   - Key each entry by its **bare Claude API alias** (e.g. `claude-haiku-4-5`).
     If there is no alias, use the Claude API ID. `bin/sessions` strips
     `[1m]`, `-fast` and `-YYYYMMDD` suffixes before lookup.
   - Store `context` (max input tokens) and `max_output` (max output tokens)
     as integers (`1M` → `1000000`, `200k` → `200000`, `128k` → `128000`).
   - **Never drop an existing key**, even if it has vanished from the docs.
     Old sessions still need those windows. Keep `_comment` verbatim and
     leave `updated` alone until step 5. Use 2-space indentation.

   ```python
   models = {**existing["models"], **fetched}
   candidate = {**existing, "models": dict(sorted(models.items()))}
   ```

4. **Diff the merged candidate against the current file.** Compare only the
   `models` object (and `_comment`). If the model data is unchanged, **make no
   changes and do not commit** — report "model table already current" and stop.
   Do not bump `updated` when nothing else changed (it would churn a no-op commit).

5. **If the data changed**, verify that every original key is still in
   `candidate["models"]`. If any are missing, stop and report them. Otherwise
   set `updated` to today's date (YYYY-MM-DD), write the candidate and check it.
   - `python3 -c "import json; json.load(open('sessions/models.json'))"` parses.
   - Spot-check that `claude-opus-4-8`, `claude-sonnet-4-6`, and `claude-haiku-4-5`
     are present with plausible windows (1M, 1M, 200k respectively as of this
     writing).

6. **Commit** just this file on the current branch:
   `git add sessions/models.json && git commit`. Use a message like
   `chore: refresh model context-window table` and summarize what changed (models
   added, limits that changed). Don't push unless the user asks.

7. **Report** which models were added or had their limits updated, or that the
   table was already current.

## Notes

- This is a read-of-public-docs operation. It must not require, look for, or use
  an `ANTHROPIC_API_KEY`.
