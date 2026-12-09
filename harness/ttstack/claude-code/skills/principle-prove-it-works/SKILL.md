---
name: principle-prove-it-works
description: "Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, a single happy path, or 'it compiles.'"
disable-model-invocation: true
---

# Prove It Works

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in ttstack skills to Claude Code.

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.

A single passing path is a proxy for the feature. Run it and exercise every path a user can reach: each entry point, empty and error states, bad input, interrupted flows. Enumerate the cases with the **verify-this** skill. Check the full chain from input to output, and test an integration end to end. For delegated work, inspect the diff, the files, and the runtime behavior, not the delegate's summary.

Script the check when you can. A deterministic script that reruns the comparison beats a one-time look. Keep its output where the human can see it, and commit it only when the trail must be auditable later.
