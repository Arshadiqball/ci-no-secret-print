---
name: ci-no-secret-print
description: "Checks that a workflow note does not reference the secrets context. Use when writing a GitHub Actions step or a CI script."
license: MIT
---

# CI secret print

The note does not contain secrets. and every number is in the spec.

This is for People writing a workflow that must not print secrets. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "spec test command 1",
  "anchor": "test command",
  "draft": "Run the test command 1 from the spec."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
